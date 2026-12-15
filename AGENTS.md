# AGENTS.md

## Repository scope

- This public repository contains the community-maintained native Android client for Rakazo. The official Expo client remains in [upstream Rakazo](https://github.com/elie222/rakazo).
- Treat the repository root as a standalone Gradle project. Keep pnpm, Turbo, Expo, Electron, web, and server code out of this repository.
- Keep tracked files free of credentials, private URLs, personal data, generated builds, and local configuration.

## Product and architecture

- Keep API behavior compatible with upstream Rakazo's public RPC contracts. Put transport and JSON translation in `app/src/main/java/com/rakazo/app/network`.
- Keep orchestration, authorization, validation, retries, and provider behavior on the Rakazo server. The Android app expresses user intent and renders server state.
- Store authenticated sessions through the Android Keystore-backed session boundary. Accept authenticated cleartext traffic only through literal loopback development endpoints.
- Build UI with Jetpack Compose and the fixed Quiet Instrument theme. Agent identity colors and dark surfaces are product semantics, so keep dynamic color disabled.
- Reuse existing Compose components and preserve the organic-avatar identity algorithm.

## Changes and verification

- Make the smallest complete change on a task branch and preserve unrelated work.
- Keep unit tests deterministic and offline. Add one focused regression test for non-trivial behavior.
- Run `./gradlew lintDebug testDebugUnitTest assembleDebug` before handoff.
- For UI changes, inspect a fresh emulator or device render after the final edit and report any device-only validation still owed.
- Review `git status` and the staged diff before committing or pushing. Push releases, tags, or signed artifacts only when the user explicitly requests them.

<!-- workflow:begin (written by luinbytes/workflow sync.py) -->
## Workflow

Work with pstack, as `~/.agents/AGENTS.md` says. If `~/.local/share/pstack` is missing, as in a cloud session, first run `git clone --depth 1 https://github.com/luinbytes/workflow /tmp/workflow && /tmp/workflow/install.sh`. Stop at a verified pull request: only Lu merges. This repo's values:

- Release and integration branch: `main`. Open PRs against `main`.
- Required CI checks: `Android verify`.
- Changelog: `CHANGELOG.md`.
<!-- workflow:end -->
