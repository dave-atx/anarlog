# Fork — `dave-atx/anarlog`

Personal long-lived fork of [`fastrepl/anarlog`](https://github.com/fastrepl/anarlog) (native Rust/GPUI desktop app since `desktop_v2.0.4`; formerly hyprnote). It does two things on top of upstream:

1. Unlocks *local, on-device* Pro features without a subscription, and ships its own signed releases and updater feed.
2. Carries my open upstream PRs until upstream releases them.

Everything else tracks upstream verbatim. This file is the maintainer/agent handoff; repo-root `FORK.md` is the user-facing summary.

## 1. Commit stack

`fork` = upstream release tag + this stack, in this order:

| Commit | Touches |
|---|---|
| Unlock local Pro-gated features and point the updater at fork releases | `apps/desktop-gpui/src/product/account.rs`, `packaging/config/desktop.conf.stable-macos.json` (§2, §5) |
| Rebuild and release the fork automatically when upstream ships | `.github/workflows/fork-release.yml`, `fork/*` scripts, `scripts/notarize-dmg.mjs` + test (appends notarytool's output to the error so a failed `notarize` job says what Apple returned) |
| Document the fork for users and maintainers | this file, `FORK.md`, banners prepended to root `README.md` and `AGENTS.md` |
| One commit per open upstream PR | its subject is the PR title; the body ends with `Upstream PR 1234` |

Keep it that way: amend fixes into the right commit (`git commit --fixup` + `git rebase -i --autosquash`) rather than stacking new ones.

**Upstream PR commits.** When upstream merges and *releases* a PR, the next rebase drops the commit automatically if the patch is identical; if upstream changed it, the rebase conflicts and CI fails, so drop it by hand (`git rebase --skip` on that commit). Drop a commit whose PR is closed unmerged unless I say otherwise. Don't write `#1234`, `owner/repo#1234` or a PR URL in commit messages: every hourly force-push would add a cross-reference to the upstream PR.

**Banners.** The fork text in root `README.md` and `AGENTS.md` must stay a pure prepend (above upstream's first line), so rebases carry it without conflict. If upstream rewrites its first line, keep the banner, a blank line, then upstream's new line. Don't add a `CLAUDE.md`: upstream removed it in favour of `AGENTS.md`, and it would shadow `AGENTS.md`.

## 2. The unlock

Two hunks in `product/account.rs` force `Account::is_pro` and the free function `account::is_pro(cx)` to `true` under `cfg!(not(test))`. Both are needed: settings locks go through `account::locked` → `Account::is_pro`, while most gates call the free function, and the `Account` global only exists once cloud auth runs.

- **Unlocked:** everything gated on `is_pro`: dictionary terms, automations, custom templates, dictation shortcut, auto-starting scheduled meetings, playback speed, settings locks.
- **Not forced, on purpose: `is_paid`.** `product/providers.rs::configure_when_paid` switches a missing STT/LLM provider to Anarlog's hosted models when the account turns paid, which would break local transcription on a fresh install. Every `is_paid` caller is a cloud surface anyway.
- **Stays inert** (needs sign-in): team/workspaces, CloudSync, sharing, calendar/todo connections, hosted providers, billing. Accepted as "clickable but broken".
- `cfg(test)` keeps upstream's billing unit tests meaningful. `tests/screens.rs` (no `cfg(test)`) and `feed.rs`'s signing-key test see the fork values; the fork doesn't run them.
- No env-var switch: the unlock is committed, so CI can't silently ship a paywalled build.

If upstream restructures `Account`, redo the analysis (grep every `is_pro` / `is_paid` caller) instead of force-fitting the old diff.

## 3. Branches and rebasing

- `fork` is the **default branch** (scheduled workflows only fire there) and is force-pushed. `main` and upstream's tags are a mirror of upstream that `fork-release.yml`'s `mirror` job refreshes every poll, so the fork can keep going if `fastrepl/anarlog` disappears. Never commit to `main`.
- `fork` sits on the newest upstream `desktop_v*` tag with a **published, non-prerelease release** (upstream has pushed tags it never released). `fork/update.sh` rebases locally; `fork-release.yml` does the same in CI.
- **CI is the writer.** Before touching `fork` locally: `git fetch origin && git reset --hard origin/fork`. Force-push by hand only to resolve a conflict CI reported, or to change the stack.
- Enable `git config rerere.enabled true`; it is local-only, so CI just aborts and fails on any conflict (the failure email is the alert, and each hourly poll re-fails until fixed).
- Generated files (`openapi.gen.json`, `routeTree.gen.ts`, `packages/api-client/src/generated/**`, locales, lockfiles) may show spurious diffs after a rebase: `git checkout -- <file>`.

## 4. Bundle identity

The fork keeps upstream's `com.hyprnote.stable` / `Anarlog`, so it is a drop-in replacement that opens the existing database (a build with `ANARLOG_CHANNEL=stable` uses shipping's data folder; without it, a sandbox profile). Users must delete the official app first. It is signed with my Apple Team ID, so macOS re-prompts for mic / system audio and the official app's Keychain items are unreadable (irrelevant: no cloud auth).

## 5. Updater

The GPUI updater compiles its config in (`platform/updater/feed.rs` reads `desktop.conf.json` plus channel overlays; the last `pubkey`/`endpoints` wins). The fork sets both in `desktop.conf.stable-macos.json`, the last overlay for stable macOS: fork minisign pubkey + `https://github.com/dave-atx/anarlog/releases/latest/download/latest.json`. If upstream edits that file, keep our two values.

- `latest.json` is static (from `fork/latest-json.mjs`); its `darwin-aarch64` `url` must be the `.app.tar.gz`, not the DMG.
- Release version is upstream's verbatim, so a fork-only rebuild of the same version can't reach installed apps through the updater. Install those by hand.
- **Keypair:** a standard minisign key (not Tauri-specific, though the current one dates from the Tauri app). CI reads it from the `TAURI_SIGNING_PRIVATE_KEY` secret (contents, not a path) with a **non-empty** password in `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`. `updater-core`'s signer prefers `UPDATER_SIGNING_*` and falls back to the `TAURI_` names, which upstream's `desktop_cd.yaml` still uses, so the fork matches upstream. To rotate: `minisign -G -s fork/updater.key -p fork/updater.pub`, update both secrets and the overlay pubkey. Installed builds only trust the key they were built with, so rotating strands them. `fork/updater.key` is gitignored; never commit it.

## 6. Release CI — `fork-release.yml`

Polls hourly (`17 * * * *`); when upstream publishes a release that has no `fork_v<version>`, it rebases `fork`, builds and notarizes the macOS arm64 app, builds the CLI for four targets if its inputs changed, publishes `fork_v<version>` with `latest.json`, and bumps the Homebrew tap (`dave-atx/homebrew-anarlog`, CLI only, no cask). The header comment of the workflow documents the job graph and its sharp edges; read it before editing. `workflow_dispatch` inputs: `force_cli`, and `dry_run` (rebuild the latest release's commit, publish nothing, compare to the published app; handy for warming the cache).

Conventions: every `${{ }}` goes in a step `env:` block, never inline in `run:` (zizmor). Don't patch upstream-owned composite actions; it adds a conflict surface.

Leave the app built without PostHog, Sentry or Supabase (all `option_env!`, compiled out when unset).

### One-time repo setup

```sh
gh repo edit dave-atx/anarlog --default-branch fork
gh workflow enable fork-release.yml
# Disable inherited upstream workflows server-side (deleting the files would conflict on every rebase).
# Re-run when a rebase brings in new upstream workflow files.
gh api /repos/dave-atx/anarlog/actions/workflows --paginate \
  --jq '.workflows[] | select(.path != ".github/workflows/fork-release.yml") | .id' \
  | xargs -I{} gh api -X PUT /repos/dave-atx/anarlog/actions/workflows/{}/disable
```

| Secret / variable | Purpose |
|---|---|
| `APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSWORD`, `KEYCHAIN_PASSWORD` | Developer ID signing |
| `APPLE_ID`, `APPLE_PASSWORD` (app-specific), `APPLE_TEAM_ID` | notarization |
| `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | updater signing (§5) |
| `FORK_PUSH_TOKEN` | fine-grained PAT, Contents + Workflows RW on this repo; `GITHUB_TOKEN` can't push rebases that touch upstream's workflow files |
| `TAP_PUSH_TOKEN` | fine-grained PAT, Contents RW on the tap repo; if it fails the release still publishes |
| `VITE_API_URL` (variable) | `https://api.anarlog.so` |

If releases stop: check the cron is enabled (public-repo crons auto-disable after 60 days without activity) and `fork` is still the default branch; `gh workflow run fork-release.yml` is the manual fallback. macOS jobs cancelled with zero steps mean no runner was available: re-run.

## 7. Local build and checks

macOS arm64 is the only release target. `apps/desktop-gpui` is its own Cargo workspace (own toolchain, lockfile, `target/`); run cargo there.

```sh
export SDKROOT="$(xcrun --sdk macosx --show-sdk-path)"
TARGET_TRIPLE=aarch64-apple-darwin cargo xtask prepare-binaries   # from the repo root
cd apps/desktop-gpui
ANARLOG_CHANNEL=stable APP_VERSION=<version> cargo build --locked --release --target aarch64-apple-darwin
cd ../..
python3 apps/desktop-gpui/packaging/bundle.py bundle --channel stable --target aarch64-apple-darwin \
  --version <version> --binary apps/desktop-gpui/target/aarch64-apple-darwin/release/desktop-gpui \
  --bundles app --no-sign   # ad-hoc sign with `codesign --force --deep --sign -` if macOS refuses it
```

Checks for the unlock (Linux needs the apt packages from `desktop_ci.yaml`'s `gpui_linux` job):

```sh
cd apps/desktop-gpui && cargo check --locked && cargo test --locked --lib product::account
```

On Linux, `pnpm fmt:check` reports Swift "Cannot start formatter" failures; those files are fine.

## 8. Known limits

- Argmax and llama-server models show as unavailable; upstream packages don't ship those executables either. Soniqo and Apple Speech cover on-device STT.
- Model downloads come from fastrepl-hosted storage; if that goes away, local model downloads break.
- Licensing: everything the fork touches is MIT (`enterprise/` is separately licensed and the desktop app doesn't depend on it). Keep `LICENSE`.
