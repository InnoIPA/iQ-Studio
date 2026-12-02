---
name: iq-studio-pr
description: "Use for iQ-Studio pull request drafting: PR title, PR body structure, and choosing the base branch. Apply when the user asks to open, draft, or review a pull request for this repository."
---

# iQ-Studio PR

## Purpose

Use this skill to draft pull requests that match earlier iQ-Studio PRs. Use `iq-studio-commit-log` for commit messages and `iq-studio-changelog` for release notes.

Expected output: a PR title and body ready to submit.

## Title

- Format: `vX.Y.Z: <English sentence>`, for example `v1.0.0: Restructure the entry README and the iqs-launcher guide`.
- Use the version that the work ships in. If it is unclear, ask; do not invent a version.
- Release PRs from `dev` to `main` use `vX.Y.Z: Release vX.Y.Z`.

## Body

- Group bullets under headings named after the change type, such as `### docs` and `### chore`. Release PRs use `### Feat`, `### Refactor`, `### Fixes`, and `### Chore`, matching `docs/changelog.md`.
- One bullet per user-visible idea. Start with a past-tense verb such as Added, Fixed, Removed, or Corrected.
- Do not list commit hashes.

## Base branch

- Contributions go from a fork's `dev` to `InnoIPA/iQ-Studio` `dev`.
- A release PR goes from `dev` to `main`.
- If the target is unclear, ask before opening the PR.

## Gotchas

- Do not open or update a pull request without the user's confirmation.
- Do not reuse a branch that already backs an open PR for unrelated work; branch from `upstream/dev` instead.
