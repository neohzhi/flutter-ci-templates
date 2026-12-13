# flutter-ci-templates

Reusable GitHub Actions workflows for Flutter apps.

## `reusable-android-apk.yml`

Builds a signed release APK and publishes it to a rolling `dev-latest` pre-release,
**only when the top-level `version:` in `pubspec.yaml` changes** (or on a manual run).

### Caller workflow

```yaml
name: Build Dev Release APK

on:
  push:
    branches: [main]
    paths: [pubspec.yaml]
  workflow_dispatch:

permissions:
  contents: write
  actions: write   # optional: enables old-run cleanup

jobs:
  build:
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
| `app-name` | required | APK filename prefix |
| `flutter-version` | latest stable | Pin a Flutter version |
| `build-args` | empty | Extra `flutter build apk` flags |
| `release-tag` | `dev-latest` | Rolling release tag |
| `ignore-build-number` | `false` | Skip builds when only `+N` changes |
| `cleanup-old-runs` | `true` | Delete older completed runs of the caller workflow |

### Requirements

- `pubspec.yaml` at the repo root with `version: x.y.z` or `x.y.z+n`.
- `android/app/build.gradle(.kts)` reads `android/key.properties`
  (`storePassword`, `keyPassword`, `keyAlias`, `storeFile`).
- The four signing secrets set in the calling repo.
