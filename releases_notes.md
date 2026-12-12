# Release Notes — Engenharia de Software em IA Aplicada

Histórico oficial de releases da plataforma (Web, Kindle Colorsoft EPUB e Android APK).  
Os APKs versionados são publicados em `dist-android/releases-{id}/engenharia-software-ia-releases-{id}.apk` (com `dist-android/engenharia-software-ia.apk` apontando sempre para a versão mais recente).

---

## releases-1.1.0 (2026-12-11)

- **Android:** `versionCode 2` · `versionName "1.1.0"` · APK: `dist-android/releases-1.1.0/engenharia-software-ia-releases-1.1.0.apk`
- **Evolução do Fluxo de Autoria & Mapas Curriculares (`Docs/`):**
  - Skill `course-module-builder` atualizada com padrão editorial inline `## Laboratório de Engenharia` (paridade 100% Web, Android e Kindle Colorsoft EPUB), uso local isolado de `base/` e convenção de releases `releases-{id}` + `releases_notes.md`.
  - Adicionada **Sessão 10.8 — Custos Ambientais da Inteligência Artificial** (PUE, consumo hídrico, ASHRAE, mapas de datacenters) em `Docs/modulo-10-seguranca-e-governanca-em-ia.md`.
  - Mapeamento de cases contínuos, laboratórios e lives de referência adicionado em `Docs/modulo-01` até `Docs/modulo-12` (OpsPilot, Nexus AI-Ops, RouteWise, TrialForge, Amplitude Seguros, entre outros).
- **Upgrade Cirúrgico dos Módulos 01, 02 e 03 (Conteúdo + Active Recall):**
  - **Módulo 01:** Novos laboratórios inline cobrindo Recomendação Neural em TensorFlow.js (`cap-04`), Chrome Built-in AI / WebAI Multimodal (`cap-05`), padrão **TOON vs. JSON** para economia de tokens (`cap-06`), Grafana MCP e **WebMCP** (`cap-08`), GraphRAG com Neo4j Vector Index (`cap-09`) e Orquestração Híbrida Ollama + OpenRouter (`cap-10`), além de +12 questões inéditas nos quizzes.
  - **Módulo 02:** Novos laboratórios inline cobrindo **Smart Model Router Gateway** (`cap-02`), Safeguard contra Prompt Injection (`cap-03`), Model Tiering econômico (`cap-04`), RAG Acadêmico com Neo4j + fallback (`cap-05`), padrão **Guardinha Probabilístico Pré-LLM** com limiares determinísticos (`cap-06`), Extração de Destaques de Áudio (`cap-07`) e Análise Documental/Agendamento Clínico (`cap-08`), com quizzes recalibrados.
  - **Módulo 03:** Novos laboratórios inline cobrindo **Agent Skills como Conhecimento Procedimental** (`cap-02`), **MCP com LangChain.js (`MultiServerMCPClient`)** (`cap-04`), **Publicação de MCP Server em Registry NPM Privado** (`cap-05`), Middleware de Auth + Sliding Window Rate Limiter (`cap-06`), **Wrapping Semântico de API Legada como MCP** (`cap-07`) e Hardening Full-Stack (`stderr` + Tool Annotations) (`cap-08`), com quizzes recalibrados.
- **Qualidade & Builds:** Total de **742 questões** validadas (100% de `chapterAnchor` íntegros, 0 erros em `validate-content.mjs`), 3 EPUBs Kindle Colorsoft recompilados (`dist-kindle/modulo-01..03-kindle-colorsoft.epub`) e APK `releases-1.1.0` compilado.

---

## releases-1.0.0 (Baseline)

- **Android:** `versionCode 1` · `versionName "1.0"`
- Plataforma multi-módulo com lazy-loading (`modulo-01`, `modulo-02`, `modulo-03`), sincronização Firebase Firestore, áudios por sessão no Archive.org, provas contínuas com Mastery Gate ($\ge 70\%$), Prova Final cronometrada, exportação EPUB 3 Kindle Colorsoft on-demand e APK Android via Capacitor 7.
