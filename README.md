# NixxTech — Org-Wide GitHub Templates

This repository provides default **issue templates** and a **pull request template** for all NixxTech repositories.

GitHub automatically uses these templates as fallbacks in any NixxTech repo that doesn't define its own `.github/` directory.

## What's in here

| File | Purpose |
|------|---------|
| `.github/PULL_REQUEST_TEMPLATE.md` | Default PR template — enforces "What / Why / How to Test / Checklist" |
| `.github/ISSUE_TEMPLATE/bug_report.md` | Structured bug report |
| `.github/ISSUE_TEMPLATE/feature_request.md` | Feature request with acceptance criteria |
| `.github/ISSUE_TEMPLATE/epic.md` | Epic template for cross-issue tracking |
| `.github/ISSUE_TEMPLATE/config.yml` | Blank issues disabled; links to engineering standards |

## Engineering Standards

All NixxTech projects follow the master engineering standards:

**[shared-configs/standards/CONTRIBUTING.md](https://github.com/NixxTech/shared-configs/blob/main/standards/CONTRIBUTING.md)**

Topics covered: issue tracking, Conventional Commits, PR standards, code comment rules, branching, testing, SemVer.

## Updating templates

Edit files in this repo. Changes take effect immediately across all NixxTech repositories.

> **Note:** Repos with their own `.github/` directory override these org-level templates.
