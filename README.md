# flutter-ci-templates

Reusable GitHub Actions workflows for Flutter apps.

## `reusable-android-apk.yml`

Builds a signed release APK and publishes it to a per-version pre-release,
**only when the top-level `version:` in `pubspec.yaml` changes** (or on a manual run).

| Version in `pubspec.yaml` | Release tag | APK |
| --- | --- | --- |
| `1.0.1+2` | `dev-v1.0.1-b2` | `my_app-v1.0.1-b2.apk` |
| `1.0.1` | `dev-v1.0.1` | `my_app-v1.0.1.apk` |

Re-running the same version updates its release in place (APK replaced, tag moved
to the new commit). A new version creates a new tag and release. Editing other
parts of `pubspec.yaml` starts a run, but the build is skipped.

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
| `tag-prefix` | `dev-` | Release tag prefix, keeps dev builds out of production `v*` tags |
| `ignore-build-number` | `false` | Skip builds when only `+N` changes; tag and APK name omit `-bN` |
| `cleanup-old-runs` | `true` | Delete older completed runs of the caller workflow |

### Requirements

- `pubspec.yaml` at the repo root with `version: x.y.z` or `x.y.z+n`.
- `android/app/build.gradle(.kts)` reads `android/key.properties`
  (`storePassword`, `keyPassword`, `keyAlias`, `storeFile`).
- The four signing secrets set in the calling repo.
