# Contributing

Two people work on Light Forest Studio, each with their own Claude Code agents. Work is shared through GitHub issues: claim an issue,
work on it in its own branch, and open a pull request. The rules agents follow are in [AGENTS.md](AGENTS.md); this page is the same workflow for people.

## Setup
1. Node.js 20.11 or newer, and the GitHub CLI. Run `gh auth login` once.
2. Clone the repo and run `npm install`.
3. Set your git name and email (`git config --global user.name`, `user.email`). They are public in every commit you push.
4. Check that `npm test` passes.

If `npm start` or `npm run test:e2e` says "Electron failed to install correctly", Electron's download did not finish.
`package.json` allows Electron's install script (`allowScripts`), so first run `npm ci` again. On Node 26 that script can stop
partway without an error. Then unzip Electron yourself (macOS):

```bash
rm -rf node_modules/electron/dist && ditto -x -k ~/Library/Caches/electron/*/electron-v*-darwin-arm64.zip node_modules/electron/dist && printf 'Electron.app/Contents/MacOS/Electron' > node_modules/electron/path.txt
```

## Picking up work
- In Claude Code, run **`/pick-issue`**. It lists issues nobody holds and claims the one you choose. Or name one: `/pick-issue 12`.
- Without the skill: `npm run issue -- free`, then `npm run issue -- claim 12`.
- A claim assigns the issue to you, adds the `in progress` label and comments on the issue. Someone else's claim is theirs.
- Each issue gets its own branch and folder: `.worktrees/issue-12-short-name`, made from `origin/main`. Several agents can then work on one computer.
- Giving an issue back: `npm run issue -- release 12 "reason"`.
- A claim with no branch or pull request after 7 days: ask on the issue. After 2 more days without an answer, you may take it over:
  `npm run issue -- claim 12 --takeover`.

## Finishing
- In Claude Code, run **`/finish-issue`** in the issue's folder. It runs the tests, gets a fresh review, and opens the pull request
  with your OK. It never merges.
- Tests: `npm test` (fast) and `npm run test:e2e` (the app, in an invisible quiet mode).
- The pull request says "Closes #N" and how it was tested. Effects: check Show Check for flashing, and that golden frames are unchanged.

## Review and merge
- The other person reviews and approves. GitHub runs the checks (unit tests and app tests on GitHub's default Linux runner).
- Merge with "Squash and merge", then delete the branch and the worktree.

## New issues
Use the forms: effect idea, bug, or hardware (controller, rods, wiring, show night). Labels: `effect`, `hardware`, `ui`, `music`, `export`, `blocked`.
