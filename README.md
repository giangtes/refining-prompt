# refining-prompt

[Tiếng Việt](README.vi.md) · [Examples](skills/refining-prompt/references/examples.md) · [Design notes in Vietnamese](docs/research.vi.md)

Turn a rough idea into a prompt for a fresh session or a short follow-up for work in progress. The skill looks for what matters to you, checks the available context and asks only about decisions that could change the result.

“Maybe the game is too easy” invites investigation. “Increase the speed by 15% from round three” is a decision. For a follow-up, the prompt specifies what to change, what to keep and how to check the result as the user would experience it.

For open-ended work, it aims high. A teacher who says “the same three kids always answer first” might get a prompt for a game so engaging that even the quietest student asks for another round after losing. The prompt gives the next agent a way to test the rules by trying to let one player dominate. Only the class can tell you if they want to play again.

For precise edits, it keeps the scope narrow. It preserves your language, required inputs, constraints and tentative suggestions. By default it returns the prompt with a recommendation when a choice is available. To have it do the work too, explicitly ask it to run the prompt here.

## Use

In Codex use `$refining-prompt`. In Claude Code use `/refining-prompt`. You can also say “refine my prompt” or “viết lại prompt”. Each line below is a separate request.

```text
$refining-prompt Make a vocabulary game for the last seven minutes of class.
$refining-prompt --gpt Fix the mobile sign-up form. Parents lose their entries when one field is invalid.
/refining-prompt --claude --ultra Design a reading festival poster from these school photos.
$refining-prompt --gemini Soạn đề theo ma trận và sách gửi kèm. Chỉ dùng đề cũ để canh độ khó.
$refining-prompt --gemini See if we can make grade exports 100x faster while preserving the workbook.
```

### Model and effort

The destination harness and project rules come first. The skill checks accessible settings and recommends only what remains selectable. If a project requires Neon with medium or high effort, the skill suggests only an effort. If the harness caps effort at medium, it skips the recommendation entirely. Tags and alternatives stay within the same limits.

When both settings are open, expect one recommendation and a short reason above the copyable prompt.

> **Suggested · GPT-6.3 Astra · high** — The game needs a full playthrough to catch scoring and restart bugs.

The [selection guide](skills/refining-prompt/references/models.md) weighs the hardest part of the job, required tools, time and cost. An alternative appears only for a meaningful tradeoff. Ask for “prompt only” to skip advice. Direct generator prompts also skip it.

Without a tag or restrictions, the skill considers all four models and writes a portable prompt. `--gemini` allows Gemini 4 Neon or Carbon, `--gpt` targets GPT-6.3 Astra and `--claude` targets Claude Opus 5.6. Explicit choices take priority within the allowed combinations. Available controls depend on the app and plan. `--ultra` never forces maximum effort. See the [research and worked examples](docs/model-selection.vi.md) in Vietnamese.

### Optional tags

| Tag | How it shapes the prompt |
| --- | --- |
| `--gpt` | Describe what a finished result looks like and where the agent can try another approach. |
| `--claude` | Give the full problem, relevant references and the level of polish and review you want. |
| `--gemini` | Use one tag for all Gemini tasks. Clarify the role of each input or how to test an improvement against a baseline, as appropriate. |
| `--ultra` | Spend extra care on the hardest part and its verification. Works alone or with any destination. |

Omit the destination for a portable prompt. You can also name it naturally, such as “for Gemini”. Tags guide the wording and narrow the recommendation. They never switch the running model, change its settings or grant permissions. The resulting prompt leaves out these tags, preserving literal flags in commands or quotations.

## Install

Clone the repository or use the downloaded ZIP. The ZIP already contains the `refining-prompt/` folder. From a clone, install only [skills/refining-prompt/](skills/refining-prompt/), including its `references/` directory.

```bash
git clone https://github.com/giangtes/refining-prompt.git
cd refining-prompt
```

Choose the skills directory for your application.

| Application | Directory |
| --- | --- |
| Codex CLI | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` or `.claude/skills/` inside the target project |
| Antigravity | `~/.gemini/config/skills/` |
| oh-my-pi | `~/.omp/agent/skills/` |

For a fresh Codex installation on macOS or Linux, run these commands from the repository root.

```bash
mkdir -p "$HOME/.agents/skills"
cp -R skills/refining-prompt "$HOME/.agents/skills/"
```

When upgrading a copied installation, back up any personal changes and replace the entire skill folder so obsolete reference files are left behind. A symlink to this checkout already follows changes. Start a new session to reload the skill.

## Review and test

- [Skill entry point](skills/refining-prompt/SKILL.md)
- [Destinations and handoffs](skills/refining-prompt/references/handoffs.md)
- [Checks for exams, games, websites, graphics and research](skills/refining-prompt/references/quality.md)
- [48 evaluation cases](evals/evals.json)

In a fresh session, send only the case's `prompt`. Supply `reply` if the skill asks a matching question. Compare the response with `expected_output`. For a stronger comparison, give the resulting prompt to another session with the same inputs and judge the actual deliverable. Keep real-world actions simulated during evaluation.

[Legacy snapshot](https://github.com/giangtes/refining-prompt/tree/f6d58f28f5a2fac316af10d89ed4632431b083bb) · [MIT license](LICENSE)
