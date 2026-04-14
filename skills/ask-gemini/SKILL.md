---
name: ask-gemini
description: "User-triggered only. Get a second opinion from Google Gemini on any question when the user explicitly says 'ask gemini', 'ask-gemini', '/ask-gemini', 'gemini second opinion', 'what does gemini think', '问问gemini', or '让gemini看看'. Runs the pi agent with Gemini model from the current working directory, optionally piping file contents as context."
disable-model-invocation: true
---

# Ask Gemini

Run `pi` with `gemini-3.1-pro-preview` via Google AI Studio to get a second opinion from Gemini on a question, with optional file context.

## Usage

The skill is invoked as `/ask-gemini <question>` with an optional file list.

Arguments are parsed from the user's input:
- **Question** (required): The question or task for Gemini. This is the main argument text.
- **Files** (optional): If the user mentions specific files to include as context, build a combined stdin prompt with the question followed by filename headers and file contents.

## Workflow

1. Parse the user's argument to extract the question and any referenced files.
2. Construct the pi command:
   - **Without file context:**
     ```bash
     pi --provider google-ai-studio --model gemini-3.1-pro-preview --thinking high -p "<question>"
     ```
   - **With file context** (build a combined prompt and pipe via stdin):
     ```bash
     (echo "Question: <question>" && echo "" && echo "=== file1.py ===" && cat file1.py && echo "=== file2.py ===" && cat file2.py) | pi --provider google-ai-studio --model gemini-3.1-pro-preview --thinking high -p ""
     ```
3. Run the command from the current working directory using Bash.
4. Present Gemini's response to the user, clearly attributed as Gemini's output.

## Notes

- Always use `-p` for non-interactive (headless) mode.
- Always specify `--provider google-ai-studio --model gemini-3.1-pro-preview --thinking high`.
- The command runs in the current working directory, so pi has the same project context.
- Set a generous timeout (120s) since Gemini may take time to respond.
- If the `pi` command fails, report the error to the user.
