## Purpose

Define o fluxo padronizado de autoria do curso (`course-module-builder` e mapas curriculares `Docs/`) para absorver projetos reais, cases contínuos e lives de referência local (`base/`) diretamente nos capítulos Markdown e bancos de questões, garantindo paridade multiplataforma (Web, Android e Kindle Colorsoft) e isolamento total da pasta `base/` em builds.

## ADDED Requirements

### Requirement: Consulta a Referências Locais e Isolamento de Build
O fluxo de autoria definido em `.agents/skills/course-module-builder/SKILL.md` e em `references/templates-and-pitfalls.md` MUST orientar a consulta à pasta local `base/` (quando disponível) como fonte primária de casos reais, laboratórios e lives durante a etapa de mapeamento de novos módulos e revisões, sem jamais importar, copiar ou referenciar arquivos de `base/` nos artefatos de build ou runtime da plataforma.

#### Scenario: Autoria de módulo com referência local presente
- **WHEN** o autor inicia a criação ou revisão de um módulo usando a skill `course-module-builder`
- **THEN** o fluxo instrui a leitura dos READMEs, unidades, laboratórios e lives correlatas em `base/` para extrair decisões arquiteturais e reescrever código próprio, limpo e tipado nos capítulos em `content/modulo-XX/`

#### Scenario: Isolamento total de build e versionamento
- **WHEN** os scripts de validação, compilação Web, EPUB Kindle ou APK Android são executados
- **THEN** nenhum script lê, empacota ou depende de `base/`, que permanece ignorada em `.gitignore`

### Requirement: Padrão Editorial Inline de Laboratório de Engenharia
Os capítulos enriquecidos ou criados sob o novo fluxo MUST incorporar laboratórios práticos diretamente no corpo Markdown usando uma estrutura editorial consistente (anatomia do caso real, código-chave comentado com tag de linguagem explícita e armadilhas de produção/trade-offs), assegurando leitura completa e equivalente na Web, no Android e no EPUB Kindle Colorsoft.

#### Scenario: Renderização multiplataforma do Laboratório de Engenharia
- **WHEN** um capítulo contendo o bloco inline de Laboratório de Engenharia é compilado para Web, Android e EPUB Kindle Colorsoft
- **THEN** todo o conteúdo técnico, blocos de código e tabelas aparecem integralmente nas três mídias sem exigir componentes visuais exclusivos de UI

### Requirement: Sincronização dos Mapas Curriculares em Docs
Os arquivos `Docs/modulo-01-*.md` até `Docs/modulo-12-*.md` MUST mapear os cases contínuos, laboratórios práticos e lives técnicas de referência correspondentes a cada disciplina, e `Docs/modulo-10-seguranca-e-governanca-em-ia.md` MUST incluir a **Sessão 10.8 — Custos Ambientais da Inteligência Artificial** (eficiência energética/PUE, consumo hídrico, diretrizes ASHRAE e mapas de datacenters).

#### Scenario: Cobertura da Sessão 10.8 no Módulo 10
- **WHEN** o mapa curricular `Docs/modulo-10-seguranca-e-governanca-em-ia.md` é consultado para planejamento do Módulo 10
- **THEN** a Sessão `10.8` consta explicitamente com objetivos, subtópicos e referências oficiais sobre impacto ambiental e energético de datacenters de IA

#### Scenario: Mapeamento de cases nos módulos futuros (M04–M12)
- **WHEN** qualquer mapa `Docs/modulo-04` a `Docs/modulo-12` é aberto para iniciar um novo módulo
- **THEN** o documento indica explicitamente o case contínuo, os laboratórios-chave e as lives relacionadas para orientar a autoria do livro técnico e dos quizzes

### Requirement: Versionamento de Releases Android e Release Notes
Cada entrega publicada do curso MUST incrementar `version` em `package.json` e `versionCode`/`versionName` em `android/app/build.gradle`, publicar o APK sob a convenção `dist-android/releases-{id}/engenharia-software-ia-releases-{id}.apk` (mantendo `dist-android/engenharia-software-ia.apk` sincronizado com a última build) e registrar as mudanças correspondentes em `releases_notes.md` na raiz do repositório.

#### Scenario: Publicação da release 1.1.0 após upgrade M01–M03
- **WHEN** o build Android final é concluído após o upgrade dos Módulos 01–03
- **THEN** `package.json` está em `1.1.0`, `android/app/build.gradle` está em `versionCode 2` e `versionName "1.1.0"`, o APK existe em `dist-android/releases-1.1.0/engenharia-software-ia-releases-1.1.0.apk`, e `releases_notes.md` contém a entrada completa de `releases-1.1.0`
