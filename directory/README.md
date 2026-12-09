# n8n Workflow Tools

A Claude skill that makes n8n workflows portable. It replaces hardcoded absolute file paths with named placeholders, and keeps the real paths in a config file.

It is a set of instructions for Claude. It holds no program. Claude reads and edits your workflow files itself, so the result is marked as not machine-checked.

This is an independent project. It is not affiliated with or endorsed by n8n.

## What it does

- **Make portable.** Finds absolute paths in workflow files and replaces each with a placeholder such as `{{INPUT_DIR}}`. Writes the paths to `config.json`.
- **Fill in.** On another machine, puts that machine's paths back in place of the placeholders.

Claude shows every change first and edits nothing until you approve. Commit or copy your workflows before you start.

## How to use it

Ask Claude, for example: "make the workflows in ./workflows portable".

## Data and privacy

- The skill collects nothing and sends nothing.
- Claude reads and, after you approve, edits the workflow files in the folder you name.
- File paths can reveal user names and folder names. Check `config.json` before you publish it.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Licence

CC0-1.0. See `LICENSE`.
