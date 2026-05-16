# Decision Tree: Choosing the Output Format

Use this tree to determine the best Kiro CLI format for a given skill.

---

## Step 0 — Mandatory: Extract Intent vs Mechanism

**Apply this BEFORE the decision tree.**

Skills written for other platforms (Claude Code, Cursor, generic markdown) describe behavior in terms of that platform's mechanism. Kiro often has a native equivalent. Confusing intent with mechanism leads to wrong format choices.

### Definitions

- **INTENT** — what the skill's behavior accomplishes for the user/agent. Example: "block dangerous git commands", "auto-format files after writes", "inject git status on agent spawn", "give the agent a list of testing strategies".
- **MECHANISM** — how the original platform implements that intent. Example: "PreToolUse hook in `.claude/settings.json`", "subagent Markdown file", "slash command in `~/.claude/commands/`".

### How to extract

Ask: *"If I ignore HOW the original platform does this, what is the user trying to achieve?"*

Then check: *"Does Kiro have a native way to express that intent?"*

| If the original… | Kiro-native equivalent |
|------------------|------------------------|
| Tells you how to install a CC `PreToolUse` hook | Kiro Agent with `preToolUse` hook embedded |
| Tells you how to install a CC `PostToolUse` hook | Kiro Agent with `postToolUse` hook embedded |
| Defines a CC subagent (`.claude/agents/*.md`) | Kiro Agent (`.kiro/agents/*.json`) |
| Configures an MCP server in `.claude/mcp.json` | Kiro Agent with `mcpServers` or a Power |
| Defines a slash command (`/foo`) | Kiro Skill with description triggers |
| Hardcodes always-on rules in CLAUDE.md | Kiro Steering (`.kiro/steering/*.md`) |
| Provides scripts to run as hooks | Kiro Agent hooks (script becomes the hook command) |

### Anti-patterns to refuse

1. **"Setup skill" trap** — treating a skill whose intent is a hook/agent behavior as a pure instructional Skill that teaches the user to install something. If Kiro has the native mechanism, the conversion *uses* it; it does not document how to install it.
2. **"Translate the docs" trap** — copying CC-specific terminology (`PreToolUse`, `Bash` matcher, `.claude/settings.json`) into the Kiro output verbatim. Translate to Kiro nomenclature (`preToolUse`, `execute_bash`, `.kiro/agents/*.json`).
3. **"Keep the platform name" trap** — preserving suffixes like `-claude-code` in the Kiro skill name. Strip them; the Kiro version is platform-native.

### Worked example

**Original** (Claude Code): a skill called `git-guardrails-claude-code` whose body teaches the user to copy a hook script and add a `PreToolUse` entry to `.claude/settings.json`.

- **Intent**: block dangerous git commands before they execute.
- **Mechanism (CC)**: `PreToolUse` hook with `Bash` matcher in `.claude/settings.json`.
- **Mechanism (Kiro)**: `preToolUse` hook with `execute_bash` matcher in `.kiro/agents/git-guardrails.json`.
- **Wrong conversion**: a Skill named `git-guardrails-claude-code` that contains the same setup instructions, just relabeled.
- **Right conversion**: a Skill+Agent named `git-guardrails`. The script lives in `references/`, the hook is registered in the agent JSON, the SKILL.md documents what the protection does and how to invoke the agent.

Once intent is extracted and any Kiro-native translation is identified, proceed to Step 1.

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
