# Several people, each with their own agents, on one repo

Asked for by Jake on 2026-12-01: "adding software factory functionality to this repo and making it so that multiple human guided agents can work on it".
Details marked *(Claude's call)* were decided by Claude and can be changed.

## Why
The repo `PychronLabsLLC/light-forest-studio` is now public, and a second contributor works on it. Both people use Claude Code and steer their own agents.
Until now one person and one agent worked on one checkout, merged locally and pushed `main`. The project's working rules lived only in that agent's memory
and conversation, so another agent would not know them. Two agents working at once would edit the same files (`src/renderer/app.js`, `index.html`,
`src/shared/engine.js`) and nothing would stop a broken change reaching `main`.

## Goals
- A **shared list of work**: GitHub Issues. An agent claims an issue before it starts. Two agents never work on one issue.
- **Every agent knows the rules** from the repo itself, whoever runs it and on whichever machine.
- **Nothing reaches `main` without a pull request**, passing checks and the other person's approval.
- Each task is done in **its own branch and worktree**, so several agents on one machine do not touch each other's files.
- People stay in charge: an agent picks or is given an issue only when its person asks. Nothing starts work on its own.

## Non-goals
- No agent running on GitHub (no `@claude` action, no API key in the repo). Can be added later.
- No dispatcher that starts agents automatically.
- No change to the app's features or frames.
- No splitting of `app.js` to reduce conflicts now. If conflicts become a real problem, that becomes an issue of its own.

## Anti-goals (a failure even if it works)
- An agent that takes, closes, merges or pushes work its person did not ask for.
- An agent that steals the screen (opens visible windows, takes focus) on someone's computer while tests run.
- Rules that depend on a plugin only one person has (for example the "superpowers" skills). The repo's own files must be enough.
- Secrets or personal details pushed to the public repo.

## Approaches considered
- **A. Shared rules and a small toolkit in the repo** (picked by Jake): `CLAUDE.md` / `AGENTS.md`, project skills, issue templates, labels, a contributing guide,
  GitHub checks and protection on `main`. Claims are a convention that agents follow. Costs nothing to run.
- B. A plus a Claude agent on GitHub (`@claude` on an issue). Needs an API key secret and per-run cost; on a public repo it must be locked to the two people; it moves work away
  from human-guided local agents. Not now.
- C. A local dispatcher that reads issues and starts agents. Most automatic and least human-guided; too much for two people.

## Design

### Files added
- `AGENTS.md`: the rules for any agent (below). Plain words, short.
- `CLAUDE.md`: one line, `@AGENTS.md`, so Claude Code loads the same rules *(Claude's call: one source of truth; other agent tools read AGENTS.md)*.
- `CONTRIBUTING.md`: the same workflow for people: setup, how to claim, branches, pull requests, review, what checks run.
- `.claude/skills/pick-issue/SKILL.md` and `.claude/skills/finish-issue/SKILL.md`: project skills that come with the repo (below).
- `.github/ISSUE_TEMPLATE/`: `effect.yml` (new effect or effect change), `bug.yml`, `hardware.yml` (controller, rods, wiring, show night), `config.yml` (blank issues allowed).
- `.github/pull_request_template.md`: "Closes #", what changed, how it was tested (unit, app tests, Show Check where it matters), screenshots for anything visible.
- `.github/workflows/test.yml`: checks (below).
- `.gitignore`: add `.worktrees/`.

### The workflow (what AGENTS.md and the skills say)
1. **Only on your person's say-so.** Pick or take an issue only when your person asks. Ask before commenting on issues, opening or merging pull requests, or pushing.
2. **Claim.** Before any work: read the issue with `gh issue view N --json assignees,labels,state`. If it is closed, assigned to someone else, or labeled `in progress`,
   stop and tell your person. Otherwise assign it to your person (`gh issue edit N --add-assignee @me --add-label "in progress"`) and comment
   "Claimed by <person> (with Claude Code)". Read it back to check no one else claimed it in the meantime; if two people did, the earlier assignment wins and the later one un-claims.
3. **Branch and worktree.** `git fetch origin`, then `git worktree add .worktrees/issue-N-short-name -b issue-N-short-name origin/main`, and work only there.
   *(Claude's call: worktrees inside the repo under a git-ignored folder, so they are easy to find and clean up.)*
4. **Design when needed.** Larger issues: write a short design in `docs/superpowers/specs/YYYY-MM-DD-topic-design.md` and get your person's approval before code.
   Questions about what the issue means go to the issue as a comment (with your person's OK), so the other person sees them.
5. **Test first** where it fits. Run `npm test`. Run app tests only in the quiet mode (below). Effects: check the flash limits and that golden frames are unchanged.
6. **Review.** Before the pull request, have a fresh reviewer (a subagent with no part in the work) read the diff, and fix what it finds.
7. **Pull request.** Push the branch, open a PR from the template with "Closes #N". Commits and PR bodies carry the usual Claude Code attribution lines.
8. **Merge.** The other person reviews and approves. Merge only when your person says so, with "Squash and merge" *(Claude's call: one commit per issue keeps `main` readable)*. Then remove the worktree and the branch.
9. **Stale claims.** A claim with no pushed branch or PR for 7 days may be taken over after a comment asking, and 2 days without an answer *(Claude's call)*.
10. **Dropping an issue.** Remove the assignee and the `in progress` label, and say why in a comment.

### Project rules that move into AGENTS.md (today only in one agent's memory)
- **No focus stealing:** app tests run through `test/e2e/lib/quiet.js` (invisible, no focus, no Dock icon). Never start the app visibly or bring another app (such as xLights) to the front without asking.
- `renderFrame` in `src/shared/frame.js` is the only source of frames for preview, Live and export. Golden frames (`test/golden.json`, `test/golden-extra.json`, `test/run.js`)
  must not change for existing effects. A change that needs new frames says so in its PR and regenerates them on purpose.
- Flash limits for effects: at most 3 yard-wide rises a second (10% of full), and at most 15% of pixels flashing more than 3 times in a second.
- No song audio, no `media/` content, no secrets and no personal details (home address, networks, emails) in git. The repo is public.
- Live output: never run xLights output and Live to the same controller at once.
- Code style as in the repo: plain JavaScript, no build step, files say "Generated by Claude (model)" where they were.
- Words in the app and docs: plain English, short sentences.

### Skills
- **`/pick-issue [N]`**: without N, lists open issues that are unassigned and not `in progress` (with labels and a one-line summary) and asks the person which one.
  With N or after the choice, does steps 2 and 3 above and reports the worktree path. It never picks for the person.
- **`/finish-issue`**: in an issue worktree, runs `npm test` and the quiet app tests, starts a fresh review, shows the findings, and after the person agrees,
  pushes and opens the PR with the template. It does not merge.

### Labels *(Claude's call)*
Add `in progress`, `effect`, `hardware`, `ui`, `music`, `export`, `blocked`. Keep GitHub's defaults.

### Checks (`.github/workflows/test.yml`)
- On every pull request to `main`, and on pushes to `main`.
- Two jobs on `macos-latest`: `unit` (`npm ci`, `npm test`) and `e2e` (`npm ci`, `npm run test:e2e`) *(Claude's call)*. *(Claude's call: the golden frames were made on a Mac; a Mac runner avoids float differences between machines, and is free on a public repo)*:
  App tests run there through the same quiet mode.
- `unit` is required from the start. `e2e` becomes required once it passes on the runner. Until then a failing app test on the runner is reported to Jake with its log,
  and an issue is opened for it; the test is not silently skipped *(Claude's call: main is protected at once, and a runner problem cannot block every merge)*.

### Protection of `main`
Set in GitHub settings by Jake (an owner action, not done by an agent): require a pull request, 1 approval, the `unit` check passing (later `e2e` too), branches up to date;
no force pushes, no deletion. Owners may bypass in an emergency *(Claude's call)*.

### People's access
The contributor gets **write access** (collaborator), so both people claim by assignment and push branches to this repo. No fork workflow is needed.
Commit identity: each person sets their own git name and email. Jake uses `Jake Ross <jirhiker@gmail.com>` (set 2026-12-01; his choice, and it is public in pushed commits).

### Order *(Claude's call)*
The show-ready branch is finished and merged first, the usual way. This work is then rebased on `main`, so AGENTS.md and the PR template may mention Show Check.
This work is merged before protection is turned on; protection is the last step.

## Left to the builder
- Exact wording of AGENTS.md, CONTRIBUTING.md, templates and skills, following the rules above.
- How the app tests run on the Mac runner (audio device, window server). If a test cannot run there, report it before changing the test.
- Commands for labels and protection, given to Jake to run or approve.

## Not part of this
- What is already public about Jake's home (yard outline in `engine.js`, names and details in docs, the author email `jakeross@Jakes-MacBook-Pro.local` in all 50 commits).
  Raised with Jake; any clean-up is its own issue. New commits use the identity above.
- The show-ready work (its own branch and session).
