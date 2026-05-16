# AGENTS.md

## Project Overview

This is a Kiro CLI skill for converting agent skills from other formats to Kiro CLI best practices.

## Structure

- `SKILL.md` — Main skill file (frontmatter + instructions). Must stay under 100 lines.
- `references/` — Supporting docs loaded on-demand by the skill. No line limit.
- `kiro-cli-reference.md` — Comprehensive Kiro CLI reference used as knowledge base during conversion.

## Conventions

- All markdown files use standard GitHub-flavored markdown
- SKILL.md frontmatter must have `name` (max 64 chars, lowercase+hyphens) and `description` (max 1024 chars)
- Reference files are linked from SKILL.md and loaded lazily by Kiro
- Keep SKILL.md actionable and concise — detailed content goes in `references/`

## When editing

- Changes to SKILL.md must not exceed 100 lines (excluding frontmatter)
- Changes to `references/` should maintain the existing structure (checklist, decision-tree, examples, formats)
- The `kiro-cli-reference.md` should be updated when Kiro CLI releases new features or changes behavior
- Test any changes by running a conversion and validating the output
