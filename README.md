# convert-to-kiro

A Kiro CLI skill that converts agent skills from any format (Claude Code, generic markdown, etc.) to Kiro CLI best practices.

## What it does

Given a skill in any format, this skill:

1. Reads and analyzes the original skill's structure
2. Decides the optimal Kiro output format (skill, steering, skill+agent, or power)
3. Converts to the chosen format following Kiro CLI conventions
4. Validates the output against a comprehensive checklist

## Installation

### Quick install (paste this to your LLM)

**Project-level** (this project only):
```
Install the convert-to-kiro skill from https://github.com/lucasocosta/convert-to-kiro into .kiro/skills/convert-to-kiro/. Clone the repo to /tmp, copy SKILL.md, references/, and kiro-cli-reference.md into the skill folder, then clean up.
```

**Global** (all projects):
```
Install the convert-to-kiro skill from https://github.com/lucasocosta/convert-to-kiro into ~/.kiro/skills/convert-to-kiro/. Clone the repo to /tmp, copy SKILL.md, references/, and kiro-cli-reference.md into the skill folder, then clean up.
```

### Manual install

See [INSTALL.md](./INSTALL.md) for step-by-step commands.

## Usage

The skill activates automatically when you ask Kiro to convert a skill. Examples:

```
Convert the skill at ./skills/engineering/tdd to Kiro format
Migrate all skills in ./skills/productivity/ to Kiro CLI
Transform this skill to work with Kiro
```

**Input** can be:
- A single `.md` file
- A skill folder (containing SKILL.md or similar)
- A parent folder with multiple skill subfolders (batch mode)

## Output Formats

The skill decides the best format based on what the original skill needs:

| Original skill... | Becomes |
|-------------------|---------|
| Pure instructions, on-demand | **Skill** (`.kiro/skills/`) |
| Always-on rules/conventions | **Steering** (`.kiro/steering/`) |
| Needs hooks, tools, or permissions | **Skill + Agent** |
| Needs MCP server + steering + docs | **Power** |

## Files

```
convert-to-kiro/
├── SKILL.md                        # Main skill instructions
├── kiro-cli-reference.md           # Complete Kiro CLI reference (used during conversion)
└── references/
    ├── kiro-formats.md             # Output format specifications
    ├── decision-tree.md            # Format selection logic
    ├── conversion-checklist.md     # Post-conversion validation
    └── examples.md                 # Before/after conversion examples
```

## Principles

- **Never invent content** — output preserves the original's substance exactly
- **Never remove content** — every instruction carries over
- **Restructure, don't rewrite** — formatting improves, meaning stays
- **Ask when ambiguous** — project conventions vs skill-specific content is always clarified with the user
