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

### 3. Extract Intent vs Mechanism

**Before classifying, separate INTENT from MECHANISM.** See [references/intent-extraction.md](references/intent-extraction.md) for definitions, the translation table (CC mechanism → Kiro equivalent), and worked examples (git-guardrails, setup-pre-commit).

Apply the decision tree to **intent**, not mechanism. If a skill's intent maps to a Kiro-native mechanism (hook, agent, steering, MCP), use that mechanism — do NOT preserve the foreign mechanism as instructions.

### 4. Analyze & Classify

Apply the [decision tree](references/decision-tree.md) to the **intent** identified in Step 3:

| Intent signal | Format |
|---------------|--------|
| Pure instructions, on-demand | **Skill** |
| Always-on rules/conventions | **Steering** |
| Block/validate/format via hooks or restrict tools | **Skill + Agent** |
| Provide MCP server + steering + docs as a package | **Power** |

Announce your decision and reasoning to the user before proceeding. State the extracted intent explicitly.

### 5. Detect Project Conventions

Check if the skill contains **shared structural artifacts** that other skills would import literally — file-format templates, doc-structure conventions (e.g., "ADR.md format", "CONTEXT.md format"), glossary frameworks, naming-rule definitions.

This is NOT triggered by methodology, workflow, or general coding patterns (TDD, refactoring, deep modules, etc.) — those are skill-specific content even if other skills could "benefit" from them.

- **If detected**, ask the user: project-wide (→ `.kiro/steering/`) or skill-specific (→ `references/`)? Do NOT decide autonomously.
- **If NOT detected** (the common case), do not ask. Default to skill-specific and proceed silently to Step 6.

### 6. Ask Installation Location

**STOP. Before writing any files, ask the user:**

> "Where should I save the converted skill?"
> - `.kiro/skills/` (this project only)
> - `~/.kiro/skills/` (global — available in all projects)

Wait for the answer before proceeding. Do NOT assume a default.

### 7. Convert

Generate output following [Kiro formats reference](references/kiro-formats.md):

- Validate name: lowercase, hyphens, max 64 chars. Strip platform suffixes (e.g., `-claude-code`).
- Validate description: max 1024 chars, includes trigger phrases ("Use when...")
- Move auxiliary docs to `references/` (lazy-loaded)
- Translate scripts/hooks/configs from the source platform to the chosen Kiro mechanism (Agent hooks, MCP config, etc.) — do NOT keep them as instructional content if Kiro has a native equivalent
- Add `$ARGUMENTS` placeholders if skill accepts input
- Update internal links to point to `references/`

### 8. Validate

Run the [conversion checklist](references/conversion-checklist.md). Fix any issues before presenting output.

### 9. Present

Show the user:
- Files created (with paths)
- Format chosen and why (cite the extracted intent)
- Any decisions made or trade-offs

Ask: "Want me to adjust anything?"

## Rules

- **NEVER invent content** — do not add rules, behaviors, or instructions that are not in the original. If the original has 3 rules, the output has 3 rules. No "helpful additions".
- **NEVER remove content** — every instruction in the original must appear in the output, either directly or translated to the equivalent Kiro mechanism.
- **NEVER compress prose to fit the 100-line limit** — if the body would exceed 100 lines, extract whole sections (e.g., "Checklist Per Cycle", "Examples") to `references/` and replace with a one-line link. Do NOT shorten sentences, drop bullets, or collapse bulleted lists into inline prose.
- **Restructure, don't rewrite** — you may add headings, bullet formatting, and structure for clarity, but the substance and form (bullets stay bullets, examples stay examples) must remain identical.
- **Translate mechanism, preserve intent** — when the original platform's mechanism (CC hooks, settings JSON, slash commands) has a Kiro-native equivalent, translate to it. Intent and substance must remain identical.
- **ALWAYS ask installation location** — never assume local or global without asking
- Match the language of the original skill (English → English, Portuguese → Portuguese)
- In batch mode: present plan first, convert only after confirmation
- If unsure about format choice, ask the user instead of guessing
- Skills in Kiro activate by description matching, not slash commands — write descriptions accordingly
- The description MAY be improved with better trigger phrases, but the body content must remain faithful to the original
