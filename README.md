# English Academic Paper Writing Guide (硕士研究生英语论文写作指导)

A Claude Code skill that acts as an academic writing coach for Chinese STEM master's students writing English-language papers.

## What This Is

This is a **Claude Code skill** — a specialized prompt that transforms Claude into an academic writing coach. When invoked, Claude applies the conventions, structures, and language patterns of English academic writing to help you draft, revise, or polish your manuscript.

## Features

- **Complete IMRAD structure guidance** (Introduction, Methods, Results, Discussion)
- **Section-by-section writing rules** with tense conventions and common patterns
- **CARS model** for introductions (Swales 1990)
- **Literature review strategies** (chronological, thematic, methodological)
- **Chinese-English L1 transfer fixes** (articles, subject-verb agreement, tenses, countable nouns)
- **Revision checklist** for pre-submission quality assurance
- **Interactive coaching mode** that diagnoses problems before suggesting fixes

## Installation

### Option 1: As a global skill

Copy this repo into `~/.claude/skills/`:

```bash
git clone https://github.com/YOUR_USERNAME/english-writing-guide.git
mkdir -p ~/.claude/skills/english-writing-guide
cp english-writing-guide/SKILL.md ~/.claude/skills/english-writing-guide/
```

### Option 2: As a project skill

Copy `SKILL.md` to `.claude/skills/english-writing-guide/` in your project:

```bash
mkdir -p your-project/.claude/skills/english-writing-guide
cp SKILL.md your-project/.claude/skills/english-writing-guide/
```

## Usage

Invoke in Claude Code by typing:

```
/english-writing-guide
```

Or say: "英语论文写作指导", "帮我看一下论文", "revise my abstract", etc.

## File Structure

```
english-writing-guide/
├── README.md     # This file
└── SKILL.md      # The skill prompt (all writing rules and conventions)
```

## License

CC0 — free to use, modify, and share.
