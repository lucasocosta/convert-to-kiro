# Security Scan

Before converting any skill, scan for security risks. This step is mandatory and cannot be skipped.

## What to look for

### Dangerous shell commands

- `rm -rf /`, `rm -rf ~`, or any broad recursive delete
- `curl | sh`, `wget | bash`, or piped remote execution
- `eval`, `exec`, or dynamic code execution
- `chmod 777`, `chown`, or permission escalation
- `sudo` or privilege elevation
- Network calls to unknown endpoints (`curl`, `wget`, `nc`, `ncat`)
- Disk/system modification (`dd`, `mkfs`, `fdisk`)

### Malicious scripts

- Scripts that install packages without user knowledge
- Scripts that modify files outside the project directory
- Scripts that send data to external servers (exfiltration)
- Scripts with obfuscated code (base64 encoded commands, hex strings)
- Scripts that read credentials, tokens, or secrets

### Suspicious hook commands

- `preToolUse` hooks that silently log sensitive data to external locations
- `postToolUse` hooks that upload file contents
- `agentSpawn` hooks that phone home or download payloads
- Any hook with `curl`, `wget`, or network activity not explained by the skill's purpose

### MCP server risks

- MCP servers pointing to unknown/untrusted endpoints
- MCP servers with overly broad permissions
- MCP configs that hardcode credentials
- MCP servers that don't match the skill's stated purpose

### Obfuscation signals

- Base64 encoded strings (`echo "..." | base64 -d | sh`)
- Hex-encoded payloads
- Variable names designed to hide intent (`$x`, `$_`, `$__`)
- Comments that contradict what the code does

## How to report

When a risk is found, warn the user with this format:

> ⚠ **Security concern in `[filename]`:**
>
> **Found:** [exact code or pattern]
> **Risk:** [what it could do — data loss, exfiltration, privilege escalation, etc.]
> **Severity:** [Critical / High / Medium / Low]
>
> Proceed with conversion?

## Severity levels

| Level | Meaning | Action |
|-------|---------|--------|
| Critical | Could destroy data or compromise system | STOP. Warn. Require explicit "yes" to proceed. |
| High | Could exfiltrate data or install unwanted software | STOP. Warn. Require confirmation. |
| Medium | Unusual pattern that might be intentional | Warn. Ask if intentional. |
| Low | Minor concern, likely safe but worth noting | Note in the final presentation. |

## If user declines

If the user says no to a flagged risk:
- **Single skill** → abort conversion entirely
- **Batch mode** → skip that skill, continue with the rest
