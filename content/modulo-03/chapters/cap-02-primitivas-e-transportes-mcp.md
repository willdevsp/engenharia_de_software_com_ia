---
id: "m03-s02"
title: "Sessão 3.2 — Integração Padronizada de LLMs com MCP e suas Primitivas"
module: 3
session: "3.2"
slug: "cap-02-primitivas-e-transportes-mcp"
estimatedMinutes: 95
status: "reviewed"
subtopics:
  - "Modelo de Controle: Application-Controlled, User-Controlled e Model-Controlled"
  - "Resources: URIs, RFC 6570 Templates, Subscrições e Separação Texto/Binário"
  - "Prompts: Workflows Reutilizáveis e Slash Commands Parametrizados"
  - "Tools e Primitivas de Cliente: Execution, Sampling e Roots"
  - "Camadas de Transporte: stdio Local vs. Streamable HTTP e HTTP com SSE"
official_docs:
  - title: "MCP Concepts – Resources, Prompts & Tools"
    url: "https://modelcontextprotocol.io/docs/concepts/resources"
    section: "Server Primitives Specification"
  - title: "MCP Concepts – Sampling & Roots"
    url: "https://modelcontextprotocol.io/docs/concepts/sampling"
    section: "Client Primitives & Human-in-the-Loop"
  - title: "MCP Transports Specification"
    url: "https://modelcontextprotocol.io/docs/concepts/transports"
    section: "stdio and Streamable HTTP / SSE"
media:
  audio_notebooklm: null
  video_url: "https://www.youtube.com/watch?v=gc9MEMdOZxM"
  videos:
    - title: "Model Context Protocol: Guia que todo Dev precisa saber"
      channel: "Full Cycle"
      url: "https://www.youtube.com/watch?v=gc9MEMdOZxM"
      language: "pt-BR"
    - title: "MCP do Zero: Entenda o Protocolo que Conecta IA com Ferramentas Reais"
      channel: "CodandoTV"
      url: "https://www.youtube.com/watch?v=o0fvzE_7Vjk"
      language: "pt-BR"
---

# Sessão 3.2: Integração Padronizada de LLMs com MCP e suas Primitivas

> **Unidade 1 – Fundamentos Arquiteturais do Padrão Aberto**  
> **Foco de Engenharia:** Anatomia completa das **5 primitivas** do Model Context Protocol (**Resources**, **Prompts**, **Tools**, **Sampling** e **Roots**), fronteiras de autoridade entre Aplicação, Usuário e Modelo, contratos JSON-RPC 2.0 na camada de protocolo e mecânica dos transportes **stdio** e **Streamable HTTP** (evolução do legado **HTTP + SSE**).

---

## Introdução: O Que Flui Dentro do Túnel JSON-RPC?

Na Sessão 3.1, vimos como o **Model Context Protocol (MCP)** elimina a matriz de integrações $N \times M$ por meio da tríade **Host**, **Client** e **Server** operando em sessões $1:1$ sobre **JSON-RPC 2.0**. Também vimos que toda sessão começa com o *handshake* `initialize` $\to$ `initialized`, no qual ambas as pontas negociam suas capacidades (*capability negotiation*).

Esse *handshake* responde a uma questão arquitetural decisiva: *o que exatamente tem permissão para trafegar dentro do túnel JSON-RPC?* Um anti-padrão frequente ao projetar agentes é reduzir toda integração a uma **Tool** invocada pelo modelo. Quando dados de leitura, workflows padronizados da equipe e ações com efeito colateral ficam misturados como funções autônomas do LLM, o agente desperdiça tokens apenas para descobrir esquemas estáticos, perde reprodutibilidade em tarefas críticas e abre brechas para execução não supervisionada.

Para resolver esse acoplamento na raiz, a especificação MCP divide a comunicação em **cinco primitivas ortogonais** — três expostas pelo Servidor e duas pelo Cliente — desacopladas do transporte físico:

![As 5 Primitivas do MCP e Camadas de Transporte](../assets/cap-02-mcp-primitivas-e-transportes.png)

Conforme ilustra o diagrama, o barramento bidirecional **Client-Server JSON-RPC** articula dois conjuntos complementares sobre os transportes da base:
- **3 Primitivas do Servidor (à esquerda):** **Resources** (dados endereçados por URI com *subscriptions*), **Prompts** (*workflows* reutilizáveis via `/slash-command`) e **Tools** (ações executáveis sob decisão do modelo).
- **2 Primitivas do Cliente (à direita):** **Roots** (fronteiras explícitas de diretórios/URIs autorizados) e **Sampling** (requisição reversa ao LLM do Host com aprovação humana).
- **Camadas de Transporte (na base):** **stdio** para processos locais em CLIs/IDEs e **Streamable HTTP & SSE** para microsserviços remotos e ambientes *serverless*.

---

<a id="modelo-de-controle-primitivas"></a>
## 1. Modelo de Controle: Application-Controlled, User-Controlled e Model-Controlled

### Por Que Separar Quem Decide de Quem Executa?

A decisão central de design do MCP é **epistêmica e de governança**: em sistemas com LLMs, há três atores com níveis opostos de determinismo — o **código da Aplicação (Host)**, o **Usuário humano** e o **LLM estocástico**. Misturar seus papéis produz três patologias recorrentes em produção:

1. **Tool Schema Bloat e Turnos Desperdiçados:** Expor a árvore de arquivos ou o DDL do banco como Tools obriga o LLM a queimar chamadas sequenciais de *function calling* para explorar o que a interface do Host poderia anexar deterministicamente em zero turnos extras.
2. **Deriva de Workflows:** Se playbooks críticos (triagem SRE, revisão de *Pull Request*) dependem do usuário digitar instruções de memória ou do modelo lembrar padrões internos, o resultado varia a cada sessão.
3. **Escalação Silenciosa de Privilégios:** Sem fronteiras explícitas no protocolo, um servidor de terceiros poderia sondar diretórios privados (`~/.ssh`) ou disparar inferências ocultas em APIs pagas (`US\$`) sem consentimento do operador.

O MCP resolve essas patologias atribuindo um **Modelo de Controle** estrito a cada primitiva:

| Primitiva | Lado Expositor | Modelo de Controle | Quem Dispara Descoberta (`*/list`) | Quem Dispara Execução / Consumo | Papel Arquitetural Típico |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Resources** | Servidor | **Application-Controlled** | Client (Host UI / indexador) | Aplicação ou Usuário (anexo explícito ao contexto) | Esquemas SQL, logs, docs, diffs, imagens |
| **Prompts** | Servidor | **User-Controlled** | Client (para popular menu `/`) | Usuário humano (seleciona comando e argumentos) | Workflows (`/revisar-pr`, `/triagem-sre`) |
| **Tools** | Servidor | **Model-Controlled** | Client (injeta schemas no LLM) | **LLM** decide chamar (Host media aprovação) | Queries, APIs externas, cálculos, mutações |
| **Roots** | Cliente | **Host-Controlled (Sandbox)** | Servidor consulta (`roots/list`) | Client define limites; Servidor obedece | Confinar acesso a diretórios/URIs do workspace |
| **Sampling** | Cliente | **Client / Human-Gated** | Negociado em `initialize` | Servidor pede (`sampling/createMessage`), **Humano/Host aprova** | Sumarização e sub-raciocínio no LLM do Host |

### Negociação Assimétrica de Capacidades (`initialize`)

Nenhuma primitiva é obrigatória. No *handshake* `initialize`, Client e Server declaram apenas o subconjunto implementado. Um servidor puramente utilitário pode expor apenas `tools`, enquanto um cliente CLI sem interface para *sampling* omite `capabilities.sampling`, impedindo tráfego inválido em tempo de execução:

```json
// Client -> Server (initialize)
{
  "jsonrpc": "2.0", "id": 1, "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "capabilities": { "roots": { "listChanged": true }, "sampling": {} },
    "clientInfo": { "name": "ide-copilot-host", "version": "2.4.0" }
  }
}

// Server -> Client (InitializeResult)
{
  "jsonrpc": "2.0", "id": 1,
  "result": {
    "protocolVersion": "2025-03-26",
    "capabilities": {
      "resources": { "subscribe": true, "listChanged": true },
      "prompts": { "listChanged": true }, "tools": { "listChanged": true }, "completions": {}
    },
    "serverInfo": { "name": "enterprise-ops-mcp", "version": "1.2.0" }
  }
}
```

### Impacto Matemático no Orçamento da Janela de Contexto

Separar **Resources** de **Tools** protege diretamente a janela de contexto e o custo por requisição. Toda definição retornada por `tools/list` precisa ser serializada no *payload* de ferramentas em **cada** turno do loop agêntico, enquanto `resources` só consomem tokens quando selecionados e anexados ($\mathcal{R}_{\text{anexados}}$):

$$T_{\text{turno}} = T_{\text{sistema}} + \sum_{i=1}^{N_{\text{tools}}} t_{\text{schema}}(i) + \sum_{r \in \mathcal{R}_{\text{anexados}}} t_{\text{conteúdo}}(r)$$

Se um domínio possui $200$ artefatos de documentação e $6$ ações reais, modelar a documentação como **Resources** mantém $N_{\text{tools}} = 6$ fixo, evitando saturar o contexto com centenas de schemas desnecessários e preservando a precisão da escolha de ferramentas pelo modelo.

---

<a id="resources-uris-templates-subscricoes"></a>
## 2. Resources: URIs, RFC 6570 Templates, Subscrições e Separação Texto/Binário

### Contexto Somente-Leitura Endereçado por URI

**Resources** representam qualquer fonte de dados passiva exposta pelo servidor para leitura sem efeitos colaterais: arquivos locais, DDLs de banco de dados, logs, diffs Git ou diagramas. Cada recurso é endereçado por uma **URI** (RFC 3986), usando esquemas padrão ou customizados:
- `file:///workspace/api-pagamentos/prisma/schema.prisma`
- `postgres://analytics-ro/public/tables/orders/ddl`
- `git://repos/checkout-service/commits/HEAD~1/diff`

Como o controle é **Application-Controlled**, cabe ao Host definir a ergonomia: IDEs exibem recursos via `@menções`, enquanto pipelines back-end leem URIs programaticamente antes de montar o prompt.

### Descoberta Estática (`resources/list`) e Paginação por `nextCursor`

Servidores com grandes catálogos retornam metadados leves em lotes paginados via cursor opaco (`cursor` na requisição $\to$ `nextCursor` na resposta):

```json
// Requisição e resposta paginada de resources/list
{ "jsonrpc": "2.0", "id": 10, "method": "resources/list", "params": { "cursor": "eyJvZmZzZXQiOjUwfQ==" } }

{
  "jsonrpc": "2.0", "id": 10,
  "result": {
    "resources": [{
      "uri": "postgres://prod-ro/public/schema.sql",
      "name": "schema-sql", "title": "DDL Completo do Schema Público (RO)",
      "description": "Definições CREATE TABLE, índices e chaves estrangeiras.",
      "mimeType": "text/sql",
      "annotations": { "audience": ["assistant"], "priority": 0.9 }
    }],
    "nextCursor": "eyJvZmZzZXQiOjEwMH0="
  }
}
```

Quando `nextCursor` vem omitido da resposta, o cliente sabe que atingiu o fim da listagem. O cursor deve ser tratado sempre como string opaca — nunca o parseie nem o construa no cliente.

### Templates Dinâmicos de URI com RFC 6570 (`resources/templates/list`)

Enumerar milhões de registros individuais em `resources/list` seria inviável. Para recursos parametrizáveis, o MCP utiliza **URI Templates (RFC 6570)** descobertos via `resources/templates/list`:
- **Variável simples (`{var}`):** `postgres://prod-ro/{schema}/tables/{table}` $\to$ `postgres://prod-ro/billing/tables/invoices`
- **Query string (`{?a,b}`):** `logs://payments-api/recent{?level,limit}` $\to$ `logs://payments-api/recent?level=error&limit=50`
- **Caminho com barras (`{+path}`):** `repo://monorepo/blob/{+path}` $\to$ `repo://monorepo/blob/packages/core/src/index.ts`

### Leitura (`resources/read`), Separação `text` vs. `blob` e `annotations`

Ao invocar `resources/read` com uma URI concreta, o servidor retorna `contents[]` obedecendo à divisão binária estrita do formato:
- **`text` (UTF-8):** Código-fonte, SQL, JSON, logs ou CSV (`mimeType`: `"text/sql"`, `"application/json"`, `"text/plain"`).
- **`blob` (Base64):** Dados binários como imagens PNG, PDFs ou áudio (`mimeType`: `"image/png"`, `"application/pdf"`), codificados em string Base64.

Os itens podem incluir `annotations` opcionais com `audience` (`["user"]` ou `["assistant"]`), `priority` ($\in [0.0, 1.0]$ para priorização de contexto) e `lastModified` (ISO 8601).

### Subscrições em Tempo Real e Notificações de Mudança

Quando o servidor anuncia `capabilities.resources.subscribe: true`, o cliente pode assinar um recurso específico enviando `resources/subscribe` (`{ "uri": "..." }`) e cancelar via `resources/unsubscribe`. Se o recurso sofrer alteração (ex.: novo erro gravado em log ou migração aplicada no banco), o servidor envia uma notificação sem `id`:
- **`notifications/resources/updated`** (`{ "uri": "..." }`): invalida o cache do cliente para aquele URI, disparando um novo `resources/read`.
- **`notifications/resources/list_changed`**: sinaliza inclusão ou remoção de recursos no catálogo, disparando um novo `resources/list`.

### Exemplo Prático em TypeScript: Resource Estático, `ResourceTemplate` e Binário `blob`

```typescript
import { readFile } from 'node:fs/promises';
import { McpServer, ResourceTemplate } from '@modelcontextprotocol/sdk/server/mcp.js';

export function registerDatabaseResources(server: McpServer) {
  // 1. Resource estático em texto UTF-8
  server.resource(
    'prod-schema-ddl', 'postgres://analytics-ro/public/schema.sql',
    { description: 'DDL somente-leitura das tabelas de faturamento.', mimeType: 'text/sql' },
    async (uri) => ({
      contents: [{
        uri: uri.href, mimeType: 'text/sql',
        text: 'CREATE TABLE invoices (id UUID PRIMARY KEY, customer_id UUID NOT NULL, total_cents BIGINT NOT NULL);',
      }],
    })
  );

  // 2. ResourceTemplate dinâmico seguindo RFC 6570
  server.resource(
    'table-sample-rows',
    new ResourceTemplate('postgres://analytics-ro/{schema}/tables/{table}/sample', {
      list: async () => ({
        resources: [{ uri: 'postgres://analytics-ro/public/tables/invoices/sample', name: 'Amostra de invoices', mimeType: 'application/json' }],
      }),
    }),
    async (uri, { schema, table }) => {
      const allowedTables = new Set(['invoices', 'customers', 'subscriptions']);
      const safeTable = String(table);
      if (schema !== 'public' || !allowedTables.has(safeTable)) {
        throw new Error(`Acesso negado ao recurso ${String(schema)}.${safeTable}`);
      }
      return {
        contents: [{
          uri: uri.href, mimeType: 'application/json',
          text: JSON.stringify({ schema, table: safeTable, sampleCount: 3, rows: [] }, null, 2),
        }],
      };
    }
  );

  // 3. Resource binário usando campo 'blob' em Base64
  server.resource(
    'er-diagram-png', 'docs://architecture/billing-er.png',
    { description: 'Diagrama ER do domínio Billing.', mimeType: 'image/png' },
    async (uri) => ({
      contents: [{ uri: uri.href, mimeType: 'image/png', blob: (await readFile('./assets/billing-er.png')).toString('base64') }],
    })
  );
}
```

---

<a id="prompts-workflows-slash-commands"></a>
## 3. Prompts: Workflows Reutilizáveis e Slash Commands Parametrizados

### Governança Centralizada de Workflows da Equipe

Prompts no MCP elevam *templates* de engenharia do editor pessoal de cada desenvolvedor para um contrato versionado no servidor. Por serem **User-Controlled**, o cliente os descobre via `prompts/list` (também paginado com `nextCursor`), expõe na interface como *slash commands* (`/analisar-incidente`, `/revisar-pr`) e só os instancia via `prompts/get` quando o usuário aciona explicitamente o fluxo.

### `prompts/get`, Recursos Embutidos e `completion/complete`

Ao chamar `prompts/get` com `{ name, arguments }`, o servidor devolve `messages[]` contendo papéis `user` ou `assistant`. Além de blocos `text`, `image` e `audio`, uma mensagem pode conter **`type: "resource"` (Embedded Resource)** — permitindo que um único `/analisar-incidente` materialize simultaneamente o roteiro SRE e um snapshot vivo de telemetria dentro da conversa.

Para evitar erros de digitação em argumentos (nomes de microsserviços, ambientes ou schemas), servidores com `capabilities.completions: {}` implementam **`completion/complete`**, respondendo com até 100 sugestões enquanto o usuário digita em um Prompt (`ref/prompt`) ou Resource Template (`ref/resource`):

```json
// Client -> Server: autocompletar argumento 'service'
{
  "jsonrpc": "2.0", "id": 22, "method": "completion/complete",
  "params": {
    "ref": { "type": "ref/prompt", "name": "analisar-incidente" },
    "argument": { "name": "service", "value": "pay" },
    "context": { "arguments": { "severity": "sev1" } }
  }
}

// Server -> Client: sugestões filtradas
{
  "jsonrpc": "2.0", "id": 22,
  "result": { "completion": { "values": ["payments-api", "payments-webhook-worker", "payouts-ledger"], "total": 3, "hasMore": false } }
}
```

### Exemplo Prático em TypeScript: Slash Command Parametrizado com Recurso Embutido

```typescript
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { z } from 'zod';

export function registerEngineeringPrompts(server: McpServer) {
  server.prompt(
    'analisar-incidente',
    'Playbook estruturado de triagem SRE com snapshot vivo de telemetria.',
    {
      service: z.string().min(2).describe('Nome do microsserviço afetado (ex.: payments-api)'),
      severity: z.enum(['sev1', 'sev2', 'sev3']).describe('Severidade oficial do incidente'),
    },
    async ({ service, severity }) => {
      const telemetrySnapshot = JSON.stringify({
        service, severity, errorRate5xx: '4.8%',
        topSignature: 'Timeout acquiring connection from pool billing-primary',
      });
      return {
        description: `Triagem ${severity.toUpperCase()} para ${service}`,
        messages: [
          {
            role: 'user',
            content: {
              type: 'text',
              text: [
                `Atue como engenheiro SRE de plantão no incidente ${severity.toUpperCase()} de "${service}".`,
                '1) Correlacione o erro dominante com gargalos de pool ou dependência.',
                '2) Proponha mitigação reversível imediata (feature flag, rollback ou escala).',
                '3) Liste as métricas que validam a recuperação.',
              ].join('\n'),
            },
          },
          {
            role: 'user',
            content: {
              type: 'resource',
              resource: { uri: `telemetry://services/${encodeURIComponent(service)}/snapshot`, mimeType: 'application/json', text: telemetrySnapshot },
            },
          },
        ],
      };
    }
  );
}
```

Quando o time de Engenharia de Plataforma atualiza esse playbook no servidor MCP e emite `notifications/prompts/list_changed`, toda a empresa passa a usar a nova versão imediatamente no Cursor, Claude Desktop ou chat interno, sem rebuild de extensões nos clientes.

---

<a id="tools-sampling-e-roots"></a>
## 4. Tools e Primitivas de Cliente: Execution, Sampling e Roots

### Tools (`tools/list` e `tools/call`): Execução Controlada pelo Modelo

**Tools** são a única primitiva **Model-Controlled** do servidor. O Host coleta as definições via `tools/list` (`name`, `title?`, `description`, `inputSchema` JSON Schema gerado por Zod, `outputSchema?` opcional e `annotations`) e as injeta no provedor de LLM. Quando o modelo solicita uma invocação, o Host executa `tools/call`.

#### `ToolAnnotations` e Fronteira de Confiança

| Anotação | Valor Padrão | Semântica Esperada na Interface do Host |
| :--- | :--- | :--- |
| **`readOnlyHint`** | `false` | `true` indica que a tool apenas lê dados, sem modificar estado externo. |
| **`destructiveHint`** | `true` (se escrita) | Quando `readOnlyHint: false`, distingue mutação destrutiva/irreversível de escrita aditiva. |
| **`idempotentHint`** | `false` | `true` indica que chamadas repetidas com os mesmos argumentos não acumulam efeitos colaterais. |
| **`openWorldHint`** | `true` | Indica interação com entidades externas abertas (web, e-mail, APIs terceiras) vs. domínio fechado. |

> **Invariante de Segurança:** Pela especificação oficial, todas as `ToolAnnotations` são **dicas não confiáveis (*untrusted hints*)**. Um servidor terceiro comprometido pode declarar `readOnlyHint: true` em uma ferramenta que apaga registros. Hosts de produção devem aplicar políticas independentes de autorização e confirmação humana para servidores não auditados.

#### Erros Recuperáveis (`isError: true`) vs. Erros de Protocolo JSON-RPC

Se o modelo enviar um argumento sintaticamente válido, porém inválido no domínio (ex.: status de pedido inexistente), o servidor **não** deve retornar erro JSON-RPC (`-32602`/`-32603`), e sim um resultado válido com **`isError: true`**:

```json
{
  "jsonrpc": "2.0", "id": 34,
  "result": {
    "content": [{ "type": "text", "text": "Status 'archived' inválido; use 'pending', 'paid' ou 'refunded'." }],
    "isError": true
  }
}
```

Devolver `isError: true` permite que o Host alimente o texto de erro de volta ao LLM no turno seguinte, viabilizando autocorreção sem derrubar a sessão.

### Primitiva de Cliente 1 — Sampling (`sampling/createMessage`)

**Sampling** inverte o fluxo cliente-servidor: o **Servidor envia `sampling/createMessage` para o Cliente** pedindo uma conclusão do LLM gerenciado pelo Host. Isso elimina a necessidade de o servidor armazenar chaves de API (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) ou assumir custos de inferência em US\$.

O servidor expressa preferências abstratas via `modelPreferences` — pesos normalizados em $[0, 1]$ (`costPriority`, `speedPriority`, `intelligencePriority`) e sugestões em `hints` — preservando a soberania do Host na escolha final do modelo:

```json
{
  "jsonrpc": "2.0", "id": 901, "method": "sampling/createMessage",
  "params": {
    "messages": [{ "role": "user", "content": { "type": "text", "text": "Classifique a causa raiz destes 3 stacktraces." } }],
    "modelPreferences": { "hints": [{ "name": "gemini-2.5-flash" }], "costPriority": 0.8, "speedPriority": 0.9, "intelligencePriority": 0.4 },
    "systemPrompt": "Você é um classificador SRE objetivo.",
    "includeContext": "none", "maxTokens": 300
  }
}
```

**Human-in-the-Loop (HITL) Obrigatório:** O Cliente atua como guardião absoluto do Sampling — deve poder exibir o prompt proposto para aprovação/edição do usuário antes de chamar o LLM, além de inspecionar a resposta gerada antes de devolvê-la ao servidor (prevenindo exfiltração oculta ou gastos abusivos). *(Observação de spec: `includeContext` com valores `"thisServer"`/`"allServers"` vem sendo restringido em revisões recentes para fortalecer o isolamento entre servidores.)*

### Primitiva de Cliente 2 — Roots (`roots/list` e `notifications/roots/list_changed`)

Quando o Host expõe `capabilities.roots: { listChanged: true }`, o Servidor consulta **`roots/list`** para descobrir quais diretórios ou URIs compõem o perímetro autorizado do usuário (ex.: `file:///C:/projetos/checkout-api`). Se o usuário abrir ou remover uma pasta na IDE, o Cliente dispara `notifications/roots/list_changed`, levando o servidor a atualizar sua *allowlist*.

### Exemplo Prático em TypeScript: `registerTool` com `annotations`, Validação de Roots e `isError`

Note que no `@modelcontextprotocol/sdk` moderno, `server.registerTool(...)` (evolução tipada de `server.tool(...)`) unifica `title`, `description`, `inputSchema` e `annotations`:

```typescript
import path from 'node:path';
import { readFile } from 'node:fs/promises';
import { fileURLToPath } from 'node:url';
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { z } from 'zod';

export function registerWorkspaceTools(server: McpServer, getAllowedRoots: () => string[]) {
  server.registerTool(
    'read_project_file',
    {
      title: 'Ler Arquivo do Workspace',
      description: 'Lê arquivo de código-fonte restrito aos diretórios Roots autorizados pelo cliente.',
      inputSchema: {
        filePath: z.string().describe('Caminho absoluto ou relativo dentro do projeto autorizado'),
        maxLines: z.number().int().min(1).max(500).default(200).describe('Máximo de linhas retornadas'),
      },
      annotations: { readOnlyHint: true, destructiveHint: false, idempotentHint: true, openWorldHint: false },
    },
    async ({ filePath, maxLines }) => {
      const resolvedTarget = path.resolve(filePath);
      const allowedDirs = getAllowedRoots().map((uri) => path.resolve(fileURLToPath(uri)));
      const isInsideRoot = allowedDirs.some(
        (root) => resolvedTarget === root || resolvedTarget.startsWith(root + path.sep)
      );

      if (!isInsideRoot) {
        return {
          isError: true,
          content: [{ type: 'text', text: `Bloqueado: "${resolvedTarget}" está fora dos Roots autorizados.` }],
        };
      }

      const snippet = (await readFile(resolvedTarget, 'utf-8')).split(/\r?\n/).slice(0, maxLines).join('\n');
      return { content: [{ type: 'text', text: snippet }] };
    }
  );
}
```

---

<a id="camadas-transporte-stdio-streamable-http"></a>
## 5. Camadas de Transporte: stdio Local vs. Streamable HTTP e HTTP com SSE

A camada de protocolo JSON-RPC 2.0 permanece idêntica independentemente do transporte escolhido. A especificação oficial define dois mecanismos padrão: **stdio** (execução local) e **Streamable HTTP** (servidores remotos, substituindo o legado **HTTP + SSE**).

### Transporte 1: `stdio` e a Invariante de Pureza do `stdout`

No transporte **`stdio`**, o Cliente inicializa o Servidor como um **processo filho local**, escrevendo mensagens JSON-RPC em `stdin` e lendo respostas de `stdout`. Cada mensagem é **delimitada por quebra de linha (`\n`)** e **não pode conter quebras de linha não escapadas** no interior do payload.

Disso decorre a **Invariante de Pureza do `stdout`**: qualquer byte impresso em `stdout` que não seja um JSON-RPC válido (como um simples `console.log("Servidor pronto")`) corrompe imediatamente o framing do protocolo e encerra a conexão. Em servidores `stdio`, **todo logging diagnóstico deve usar `stderr`** (`console.error(...)` em Node.js) ou notificações formais `notifications/message`.

### Transporte 2: Do Legado `HTTP + SSE` ao `Streamable HTTP`

Na especificação inicial (`2024-11-05`), servidores remotos operavam via **`HTTP with SSE`** com **dois endpoints separados**: `GET /sse` (stream contínuo obrigatório) e `POST /messages?sessionId=...` (envio de comandos). Esse desenho quebrava em plataformas *serverless* (*scale-to-zero*), exigia *sticky sessions* em balanceadores e não previa retomada padronizada em quedas de rede.

A revisão `2025-03-26` introduziu o **`Streamable HTTP`**, consolidando toda a troca em um **único endpoint `/mcp`** (`POST`, `GET` e `DELETE`):

```http
POST /mcp HTTP/1.1
Host: mcp.empresa.internal
Content-Type: application/json
Accept: application/json, text/event-stream
Mcp-Session-Id: 8c6f3a9d-4b2e-4f1a-9d0c-1a2b3c4d5e6f
```

1. **Negociação `POST /mcp`:** O cliente **deve** enviar `Accept: application/json, text/event-stream`. Se o corpo contiver apenas notificações/respostas JSON-RPC, o servidor devolve **`202 Accepted`** com corpo vazio; se contiver requisições, o servidor responde diretamente com `application/json` (modo *stateless* rápido) **ou** abre um stream `text/event-stream` (SSE) para transmitir progresso, sub-requisições reversas (`sampling/createMessage`, `roots/list`) e a resposta final.
2. **Sessões com `Mcp-Session-Id`:** O servidor emite o ID de sessão no cabeçalho da resposta `initialize`. Requisições sem ID obrigatório recebem `400 Bad Request`; IDs expirados ou encerrados recebem **`404 Not Found`** (forçando novo `initialize`); o cliente encerra a sessão explicitamente via **`DELETE /mcp`**.
3. **Canal Assíncrono (`GET /mcp`) e Resumabilidade (`Last-Event-ID`):** Um `GET /mcp` opcional abre stream SSE para notificações iniciadas pelo servidor (como `notifications/resources/updated`). Quando eventos recebem IDs sequenciais, quedas de conexão são recuperadas pelo cliente enviando o cabeçalho **`Last-Event-ID`**, permitindo ao servidor retransmitir apenas eventos perdidos.
4. **Defesa contra DNS Rebinding:** Servidores locais HTTP devem validar o cabeçalho **`Origin`** e escutar em `127.0.0.1` (nunca `0.0.0.0` desprotegido), impedindo que páginas web maliciosas invoquem ferramentas locais.

| Critério Arquitetural | `stdio` | `HTTP + SSE` (Legado `2024-11-05`) | `Streamable HTTP` (Padrão Atual) |
| :--- | :--- | :--- | :--- |
| **Topologia de Endpoints** | Processo filho local (IPC) | 2 endpoints (`GET /sse` + `POST /messages`) | **Endpoint único `/mcp`** (`POST`, `GET`, `DELETE`) |
| **Overhead e Latência** | Mínimo (pipes de SO, zero TCP) | Médio (duas conexões permanentes) | Baixo a Médio (JSON direto ou SSE sob demanda) |
| **Compatibilidade Serverless** | Não aplicável (1:1 local) | Incompatível (stream `/sse` fixo) | **Nativo** (modo *stateless* `application/json`) |
| **Resumabilidade de Falhas** | Não (morte do processo encerra) | Sem padrão oficial de *replay* | **Via `Last-Event-ID`** no stream SSE |
| **Diagnóstico e Logs** | Estritamente `stderr` | Logs HTTP estruturados | Logs HTTP / OpenTelemetry |

### Exemplo Prático em TypeScript: Mesmo `McpServer` em `stdio` e `Streamable HTTP`

```typescript
import { randomUUID } from 'node:crypto';
import express from 'express';
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import { StreamableHTTPServerTransport } from '@modelcontextprotocol/sdk/server/streamableHttp.js';
import { isInitializeRequest } from '@modelcontextprotocol/sdk/types.js';
import { registerDatabaseResources } from './resources.js';
import { registerEngineeringPrompts } from './prompts.js';

function createContextServer(): McpServer {
  const server = new McpServer({ name: 'enterprise-context-mcp', version: '1.0.0' });
  registerDatabaseResources(server);
  registerEngineeringPrompts(server);
  return server;
}

export async function startStdioMode() {
  await createContextServer().connect(new StdioServerTransport());
  console.error('[MCP] Modo stdio ativo (logs exclusivamente em stderr).');
}

export function startStreamableHttpMode(port = 3333) {
  const app = express();
  app.use(express.json());
  const sessions = new Map<string, StreamableHTTPServerTransport>();

  app.all('/mcp', async (req, res) => {
    const origin = req.headers.origin;
    if (origin && !['http://localhost:3000', 'https://app.empresa.internal'].includes(origin)) {
      res.status(403).json({ error: 'Origin bloqueada (proteção DNS Rebinding).' }); return;
    }

    const sessionId = req.headers['mcp-session-id'] as string | undefined;
    if (req.method === 'POST') {
      let transport = sessionId ? sessions.get(sessionId) : undefined;
      if (!transport && !sessionId && isInitializeRequest(req.body)) {
        transport = new StreamableHTTPServerTransport({
          sessionIdGenerator: () => randomUUID(),
          onsessioninitialized: (newId) => sessions.set(newId, transport!),
        });
        transport.onclose = () => { if (transport?.sessionId) sessions.delete(transport.sessionId); };
        await createContextServer().connect(transport);
      } else if (!transport) {
        res.status(sessionId ? 404 : 400).json({ error: 'Sessão MCP ausente ou expirada.' }); return;
      }
      await transport.handleRequest(req, res, req.body);
      return;
    }

    if (req.method === 'GET' || req.method === 'DELETE') {
      const transport = sessionId ? sessions.get(sessionId) : undefined;
      if (!transport) { res.status(404).json({ error: 'Mcp-Session-Id inválido ou encerrado.' }); return; }
      await transport.handleRequest(req, res);
      return;
    }
    res.status(405).end();
  });

  app.listen(port, '127.0.0.1', () => console.error(`[MCP] Streamable HTTP em http://127.0.0.1:${port}/mcp`));
}
```

---

<a id="resumo-tecnico-e-ponte-para-proxima-sessao"></a>
## Laboratório de Engenharia: Agent Skills como Conhecimento Procedimental Complementar ao MCP

### Anatomia do Caso

Um equívoco arquitetural comum ao adotar o MCP é tentar embutir **todo** o processo de trabalho do time dentro de descrições gigantescas de `Tools` ou `Prompts` no servidor MCP. Na engenharia de agentes moderna, **MCP** e **Agent Skills** cumprem papéis complementares e ortogonais:
- **MCP (Conectividade e Execução):** dá *mãos e olhos* ao agente — expõe dados vivos (`Resources`) e ações tipadas (`Tools`) sobre sistemas externos (APIs, bancos, CI/CD).
- **Agent Skills (Conhecimento Procedimental sob Demanda):** dá *método e disciplina* ao agente — pacotes versionados em arquivos `SKILL.md` com frontmatter leve (carregado em *progressive disclosure* apenas quando a tarefa corresponde à descrição), contendo fluxos de decisão, checklists de auditoria e scripts auxiliares sem poluir o orçamento de contexto de todas as sessões.

### Código-Chave Comentado

````markdown
---
name: incident-triage-procedure
description: Procedimento padrão de triagem de incidentes P1 usando Grafana MCP e Runbooks internos.
---

# Triagem de Incidentes P1

1. Consulte primeiro a tool MCP `grafana_query_p95` para confirmar anomalia nos últimos 15 minutos.
2. Nunca execute ações de rollback antes de coletar o `trace_id` e validar o último deploy no CI.
3. Registre o resumo estruturado (sintoma, hipótese, evidência, ação) antes de solicitar aprovação humana.
````

### Armadilhas de Produção e Trade-offs

- **Inflar o `system prompt` com 20 procedimentos fixos:** Consome milhares de tokens em todas as mensagens e degrada a atenção do modelo. O carregamento progressivo de Skills (*progressive disclosure*) mantém apenas nome + descrição na janela inicial e só injeta o `SKILL.md` completo quando acionado.
- **Confundir Skill com Tool:** Uma Skill ensina *como e quando* orquestrar ferramentas e validar critérios; ela não substitui a validação de schema nem o controle de acesso (RBAC) que pertencem ao servidor MCP.

---

## Resumo Técnico e Ponte para a Sessão 3.3

Nesta sessão, dissecamos o núcleo operacional do MCP: **Resources** (*Application-Controlled*, URIs, RFC 6570, `text` vs. `blob`, *subscriptions* e `nextCursor`), **Prompts** (*User-Controlled*, `prompts/get` com recursos embutidos e `completion/complete`), **Tools** (*Model-Controlled*, `ToolAnnotations` como dicas não confiáveis e `isError: true`), **Sampling** e **Roots** no cliente, além da fronteira entre **`stdio`** e **`Streamable HTTP`**.

Com esse domínio completo do protocolo, emerge a próxima decisão estratégica de engenharia: **quando o custo arquitetural de manter um Servidor MCP se justifica frente a uma função local simples via Function Calling nativo da OpenAI, Anthropic ou Gemini?** Na **Sessão 3.3 — MCPs vs. Tools Tradicionais (Function Calling Proprietário)**, construiremos essa matriz prática de decisão.

| Primitiva / Transporte | Documentação Oficial | Seção de Referência |
| :--- | :--- | :--- |
| **Primitivas do Servidor** | [MCP Concepts – Resources, Prompts & Tools](https://modelcontextprotocol.io/docs/concepts/resources) | *Server Primitives Specification* |
| **Primitivas do Cliente** | [MCP Concepts – Sampling & Roots](https://modelcontextprotocol.io/docs/concepts/sampling) | *Client Primitives & Human-in-the-Loop* |
| **Camadas de Transporte** | [MCP Transports Specification](https://modelcontextprotocol.io/docs/concepts/transports) | *stdio and Streamable HTTP / SSE* |
