---
id: "m03-s01"
title: "Sessão 3.1 — Visão Geral e Arquitetura do Model Context Protocol (MCP)"
module: 3
session: "3.1"
slug: "cap-01-visao-geral-arquitetura-mcp"
estimatedMinutes: 90
status: "reviewed"
subtopics:
  - "O Problema Histórico N×M e a Economia de Integrações de IA"
  - "A Analogia USB-C e Desacoplamento via JSON-RPC 2.0"
  - "A Tríade Arquitetural: MCP Host, MCP Client e MCP Server"
  - "Ciclo de Vida do Protocolo: Initialize, Capability Negotiation e Terminação"
  - "Anatomia de Mensagens JSON-RPC 2.0: Requests, Responses, Notifications e Erros"
official_docs:
  - title: "MCP Official Specification – Core Architecture"
    url: "https://modelcontextprotocol.io/docs/concepts/architecture"
    section: "Protocol Layer, Participants and Transport"
  - title: "MCP Specification – Lifecycle & JSON-RPC Messages"
    url: "https://modelcontextprotocol.io/specification/latest/basic/lifecycle"
    section: "Initialization, Operation and Shutdown"
  - title: "Model Context Protocol – Introduction"
    url: "https://modelcontextprotocol.io/introduction"
    section: "Why MCP and Core Motivation"
media:
  audio_notebooklm: null
  video_url: "https://www.youtube.com/watch?v=hsO63OTyeTc"
  videos:
    - title: "Model Context Protocol (MCP) explicado: o “USB‑C” da IA para integrar LLMs a dados e ferramentas"
      channel: "Vini Lana"
      url: "https://www.youtube.com/watch?v=hsO63OTyeTc"
      language: "pt-BR"
    - title: "Protocolo de Contexto de Modelo - MCP - Explicado"
      channel: "Aulas de Computação"
      url: "https://www.youtube.com/watch?v=vz90bsZSNI8"
      language: "pt-BR"
---

# Sessão 3.1: Visão Geral e Arquitetura do Model Context Protocol (MCP)

> **Unidade 1 — Fundamentos Arquiteturais do Padrão Aberto**  
> **Foco de Engenharia:** Modelagem matemática do salto $N \times M \to N + M$, desacoplamento entre camada de protocolo e transporte sobre **JSON-RPC 2.0**, isolamento de segurança e estado na tríade **Host–Client–Server** ($1:N$ e $1:1$), máquina de estados do ciclo de vida (`initialize`, negociação de capacidades, cancelamento e *shutdown*) e inspeção de quadros no fio.

Na **Sessão 1.8**, usamos o MCP na prática com servidores prontos em `.cursor/mcp.json` e workflows do n8n. No **Módulo 02**, isolamos provedores AIaaS atrás de *gateways* hexagonais em TypeScript. Configurar arquivos JSON na IDE, contudo, não basta para **projetar infraestrutura interoperável**, depurar *streams* `stdio` corrompidos ou impor isolamento *multi-tenant*.

Nesta **Sessão 3.1**, dissecamos a especificação formal do **Model Context Protocol (MCP)** no nível de *wire protocol*: a economia matemática de escala, os trade-offs do JSON-RPC 2.0 frente a gRPC/REST/GraphQL, as fronteiras entre Host, Client e Server e a máquina de estados determinística da sessão.

![Problema N×M vs. Padrão N+M e Tríade Host–Client–Server com Ciclo de Vida JSON-RPC 2.0](../assets/cap-01-mcp-triade-jsonrpc-lifecycle.png)

O diagrama sintetiza os dois eixos deste capítulo. À esquerda, a malha combinatória $N \times M$ colapsa para uma arquitetura linear $N + M$ mediada por um barramento aberto. À direita, um **MCP Host** coordena múltiplos **MCP Clients** ($1:N$), cada qual isolado em uma sessão **JSON-RPC 2.0** dedicada ($1:1$) com um **MCP Server**, regida por três fases rigorosas de ciclo de vida.

---

<a id="problema-nxm-economia-integracoes"></a>
## 1. O Problema Histórico N×M e a Economia de Integrações de IA

### 1.1. De Grafo Bipartido Completo ($K_{N,M}$) à Topologia $N + M$

Antes do MCP (novembro de 2024), conectar modelos a sistemas externos exigia cola proprietária para cada par aplicação–fonte. Seja $H = \{h_1, \dots, h_N\}$ o conjunto de **aplicações hospedeiras** (Cursor, Windsurf, Claude Desktop, portais web, bots SRE) e $S = \{s_1, \dots, s_M\}$ o conjunto de **fontes de contexto e ferramentas** (PostgreSQL, GitHub, Jira, Slack, Sentry, ERPs).

Sem protocolo comum, cada aplicação $h_i$ adota seu formato de *tool calling* (OpenAI `tools`, Anthropic `tool_use`, Gemini `functionDeclarations`) e cada sistema $s_j$ expõe APIs heterogêneas. A topologia forma um **grafo bipartido completo** $K_{N,M}$ com crescimento multiplicativo:

$$|E_{\text{acoplado}}| = N \times M$$

Com o **MCP** como barramento único, cada Host implementa **um** cliente ($N$) e cada fonte expõe **um** servidor ($M$), reduzindo a topologia para:

$$|E_{\text{MCP}}| = N + M$$

O impacto decisivo surge na **derivada marginal de expansão** ao adicionar uma ferramenta ($\Delta M = 1$) ou um cliente ($\Delta N = 1$):

$$\Delta E_{\text{acoplado}}(\Delta M = 1) = N \quad \text{vs.} \quad \Delta E_{\text{MCP}}(\Delta M = 1) = 1$$

Ao lançar um novo conector de Data Warehouse, o modelo acoplado exige $N$ reimplementações; no MCP, publica-se **1** servidor e todas as $N$ superfícies compatíveis o consomem imediatamente.

### 1.2. Custo de Manutenção por *Breaking Change* de SDK e TCO Corporativo

Na engenharia de plataforma, o gargalo letal do modelo $N \times M$ não é a construção inicial (*Day-1 Build*), mas a **erosão por manutenção contínua (*Day-2 Operations*)**. APIs externas e SDKs de LLMs introduzem *breaking changes* frequentes — depreciações de endpoints, alteração de limites de *rate limit*, mudanças de formato de paginação e correções de vulnerabilidades.

Seja $C_{\text{dev}}$ o custo inicial de um conector sob medida, $C_{\text{proto}}$ o custo de construir um adaptador aderente ao MCP (com validação de schema e testes de conformidade), $f$ a frequência anual média de *breaking changes* por conector acoplado e $C_{\text{patch}}$ o custo unitário de atualizar, testar e reimplantar um adaptador quebrado. O Custo Total de Propriedade (TCO) anual é modelado por:

$$C_{\text{total}}^{(N \times M)} = N \cdot M \cdot \left(C_{\text{dev}} + f \cdot C_{\text{patch}}\right)$$

$$C_{\text{total}}^{(N + M)} = (N + M) \cdot \left(C_{\text{proto}} + f_{\text{spec}} \cdot C_{\text{patch}}\right)$$

Em uma organização média operando $N = 6$ superfícies de IA conectadas a $M = 15$ sistemas corporativos ($90$ pares ponto a ponto vs. $21$ componentes MCP), considere custos conservadores de engenharia: $C_{\text{dev}}$ de US\$ 6.000, $C_{\text{proto}}$ de US\$ 7.000, $C_{\text{patch}}$ de US\$ 2.200 por atualização, $f = 2$ quebras anuais nos conectores acoplados e $f_{\text{spec}} = 1$ atualização absorvida na fronteira única de cada componente MCP:

* **Arquitetura Acoplada ($90$ conectores):** Custo no Ano 1 de US\$ 936.000 ($90 \times 10.400$), com passivo recorrente de US\$ 396.000/ano apenas para acompanhar *breaking changes*.
* **Arquitetura MCP ($21$ componentes):** Custo no Ano 1 de US\$ 193.200 ($21 \times 9.200$), com manutenção anual recorrente reduzida para US\$ 46.200/ano.

Mesmo assumindo um custo unitário inicial maior para padronização, o MCP reduz o desembolso do Ano 1 em **$\approx 4{,}84\times$** e o custo contínuo de manutenção em **$\approx 8{,}57\times$**. Além do orçamento, elimina-se a **deriva semântica (*schema drift*)**: sem um contrato único, cinco integrações independentes do mesmo CRM acabam expondo assinaturas e códigos de erro divergentes ao LLM, degradando a taxa de acerto do agente.

### 1.3. Precedente Histórico: Do LSP (*Language Server Protocol*) ao MCP

O MCP replica conscientemente a estratégia vencedora do **LSP (*Language Server Protocol*)**, criado pela Microsoft em 2016 para encerrar a fragmentação $N \times M$ entre editores de código e analisadores de linguagem.

| Dimensão Arquitetural | **LSP (*Language Server Protocol*)** | **MCP (*Model Context Protocol*)** |
| :--- | :--- | :--- |
| **Matriz Resolvida** | $N$ Editores/IDEs $\times$ $M$ Linguagens | $N$ Aplicações de IA (Hosts) $\times$ $M$ Fontes e Ferramentas |
| **Wire Protocol** | **JSON-RPC 2.0** (framing `Content-Length`) | **JSON-RPC 2.0** (NDJSON em `stdio` ou HTTP/SSE) |
| **Ciclo de Vida** | `initialize` $\to$ `initialized` $\to$ `shutdown` $\to$ `exit` | `initialize` $\to$ `notifications/initialized` $\to$ encerramento no transporte |
| **Primitivas Centrais** | `completion`, `hover`, `definition`, `publishDiagnostics` | `Tools` (LLM), `Resources` (Host), `Prompts` (Dev), `Sampling`, `Roots` |
| **Controle de Fluxo** | **Determinístico** (eventos de digitação e AST no editor) | **Probabilístico + Governado** (raciocínio do LLM mediado pelo Host) |
| **Fronteira de Risco** | Workspace local de código confiável | Credenciais externas, RBAC, OAuth 2.1, HITL e *Prompt Injection* |

A diferença crucial reside no último item: enquanto um servidor LSP apenas lê arquivos locais e emite diagnósticos de compilação, um **MCP Server** frequentemente dispara mutações externas comandadas por um modelo probabilístico exposto a dados não confiáveis. Por isso, o MCP exige negociação rigorosa de capacidades e fronteiras explícitas de consentimento.

---

<a id="analogia-usbc-json-rpc-20"></a>
## 2. A Analogia "USB-C" e o Desacoplamento via JSON-RPC 2.0

### 2.1. Ortogonalidade entre Camada de Protocolo e Camada de Transporte

A metáfora do **"USB-C para IA"** traduz um princípio clássico de arquitetura de redes: a **separação ortogonal entre protocolo lógico e meio de transporte**. No hardware USB-C, o conector físico padronizado independe do protocolo lógico multiplexado no fio (USB4, DisplayPort ou Power Delivery). De modo idêntico, a especificação MCP (*Core Architecture*) divide-se em duas camadas:

1. **Camada de Protocolo (*Protocol Layer*):** Governa enquadramento JSON-RPC 2.0, correlação de chamadas por `id`, máquina de estados de inicialização e contratos de primitivas (`tools/call`, `resources/read`, `sampling/createMessage`). É totalmente agnóstica ao meio físico.
2. **Camada de Transporte (*Transport Layer*):** Cuida apenas da serialização UTF-8 e entrega bidirecional de quadros entre pares — seja via descritores locais `stdin`/`stdout` (*Standard Input/Output*), seja via rede com **Streamable HTTP** (evolução do antigo *HTTP+SSE*).

Essa ortogonalidade permite desenvolver um servidor MCP localmente via `stdio` na máquina do engenheiro e promovê-lo a serviço corporativo remoto via `Streamable HTTP` sem reescrever uma única linha de lógica de domínio.

### 2.2. Por Que JSON-RPC 2.0 em Vez de REST, GraphQL ou gRPC?

Ao especificar o protocolo no nível de fio, a escolha do **JSON-RPC 2.0** frente a **REST/OpenAPI**, **GraphQL** e **gRPC (Protobuf/HTTP2)** responde diretamente às necessidades de agentes locais e remotos:

| Critério de Engenharia | **JSON-RPC 2.0 (MCP)** | **REST / OpenAPI** | **GraphQL** | **gRPC (Protobuf + HTTP/2)** |
| :--- | :--- | :--- | :--- | :--- |
| **Bidirecionalidade Simétrica** | **Nativa:** Client e Server iniciam *Requests* e *Notifications* no mesmo canal | Assimétrica (Server não chama Client sem *webhooks* paralelos) | Parcial (*Subscriptions* são fluxos passivos de eventos) | Bidirecional via *streams*, porém acoplada a HTTP/2 |
| **Operação Local (`stdio`)** | **Imediata:** 1 JSON por linha em `stdin`/`stdout`, zero portas TCP ou TLS | Incompatível (depende de verbos, URLs e códigos HTTP) | Incompatível (acoplada a endpoints HTTP) | Complexa (não opera nativamente em pipes POSIX simples) |
| **JSON Schema Dinâmico** | **Direto:** Descreve `inputSchema` em runtime sem compilação prévia | Verboso (OpenAPI exige parsers pesados no contexto) | Focado em grafos de consulta, fraco para ações imperativas | **Alto atrito:** exige arquivos `.proto`, compilador `protoc` e *codegen* |
| **Notificações Fire-and-Forget** | **Nativa:** Ausência de `id` define mensagem sem resposta | Exige resposta HTTP artificial (`202 Accepted`) | Não padronizada para comandos | Exige definição explícita de tipos `Empty` |
| **Inspeção e Depuração** | Trivial (`JSON.parse`); legível em qualquer terminal | Simples em HTTP, inviável em pipes | Média (AST de queries) | Difícil no fio (payload binário opaco) |

Dois motivos selaram essa decisão. Primeiro, **LLMs falam JSON e JSON Schema nativamente**: as definições obtidas via `tools/list` convertem-se quase diretamente nos parâmetros `tools` da OpenAI, Anthropic e Gemini sem geração de stubs Protobuf. Segundo, **o fluxo do MCP é bidirecional por design**: em cenários agênticos, o servidor precisa enviar requisições ativas de volta ao cliente (como `sampling/createMessage` ou `roots/list`) usando exatamente a mesma gramática de mensagens.

### 2.3. Sessão *Stateful* sobre Canais Bidirecionais vs. Escalabilidade *Stateless*

Embora cada quadro JSON-RPC 2.0 seja sintaticamente autossuficiente, o modelo clássico do MCP estabelece uma **sessão rigorosamente *stateful* sobre canais bidirecionais**. Cinco recursos do protocolo dependem de estado retido entre chamadas:

1. **Bloqueio de Capacidades (*Capability Negotiation*):** O conjunto de extensões legais para aquela conexão é negociado no *handshake* inicial e vigora até o encerramento.
2. **Assinaturas de Recursos:** Chamadas `resources/subscribe` registram o interesse daquela sessão específica para receber `notifications/resources/updated` quando um recurso muda.
3. **Atualização Dinâmica de Catálogo:** O servidor notifica `notifications/tools/list_changed` apenas às sessões ativas conectadas quando novas ferramentas são carregadas.
4. **Cancelamento em Voo:** Uma notificação `notifications/cancelled` referencia um `requestId` mantido na tabela de execuções ativas da sessão.
5. **Chamadas Reversas (*Server-to-Client*):** Requisições como `sampling/createMessage` dependem de um canal de retorno associado ao turno ativo do Host.

> **Nota Arquitetural — Sessões *Stateful* em Clusters HTTP:** Em `stdio`, reter estado em memória custa zero (1 processo por sessão). Em clusters HTTP escalados horizontalmente (`Streamable HTTP`), sessões *stateful* requerem afinidade ou armazenamento externo via `Mcp-Session-Id` (ex.: Redis). Por isso, o `Streamable HTTP` também suporta **modo *stateless* por requisição** para `tools/call` puros sem assinaturas ou *sampling* — mesma pressão de escala em nuvem que motivou metadados por requisição (*stateless-first*) em evoluções recentes da especificação. Dominar o modelo completo *stateful*, porém, segue essencial para depurar IDEs e SDKs oficiais.

---

<a id="triade-host-client-server"></a>
## 3. A Tríade Arquitetural: MCP Host, MCP Client e MCP Server

### 3.1. Cardinalidades Formais: $1:N$ (Host–Client) e Isolamento Estrito $1:1$ (Client–Server)

Conforme ilustrado no lado direito do diagrama inicial desta sessão, a topologia MCP organiza-se em três participantes com cardinalidades invioláveis:

* **MCP Host $\leftrightarrow$ MCP Clients ($1:N$):** Um único processo **Host** orquestra o modelo de linguagem, mantém o histórico da conversa e expõe a interface ao usuário. Para conectar-se a $N$ servidores simultaneamente, o Host instancia **$N$ objetos MCP Client independentes**.
* **MCP Client $\leftrightarrow$ MCP Server ($1:1$):** Cada **MCP Client** estabelece **uma sessão isolada dedicada exclusivamente a um único MCP Server**. Um Client nunca multiplexa tráfego para múltiplos servidores.

Esse isolamento estrito $1:1$ impõe quatro garantias arquiteturais indispensáveis em produção:

1. **Contenção do Raio de Explosão (*Blast Radius*):** Uma falha fatal (`SIGSEGV`), *deadlock* ou corrupção de `stdout` no servidor do Sentry derruba apenas a sessão do Client pareado a ele, preservando intactas as conexões com PostgreSQL e GitHub.
2. **Segregação de Fronteiras de Confiança (*Trust Boundaries*):** O servidor A (ex.: integração SaaS de terceiros) jamais tem acesso a tokens, cabeçalhos, `roots` ou respostas que trafegam na sessão do servidor B (ex.: ledger financeiro interno).
3. **Negociação Independente de Versão:** Um mesmo Host pode conversar com um servidor antigo em `2024-11-05` e outro moderno em `2025-11-25` simultaneamente, sem nivelar todas as integrações pela menor capacidade comum.
4. **Isolamento de *Backpressure* e Latência:** Uma consulta pesada em um servidor analítico não bloqueia o enquadramento de quadros (*head-of-line blocking*) de ferramentas locais rápidas.

### 3.2. Matriz de Responsabilidades e Fronteiras de Segurança

| Dimensão | **MCP Host** | **MCP Client** | **MCP Server** |
| :--- | :--- | :--- | :--- |
| **Responsabilidade Central** | Orquestrar o LLM, gerenciar contexto global, UI e políticas HITL | Conduzir uma sessão JSON-RPC $1:1$, *timeouts* e transporte | Encapsular um domínio externo expondo `Tools`, `Resources` e `Prompts` |
| **Visibilidade de Contexto** | **Global:** Prompt de sistema, histórico completo do usuário e todos os catálogos MCP | **Isolada:** Apenas o canal JSON-RPC do servidor único pareado | **Mínima:** Somente os parâmetros da chamada atual e `roots` autorizados. **Nunca** enxerga o chat completo nem servidores irmãos |
| **Segurança e Consentimento** | Exibe prompts de aprovação humana (*Human-in-the-Loop*) para mutações e impõe limites de custo em `sampling` | Valida esquemas de quadro, injeta credenciais de transporte (`Authorization`) e despacha cancelamentos | Valida inputs (Zod/JSON Schema), impõe RBAC/escopos OAuth sobre o backend alvo e previne SQLi/SSRF/Path Traversal |
| **Resolução de Nomes** | Aplica prefixos (*namespacing*, ex.: `jira__create_issue`) ao compor a lista para o LLM | Encaminha exatamente o nome original esperado pelo seu servidor | Expõe nomes simples de domínio sem acoplamento a outros servidores |

Esta matriz estabelece um modelo de **desconfiança mútua (*Zero Trust*)**: o **Host** protege o usuário e seu orçamento de inferência contra servidores potencialmente comprometidos (exigindo aprovação humana antes de executar ferramentas destrutivas ou solicitações de `sampling`), enquanto o **Server** protege os dados corporativos contra alucinações ou *Indirect Prompt Injection* originados no LLM (validando tipos, limitando escopos OAuth e bloqueando acesso fora dos diretórios autorizados).

### 3.3. Topologias Reais: Cursor, Claude Desktop e *Custom Web App*

* **Cursor / Windsurf (IDE Local Híbrida):** O processo da IDE atua como **MCP Host**, instanciando em paralelo Clients `stdio` para processos locais (`@playwright/mcp`, Git) e Clients `Streamable HTTP` para gateways internos da empresa. O Host unifica os catálogos retornados por `tools/list` dentro do ciclo ReAct do editor.
* **Claude Desktop (*Desktop Sandboxed Host*):** Atua como **MCP Host** focado em segurança local, definindo `roots` autorizados no sistema de arquivos e solicitando confirmação explícita do usuário em caixa modal antes de autorizar chamadas mutáveis.
* **Custom Web App / Back-End SaaS (Host Distribuído — Conexão com a Sessão 2.6):** Em uma aplicação web própria (React + API Node.js/TypeScript), **a camada de orquestração no back-end assume o papel de MCP Host**. Em cenários *multi-tenant*, jamais se deve compartilhar uma instância global única de `MCP Client` com credenciais privilegiadas entre usuários distintos: o Host back-end deve isolar sessões ou propagar tokens OAuth *On-Behalf-Of* por usuário autenticado, transmitir pedidos de aprovação HITL para o front-end via SSE (conforme construído na Sessão 2.6) e impor cotas rigorosas sobre qualquer chamada de `sampling`.

---

<a id="ciclo-de-vida-capability-negotiation"></a>
## 4. Ciclo de Vida do Protocolo: Initialize, Capability Negotiation e Terminação

### 4.1. A Máquina de Estados Finita (FSM) e seus Invariantes

A especificação formal de ciclo de vida (*MCP Lifecycle*) define três fases determinísticas para cada conexão $1:1$: **Initialization** $\to$ **Operation** $\to$ **Shutdown**. Para garantir previsibilidade entre implementações heterogêneas, três invariantes são obrigatórios:

1. **Obrigatoriedade de Abertura:** A fase de inicialização **deve** ser a primeira interação da sessão; o pedido `initialize` **não pode** ser encapsulado dentro de um *batch* JSON-RPC.
2. **Barreira Pré-Handshake:** Enquanto o handshake não concluir, o Client **não pode** enviar requisições operacionais (`tools/list`, `tools/call`, `resources/read`, `prompts/get`). O Server **não pode** enviar requisições de negócio antes de receber a notificação `notifications/initialized` (permitindo apenas diagnósticos básicos como `ping` e logs).
3. **Negociação de Versão (*Version Negotiation*):** O Client propõe sua maior versão suportada em `params.protocolVersion` (formato `YYYY-MM-DD`). Se o Server suportá-la, ecoa a mesma string; caso contrário, responde com a versão mais recente que suporta. Se o Client não suportar a versão devolvida pelo Server, **deve encerrar a conexão imediatamente**.

### 4.2. Payloads Reais de Handshake no Fio (*Initialize Flow*)

A sequência abaixo reproduz os três quadros exatos que inauguram uma sessão compatível com a especificação `2025-03-26` (modelo *stateful* padrão dos SDKs e IDEs):

**Passo 1 — Client $\to$ Server (`initialize` Request):**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "capabilities": { "roots": { "listChanged": true }, "sampling": {}, "elicitation": {} },
    "clientInfo": { "name": "enterprise-orchestrator-host", "title": "Enterprise AI Orchestrator", "version": "2.4.0" }
  }
}
```

**Passo 2 — Server $\to$ Client (`InitializeResult` Response):**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-03-26",
    "capabilities": {
      "logging": {},
      "completions": {},
      "prompts": { "listChanged": true },
      "resources": { "subscribe": true, "listChanged": true },
      "tools": { "listChanged": true }
    },
    "serverInfo": { "name": "billing-ledger-mcp", "title": "Billing & Ledger MCP Server", "version": "1.2.0" },
    "instructions": "Use para consultas financeiras auditadas. Valores retornam em centavos inteiros."
  }
}
```

Cada chave em `capabilities` atua como **trava de contrato**: `"tools": { "listChanged": true }` indica suporte a ferramentas e eventos de mudança dinâmica; omitir `"sampling"` no Client proíbe `sampling/createMessage` pelo Server; e `instructions` injeta diretrizes operacionais no *system prompt* do Host.

**Passo 3 — Client $\to$ Server (`notifications/initialized`):**

```json
{ "jsonrpc": "2.0", "method": "notifications/initialized" }
```

Somente após o Server processar essa notificação unidirecional (sem `id`) a FSM transita para `OPERATIONAL`. Omitir `notifications/initialized` em clientes artesanais faz com que servidores baseados no SDK oficial rejeitem ou travem qualquer `tools/call` subsequente.

### 4.3. Operação, *Timeouts* e Cancelamento Cooperativo (`notifications/cancelled`)

Na fase **Operation**, ambos os pares interagem respeitando estritamente as capacidades acordadas. Para evitar conexões presas ou desperdício de recursos quando o usuário aborta uma ação:

* **Liveness (`ping`):** Qualquer ponta pode enviar `{"jsonrpc": "2.0", "id": 99, "method": "ping"}` e exigir resposta `{}` em curto prazo.
* **Cancelamento Assíncrono (`notifications/cancelled`):** Ao atingir um *timeout* (ex.: `30.000 ms`) ou cancelamento manual na UI, o Client emite uma notificação com o `requestId` alvo:

```json
{ "jsonrpc": "2.0", "method": "notifications/cancelled", "params": { "requestId": 42, "reason": "Timeout de 30000 ms no Host." } }
```

Regras críticas contra condições de corrida (*race conditions*): (1) o cancelamento é *best-effort* — se o Server interromper o trabalho antes de responder, **não deve** enviar resposta para `id: 42`, mas caso a resposta já estivesse em trânsito no *buffer*, o **Client deve descartá-la silenciosamente**; (2) um Client **nunca deve** enviar `notifications/cancelled` referenciando a requisição `initialize`.

### 4.4. Encerramento Gracioso (*Graceful Shutdown*) por Transporte

Ao contrário do LSP (que usa mensagens JSON-RPC `shutdown` + `exit`), o MCP trata o desligamento **na camada de transporte**:

* **Em `stdio`:** O Client fecha o canal `stdin` do subprocesso. Ao receber **EOF**, o Server deve concluir limpezas pendentes (fechar *pools* de banco) e sair com código `0`. Se o processo não encerrar dentro de uma janela de graça (ex.: `2–5s`), o Client escalona para `SIGTERM` e `SIGKILL` (ou término da árvore de processos no Windows) evitando processos zumbis.
* **Em `Streamable HTTP`:** O Client fecha os *streams* SSE abertos e, em sessões *stateful*, envia `HTTP DELETE` ao endpoint MCP com o cabeçalho `Mcp-Session-Id` para liberar memória imediatamente no servidor remoto.

---

<a id="anatomia-mensagens-json-rpc"></a>
## 5. Anatomia de Mensagens JSON-RPC 2.0: Requests, Responses, Notifications e Erros

### 5.1. Os Quatro Esquemas Formais no Fio

Toda mensagem MCP trafega em **UTF-8** respeitando estritamente o padrão JSON-RPC 2.0, com uma regra reforçada pela especificação MCP: **em `Request`, o campo `id` (`string | number`) jamais pode ser `null`** (reservado exclusivamente a respostas de erro em que o `id` original não pôde ser lido).

1. **Request (exige `id` não-nulo e exatamente 1 `Response`):**

```json
{
  "jsonrpc": "2.0",
  "id": "req-0042",
  "method": "tools/call",
  "params": { "name": "query_customer_invoices", "arguments": { "customerId": "cus_9812", "limit": 5 } }
}
```

2. **Response de Sucesso (`result` e `error` são mutuamente exclusivos):**

```json
{
  "jsonrpc": "2.0",
  "id": "req-0042",
  "result": {
    "content": [{ "type": "text", "text": "{\"customerId\":\"cus_9812\",\"openInvoices\":0}" }],
    "isError": false
  }
}
```

3. **Response de Erro de Protocolo (`error` presente, `result` ausente):**

```json
{
  "jsonrpc": "2.0",
  "id": "req-0042",
  "error": { "code": -32602, "message": "Invalid params", "data": { "field": "limit", "reason": "Expected integer <= 100" } }
}
```

4. **Notification (sem `id` — nunca produz resposta):**

```json
{ "jsonrpc": "2.0", "method": "notifications/tools/list_changed" }
```

### 5.2. Códigos de Erro JSON-RPC 2.0 vs. Erro Recuperável de Tool (`isError: true`)

| Código | Nome Oficial | Valor de `id` | Diagnóstico Operacional no MCP |
| :--- | :--- | :--- | :--- |
| **`-32700`** | **Parse error** | `id: null` | JSON inválido no *stream*. Em `stdio`, ocorre quase sempre quando `console.log()` / `print()` escreve texto não-JSON em `stdout` em vez de `stderr` |
| **`-32600`** | **Invalid Request** | `id` ou `null` | Violação estrutural (ausência de `"jsonrpc": "2.0"`, `id: null` em Request, método chamado antes do `initialized` ou `initialize` em *batch*) |
| **`-32601`** | **Method not found** | `id` original | Método inexistente ou pertencente a uma capacidade não negociada no `InitializeResult` |
| **`-32602`** | **Invalid params** | `id` original | Contrato de parâmetros inválido na camada de protocolo ou nome de ferramenta desconhecido |
| **`-32603`** | **Internal error** | `id` original | Falha interna inesperada no motor JSON-RPC do servidor ou cliente |
| **`-32000` a `-32099`** | **Server error (Reservado)** | `id` original | Faixa reservada a erros específicos de transporte/implementação (ex.: `-32001` *Request Timeout* ou `-32002` *Resource not found*) |

**Regra de Ouro — Protocolo (`error`) vs. Domínio (`result.isError: true`):**  
Quando uma chamada `tools/call` é sintaticamente válida, mas o sistema de negócio falha (ex.: `"Fatura inv_999 não encontrada"` ou `"Saldo insuficiente"`), o servidor **não deve** responder com JSON-RPC `error: -32603`. Ele deve retornar `result` com `"isError": true` e texto explicativo em `content[]`. Isso devolve o diagnóstico ao contexto do LLM para que o modelo se autocorrija no próximo turno, em vez de tratar uma regra de negócio como queda de transporte.

### 5.3. Requisições Iniciadas pelo Servidor (*Server-Initiated*)

No MCP, *Client* e *Server* designam papéis lógicos da sessão, não quem inicia conexões RPC. Um **MCP Server** pode enviar `Request` com seu próprio `id` para o **MCP Client** — por exemplo, consultando os diretórios de trabalho permitidos pelo usuário (`roots/list`) ou solicitando inferência (`sampling/createMessage`) quando tais capacidades foram negociadas:

```json
{ "jsonrpc": "2.0", "id": "srv-req-7", "method": "roots/list" }
```

### 5.4. Laboratório Prático: Inspetor de Frames JSON-RPC 2.0 e FSM em TypeScript

O código abaixo implementa um **Inspetor de Quadros no Fio** em TypeScript puro que valida enquadramento NDJSON (`-32700`), regras de schema (`-32600`), transições da FSM (`UNINITIALIZED` $\to$ `INITIALIZING` $\to$ `OPERATIONAL`), correlação de `id`, distinção entre erro de protocolo vs. `isError: true` e descarte de respostas tardias após `notifications/cancelled`.

```typescript
// src/mcp-wire-inspector.ts — Parser de Frames JSON-RPC 2.0 e Validador FSM MCP
type JsonRpcId = string | number;
type SessionState = "UNINITIALIZED" | "INITIALIZING" | "OPERATIONAL" | "CLOSED";
interface JsonRpcResponse {
  jsonrpc: "2.0";
  id: JsonRpcId | null;
  result?: Record<string, unknown>;
  error?: { code: number; message: string; data?: unknown };
}

export class McpWireInspector {
  private state: SessionState = "UNINITIALIZED";
  private negotiatedVersion: string | null = null;
  private pending = new Map<JsonRpcId, { method: string; sentAt: number; cancelled: boolean }>();
  private logs: string[] = [];

  public getState(): SessionState { return this.state; }

  public inspectLine(dir: "C->S" | "S->C", rawLine: string): JsonRpcResponse | null {
    const trimmed = rawLine.trim();
    if (!trimmed) return null;

    let msg: Record<string, unknown>;
    try {
      msg = JSON.parse(trimmed) as Record<string, unknown>;
    } catch {
      this.logs.push(`[${dir}] ERRO -32700 (Parse error): Linha não-JSON no stream -> "${trimmed}"`);
      return { jsonrpc: "2.0", id: null, error: { code: -32700, message: "Parse error: invalid JSON frame" } };
    }

    if (msg.jsonrpc !== "2.0") {
      const safeId = typeof msg.id === "string" || typeof msg.id === "number" ? msg.id : null;
      this.logs.push(`[${dir}] ERRO -32600: Campo jsonrpc !== "2.0".`);
      return { jsonrpc: "2.0", id: safeId, error: { code: -32600, message: "Invalid Request: bad jsonrpc" } };
    }

    const hasMethod = typeof msg.method === "string";
    const hasId = Object.prototype.hasOwnProperty.call(msg, "id");

    if (hasMethod && hasId) { // Request: exige id string/number não-nulo
      if (msg.id === null || (typeof msg.id !== "string" && typeof msg.id !== "number")) {
        this.logs.push(`[${dir}] ERRO -32600: Request MCP proíbe id null.`);
        return { jsonrpc: "2.0", id: null, error: { code: -32600, message: "Invalid Request: id cannot be null" } };
      }
      return this.onRequest(dir, msg.id, String(msg.method));
    }
    if (hasMethod && !hasId) { // Notification: sem id
      this.onNotification(dir, String(msg.method), (msg.params as Record<string, unknown>) ?? {});
      return null;
    }
    if (!hasMethod && hasId) { // Response: result XOR error
      this.onResponse(dir, msg as unknown as JsonRpcResponse);
      return null;
    }
    return { jsonrpc: "2.0", id: null, error: { code: -32600, message: "Invalid Request: unknown frame" } };
  }

  private onRequest(dir: "C->S" | "S->C", id: JsonRpcId, method: string): JsonRpcResponse | null {
    if (method === "initialize") {
      if (this.state !== "UNINITIALIZED") {
        return { jsonrpc: "2.0", id, error: { code: -32600, message: "Invalid Request: already initialized" } };
      }
      this.state = "INITIALIZING";
    } else if (method !== "ping" && this.state !== "OPERATIONAL") {
      this.logs.push(`[${dir}] VIOLAÇÃO FSM: '${method}' (id=${id}) bloqueado no estado ${this.state}.`);
      return { jsonrpc: "2.0", id, error: { code: -32600, message: `Server not initialized: '${method}' blocked in ${this.state}` } };
    }
    this.pending.set(id, { method, sentAt: Date.now(), cancelled: false });
    this.logs.push(`[${dir}] REQUEST id=${id} method=${method} (state=${this.state})`);
    return null;
  }

  private onNotification(dir: "C->S" | "S->C", method: string, params: Record<string, unknown>): void {
    if (method === "notifications/initialized" && this.state === "INITIALIZING" && this.negotiatedVersion) {
      this.state = "OPERATIONAL";
      this.logs.push(`[${dir}] NOTIFICATION notifications/initialized -> OPERATIONAL (${this.negotiatedVersion})`);
      return;
    }
    if (method === "notifications/cancelled") {
      const reqId = params.requestId as JsonRpcId | undefined;
      const call = reqId !== undefined ? this.pending.get(reqId) : undefined;
      if (call?.method === "initialize") this.logs.push(`[${dir}] VIOLAÇÃO SPEC: Proibido cancelar 'initialize'!`);
      else if (call) {
        call.cancelled = true;
        this.logs.push(`[${dir}] CANCELADO requestId=${reqId} motivo="${String(params.reason ?? "")}"`);
      }
      return;
    }
    this.logs.push(`[${dir}] NOTIFICATION method=${method}`);
  }

  private onResponse(dir: "C->S" | "S->C", res: JsonRpcResponse): void {
    const hasRes = Object.prototype.hasOwnProperty.call(res, "result");
    const hasErr = Object.prototype.hasOwnProperty.call(res, "error");
    if (hasRes === hasErr || res.id === null) {
      this.logs.push(`[${dir}] RESPONSE inválida ou sem correlação (id=${res.id}).`);
      return;
    }
    const call = this.pending.get(res.id);
    if (!call) return;
    this.pending.delete(res.id);
    const ms = Date.now() - call.sentAt;
    if (call.cancelled) this.logs.push(`[${dir}] RESPONSE TARDIO DESCARTADO id=${res.id} (já cancelado, ${ms}ms).`);
    else if (call.method === "initialize" && res.result) {
      this.negotiatedVersion = String(res.result.protocolVersion ?? "unknown");
      this.logs.push(`[${dir}] RESPONSE id=${res.id} InitializeResult OK (${this.negotiatedVersion})`);
    } else if (res.error) this.logs.push(`[${dir}] ERROR id=${res.id} (${call.method}) code=${res.error.code}: ${res.error.message}`);
    else this.logs.push(`[${dir}] RESPONSE id=${res.id} (${call.method}) OK em ${ms}ms [isError=${Boolean(res.result?.isError)}]`);
  }

  public report(): string[] { return [...this.logs]; }
}

// --- Simulação de Trace NDJSON no Fio ---
const inspector = new McpWireInspector();
const wireTrace: Array<["C->S" | "S->C", string]> = [
  ["C->S", '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{"roots":{"listChanged":true}}}}'],
  ["C->S", '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'], // Violação: antes de initialized!
  ["S->C", '{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2025-03-26","capabilities":{"tools":{"listChanged":true}},"serverInfo":{"name":"ledger-mcp","version":"1.2.0"}}}'],
  ["C->S", '{"jsonrpc":"2.0","method":"notifications/initialized"}'],
  ["S->C", "[DEBUG] Connected to PostgreSQL pool on localhost:5432"], // Poluição de stdout!
  ["C->S", '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_invoice","arguments":{"invoiceId":"inv_999"}}}'],
  ["S->C", '{"jsonrpc":"2.0","id":3,"result":{"isError":true,"content":[{"type":"text","text":"Fatura inv_999 não encontrada."}]}}'],
  ["C->S", '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"export_ledger","arguments":{"year":2025}}}'],
  ["C->S", '{"jsonrpc":"2.0","method":"notifications/cancelled","params":{"requestId":4,"reason":"Abortado pelo usuário"}}'],
  ["S->C", '{"jsonrpc":"2.0","id":4,"result":{"content":[{"type":"text","text":"CSV 120k linhas"}]}}'],
];
for (const [dir, frame] of wireTrace) {
  const autoError = inspector.inspectLine(dir, frame);
  if (autoError) console.log("AUTO-RETORNO:", JSON.stringify(autoError));
}
console.log("\n=== TRACE DE INSPEÇÃO MCP ===");
inspector.report().forEach((line) => console.log(line));
console.log("Estado final:", inspector.getState());
```

Saída gerada pela inspeção do *stream*:

```text
AUTO-RETORNO: {"jsonrpc":"2.0","id":2,"error":{"code":-32600,"message":"Server not initialized: 'tools/list' blocked in INITIALIZING"}}
AUTO-RETORNO: {"jsonrpc":"2.0","id":null,"error":{"code":-32700,"message":"Parse error: invalid JSON frame"}}

=== TRACE DE INSPEÇÃO MCP ===
[C->S] REQUEST id=1 method=initialize (state=INITIALIZING)
[C->S] VIOLAÇÃO FSM: 'tools/list' (id=2) bloqueado no estado INITIALIZING.
[S->C] RESPONSE id=1 InitializeResult OK (2025-03-26)
[C->S] NOTIFICATION notifications/initialized -> OPERATIONAL (2025-03-26)
[S->C] ERRO -32700 (Parse error): Linha não-JSON no stream -> "[DEBUG] Connected to PostgreSQL pool on localhost:5432"
[C->S] REQUEST id=3 method=tools/call (state=OPERATIONAL)
[S->C] RESPONSE id=3 (tools/call) OK em 0ms [isError=true]
[C->S] REQUEST id=4 method=tools/call (state=OPERATIONAL)
[C->S] CANCELADO requestId=4 motivo="Abortado pelo usuário"
[S->C] RESPONSE TARDIO DESCARTADO id=4 (já cancelado, 0ms).
Estado final: OPERATIONAL
```

---

## Resumo Arquitetural e Ponte para a Sessão 3.2

1. **Economia ($N \times M \to N + M$):** Padronizar integrações reduz o TCO de manutenção contra *breaking changes* de multiplicativo para linear e elimina *schema drift*.
2. **Desacoplamento JSON-RPC 2.0:** A separação Protocolo/Transporte permite alternar `stdio` e `Streamable HTTP` com bidirecionalidade simétrica, JSON Schema nativo e sessões *stateful*.
3. **Tríade Host–Client–Server:** O isolamento $1:1$ Client–Server contém falhas, impõe *Zero Trust* entre servidores irmãos e separa orquestração (Host), sessão (Client) e execução (Server).
4. **Ciclo de Vida FSM:** O fluxo exige `initialize` $\to$ `InitializeResult` $\to$ `notifications/initialized` antes da operação, prevê `notifications/cancelled` e delega o *shutdown* ao transporte.
5. **Quadros e Erros:** Distingue *Requests* (`id` não-nulo), *Responses* (`result` ou `error`), *Notifications* (sem `id`), falhas RPC (`-32700` a `-32603`) e erros recuperáveis (`result.isError: true`).

**Ponte para a Sessão 3.2:** Dominados o barramento e a máquina de estados, a **Sessão 3.2** abrirá o tráfego da fase `OPERATIONAL`: dissecaremos as primitivas do servidor (**Resources**, **Prompts**, **Tools**), as primitivas reversas do cliente (**Sampling**, **Roots**) e os transportes **`stdio`** e **`Streamable HTTP`**.

### Documentações e Referências Oficiais
* [MCP Official Specification – Core Architecture](https://modelcontextprotocol.io/docs/concepts/architecture) — *Protocol Layer, Participants and Transport*
* [MCP Specification – Lifecycle & JSON-RPC Messages](https://modelcontextprotocol.io/specification/latest/basic/lifecycle) — *Initialization, Operation and Shutdown*
* [Model Context Protocol – Introduction](https://modelcontextprotocol.io/introduction) — *Why MCP and Core Motivation*
