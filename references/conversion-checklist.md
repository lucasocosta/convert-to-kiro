# Conversion Checklist

Run this checklist after converting a skill. All items must pass.

---

## SKILL.md Validation

- [ ] **Frontmatter present** — has `---` delimiters with `name` and `description`
- [ ] **Name valid** — lowercase, numbers, hyphens only. Max 64 characters. No spaces, underscores, or uppercase.
- [ ] **Name matches folder** — folder name equals the `name` field value
- [ ] **Description has triggers** — includes "Use when..." or equivalent activation phrases
- [ ] **Description length** — max 1024 characters
- [ ] **Body length** — SKILL.md body is ≤ 100 lines (excluding frontmatter)
- [ ] **No orphan content** — if body exceeds 100 lines, excess moved to `references/`
- [ ] **References linked** — any `references/` files are explicitly referenced from SKILL.md body
- [ ] **Language preserved** — output language matches original skill language

---

## Structure Validation

- [ ] **Correct location** — output is in `.kiro/skills/`, `.kiro/steering/`, `.kiro/agents/`, or `powers/`
- [ ] **No plugin.json needed** — did NOT create any registry file
- [ ] **Auxiliary files in `references/`** — not loose in the skill root (unless steering)
- [ ] **No empty files** — every file has meaningful content
- [ ] **Internal links work** — relative paths in markdown point to existing files

---

## Content Validation

- [ ] **Intent extracted** — the skill's INTENT (what it accomplishes) was identified separately from its MECHANISM (how the source platform implements it). The chosen format addresses the intent.
- [ ] **Mechanism translated, not copied** — references to the source platform's mechanism (`PreToolUse`, `.claude/settings.json`, CC `Bash` matcher, slash commands like `/foo`) are translated to Kiro equivalents (`preToolUse`, `.kiro/agents/*.json`, `execute_bash`, description-based activation). They are NOT preserved as instructional content.
- [ ] **No platform suffix in name** — names like `<skill>-claude-code` were stripped to `<skill>`. The Kiro version is platform-native.
- [ ] **Intent preserved** — the converted skill does exactly what the original did
- [ ] **No content lost** — all instructions, examples, and references are present, either directly or translated to the equivalent Kiro mechanism
- [ ] **No content invented** — did NOT add rules, behaviors, or instructions not in the original. If original has N rules, output has N rules.
- [ ] **Substance unchanged** — restructuring (headings, bullets) is OK, but wording changes must not alter meaning
- [ ] **Scripts handled correctly** — original scripts that were CC hooks became Kiro Agent hooks (not loose `references/` files). Standalone utilities or templates stay in `references/`.
- [ ] **Setup instructions removed when redundant** — if the original told the user to install something that Kiro now provides natively (e.g., the agent hook), those setup steps are dropped. The Kiro mechanism replaces them.
- [ ] **Arguments supported** — if original accepted input, uses `$ARGUMENTS` or `${N}` placeholders

---

## Agent Companion (if applicable)

- [ ] **Valid JSON** — agent file parses without errors
- [ ] **Name matches** — agent name matches the skill name
- [ ] **Hooks correct** — matchers use valid tool names (canonical or alias)
- [ ] **Exit codes documented** — if using exit 2 to block, the behavior is explained in the skill
- [ ] **Tools minimal** — only tools actually needed are listed
- [ ] **Resources include steering** — `file://.kiro/steering/**/*.md` present if relevant
- [ ] **Resources include skills** — `skill://.kiro/skills/**/SKILL.md` present

---

## Power (if applicable)

- [ ] **POWER.md frontmatter** — has `name`, `displayName`, `description`, `keywords`, `author`
- [ ] **mcp.json valid** — parses without errors, has `mcpServers` key
- [ ] **Env vars use `${}`** — no hardcoded secrets
- [ ] **Sections complete** — Overview, Onboarding, Workflows, Troubleshooting, Best Practices
- [ ] **steering/ files** — present if power has multiple workflows

---

## Steering (if applicable)

- [ ] **No frontmatter needed** — plain markdown (unless also a skill)
- [ ] **Descriptive filename** — reflects the domain (e.g., `code-conventions.md`)
- [ ] **One domain per file** — not mixing unrelated concerns
- [ ] **Explains why** — not just rules, but reasoning behind them

---

## Final Verification

- [ ] **Slash command works** — `/skill-name` would invoke correctly (folder name = command)
- [ ] **No naming conflicts** — name doesn't clash with existing Kiro commands or other skills
- [ ] **Lazy-loading friendly** — heavy content is in `references/`, not in SKILL.md body
