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
- Next: validate and push the workflow change, dispatch a Windows run, and check whether it produces the installer artifact.
