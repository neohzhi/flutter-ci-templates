# flutter-ci-templates

Reusable GitHub Actions workflows for Flutter apps.

## `reusable-android-apk.yml`

Builds a signed release APK and publishes a GitHub Release,
**only when the top-level `version:` in `pubspec.yaml` changes** (or on a manual run).

| `pubspec.yaml` | Tag | Release title | Assets |
| --- | --- | --- | --- |
| `version: 1.0.1+2` | `v1.0.1` | `my_app v1.0.1` | `my_app-v1.0.1.apk`, `SHA256SUMS.txt` |

- Release notes are auto-generated from merged PRs and commits since the previous release.
- A version that already has a release is **never overwritten**: the run is skipped with a
  warning. Set `overwrite-existing: true` to rebuild it deliberately.
- Editing other parts of `pubspec.yaml` starts a run, but the build is skipped.
- By default only the version name counts. `1.0.1+2` to `1.0.1+3` does not release.
  Set `ignore-build-number: false` to release on build-number bumps too
  (tag `v1.0.1-b3`, APK `my_app-v1.0.1-b3.apk`).

### Caller workflow

```yaml
name: Release APK

on:
  push:
    branches: [main]
    paths: [pubspec.yaml]
  workflow_dispatch:

permissions:
  contents: write
  actions: write   # optional: enables old-run cleanup

jobs:
  release:
    uses: neohzhi/flutter-ci-templates/.github/workflows/reusable-android-apk.yml@main
    with:
      app-name: my_app
    secrets:
      KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
      KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
      KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
      KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
      ENV_FILE: ${{ secrets.ENV_FILE }}   # optional
```

### Inputs

| Input | Default | Purpose |
| --- | --- | --- |
| `app-name` | required | APK filename prefix and release title |
| `flutter-version` | latest stable | Pin a Flutter version |
| `build-args` | empty | Extra `flutter build apk` flags |
| `tag-prefix` | empty | Release tag prefix (`dev-` gives `dev-v1.0.1`) |
| `prerelease` | `false` | Publish as a pre-release instead of a regular release |
| `overwrite-existing` | `false` | Rebuild and replace a version that already has a release |
| `ignore-build-number` | `true` | Only the version name triggers a release |
| `cleanup-old-runs` | `true` | Delete older completed runs of the caller workflow |

### Requirements

- `pubspec.yaml` at the repo root with `version: x.y.z` or `x.y.z+n`.
- `android/app/build.gradle(.kts)` reads `android/key.properties`
  (`storePassword`, `keyPassword`, `keyAlias`, `storeFile`).
- The four signing secrets set in the calling repo.
