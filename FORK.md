# anarlog fork (dave-atx)

This is [dave-atx/anarlog](https://github.com/dave-atx/anarlog), a personal long-lived fork of [fastrepl/anarlog](https://github.com/fastrepl/anarlog) (native desktop meeting-notes app, formerly hyprnote).

**What's different from upstream:** local, on-device Pro-gated features (custom dictionary, automation workflows, custom summary templates, dictation, auto-starting scheduled meetings, variable playback speed) are unlocked without a subscription, and the build includes a few of my bug fixes that are still waiting in upstream pull requests. Everything else tracks upstream verbatim, including the cloud / hosted features, which stay inert without upstream's services. Details are in [fork/README.md](fork/README.md).

## Install the desktop app

| Step | Detail |
|---|---|
| Platform | macOS, Apple Silicon (arm64) only. No Intel, no Linux, no Windows desktop build. |
| Before installing | Delete `/Applications/Anarlog.app` if the official app is installed. The fork keeps upstream's bundle identifier and app name, so the two collide and must not coexist. |
| Download | Latest DMG from [github.com/dave-atx/anarlog/releases/latest](https://github.com/dave-atx/anarlog/releases/latest). Grab `Anarlog_<version>_aarch64.dmg` and ignore `Anarlog.app.tar.gz`, its `.sig`, and `latest.json`; those are for the updater. |
| Gatekeeper | The DMG is signed with a Developer ID and notarized, so it opens without warnings. |
| First launch | macOS re-prompts for microphone and system-audio permission, and any Keychain items from the official app are unreadable. Both are expected: the fork signs with a different Team ID than upstream, and macOS keys Keychain / TCC to the Team ID rather than the bundle ID. Your existing notes database is unaffected. |
| Updates | Automatic after install, from the fork's own updater endpoint. No manual re-download needed. |

## Install the CLI

The `anarlog` CLI is unmodified upstream MIT code, built for platforms upstream doesn't publish binaries for (Linux arm64/x86_64, macOS arm64/x86_64), via the tap [dave-atx/homebrew-anarlog](https://github.com/dave-atx/homebrew-anarlog):

```sh
brew install dave-atx/anarlog/anarlog-cli
brew upgrade   # later
```

The CLI ships `anarlog meetings`, `anarlog mcp` (an MCP server for agents), `anarlog proposals`, `anarlog auth`, and `anarlog doctor`. It's also bundled inside the macOS app; the tap is for Linux boxes and anyone who wants the CLI standalone.

There is no Homebrew cask for the desktop app. Upstream's official cask (`brew install --cask anarlog`) installs upstream's build, not this fork.

## More

- Maintaining or building this fork: [fork/README.md](fork/README.md), the full handoff for maintainers and coding agents.
- The real, official project: [fastrepl/anarlog](https://github.com/fastrepl/anarlog).
