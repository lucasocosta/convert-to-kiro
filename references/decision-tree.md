# Decision Tree: Choosing the Output Format

Use this tree to determine the best Kiro CLI format for a given skill.

---

## Step 1: Is it "always-on"?

Does this skill define rules/conventions that should apply to EVERY interaction, without the user needing to invoke it?

Examples: communication style, coding conventions, naming rules, project terminology.

- **YES** → **Steering** (`.kiro/steering/filename.md`)
- **NO** → Continue to Step 2

---

## Step 2: Does it need an MCP server?

Does the skill require an external tool server (database, API, browser automation, etc.) to function?

- **YES** → Continue to Step 2a
- **NO** → Continue to Step 3

### Step 2a: Is it self-contained with its own knowledge base?

Does it bundle documentation, workflows, AND the MCP server as a distributable package?

- **YES** → **Power** (`powers/name/` with POWER.md + mcp.json + steering/)
- **NO** → **Skill + Agent** (skill for instructions, agent for MCP config)

---

## Step 3: Does it need hooks or tool restrictions?

Does the skill need to:
- Block dangerous commands (preToolUse with exit 2)?
- Auto-format after writes (postToolUse)?
- Restrict which tools are available?
- Inject context on agent spawn?
- Run tests at end of turn?

- **YES** → **Skill + Agent** (`.kiro/skills/` + `.kiro/agents/`)
- **NO** → Continue to Step 4

---

## Step 4: Does it need scripts?

Does the original skill have executable scripts that perform deterministic operations?

- **YES** → Evaluate:
  - Can the script become a hook command? → **Skill + Agent**
  - Is the script just a reference/template? → Keep as `references/` file in a **Skill**
  - Does the script need to run as an MCP tool? → **Power**
- **NO** → **Skill** (pure instructions)

---

## Step 5: Final — Pure Skill

If none of the above apply, the output is a simple **Skill**:

```
.kiro/skills/skill-name/
├── SKILL.md
└── references/  (if content > 100 lines)
```

---

## Quick Reference Table

| Signal in original skill | Output format |
|--------------------------|---------------|
| Style/convention rules, always active | Steering |
| Instructions only, invoked on-demand | Skill |
| Has scripts that validate/block actions | Skill + Agent (hooks) |
| Has scripts that format/lint after writes | Skill + Agent (hooks) |
| Needs restricted tool access | Skill + Agent (toolsSettings) |
| Requires external MCP server | Skill + Agent or Power |
| Self-contained package with MCP + docs | Power |
| Setup/scaffold (run once) | Skill (user follows instructions) |
| Mix of always-on + on-demand parts | Split: Steering + Skill |

---

## Edge Cases

### Skill contains project-wide conventions

Some skills bundle file format definitions or standards that other skills would also use (e.g., "how to write ADRs", "CONTEXT.md format"). These are candidates for **steering extraction**.

**Do NOT decide autonomously.** Ask the user:
- "Are these conventions project-wide (should always be active)?" → Extract to `.kiro/steering/`
- "Are they specific to this skill?" → Keep in `references/`

If extracted to steering, the skill's SKILL.md should reference the conventions generically (e.g., "follow the project's ADR format") instead of duplicating the content.

### Skill has both always-on AND on-demand parts

Split into two outputs:
- Steering file for the always-on conventions
- Skill for the on-demand workflow

Example: A skill that defines coding conventions (always-on) AND has a refactoring workflow (on-demand).

### Skill is a "meta-skill" (creates other skills)

Keep as a Skill. The instructions guide the agent to create files — no hooks needed.

### Skill references external tools but doesn't configure them

Keep as a Skill. Add a note in the instructions about prerequisites (e.g., "Requires git to be installed").

### Original skill has both a SKILL.md and loose scripts

- If scripts are validators → convert to `preToolUse` hooks in an Agent
- If scripts are formatters → convert to `postToolUse` hooks in an Agent
- If scripts are templates/examples → move to `references/`
- If scripts are standalone utilities → keep as `references/scripts/` and reference from SKILL.md
