# AI Commit Message Generator

Generate Conventional Commit-style messages directly from VS Code's Source Control view, or provide your own instructions for a team-specific format.

## Table of Contents
- [AI Commit Message Generator](#ai-commit-message-generator)
  - [Table of Contents](#table-of-contents)
  - [What it does](#what-it-does)
  - [How to run it](#how-to-run-it)
  - [Customize the prompt](#customize-the-prompt)
  - [Requirements](#requirements)
  - [Remote Development Limitation](#remote-development-limitation)
  - [What it uses](#what-it-uses)
  - [Benefits](#benefits)

## What it does

The extension uses Vertex AI to analyze your staged Git changes and write a professional commit message.

It is designed to produce messages in [Conventional Commits](https://www.conventionalcommits.org/) style with:

- an imperative subject line
- no trailing punctuation
- a short subject and more descriptive body
- a proper commit type such as `feat`, `fix`, `refactor`, `docs`, or `chore`

## How to run it

The command is available in the Git SCM toolbar as a wand icon and also in the Command Palette as:

- `Google Agent Platform: Generate Commit Message`

## Customize the prompt

Set `vertexAiChat.commitMessagePrompt` when the default Conventional Commits instructions do not match your preferred format:

```json
{
  "vertexAiChat.commitMessagePrompt": "Write one concise commit subject in imperative tense. Output only the subject."
}
```

The setting is resource-scoped, so it can be defined globally, for a workspace, or for an individual folder in a multi-root workspace. The Source Control action reads the setting for the selected repository.

A non-empty value completely replaces the built-in system prompt. Include every formatting and output constraint you require. Leave the setting empty to use the default Conventional Commits prompt.

## Requirements

- The workspace must use Git with staged changes.
- The built-in `vscode.git` extension API must be available in the same VS Code extension host as this extension.

## Remote Development Limitation

VS Code extension APIs cannot be consumed across local/UI and remote/workspace extension hosts. If Git runs remotely while this extension runs locally, commit-message generation shows a warning and is unavailable for that window.

This limitation affects only the commit-message helper. Vertex AI models, chat, workspace file access through VS Code, and tool calling continue to work normally.

## What it uses

The message generator sends your staged diff to `gemini-3-flash-preview` and streams the response into the Git commit input box.

It also records usage metrics so the cost dashboard can show the token impact of the request.

## Benefits

- Saves time on commit message writing
- Encourages consistent commit formatting
- Works without API keys, using your configured Google Cloud project credentials
