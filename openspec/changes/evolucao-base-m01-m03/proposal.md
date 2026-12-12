## Why

O repositório oficial de referência da pós-graduação clonado localmente em `base/` (ignorado no Git e fora de qualquer build) contém projetos práticos reais, cases contínuos (OpsPilot, Nexus AI-Ops, RouteWise, TrialForge, Amplitude Seguros), lives técnicas avançadas e uma lacuna curricular ainda ausente em `Docs/modulo-10` (Custos Ambientais da IA). Antes de avançar para a produção do Módulo 04 em diante, precisamos consolidar uma base sólida: evoluir nosso processo de autoria (`course-module-builder` + `Docs/`) para absorver esses cases reais diretamente no texto Markdown e nos quizzes — garantindo 100% de paridade de aprendizado no Web, Android e Kindle Colorsoft — e aplicar um upgrade cirúrgico nos Módulos 01, 02 e 03 já publicados.

## What Changes

- **Evolução da Skill de Autoria (`course-module-builder`):**
  - Atualizar `.agents/skills/course-module-builder/SKILL.md` e `.agents/skills/course-module-builder/references/templates-and-pitfalls.md` para instituir a consulta obrigatória à pasta local `base/` (quando presente) na Etapa 1 como fonte de referência de projetos reais, cases contínuos e lives técnicas — sempre reescrevendo código limpo e próprio no padrão do curso (sem depender de `base/` em runtime ou build).
  - Padronizar o bloco editorial inline **`## Laboratório de Engenharia: <Caso Real>`** dentro dos capítulos Markdown (Anatomia do Caso → Código-Chave Comentado → Armadilhas de Produção & Trade-offs), preservando leitura fluida e paridade total no Web, Android e EPUB Kindle Colorsoft.
- **Atualização dos Mapas Curriculares (`Docs/`):**
  - Adicionar a **Sessão 10.8 — Custos Ambientais da Inteligência Artificial** (PUE, consumo hídrico, ASHRAE, mapas de datacenters e referências oficiais) em `Docs/modulo-10-seguranca-e-governanca-em-ia.md`.
  - Registrar em `Docs/modulo-01` a `Docs/modulo-12` a seção de **Cases, Laboratórios e Lives de Referência** (mapeando projetos de M01–M03, OpsPilot no M04, Stitch/Jules/OpenSpec no M05, Nexus AI-Ops no M06, RouteWise no M07, TrialForge no M08, Amplitude Seguros no M09, Estudo de Caso + Manual + Ambiental no M10, Lives integradoras no M11 e Entrevistas Técnicas no M12).
- **Upgrade Cirúrgico dos Módulos 01, 02 e 03 (`content/modulo-01`, `02`, `03`):**
  - **Módulo 01:** Inserir aprofundamento do padrão **TOON vs. JSON** para economia de tokens em prompts (`cap-06`), **WebMCP** e Chrome Built-in AI (`cap-05`/`cap-08`), além de blocos inline "Laboratório de Engenharia" ancorados nos exemplos reais de recomendação TF.js (`cap-04`), WebAI/MediaPipe (`cap-05`), Playwright MCP / Context7 / Grafana MCP (`cap-08`), Neo4j Embeddings + RAG (`cap-09`) e Ollama/OpenRouter (`cap-10`).
  - **Módulo 02:** Inserir blocos inline "Laboratório de Engenharia" cobrindo **Smart Model Router Gateway** (`cap-02`/`cap-04`), **Safeguard contra Prompt Injection + Guardinha Probabilístico pré-LLM** (inspirado na live de 2026-10-22) (`cap-03`/`cap-06`), extração/agendamento estruturado e análise documental multimodal (`cap-07`/`cap-08`) e RAG com banco de grafos/estudantes (`cap-05`).
  - **Módulo 03:** Inserir blocos inline "Laboratório de Engenharia" cobrindo **Agent Skills como Conhecimento Procedimental** (live 2026-02-24) (`cap-02`/`cap-04`), **MCP com LangChain** (`cap-04`), **Publicação de MCP Server em NPM Privado** (`cap-05`), **Wrapping de API Legada como MCP** (`cap-07`) e **Auth + Rate Limiting real em produção** (`cap-06`/`cap-08`).
  - **Active Recall nos Quizzes:** Enriquecer/recalibrar questões selecionadas em `content/modulo-01..03/quizzes/quiz-sYY.json` (mantendo o teto de 25–30 questões por sessão e 100% de `chapterAnchor` válidos) para cobrar decisões reais desses novos laboratórios e conceitos (TOON, WebMCP, Guardinha pré-LLM, NPM privado, MCP+LangChain).
- **Auditoria, Versionamento de Release e Rebuild Multiplataforma:**
  - Garantir zero regressões via `node scripts/validate-content.mjs`, `verify-youtube-videos.mjs` (nos 3 módulos), `npx.cmd tsc --noEmit`, `npm.cmd run build` e geração dos 3 EPUBs Kindle Colorsoft (`dist-kindle/`), sem nenhuma referência de runtime ou build à pasta `base/`.
  - Instituir o padrão de versionamento de releases Android (`releases-{id}` + `releases_notes.md` na raiz do repositório), incrementando `package.json` (`1.1.0`) e `android/app/build.gradle` (`versionCode 2`, `versionName "1.1.0"`), gerando o APK versionado em `dist-android/releases-1.1.0/engenharia-software-ia-releases-1.1.0.apk` (além de atualizar `dist-android/engenharia-software-ia.apk`) e registrando as novidades em `releases_notes.md` (também padronizado na skill `course-module-builder` para os próximos módulos).

## Capabilities

### New Capabilities
- `course-authoring-workflow`: Regras atualizadas da skill `course-module-builder`, padrão editorial inline de Laboratório de Engenharia (paridade Web/Android/EPUB) e mapas curriculares `Docs/modulo-01..12` sincronizados com os cases, labs, lives e Sessão `10.8` (Custos Ambientais).
- `modules-01-03-lab-enrichment`: Upgrade cirúrgico de capítulos e bancos de questões dos Módulos 01, 02 e 03 com laboratórios de engenharia inline, cobertura de TOON/WebMCP/Guardinha pré-LLM/MCP-LangChain/NPM privado, validação automatizada e rebuild completo (Web, EPUB Kindle Colorsoft e Android APK).

### Modified Capabilities
<!-- Nenhuma capability existente de código da plataforma UI/Firebase é alterada; os laboratórios são incorporados nativamente no Markdown compilado pelo pipeline existente. -->

## Impact

- **Workflow & Documentação:** `.agents/skills/course-module-builder/SKILL.md`, `.agents/skills/course-module-builder/references/templates-and-pitfalls.md`, `Docs/modulo-01-*.md` até `Docs/modulo-12-*.md`.
- **Conteúdo-Fonte:** Capítulos e quizzes selecionados em `content/modulo-01/`, `content/modulo-02/` e `content/modulo-03/`.
- **Artefatos Compilados:** `src/generated/catalog.ts`, `src/generated/modules/modulo-01.ts`..`modulo-03.ts`, `dist/`, `dist-kindle/modulo-01..03-kindle-colorsoft.epub` e `dist-android/engenharia-software-ia.apk`.
- **Isolamento de Build:** `base/` permanece estritamente como referência local ignorada no `.gitignore`, sem nenhum import, cópia ou dependência em scripts de build.
