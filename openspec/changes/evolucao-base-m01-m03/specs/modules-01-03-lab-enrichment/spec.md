## Purpose

Especifica o upgrade cirúrgico de conteúdo e avaliação dos Módulos 01, 02 e 03 já publicados (`content/modulo-01`, `02`, `03`), incorporando laboratórios de engenharia inline baseados nos projetos reais de referência, cobrindo tópicos de fronteira ausentes (TOON, WebMCP, Guardinha probabilístico pré-LLM, Agent Skills procedimentais, publicação de MCP em NPM privado e MCP com LangChain) e validando a integridade completa nos builds Web, EPUB Kindle Colorsoft e APK Android.

## ADDED Requirements

### Requirement: Upgrade Cirúrgico do Módulo 01
Os capítulos de `content/modulo-01/chapters/` MUST incorporar blocos inline de Laboratório de Engenharia e aprofundamentos técnicos cobrindo: recomendação neural em TensorFlow.js (`cap-04`), WebAI / Chrome Built-in AI e **WebMCP** (`cap-05`/`cap-08`), formato **TOON vs. JSON** para economia de tokens em prompts (`cap-06`), automação real com Playwright MCP / Context7 / Grafana MCP (`cap-08`), embeddings e RAG com Neo4j (`cap-09`) e inferência local/orquestrada com Ollama e OpenRouter (`cap-10`).

#### Scenario: Cobertura de TOON vs. JSON no Capítulo 06 do Módulo 01
- **WHEN** o estudante lê o capítulo de Prompt Engineering (`cap-06-prompt-engineering-pratica.md`)
- **THEN** encontra comparação técnica concreta entre JSON e TOON (Token-Oriented Object Notation), exemplo estruturado com cercas de código válidas e critérios de quando adotar cada formato

#### Scenario: Preservação de âncoras e integridade do Módulo 01
- **WHEN** `node scripts/validate-content.mjs` é executado após o upgrade do Módulo 01
- **THEN** todos os 11 capítulos e todos os `chapterAnchor` dos 11 quizzes passam com zero erros

### Requirement: Upgrade Cirúrgico do Módulo 02
Os capítulos de `content/modulo-02/chapters/` MUST incorporar blocos inline de Laboratório de Engenharia cobrindo: **Smart Model Router Gateway** com roteamento por custo/latência e fallback (`cap-02`/`cap-04`), **Safeguard contra Prompt Injection** combinado ao padrão de **classificador probabilístico pré-LLM ("Guardinha")** com limiares determinísticos (`cap-03`/`cap-06`), RAG avançado em grafos/estudantes (`cap-05`), e laboratórios práticos de extração/agendamento estruturado e análise multimodal de documentos e mídia (`cap-07`/`cap-08`).

#### Scenario: Padrão de Guardrail Probabilístico pré-LLM no Módulo 02
- **WHEN** o estudante estuda segurança e orquestração em produção no Módulo 02
- **THEN** encontra a arquitetura de camada determinística sobre probabilidades (jailbreak, spam, fora de escopo e intenção) executada antes da chamada ao LLM principal, incluindo trade-offs de latência e custo

#### Scenario: Validação integral do Módulo 02
- **WHEN** `node scripts/validate-content.mjs` é executado após o upgrade do Módulo 02
- **THEN** todos os 8 capítulos e 8 bancos de questões passam sem erros de schema, slugs ou referências

### Requirement: Upgrade Cirúrgico do Módulo 03
Os capítulos de `content/modulo-03/chapters/` MUST incorporar blocos inline de Laboratório de Engenharia cobrindo: **Agent Skills como Conhecimento Procedimental** complementar ao MCP (`cap-02`/`cap-04`), integração de **MCP com LangChain** (`cap-04`), **publicação e versionamento de MCP Server em registry NPM privado** (`cap-05`), **autenticação e rate limiting em produção** (`cap-06`/`cap-08`) e **wrapping de API legada como MCP Server** (`cap-07`).

#### Scenario: Publicação corporativa de MCP em NPM privado e integração LangChain
- **WHEN** o estudante lê os capítulos 04 e 05 do Módulo 03
- **THEN** encontra o fluxo prático de consumo de ferramentas MCP em agentes LangChain e as práticas de empacotamento/publicação de servidores MCP em registry NPM privado corporativo

#### Scenario: Validação integral do Módulo 03
- **WHEN** `node scripts/validate-content.mjs` é executado após o upgrade do Módulo 03
- **THEN** todos os 8 capítulos e 8 bancos de questões passam com zero erros

### Requirement: Recalibração de Active Recall nos Quizzes e Rebuild Multiplataforma
Os bancos de questões (`content/modulo-01..03/quizzes/quiz-sYY.json`) MUST incorporar questões de `architecture` e `code-practice` cobrindo os novos laboratórios e conceitos adicionados — respeitando o teto de 25–30 questões por sessão e âncoras válidas — e o pipeline MUST concluir sem erros a validação de vídeos YouTube, compilação TypeScript, build Web, geração dos 3 EPUBs Kindle Colorsoft e geração do APK Android.

#### Scenario: Questões conectadas aos novos laboratórios
- **WHEN** o aluno realiza os quizzes das sessões atualizadas dos Módulos 01, 02 e 03
- **THEN** existem questões testando decisões reais sobre TOON, WebMCP, Smart Model Router, Guardinha pré-LLM, Agent Skills, NPM privado para MCP e MCP+LangChain, todas apontando para `chapterAnchor` válidos nos capítulos atualizados

#### Scenario: Build multiplataforma verde após o upgrade
- **WHEN** o pipeline de validação e build completo é executado (`validate-content.mjs`, `verify-youtube-videos.mjs`, `tsc --noEmit`, `npm run build`, EPUBs e `gradlew assembleDebug`)
- **THEN** todos os comandos terminam com código de saída 0 e os artefatos Web, EPUB (`modulo-01..03`) e APK Android são gerados com sucesso
