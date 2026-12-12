## Purpose

Define o conteúdo autoral completo, os padrões de qualidade editorial, os artefatos visuais e midiáticos, os bancos de avaliação calibrados para o timer da Prova Final e os entregáveis multiplataforma do **Módulo 03: MCP – Model Context Protocol** (Sessões `3.1` a `3.8`).

## ADDED Requirements

### Requirement: Complete book-depth chapters covering Sessions 3.1 through 3.8
The repository SHALL include eight technical-book Markdown chapters (`content/modulo-03/chapters/cap-01-*.md` through `cap-08-*.md`) fully covering Sessions `3.1` through `3.8` of `Docs/modulo-03-mcp-model-context-protocol.md`, each containing valid YAML frontmatter (`id: "m03-s01"`..`"m03-s08"`, `module: 3`, `session: "3.1"`..`"3.8"`, `status: "reviewed"`, `subtopics`, `official_docs`, `media.audio_notebooklm: null`), deep architectural explanations, valid KaTeX/EPUB LaTeX formulas, responsive Markdown tables, and practical TypeScript/JavaScript code aligned with `@modelcontextprotocol/sdk`, `zod`, and `@modelcontextprotocol/inspector`, with explicit language tags on every fenced code block and without repeating introductory material from Session `1.8`.

#### Scenario: Authoring MCP specification, enterprise governance, security, and full-stack hands-on chapters without Module 01 redundancy
- **WHEN** authoring Sessions `3.1` through `3.8`
- **THEN** the chapters MUST advance beyond Session `1.8` to cover the $N \times M$ integration problem and JSON-RPC 2.0 lifecycle (`3.1`), server/client primitives (`Resources`, `Prompts`, `Tools`, `Sampling`, `Roots`) and `stdio` vs `Streamable HTTP`/`SSE` transports (`3.2`), architectural comparison and decision framework against proprietary Function Calling (`3.3`), production TypeScript engineering with `@modelcontextprotocol/sdk`, `zod`, dynamic LLM tool adapters, and `@modelcontextprotocol/inspector` (`3.4`), AI-Ready Enterprise domain servers (CRM, Billing, Support, Analytics) and internal MCP Gateway/Registry design (`3.5`), OAuth 2.1 / Service Tokens, On-Behalf-Of RBAC, runaway-loop rate limiting, and WAF defenses against indirect prompt injection/SSRF/SQLi (`3.6`), legacy SQL/SOAP/ERP encapsulation and multi-MCP IDE/enterprise workflows (`3.7`), and a 3-stage full-stack production Hands-on project (dual-transport MCP Server + orchestrator Back-end + human-in-the-loop Front-end UI + Multi-Client composition) (`3.8`)

#### Scenario: Validating Markdown code blocks, explicit language tags, currency spans, and LaTeX syntax
- **WHEN** the content validator parses all eight Module 03 chapters
- **THEN** every inline and display LaTeX expression MUST compile cleanly in KaTeX without subscript corruption or unescaped currency `$` collisions, every fenced code block MUST declare an explicit language tag for `.code-block-header`, and any block containing nested triple backticks MUST be wrapped in four-backtick fences

### Requirement: Colorsoft-friendly rasterized illustrations for cover and every session
Module 03 SHALL provide nine high-contrast, light-background (`#FFFFFF` or `#FAF8F5`) PNG assets inside `content/modulo-03/assets/`—comprising `cover-modulo-03.png` and one architectural diagram per chapter (`3.1` through `3.8`)—embedded via standard Markdown image links without relying on runtime Mermaid JavaScript rendering.

#### Scenario: Verifying chapter diagrams for Kindle Colorsoft E-Ink readiness
- **WHEN** inspecting and validating the assets referenced by `content/modulo-03/chapters/*.md`
- **THEN** every chapter MUST reference at least one existing, non-empty PNG diagram on disk formatted with light background, crisp lines, and legible Portuguese typography at 150/300 PPI

### Requirement: Portuguese-first YouTube video curation with programmatic verification
Each Module 03 chapter frontmatter SHALL declare curated YouTube companion videos in `media.video_url` and `media.videos`, prioritizing Portuguese (`pt-BR`) technical content and restricting English (`language: "en"`) entries strictly to topics lacking adequate Portuguese equivalents, with 100% passing verification.

#### Scenario: Running the YouTube verification script on Module 03 chapters
- **WHEN** `verify-youtube-videos.mjs` checks `content/modulo-03/chapters`
- **THEN** every declared video MUST return HTTP 200 from YouTube oEmbed, report `playabilityStatus === "OK"` and `playableInEmbed === true`, and include explicit `language: "en"` metadata only on documented fallback entries where no equivalent `pt-BR` technical video exists

### Requirement: Session mastery quiz banks of 25 to 30 diagnostic questions calibrated for the Timed Final Exam
Module 03 SHALL include eight JSON quiz banks (`content/modulo-03/quizzes/quiz-s01.json` through `quiz-s08.json`), each containing between 25 and 30 questions (`m03-sXX-qYY`, totaling 220 questions) balanced across `conceptual`, `architecture`, and `code-practice` cognitive levels, with `difficulty` (`foundation`, `intermediate`, `advanced`) and `codeSnippet` calibrated for the Timed Final Exam duration calculation (`computeQuestionTimeSeconds`), covering 100% of that chapter's `subtopics` with valid `chapterAnchor` targets, `officialDocUrl` links, and explanations justifying the correct answer and refuting all distractors.

#### Scenario: Tracing a missed Module 03 quiz question and computing Timed Final Exam duration
- **WHEN** a learner answers a Module 03 session question or starts the 40-question Module 03 Final Exam (5 questions per session `3.1`..`3.8`)
- **THEN** every question's `chapterAnchor` MUST resolve to an existing heading or anchor inside the corresponding Module 03 chapter, its `officialDocUrl` MUST link to the mapped official MCP/Zod documentation, and `computeModuleExamTiming` MUST derive a deterministic countdown from each question's `difficulty`, `cognitiveLevel`, and `codeSnippet`

### Requirement: Dual audit approval and multiplatform lazy-loaded delivery for Module 03
All Module 03 chapters and quiz banks SHALL achieve `STATUS: APPROVED` under the four dimensions of `course-content-reviewer` and zero validation errors before compiling the lazy chunk `src/generated/modules/modulo-03.ts`, generating the standalone `dist-kindle/modulo-03-kindle-colorsoft.epub` book (supporting on-demand client EPUB generation via `epubCore.mjs` without duplicating `.epub` files in `public/downloads/`), and packaging the unified Android APK (`dist-android/engenharia-software-ia.apk`).

#### Scenario: Building Web, on-demand Kindle EPUB, and unified Android APK with Module 03 integrated into the Mastery Gate
- **WHEN** content compilation, validation, Kindle EPUB generation, and Android Gradle debug build complete after Module 03 authoring
- **THEN** the Web app and unified Android APK MUST list Module 03 as `available` in `catalog.ts`, enforce sequential unlocking of Module 03 upon Module 02 approval (`>= 70%`), gate Module 04 behind Module 03's 40-question Timed Final Exam, and generate `modulo-03-kindle-colorsoft.epub` passing strict XHTML/LaTeX self-audit with all 8 chapters, 9 PNG images, and 8 commented exams without embedded audio files
