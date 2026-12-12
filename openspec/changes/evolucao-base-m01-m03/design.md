## Context

Os Módulos 01, 02 e 03 já estão publicados na plataforma multi-módulo (Web lazy-loaded, EPUB 3 para Kindle Colorsoft e APK Android via Capacitor) com 27 capítulos, ilustrações PNG Colorsoft e bancos de 25–30 questões por sessão. O clone local `base/` (já protegido no `.gitignore`) traz projetos reais, cases contínuos e 8 lives técnicas da pós-graduação. Veja `proposal.md` para motivação completa.

Restrições-chave:
- `base/` **nunca** entra no Git nem em nenhum build (nem como cópia de arquivo, nem como import). Todo código nos capítulos é escrito de forma limpa, didática e autoral no nosso padrão.
- O conteúdo enriquecido precisa manter 100% de compatibilidade com `scripts/validate-content.mjs`, `scripts/compile-content.mjs`, `scripts/build-epub.mjs` (KaTeX/LaTeX, cercas de 4 crases quando houver `` ``` `` internos, tags de linguagem explícitas) e `verify-youtube-videos.mjs`.
- Nenhuma quebra de `chapterAnchor` existente nos quizzes ou de chaves de progresso no Firestore (`study_state/default`, `session_audios`).

## Goals / Non-Goals

**Goals:**
- Evoluir `course-module-builder` e `Docs/modulo-01..12` para estabelecer o padrão de autoria baseado em cases reais + bloco inline `## Laboratório de Engenharia`.
- Corrigir a lacuna da Sessão `10.8` (Custos Ambientais da IA) em `Docs/modulo-10-seguranca-e-governanca-em-ia.md`.
- Enriquecer cirurgicamente M01, M02 e M03 (capítulos selecionados + questões de Active Recall nos quizzes) com os projetos e conceitos de fronteira identificados em `base/` e `base/lives/`.
- Recompilar e validar Web, os 3 EPUBs Kindle Colorsoft e o APK Android com zero erros.

**Non-Goals:**
- Não alterar componentes de UI React (`ChapterReader.tsx`, `QuizView.tsx`, etc.) para criar cards extras de laboratório — a entrega inline no Markdown oferece maior retenção contextual e paridade 100% com o Kindle Colorsoft.
- Não produzir ainda o conteúdo dos Módulos 04 a 12 (cada um terá sua própria mudança OpenSpec, começando por `conteudo-modulo-4` após esta base sólida).
- Não regenerar ilustrações PNG existentes de M01–M03 (elas já são Colorsoft-friendly e coerentes com os capítulos).
- Não alterar IDs de sessão (`1.1`..`3.8`) nem reduzir o número de questões já existentes.

## Decisions

### 1. Laboratórios Inline no Markdown vs. Card/Aba Separada na UI
- **Decisão:** Adotar um bloco editorial padronizado inline dentro dos capítulos Markdown (`## Laboratório de Engenharia: <Título>`), dividido em *Anatomia do Caso*, *Código-Chave Comentado* e *Armadilhas de Produção & Trade-offs*.
- **Racional:** Conecta teoria ↔ código ↔ trade-off no mesmo fluxo de leitura, exige zero manutenção extra na UI e garante **100% de paridade no EPUB do Kindle Colorsoft** (onde componentes React extras não existiriam).
- **Alternativa considerada:** Criar um card colapsável `labs` no `ChapterReader.tsx`. Descartada porque incentivaria leitura passiva ("lista de links") e criaria assimetria com o EPUB.

### 2. Upgrade Cirúrgico nos Capítulos de M01–M03 vs. Reescrita Total
- **Decisão:** Preservar integralmente a estrutura, frontmatter, vídeos validados e slugs de seção existentes em `content/modulo-01..03/chapters/`, inserindo novas seções bem delimitadas no ponto didático exato de cada capítulo.
- **Racional:** Evita quebrar `chapterAnchor` dos 700+ itens de quiz já existentes, mantém estabilidade das provas contínuas e foca esforço apenas no delta de maior ganho de conhecimento.
- **Alternativa considerada:** Reescrever capítulos inteiros. Descartada pelo alto risco de regressão em âncoras e custo desproporcional frente aos Módulos 04–12 ainda pendentes.

### 3. Estratégia de Active Recall nos Quizzes (Teto 25–30 Questões)
- **Decisão:** Nos quizzes cuja sessão tem `< 30` questões, adicionar 2–3 novas questões focadas nos novos laboratórios/conceitos (TOON, WebMCP, Guardinha pré-LLM, NPM privado, MCP+LangChain). Nos quizzes que já estão com `30` questões, substituir 1–2 questões mais genéricas/redundantes por questões de `architecture`/`code-practice` ancoradas nos novos blocos — preservando sempre o intervalo `25–30` e a numeração sequencial de IDs.
- **Racional:** Mantém conformidade estrita com o schema e a política de 25–30 questões por sessão validada por `validate-content.mjs`, sem inflar o tempo de estudo.

### 4. Mapeamento Curricular em `Docs/` Sem Acoplar Caminhos Locais ao Runtime
- **Decisão:** Documentar os cases reais, laboratórios e lives em uma seção dedicada no final de cada `Docs/modulo-XX-*.md` (apenas documentação de planejamento/autoria) e referenciar `base/` como insumo opcional/local na skill `course-module-builder`.
- **Racional:** Mantém o repositório autossuficiente caso alguém clone o projeto sem `base/`, ao mesmo tempo em que guia perfeitamente a produção dos Módulos 04–12.

### 5. Convenção de Versionamento de APK (`releases-{id}`) e `releases_notes.md`
- **Decisão:** Adotar versionamento semântico alinhado entre `package.json` (`1.1.0`), `android/app/build.gradle` (`versionCode 2`, `versionName "1.1.0"`), saída versionada em `dist-android/releases-1.1.0/engenharia-software-ia-releases-1.1.0.apk` (mantendo também `dist-android/engenharia-software-ia.apk` como ponteiro da versão mais recente) e changelog estruturado em `releases_notes.md` na raiz do projeto.
- **Racional:** Permite rastrear exatamente qual versão do APK está instalada no celular, facilita rollback para uma versão anterior em `dist-android/` e documenta de forma legível cada evolução do curso e da plataforma.

## Risks / Trade-offs

- **[Quebra de `chapterAnchor` ao editar headings existentes]** → Nunca renomear headings existentes em M01–M03; apenas acrescentar novos headings e validar obrigatoriamente com `node scripts/validate-content.mjs`.
- **[Quebra de renderização Markdown/EPUB por cercas aninhadas ou LaTeX inválido]** → Usar 4 crases (`` ```` ``) sempre que um bloco de código contiver exemplos com `` ``` `` internos, manter tags de linguagem explícitas em todos os blocos e conferir a compilação completa dos 3 EPUBs.
- **[Exceder o limite de 30 questões por quiz ou duplicar IDs]** → Conferir contagem atual de cada `quiz-sYY.json` antes de editar e validar com `validate-content.mjs`.
- **[Vazamento acidental de arquivos ou referências a `base/` no build]** → Verificar via busca no projeto que `src/`, `scripts/` e `content/` não possuem links ou imports para `base/`.
