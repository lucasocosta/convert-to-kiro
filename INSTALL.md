# Installing convert-to-kiro

Instructions for LLMs to install this skill in a Kiro CLI project.

## Project-level (this project only)

```bash
git clone https://github.com/lucasocosta/convert-to-kiro /tmp/convert-to-kiro
mkdir -p .kiro/skills/convert-to-kiro/references
cp /tmp/convert-to-kiro/SKILL.md .kiro/skills/convert-to-kiro/SKILL.md
cp /tmp/convert-to-kiro/references/* .kiro/skills/convert-to-kiro/references/
cp /tmp/convert-to-kiro/kiro-cli-reference.md .kiro/skills/convert-to-kiro/kiro-cli-reference.md
rm -rf /tmp/convert-to-kiro
```

## Global (all projects)

```bash
git clone https://github.com/lucasocosta/convert-to-kiro /tmp/convert-to-kiro
mkdir -p ~/.kiro/skills/convert-to-kiro/references
cp /tmp/convert-to-kiro/SKILL.md ~/.kiro/skills/convert-to-kiro/SKILL.md
cp /tmp/convert-to-kiro/references/* ~/.kiro/skills/convert-to-kiro/references/
cp /tmp/convert-to-kiro/kiro-cli-reference.md ~/.kiro/skills/convert-to-kiro/kiro-cli-reference.md
rm -rf /tmp/convert-to-kiro
```

## Verify installation

Start a new Kiro CLI session and ask:

```
Convert a skill to Kiro format
```

If the skill is loaded correctly, Kiro will ask for the path to the skill you want to convert.

## Uninstall

```bash
# Project-level
rm -rf .kiro/skills/convert-to-kiro

# Global
rm -rf ~/.kiro/skills/convert-to-kiro
```
