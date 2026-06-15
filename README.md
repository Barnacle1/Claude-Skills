# Claude-Skills

A collection of reusable Claude prompts, Claude Code commands, and Cowork skills I've built and actually use. Everything here is open to fork, remix, and contribute to.

## What's in here

**Prompts** (`prompts/`)
Full prompt templates with context, instructions, and customization guidance. Start here if you're using Claude.ai or want to understand what a skill does before running it.

**Claude Code commands** (`.claude/commands/`)
Drop these into any repo's `.claude/commands/` folder and they become slash commands in Claude Code. No setup beyond that.

**Skills** (`.skill` files)
Installable Cowork skills. Download the `.skill` file and install via Settings > Capabilities in the Claude desktop app.

## Current skills

| File | What it does |
|---|---|
| `prompts/lovable-battlecard-template.md` | Two-step workflow for building a competitive intelligence battlecard hub in Lovable. Claude researches your competitors, you review, then paste into Lovable to build. |
| `.claude/commands/battlecard-research.md` | Slash command for the research step above. |
| `.claude/commands/battlecard-build.md` | Slash command for the Lovable build step above. |
| `interview-prep-external.skill` | Researches a company and interviewer, then produces a structured interview prep brief with predicted questions and smart asks. |
| `job-scout.skill` | Scouts job boards and company career pages for roles matching your background, scores them for fit, and drafts an email digest with the top matches. |

## How to use

- **Claude.ai**: copy the prompt from the relevant file in `prompts/` and paste it into a conversation.
- **Claude Code**: clone or fork this repo, copy `.claude/commands/` into your project root, and use `/battlecard-research` or `/battlecard-build` as slash commands.
- **Cowork**: download the `.skill` file and install via Settings > Capabilities.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). PRs welcome.
