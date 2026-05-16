---
name: convert-to-kiro
description: Convert agent skills from any format (Claude Code, generic markdown) to Kiro CLI best practices. Decides optimal output format (skill, skill+agent, steering, or power). Use when user mentions converting skills, migrating to Kiro, adapting agent instructions to Kiro format, or asks to transform a skill for Kiro CLI.
---

# Convert to Kiro

## Activation

This skill activates automatically when you ask to convert or migrate a skill to Kiro CLI format. Provide the path to the skill in your message.

**Input** can be:
- A single `.md` file path
- A skill folder path (containing SKILL.md or similar)
- A parent folder with multiple skill subfolders (batch mode)

Example prompts:
- "Convert ./skills/engineering/tdd to Kiro format"
- "Migrate all skills in ./skills/productivity/ to Kiro CLI"
- "Transform this skill to work with Kiro"

## Workflow

### 1. Read & Inventory

Read the input path. Determine mode:
- **Single file/folder** → analyze that skill
- **Batch (parent folder)** → list all skills found, present summary table, ask user to confirm before converting

For each skill, identify: name, description, main instructions, reference files, scripts, hooks, dependencies.

### 2. Analyze & Classify

Apply the [decision tree](references/decision-tree.md) to determine the best Kiro output format:

| Signal | Format |
|--------|--------|
| Pure instructions, on-demand | **Skill** |
| Always-on rules/conventions | **Steering** |
| Needs hooks, tools, or permissions | **Skill + Agent** |
| Needs MCP server + steering + docs | **Power** |

Announce your decision and reasoning to the user before proceeding.

### 3. Detect Project Conventions

Before converting, check if the skill contains **project-wide conventions** — file format definitions, naming standards, coding patterns that other skills or agents would also benefit from.

Signals:
- Defines how a specific file type should be formatted (e.g., ADR format, CONTEXT.md format)
- Establishes rules that apply beyond this single skill's scope
- Other skills in the project reference or would benefit from the same conventions

If detected, **ask the user**:
> "This skill contains conventions (e.g., [specific convention]). Are these project-wide standards that should always be active, or specific to this skill only?"
>
> - **Project-wide** → extract to `.kiro/steering/` (always available to all agents)
> - **Skill-specific** → keep in `references/` (only loaded with this skill)

Do NOT decide this autonomously — always ask.

### 4. Convert

Generate output following [Kiro formats reference](references/kiro-formats.md):

- Validate name: lowercase, hyphens, max 64 chars
- Validate description: max 1024 chars, includes trigger phrases ("Use when...")
- Move auxiliary docs to `references/` (lazy-loaded)
- Convert scripts to hooks where applicable
- Add `$ARGUMENTS` placeholders if skill accepts input
- Update internal links to point to `references/`

### 5. Validate

Run the [conversion checklist](references/conversion-checklist.md). Fix any issues before presenting output.

### 6. Present

Show the user:
- Files created (with paths)
- Format chosen and why
- Any decisions made or trade-offs

Ask: "Want me to adjust anything?"

## Rules

- **NEVER invent content** — do not add rules, behaviors, or instructions that are not in the original. If the original has 3 rules, the output has 3 rules. No "helpful additions".
- **NEVER remove content** — every instruction in the original must appear in the output
- **Restructure, don't rewrite** — you may add headings, bullet formatting, and structure for clarity, but the substance must be identical
- Preserve the original skill's intent and behavior exactly
- Match the language of the original skill (English → English, Portuguese → Portuguese)
- Never exceed 100 lines in SKILL.md — split to `references/` if needed
- Default output location: `.kiro/skills/<skill-name>/` — ask user if different
- In batch mode: present plan first, convert only after confirmation
- If unsure about format choice, ask the user instead of guessing
- Skills in Kiro activate by description matching, not slash commands — write descriptions accordingly
- The description MAY be improved with better trigger phrases, but the body content must remain faithful to the original
