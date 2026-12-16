# Full brief reference

Use this reference only when Step 2 of `SKILL.md` selects **Full brief**
(its triggers are listed there).

## Rules for a full brief

- **Say each point once.** `Done means` states what must be true at the end;
  `Check your own work` states only how to confirm it without restating the
  condition; a stop condition is not repeated in `Avoid`.
- **Bound blast radius and routine autonomy.** Name which files, directories or
  worktree branches the session may modify and what stays untouched; do not
  grant blanket codebase ownership on scoped tasks, because ownership framing
  triggers unrequested wide refactors. Pair specific approval gates with the
  routine steps the agent should run without asking, so caution does not pile
  up.
- **Keep `Avoid` sharp.** Put only task-specific hard guardrails and
  user-picked anti-patterns in `Avoid`; keep project-wide rules out by pointing
  to the project rule/facts files by plain path and to the repo's check
  scripts instead.
- **Stay compact without dropping deliverables.** Aim for under about 450 words
  (excluding file paths and commands) by cutting repeats, copied lists and
  existing repo rules. Never cut a deliverable: every fix, file, proposal,
  review or merge asked for by the draft or the user's answers stays in
  `Done means`, as decided and without added conditions. A brief that genuinely
  needs more words for its deliverables may run longer.
- **Localize headings and fixed lines** to match the draft's language:
  - English → Vietnamese:
    - `Context` → `Bối cảnh`
    - `Use these skills` → `Dùng các skill`
    - `Done means` → `Xong nghĩa là`
    - `Check your own work` → `Tự kiểm`
    - `Avoid` → `Tránh`
    - `Stop and ask me only if ...` → `Chỉ dừng lại hỏi tôi khi ...`
    - `Blocked on me, Done, Found` → `Việc cần anh/chị làm hoặc quyết, Đã làm, Phát hiện thêm`

## Template

Drop sections that do not apply and reword fixed lines that do not fit the
task: a research prompt for a chat app has no branches or test runs. Keep every
bullet checkable. When the prompt runs in a worktree, a subagent or an
unattended run, `references/targets.md` says what to add and which lines to
replace.

```text
<One-sentence task>. This is for <purpose / who uses it>.

Context:
- <inputs, files, attachments, approved sources; which source wins on conflict>

Use these skills: <skill names in the order they apply>  (omit if none)

Done means:
- <observable condition and allowed file/branch scope>

Check your own work:
- <pass/fail check to run, open or compare, plus the evidence to include>

<Effort sentence: only with --ultra or when the draft asked for it.>

Avoid:
- <specific hard guardrail, untouched surface or user-selected anti-pattern>

Stop and ask me only if <condition>, or before anything destructive
(deleting data, force-pushing, changing anything outside <scope>); routine
reads, edits inside <scope> and test runs need no confirmation.

<Unattended continuation block — include only for unattended runs when the workspace's CLAUDE.md/AGENTS.md or /goal harness does not already enforce it:>
Otherwise keep going and put status notes in the same message as your next action.
Do not stop to write a long summary, to announce a next step without doing it, or to
ask me to choose between options that do not block the work.

<Multi-phase checklist block — include only when the task spans many phases or subagents:>
Keep the checklist in <plan file or TASKS.md; this session's own notes file when other sessions run beside it>, tick items as they finish, and add
anything new you find. Give independent parts to subagents and check each one's
evidence before accepting it. The work is not done while any checklist item is
unchecked; a progress report is not the finish.

<Closing headings — omit when the rules the target session loads already mandate a closing template, or when the reader is a subagent:>
Finish with three headings: Blocked on me, Done, Found.
<Hand-back line — when another session accepts the work:>
In the final report give the branch, commit hash, output paths, the result of each check, and the decisions you made on your own.
Mark anything you could not confirm and say where you looked.
```

Include the `<Unattended continuation block>` only when nobody watches the run
and the target workspace's rules do not already say to keep going. Include the last line
(`Mark anything you could not confirm...`) for any research or analysis task.
