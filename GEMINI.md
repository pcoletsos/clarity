# GEMINI.md

Use [`CONTRIBUTING.md`](./CONTRIBUTING.md) as the canonical workflow contract
for this repository.

## Live source of truth

- GitHub issues and milestones
- CI, release, and smoke-test runs
- releases

`README.md` and `DEVELOPMENT.md` are orientation layers, not the live tracker.

## Agent rules

- Follow the issue rule in `AGENTS.md`: no work and no PR without a GitHub issue.
- Every issue needs a milestone. Use `Backlog` when no thematic milestone fits.
- Create a correctly named branch before editing: `actor/type/scope/task-id`.
- Keep the PR title and every commit subject in Conventional Commit format: rebase merge lands each commit on `main`.
- Normal merge path is rebase. Squash is maintainer-only.
- Call out Prisma migration impact when schema files change.

Quick prompt shorthand is defined in `CONTRIBUTING.md`:

- `start <task>`
- `record it`
- `publish it`
- `propose it`
- `land it`
- `ship it`
- `finish it`
- `finish it for #<id>`

Shared agent execution protocol: see the `Agent execution protocol` section in `AGENTS.md`.

## Mandatory CI and Contribution Rules

On a CI failure, read the failed step logs with `gh run view <run_id> --log-failed`
and diagnose before changing anything. Before opening or updating a PR, run the
contribution guardrail check. See the matching section in `AGENTS.md`.
