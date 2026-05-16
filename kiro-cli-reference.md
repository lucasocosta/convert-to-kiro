# Kiro CLI — Referência Completa para Conversão de Skills

> Documento de referência interno para guiar a conversão de skills do formato Claude Code para o formato Kiro CLI.

---

## 1. Visão Geral da Arquitetura

O Kiro CLI organiza tudo dentro de uma pasta `.kiro/` no projeto (ou `~/.kiro/` para configurações globais):

```
.kiro/
├── agents/              # Custom agents (JSON)
│   └── my-agent.json
├── skills/              # Skills (pastas com SKILL.md)
│   └── pr-review/
│       ├── SKILL.md
│       └── references/
│           └── checklist.md
├── steering/            # Steering files (markdown)
│   └── conventions.md
└── settings/
    └── mcp.json         # MCP servers (workspace-level)
```

**Escopo global** (`~/.kiro/`):
```
~/.kiro/
├── agents/
├── skills/
├── steering/
└── settings/
    └── mcp.json
```

**Precedência**: workspace > global (mesmo nome → workspace vence).

---

## 2. Skills no Kiro CLI

### 2.1 Conceito

Skills são **pacotes de instruções portáveis** (markdown). Seguem o padrão aberto [Agent Skills](https://agentskills.io/specification).

- **Não têm tools, model, ou permissões** — são consumidas por agents
- **Lazy-loading**: no startup, apenas `name` + `description` são lidos. O conteúdo completo é carregado sob demanda
- **Ativação**: automática (matching por description) ou manual (`/skill-name`)

### 2.2 Estrutura de Arquivos

```
skill-name/
├── SKILL.md           # Obrigatório — frontmatter + instruções
└── references/        # Opcional — docs detalhados carregados sob demanda
    ├── guide.md
    └── examples.md
```

### 2.3 Formato do SKILL.md

```markdown
---
name: skill-name
description: O que faz e quando ativar. Use when [triggers específicos].
---

# Título da Skill

## Instruções

[Conteúdo markdown com as instruções para o agente]
```

**Frontmatter obrigatório:**

| Campo | Regras |
|-------|--------|
| `name` | Lowercase, números, hífens. Max 64 chars. |
| `description` | Trigger de ativação. Max 1024 chars. |

### 2.4 Localização

| Local | Escopo | Uso |
|-------|--------|-----|
| `.kiro/skills/` | Workspace | Workflows do projeto/time |
| `~/.kiro/skills/` | Global | Workflows pessoais |

### 2.5 Ativação

1. **Automática** — Kiro faz matching do request do usuário contra descriptions das skills
2. **Slash command** — `/skill-name` invoca diretamente (nome da pasta = comando)
3. **Argumentos** — `/skill-name arg1 arg2` → substituídos em `$ARGUMENTS` ou `${1}`, `${2}` no body

### 2.6 Referência a Skills em Agents

Custom agents **não carregam skills por padrão**. Precisa declarar explicitamente:

```json
{
  "resources": [
    "skill://.kiro/skills/**/SKILL.md"
  ]
}
```

O protocolo `skill://` carrega apenas metadata no startup (diferente de `file://` que carrega tudo).

### 2.7 Boas Práticas

- Description precisa = ativação correta. Inclua keywords e action phrases específicas
- SKILL.md deve ser actionable e conciso. Material de referência vai em `references/`
- Workspace scope para procedures do time (commitar no repo)
- Global scope para workflows pessoais cross-projeto
- Se a skill errada ativa, torne as descriptions mais distintas

---

## 3. Custom Agents

### 3.1 Conceito

Agents são **configurações completas** (JSON) que definem: tools, model, permissões, resources, hooks, MCP servers.

Skills são consumidas por agents. Um agent pode carregar N skills.

### 3.2 Localização

| Local | Escopo |
|-------|--------|
| `.kiro/agents/<name>.json` | Projeto |
| `~/.kiro/agents/<name>.json` | Global |

### 3.3 Schema Completo

```json
{
  "name": "string",
  "description": "string",
  "welcomeMessage": "string",
  "prompt": "string | file://path",
  "model": "claude-sonnet-4",
  "keyboardShortcut": "ctrl+shift+r",

  "mcpServers": {
    "<server-name>": {
      "command": "string",
      "args": ["string"],
      "env": { "KEY": "${ENV_VAR}" },
      "timeout": 120000,
      "disabled": false,
      "autoApprove": ["tool_name"],
      "disabledTools": ["tool_name"]
    }
  },
  "includeMcpJson": true,

  "tools": ["read", "write", "shell", "@git", "@fetch/fetch_url"],
  "allowedTools": ["read", "@git/git_status", "@server/read_*"],
  "toolAliases": { "@git/git_status": "status" },
  "toolsSettings": {
    "write": { "allowedPaths": ["src/**"] },
    "shell": {
      "allowedCommands": ["npm test"],
      "deniedCommands": ["rm -rf"],
      "autoAllowReadonly": true
    }
  },

  "resources": [
    "file://README.md",
    "file://docs/**/*.md",
    "file://.kiro/steering/**/*.md",
    "skill://.kiro/skills/**/SKILL.md"
  ],

  "hooks": {
    "agentSpawn": [{ "command": "git status", "timeout_ms": 5000, "cache_ttl_seconds": 30 }],
    "userPromptSubmit": [{ "command": "ls -la" }],
    "preToolUse": [{ "matcher": "execute_bash", "command": "audit-script.sh" }],
    "postToolUse": [{ "matcher": "fs_write", "command": "prettier --write" }],
    "stop": [{ "command": "npm test" }]
  }
}
```

### 3.4 Campos Importantes

**`prompt`** — System prompt. Inline ou `file://./prompts/agent.md` (relativo ao JSON do agent).

**`model`** — ID do modelo. Fallback para default do sistema se omitido.

**`tools`** — Referências:
- Built-in: `"read"`, `"write"`, `"shell"`, `"aws"`
- MCP server inteiro: `"@git"`
- MCP tool específica: `"@git/git_status"`

**`allowedTools`** — Tools que rodam SEM pedir permissão:
- Exato: `"read"`, `"@git/git_status"`
- Wildcard: `"@server/read_*"`
- Server inteiro: `"@fetch"`

**`hooks`** — Lifecycle events:
| Evento | Quando | Comportamento |
|--------|--------|---------------|
| `agentSpawn` | Agent ativa | STDOUT injetado no contexto |
| `userPromptSubmit` | Cada mensagem do user | — |
| `preToolUse` | Antes da tool rodar | Exit ≠ 0 → bloqueia a tool |
| `postToolUse` | Depois da tool rodar | Exit ≠ 0 → warning apenas |
| `stop` | Sessão encerra | — |

`preToolUse`/`postToolUse` requerem `matcher` (nome da tool). Recebem JSON do evento via stdin.

---

## 4. Steering

### 4.1 Conceito

Steering são **diretivas de comportamento** em markdown que dão ao Kiro conhecimento persistente do projeto — convenções, stack, patterns — sem repetir em cada chat.

### 4.2 Formatos Suportados

1. **AGENTS.md** — Padrão aberto [agents.md](https://agents.md/). Colocado na raiz do workspace ou em `~/.kiro/steering/`. **Sempre incluído automaticamente**, sem configuração.
2. **Arquivos em `.kiro/steering/`** — Qualquer `.md` nesta pasta é carregado como steering.

### 4.3 Escopos e Precedência

| Escopo | Local | Precedência |
|--------|-------|-------------|
| Workspace | `.kiro/steering/*.md` | **Maior** — sobrescreve global |
| Global | `~/.kiro/steering/*.md` | Menor |
| Team | `~/.kiro/steering/*.md` (via MDM/GP) | Igual a global |

Quando workspace e global conflitam, workspace vence.

### 4.4 Arquivos Fundacionais

Três arquivos que o Kiro trata como contexto baseline (incluídos em toda interação por padrão):

| Arquivo | Propósito |
|---------|-----------|
| `product.md` | Propósito do produto, usuários-alvo, features, objetivos de negócio |
| `tech.md` | Frameworks, libs, tools, constraints técnicos |
| `structure.md` | Organização de arquivos, naming, imports, arquitetura |

### 4.5 Uso em Custom Agents

Steering files **NÃO** são auto-carregados em custom agents. Precisa declarar explicitamente:

```json
{
  "resources": ["file://.kiro/steering/**/*.md"]
}
```

### 4.6 Boas Práticas

- **Um domínio por arquivo** — não misture API standards com deployment procedures
- **Nomes descritivos**: `api-rest-conventions.md`, `testing-unit-patterns.md`
- **Explique o porquê**, não só o quê — contexto ajuda o modelo a decidir melhor
- **Inclua exemplos de código** — before/after são especialmente eficazes
- **Sem secrets** — steering é parte do codebase
- **Trate como código** — changes devem passar por review
- **Revise durante sprint planning** e após mudanças de arquitetura

### 4.7 Estratégias Comuns

| Arquivo | Conteúdo |
|---------|----------|
| `api-standards.md` | REST conventions, error formats, auth flows, versioning |
| `testing-standards.md` | Unit/integration patterns, mocking, coverage |
| `code-conventions.md` | Naming, file org, import ordering, anti-patterns |
| `security-policies.md` | Auth requirements, input validation, sanitization |
| `deployment-workflow.md` | Build steps, env configs, CI/CD, rollback |

### 4.8 Steering vs Hooks

- **Steering** = contexto passivo (diz ao agent *como* escrever código)
- **Hooks** = automação ativa (enforce em runtime: auto-format, block commands)

Complementam-se:
```json
{
  "resources": ["file://.kiro/steering/**/*.md"],
  "hooks": {
    "postToolUse": [{ "matcher": "fs_write", "command": "eslint --fix ." }]
  }
}
```

---

## 5. MCP Servers

### 5.1 Prioridade de Configuração

| Prioridade | Local |
|------------|-------|
| 1 (maior) | Agent JSON `mcpServers` |
| 2 | `.kiro/settings/mcp.json` |
| 3 (menor) | `~/.kiro/settings/mcp.json` |

Mesmo nome → prioridade maior vence (sem merge). Nomes diferentes → aditivos.

### 5.2 Transportes

**stdio (processo local):**
```json
{
  "mcpServers": {
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git"]
    }
  }
}
```

**HTTP (servidor remoto):**
```json
{
  "mcpServers": {
    "api": {
      "url": "https://api.example.com/mcp",
      "headers": { "Authorization": "Bearer ${API_TOKEN}" }
    }
  }
}
```

**HTTP com OAuth:**
```json
{
  "mcpServers": {
    "api": {
      "type": "http",
      "url": "https://api.example.com/mcp",
      "oauth": {
        "redirectUri": "127.0.0.1:8080",
        "oauthScopes": ["read", "write"]
      }
    }
  }
}
```

### 5.3 Schema Completo do MCP Server

```json
{
  "mcpServers": {
    "server-name": {
      "command": "string",
      "args": ["string"],
      "env": { "KEY": "${ENV_VAR}" },
      "timeout": 120000,
      "disabled": false,
      "autoApprove": ["tool_name"],
      "disabledTools": ["tool_name"]
    }
  }
}
```

Campos especiais:
- `disabled: true` — desabilita sem remover
- `autoApprove` — tools que não pedem confirmação
- `disabledTools` — tools ocultas do agent
- `includeMcpJson` (no agent) — `false` para ignorar mcp.json do workspace/global

### 5.4 Variáveis de Ambiente

`${VAR_NAME}` é expandido do shell em runtime. Nunca hardcode secrets.

### 5.5 CLI para MCP

```bash
kiro-cli mcp add --name "server" --scope global --command "uvx" --args "package"
/mcp  # dentro do chat — ver servers ativos
```

---

## 6. Hooks (Detalhado)

### 6.1 Conceito

Hooks executam shell commands em pontos específicos do lifecycle do agent. Casos de uso: validação de segurança, audit logging, auto-formatting, injeção de contexto, testes, bloqueio de operações perigosas.

### 6.2 Triggers

| Trigger | Quando | Matcher? | STDOUT vai para |
|---------|--------|----------|-----------------|
| `agentSpawn` | Agent ativa | Não | Contexto do agent |
| `userPromptSubmit` | User envia prompt | Não | Contexto da conversa |
| `preToolUse` | Antes da tool rodar | Sim | (ignorado se sucesso) |
| `postToolUse` | Depois da tool rodar | Sim | (ignorado se sucesso) |
| `stop` | Fim de cada turn do assistant | Não | (ignorado) |

### 6.3 STDIN — Payload JSON por Trigger

Todo hook recebe JSON via STDIN:

**`agentSpawn`:**
```json
{ "hook_event_name": "agentSpawn", "cwd": "/path", "session_id": "abc123" }
```

**`userPromptSubmit`:**
```json
{ "hook_event_name": "userPromptSubmit", "cwd": "/path", "session_id": "abc123", "prompt": "user input" }
```

**`preToolUse`:**
```json
{ "hook_event_name": "preToolUse", "cwd": "/path", "session_id": "abc123", "tool_name": "read", "tool_input": { ... } }
```

**`postToolUse`:**
```json
{ "hook_event_name": "postToolUse", "cwd": "/path", "session_id": "abc123", "tool_name": "read", "tool_input": { ... }, "tool_response": { "success": true, "result": [...] } }
```

**`stop`:**
```json
{ "hook_event_name": "stop", "cwd": "/path", "session_id": "abc123" }
```

### 6.4 Exit Codes

| Exit code | `preToolUse` | Outros triggers |
|-----------|--------------|-----------------|
| `0` | Tool roda normalmente | STDOUT → contexto (agentSpawn/userPromptSubmit) |
| `2` | **BLOQUEIA a tool**, STDERR → LLM | N/A |
| outro | STDERR warning, tool roda | STDERR warning ao user |

**Exit code `2` é a ÚNICA forma de bloquear programaticamente uma tool call.** O STDERR é retornado ao LLM para que ele reaja.

### 6.5 Matcher Syntax

Suporta nomes canônicos, aliases, MCP namespacing e wildcards:

```
"fs_write"          // canônico
"write"             // alias (= fs_write)
"fs_read" / "read"  // alias
"execute_bash" / "shell"  // alias
"use_aws" / "aws"   // alias
"@git"              // todas tools do MCP server git
"@git/status"       // tool específica do MCP
"*"                 // TODAS as tools (built-in + MCP)
"@builtin"          // apenas built-in tools
// omitir matcher → aplica a todas
```

### 6.6 Opções do Hook

| Campo | Tipo | Default | Notas |
|-------|------|---------|-------|
| `command` | string | obrigatório | Shell command |
| `matcher` | string | — | Só para pre/postToolUse |
| `timeout_ms` | number | 30000 (30s) | Max tempo de execução |
| `cache_ttl_seconds` | number | 0 (sem cache) | Cache resultados; agentSpawn nunca é cached |
| `max_output_size` | number | — | Truncar STDOUT neste byte count |

### 6.7 Exemplos Práticos

**Bloquear comandos perigosos (exit 2):**
```json
{ "matcher": "execute_bash", "command": "python3 /scripts/validate_command.py" }
```

**Auto-format após escrita:**
```json
{ "matcher": "fs_write", "command": "prettier --write . 2>/dev/null || true" }
```

**Audit logging:**
```json
{ "matcher": "execute_bash", "command": "{ echo \"$(date) - Bash:\"; cat; echo; } >> /tmp/audit.log" }
```

**Injetar contexto git no spawn:**
```json
{ "command": "git diff --name-only HEAD~1", "timeout_ms": 5000, "max_output_size": 2048 }
```

**Rodar testes no fim do turn:**
```json
{ "command": "npm test --passWithNoTests" }
```

---

## 7. Powers

### 7.1 Conceito

Powers são **pacotes completos** que combinam instruções + MCP servers + steering em uma unidade. São o nível mais alto de abstração no Kiro.

| | Steering | Skill | Power |
|---|---|---|---|
| Escopo | Regras always-on | Instruções on-demand | Pacote completo |
| MCP server | Não | Não | Sim (`mcp.json`) |
| Steering | É steering | Não | Sim (`steering/`) |
| Metadata | Nenhum | `name`, `description` | `name`, `displayName`, `description`, `keywords`, `author` |
| Ativação | Automática (sempre) | Por matching/slash | Instalação explícita |

### 7.2 Estruturas

**Simples (com MCP):**
```
weather/
├── mcp.json         # Config do MCP server
└── POWER.md         # Metadata + docs + steering
```

**Knowledge base (sem MCP):**
```
testing-strategies/
├── POWER.md         # Overview
└── steering/        # Repositório de conhecimento
    ├── unit-testing.md
    ├── integration-testing.md
    └── e2e-testing.md
```

**Complexo (múltiplos workflows):**
```
playwright/
├── mcp.json         # MCP server config
├── POWER.md         # Overview + patterns comuns
└── steering/        # Conteúdo dinâmico on-demand
    ├── web-scraping.md
    ├── e2e-testing.md
    └── performance.md
```

### 7.3 POWER.md Frontmatter

```yaml
---
name: "power-name"
displayName: "Display Name"
description: "Descrição clara e concisa — max 3 frases"
keywords: [keyword1, keyword2, ...]
author: "author name"
---
```

### 7.4 mcp.json dentro de um Power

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

### 7.5 Seções do POWER.md

Template completo:
1. **Overview** — O que faz, por que é útil, capabilities
2. **Onboarding** — Prerequisites, Installation, Configuration
3. **Common Workflows** — Steps + Examples + Common Errors
4. **Troubleshooting** — MCP connection issues, tool execution errors
5. **Best Practices** — Lista de práticas recomendadas
6. **Configuration** — Env vars, setup steps

### 7.6 Instalação de Powers

Powers podem ser instalados localmente apontando para o diretório:
```
/path/to/workspace/powers/monitor-website-uptime
```

Na UI do Powers, usa-se o path local do diretório.

---

## 8. Comandos do Chat (Completo)

| Comando | Função |
|---------|--------|
| `/agent create` | Criar agent via AI |
| `/agent swap <name>` | Trocar de agent |
| `/code overview [path]` | Visão geral do codebase |
| `/code init [-f]` | Inicializar code intelligence |
| `/code status` | Status dos LSP servers |
| `/code logs [-l LEVEL] [-n N]` | Logs dos LSP servers |
| `/context show` | Ver contexto atual (tokens por arquivo) |
| `/context add "glob"` | Adicionar arquivos ao contexto |
| `/context remove path` | Remover do contexto |
| `/context clear` | Limpar todas as regras |
| `/mcp` | Ver MCP servers ativos |
| `/skill-name [args]` | Invocar skill diretamente |
| `/chat new [prompt]` | Nova sessão |
| `/chat resume` | Picker interativo de sessões |
| `/chat save <file>` | Exportar sessão para arquivo |
| `/chat load <file>` | Importar sessão de arquivo |
| `/knowledge add` | Adicionar knowledge base (experimental) |
| `/knowledge remove` | Remover knowledge base |
| `/checkpoint list/restore/diff` | Snapshots de mudanças (experimental) |
| `/todo view` | Task tracking na sessão (experimental) |
| `/experiment` | Toggle de features experimentais |
| `/tangent` | Modo tangent (experimental) |
| `/editor` | Abrir editor multi-linha |
| `/paste` | Colar imagem do clipboard |
| `/help [--legacy]` | Help agent ou lista de comandos |

### 8.1 Session Management (CLI)

```bash
kiro-cli chat --resume                    # retomar sessão mais recente
kiro-cli chat --resume-id <SESSION_ID>    # retomar sessão específica
kiro-cli chat --resume-picker             # picker interativo
kiro-cli chat --list-sessions             # listar sessões do diretório
kiro-cli chat --delete-session <ID>       # deletar sessão
```

### 8.2 Settings (CLI)

```bash
kiro-cli settings list [--all]            # listar settings
kiro-cli settings <KEY>                   # get valor
kiro-cli settings <KEY> <VALUE>           # set valor
kiro-cli settings --delete <KEY>          # deletar
kiro-cli settings open                    # abrir no editor
```

Settings notáveis:
```
chat.defaultModel
chat.defaultAgent
chat.enableKnowledge
chat.enableTangentMode
chat.enableTodoList
chat.enableThinking
chat.enableCheckpoint
chat.enableContextUsageIndicator
chat.enableDelegate
```

---

## 9. Features Experimentais

| Feature | Setting | Descrição |
|---------|---------|-----------|
| Knowledge Management | `chat.enableKnowledge` | Index persistente cross-session (BM25 ou semantic) |
| Tangent Mode | `chat.enableTangentMode` | Chat mode experimental |
| Todo Lists | `chat.enableTodoList` | Task tracking na sessão |
| Thinking | `chat.enableThinking` | Extended reasoning mode |
| Checkpointing | `chat.enableCheckpoint` | Git-like snapshots de mudanças |
| Context Indicator | `chat.enableContextUsageIndicator` | Barra visual de uso de contexto |
| Delegate | `chat.enableDelegate` | Background parallel agent sessions |

### 9.1 Delegate (Autonomous Mode)

Lança sessões Kiro em background com agents específicos rodando em paralelo:
- Tasks com linguagem natural
- Monitoramento independente
- **Approval flow** — tasks com agents requerem aprovação explícita
- Tasks sem agents rodam com "trust-all permissions" (warning)

---

## 10. Comparação: Skill Claude Code vs Skill Kiro CLI

### Formato Claude Code (este repo)

```
skill-name/
├── SKILL.md              # Frontmatter (name, description) + instruções
├── REFERENCE.md          # Docs extras (opcional)
├── EXAMPLES.md           # Exemplos (opcional)
└── scripts/              # Scripts utilitários (opcional)
    └── helper.js
```

**Frontmatter:**
```yaml
---
name: skill-name
description: Descrição com triggers.
---
```

**Registro:** `.claude-plugin/plugin.json` lista paths das skills.

**Invocação:** `/skill-name` como slash command no Claude Code.

### Formato Kiro CLI

```
skill-name/
├── SKILL.md              # Frontmatter (name, description) + instruções
└── references/           # Docs extras (opcional, lazy-loaded)
    ├── guide.md
    └── examples.md
```

**Frontmatter:**
```yaml
---
name: skill-name
description: Descrição com triggers. Max 1024 chars.
---
```

**Registro:** Nenhum arquivo de registro necessário. Basta estar em `.kiro/skills/` ou `~/.kiro/skills/`.

**Invocação:** `/skill-name` como slash command no Kiro CLI (nome da pasta = comando).

### Diferenças-Chave

| Aspecto | Claude Code | Kiro CLI |
|---------|-------------|----------|
| Registro | `plugin.json` obrigatório | Auto-discovery por pasta |
| Pasta de referência | Livre (REFERENCE.md, etc.) | `references/` (convenção) |
| Scripts | `scripts/` suportado | Não documentado como padrão |
| Limite description | Não especificado | Max 1024 chars |
| Limite name | Não especificado | Max 64 chars, lowercase+hífens |
| Lazy loading | Não (tudo carregado) | Sim (metadata first, content on demand) |
| Argumentos | Não documentado | `$ARGUMENTS`, `${1}`, `${2}` |
| Ativação automática | Sim (por description) | Sim (por description) |

### O que muda na conversão

1. **Pasta `references/`** — renomear arquivos auxiliares para dentro de `references/`
2. **Name validation** — garantir lowercase, hífens, max 64 chars
3. **Description** — garantir max 1024 chars, com triggers claros
4. **Scripts** — avaliar se mantém como `references/` ou se converte para outra abordagem
5. **Sem plugin.json** — não precisa de registro central
6. **Links internos** — atualizar referências de `[REFERENCE.md](REFERENCE.md)` para `references/`
7. **Argumentos** — se a skill aceita input, usar `$ARGUMENTS` placeholder

---

## 11. Estratégias de Conversão (Decisão por Tipo)

### 11.1 Skill + Agent Combo

Para skills que precisam de tools específicas (ex: git-guardrails precisa de hooks), a conversão pode gerar:
- Uma **skill** (instruções) em `.kiro/skills/`
- Um **agent** (config com hooks/tools) em `.kiro/agents/`

### 11.2 Hooks como Substituto de Scripts

Skills do Claude Code que usam `scripts/` para hooks de git podem ser convertidas para:
- `hooks.preToolUse` / `hooks.postToolUse` no agent config
- Scripts standalone referenciados nos hooks

### 11.3 Steering como Complemento

Skills que definem "regras gerais" (como `caveman` que muda o estilo de comunicação) podem ser melhor representadas como:
- **Steering files** em `.kiro/steering/` (sempre ativos)
- Ou **skills** (ativadas sob demanda)

A escolha depende de: deve estar sempre ativo? → steering. Sob demanda? → skill.

### 11.4 Power como Destino

Skills que combinam instruções + necessidade de MCP server + steering podem virar **Powers**:
- `git-guardrails-claude-code` → Power (precisa de hooks/scripts para bloquear comandos)
- `setup-pre-commit` → Power (precisa instalar e configurar ferramentas)

### 11.5 Árvore de Decisão

```
A skill original...
├── É "always-on" (estilo, convenções)?
│   └── → Steering file (.kiro/steering/)
├── É instruções on-demand sem tools?
│   └── → Skill (.kiro/skills/)
├── Precisa de hooks ou tools específicas?
│   └── → Skill + Agent companion (.kiro/skills/ + .kiro/agents/)
├── Precisa de MCP server + steering + instruções?
│   └── → Power (POWER.md + mcp.json + steering/)
└── É setup/scaffold one-time?
    └── → Skill com instruções (user executa manualmente)
```

---

## 12. Migração de `.amazonq` para `.kiro`

- Kiro CLI lê `.amazonq` para compatibilidade
- Novas configs são salvas em `.kiro`
- Se ambos existem, `.kiro` tem prioridade
