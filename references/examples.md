# Conversion Examples

Real before/after examples showing how Claude Code skills convert to Kiro CLI formats.

---

## Example 1: Simple Skill (tdd)

### Before (Claude Code)

```
skills/engineering/tdd/
├── SKILL.md
├── tests.md
├── mocking.md
├── refactoring.md
├── interface-design.md
└── deep-modules.md
```

SKILL.md frontmatter:
```yaml
---
name: tdd
description: Test-driven development with red-green-refactor loop. Use when user wants to build features or fix bugs using TDD, mentions "red-green-refactor", wants integration tests, or asks for test-first development.
---
```

### After (Kiro CLI — Skill)

```
.kiro/skills/tdd/
├── SKILL.md
└── references/
    ├── tests.md
    ├── mocking.md
    ├── refactoring.md
    ├── interface-design.md
    └── deep-modules.md
```

**Changes:**
- Moved auxiliary `.md` files into `references/`
- Updated links in SKILL.md: `[tests.md](tests.md)` → `[tests.md](references/tests.md)`
- Name and description unchanged (already valid)
- No agent needed (pure instructions, no hooks/tools)

**Decision:** Pure Skill — on-demand instructions, no tools or hooks required.

---

## Example 2: Always-On Style (caveman)

### Before (Claude Code)

```
skills/productivity/caveman/
└── SKILL.md
```

SKILL.md content: Rules for ultra-compressed communication mode that should change how the agent responds.

### After (Kiro CLI — Skill, NOT Steering)

```
.kiro/skills/caveman/
└── SKILL.md
```

**Decision:** Stays as Skill (not Steering) because it's invoked on-demand (`/caveman`), not always active. The user chooses when to activate compressed mode.

**If it were always-on**, it would become:
```
.kiro/steering/communication-style.md
```

---

## Example 3: Hooks Required (git-guardrails)

### Before (Claude Code)

```
skills/misc/git-guardrails-claude-code/
└── SKILL.md
```

The skill instructs the agent to set up hooks that block dangerous git commands (push, reset --hard, clean, etc.).

### After (Kiro CLI — Skill + Agent)

```
.kiro/skills/git-guardrails/
├── SKILL.md              # Instructions explaining the guardrails
└── references/
    └── blocked-commands.md

.kiro/agents/git-guardrails.json
```

**Agent JSON:**
```json
{
  "name": "git-guardrails",
  "description": "Agent with git safety hooks that block dangerous commands",
  "tools": ["read", "write", "shell"],
  "allowedTools": ["read"],
  "resources": [
    "file://.kiro/steering/**/*.md",
    "skill://.kiro/skills/**/SKILL.md"
  ],
  "hooks": {
    "preToolUse": [
      {
        "matcher": "execute_bash",
        "command": "python3 .kiro/scripts/validate-git-command.py"
      }
    ]
  }
}
```

**Validator script** (`.kiro/scripts/validate-git-command.py`):
```python
import sys, json

BLOCKED = ["push --force", "reset --hard", "clean -f", "branch -D"]
event = json.load(sys.stdin)
cmd = event.get("tool_input", {}).get("command", "")

for blocked in BLOCKED:
    if blocked in cmd:
        print(f"BLOCKED: '{blocked}' is a dangerous git operation.", file=sys.stderr)
        sys.exit(2)

sys.exit(0)
```

**Decision:** Skill + Agent — the original skill's purpose is to block commands, which requires `preToolUse` hooks with exit code 2.

---

## Example 4: Batch Conversion

### Input

```
/convert-to-kiro ./skills/engineering/
```

### Agent presents plan

```
Found 10 skills in ./skills/engineering/. Analysis:

| Skill | Format | Reason |
|-------|--------|--------|
| diagnose | Skill | Pure instructions |
| grill-with-docs | Skill | Instructions + references |
| triage | Skill | Instructions + references |
| improve-codebase-architecture | Skill | Instructions only |
| setup-matt-pocock-skills | Skill | Setup instructions |
| tdd | Skill | Instructions + 5 reference files |
| to-issues | Skill | Instructions only |
| to-prd | Skill | Instructions only |
| zoom-out | Skill | Simple instructions |
| prototype | Skill | Instructions only |

All are pure instruction skills — no hooks or MCP needed.

Proceed with conversion? (y/n)
```

---

## Example 5: Knowledge Base → Power

### Before (hypothetical)

A skill that provides testing strategies documentation with multiple topics and needs a test runner MCP server.

### After (Kiro CLI — Power)

```
powers/testing-strategies/
├── POWER.md
├── mcp.json
└── steering/
    ├── unit-testing.md
    ├── integration-testing.md
    └── e2e-testing.md
```

**POWER.md frontmatter:**
```yaml
---
name: "testing-strategies"
displayName: "Testing Strategies"
description: "Comprehensive testing guidance with integrated test runner. Covers unit, integration, and e2e patterns."
keywords: [testing, tdd, unit-tests, integration, e2e]
author: "author-name"
---
```

**mcp.json:**
```json
{
  "mcpServers": {
    "test-runner": {
      "command": "npx",
      "args": ["-y", "test-runner-mcp"],
      "env": {
        "PROJECT_ROOT": "${PWD}"
      }
    }
  }
}
```

**Decision:** Power — combines documentation (steering/), MCP server (test runner), and instructions (POWER.md) as a self-contained package.
