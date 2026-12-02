---
name: iq-studio-pr
description: "Use for iQ-Studio pull request drafting: PR title, PR body structure, and choosing the base branch. Apply when the user asks to open, draft, or review a pull request for this repository."
---

# iQ-Studio PR

## Purpose

Use this skill to draft pull requests that match earlier iQ-Studio PRs. Use `iq-studio-commit-log` for commit messages and `iq-studio-changelog` for release notes.

Expected output: a PR title and body ready to submit.

## Title

- Format: `vX.Y.Z: <English sentence>`, where `vX.Y.Z` is the version that the work ships in. If it is unclear, ask; do not invent a version.
- For a normal change, start the sentence with an imperative verb, for example `v1.0.0: Restructure the entry README and the iqs-launcher guide`.
- For a release, use `vX.Y.Z: Release vX.Y.Z`, for example `v1.0.0: Release v1.0.0`.

## Body

Use `###` headings, then one bullet per user-visible idea. Do not list commit hashes.

- Normal change: group bullets under the change type in lowercase, such as `### docs` and `### chore`. Start each bullet with an imperative verb such as Restructure, Fix, Add, or Remove.
- Release, from `dev` to `main` and the release preparation PR into `dev`: use `### Feat`, `### Refactor`, `### Fixes`, and `### Chore`, in that order, and omit empty sections. Start each bullet with a past-tense verb such as Added, Fixed, or Removed. Reuse the wording of the release entry in `docs/changelog.md`.

## Base branch

- Contributions go from a fork's `dev` to `InnoIPA/iQ-Studio` `dev`.
- A release PR goes from `InnoIPA:dev` to `main`. Before it, a release preparation PR with the release body goes from the fork's `dev` to `InnoIPA:dev`.
- If the target is unclear, ask before opening the PR.

## Gotchas

- Do not open or update a pull request without the user's confirmation.
- Do not reuse a branch that already backs an open PR for unrelated work; branch from `upstream/dev` instead.
