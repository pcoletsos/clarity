# AGENTS.md

Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) first. It is the canonical workflow
contract for this repository.

## Repo map

- `app/` - Next.js app routes, UI, and API handlers
- `lib/` - shared runtime logic
- `prisma/` - Prisma schema, migrations, and seed data
- `samples/` - fixture data for manual and CSV-driven testing
- `tests/` - Vitest coverage
- `.github/` - GitHub templates, instructions, and CI
- `scripts/` - guardrail and validation scripts

## Live source of truth

GitHub is the live source of truth for:

- issues and milestones
- CI, release, and smoke-test runs
- releases

If a number or milestone in markdown does not match GitHub, GitHub wins.

## Before you edit

For any task:

1. follow the issue rule at the end of this file
2. ensure the issue has a milestone
3. use `Backlog` when no thematic milestone fits
4. create a branch before editing

Canonical branch format lives in `CONTRIBUTING.md`:

```text
<actor>/<type>/<scope>/<task>-<id>
```

Do not work directly on `main`.

## Hard engineering constraints

- Root-level API handlers and UI should stay aligned with the Prisma schema.
- Database/schema changes should ship with a migration and a PR note describing the impact.
- Keep workflow guidance in `CONTRIBUTING.md` instead of duplicating it here.

## Useful commands

```bash
npm run lint
npm run test
npm run typecheck
npm run migration:safe
```

## Agent execution protocol

Agent-managed issues on the owner-scope GitHub Project #3 ("Portfolio Workspace and
Site Readiness") follow the shared **agent execution protocol**: the `Agent State`
lifecycle (`Agent Todo → Agent Working → Agent Needs Input | Agent Review | Agent Done`),
idempotent receipt comments (`AGENT CLAIMED` / `AGENT BLOCKED` / `AGENT DONE`), and the
`needs-input` hard stop. Drive state with the receipt scripts, not ad-hoc project edits.

Canonical spec and tooling live in `koletsos-portfolio`:
- Protocol: https://github.com/pcoletsos/koletsos-portfolio/blob/main/docs/agent-execution-protocol.md
- Scripts: https://github.com/pcoletsos/koletsos-portfolio/tree/main/scripts
  (`github-agent-receipt.ps1`, `github-agent-needs-input.ps1`, `github-agent-queue.ps1`)

## Mandatory CI and Contribution Rules

### CI failure triage

When any CI check fails on a pull request:

1. pull the failed step logs first with `gh run view <run_id> --log-failed`
2. diagnose the root cause from those logs before changing anything
3. fix, run the relevant local quality gates, and push the fix

Do not guess at CI failures from check names or status icons alone.

### Pre-flight contribution guardrails

Before opening or updating a pull request, check locally that:

1. the branch name matches `<actor>/<type>/<scope>/<task>-<id>` using only
   the allowed values in `CONTRIBUTING.md`
2. the PR title uses `<type>(<scope>): <description>` with the same type and
   scope as the branch
3. the PR body links the issue with `Closes #<number>`, or `Part of #<number>`
   when more PRs follow (the `issue-rule` check enforces it)
4. every commit subject on the branch uses `<type>(<scope>): <description>`

Run the guardrail check with the PR's own values:

```bash
BRANCH_NAME="$(git branch --show-current)" PR_TITLE="<title>" \
  PR_BODY="$(cat pr-body.md)" BASE_REF=main npm run guardrails
```

<!-- issue-rule:start -->
## Issue rule: no work without an issue

This block is a pinned copy from `github-agent-execution-protocol` (`docs/issue-rule.md`). Change it there, not here.

1. **Before the first edit**, find the open GitHub issue whose scope covers the work. This applies to every feature, fix, refactor, review finding and problem noticed along the way.
2. **If none covers it, create one first**, with the outcome, the scope and how it will be checked. Creating this issue needs no further approval. Never write the issue after the work to satisfy the rule.
3. **If the work belongs to a parent issue**, create a sub-issue for this task and use that one.
4. **Every pull request links its issue** in the description: `Closes #123` when it finishes the issue, `Part of #123` when more pull requests follow. A plain mention is not a link.
5. **The only exceptions** are dependency-update bots, and small docs fixes or paths listed in `.github/issue-rule.json`; those pull requests say `No issue: <reason>`. Agent rules and workflows always need an issue.
6. **A red `issue-rule` check is a stop**, even where GitHub allows the merge. Fix the link; never weaken the check to pass it.

`close_issue_at` in `.github/issue-rule.json` says when the issue closes: `merge`, or `done` when the board closes it after the last step.

This rule approves creating issues only. Pushing, merging, publishing and deleting still follow this repository's other rules.
<!-- issue-rule:end -->
