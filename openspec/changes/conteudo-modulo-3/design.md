## Context

Ver `proposal.md` para a motivação geral. Esta change executa a produção autoral e a publicação do **Módulo 03: MCP – Model Context Protocol**, seguindo o mapa curricular oficial em `Docs/modulo-03-mcp-model-context-protocol.md`, o workflow de 7 etapas de `.agents/skills/course-module-builder/SKILL.md` (com as armadilhas de `references/templates-and-pitfalls.md`) e a auditoria em 4 dimensões de `.agents/skills/course-content-reviewer/SKILL.md`.

A plataforma já conta com compilação lazy-loaded por módulo (`src/generated/catalog.ts` + `src/generated/modules/modulo-XX.ts`), geração on-demand de EPUB 3 Kindle Colorsoft em memória (`src/utils/epubCore.mjs`), UX mobile com tabelas roláveis e botão copiar em blocos de código, leitura verificada seção a seção (`IntersectionObserver`), persistência contínua por questão no banco (`localStorage` + Firestore) e Mastery Gate sequencial (`>= 70%`) com Prova Final Cronometrada (máx. 40 questões) e até 2 provas extras de recuperação. Tudo isso herda `content/modulo-03/` automaticamente após `node scripts/compile-content.mjs`.

## Goals / Non-Goals

**Goals:**
- Entregar 8 capítulos aprofundados estilo livro técnico (`3.1` a `3.8`) com rigor frente à especificação oficial do MCP (`modelcontextprotocol.io`), `@modelcontextprotocol/sdk`, `@modelcontextprotocol/inspector` e `zod`.
- Produzir 9 imagens PNG Colorsoft-friendly (`cover-modulo-03.png` + 8 diagramas arquiteturais).
- Curar e validar programaticamente vídeos complementares do YouTube (PT-BR primeiro).
- Criar 8 bancos de provas com 25 a 30 questões por sessão (totalizando 220 questões) cobrindo 100% dos subtópicos e âncoras e calibrados para o timer da Prova Final.
- Aprovar tudo em auditoria dupla (`course-content-reviewer` + scripts) e gerar Web lazy-loaded, `dist-kindle/modulo-03-kindle-colorsoft.epub` (+ EPUB on-demand no app) e APK único atualizado (`dist-android/engenharia-software-ia.apk`).

**Non-Goals:**
- Alterar código React/TypeScript ou scripts de build da plataforma (o pipeline multi-módulo lazy-loading e Mastery Gate já detecta `content/modulo-03/` automaticamente).
- Criar ou hospedar arquivos de áudio `.m4a`/`.mp3` no repositório ou no `.EPUB` (todos os capítulos mantêm `media.audio_notebooklm: null` para gerenciamento via nuvem Archive.org + Firestore com `moduleId: 3`).
- Duplicar arquivos `.epub` estáticos dentro de `public/downloads/` (mantendo o APK enxuto graças ao motor isomórfico `epubCore.mjs`).

## Decisions

### 1. Mapa de Arquivos, Capítulos, Diagramas e Orçamento de Questões (220 Questões em 8 Sessões)
- **Decisão:** Adotar nomenclatura padronizada alinhada aos Módulos 01 e 02 e às sessões `3.1` a `3.8` de `Docs/modulo-03-mcp-model-context-protocol.md`:
  - `3.1` $\rightarrow$ `cap-01-visao-geral-arquitetura-mcp.md`, `cap-01-mcp-triade-jsonrpc-lifecycle.png`, `quiz-s01.json` (**25 questões** — problema histórico $N \times M \rightarrow N + M$, USB-C para IA, JSON-RPC 2.0, Tríade Host–Client–Server $1:1$, ciclo de vida `initialize` / *capability negotiation* / troca de mensagens / terminação)
  - `3.2` $\rightarrow$ `cap-02-primitivas-e-transportes-mcp.md`, `cap-02-mcp-primitivas-e-transportes.png`, `quiz-s02.json` (**28 questões** — primitivas do servidor: `Resources` controlados pela aplicação com URIs e *subscriptions*, `Prompts` controlados pelo usuário, `Tools` controladas pelo modelo; primitivas do cliente: `Sampling` e `Roots`; camadas de transporte `stdio` vs `Streamable HTTP` / `HTTP with SSE`)
  - `3.3` $\rightarrow$ `cap-03-mcp-vs-function-calling-tradicional.md`, `cap-03-function-calling-acoplado-vs-mcp.png`, `quiz-s03.json` (**25 questões** — diferenças estruturais entre Function Calling proprietário acoplado e MCP desacoplado em nível de processo/rede com descoberta dinâmica `tools/list` vs `tools/call`, versionamento independente e framework de decisão arquitetural)
  - `3.4` $\rightarrow$ `cap-04-mcp-javascript-typescript-sdk.md`, `cap-04-typescript-sdk-server-client-adapter.png`, `quiz-s04.json` (**30 questões** — engenharia com `@modelcontextprotocol/sdk` e `zod`, registro declarativo `server.tool()` / `ResourceTemplate` / `server.prompt()`, `isError: true` vs erro de protocolo JSON-RPC, classe `Client` com `StdioClientTransport` e `StreamableHTTPClientTransport`/`SSEClientTransport`, Adapter dinâmico `listTools()` para OpenAI/Anthropic/Gemini, arquitetura em camadas `transports/tools/resources/prompts/services/` e debugging com `npx @modelcontextprotocol/inspector`)
  - `3.5` $\rightarrow$ `cap-05-ai-ready-enterprise-mcp-gateway.md`, `cap-05-enterprise-mcp-gateway-dominios.png`, `quiz-s05.json` (**26 questões** — expondo domínios internos CRM, Billing, Suporte e Produto/Analytics via MCP, padrão *MCP Gateway / Registry Interno* e design de ferramentas corporativas com granularidade semântica orientada à intenção de negócio em vez de CRUDs crus de 50 campos)
  - `3.6` $\rightarrow$ `cap-06-seguranca-governanca-waf-mcp.md`, `cap-06-mcp-security-oauth-ratelimit-waf.png`, `quiz-s06.json` (**30 questões** — OAuth 2.1 e Service/Bearer Tokens em servidores HTTP, propagação de identidade *On-Behalf-Of* e RBAC vs super-admin global, proteção contra *Agent Runaway Loops* via Rate Limiting/Quotas/Circuit Breakers, WAF de borda contra *Indirect Prompt Injection*/SSRF/SQL Injection/exfiltração e auditoria estruturada)
  - `3.7` $\rightarrow$ `cap-07-casos-uso-legado-ides-corporativo.md`, `cap-07-mcp-legacy-wrapper-multi-domain-flow.png`, `quiz-s07.json` (**26 questões** — encapsulamento de sistemas legados SQL antigos, SOAP e ERPs sem alterar código legado, plugins e agentes consumindo múltiplos MCPs, Copilots customizados em IDEs Cursor/VS Code e fluxos transversais ERP + CRM + Suporte + Datadog/Sentry)
  - `3.8` $\rightarrow$ `cap-08-hands-on-mcp-producao-fullstack.md`, `cap-08-hands-on-mcp-fullstack-multiclient.png`, `quiz-s08.json` (**30 questões** — projeto prático completo em 3 etapas: Etapa 1 Server TS dual-transport `stdio` + `Streamable HTTP` com Resources/Prompts/Tools, Zod, Service Token e Rate Limiting; Etapa 2 Back-end orquestrador MCP Client + LLM e Front-end UI com confirmação humana; Etapa 3 Testes Multi-Client no MCP Inspector, Cursor/Windsurf e App Web compondo com Postgres/Filesystem MCP)
  - Capa: `cover-modulo-03.png`
- **Alternativa considerada:** Fixar exatamente 25 questões em todas as 8 sessões (200 questões). *Rejeitado* para permitir profundidade extra nas sessões de maior superfície técnica de código, segurança e projeto prático (`3.2`, `3.4`, `3.6`, `3.8`), mantendo o limite de 25 a 30 questões por sessão.

### 2. Fronteira Editorial com Módulos 01/02 e Fidelidade ao SDK Oficial TypeScript (`@modelcontextprotocol/sdk`)
- **Decisão:**
  - **Zero redundância com Sessão `1.8`:** A Sessão `3.1` não repete tutoriais básicos de instalação; ela formaliza matematicamente a redução de complexidade $O(N \times M) \rightarrow O(N + M)$, disseca a máquina de estados do handshake JSON-RPC 2.0 (`initialize`, `notifications/initialized`, *capability negotiation*, *error codes* `-32700` a `-32603`) e aprofunda o papel arquitetural de Host, Client e Server.
  - **Padronização no ecossistema TypeScript/Node.js:** Conforme `Docs/modulo-03-mcp-model-context-protocol.md`, todos os exemplos de código utilizam TypeScript moderno com `@modelcontextprotocol/sdk`, `zod` (incluindo `.describe()` para metadados semânticos consumidos pelo LLM) e integração Express/Node.js para `Streamable HTTP` e `stdio` (destacando a regra crítica de usar `console.error`/`stderr` em servidores `stdio` para jamais corromper o stream JSON-RPC em `stdout`).

### 3. Calibragem de Metadados para o Timer da Prova Final (`computeQuestionTimeSeconds`) e UX Mobile
- **Decisão:**
  - Cada questão das 8 baterias terá `difficulty` (`foundation`: 60s, `intermediate`: 90s, `advanced`: 120s), `cognitiveLevel` (`conceptual`: +0s, `architecture`: +15s, `code-practice`: +30s) e `codeSnippet` (+15s quando presente) calibrados com precisão para que a Prova Final de 40 questões (5 por sessão `3.1`..`3.8`) gere um cronômetro justo (~65–75 min).
  - Todos os blocos de código Markdown usarão tags de linguagem explícitas (`typescript`, `json`, `bash`, `sql`, `http`) para renderizar corretamente o cabeçalho `.code-block-header` (badge + botão **Copiar**) e tabelas comparativas enxutas para `.table-scroll-wrapper`.

### 4. Padrão Visual Kindle Colorsoft para os 9 Assets PNG
- **Decisão:** Gerar capa e os 8 diagramas com `image-generator` usando especificações explícitas para tela E-Ink Kaleido 3: fundo branco puro ou papel suave (`#FFFFFF` / `#FAF8F5`), zero blocos escuros/dark mode pesados, traços limpos em azul-marinho/índigo/teal/âmbar de alto contraste e rótulos em português com tipografia grande legível a 150/300 PPI.

### 5. Higiene de LaTeX, Markdown e EPUB desde a Autoria
- **Decisão:**
  - Valores monetários escapados (`US\$`) ou fora de spans `$...$` para não colidirem com o parser KaTeX/EPUB.
  - Prompts ou templates Markdown que contenham ` ``` ` internos envolvidos em cercas externas de **4 crases** (```` ````markdown ````).
  - Validação incremental por lote via `node scripts/validate-content.mjs` e auto-auditoria XHTML via `npm run build:kindle -- --module=03`.

## Risks / Trade-offs

- **[Risk] Tópicos específicos do MCP (ex.: Streamable HTTP, Sampling/Roots, MCP Gateway corporativo ou WAF para MCP) terem poucos vídeos técnicos aprofundados em `pt-BR`** $\rightarrow$ *Mitigação:* Priorizar vídeos em português sobre MCP, criação de MCP Servers em TypeScript/Node.js, integração com Cursor/Claude/VS Code e segurança de agentes; onde inexistir equivalente técnico em `pt-BR`, incluir fallback técnico/oficial em inglês com `language: "en"` explícito e validado por `verify-youtube-videos.mjs`.
- **[Risk] Evolução da especificação MCP entre `HTTP with SSE` e `Streamable HTTP` no `@modelcontextprotocol/sdk`** $\rightarrow$ *Mitigação:* Documentar claramente nas Sessões `3.2`, `3.4` e `3.8` tanto o padrão `StreamableHTTPServerTransport` / `StreamableHTTPClientTransport` (especificação atual `2025-03-26+`) quanto a compatibilidade com `SSEServerTransport` / `SSEClientTransport`, preparando o engenheiro para ambos os cenários.
- **[Risk] Volume extenso (8 capítulos densos + 220 questões + 9 imagens) gerar divergência de âncoras `chapterAnchor`** $\rightarrow$ *Mitigação:* Produzir em 3 lotes (Unidade 1: `3.1`–`3.3`, Unidades 2–3: `3.4`–`3.5`, Unidades 4–5: `3.6`–`3.8`) executando `node scripts/validate-content.mjs` ao final de cada lote antes da auditoria final.
