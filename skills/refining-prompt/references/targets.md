# Where the prompt runs

Open this when Step 3 of `SKILL.md` says so: the prompt goes to a parallel
worktree, a subagent, an unattended or cloud run, or a chat app without a repo,
or the draft carries `--ultra`. Take only the section for the actual target.

Host commands below were checked against the hosts' own documentation on
2026-12-16. If one looks stale, check the host's docs before naming it.

## Any other session

A new session sees the repo, not this conversation. Put in the prompt what only
this conversation knows: decisions already made, approaches already ruled out,
findings, and anything the user said that overrides a file.

## Parallel worktree

A worktree is a fresh checkout: files ignored by git (env files, local data,
generated media) and installed dependencies are not there.

State in the prompt:

- The worktree path, branch and base commit, and who creates the worktree. Have
  the session confirm it is not standing in the main clone before its first
  write.
- Setup the fresh checkout needs: the install command, or which ignored inputs
  to copy.
- What the base branch lacks: work from other sessions that is not merged yet,
  and where to take that input from instead.
- Which files and folders this session owns, and which belong to the sessions
  running beside it.
- Files every parallel session would edit (a plan file, a progress table, a
  lockfile, a shared index). Leave those to the session that accepts the work;
  this session writes its proposals into its own notes file. Say so even when a
  repo rule asks every session to update such a file, and tell the user about
  that override in the bullets.
- Whether it may commit, push or merge. Without this line a session may finish
  with nothing committed.
- What to hand back for acceptance: branch, commit hash, output paths, the
  result of each check, decisions it made on its own, and what it could not
  verify.

## Subagent

A subagent cannot reach the user and does not see this conversation.

- Replace "Ask me only if" with what to do when blocked: state the assumption
  and continue, or stop and report the blocker to the calling session.
- Say what the final message must contain for the caller to use it without
  re-reading the files. Leave out closing headings written for the owner.
- Some built-in agent types do not load the project's rule files, so copy the
  few rules the task depends on.
- When the workspace has its own rule file for delegation, follow its fields
  and return format; it wins over this section.
- Name files by plain path.

## Unattended, scheduled or cloud run

Nobody answers questions. Say what success looks like, what to do with the
result, and what to do when blocked (record the assumption and continue, or
stop and report). A cloud run does not have the user's personal rule files or
personal skills: copy the rules the task depends on and name only skills that
exist there.

## Chat app without a repo

Drop lines that only make sense for code (branches, force-pushing, test runs)
and reword the stop line for the task. Tell the user in the bullets which tool
the self-check needs, such as web search.

## Pointing at files

Name a file by its plain path when the session should read it when needed. In
Claude Code and Antigravity, `@path` adds the file's content to the prompt at
once. Use `@path` only for a small file the session must have in full from its
first step. Do not use it for rule files the session already loads, for large
files, or in a subagent brief.

## Effort controls

Name only the control of the host the prompt will run in.

- **Claude Code:** `/effort high` or `/effort xhigh` for the session. For one
  prompt, the host's one-turn reasoning keyword, `ultrathink`, placed anywhere in the pasted prompt. <!-- cruft-lint-allow: names a host control for the user, not an instruction to this skill's reader -->
  For an unattended run, `/goal <condition>` keeps the session working until
  the condition holds; offer a condition built from the Done criteria.
- **Antigravity:** thinking level High or Extra in the model picker
  (`/effort xhigh` in its CLI). `/boost` suits one hard problem on paid plans.
  The Orchestrator has no effort setting.
- **Unknown host:** tell the user to raise the host's reasoning setting.
