---
name: second-opinion
description: Ask another lab's model (GPT, Gemini, or Grok) through OneOver to review a diff, a file, or a plan, or to take a small subtask, then weigh its answer.
argument-hint: "[what to review: 'staged changes', a file path, or a question] [optional model]"
disable-model-invocation: true
allowed-tools: mcp__plugin_oneover_oneover__chat, Bash(git diff *), Bash(git status *)
---

# Second opinion

What to look at: $ARGUMENTS (default: the staged changes, else the working tree diff)

A different model, trained by a different lab, catches different mistakes. This sends the work out, then you judge what comes back. It is advice, not orders.

1. Gather the material. For a diff, use `git diff --staged` (or `git diff` if nothing is staged). For a file, read it. Keep it under about 30,000 characters; if it is larger, send the parts that changed and say so. Never send `.env` files, keys, tokens, or anything that looks like a secret; strip them first.
2. Pick the model: the one the user named, else `gpt-6.2-sol`. Ask the user before sending anything over about 100,000 characters, since that costs more than a few credits.
3. Call `chat` with a system message like "You are a senior engineer giving a second opinion on code another agent wrote. List real bugs first, most serious first, each with the fix. Then at most two design notes. No praise, no preamble." and the material as the user message, with one line on what the code is meant to do.
4. Read the answer critically. For each point, check it against the code yourself and mark it: agree (and why), disagree (and why), or unsure.
5. Show the user a short table of the points and your verdicts. Fix nothing until the user says which points to act on, unless they already asked you to apply agreed fixes.
6. End with the model used and the credits spent (usually 1 to 3).

The same tool works for farming out a subtask: "Write the SQL migration for this schema with Gemini" means send the schema and the ask, then review and save the result like any code you wrote.
