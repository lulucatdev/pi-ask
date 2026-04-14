---
name: ask-claude
description: "User-triggered only. Get a second opinion from Anthropic Claude on any question when the user explicitly says 'ask claude', 'ask-claude', '/ask-claude', 'claude second opinion', 'what does claude think', '问问claude', or '让claude看看'. Runs the claude CLI in non-interactive bypass mode from the current working directory, optionally piping file contents as context."
disable-model-invocation: true
---

# Ask Claude

Run the `claude` CLI to get a second opinion from Anthropic Claude on a question, with optional file context.

## Usage

The skill is invoked as `/ask-claude <question>` with an optional file list.

Arguments are parsed from the user's input:
- **Question** (required): The question or task for Claude. This is the main argument text.
- **Files** (optional): If the user mentions specific files to include as context, build a combined stdin prompt with the question followed by filename headers and file contents.

## Workflow

1. Parse the user's argument to extract the question and any referenced files.
2. Construct the claude command:
   - **Without file context:**
     ```bash
     claude -p --dangerously-skip-permissions "<question>"
     ```
   - **With file context** (build a combined prompt and pipe via stdin):
     ```bash
     (echo "Question: <question>" && echo "" && echo "=== file1.py ===" && cat file1.py && echo "=== file2.py ===" && cat file2.py) | claude -p --dangerously-skip-permissions
     ```
3. Run the command from the current working directory using Bash. This skill intentionally bypasses Claude CLI permission checks because it is meant for fast second-opinion calls.
4. Present Claude's response to the user, clearly attributed as Claude's output.

## Notes

- Use `claude -p` for non-interactive (headless) mode.
- Do not specify `--model` - use Claude's default model from its config.
- Use `--dangerously-skip-permissions` because this skill is specifically for the bypass-permissions workflow.
- The command runs in the current working directory, so Claude has the same project context.
- Set a generous timeout (120s) since Claude may take time to respond.
- If the `claude` command fails, report the error to the user.
