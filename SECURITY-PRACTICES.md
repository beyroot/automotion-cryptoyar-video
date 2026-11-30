# Security practices — automotion-cryptoyar-video

This note describes defensive practices for this personal repository. Items under **In place** are based on what is observable in the tree or is a reasonable, standard practice already documented in the project. Items under **Planned** are not claimed as already implemented.

## In place

- `.env.example` exists; publishing credentials are documented as GitHub Actions secrets, not source files.
- `.gitignore` is present. A scheduled workflow (`.github/workflows/daily.yml`) is used for unattended renders.
- Content rules in the README forbid profit promises and label educational charts as illustrative.

## Planned (not yet true in this repository)

The following are intended commitments, not current facts, unless noted otherwise:

- Enable GitHub Dependabot (or equivalent) for dependency alerts and update pull requests
- Enable GitHub Secret Scanning and Push Protection where the plan allows
- Enable Private Vulnerability Reporting on the repository
- Add branch protection on the default branch (no force-push; reviews or status checks as the repo matures)
- Keep `SECURITY.md` current and replace `sbatoueii@gmail.com` with a monitored address
- Prefer least-privilege, environment-scoped tokens (deploy, bot, and cloud API keys) and rotate them if they are ever exposed

## Planned hygiene specific to this repository

- Revisit repository visibility. The checked-in README recommended a private repo for automated publishing; the repository is public. Confirm that `clips/` and workflow logs do not contain tokens or unpublished private media.

