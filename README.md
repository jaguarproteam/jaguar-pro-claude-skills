# Jaguar Pro - Claude Code Skills

Repositorio oficial de skills para **Claude Code** da equipe Jaguar Pro.

Skills sao conjuntos de instrucoes e documentacoes que expandem as capacidades do Claude Code para tarefas especificas.

## Instalacao Rapida

### Opcao 1: Clonar diretamente no diretorio de skills

```bash
# Backup das skills existentes (opcional)
mv ~/.claude/skills ~/.claude/skills-backup-$(date +%Y%m%d)

# Clonar repositorio
git clone https://github.com/jaguarproteam/jaguar-pro-claude-skills.git ~/.claude/skills
```

### Opcao 2: Clonar em outro local e criar symlink

```bash
# Clonar em local de sua preferencia
git clone https://github.com/jaguarproteam/jaguar-pro-claude-skills.git ~/jaguar-pro-skills

# Criar symlink
ln -s ~/jaguar-pro-skills ~/.claude/skills
```

### Opcao 3: Copiar skills especificas

```bash
# Clonar temporariamente
git clone https://github.com/jaguarproteam/jaguar-pro-claude-skills.git /tmp/jp-skills

# Copiar apenas as skills que precisa
cp -r /tmp/jp-skills/modelagem-bpmn ~/.claude/skills/
cp -r /tmp/jp-skills/n8n-workflow-patterns ~/.claude/skills/
```

## Como Usar

### Invocar uma skill no Claude Code

```
# No terminal com Claude Code, digite:
/nome-da-skill

# Exemplos:
/modelagem-bpmn
/systematic-debugging
/n8n-workflow-patterns
```

### Usar skill automaticamente

O Claude Code detecta automaticamente quando usar certas skills baseado no contexto da conversa.

## Catalogo de Skills

### Processos e Automacao

| Skill | Descricao |
|-------|-----------|
| `modelagem-bpmn` | Modelagem de processos ISO BPMN 2.0 |
| `n8n-workflow-patterns` | Padroes de workflows n8n |
| `n8n-code-javascript` | Codigo JavaScript no n8n |
| `n8n-code-python` | Codigo Python no n8n |
| `n8n-expression-syntax` | Sintaxe de expressoes n8n |
| `n8n-node-configuration` | Configuracao de nodes n8n |
| `n8n-production-readiness` | Preparacao para producao n8n |
| `n8n-validation-expert` | Validacao de workflows n8n |
| `n8n-mcp-tools-expert` | Ferramentas MCP para n8n |

### Desenvolvimento Frontend

| Skill | Descricao |
|-------|-----------|
| `ai-sdk-core` | Vercel AI SDK Core |
| `ai-sdk-ui` | Vercel AI SDK UI Components |
| `nextjs` | Next.js patterns |
| `react-hook-form-zod` | Forms com React Hook Form + Zod |
| `tailwind-v4-shadcn` | Tailwind v4 + shadcn/ui |
| `tanstack-query` | TanStack Query (React Query) |
| `tanstack-router` | TanStack Router |
| `tanstack-start` | TanStack Start |
| `tanstack-table` | TanStack Table |
| `zustand-state-management` | Estado com Zustand |
| `motion` | Animacoes com Motion |
| `auto-animate` | Auto-animacoes |
| `tiptap` | Editor rich text Tiptap |

### Desenvolvimento Backend

| Skill | Descricao |
|-------|-----------|
| `fastapi` | FastAPI Python |
| `flask` | Flask Python |
| `hono-routing` | Hono.js routing |
| `drizzle-orm-d1` | Drizzle ORM com D1 |

### Cloudflare

| Skill | Descricao |
|-------|-----------|
| `cloudflare-worker-base` | Base para Workers |
| `cloudflare-d1` | Banco D1 |
| `cloudflare-kv` | Key-Value storage |
| `cloudflare-r2` | Object storage R2 |
| `cloudflare-queues` | Filas |
| `cloudflare-workflows` | Workflows |
| `cloudflare-durable-objects` | Durable Objects |
| `cloudflare-vectorize` | Vector database |
| `cloudflare-images` | Image handling |
| `cloudflare-browser-rendering` | Browser rendering |
| `cloudflare-turnstile` | CAPTCHA |
| `cloudflare-agents` | AI Agents |
| `cloudflare-workers-ai` | Workers AI |
| `cloudflare-hyperdrive` | Hyperdrive |
| `cloudflare-python-workers` | Python Workers |
| `cloudflare-mcp-server` | MCP Server |

### Autenticacao

| Skill | Descricao |
|-------|-----------|
| `clerk-auth` | Clerk authentication |
| `azure-auth` | Azure AD / Entra ID |
| `better-auth` | Better Auth |
| `mcp-oauth-cloudflare` | OAuth para MCP |

### APIs de IA

| Skill | Descricao |
|-------|-----------|
| `openai-api` | OpenAI API |
| `openai-agents` | OpenAI Agents |
| `openai-assistants` | OpenAI Assistants |
| `openai-responses` | OpenAI Responses |
| `openai-apps-mcp` | OpenAI Apps MCP |
| `claude-api` | Claude API |
| `claude-agent-sdk` | Claude Agent SDK |
| `google-gemini-api` | Google Gemini API |
| `google-gemini-embeddings` | Gemini Embeddings |
| `google-gemini-file-search` | Gemini File Search |
| `elevenlabs-agents` | ElevenLabs Voice AI |

### Google Workspace

| Skill | Descricao |
|-------|-----------|
| `google-workspace` | Google Workspace integration |
| `google-chat-api` | Google Chat API |
| `google-spaces-updates` | Google Spaces updates |

### MCP (Model Context Protocol)

| Skill | Descricao |
|-------|-----------|
| `typescript-mcp` | MCP com TypeScript |
| `fastmcp` | FastMCP Python |
| `mcp-cli-scripts` | CLI scripts MCP |
| `ts-agent-sdk` | TypeScript Agent SDK |

### CMS

| Skill | Descricao |
|-------|-----------|
| `tinacms` | TinaCMS |
| `sveltia-cms` | Sveltia CMS |
| `wordpress-plugin-core` | WordPress plugins |

### Mobile

| Skill | Descricao |
|-------|-----------|
| `react-native-expo` | React Native + Expo |

### Database e Storage

| Skill | Descricao |
|-------|-----------|
| `neon-vercel-postgres` | Neon + Vercel Postgres |
| `vercel-blob` | Vercel Blob storage |
| `vercel-kv` | Vercel KV |
| `streamlit-snowflake` | Streamlit + Snowflake |

### Metodologias e Workflow

| Skill | Descricao |
|-------|-----------|
| `systematic-debugging` | Debugging sistematico |
| `test-driven-development` | TDD |
| `project-planning` | Planejamento de projetos |
| `project-workflow` | Workflow de projetos |
| `project-session-management` | Gestao de sessoes |
| `open-source-contributions` | Contribuicoes open source |

### Skills Internas Claude Code

| Skill | Descricao |
|-------|-----------|
| `skill-creator` | Criar novas skills |
| `skill-review` | Revisar skills |
| `writing-skills` | Escrever skills |
| `writing-plans` | Escrever planos |
| `executing-plans` | Executar planos |
| `brainstorming` | Brainstorming |
| `using-superpowers` | Usar superpowers |
| `using-git-worktrees` | Git worktrees |
| `dispatching-parallel-agents` | Agentes paralelos |
| `subagent-driven-development` | Desenvolvimento com subagentes |
| `verification-before-completion` | Verificacao pre-conclusao |
| `receiving-code-review` | Receber code review |
| `requesting-code-review` | Solicitar code review |
| `finishing-a-development-branch` | Finalizar branch |

## Estrutura de uma Skill

Cada skill segue esta estrutura:

```
nome-da-skill/
├── SKILL.md          # Arquivo principal (obrigatorio)
├── *.md              # Documentacao adicional
└── examples/         # Exemplos (opcional)
```

O arquivo `SKILL.md` contem:
- Descricao da skill
- Quando usar
- Instrucoes detalhadas
- Referencias a outros arquivos

## Atualizando Skills

```bash
cd ~/.claude/skills
git pull origin main
```

## Contribuindo

1. Crie uma branch: `git checkout -b feature/nova-skill`
2. Adicione sua skill seguindo a estrutura padrao
3. Teste localmente
4. Commit: `git commit -m "feat: adiciona skill X"`
5. Push: `git push origin feature/nova-skill`
6. Abra um Pull Request

### Padrao de Commits

- `feat:` nova skill ou funcionalidade
- `fix:` correcao
- `docs:` documentacao
- `refactor:` refatoracao

## Suporte

- **Issues**: Abra uma issue no repositorio
- **Slack**: Canal #claude-code
- **Email**: dev@jaguarpro.io

## Licenca

Proprietario - Jaguar Pro. Uso restrito a membros da equipe.

---

Mantido por **Jaguar Pro** | Atualizado em Janeiro 2026
