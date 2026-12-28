# Recommending a model and effort

Choose for the work inside the prompt. A two-line brief can ask for a month of engineering. A long document may need one typo fixed.

## Respect the destination

- Use the user's latest explicit model, effort, available tools and budget. Restrict `--gemini` to Neon or Carbon, `--gpt` to Astra and `--claude` to Opus unless the user names a specific model. Ignore names in source material and quoted commands. For several allowed destinations pick one and keep the shared prompt portable. Without a target, consider all four and keep the prompt portable too.
- For a follow-up, keep the session’s model and context unless asked to switch. If unnamed, recommend “current model” and a suitable depth. Never ask just to fill in this line.
- Required tools come first. Mention a critical dependency such as audio input, editable slide export or a test browser if uncertain. More effort cannot supply missing evidence or access.

## Pick by the hardest part

These are starting points. Prefer the user's results on comparable work. The levels below are API labels, with defaults in bold. Each model has its own scale.

| Model | Where to start | Supported effort |
| --- | --- | --- |
| Gemini 4 Neon | Turn PDFs, recordings and tables into a coherent deliverable, draft variants or iterate quickly on code. Try high for a test built from a syllabus and matrix, medium for a live prototype. | low, medium, **high**, xhigh |
| Gemini 4 Carbon | Reconcile conflicting constraints, find a counterexample or isolate a subtle root cause. Try medium for structured analysis, high to challenge an answer key where two readings may hold. | low, **medium**, high |
| GPT-6.3 Astra | Build, run and repair a complete workflow or check timing across sound, motion and input. Try medium for a scoped fix, high for a playable game with scoring and restarts. | low, **medium**, high, xhigh, max (Responses API) |
| Claude Opus 5.6 | Translate sketches into polished, editable designs, invent a playable interaction or coordinate code changes across components. Try medium for a contained revision, high for visual iteration or complex implementation. | low, **medium**, high, xhigh, max |

## Calibrate

Choose the lightest setting likely to pass the critical check. Use low for simple, checkable edits. Keep time for testing. Raise effort when interacting constraints, costly mistakes or a previous missed check justify it. If the approach itself failed, reconsider the model or evidence first.

Reserve xhigh for extended, verifiable work and max for exceptional problems with enough time and a concrete reason to go further. A multi-module migration with regression tests that caught failures at high can justify xhigh. Under a tight deadline, a finished run at high may beat a partial one at max.

`--ultra` prioritizes quality within scope. It never forces a level or activates a host mode.

Use the actual app's controls when known. Check current documentation for unfamiliar or changed controls when possible. Never equate a chat app's named modes with API levels by guesswork. If a requested level is unavailable, flag it and suggest a supported choice within the user's limits. If controls are unknown for a different model, use its default. If fixed, say so. Never claim to have switched settings or estimate precise gains.

## Show the decision

> **Đề xuất · Gemini 4 Carbon · high** — Khó nhất là tìm cách hiểu thứ hai vẫn khớp với đoạn đọc nhưng làm đổi đáp án.

Give a second option only when a real constraint changes the choice. Say what would make it preferable. Skip the comparison table in the response.
