# Intent vs Mechanism Extraction

Used by the convert-to-kiro skill in Step 3 of its workflow. **You must consult
this file before classifying any skill.**

## Definitions

- **INTENT** — what the skill's behavior accomplishes for the user/agent at runtime.
  Examples:
  - "Block dangerous git commands before they execute"
  - "Auto-format files after writes"
  - "Inject git context when the agent spawns"
  - "Teach test-first development methodology"
  - "Configure git pre-commit hooks for the user's repo"

- **MECHANISM** — how the source platform implements the intent. The implementation
  detail, the wiring. Examples:
  - "Claude Code PreToolUse hook in `.claude/settings.json` with matcher `Bash`"
  - "Subagent definition at `.claude/agents/foo.md`"
  - "Slash command at `~/.claude/commands/foo.md`"
  - "MCP server entry in `.claude/mcp.json`"
  - "`disable-model-invocation: true` frontmatter field"
  - "`argument-hint:` frontmatter field"

## How to extract

Ask: *"If I ignore HOW the original platform does this, what is the user trying to achieve?"*

Then check: *"Does Kiro have a native way to express that intent?"*

| Original mechanism | Kiro-native equivalent |
|---|---|
| CC `PreToolUse` hook to block | Agent `preToolUse` hook (matcher `execute_bash`, exit 2) |
| CC `PostToolUse` hook to format | Agent `postToolUse` hook |
| CC subagent (`.claude/agents/*.md`) | Agent (`.kiro/agents/*.json`) |
| CC MCP config (`.claude/mcp.json`) | Agent `mcpServers` block, or a Power |
| CC slash command (`/foo`) | Skill with description triggers |
| CC always-on rules in CLAUDE.md | Steering (`.kiro/steering/*.md`) |
| Hook scripts | Agent hook commands (script becomes the hook command) |
| `argument-hint:` frontmatter | `$ARGUMENTS` placeholder in body; preserve hint as a sentence |
| `disable-model-invocation:` frontmatter | Drop field; tighten description with explicit triggers |

## Apply the decision tree to INTENT, not MECHANISM

If the intent maps to a Kiro-native mechanism, the converted skill USES that
mechanism. It does NOT teach the user to install it. The agent's own runtime
provides the behavior.

## Anti-patterns to refuse

1. **Setup-skill trap.** A skill whose intent is a hook/agent behavior should NOT
   become a pure instructional Skill that documents how to install something.
   *Example*: `git-guardrails-claude-code` (intent: block dangerous git commands).
   Wrong: a Skill with installation instructions. Right: Skill+Agent with the
   hook embedded in the agent JSON.

2. **Translate-the-docs trap.** Copying CC-specific terminology (`PreToolUse`,
   `Bash` matcher, `.claude/settings.json`) verbatim into Kiro output instead
   of translating to (`preToolUse`, `execute_bash`, `.kiro/agents/*.json`).

3. **Keep-the-platform-name trap.** Preserving suffixes like `-claude-code` in
   the Kiro skill name. Strip them.

4. **User-tooling-as-Kiro-hook trap (inverse).** Wrongly classifying a skill
   that configures git-side or CI-side hooks (Husky, pre-commit, lefthook) as
   Skill+Agent because the word "hook" appears in the description. Those hooks
   run in the user's git/CI, not at Kiro tool-call time. They have NO Kiro
   lifecycle event to bind to. Output: pure Skill.
   *Example*: `setup-pre-commit` (intent: configure Husky in user's repo).
   Right format: Skill (no Agent JSON).

## Worked example: git-guardrails-claude-code

Original (Claude Code): a skill called `git-guardrails-claude-code` whose body
teaches the user to copy a hook script and add a `PreToolUse` entry to
`.claude/settings.json`.

| | Value |
|---|---|
| Intent | Block dangerous git commands before they execute |
| Mechanism (CC) | `PreToolUse` hook with `Bash` matcher in `.claude/settings.json` |
| Mechanism (Kiro) | `preToolUse` hook with `execute_bash` matcher in `.kiro/agents/git-guardrails.json` |
| Wrong conversion | Skill named `git-guardrails-claude-code` with the same setup instructions in Kiro nomenclature |
| Right conversion | Skill+Agent named `git-guardrails`. Hook script lives in `references/`. Agent JSON registers the hook. SKILL.md documents what the protection does. |

## Counter-example: setup-pre-commit

| | Value |
|---|---|
| Intent | Configure Husky pre-commit hooks in the user's repo |
| Mechanism (original) | Documentation that walks the user through `npx husky init` etc. |
| Mechanism (Kiro) | None — git hooks are git-side, not Kiro-side |
| Wrong conversion | Skill+Agent (because "hook" word) |
| Right conversion | Skill (pure documentation, no Kiro-side mechanism applies) |

The distinguishing question: **does the original skill enforce behavior at the
agent's tool-call time, OR set up something for the user's environment?** If
the former, translate to Kiro mechanism. If the latter, preserve as a Skill.

Once intent is extracted and any Kiro-native translation is identified, return
to SKILL.md Step 4 and apply the decision tree.
