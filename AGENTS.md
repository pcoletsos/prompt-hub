# AGENTS.md

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. This repo uses a lightweight, content-focused workflow.

## Quick facts

- GitHub issues and milestones are the live source of truth.
- Use `Backlog` when no thematic milestone fits.
- Branches follow `<actor>/<type>/<scope>/<task>-<id>`.
- Keep work scoped to `prompts`, `learning`, `templates`, `site`, `scripts`, `docs`.

## Repo map

- `docs/prompts/` and `docs/learning/`: primary content source
- `templates/`: reusable content templates
- `prompts/`: supplemental prompt assets
- `site/`: generated output
- `scripts/`: repo automation
- `docs/`: MkDocs source, navigation, and site pages

## Before you edit

1. Find or create the GitHub issue (see the issue rule below).
2. Confirm the milestone.
3. Branch from `main`.
4. Keep validation lightweight: `mkdocs serve`, `mkdocs build`, or the relevant script if needed.

## Working rules

- Preserve frontmatter and navigation consistency.
- Regenerate `docs/learning/topics.md` only when learning topics change.
- Do not add heavyweight CI or policy gates unless the repo already warrants them.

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

## CI Action Failure & Guardrail Rules

- On any CI/Action failure, extract logs via `gh run view <run_id> --log-failed`, identify root cause, and implement pre-flight prevention.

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
