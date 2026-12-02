# Agent Workflow Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let two people, each steering Claude Code agents, share this public repo through claimed GitHub issues, one worktree per issue, pull requests and checks.

**Architecture:** Rules live in `AGENTS.md` (loaded by Claude Code through `CLAUDE.md`). Claiming is done by one small Node script, `tools/issue.js`, wrapping `gh`, so the claim rules are code with tests instead of prose. Two project skills call it. GitHub Actions run the tests on a Mac runner.

**Tech Stack:** Node 18+ (`node:test`), `gh` CLI, GitHub Actions (`macos-latest`), Claude Code project skills (`.claude/skills/*/SKILL.md`).

**Spec:** `docs/superpowers/specs/2026-12-01-agent-workflow-design.md`

## Global Constraints
- Work in the worktree `/Users/jakeross/Programming/lfs-agent-workflow` on branch `agent-workflow`. Rebase on `main` after show-ready is merged (spec "Order").
- No new npm dependencies.
- An agent acts on issues, pushes, pull requests and merges only when its person asks.
- Claim = assignee `@me` + label `in progress` + comment starting `Claimed by `. Earliest `Claimed by` comment wins.
- Stale claim: 7 days with no pushed branch or PR, then a comment and 2 days without answer.
- Branch and worktree: `issue-N-short-name` at `.worktrees/issue-N-short-name`, from `origin/main`.
- Labels to add: `in progress`, `effect`, `hardware`, `ui`, `music`, `export`, `blocked`.
- Checks: jobs `unit` and `e2e` on `macos-latest`; `unit` required from the start, `e2e` once green.
- Merge: "Squash and merge", only when the person says.
- No personal details (home address, networks, emails) in new files. Plain English, short sentences.
- Never run Electron visibly; app tests only via `npm run test:e2e` (quiet mode), in the background.

## Review Focus
1. `gh` not installed or not logged in: `tools/issue.js` must exit non-zero with "gh is not ready: run gh auth login", not a stack trace. Test in Task 2.
2. Issue number that is not a positive integer (`claim abc`, `claim 0`): refuse before calling `gh`. Test in Task 2.
3. A pull request instead of an issue number: `gh issue view` on a PR number works on GitHub, so claim must refuse when the item is a PR (`gh issue view --json url` contains `/pull/`). Test in Task 2.
4. Claiming an issue you already hold: say so and exit 0 without a second comment. Test in Task 2.
5. Running `/pick-issue` outside the repo root or with uncommitted changes: the skill tells the person and stops before creating a worktree. Covered by the skill text check in Task 3.

---

### Task 1: Agent rules and contributor guide

**Files:**
- Create: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`
- Modify: `.gitignore` (add `.worktrees/`), `README.md` (a "Working on it" section linking CONTRIBUTING.md and AGENTS.md)
- Test: `test/repo.test.js`

**Interfaces:**
- Produces: `test/repo.test.js` with helper `read(rel) -> string` reused by Tasks 3 to 5.

- [ ] **Step 1: Write the failing test** `test/repo.test.js`, test `agent rules are in the repo`:
  - `CLAUDE.md` trimmed equals `@AGENTS.md`.
  - `AGENTS.md` contains each of: `only when your person asks`, `tools/issue.js claim`, `.worktrees/issue-`, `quiet`, `golden`, `3 yard-wide rises`, `15% of pixels`, `media/`, `public`, `Squash and merge`, `7 days`.
  - `CONTRIBUTING.md` contains `/pick-issue`, `/finish-issue`, `gh auth login`, `npm test`, `npm run test:e2e`.
  - `.gitignore` has a line `.worktrees/`.
- [ ] **Step 2: Run** `node --test test/repo.test.js`. Expected: FAIL (files missing).
- [ ] **Step 3: Write the files.** `AGENTS.md` follows spec sections "The workflow" (10 steps) and "Project rules that move into AGENTS.md", one short paragraph or list each. Under 150 lines. `CONTRIBUTING.md`: setup (`npm install`, `gh auth login`, git name and email), the same workflow for people, review and merge, what the checks run.
- [ ] **Step 4: Run** `node --test test/repo.test.js`. Expected: PASS.
- [ ] **Step 5: Commit** `docs: shared agent rules and contributor guide`.

### Task 2: `tools/issue.js` (list free issues, claim, release, labels)

**Files:**
- Create: `tools/issue.js`
- Test: `test/issue.test.js`

**Interfaces:**
- Produces (module exports; CLI `node tools/issue.js <free|claim N|release N "reason"|labels>`):
  - `free(gh) -> Array<{number, title, labels: string[]}>`: open, no assignees, no `in progress` label, oldest first.
  - `claim(n, gh, me) -> {ok: boolean, text: string}`
  - `release(n, reason, gh) -> {ok, text}`: removes `@me` assignee and `in progress`, comments `Released by <me>: <reason>`.
  - `ensureLabels(gh) -> string[]`: creates missing labels from Global Constraints, returns names created.
  - `gh(args: string[]) -> string` is the injected runner (real one: `execFileSync('gh', args, {encoding:'utf8'})`); throws on failure. `me` comes from `gh api user --jq .login`.
  - CLI exit codes: 0 ok, 2 refused (taken, closed, PR, bad number), 1 gh not ready or other error.

- [ ] **Step 1: Write failing tests** with a fake `gh` that records calls and answers from a table:
  - `free lists only unassigned, open, not in progress, oldest first`.
  - `claim: free issue` → calls `issue edit N --add-assignee @me --add-label in progress`, then `issue comment N --body "Claimed by <me> (with Claude Code)"`, then re-reads comments; `ok: true`, text `Claimed #N`.
  - `claim: assigned to someone else` → `ok: false`, text contains their login; no edit or comment call.
  - `claim: closed` and `claim: labeled in progress with no assignee` → refused, no edit.
  - `claim: lost the race` (after commenting, an earlier `Claimed by other` comment exists) → calls release with reason `someone claimed it first`; `ok: false`.
  - `claim: already mine` → `ok: true`, text `already yours`, no comment.
  - `claim: a pull request` (url contains `/pull/`) → refused.
  - `claim: bad number` for `abc`, `0`, `-3`, `2.5` → refused, `gh` never called.
  - `cli: gh missing` (runner throws ENOENT, or `gh auth status` fails) → exit 1, stderr `gh is not ready: run gh auth login`.
  - `ensureLabels creates only missing labels` with colors any.
- [ ] **Step 2: Run** `node --test test/issue.test.js`. Expected: FAIL (module missing).
- [ ] **Step 3: Implement** `tools/issue.js` with the exports above. Read issues with `gh issue view N --json number,state,url,assignees,labels,comments` and `gh issue list --state open --json number,title,assignees,labels,createdAt --limit 200`. Header comment "Generated by Claude (model)".
- [ ] **Step 4: Run** `node --test test/issue.test.js`. Expected: PASS. Then `npm test` all pass.
- [ ] **Step 5: Commit** `feat: issue claim tool for agents`.

### Task 3: Project skills `/pick-issue` and `/finish-issue`

**Files:**
- Create: `.claude/skills/pick-issue/SKILL.md`, `.claude/skills/finish-issue/SKILL.md`
- Modify: `test/repo.test.js`

**Interfaces:**
- Consumes: `node tools/issue.js free|claim N|release N reason` (Task 2).

- [ ] **Step 1: Add failing test** `skills have front matter and the key steps`: each file starts with `---\nname: <dir name>\ndescription: ` and ends front matter with `---`.
  - pick-issue contains `tools/issue.js free`, `tools/issue.js claim`, `git worktree add .worktrees/issue-`, `origin/main`, `git status --porcelain`, `never pick`.
  - finish-issue contains `npm test`, `npm run test:e2e`, `fresh review`, `Closes #`, `gh pr create`, `does not merge`.
- [ ] **Step 2: Run** `node --test test/repo.test.js`. Expected: FAIL.
- [ ] **Step 3: Write the skills.** pick-issue: check repo root and clean `git status --porcelain` (stop and tell the person otherwise), `git fetch origin`, list free issues and let the person choose (never pick for them), claim, create the worktree, report its path and the issue text. finish-issue: in an issue worktree, run tests (app tests in background), dispatch a fresh reviewer subagent, show findings, then with the person's OK push and `gh pr create` using the PR template with `Closes #N`; it does not merge.
- [ ] **Step 4: Run** `node --test test/repo.test.js`. Expected: PASS.
- [ ] **Step 5: Commit** `feat: pick-issue and finish-issue skills`.

### Task 4: Issue and pull request templates

**Files:**
- Create: `.github/ISSUE_TEMPLATE/effect.yml`, `bug.yml`, `hardware.yml`, `config.yml`, `.github/pull_request_template.md`
- Modify: `test/repo.test.js`

- [ ] **Step 1: Add failing test** `templates exist and carry labels`: each form has `name:`, `description:`, `body:`; effect has `labels: ["effect"]`, bug `["bug"]`, hardware `["hardware"]`; `config.yml` has `blank_issues_enabled: true`; PR template contains `Closes #`, `npm test`, `npm run test:e2e`, `Show Check`, `golden`.
- [ ] **Step 2: Run.** Expected: FAIL.
- [ ] **Step 3: Write the templates.** Effect form asks: what it looks like, which rods, timing or music, flash risk. Hardware form: controller, pixels and volts, what happened. Bug: steps, expected, actual, version or commit.
- [ ] **Step 4: Run.** Expected: PASS.
- [ ] **Step 5: Commit** `docs: issue and pull request templates`.

### Task 5: GitHub checks

**Files:**
- Create: `.github/workflows/test.yml`
- Modify: `test/repo.test.js`

- [ ] **Step 1: Add failing test** `checks run unit and app tests on a Mac`: file contains `pull_request:`, `branches: [main]`, `push:`, jobs `unit:` and `e2e:`, each `runs-on: macos-latest`, `actions/setup-node`, `node-version: 20`, `npm ci`; unit runs `npm test`, e2e runs `npm run test:e2e`; `permissions:` with `contents: read`.
- [ ] **Step 2: Run.** Expected: FAIL.
- [ ] **Step 3: Write the workflow** to match; `timeout-minutes: 20` for e2e.
- [ ] **Step 4: Run** `node --test test/repo.test.js` and `npm test`. Expected: PASS.
- [ ] **Step 5: Commit** `ci: unit and app tests on a Mac runner`.

### Task 6: Land it

- [ ] **Step 1:** After show-ready is on `main`: `git fetch origin && git rebase origin/main` in the worktree; `npm install`; `npm test` passes; `npm run test:e2e` in the background passes.
- [ ] **Step 2:** Whole-branch fresh review; fix findings; commit.
- [ ] **Step 3 (ask Jake first):** push `agent-workflow`, open a PR. Watch the checks. If `e2e` fails only on the runner, report the log and open an issue; do not skip the test.
- [ ] **Step 4 (ask Jake first):** `node tools/issue.js labels`. Merge with "Squash and merge" when Jake says.
- [ ] **Step 5:** Give Jake the protection settings to turn on (GitHub > Settings > Branches > `main`: require PR, 1 approval, `unit` check, up to date; no force push, no deletion), and the collaborator invite for the contributor.
