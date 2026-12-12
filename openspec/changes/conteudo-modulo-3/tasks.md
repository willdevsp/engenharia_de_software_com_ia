## 1. Preparação da Estrutura do Módulo 03

- [x] 1.1 Criar a árvore de diretórios `content/modulo-03/chapters`, `content/modulo-03/assets` e `content/modulo-03/quizzes` e confirmar o mapeamento de sessões e links oficiais de `Docs/modulo-03-mcp-model-context-protocol.md`

## 2. Geração de Ilustrações Colorsoft-Friendly (9 Assets PNG)

- [x] 2.1 Gerar via `image-generator` a capa `content/modulo-03/assets/cover-modulo-03.png` e os 4 diagramas da primeira metade (`cap-01-mcp-triade-jsonrpc-lifecycle.png`, `cap-02-mcp-primitivas-e-transportes.png`, `cap-03-function-calling-acoplado-vs-mcp.png` e `cap-04-typescript-sdk-server-client-adapter.png`) em fundo claro `#FFFFFF`/`#FAF8F5` de alto contraste; verificar existência física, tamanho não vazio e legibilidade E-Ink
- [x] 2.2 Gerar via `image-generator` os 4 diagramas da segunda metade (`cap-05-enterprise-mcp-gateway-dominios.png`, `cap-06-mcp-security-oauth-ratelimit-waf.png`, `cap-07-mcp-legacy-wrapper-multi-domain-flow.png` e `cap-08-hands-on-mcp-fullstack-multiclient.png`) no mesmo padrão Colorsoft-friendly; verificar existência física e legibilidade dos 9 PNGs em `content/modulo-03/assets/`

## 3. Curadoria de Vídeos do YouTube (PT-BR Primeiro)

- [x] 3.1 Pesquisar e mapear vídeos públicos e incorporáveis no YouTube (prioridade absoluta `pt-BR`, com fallback `language: "en"` documentado apenas onde inexistir equivalente técnico em português) para todas as 8 sessões (`3.1` a `3.8`), verificando títulos, canais e playability via `oembed` antes de preencher os frontmatters

## 4. Autoria dos Capítulos em Estilo Livro Técnico (Sessões 3.1 a 3.8)

- [x] 4.1 Escrever os capítulos da Unidade 1 (`cap-01-visao-geral-arquitetura-mcp.md`, `cap-02-primitivas-e-transportes-mcp.md` e `cap-03-mcp-vs-function-calling-tradicional.md`) cobrindo problema $N \times M$, tríade Host–Client–Server e ciclo de vida JSON-RPC 2.0, as 5 primitivas (`Resources`, `Prompts`, `Tools`, `Sampling`, `Roots`), transportes `stdio` vs `Streamable HTTP`/`SSE` e comparativo/framework de decisão contra Function Calling proprietário, com frontmatter completo, imagens, LaTeX válido, tags de linguagem explícitas e `media.audio_notebooklm: null`; validar com `node scripts/validate-content.mjs`
- [x] 4.2 Escrever os capítulos das Unidades 2 e 3 (`cap-04-mcp-javascript-typescript-sdk.md` e `cap-05-ai-ready-enterprise-mcp-gateway.md`) cobrindo engenharia de MCP Servers e Clients em TypeScript (`@modelcontextprotocol/sdk`, `zod`, `ResourceTemplate`, `isError: true`, Adapter dinâmico para LLMs, camadas de código e `@modelcontextprotocol/inspector`) e arquitetura corporativa *AI-Ready Enterprise* (domínios CRM, Billing, Suporte, Analytics, *MCP Gateway / Registry Interno* e granularidade semântica); validar com `node scripts/validate-content.mjs`
- [x] 4.3 Escrever os capítulos das Unidades 4 e 5 (`cap-06-seguranca-governanca-waf-mcp.md`, `cap-07-casos-uso-legado-ides-corporativo.md` e `cap-08-hands-on-mcp-producao-fullstack.md`) cobrindo OAuth 2.1/Service Tokens, RBAC *On-Behalf-Of*, Rate Limiting contra *Agent Runaway Loops*, WAF contra *Indirect Prompt Injection*/SSRF/SQLi, encapsulamento de sistemas legados SQL/SOAP/ERP, cenários multi-MCP (Agentes, Copilots em IDEs, fluxos transversais) e o projeto prático Hands-on em 3 etapas (Server TS dual-transport + Back-end/Front-end UI com confirmação humana + testes Multi-Client); validar com `node scripts/validate-content.mjs`

## 5. Bancos de Provas Diagnósticas Calibrados para o Timer (25 a 30 Questões por Sessão)

- [x] 5.1 Criar `content/modulo-03/quizzes/quiz-s01.json` (25 Qs), `quiz-s02.json` (28 Qs), `quiz-s03.json` (25 Qs) e `quiz-s04.json` (30 Qs) equilibrados entre `conceptual`, `architecture` e `code-practice`, com `difficulty` e `codeSnippet` calibrados para o timer da Prova Final e cobrindo 100% dos `subtopics` e âncoras `chapterAnchor`; validar com `node scripts/validate-content.mjs`
- [x] 5.2 Criar `content/modulo-03/quizzes/quiz-s05.json` (26 Qs), `quiz-s06.json` (30 Qs), `quiz-s07.json` (26 Qs) e `quiz-s08.json` (30 Qs) com explicações comentadas justificando a resposta correta, refutando todos os distratores e referenciando `officialDocUrl`; validar com `node scripts/validate-content.mjs` garantindo zero erros nas 220 questões

## 6. Auditoria Dupla Obrigatória (`course-content-reviewer` + Scripts)

- [x] 6.1 Executar `node .agents/skills/course-module-builder/scripts/verify-youtube-videos.mjs content/modulo-03/chapters` e `node scripts/validate-content.mjs`, confirmando status `VALID` e zero erros de incorporação/URL nos vídeos
- [x] 6.2 Aplicar o protocolo completo das 4 dimensões de `.agents/skills/course-content-reviewer/SKILL.md` sobre os 8 capítulos, 9 imagens e 8 provas do Módulo 03, corrigindo qualquer apontamento até atingir `STATUS: APPROVED` integral

## 7. Compilação Lazy-Loaded, Kindle Colorsoft EPUB e APK Único Android

- [x] 7.1 Executar `node scripts/compile-content.mjs`, `npx.cmd tsc --noEmit`, `npm.cmd run build` e `npm.cmd run build:kindle -- --module=03`, verificando a geração de `public/course-assets/modulo-03/`, do chunk lazy `src/generated/modules/modulo-03.ts`, do catálogo `src/generated/catalog.ts` (`status: 'available'`) e de `dist-kindle/modulo-03-kindle-colorsoft.epub` (mantendo `public/downloads/` sem arquivos `.epub` estáticos)
- [x] 7.2 Sincronizar Capacitor e recompilar o APK único (`npx.cmd cap sync android` + `.\gradlew.bat assembleDebug`), atualizando `dist-android/engenharia-software-ia.apk`, e inspecionar na aplicação Web compilada a presença do Módulo 03 no catálogo, o Mastery Gate (`>= 70%`), a Prova Final Cronometrada (40 questões) e a geração on-demand do EPUB Kindle Colorsoft
