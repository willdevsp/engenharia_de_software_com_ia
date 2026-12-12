## Why

Com os Módulos 01 e 02 concluídos e as evoluções arquiteturais de lazy-loading (`evolucao-ux-performance-maestria`) e provas contínuas/cronometradas (`provas-continuas-timer-e-reset`) ativas na plataforma, o curso avança para a **Etapa 3 de 12**: **Módulo 03: MCP – Model Context Protocol** (25 horas sugeridas, 8 sessões `3.1` a `3.8`, mapeado em `Docs/modulo-03-mcp-model-context-protocol.md`). Enquanto a Sessão `1.8` do Módulo 01 apresentou apenas uma introdução conceitual ao MCP, o Módulo 03 aprofunda a especificação oficial (`modelcontextprotocol.io`), a arquitetura Host–Client–Server sobre JSON-RPC 2.0, o SDK oficial TypeScript/JavaScript (`@modelcontextprotocol/sdk` + `zod`), a transformação corporativa *AI-Ready Enterprise*, segurança/governança (OAuth 2.1, Service Tokens, Rate Limiting, WAF) e um projeto prático completo de ponta a ponta (MCP Server dual-transport + Back-end + Front-end UI com aprovação humana + composição Multi-Client).

## What Changes

- **8 Capítulos em Estilo Livro Técnico (`content/modulo-03/chapters/cap-01-*.md` a `cap-08-*.md`):**
  - Cobertura aprofundada das Sessões `3.1` a `3.8` de `Docs/modulo-03-mcp-model-context-protocol.md` explicando o **por quê** (problema $N \times M$, acoplamento de tools tradicionais, riscos corporativos e de segurança), o **como funciona por dentro** (protocolo JSON-RPC 2.0, ciclo de vida e *capability negotiation*, tríade Host–Client–Server, primitivas `Resources`, `Prompts`, `Tools`, `Sampling` e `Roots`, transportes `stdio` e `Streamable HTTP`/`SSE`, MCP Gateway corporativo, OAuth 2.1/RBAC/WAF e fórmulas LaTeX válidas para KaTeX/EPUB) e o **como aplicar na prática** (código TypeScript/Node.js alinhado a `@modelcontextprotocol/sdk`, `zod` e `@modelcontextprotocol/inspector`, adaptadores dinâmicos para OpenAI/Anthropic/Gemini, wrappers para sistemas legados e projeto full-stack com Server + Back-end + Front-end UI + Multi-Client).
  - Evolução sem redundância da Sessão `1.8` do Módulo 01 e da Sessão `2.6` do Módulo 02.
  - Todos os blocos de código com tags de linguagem explícitas (`typescript`, `json`, `bash`, `sql`, `http`) para alimentar o cabeçalho `.code-block-header` + botão `Copiar`, e tabelas Markdown responsivas para `.table-scroll-wrapper`.
- **9 Ilustrações Rasterizadas Colorsoft (`content/modulo-03/assets/`):**
  - Capa `cover-modulo-03.png` e 8 diagramas arquiteturais em PNG de alto contraste com fundo claro/papel (`#FFFFFF` / `#FAF8F5`) legíveis em 150/300 PPI na tela E-Ink Kaleido 3 do Kindle Colorsoft (zero dependência de Mermaid JS em runtime).
- **Curadoria e Validação Programática de Vídeos do YouTube (PT-BR Primeiro):**
  - Seleção de vídeos técnicos em português (`pt-BR`) para as 8 sessões (com fallback controlado `language: "en"` apenas quando inexistir equivalente técnico em português, documentado explicitamente), 100% aprovados pelo script `verify-youtube-videos.mjs`.
- **8 Bancos de Provas Diagnósticas (`content/modulo-03/quizzes/quiz-s01.json` a `quiz-s08.json`):**
  - Elaboração de **25 a 30 questões por sessão** (totalizando **220 questões** inéditas: `25 + 28 + 25 + 30 + 26 + 30 + 26 + 30`) equilibradas entre `conceptual`, `architecture` e `code-practice` e calibradas em `difficulty` (`foundation`, `intermediate`, `advanced`) e `codeSnippet` para alimentar tanto os quizzes contínuos por sessão quanto o **Timer dinâmico da Prova Final do Módulo 03** (40 questões = 5 por sessão `3.1`..`3.8`).
- **Auditoria Dupla & Publicação Multiplataforma Lazy-Loaded:**
  - Auditoria nas 4 dimensões via `course-content-reviewer`, validação via `node scripts/validate-content.mjs` e `verify-youtube-videos.mjs`, compilação automática do chunk lazy `src/generated/modules/modulo-03.ts` e catálogo `src/generated/catalog.ts`, geração do livro `dist-kindle/modulo-03-kindle-colorsoft.epub` (e exportação on-demand via `epubCore.mjs` sem duplicar `.epub` em `public/downloads/`) e recompilação do APK único `dist-android/engenharia-software-ia.apk`.

## Capabilities

### New Capabilities
- `module-03-content`: Produção completa, auditada e multiplataforma do Módulo 03 — MCP (Model Context Protocol), compreendendo 8 capítulos estilo livro técnico (`3.1` a `3.8`), 9 ilustrações PNG Kindle Colorsoft, curadoria validada de vídeos YouTube PT-BR, 8 bancos de provas (25–30 questões cada, 220 no total) calibrados para o Mastery Gate e Prova Final Cronometrada, EPUB 3 Kindle Colorsoft e integração lazy-loaded na Web e no APK Android.

### Modified Capabilities
<!-- Nenhuma capability existente de plataforma é alterada (consome o pipeline multi-módulo lazy-loading, EPUB on-demand, Mastery Gate >= 70% e timer da Prova Final já estabelecidos). -->

## Impact

- **Novo Conteúdo-Fonte:** `content/modulo-03/chapters/`, `content/modulo-03/assets/` e `content/modulo-03/quizzes/`.
- **Artefatos Compilados e Distribuição:** `public/course-assets/modulo-03/`, `src/generated/catalog.ts` (`status: 'available'` para Módulo 03), `src/generated/modules/modulo-03.ts`, `src/generated/moduleLoader.ts`, `dist-kindle/modulo-03-kindle-colorsoft.epub`, `dist/` e `dist-android/engenharia-software-ia.apk`.
