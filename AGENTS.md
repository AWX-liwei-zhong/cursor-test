# AGENTS.md

## Cursor Cloud specific instructions

This repository (`cursor-test`) is a minimal Cursor/agent test fixture, not a product codebase.

- **Contents:** only `README.md` (`# cursor-test`). No application source, package manifests, Docker Compose, or test/lint configs.
- **Services:** none. There is nothing to install, start, lint, test, build, or run.
- **Update script:** `true` (no-op). Do not add `npm install` / language package installs unless dependency manifests are introduced later.
- **Hello-world / E2E:** not applicable until an app or services are added. Validate the checkout by reading `README.md` and confirming `git status` is clean.
- **Other branch note:** `feat/aut-000-feature-flag-weekly-report-a9c3` adds an unrelated `owner-map.md` Slack ID map; it is not required for environment setup on `main`.
