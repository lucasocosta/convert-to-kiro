---
name: convert-to-kiro
description: Convert agent skills from any format (Claude Code, generic markdown) to Kiro CLI best practices. Decides optimal output format (skill, skill+agent, steering, or power). Use when user mentions converting skills, migrating to Kiro, adapting agent instructions to Kiro format, or asks to transform a skill for Kiro CLI.
---

# Convert to Kiro

## Activation

This skill activates automatically when you ask to convert or migrate a skill to Kiro CLI format.

**Input**: a file path, a skill folder, or a parent folder (batch mode).

## Workflow

### 1. Read & Inventory

Read the input path. Determine mode:
- **Single file/folder** → analyze that skill
- **Batch (parent folder)** → list all skills found, present summary table, ask user to confirm before converting

For each skill, identify: name, description, main instructions, reference files, scripts, hooks, dependencies.

### 2. Security Scan

**STOP.** Before any conversion, scan the original skill for security risks. See [references/security-scan.md](references/security-scan.md) for what to look for.

If ANY risk is found, warn the user with details and do NOT proceed until user confirms.

### 3. Analyze & Classify

Apply the [decision tree](references/decision-tree.md) to determine the best Kiro output format:

| Signal | Format |
|--------|--------|
| Pure instructions, on-demand | **Skill** |
| Always-on rules/conventions | **Steering** |
| Needs hooks, tools, or permissions | **Skill + Agent** |
| Needs MCP server + steering + docs | **Power** |

Announce your decision and reasoning to the user before proceeding.

### 3. Detect Project Conventions

Check if the skill contains **project-wide conventions** (file formats, naming standards, coding patterns that other skills would benefit from). If detected, **ask the user**: project-wide (→ `.kiro/steering/`) or skill-specific (→ `references/`)? Do NOT decide autonomously.

### 4. Ask Installation Location

**STOP. Before writing any files, ask the user:**

> "Where should I save the converted skill?"
> - `.kiro/skills/` (this project only)
> - `~/.kiro/skills/` (global — available in all projects)

Wait for the answer before proceeding. Do NOT assume a default.

### 5. Convert

Generate output following [Kiro formats reference](references/kiro-formats.md):

- Validate name: lowercase, hyphens, max 64 chars
- Validate description: max 1024 chars, includes trigger phrases ("Use when...")
- Move auxiliary docs to `references/` (lazy-loaded)
- Convert scripts to hooks where applicable
- Add `$ARGUMENTS` placeholders if skill accepts input
- Update internal links to point to `references/`

### 6. Validate

Run the [conversion checklist](references/conversion-checklist.md). Fix any issues before presenting output.

### 7. Present

Show the user:
- Files created (with paths)
- Format chosen and why
- Any decisions made or trade-offs

Ask: "Want me to adjust anything?"

## Rules

- **NEVER invent content** — do not add rules, behaviors, or instructions that are not in the original. If the original has 3 rules, the output has 3 rules. No "helpful additions".
- **NEVER remove content** — every instruction in the original must appear in the output
- **Restructure, don't rewrite** — you may add headings, bullet formatting, and structure for clarity, but the substance must be identical
- **ALWAYS ask installation location** — never assume local or global without asking
- Preserve the original skill's intent and behavior exactly
- Match the language of the original skill (English → English, Portuguese → Portuguese)
- Never exceed 100 lines in SKILL.md — split to `references/` if needed
- In batch mode: present plan first, convert only after confirmation
- If unsure about format choice, ask the user instead of guessing
- Skills in Kiro activate by description matching, not slash commands — write descriptions accordingly
- The description MAY be improved with better trigger phrases, but the body content must remain faithful to the original
