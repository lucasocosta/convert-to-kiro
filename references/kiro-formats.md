# Kiro CLI Output Formats

Reference for the conversion skill. Describes each output format and when to use it.

---

## 1. Skill (`.kiro/skills/<name>/`)

The most common format. Pure instructions, activated on-demand.

### Structure

```
skill-name/
├── SKILL.md           # Required — frontmatter + instructions
└── references/        # Optional — lazy-loaded docs
    ├── guide.md
    └── examples.md
```

### SKILL.md Format

```markdown
---
name: skill-name
description: What it does. Use when [specific triggers].
---

# Title

[Instructions — max 100 lines in this file]
[Link to references/ for detailed content]
```

### Constraints

| Field | Rules |
|-------|-------|
| `name` | Lowercase, numbers, hyphens only. Max 64 chars. |
| `description` | Max 1024 chars. Must include "Use when..." triggers. |
| SKILL.md body | Max ~100 lines. Split to `references/` if longer. |
| `references/` | Loaded only when instructions reference them. |

### Activation

- Automatic: Kiro matches user request against description
- Manual: `/skill-name [arguments]`
- Arguments: `$ARGUMENTS`, `${1}`, `${2}` placeholders in body

### Location

- Project: `.kiro/skills/skill-name/`
- Global: `~/.kiro/skills/skill-name/`

---

## 2. Steering (`.kiro/steering/`)

Always-on rules. Loaded into every interaction automatically.

### Structure

```
.kiro/steering/
└── filename.md        # Plain markdown, no frontmatter needed
```

### When to Use

- Coding conventions that should ALWAYS apply
- Communication style rules
- Project-specific terminology
- Architecture decisions

### Best Practices

- One domain per file
- Descriptive filenames: `code-conventions.md`, `api-standards.md`
- Explain the "why", not just the "what"
- Include code examples (before/after)
- No secrets

### Foundational Files (special treatment)

| File | Purpose |
|------|---------|
| `product.md` | Product purpose, users, features |
| `tech.md` | Frameworks, libs, constraints |
| `structure.md` | File org, naming, architecture |

---

## 3. Skill + Agent (`.kiro/skills/` + `.kiro/agents/`)

When a skill needs hooks, tool restrictions, or specific permissions.

### Structure

```
.kiro/
├── skills/skill-name/
│   ├── SKILL.md           # Instructions
│   └── references/
└── agents/skill-name.json # Agent config with hooks/tools
```

### Agent JSON (companion)

```json
{
  "name": "skill-name",
  "description": "Agent that enforces skill-name behavior",
  "prompt": "file://../skills/skill-name/SKILL.md",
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
        "command": "path/to/validator.sh"
      }
    ],
    "postToolUse": [
      {
        "matcher": "fs_write",
        "command": "formatter-command"
      }
    ]
  }
}
```

### When to Use

- Skill needs to block dangerous commands (preToolUse exit 2)
- Skill needs auto-formatting after writes
- Skill needs restricted tool access
- Skill needs context injection on spawn

---

## 4. Power (`powers/<name>/`)

Full package: instructions + MCP server + steering. The most complete format.

### Structure

**Simple:**
```
power-name/
├── mcp.json         # MCP server config
└── POWER.md         # Metadata + docs + steering
```

**Complex:**
```
power-name/
├── mcp.json         # MCP server config
├── POWER.md         # Overview + common patterns
└── steering/        # Dynamic content on-demand
    ├── workflow-a.md
    └── workflow-b.md
```

**Knowledge base (no MCP):**
```
power-name/
├── POWER.md         # Overview
└── steering/        # Knowledge repository
    ├── topic-a.md
    └── topic-b.md
```

### POWER.md Format

```markdown
---
name: "power-name"
displayName: "Display Name"
description: "Clear description — max 3 sentences"
keywords: [keyword1, keyword2]
author: "author"
---

# Display Name

## Overview
[What, why, capabilities]

## Onboarding
### Prerequisites
### Installation
### Configuration

## Common Workflows
### Workflow 1: Name
[Steps, examples, common errors]

## Troubleshooting
[Connection issues, tool errors]

## Best Practices
[List]

## Configuration
[Env vars, setup]
```

### mcp.json Format

```json
{
  "mcpServers": {
    "server-name": {
      "command": "command",
      "args": ["args"],
      "env": {
        "ENV_VAR": "${ENV_VAR}"
      }
    }
  }
}
```

### When to Use

- Skill requires an MCP server to function
- Skill combines instructions + tools + knowledge base
- Skill is meant to be distributed as a self-contained package
