# actions-templates

Reusable GitHub Actions workflows shared across projects, so a fix or improvement
lands in every consuming repository at once instead of being copy-pasted per repo.

## Workflows

### `multiplatform-release.yml`

Builds an Electron (or similar npm-based) app on macOS/Windows/Linux, and:

- on a `v*` tag push, packages and publishes installers directly to the matching
  GitHub Release (`electron-builder --publish always`)
- on `workflow_dispatch`, packages without publishing and uploads workflow
  artifacts instead, optionally backfilling an existing release via
  `upload_to_release_tag`

#### Usage

```yaml
# .github/workflows/build.yml (in the consuming repo)
name: Build

on:
  push:
    tags:
      - 'v*'
  workflow_dispatch:
    inputs:
      upload_to_release:
        description: 'Existing release tag to upload built assets to (optional)'
        required: false
        type: string

permissions:
  contents: write

jobs:
  build:
    uses: 7thCode/actions-templates/.github/workflows/multiplatform-release.yml@main
    with:
      upload_to_release_tag: ${{ inputs.upload_to_release }}
    secrets:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

All inputs (`node_version`, `package_manager`, `build_command`, `artifact_globs`,
`os_matrix`, `upload_to_release_tag`) are optional and default to the settings used by
[hugging-Loader](https://github.com/7thCode/hugging-loader).

`os_matrix` is a JSON array of runner labels (default: macOS, Windows and Linux).
Set e.g. `os_matrix: '["macos-latest"]'` for an app that only runs on one platform.

macOS signing and notarization are optional. Pass `MAC_CSC_LINK` (base64 `.p12`),
`MAC_CSC_KEY_PASSWORD`, `APPLE_API_KEY_P8` (contents of the `.p8`), `APPLE_API_KEY_ID`
and `APPLE_API_ISSUER` under `secrets:`. When omitted, builds behave as before.

Set `create_draft_release: true` when one release gets several assets (for example
`electron-updater`'s dmg, zip and `latest-mac.yml`), so they land in a single draft.

Pin `@main` to a tag (e.g. `@v1`) once this repo has releases, if a consuming
project needs to freeze the workflow version.

### `tauri-multiplatform-release.yml`

Builds a Tauri 2 app on macOS (universal `.dmg`), Windows (NSIS `.exe`) and Linux
(`.AppImage` and `.deb`), and:

- on a tag push, creates the GitHub Release for the tag (if missing) and uploads the installers
- on `workflow_dispatch`, uploads workflow artifacts instead, optionally backfilling an
  existing release via `upload_to_release_tag`

Expects an npm project whose `tauri` script runs the Tauri CLI (invoked as `npm run tauri -- build`).

```yaml
jobs:
  build:
    uses: 7thCode/actions-templates/.github/workflows/tauri-multiplatform-release.yml@main
    with:
      upload_to_release_tag: ${{ inputs.upload_to_release }}
    secrets:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Optional inputs: `node_version`, `package_manager`, `tauri_dir`, `build_command`.

#### macOS signing and notarization

Optional. Pass all five secrets to get a Developer ID signed and notarized `.app` and `.dmg`;
the job verifies both before publishing. With none of them the build is unsigned (with a
warning), and with only some of them it fails.

| Secret | Value |
| --- | --- |
| `APPLE_CERTIFICATE` | base64 of the "Developer ID Application" certificate and key (`.p12`) |
| `APPLE_CERTIFICATE_PASSWORD` | password of the `.p12` |
| `APPLE_API_ISSUER` | App Store Connect API issuer ID |
| `APPLE_API_KEY_ID` | App Store Connect API key ID |
| `APPLE_API_KEY_P8` | contents of `AuthKey_<id>.p8` |

```yaml
    secrets:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      APPLE_CERTIFICATE: ${{ secrets.APPLE_CERTIFICATE }}
      APPLE_CERTIFICATE_PASSWORD: ${{ secrets.APPLE_CERTIFICATE_PASSWORD }}
      APPLE_API_ISSUER: ${{ secrets.APPLE_API_ISSUER }}
      APPLE_API_KEY_ID: ${{ secrets.APPLE_API_KEY_ID }}
      APPLE_API_KEY_P8: ${{ secrets.APPLE_API_KEY_P8 }}
```

### `rust-ci.yml`

Checks a Cargo workspace on every pull request: `cargo fmt --check`, `cargo clippy`
and `cargo test`, all with `--locked` so an unintended `Cargo.lock` change fails the run.
Clippy warnings are shown but do not fail the run, because the `stable` toolchain floats and
adds lints over time.

```yaml
# .github/workflows/ci.yml (in the consuming repo)
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  ci:
    uses: 7thCode/actions-templates/.github/workflows/rust-ci.yml@main
```

Optional inputs: `os` (default `ubuntu-latest`), `apt_packages` (installed on Linux runners,
e.g. the WebKitGTK packages a Tauri crate needs) and `cache_workspaces` (set it when the cargo
target dir is not `./target`).
