# Prompt Master

**Rough prompt in, clear prompt out, plus a suggested model and effort level to run it.**

Type `pm:` before a rough prompt. Prompt Master rewrites it into a clearer one, shows you the rewrite, and answers it. Type `ep:` before a task to find out which Claude model and effort level to use, without doing the task.

New to these words? The **model** is which Claude answers: Haiku, Sonnet or Opus, from lightest to strongest. The **effort level** is how hard it thinks before replying: low, medium, high, extra high or max.

## Getting started

1. Open a new chat after adding Prompt Master. An older chat keeps the instructions it already loaded. In Claude Code, start a new session or run `/reload-plugins`.
2. Type `pm help` to see every command with examples.
3. Type `pm:` before a rough prompt, like the example below. `Pm:` works too.

In Claude Code you can also run it by name with `/prompt-master:prompt-master`.

## See it work

You type:

> pm: help me email my professor for an extension on my essay

It rewrites your prompt:

> Write a short, polite email to my professor asking for an extension on my essay, which is due [due date]. Give the reason in one sentence: [reason]. Ask whether I can submit it by [new date], and thank them for considering it.

Then it answers that clearer prompt. Details you didn't give become `[placeholders]` instead of guesses.

## Commands

**Make a prompt better**

| You type | You get |
| --- | --- |
| `pm: <rough prompt>` | A rewritten prompt, then the answer to it |
| `pm only: <rough prompt>` | Only the rewritten prompt, in a copy-ready block |
| `pm code:` `pm email:` `pm study:` `pm research:` | Add one of these words after `pm` to shape the rewrite for that kind of task. Example: `pm email: tell my manager I'll be late` |

**Choose a model**

| You type | You get |
| --- | --- |
| `ep: <task>` | A model and effort recommendation for the task as you wrote it. List several tasks to get one for each |
| `ep claude: <task>` | The same, plus a short Claude Code plan, plan mode and subagent advice |
| `pm pick: <rough prompt>` | The rewrite, then a model and effort recommendation for it (no answer) |

**Check a prompt**

| You type | You get |
| --- | --- |
| `pm critique: <rough prompt>` | A score out of 10, what's missing, and the one fix to make first (no rewrite) |

Stuck? Type **`pm help`** for every command, with examples.

You can also ask in plain words, such as "improve this prompt" or "which model should I use for this?".

## Which model it suggests

The picker scores how hard, broad, risky and vague the task is, and how easy a mistake would be to miss. Then it picks the model and the effort in two separate steps, so any model can pair with any effort. It only suggests: you choose the model and effort yourself.

| Step | Based on | Score and result |
| --- | --- | --- |
| 1. Model | how hard and how big the task is | 0 to 1 Haiku, 2 to 6 Sonnet, 7 to 9 Opus |
| 2. Effort | how hard it is, and how much a mistake would hurt | low for easy tasks, medium for most daily work, high when it's hard or a mistake would cost you, extra high for big, hard tasks with severe risk |

## What it contains

This plugin contains one skill, `skills/prompt-master/SKILL.md`. It is a set of instructions only: it has no scripts, hooks or MCP servers, and it doesn't fetch or send anything.

## Privacy

Prompt Master doesn't collect, store or send any data. It works only on the text you type in the chat. Full details: [PRIVACY.md](PRIVACY.md).

## More

Full documentation is on the Prompt Master GitHub page, nishkarsh-shah/prompt-master.

MIT licensed.
