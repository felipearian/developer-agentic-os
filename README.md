# Developer Agentic OS v2

Central de comando para quem desenvolve com agentes: fila de trabalho, caixa de entrada de sinais, skills, rotinas e um "segundo cérebro" do repositório, tudo numa tela só. Roda local (sem nenhuma variável de ambiente) ou hospedado como SaaS multi-tenant na Vercel com Clerk e Neon.

![Command Centre do Developer Agentic OS rodando localmente](docs/images/hero.png)

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk-auth-6C47FF?logo=clerk&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-Postgres-00E599?logo=postgresql&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-e2e-2EAD33?logo=playwright&logoColor=white)
![Vercel](https://img.shields.io/badge/deploy-Vercel-000000?logo=vercel&logoColor=white)

**Versão hospedada:** [developer-agentic-os-v2.vercel.app](https://developer-agentic-os-v2.vercel.app) (pede login pelo Clerk)

## O que faz

A primeira tela já é a central de uso, sem landing page. O centro mostra o grafo orbital do repositório; as colunas laterais trazem os painéis de trabalho.

- **Work Queue**: captura de itens de trabalho por repositório, com notas, prazo, prioridade e referências explícitas (`file:caminho` ou `skill:id`).
- **Today / Focus Board**: o que pede atenção hoje no repositório ativo (itens ativos, vencidos, bloqueados, falhas, incidentes e automações).
- **Agent Inbox**: sinais que chegam (nota manual, e-mail, falhas do GitHub ou da Vercel) e podem virar itens de trabalho.
- **Skills Deck**: skills prontas (`/repo-summary`, `/branch-summary`, `/release-readiness`, `/implementation-checklist`, `/sprint-digest` e outras), cada uma com modelo e esforço configuráveis, e histórico de execuções.
- **Routines**: rotinas diárias e semanais com "Run now", pausa e retomada, histórico e um executor em segundo plano com lease.
- **Second Brain**: grafo de repositórios, áreas, arquivos, skills, artefatos, rotinas, itens de trabalho e sinais, com busca e filtro por tipo.
- **Session Handoff**: rascunho de passagem de contexto (decisões, bloqueios e próximos passos) por repositório.
- **Artifacts**: artefatos gerados pelas skills, com tela de detalhe.
- **Integration Operations**: status do Git local, GitHub (issues, PRs, Actions, merge) e Vercel (deploys e logs). Sentry, Cloudflare, CodeRabbit, WorkOS, Convex, Upstash e Slack aparecem como integrações previstas, ainda sem ações.
- **Workspace Switcher**: troca o repositório ativo entre vários Repository Contexts registrados.

Ainda são placeholders: o catálogo de Micro Apps, a agenda do calendário e o resumo de e-mail (que roda em modo demo com mensagens de exemplo enquanto `EMAIL_PROVIDER` não está definido).

## Telas

Os prints abaixo foram tirados do app rodando localmente, com itens e sinais de exemplo criados só para a foto.

| Second Brain em tela cheia                                                                                     | Session Handoff                                               |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| ![Canvas do Second Brain com nós de repositório, áreas, skills e rotinas](docs/images/second-brain-canvas.png) | ![Painel de Session Handoff](docs/images/session-handoff.png) |

| Work Queue e Focus Board                                                | Agent Inbox e E-mail                                                                | Skills e Rotinas                                                     |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| ![Work Queue e Today / Focus Board](docs/images/work-queue-e-focus.png) | ![Agent Inbox e painel de e-mail em modo demo](docs/images/agent-inbox-e-email.png) | ![Skills Deck e tabela de rotinas](docs/images/skills-e-rotinas.png) |

| Celular                                      | Login da versão hospedada                                   |
| -------------------------------------------- | ----------------------------------------------------------- |
| ![Layout no celular](docs/images/mobile.png) | ![Tela de login com Clerk](docs/images/login-hospedado.png) |

## Dois modos de execução

|                  | Local                                                                | Hospedado                                                                                                                 |
| ---------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Quando           | `npm run dev` na sua máquina                                         | Deploy na Vercel (`VERCEL=1`)                                                                                             |
| Login            | Nenhum                                                               | Clerk, com organização obrigatória                                                                                        |
| Dados            | Arquivos JSON em `.developer-agentic-os/` dentro de cada repositório | Neon Postgres, todo registro com `tenant_id`                                                                              |
| Acesso ao GitHub | Token do `.env`                                                      | Cada organização do Clerk vira um tenant; a participação na org do GitHub é checada antes de mostrar dados do repositório |

```mermaid
flowchart LR
    U[Navegador] --> P{proxy.ts}
    P -- local --> CC[Command Centre]
    P -- hospedado --> CL[Clerk: sessão + organização] --> CC
    CC --> API[Rotas /api]
    API -- local --> FS[(.developer-agentic-os/<br/>JSON por repositório)]
    API -- hospedado --> NEON[(Neon Postgres<br/>escopo por tenant_id)]
    API --> GIT[Git local]
    API --> GH[GitHub API]
    API --> VC[Vercel API]
    VC -. webhook .-> API
```

Os diagramas interativos completos (arquitetura, sequência, fluxo de trabalho e fluxo de dados) estão em [`diagrams/`](diagrams/README.md), e as decisões de arquitetura em [`docs/adr/`](docs/adr).

## Como rodar localmente

Precisa de Node.js com npm e do Git instalado.

```powershell
npm install
npm run dev
```

Abra `http://localhost:3000/`. O app funciona sem nenhuma variável de ambiente: o Git local sempre aparece, e GitHub, Vercel e e-mail ficam como "unconfigured" até você colocar credenciais.

Para ligar as integrações, copie o modelo e preencha só o que for usar:

```powershell
Copy-Item .env.example .env
```

Variáveis do `.env.example`:

- GitHub: `GITHUB_TOKEN` (ou `GH_TOKEN`), `GITHUB_REPOSITORY` (ou `GITHUB_OWNER` + `GITHUB_REPO`), `GITHUB_API_URL`, e para o modo hospedado `GITHUB_ORG` e `GITHUB_ORG_MAP`.
- Vercel: `VERCEL_TOKEN` (ou `VERCEL_API_TOKEN`), `VERCEL_PROJECT_ID`, `VERCEL_TEAM_ID`, `VERCEL_INTEGRATION_ENABLED`.
- E-mail: `EMAIL_PROVIDER`, `EMAIL_PROVIDER_DATA`, `EMAIL_ENABLED`.

O passo a passo para gerar os tokens está em [docs/getting-started.md](docs/getting-started.md). A migração para o Neon está em [NEON-MIGRATION-GUIDE.md](NEON-MIGRATION-GUIDE.md).

### Armazenamento local

No primeiro uso o app cria `.developer-agentic-os/` em cada repositório registrado:

- `artifacts/`: artefatos em JSON e um índice.
- `repo-memory/`: snapshots do repositório que podem ser recriados.
- `skill-runs/`: execuções de skills e seus status.
- `routines/`: definições de rotinas e histórico.

Para zerar o estado, pare o servidor e apague a pasta:

```powershell
Remove-Item -Recurse -Force .developer-agentic-os
```

O layout dos painéis fica no navegador. Use **Reset Layout** nos controles de layout ou apague a chave `developer-agentic-os-layout-v1` do local storage.

## Estrutura

```text
src/
  app/                 páginas (Command Centre, sign-in, sign-up, select-organization) e rotas /api
  components/
    command-centre/    painéis da tela principal
  server/              módulos de domínio: work-items, incoming-signals, skills, skill-runs,
                       routines, second-brain, handoffs, focus-board, integrations,
                       local-store e a camada hospedada (hosted-*)
  proxy.ts             decide entre modo local e Clerk
migrations/            SQL do Neon
tests/                 testes unitários, de contrato e e2e (Playwright)
diagrams/              diagramas interativos em HTML
docs/                  guias, ADRs, runbooks e plano de validação
index.html             protótipo visual estático (congelado, não recebe updates)
```

## Validação

Na raiz do repositório:

```powershell
npm run format:check
npm run lint
npm run typecheck
npm test
npm run test:e2e
npm run build
```

`npm run format` aplica o Prettier. O Playwright sobe um servidor isolado na porta `3100`; instale o Chromium com `npx playwright install chromium`. Num checkout saudável todos os comandos saem com código `0`.

## CI e proteção da main

- **CI** ([.github/workflows/ci.yml](.github/workflows/ci.yml)): em todo push e PR para `main` roda Prettier, ESLint, typecheck, testes e build.
- **CodeQL** ([.github/workflows/codeql.yml](.github/workflows/codeql.yml)): análise estática de JavaScript/TypeScript em push, PR e uma vez por semana.
- **Dependabot** ([.github/dependabot.yml](.github/dependabot.yml)): atualizações semanais de npm e GitHub Actions.
- **Ruleset da main** ([.github/rulesets/main-ruleset.json](.github/rulesets/main-ruleset.json)): exige PR, conversas resolvidas e todos os checks verdes; bloqueia force push e exclusão. `npm run ruleset:sync` confere o ruleset com o GitHub.

## Referências do projeto

- [Getting started](docs/getting-started.md): instalação e tokens do GitHub e da Vercel.
- [CONTEXT.md](CONTEXT.md): vocabulário do produto e limites da primeira versão.
- [Mapa do Wayfinder](.wayfinder/map.md): decisões de produto e arquitetura.
- [Plano de implementação e validação](docs/implementation-plan-and-validation-strategy.md): módulos, rotas, estratégia de testes.
- [API operacional hospedada](docs/hosted-operational-api.md) e [schema do Neon](docs/NEON-SCHEMA.md).
- [Protótipo visual estático](index.html): direção visual aprovada da central.
