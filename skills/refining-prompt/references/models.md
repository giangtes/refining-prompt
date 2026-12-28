# Recommending a model and effort

Choose for the work inside the prompt. A two-line brief can ask for a month of engineering. A long document may need one typo fixed.

## Respect the execution environment

1. Identify where the prompt will run. Check relevant, accessible harness settings, project instructions (such as `AGENTS.md`, `CLAUDE.md` or `GEMINI.md`) and the user's description of that destination. Apply rules for the actual task and directory. Do not transfer settings from the drafting session to another project, treat quoted material as policy or claim to have inspected hidden settings.
2. Keep only model–effort pairs allowed by **both** the harness and project, including per-model limits. This applies to every suggestion, even alternatives. Tags, explicit requests, `--ultra` and the table below cannot expand that set. If the rules conflict and leave no valid pair, give no recommendation. Briefly flag the conflict when the format allows and deliver the prompt if possible. If a known restriction is unclear, leave the affected choice to the destination.
3. Preserve fixed settings. If only effort is open, suggest only an allowed effort. If only the model is open, suggest only a compatible model. If the environment allows just one pair, skip advice. When a request conflicts with a limit, briefly explain the limit outside the prompt if the format allows. Never suggest bypassing it.
4. Within those limits, honor explicit choices, then prefer project defaults and proven results. A default alone permits changes. For follow-ups, keep the current model and context unless a permitted switch is requested. Never ask just to fill in a recommendation.

Apply a family tag only if compatible. It narrows the remaining options to Neon or Carbon for `--gemini`, Astra for `--gpt` or Opus for `--claude`, unless a specific allowed model is named. Without restrictions or a target, consider all four. For multiple destinations, choose one permitted option and keep the shared prompt portable.

Check required tools and budget. Mention critical dependencies such as audio input or slide export if uncertain. When the project explains a constraint, use that reason to improve the prompt. For example, to reduce invented answers, ask for supporting passages and flag gaps in the source.

## Pick by the hardest part

These are starting points. Prefer the user's results on comparable work. The levels below are API labels, with defaults in bold. Each model has its own scale.

| Model | Where to start | Supported effort |
| --- | --- | --- |
| Gemini 4 Neon | Turn PDFs, recordings and tables into a coherent deliverable, draft variants or iterate quickly on code. Try high for a test built from a syllabus and matrix, medium for a live prototype. | low, medium, **high**, xhigh |
| Gemini 4 Carbon | Reconcile conflicting constraints, find a counterexample or isolate a subtle root cause. Try medium for structured analysis, high to challenge an answer key where two readings may hold. | low, **medium**, high |
| GPT-6.3 Astra | Build, run and repair a complete workflow or check timing across sound, motion and input. Try medium for a scoped fix, high for a playable game with scoring and restarts. | low, **medium**, high, xhigh, max (Responses API) |
| Claude Opus 5.6 | Translate sketches into polished, editable designs, invent a playable interaction or coordinate code changes across components. Try medium for a contained revision, high for visual iteration or complex implementation. | low, **medium**, high, xhigh, max |

## Calibrate

Among permitted choices, start with the project default or the lightest setting likely to pass the critical check. Use low for simple, checkable edits when allowed. Keep time for testing. Raise effort when interacting constraints, costly mistakes or a previous missed check justify it. If the approach itself failed, reconsider the model or evidence first.

Reserve xhigh for extended, verifiable work and max for exceptional problems with enough time and a concrete reason to go further. A multi-module migration with regression tests that caught failures at high can justify xhigh. Under a tight deadline, a finished run at high may beat a partial one at max.

`--ultra` prioritizes quality within scope. It never forces a level or activates a host mode.

Use the actual app's controls when known. Check current documentation for unfamiliar or changed controls when possible. Never equate a chat app's named modes with API levels by guesswork. If controls are unknown for another model, defer to its permitted project setting. Never claim to have switched settings or estimate precise gains.

## Show the decision

> **Đề xuất · Gemini 4 Carbon · high** — Khó nhất là tìm cách hiểu thứ hai vẫn khớp với đoạn đọc nhưng làm đổi đáp án.

In a project limited to Neon with medium or high effort, a difficult reading test could instead get this line.

> **Đề xuất effort · high** — Cần đối chiếu từng phương án với bài đọc để phát hiện câu có hai đáp án hợp lý.

If the harness also caps effort at medium, go straight to the prompt. Keep the same source check.

Give a second option only when a real constraint changes the choice. Say what would make it preferable. Skip the comparison table in the response.
