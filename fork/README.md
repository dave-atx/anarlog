# Fork — `dave-atx/anarlog`

Personal long-lived fork of [`fastrepl/anarlog`](https://github.com/fastrepl/anarlog) (native Rust/GPUI desktop app since `desktop_v2.0.4`, Tauri 2 before that; formerly hyprnote). Its **only** intentional deviation from upstream is to unlock *local, on-device* Pro features so they work without a subscription. Everything else tracks upstream verbatim.

> **Agent note:** this file is the complete handoff. If you're rebasing or building the fork, you shouldn't need any other fork-specific doc. The former `fork/PLAN.md` has been folded here and removed.

Two other fork-specific docs exist and are scoped differently: repo-root `FORK.md` is the **user-facing** front door (what the fork does, how to install it), so link people there. Repo-root `README.md` (upstream's, otherwise untouched) carries a fork banner at the very top. That banner must stay a **pure prepend** — content added before upstream's own first line, never interleaved with it — so most rebases carry it forward without a conflict. Don't restructure or move it into the body of the file. It still conflicts when upstream rewrites its own first line (happened in 2.0.4, when the char note became the "Dual-product note"); resolve by keeping the banner block, a blank line, then upstream's new first line.

Repo-root `AGENTS.md` follows the same pure-prepend rule: a fork note sits above upstream's `# Overview` so any agent (Claude Code reads `AGENTS.md` when there is no `CLAUDE.md`, plus Codex, Cursor, etc.) is pointed here first. Upstream deleted `CLAUDE.md` in #7716 in favour of native `AGENTS.md` support — don't re-add a `CLAUDE.md`; it would shadow `AGENTS.md` for Claude Code and invite modify/delete conflicts.

## 1. What this fork does and does not do

**Unlocked (local, no network required):** everything gated on `account::is_pro(cx)` in `apps/desktop-gpui`, including:

- Custom dictionary terms (`product/pages.rs`)
- Automation workflows (`workspace/automations/view.rs`)
- Custom summary templates (`workspace/templates_view.rs`)
- Dictation shortcut (`dictation/mod.rs`) and auto-starting scheduled meetings (`application/meeting_schedule.rs`)
- Variable audio playback speed (`meeting/player_view.rs`)
- Pro locks in the settings sidebar and search (`account::locked`)

**Remains inert-but-not-crashing** (needs sign-in and hosted services, which a signed-out fork build never has; accepted as "clickable but broken"):

- Team / workspaces, CloudSync, note sharing, attachment sync, cloud backup
- Calendar + todo connections, Cloud API keys (developers page)
- Hosted LLM/STT providers (`cloud`), Stripe billing/checkout

**Not gated at all** (work in every build): on-device STT (`soniqo`, `apple_speech`) and local LLM providers.

## 2. Patch

Two hunks in `apps/desktop-gpui/src/product/account.rs`, the app-wide `Account` global every gated surface reads:

```rust
impl Account {
    pub fn is_pro(&self, now: i64) -> bool {
        // Local fork: unlock local Pro-gated features without a subscription. `is_paid` stays
        // real: turning paid switches missing providers to Anarlog's hosted models.
        if cfg!(not(test)) {
            return true;
        }
        self.signed_in() && (self.billing(now).is_pro || self.workspace_tier().is_some())
    }
}

pub fn is_pro(cx: &App) -> bool {
    // Local fork: the Account global is only set once cloud auth runs.
    cfg!(not(test))
        || cx
            .try_global::<Account>()
            .is_some_and(|account| account.is_pro(now()))
}
```

Why here:

- Local gates call the free function `account::is_pro(cx)`; settings-page locks go through `account::locked`, which calls `Account::is_pro`. Both are covered. The method override is needed for `locked` and the account view; the free-function override is needed because the `Account` global is only set by the cloud account loader (`product/cloud/account.rs`), so a signed-out build may never have one and `try_global` would return false.
- **`is_paid` is deliberately not forced** (the Tauri-era patch forced `isPaid` too). `product/providers.rs::configure_when_paid` reacts to the account becoming paid by switching a missing STT provider to Anarlog's hosted model and a missing/unusable LLM to Anarlog "Auto", which would break local transcription on a fresh install. Every `is_paid` caller is a cloud surface anyway (hosted models, calendar connections, sharing, tickets).
- `cfg!(not(test))` is the Rust analogue of the old `MODE !== "test"` guard: the module's own unit tests (and `account_view.rs`'s `locked` test) still see real billing. Integration tests in `tests/screens.rs` link the lib without `cfg(test)`, so they see Pro; the fork doesn't run them.
- No env-var indirection. The unlock is committed directly, so CI can't silently ship a paywalled build.
- Separate entitlement reads that stay real on purpose: `product/cloud/*` (`claims.is_pro()` for devices/panels), `dictation/transcribe.rs` and `meeting/config.rs` (`access.is_paid` for hosted STT access). Rust entitlement checks in `crates/api-auth` / `crates/api-subscription` belong to the hosted `api` binary.

**Second fork-modified upstream file:** `apps/desktop-gpui/packaging/config/desktop.conf.stable-macos.json` carries the fork updater pubkey and endpoint (see §6).

## 3. Argmax / llama-server models (not a fork limitation any more)

In the Tauri app the Argmax STT models needed a compile-time `AM_API_KEY` the fork didn't have. The GPUI app reads `ARGMAX_API_KEY` at runtime, and upstream's own packages ship neither the `argmax` nor the `llama-server` executable (`product/local/models.rs`), so those models show as unavailable in upstream builds too. Soniqo and Apple Speech cover on-device transcription.

## 4. Branch and update model

```
fork = long-lived patch stack, rebased onto each upstream `desktop_v*` tag, force-pushed.
       The repo's DEFAULT branch, since `schedule` triggers only fire from the default branch.
       Force-pushing a default branch is allowed; GitHub only blocks deletion.

main = fast-forward-only mirror of upstream/main. Never commit here.
```

Remotes:

```
origin    https://github.com/dave-atx/anarlog.git   (this fork)
upstream  https://github.com/fastrepl/anarlog.git
```

- `fork` is based on a **release tag** (`desktop_v*`) that has a published, non-draft, non-prerelease GitHub release, not `main` HEAD, so builds come from the exact commit upstream released. Every `desktop_v*` tag is an ancestor of `upstream/main`, so the base is recoverable without stored state:

  ```sh
  git fetch upstream --tags --force
  NEW_TAG=$(gh api 'repos/fastrepl/anarlog/releases?per_page=100' \
    --jq '.[] | select((.draft or .prerelease) | not) | .tag_name | select(startswith("desktop_v"))' | sort -V | tail -n1)
  OLD_BASE=$(git merge-base fork upstream/main)
  git rebase --onto "$NEW_TAG" "$OLD_BASE" fork
  ```

  `fork/update.sh` does this with `--abort` on conflict and a clear message.
- Enable `git config rerere.enabled true` locally so a resolved conflict replays automatically. Note `rerere`'s cache is **local-only**; CI aborts on conflict and fails the run; GitHub's workflow-failure email is the alert.
- **Single-writer rule:** CI is the authoritative rebaser/force-pusher of `fork`. Both `fork/update.sh` (local) and the CI job rewrite the same branch. Before touching `fork` locally:

  ```sh
  git fetch origin && git reset --hard origin/fork
  ```

  Only force-push manually when resolving a conflict CI reported. The workflow's `concurrency: { group: fork-release, cancel-in-progress: false }` guards the reverse race. I considered quilt-style `fork/patches/*.patch` and passed; revisit if rebase conflicts become chronic.

No git submodules.

## 5. Bundle identity

Configs live in `apps/desktop-gpui/packaging/config/`. `packaging/bundle.py` merges `desktop.conf.json` with the channel overlay (`desktop.conf.<channel>.json`, then `desktop.conf.<channel>-macos.json` on macOS) as an RFC 7396 merge patch.

| Config | `identifier` | `productName` | macOS data dir |
|---|---|---|---|
| `desktop.conf.json` (dev) | `com.hyprnote.dev` | `Anarlog Dev` | `~/Library/Application Support/com.hyprnote.dev/` |
| `desktop.conf.stable.json` | `com.hyprnote.stable` | `Anarlog` | `~/Library/Application Support/com.hyprnote.stable/` |

The fork keeps `com.hyprnote.stable` / `Anarlog`, so the build is a drop-in replacement that inherits the existing database. A channel build (`ANARLOG_CHANNEL=stable` at compile time) opens shipping's data folder in place via `crates/desktop-identity`. Delete the official `/Applications/Anarlog.app` so the two do not fight. Signing someone else's bundle ID with your own Apple Team ID is fine for Developer ID distribution (upstream's team is `6SLY7V277V`).

**What does not carry over** when the Team ID changes (accepted tradeoff): macOS Keychain items and (partly) TCC grants are keyed to the signing Team ID rather than the bundle ID. Expect mic / system-audio re-prompts on first launch and permanently unreadable Keychain items from the official app (irrelevant, since cloud auth is abandoned).

## 6. Updater

The GPUI app has its own updater (`apps/desktop-gpui/src/platform/updater.rs` + `crates/updater-core`), compatible with Tauri's manifest and minisign signatures.

Config is **compiled into the binary**: `platform/updater/feed.rs` `include_str!`s `desktop.conf.json` plus the channel overlays (for stable on macOS: `desktop.conf.stable.json`, then `desktop.conf.stable-macos.json`) and takes the last `updater.active` / `endpoints` / `pubkey` it finds. There is no overlay hook for an extra file, so the fork edits the last overlay directly:

```json
// apps/desktop-gpui/packaging/config/desktop.conf.stable-macos.json
{
  "updater": {
    "pubkey": "<fork minisign pubkey>",
    "endpoints": ["https://github.com/dave-atx/anarlog/releases/latest/download/latest.json"]
  }
}
```

Upstream's base pubkey stays in `desktop.conf.json`; the overlay wins for stable macOS builds. This breaks `feed.rs`'s unit test that asserts shipping's signing key, which the fork doesn't run. If upstream edits this overlay, expect a small conflict here; keep our two values.

The `desktop` job's verify step runs `updater-core`'s `verify-updater-signature` against **this overlay** (not `desktop.conf.json`), so a build signed with the wrong key fails before release.

`latest.json` is a static manifest (`updater-core`'s `RemoteReleaseInner::Static`). The macOS `.app` feed target is `darwin-aarch64` (`feed.rs`: `{os}-{arch}` for app bundles), and its `url` must point at the **`.app.tar.gz` updater artifact**, not the DMG. `bundle.py` emits `Anarlog.app.tar.gz` + `.sig` alongside the DMG.

## 7. Build

### Local

macOS arm64 only (no x86_64 / Linux / Windows releases). Xcode + `xcrun`. `apps/desktop-gpui` is its own Cargo workspace with its own `rust-toolchain.toml` and lockfile; run cargo from that directory.

```sh
export PATH="$HOME/.cargo/bin:$PATH"
export SDKROOT="$(xcrun --sdk macosx --show-sdk-path)"
TARGET_TRIPLE=aarch64-apple-darwin cargo xtask prepare-binaries   # from the repo root

cd apps/desktop-gpui
ANARLOG_CHANNEL=stable APP_VERSION=<version> cargo build --locked --release --target aarch64-apple-darwin
cd ../..
python3 apps/desktop-gpui/packaging/bundle.py bundle --channel stable \
  --target aarch64-apple-darwin --version <version> \
  --binary apps/desktop-gpui/target/aarch64-apple-darwin/release/desktop-gpui \
  --bundles app --no-sign
```

`cargo run --locked` inside `apps/desktop-gpui` runs an unpackaged build against a sandbox profile (`~/.anarlog-gpui-sandbox`), not your real data.

Checks for the fork patch. They run on macOS, or on Linux once you install the system packages that `desktop_ci.yaml`'s `gpui_linux` job does (without them `openssl-sys` fails for lack of `pkg-config`, then GTK, PipeWire, etc):

```sh
# Linux only, the list from desktop_ci.yaml's gpui_linux job
sudo apt-get install -y clang libclang-dev cmake ninja-build pkg-config \
  libasound2-dev libudev-dev libpulse-dev libpipewire-0.3-dev libssl-dev \
  libfontconfig1-dev libfreetype6-dev libxkbcommon-dev libxkbcommon-x11-dev \
  libwayland-dev libx11-dev libxcb1-dev libgtk-3-dev libayatana-appindicator3-dev libxdo-dev

cd apps/desktop-gpui
cargo check --locked
cargo test --locked --lib product::account   # upstream's billing tests; cfg(test) keeps the override inert
pnpm exec dprint check --allow-no-files <changed-files>   # from the repo root
```

### Compile-time env vars

The GPUI app reads all of these with `option_env!`, so nothing is required:

| Var | Effect when unset |
|---|---|
| `ANARLOG_CHANNEL` | sandbox mode; **must be `stable`** for a release so it opens shipping's data folder and enables the updater |
| `APP_VERSION` | falls back to `CARGO_PKG_VERSION`; set it to upstream's version |
| `POSTHOG_API_KEY` | analytics off (`telemetry/analytics.rs` only enables with a `phc_` key) |
| `SENTRY_DSN` | Sentry off (`telemetry/sentry.rs`) |
| `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` | cloud auth absent |

**Fork CI values** (see §8): `ANARLOG_CHANNEL=stable`, `APP_VERSION`/`VITE_APP_VERSION` = upstream's version, `VITE_API_URL=https://api.anarlog.so`; PostHog, Sentry and Supabase left **unset**. (The Tauri build needed a fake `phc_` PostHog key; the `POSTHOG_API_KEY` secret is no longer used.)

### Generated files that churn after rebases

Tracked-but-generated; expect spurious diffs after rebases (usually fixed with `git checkout -- <file>`): `apps/api/openapi.gen.json`, `apps/web/src/routeTree.gen.ts`, `packages/api-client/src/generated/**`, `apps/desktop-gpui/locales/**`, plus the lockfiles. The fork adds no dependencies and no translated strings, so none of these should conflict.

## 8. Release CI — `fork-release.yml`

Lives on `fork` (the default branch). Triggers: `schedule: "17 * * * *"` (hourly at an off-peak minute; GitHub delays top-of-the-hour crons by hours, and the old daily poll missed a release by a full day) + `workflow_dispatch` (`force_cli: boolean`, default `false`, forces a CLI rebuild regardless of the fingerprint check in step 6 below). A second input, `dry_run` (boolean, default `false`), rebuilds the desktop app of the latest existing `fork_v*` release at the exact commit its tag points to, publishes nothing, and compares the result to the published `Anarlog.app.tar.gz` with every Mach-O signature stripped (`build.rs` embeds the commit SHA, so the rebuild uses the tag's commit, not `fork` HEAD). `prepare` resolves the commit and leaves `skip=true`, so the rebase, `cli` and `publish` don't run. The comparison step is `continue-on-error` so that a mismatch doesn't stop `rust-cache` from saving; check its result in the job summary. Use it to warm the GPUI cache or to confirm a cached build matches a cold one: `gh workflow run fork-release.yml -f dry_run=true`. Permissions are least-privilege: the workflow declares `contents: read`, and each job widens only as far as it needs (`prepare` → `contents: write`, `publish` → `contents: write`, `desktop`/`cli` → `contents: read`). Only `prepare`'s checkout persists credentials; the others set `persist-credentials: false`. Concurrency group `fork-release` (`cancel-in-progress: false`). Top-level `env`: `TAP_REPO=dave-atx/homebrew-anarlog`, `TAP_FORMULA=Formula/anarlog-cli.rb`.

Four-job DAG. `prepare` does the rebase and gates everything else; `desktop` and `cli` run in parallel and only produce build artifacts (neither creates the release); `publish` assembles both into one release plus the Homebrew tap bump:

```
prepare -> desktop (macOS arm64 app)  -\
        -> cli     (4 CLI binaries)   --> publish (release + Homebrew tap bump)
```

Rebasing in `prepare` (ubuntu-slim) saves macOS runner minutes and lets `desktop` and `cli` start in parallel.

**Action versions:** this workflow's own actions are on Node 24 majors (`actions/checkout@v7`, `actions/upload-artifact@v7`, `actions/download-artifact@v8`). Don't patch upstream-owned composite actions to fix their annotations; a patched upstream file risks a rebase conflict, which fails the hourly run until resolved by hand. To audit: `gh api repos/dave-atx/anarlog/check-runs/<job-id>/annotations`.

**Convention:** every `${{ ... }}` expression lives in a step-level `env:` block, never inline inside a `run:` block, because this repo runs zizmor and it flags template injection in `run:`. Preserve this pattern when editing the workflow.

### `prepare` (ubuntu-slim)

`ubuntu-slim` is GitHub's 1-vCPU container runner with a hard, non-overridable 15-minute job limit. A real rebase run takes about a minute, and the image has `git`, `git-lfs`, `gh`, `curl`, and `sudo`. Move `prepare` back to `ubuntu-24.04` if it ever approaches the limit.

Steps 1–2 run **before any checkout**, so an hourly poll with nothing new costs a few seconds. Steps 3 onward are all gated on `skip == 'false'`.

1. Resolve the newest upstream `desktop_v*` **published release** (not tag) with `gh api repos/fastrepl/anarlog/releases`, dropping drafts and prereleases, then `sort -V | tail -n1` on the captured list. Tags alone aren't enough: upstream pushed `desktop_v2.0.0` but never published a release for it and shipped 2.0.2 instead, so `fork_v2.0.0` exists although upstream never released 2.0.0. Derive `VERSION=${TAG#desktop_v}`. Downstream jobs get the version **explicitly** as `APP_VERSION`; `fork` HEAD sits past the tag, so tag-describe wouldn't yield the bare version.
2. Early-exit (`skip=true` output) if `gh release view fork_v$VERSION` already exists.
3. Checkout `fetch-depth: 0` + `fetch-tags: true` + `lfs: true`, authenticated with `secrets.FORK_PUSH_TOKEN` (this job is the one that pushes).
4. Add `upstream` remote, `git fetch upstream --tags --force`, set `user.name`/`user.email`.
5. Rebase `fork` onto `$TAG` (`git rebase --onto "$TAG" "$(git merge-base fork upstream/main)" fork`), force-push (`--force-with-lease`, falling back to plain `--force`). On conflict: `git rebase --abort` and fail the job (the failure email is the alert; each hourly poll re-fails until resolved). Outputs the rebased commit as `sha`.
6. Fingerprint the CLI's build inputs: `git ls-tree $sha $CLI_PATHS`, piped through `sha256sum`. `CLI_PATHS` is a workflow-level `env` var (`apps/cli`, `crates/agent-access`, `crates/cli-docs`, `crates/cloudsync`, `crates/db-app`, `crates/db-change`, `crates/db-core`, `crates/db-migrate`, `crates/tiptap`, `Cargo.lock`, `Cargo.toml`, `rust-toolchain.toml`, space-separated, deliberately unquoted at the call site so it word-splits), shared with the CLI-notes step below so both scopes stay in sync. The list mirrors the build-relevant half of `cli_ci.yaml`'s trigger paths; keep the two in sync if upstream edits that workflow. Compares against the `# cli-fingerprint:` comment line in the currently published tap formula (fetched unauthenticated over `raw.githubusercontent.com`). Outputs `cli-changed=true` if `force_cli` was passed, if the tap, formula, or comment is missing entirely (first-run bootstrap), or if the fingerprint differs from the previous one; otherwise `cli-changed=false` and the `cli` job is skipped.
7. Generate CLI-only release notes (best-effort; a failure here never fails the release): install a pinned `git-cliff` v2.14.1 release tarball into `$RUNNER_TEMP/bin` (no `sudo`, so it works on any runner; and neither `orhun/git-cliff-action` nor `cargo install`, since this job holds `FORK_PUSH_TOKEN`); resolve the previous released version from `gh release list` (newest `fork_v*`, falling back to the second-newest `desktop_v*` tag if that doesn't resolve); run `git-cliff --config fork/cliff.toml` scoped to `$CLI_PATHS` (via paired `--include-path <p>`/`--include-path <p>/**` args) over the range `<prev desktop tag>..<current tag>`; write the result to `cli-notes.md` (always created, even empty) and upload it as artifact `cli-notes`. Outputs the previous version as `cli-notes-since`.

Outputs consumed downstream: `tag`, `version`, `skip`, `sha`, `cli-changed`, `cli-fingerprint`, `cli-notes-since`.

### `desktop` (macos-26, needs `prepare`, skipped if `prepare.outputs.skip == 'true'`)

Mirrors the macOS leg of upstream's `desktop_cd.yaml` (GPUI: cargo build + `packaging/bundle.py`), checked out at **`ref: needs.prepare.outputs.sha`**. Job-level env: `APP_VERSION`, `TARGET=aarch64-apple-darwin`, `BUNDLE_DIR=apps/desktop-gpui/target/packaging.noindex/aarch64-apple-darwin/release/bundle`.

1. `macos_tcc` (lets `bundle.py` drive Finder for the DMG layout), `install_desktop_deps` (macos), `rust_install` (macos), then `rustup toolchain install` + `rustup target add` inside `apps/desktop-gpui` (it pins its own toolchain); a second `Swatinem/rust-cache` step with `workspaces: apps/desktop-gpui -> target` and `prefix-key: v0-gpui`; set `SDKROOT`. `rust_install`'s own cache covers only the root workspace's `target/`, so without the second step the GPUI build compiled every dependency cold (~44 min). Both caches share the repo's 10 GB GitHub cache quota, and GitHub evicts the least recently used entries once it's over. Each upstream release changes `Cargo.lock` and leaves an older generation behind, so prune stale keys with `gh cache list` / `gh cache delete` if the desktop cache keeps getting evicted.
2. `TARGET_TRIPLE=aarch64-apple-darwin cargo xtask prepare-binaries` (builds the embedded CLI into `resources/cli/`); codesign the cloudsync dylib with the `apple_cert` identity.
3. `cargo build --locked --release --target aarch64-apple-darwin` in `apps/desktop-gpui` with `ANARLOG_CHANNEL=stable`, `CARGO_PROFILE_RELEASE_DEBUG=line-tables-only`, `VITE_API_URL`, `VITE_APP_VERSION`. No PostHog/Sentry/Supabase (§7).
4. `bundle.py bundle --channel stable --bundles app,dmg --team-id $APPLE_TEAM_ID` with the Apple signing/notarization vars and `TAURI_SIGNING_PRIVATE_KEY` + `_PASSWORD` (`updater-core`'s signer still reads the `TAURI_` names). No `--meeting-helpers`, same as upstream.
5. Locate exactly one DMG, one `.app.tar.gz` and its `.sig`; notarize + staple the DMG (`macos_notarize_dmg`).
6. Verify: `stapler validate`, `bundle.py verify --team-id`, `scripts/verify-packaged-cli.py`, and `verify-updater-signature` against `desktop.conf.stable-macos.json` (the fork pubkey).
7. Stage DMG + `.app.tar.gz` + `.sig` into `dist/` and upload as workflow artifact `desktop` (`retention-days: 1`, `if-no-files-found: error`).

### `cli` (matrix, needs `prepare`, skipped unless `skip == 'false' && cli-changed == 'true'`)

Three runners producing four binaries, each checked out at `ref: needs.prepare.outputs.sha`:

| Runner | Targets built | Native target (smoke-tested) |
|---|---|---|
| `ubuntu-22.04` | `x86_64-unknown-linux-gnu` | same |
| `ubuntu-22.04-arm` | `aarch64-unknown-linux-gnu` | same |
| `macos-26` | `aarch64-apple-darwin` **and** `x86_64-apple-darwin` | `aarch64-apple-darwin` |

The macOS runner builds both Apple targets in the same job. The `rust_install` composite action's `platform: macos` installs both Apple targets, so no dedicated Intel macOS runner is needed.

**Linux binaries build on `ubuntu-22.04`, not `24.04`.** This is the sharpest footgun in this job. Building on 24.04 pins the binary's glibc symbol floor to `GLIBC_2.39` (GCC 13+ emits `__isoc23_*` symbols), which then refuses to run on Ubuntu 22.04, Debian 12, and RHEL 9. `ubuntu-22.04` gives a `GLIBC_2.35` floor instead. I measured this: a 24.04-built binary required `GLIBC_2.39`. A `Verify glibc floor` step (Linux runners only) runs `objdump -T` over the built binary and hard-fails if the highest `GLIBC_*` symbol found exceeds `2.35`, specifically to catch a future "modernize the runner label" edit. **Do not change these runner labels without re-verifying this.**

Per matrix leg: `cargo build --locked --release -p anarlog-cli --target <target>` for each target in the leg; smoke test the native binary only (mirrors `cli_ci.yaml`: `--help`, `--version`, `meetings --help`, `mcp --help`, `doctor` against a missing DB reports `"ready": false`, `meetings list --limit 0` reports `"code": "invalid_arguments"`; the cross-built binary can't run on the build host, so the only check on it is that the build succeeded); package each target as `dist/anarlog-cli-<target>.tar.gz` + `sha256sum`; upload as artifact `cli-<native-target>` (`retention-days: 1`, `if-no-files-found: error`).

Skip rationale: each binary is ~24 MiB and upstream ships near-daily, so rebuilding and re-uploading identical bytes every night wastes ~100 MB of release storage per night plus four runner jobs for no behavior change. A missing tap/formula/fingerprint comment is always treated as "changed" so the whole thing self-bootstraps on first run. Force a rebuild regardless of the fingerprint with the `force_cli` `workflow_dispatch` input.

### `publish` (ubuntu-24.04, needs `[prepare, desktop, cli]`)

Runs when `prepare` didn't skip, `desktop` succeeded, and `cli` either succeeded or was skipped (`if: always() && ...` is required because a skipped `cli` would otherwise make this job's default `needs`-success check treat it as not-run).

1. Checkout at `needs.prepare.outputs.sha`; `actions/download-artifact` with no `name:` filter, pulling every upstream job's artifacts into `artifacts/`, including `prepare`'s `cli-notes` artifact at `artifacts/cli-notes/cli-notes.md`.
2. Collect the DMG, `.app.tar.gz`, `.app.tar.gz.sig`, and any `anarlog-cli-*.tar.gz` into `dist/`. When `cli` ran, this means the CLI tarballs ship as GitHub release assets directly, in addition to going to the Homebrew tap in step 6. The `-name` filter only matches those four asset shapes, so `cli-notes.md` is never picked up as a release asset.
3. Generate `dist/latest.json` via `node fork/latest-json.mjs --version "$VERSION" --sig-file "$SIG" --url "<tarball release URL>"`.
4. Compose human-readable release notes (`notes.md`): a link to upstream's release notes (probes `packages/changelog/content/desktop/<version>.md` on `raw.githubusercontent.com`, since that file lags the tag by hours, falling back to the `desktop_v<version>` release page); DMG install instructions (delete `/Applications/Anarlog.app` first because the two builds share a bundle identifier; arm64 only; expect mic / system-audio re-prompts since the signing Team ID differs from upstream's); `brew install dave-atx/anarlog/anarlog-cli` for the CLI, followed by a generated "CLI changes since `<prev>`" subsection (the `cli-notes.md` bullets from `prepare`, or one line saying the CLI is unchanged when `cli-changed != 'true'` or notes are empty); and links to upstream and `FORK.md`.
5. `gh release create fork_v$VERSION --notes-file notes.md dist/*` ships every asset collected in step 2. Version is upstream's verbatim (e.g. `1.4.16`); semver build metadata (`1.4.16+fork.2`) is ignored in precedence, so fork-only rebuilds of the same upstream version must be installed by hand. Also available at `releases/latest/download/latest.json` for the updater.
6. **Bump Homebrew tap** (only if `needs.cli.result == 'success'`; a skipped or failed `cli` leaves the tap formula untouched): compute sha256 for all four `anarlog-cli-*.tar.gz`, clone `dave-atx/homebrew-anarlog` using `secrets.TAP_PUSH_TOKEN`, write a fully generated `Formula/anarlog-cli.rb` (carries a "Generated by fork-release.yml. Do not edit by hand." header, `on_macos`/`on_linux` × `on_arm`/`on_intel` blocks pointing at this release's assets and their sha256 sums, one `# cli-fingerprint: <hash>` comment line carrying this run's fingerprint, `version` tracking upstream's app version), stage + commit only if the formula content changed, push to `main`. **No cask:** the tap ships the CLI only, on purpose.

If `TAP_PUSH_TOKEN` is missing or wrong, step 6 fails, but step 5 has already run, so the release still publishes.

### GitHub repo setup (one-time)

```sh
# Make `fork` the default branch (required for `schedule` to fire)
gh repo edit dave-atx/anarlog --default-branch fork
# Enable Actions on the fork + enable the workflow
# (scheduled workflows are disabled by default in forks of public repos)
gh workflow enable fork-release.yml
```

Disable inherited workflows server-side (no git changes, since deleting the files would conflict on every rebase):

```sh
gh api /repos/dave-atx/anarlog/actions/workflows --paginate \
  --jq '.workflows[] | select(.path != ".github/workflows/fork-release.yml") | .id' \
  | xargs -I{} gh api -X PUT /repos/dave-atx/anarlog/actions/workflows/{}/disable
```

Re-run after any rebase that adds new upstream workflow files. Notable inherited triggers: `workflow_dispatch`-only (`desktop_cd`, `desktop_publish`, etc; harmless), `push`/`pull_request` (`desktop_ci`, `fmt`, `lint`, `zizmor`, etc; these fire on fork activity), daily `schedule` (`desktop_ci`, `mobile_ci`, `pro_api_e2e`; the last fails without `INFISICAL_*_TOKEN`), `issue_comment` (`command_dispatcher`, `opencode`), plus org-only deploy workflows (`bot_cd`, `slack_internal_cd`, `openstatus`). **Do not delete these files in git.**

Repository secrets / variables:

| Name | Kind | Value |
|---|---|---|
| `APPLE_CERTIFICATE` | secret | base64 `.p12` Developer ID cert |
| `APPLE_CERTIFICATE_PASSWORD` | secret | `.p12` password |
| `KEYCHAIN_PASSWORD` | secret | temporary keychain password |
| `APPLE_ID`, `APPLE_PASSWORD` (app-specific), `APPLE_TEAM_ID` | secrets | notarization |
| `TAURI_SIGNING_PRIVATE_KEY` | secret | contents of `fork/updater.key` (not a path) |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | secret | key password (must be **non-empty**, since GitHub rejects empty secret values; see §9) |
| `VITE_API_URL` | variable | `https://api.anarlog.so` |
| `FORK_PUSH_TOKEN` | secret | fine-grained PAT, Contents RW + Workflows RW on `dave-atx/anarlog`, no expiration. Used by `prepare`'s checkout and push. GitHub blocks the default `GITHUB_TOKEN` from pushing any diff that touches `.github/workflows/*`, which trips whenever upstream edits its own workflow files and the nightly rebase carries that onto `fork` |
| `TAP_PUSH_TOKEN` | secret | fine-grained PAT, Contents RW on `dave-atx/homebrew-anarlog` only, for the tap bump in `publish`. `FORK_PUSH_TOKEN` is scoped to this repo and cannot push there; without `TAP_PUSH_TOKEN` the tap bump step fails but the rest of the release still succeeds |

First run via `workflow_dispatch` before trusting the cron. Public-repo crons auto-disable after 60 days without repo activity; the force-push on each new release should keep it alive.

## 9. Updater keypair

The existing fork key (generated with the Tauri-era `tauri signer generate -w fork/updater.key`) stays valid: `updater-core` signs and verifies the same minisign format and still reads `TAURI_SIGNING_PRIVATE_KEY` / `_PASSWORD`. To rotate, generate a password-protected minisign key with any Tauri CLI (`npx @tauri-apps/cli@2 signer generate -w fork/updater.key`) or `minisign -G`, then:

- Put the private key **contents** into `TAURI_SIGNING_PRIVATE_KEY` and the password into `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` (the contents form; the `_PATH` variant didn't work under the old Tauri CLI).
- Put the base64 pubkey into `updater.pubkey` in `apps/desktop-gpui/packaging/config/desktop.conf.stable-macos.json`. Installed builds only accept updates signed by the key they were compiled with, so rotating strands existing installs until they're reinstalled by hand.
- Never commit `fork/updater.key`; it is gitignored via `fork/.gitignore`.

## 10. Helper scripts

| Script | Purpose |
|---|---|
| `fork/update.sh` | Local rebase helper. Fetches `upstream --tags`, resolves newest `desktop_v*`, rebases `fork` onto it, aborts with a clear message on conflict |
| `fork/latest-json.mjs` | Emits the static updater manifest (Tauri format, read by `updater-core`) from the `.app.tar.gz.sig` contents; invoked from the `publish` job (§8) |
| `fork/cliff.toml` | `git-cliff` config for the CLI-changes release notes: one bullet per commit message, upstream `(#1234)` refs linked to the upstream PR. Scope (`--include-path`) is passed on the command line by `prepare`'s CLI-notes step, see §8 |

## 11. Telemetry and upstream hosts baked into the app

- Sentry (`telemetry/sentry.rs`) and PostHog (`telemetry/analytics.rs`) are both `option_env!` in the GPUI app and compile out when unset, as fork CI leaves them.
- Model downloads (unauthenticated, no billing token, not env-configurable) come from fastrepl-hosted storage (`crates/local-model`, `crates/am`, Soniqo's model fetch). Soft dependency: if fastrepl pulls those, local model downloads break for the fork too.
- Hardcoded and not env-configurable: the bundled changelog (`workspace/changelog.rs`, points at upstream, which is correct since the fork ships upstream code), `anarlog.so` web links, docs links to `docs.anarlog.so`.
- Cloud API calls go to `VITE_API_URL` and fail without sign-in.

## 12. Troubleshooting

- `cargo: command not found` in non-interactive shells → `export PATH="$HOME/.cargo/bin:$PATH"`.
- `SDKROOT` missing for macOS builds → `export SDKROOT="$(xcrun --sdk macosx --show-sdk-path)"`.
- DMG bundling via Finder AppleScript needs Automation permission; use `--bundles app` locally to skip it.
- Local `bundle.py --no-sign` builds are unsigned; ad-hoc sign with `codesign --force --deep --sign - "Anarlog.app"` if macOS refuses to launch them.
- Generated churn after rebases: `git checkout -- <file>` (§7).
- Argmax / GGUF models unavailable: same in upstream builds (§3); use Soniqo / Apple Speech.
- First launch re-prompts mic / system-audio TCC and orphans Keychain items. Expected after the Team ID change (§5).
- `pnpm fmt:check` reports ~67 Swift failures on Linux ("Cannot start formatter"). They come from the macOS-only `swift format` via `dprint`; the files are fine.
- If no new `desktop_v*` release appears, verify cron is still enabled (forks disable `schedule` by default; public crons auto-disable after 60 days of inactivity) and that `fork` is still the default branch. Manual fallback: `gh workflow run fork-release.yml` or a `repository_dispatch` from another repo. Cron is verified end to end; it has fired successfully at least three times, producing `fork_v1.4.15` (2026-08-30), `fork_v1.4.16` (2026-09-02), and `fork_v1.4.17` (2026-09-03).

## 13. Risks and maintenance notes

- Cron prerequisites: `schedule` only fires from the default branch, is disabled by default in forks of public repos, and auto-disables after 60 days inactivity. Verify it fires after enabling.
- Fork-only rebuilds of the same upstream version cannot ship through the updater (version is upstream's verbatim; semver build metadata is ignored in precedence), so install those by hand.
- `account.rs` and `desktop.conf.stable-macos.json` are where conflicts will come from; `rerere` absorbs repeats. If upstream restructures `Account`, redo the §2 analysis (grep every `is_pro` / `is_paid` caller) instead of force-fitting the old diff. Upstream already moved the gate once, from the Tauri `billing-context.ts` to GPUI in 2.0.4.
- The ungating patch is publicly readable. MIT permits this (my accepted tradeoff for free macOS runners and auth-free assets).
- Upstream ships near-daily (`desktop_v1.4.0` 2026-08-01 → `v1.4.15` 2026-08-29), so expect a build and update toast most days. The hourly poll picks a release up within roughly an hour of upstream tagging it (plus GitHub's cron delay), and each no-op poll is a few seconds of `ubuntu-slim`.

## 14. Licensing

Repo root `LICENSE` is MIT, `Copyright (c) 2023-present Fastrepl, Inc.` `LICENSING.md` splits: `enterprise/**` is under `LICENSE.enterprise` (separate commercial license), everything else is MIT. `enterprise/` is its own Cargo workspace and the desktop app does not depend on it (no `enterprise` reference in `Cargo.toml` or `apps/desktop-gpui/Cargo.toml`), so the entire fork surface is MIT. No `TRADEMARK`/`NOTICE` file and no "you may not remove branding" clause. The CLA in `CONTRIBUTING.md:121` governs contributions back to upstream only. MIT obligation is retaining the `LICENSE` text.

## 15. First-build verification checklist

- [ ] `cargo test --locked --lib product::account` passes in `apps/desktop-gpui`
- [ ] `desktop` job's `verify-updater-signature` step passes against `desktop.conf.stable-macos.json` (fork pubkey)
- [ ] DMG is notarized and stapled (`xcrun stapler validate`), `spctl -a -t open --context context:primary-signature` accepts it
- [ ] `latest.json` resolves at `releases/latest/download/latest.json` without auth
- [ ] Release carries all **four** desktop assets (DMG, `.app.tar.gz`, `.app.tar.gz.sig`, `latest.json`) and `latest.json`'s `url` points at the `.app.tar.gz`, not the DMG
- [ ] CI-built DMG (not just a local build) shows Dictionary, Automations, Templates, dictation, and variable playback speed with no paywall while signed out, and transcription stays on the local provider (not switched to Anarlog cloud)
- [ ] First launch: mic/system-audio re-prompts (expected) and existing notes database loads intact
- [ ] Sync shows "Sign in to use cloud sync" (inert, not crashed)
- [ ] On-device STT works via Soniqo or Apple Speech (Argmax models show as unavailable, §3)
- [ ] Second run against a newer upstream tag delivers an in-app update
- [ ] On a `cli-changed` run, all four `anarlog-cli-<target>.tar.gz` assets (Linux x86_64/aarch64, macOS aarch64/x86_64) are attached to the release
- [ ] `brew install dave-atx/anarlog/anarlog-cli` succeeds and `anarlog --version` runs, on both a Linux and a macOS host
- [ ] Tap formula's `# cli-fingerprint:` line matches the fingerprint `prepare` computed for this run (confirms the next run's skip check won't false-positive)

