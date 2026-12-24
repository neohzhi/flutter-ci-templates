# flutter-ci-templates

Reusable GitHub Actions workflows for Flutter apps, kept in one place so all repositories stay consistent.

## Versioning

Apps call these workflows at `@v1`. After a change is verified on `main`, move the tag:

```sh
git tag -f v1 && git push -f origin v1
```

Use `v2` for a change that needs callers to be edited. The default Flutter version is set in the `flutter-version` input of each workflow.

## Workflows

| Workflow | Purpose |
| --- | --- |
| `reusable-android-apk.yml` | Builds, signs, verifies, and publishes a GitHub Release APK when `pubspec.yaml` `version:` changes (or on manual run). |
| `reusable-test.yml` | Runs `flutter pub get`, optional `build_runner` codegen, `dart format --set-exit-if-changed`, `flutter analyze`, and `flutter test`. |
| `reusable-ios-build-check.yml` | Compiles `flutter build ios --release --no-codesign` on macOS, auto-runs `build_runner` if present, lints `project.pbxproj` and every `PrivacyInfo.xcprivacy` up front, verifies the app privacy manifest is bundled, and optionally verifies a widget extension `.appex` and its bundled privacy manifest. |
| `reusable-legal-pages.yml` | Runs an optional legal docs check command, stages `docs/legal` with a root redirect `index.html`, and deploys to GitHub Pages. |

---

## `reusable-android-apk.yml`

Builds a signed release APK and publishes a GitHub Release, **only when the top-level `version:` in `pubspec.yaml` changes** (or on a manual run).

| `pubspec.yaml` | Tag | Release title | Assets |
| --- | --- | --- | --- |
| `version: 1.0.1+2` | `v1.0.1` | `my_app v1.0.1` | `my_app-v1.0.1.apk`, `SHA256SUMS.txt` |

- Release notes are auto-generated from merged PRs and commits since the previous release.
- Format, analyze and tests must pass first (`run-tests`, `analyze-args`). If they fail, fix the code and run the workflow manually, because a fix that leaves `pubspec.yaml` unchanged does not trigger a release.
- A version that already has a release is **never overwritten**: the run is skipped with a warning. Set `overwrite-existing: true` to rebuild it deliberately.
- By default only the version name counts (`1.0.1+2` to `1.0.1+3` does not release). Set `ignore-build-number: false` to release on build-number bumps too.

### Caller example

```yaml
name: Release APK

on:
  push:
    branches: [main]
    paths: [pubspec.yaml]
  workflow_dispatch:

permissions:
  contents: write
  actions: write # optional: enables old-run cleanup

jobs:
  release:
    uses: neohzhi/flutter-ci-templates/.github/workflows/reusable-android-apk.yml@v1
    with:
      app-name: my_app
      overwrite-existing: ${{ github.event_name == 'workflow_dispatch' }}
    secrets:
      KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
      KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
      KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
      KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
      ENV_FILE: ${{ secrets.ENV_FILE }} # optional
```

---

## `reusable-test.yml`

```yaml
name: Test

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: test-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    uses: neohzhi/flutter-ci-templates/.github/workflows/reusable-test.yml@v1
```

Optional inputs: `flutter-version`, `format-paths` (default `lib test`), `analyze-args`, `test-args`, `run-build-runner` (default `true`).
Optional secret: `ENV_FILE`.

---

## `reusable-ios-build-check.yml`

```yaml
name: iOS build check

on:
  pull_request:
    paths:
      - "ios/**"
      - "pubspec.yaml"
      - ".github/workflows/ios-build-check.yml"
  push:
    branches: [main]
    paths:
      - "ios/**"
      - "pubspec.yaml"
      - ".github/workflows/ios-build-check.yml"
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ios-build-check-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    uses: neohzhi/flutter-ci-templates/.github/workflows/reusable-ios-build-check.yml@v1
    with:
      widget-extension: MyWidgetsExtension.appex # optional
```

Optional inputs: `flutter-version`, `widget-extension`, `build-args`.
Optional secrets: `ENV_FILE`, `MAPBOX_DOWNLOADS_TOKEN`.

---

## `reusable-legal-pages.yml`

```yaml
name: Deploy Legal Pages

on:
  push:
    branches: [main]
    paths:
      - "docs/legal/**"
      - "lib/features/legal/**"
      - "tool/generate_legal_docs.py"
      - ".github/workflows/pages.yml"
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  deploy:
    uses: neohzhi/flutter-ci-templates/.github/workflows/reusable-legal-pages.yml@v1
    with:
      site-title: "My App — Legal"
      check-command: "python3 tool/generate_legal_docs.py --check" # optional
```

Optional inputs: `docs-dir` (default `docs/legal`), `check-command`.

## `reusable-codeql.yml`

CodeQL for Actions, Python, Kotlin and Swift. Turn off CodeQL default setup in each caller.
