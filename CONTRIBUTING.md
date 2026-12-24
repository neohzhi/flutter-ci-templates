# Contributing

Reusable workflows here are consumed by every app repo, so changes are high impact.
1. Keep permissions: least-privilege and pin third-party actions by commit SHA.
2. Lint workflows (actionlint) must pass.
3. Release tags/versions should be bumped deliberately; consumers should pin a tag or SHA, not @main.