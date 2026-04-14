---
name: ask-codex
description: "User-triggered only. Get a second opinion from OpenAI on any question when the user explicitly says 'ask codex', 'ask-codex', '/ask-codex', 'codex second opinion', 'what does codex think', '问问codex', or '让codex看看'. Runs the pi agent with GPT-5.4 via OpenAI Codex from the current working directory, optionally piping file contents as context."
disable-model-invocation: true
---

# Ask Codex

Run `pi` with `gpt-5.4` (thinking high) via OpenAI Codex to get a second opinion on a question, with optional file context.

## Usage

The skill is invoked as `/ask-codex <question>` with an optional file list.

Arguments are parsed from the user's input:
- **Question** (required): The question or task for Codex/OpenAI. This is the main argument text.
- **Files** (optional): If the user mentions specific files to include as context, build a combined stdin prompt with the question followed by filename headers and file contents.

## Workflow

1. Parse the user's argument to extract the question and any referenced files.
2. Construct the pi command:
   - **Without file context:**
     ```bash
     pi --provider openai-codex --model gpt-5.4 --thinking high -p "<question>"
     ```
   - **With file context** (build a combined prompt and pipe via stdin):
     ```bash
     (echo "Question: <question>" && echo "" && echo "=== file1.py ===" && cat file1.py && echo "=== file2.py ===" && cat file2.py) | pi --provider openai-codex --model gpt-5.4 --thinking high -p ""
     ```
3. Run the command from the current working directory using Bash.
4. Present the response to the user, clearly attributed as OpenAI's output.

## Notes

- Always use `-p` for non-interactive (headless) mode.
- Always specify `--provider openai-codex --model gpt-5.4 --thinking high`.
- The command runs in the current working directory, so pi has the same project context.
- Set a generous timeout (120s) since the model may take time to respond.
- If the `pi` command fails, report the error to the user.
