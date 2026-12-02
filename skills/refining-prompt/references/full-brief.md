# Full brief reference

Use this reference only when Step 2 of `SKILL.md` selects **Full brief**
(multi-phase or multi-hour runs, destructive or production/financial work,
compliance research, or multi-subagent tasks).

## Rules for a full brief

- **Say each point once.** `Done means` states what must be true at the end;
  `Check your own work` states only how to confirm it without restating the
  condition; a stop condition is not repeated in `Avoid`.
- **Keep `Avoid` sharp.** Put only task-specific hard guardrails and
  user-picked anti-patterns in `Avoid`; keep project-wide rules out by pointing
  to the project rule/facts files instead.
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
    - `Blocked on me, Changed, Found` → `Vướng ở tôi, Đã thay đổi, Phát hiện`

## Template

Drop sections that do not apply. Keep every bullet checkable.

```text
<One-sentence task>. This is for <purpose / who uses it>.

Context:
- <inputs, files, attachments, approved sources; which source wins on conflict>

Use these skills: <skill names in the order they apply>  (omit if none)

Done means:
- <observable condition>

Check your own work:
- <what to run, open or compare before calling it done>

<Effort sentence: only with --ultra or when the draft asked for it.>

Avoid:
- <specific hard guardrail or user-selected anti-pattern>

Stop and ask me only if <condition>, or before anything destructive
(deleting data, force-pushing, changing anything outside <scope>).
Otherwise keep going and put status notes in the same message as your next action.
Do not stop to write a long summary, to announce a next step without doing it, or to
ask me to choose between options that do not block the work.

For a long run: keep the checklist in <plan file or TASKS.md>, tick items as they
finish, and add anything new you find. Give independent parts to subagents and
check each one's evidence before accepting it. The work is not done while any
checklist item is unchecked; a progress report is not the finish.

Finish with three headings: Blocked on me, Changed, Found.
Mark anything you could not confirm and say where you looked.
```

Include the `For a long run:` paragraph only when the task spans many files,
phases or hours (a migration, an audit, a full syllabus). Include the last line
(`Mark anything you could not confirm...`) for any research or analysis task.
