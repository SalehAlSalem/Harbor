# Agent handoff

## Current task

Prepare this personal fork to build an installable Harbor version through GitHub Actions.

## Repository state

- Default branch: `beta-branch`.
- App version: `1.0.1` in `package.json` and `src-tauri/tauri.conf.json`.
- The `tauri-build.yml` workflow produces a Windows Shipyard installer as a run artifact. Manual runs can select Windows only. Tag builds retain the existing multi-platform matrix and release publishing behavior.
- The checkout does not contain the extension compat layer. CI declares `HARBOR_CAPSTAN_OPTIONAL=1`, so these builds omit extension support.

## Verification and next step

- Confirmed the local checkout was clean before changes and read the project `AGENTS.md`.
- The first Windows run (49027033976) failed at `Fetch libmpv (Windows)` because the old `Harborofficial/Harbor` download URL returned 404.
- `HarborCommunity/Harbor` serves the pinned `libmpv-2.dll`; `node scripts/fetch-libmpv.mjs` downloaded it locally and passed the script's SHA-256 check.
- The second Windows run (49027634702) passed libmpv and mpv setup, then failed extracting FFmpeg because Git Bash on `windows-latest` has no `unzip`. The Windows workflow now uses PowerShell `Expand-Archive` for that ZIP.
- `pnpm run check` currently fails because `vp` is unavailable after a successful pnpm install. This is a project check setup issue, not a failure reported by the changed files.
- Next: push the FFmpeg extraction fix, rerun the Windows workflow, and verify the installer artifact.
