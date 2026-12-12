---
name: go-resume
description: Continue the current project in a new Claude account or session after the old one hit its usage limit (or after switching accounts) - read where the last session stopped, check what is really on disk and GitHub, and say what comes next. Use when the user types /go-resume or says "go resume", "Go resume", "switch account", "continue where you stopped", "continue after limit".
---

# go resume: pick up where the last session stopped

Works in any project. The project is the folder Claude Code is open in (its git root); the repo is that folder's `origin`. Run it first in the new account or session.

It **only reads, compares and reports**. It never pushes, merges, commits, stashes, deletes, switches branches, or starts or stops anything. After the report, wait for the user's OK before doing any work.

## Where the old session is saved
- **Chats:** Claude Code keeps each session's chat in `~/.claude/projects/<key>/<session id>.jsonl`. `<key>` is the project's full path with every character that is not a letter or digit replaced by `-`. Check the keys of the git root and of the current folder. A chat started in a subfolder or a git worktree of this project has its own key, so look at the keys that start with the root's key too.
- **Notes:** `~/.claude/projects/<key>/memory/` holds Claude's notes (`MEMORY.md` and one file per fact).
- **Same computer, different account:** these files are shared, so the old chat is there.
- **Another computer:** they are not there. Say so, and work from the project's own notes and git only.
- The chats are private. Quote only the few lines needed, and never upload or paste them whole.

## Steps
1. **The project's own notes.** Read whichever of these exist:
   - `CLAUDE.md`;
   - handoff or progress notes in the project: `HANDOFF.md`, `docs/**/HANDOFF.md`, `PROGRESS.md`, `docs/**/PROGRESS.md`, a worklog;
   - `memory/MEMORY.md`, and the notes it lists that matter.

   Follow the rules they give for the rest of the session.
2. **The last chat.**
   - Pick the newest `.jsonl` in the keys above by modification time. Skip this session's own chat (the newest one, holding this "go resume" request) and chats under 50 KB.
   - Read only its end with a short script (`tail -c 3000000`, then parse each line as JSON), never the whole file. Find:
     - **the user's last 5 messages:** text the user typed. Skip tool results, system notes, lines starting with `<`, and messages from other agents or sessions;
     - **Claude's last 3 texts**, and the last task list (`TodoWrite` or `update_plan` items) with each item's status;
     - **the last commands:** the last 10 Bash commands, with their description or else the first 80 characters, and whether the last tool call has a result. A call with no result was cut off mid-step;
     - **unanswered questions:** any question Claude asked that the user never answered.
   - If the chat was saved in the last 2 minutes, the old session may still be running.
3. **The real state** (read only):
   - `git status --short`, the branch, `git stash list`, and `git worktree list`;
   - after `git fetch -q origin`: commits not pushed, and commits on the default branch that this folder doesn't have;
   - `gh pr list --state open`, and the last 3 merged PRs (skip if `gh` isn't signed in or there is no `origin`);
   - dev servers the old session started, if the chat names ports: what listens there now (`lsof -tiTCP:<port> -sTCP:LISTEN`).
4. **Report**, in plain words, short:
   - **What we were doing:** one or two lines.
   - **Where it stopped:** the last finished step, and the step that was cut off, if any.
   - **What is safe:** unsaved or unpushed work and where, open PRs, and what is still running.
   - **What you asked for that isn't done yet:** quote the user's own words.
   - **Next step**, as one exact question for the user.

   If the notes and the real state disagree, the real state wins: say so.
5. **Wait** for the user's answer, then continue under the project's rules.

## Rules
- If a step was cut off in the middle (a merge, an update, an install), check its result before redoing it. Never redo a push, merge, publish or deploy without asking.
- If no old chat can be found or read, say so, and use the notes and the real state only.
- If the old session may still be running, warn the user that two sessions should not edit the same files at once.
