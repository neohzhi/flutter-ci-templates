<div align="center">
  <h1>flutter-ci-templates</h1>
  <p>Reusable GitHub Actions workflows for Flutter apps, kept in one place so all repositories stay consistent.</p>
  <p>
    <a href="https://github.com/neohzhi/flutter-ci-templates/actions/workflows/validate-workflows.yml"><img src="https://github.com/neohzhi/flutter-ci-templates/actions/workflows/validate-workflows.yml/badge.svg" alt="Validate Workflows" /></a>
    <a href="https://github.com/neohzhi/flutter-ci-templates/actions/workflows/codeql.yml"><img src="https://github.com/neohzhi/flutter-ci-templates/actions/workflows/codeql.yml/badge.svg" alt="CodeQL" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License" /></a>
  </p>
</div>

## Workflows

### Reusable workflows (for callers)

| Workflow | Purpose |
| --- | --- |
| [`reusable-test.yml`](.github/workflows/reusable-test.yml) | Runs `flutter pub get`, optional `build_runner` codegen, `dart format --set-exit-if-changed`, `flutter analyze`, and `flutter test`. |
| [`reusable-android-build-check.yml`](.github/workflows/reusable-android-build-check.yml) | Compiles a debug APK on `ubuntu-24.04` (Java 21 + Gradle cache, no signing secrets) to catch Android build regressions early. |
| [`reusable-android-apk.yml`](.github/workflows/reusable-android-apk.yml) | Runs the test gate (optional), builds/signs/verifies a release APK, and publishes a GitHub Release when `pubspec.yaml` `version:` changes (or on manual run). |
| [`reusable-ios-build-check.yml`](.github/workflows/reusable-ios-build-check.yml) | Compiles `flutter build ios --release --no-codesign` on macOS, lints `project.pbxproj` and `PrivacyInfo.xcprivacy` manifests, and verifies the bundled app (and optional widget extension `.appex`). |
| [`reusable-legal-pages.yml`](.github/workflows/reusable-legal-pages.yml) | Runs an optional legal docs check command, stages `docs/legal` with a root redirect `index.html` and `.nojekyll`, and deploys to GitHub Pages. |
| [`reusable-codeql.yml`](.github/workflows/reusable-codeql.yml) | Runs CodeQL for `actions`, `python`, `java-kotlin`, and `swift` (with full Flutter builds for compiled languages). |

### Repository maintenance workflows

| Workflow | Purpose |
| --- | --- |
| [`validate-workflows.yml`](.github/workflows/validate-workflows.yml) | Runs SHA-256-verified `actionlint` (`1.7.7`) on all workflow files. |
| [`codeql.yml`](.github/workflows/codeql.yml) | Runs `reusable-codeql.yml` on this repository for `["actions"]` on push, PR, manual run, and weekly schedule. |

---

## Versioning

Apps call these workflows at `@v1` (currently tagged alongside `v1.1.0`). After a change is verified on `main`, move the `v1` tag:

```sh
git tag -f v1 && git push -f origin v1
```

Use `v2` for breaking changes that require callers to be edited. The default `flutter-version` across Flutter workflows is `3.50.4`; bump it in each workflow to upgrade callers together.

---

## `reusable-test.yml`

Runs formatting, static analysis, and tests on `ubuntu-24.04`. Automatically detects `build_runner` in `pubspec.yaml` and runs codegen before checks when `run-build-runner` is `true`.

| Kind | Name | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| Input | `flutter-version` | No | `'3.50.4'` | Flutter version to install (`stable` channel). |
| Input | `format-paths` | No | `'lib test'` | Space-separated paths passed to `dart format`. |
| Input | `analyze-args` | No | `''` | Extra flags for `flutter analyze` (e.g. `--no-fatal-infos`). |
| Input | `test-args` | No | `''` | Extra flags for `flutter test`. |
| Input | `run-build-runner` | No | `true` | Auto-runs `build_runner` when listed in `pubspec.yaml`. |
| Secret | `ENV_FILE` | No | — | Restored to `.env` for the run and always deleted afterward. |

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

---

## `reusable-android-build-check.yml`

Compiles `flutter build apk --debug` on `ubuntu-24.04` with Java 21 (Temurin) and Gradle caching to prove Gradle, AGP, Kotlin, and plugins still build—without requiring signing secrets. Drops any machine-specific `org.gradle.java.home=` entry from `android/gradle.properties`.

| Kind | Name | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| Input | `flutter-version` | No | `'3.50.4'` | Flutter version to install. |
| Input | `build-args` | No | `''` | Extra flags passed to `flutter build apk --debug`. |
| Input | `run-build-runner` | No | `true` | Auto-runs `build_runner` when listed in `pubspec.yaml`. |
| Secret | `ENV_FILE` | No | — | Restored to `.env` and always deleted afterward. |

```yaml
name: Android build check

on:
  pull_request:
    paths:
      - "android/**"
      - "pubspec.yaml"
      - ".github/workflows/android-build-check.yml"
  push:
    branches: [main]
    paths:
      - "android/**"
      - "pubspec.yaml"
      - ".github/workflows/android-build-check.yml"
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: android-build-check-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    uses: neohzhi/flutter-ci-templates/.github/workflows/reusable-android-build-check.yml@v1
```

---

## `reusable-android-apk.yml`

Builds a signed release APK on `ubuntu-24.04` (Java 21) and publishes a GitHub Release **only when the top-level `version:` in `pubspec.yaml` changes** (or on `workflow_dispatch`).

| `pubspec.yaml` | Tag | Release title | Assets |
| --- | --- | --- | --- |
| `version: 1.0.1+2` | `v1.0.1` | `my_app v1.0.1` | `my_app-v1.0.1.apk`, `SHA256SUMS.txt` |

- Supports multi-APK builds (`--split-per-abi`) and flavors, verifies signatures with `apksigner` (rejecting unsigned or Android Debug fallback APKs), and writes `SHA256SUMS.txt`.
- Release notes are auto-generated from merged PRs and commits since the previous release.
- Format, analyze, and tests must pass first when `run-tests` is `true`. If they fail, fix the code and run the workflow manually (a fix that leaves `pubspec.yaml` unchanged does not trigger a release).
- Existing releases are **never overwritten** by default (skipped with a warning); set `overwrite-existing: true` to rebuild and replace assets deliberately.
- By default only the version name counts (`1.0.1+2` → `1.0.1+3` does not release); set `ignore-build-number: false` to include the build number (`v1.0.1-b3`).
- Always removes decoded keystore, `android/key.properties`, and `.env` from the runner when finished.

| Kind | Name | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| Input | `app-name` | Yes | — | Prefix for release title and APK filename. |
| Input | `flutter-version` | No | `'3.50.4'` | Flutter version to install. |
| Input | `build-args` | No | `''` | Extra flags for `flutter build apk --release`. |
| Input | `tag-prefix` | No | `''` | Prefix for the release tag (e.g. `dev-` → `dev-v1.2.3`). |
| Input | `prerelease` | No | `false` | Publish as a pre-release. |
| Input | `overwrite-existing` | No | `false` | Rebuild and replace an existing release for this version. |
| Input | `ignore-build-number` | No | `true` | Ignore `+build` changes when detecting bumps and naming tags/APKs. |
| Input | `run-tests` | No | `true` | Run `reusable-test.yml` before building. |
| Input | `analyze-args` | No | `''` | Extra flags passed to `flutter analyze` in the test gate. |
| Input | `cleanup-old-runs` | No | `true` | Delete older completed runs of the calling workflow (requires `actions: write`). |
| Secret | `KEYSTORE_BASE64` | Yes | — | Base64-encoded release keystore. |
| Secret | `KEYSTORE_PASSWORD` | Yes | — | Keystore password. |
| Secret | `KEY_ALIAS` | Yes | — | Signing key alias. |
| Secret | `KEY_PASSWORD` | Yes | — | Signing key password. |
| Secret | `ENV_FILE` | No | — | Optional `.env` contents. |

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

## `reusable-ios-build-check.yml`

Compiles `flutter build ios --release --no-codesign` on `macos-latest`, runs `plutil -lint` on `ios/Runner.xcodeproj/project.pbxproj` and every `PrivacyInfo.xcprivacy` (depth ≤ 2 under `ios/`), auto-runs `build_runner` if listed in `pubspec.yaml`, verifies the app's bundled `PrivacyInfo.xcprivacy` (when present in source), and optionally checks a widget extension `.appex` and its privacy manifest inside `Runner.app/PlugIns/`.

| Kind | Name | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| Input | `flutter-version` | No | `'3.50.4'` | Flutter version to install. |
| Input | `widget-extension` | No | `''` | Optional `.appex` bundle name expected under `Runner.app/PlugIns/`. |
| Input | `build-args` | No | `''` | Extra flags passed to `flutter build ios`. |
| Secret | `ENV_FILE` | No | — | Restored to `.env` and always deleted afterward. |
| Secret | `MAPBOX_DOWNLOADS_TOKEN` | No | — | Written to `~/.netrc` (`chmod 600`) for Mapbox SDK downloads and always deleted afterward. |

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
    secrets:
      ENV_FILE: ${{ secrets.ENV_FILE }} # optional
      MAPBOX_DOWNLOADS_TOKEN: ${{ secrets.MAPBOX_DOWNLOADS_TOKEN }} # optional
```

---

## `reusable-legal-pages.yml`

Runs an optional freshness check, stages `docs-dir` into `_site/legal` with `.nojekyll` and a root redirect `index.html` using `site-title`, and deploys to the `github-pages` environment. Exposes `page-url` as a workflow output.

| Kind | Name | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| Input | `site-title` | Yes | — | HTML `<title>` for the generated redirect `index.html`. |
| Input | `docs-dir` | No | `'docs/legal'` | Path to the static legal HTML directory. |
| Input | `check-command` | No | `''` | Optional shell command to verify legal docs are up to date. |
| Output | `page-url` | — | — | Deployed GitHub Pages URL. |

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

---

## `reusable-codeql.yml`

Replaces GitHub's CodeQL default setup for Flutter repositories. **Turn off CodeQL default setup** in every caller repository before enabling this workflow.

- Runs `swift` on `macos-latest` (manual `xcodebuild` without signing) and all other languages on `ubuntu-24.04`.
- Runs `java-kotlin` with `org.gradle.daemon=false`, `org.gradle.caching=false`, `kotlin.incremental=false`, and `kotlin.compiler.execution.strategy=in-process` so CodeQL observes the full Kotlin compile.
- Cleans up `.env` and `~/.netrc` afterward (`if: always()`).

| Kind | Name | Required | Default | Notes |
| --- | --- | --- | --- | --- |
| Input | `languages` | No | `'["actions","python","java-kotlin","swift"]'` | JSON array of CodeQL languages to analyze. |
| Input | `flutter-version` | No | `'3.50.4'` | Flutter version to install for `java-kotlin`/`swift`. |
| Secret | `ENV_FILE` | No | — | Optional `.env` contents. |
| Secret | `MAPBOX_DOWNLOADS_TOKEN` | No | — | Optional Mapbox downloads token for `~/.netrc`. |

```yaml
name: CodeQL

on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "17 3 * * 1"
  workflow_dispatch:

permissions:
  actions: read
  contents: read
  security-events: write

concurrency:
  group: codeql-${{ github.ref }}
  cancel-in-progress: true

jobs:
  codeql:
    uses: neohzhi/flutter-ci-templates/.github/workflows/reusable-codeql.yml@v1
    with:
      languages: '["actions","python","java-kotlin","swift"]'
    secrets:
      ENV_FILE: ${{ secrets.ENV_FILE }} # optional
      MAPBOX_DOWNLOADS_TOKEN: ${{ secrets.MAPBOX_DOWNLOADS_TOKEN }} # optional
```

---

## License & Contributing

Licensed under the [MIT License](LICENSE). See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [SECURITY.md](SECURITY.md).
