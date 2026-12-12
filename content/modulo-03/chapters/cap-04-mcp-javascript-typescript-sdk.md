---
id: "m03-s04"
title: "Sessão 3.4 — MCP em JavaScript e TypeScript"
module: 3
session: "3.4"
slug: "cap-04-mcp-javascript-typescript-sdk"
estimatedMinutes: 105
status: "reviewed"
subtopics:
  - "Setup Moderno com @modelcontextprotocol/sdk e Validação Semântica Zod"
  - "Registrando Tools, ResourceTemplates e Prompts no McpServer"
  - "Semântica de Erros: isError true vs. Erros de Protocolo JSON-RPC"
  - "Consumindo Servidores via Client e Adapter Dinâmico Multi-LLM"
  - "Arquitetura em Camadas e Depuração Visual com MCP Inspector"
official_docs:
  - title: "MCP TypeScript SDK Official README"
    url: "https://github.com/modelcontextprotocol/typescript-sdk"
    section: "Creating a Server (McpServer) & Writing MCP Clients"
  - title: "MCP Quickstart for Server Developers (Node.js)"
    url: "https://modelcontextprotocol.io/quickstart/server"
    section: "Building a TypeScript MCP Server"
  - title: "MCP Inspector Tool Guide"
    url: "https://modelcontextprotocol.io/docs/tools/inspector"
    section: "Inspecting Servers Locally & Remotely"
  - title: "Zod Official Documentation"
    url: "https://zod.dev/?id=describe"
    section: "Primitives, Objects and .describe() for Tool Metadata"
media:
  audio_notebooklm: null
  video_url: "https://www.youtube.com/watch?v=iuZpwUKlAFs"
  videos:
    - title: "🚀 AI Live Coding Series | Parte 1: Criando um Servidor MCP com TypeScript"
      channel: "Glaucia Lemos"
      url: "https://www.youtube.com/watch?v=iuZpwUKlAFs"
      language: "pt-BR"
    - title: "Criei um MCP Server do ZERO em TypeScript"
      channel: "Sujeito programador"
      url: "https://www.youtube.com/watch?v=RJZRucfyGQw"
      language: "pt-BR"
---

# Sessão 3.4: MCP em JavaScript e TypeScript

> **Unidade 2 – Engenharia de Código com o SDK Oficial `@modelcontextprotocol/sdk`**  
> **Foco de Engenharia:** Setup ESM estrito (`NodeNext`) com `@modelcontextprotocol/sdk` e **Zod**, uso de `.describe()` como engenharia de prompt em runtime, registro de *Tools*, *ResourceTemplates* e *Prompts* no `McpServer`, semântica dual entre `isError: true` e erros JSON-RPC (`McpError`), consumo via `Client` com *Adapter* dinâmico para OpenAI, Anthropic e Google Gemini, e depuração visual/CLI com o **MCP Inspector**.

---

## Introdução: Da Especificação JSON-RPC ao Código TypeScript Tipado de Ponta a Ponta

Nas sessões anteriores, você dominou a tríade Host–Client–Server, o ciclo de vida sobre JSON-RPC 2.0 e quando optar pelo MCP em vez de *Function Calling* acoplado. Chegou a hora de materializar a especificação em código TypeScript de produção com o SDK oficial `@modelcontextprotocol/sdk`. Em vez de montar manualmente envelopes `{"jsonrpc":"2.0","id":1,"method":"..."}`, correlacionar respostas assíncronas ou negociar `capabilities` na mão, o SDK entrega as classes de alto nível `McpServer` e `Client` integradas à validação em *runtime* do **Zod**.

![Arquitetura em Camadas TypeScript com @modelcontextprotocol/sdk, Zod, Adapter Multi-LLM e MCP Inspector](../assets/cap-04-typescript-sdk-server-client-adapter.png)

O diagrama acima sintetiza as três frentes construídas nesta sessão. À esquerda, a **Arquitetura em Camadas do McpServer** separa `transports/` (`Stdio` e `StreamableHTTP`) das primitivas `tools/`, `resources/` (`ResourceTemplate`) e `prompts/`, isolando toda regra de negócio em `services/` — com destaque para a bifurcação entre falhas recuperáveis (`isError: true`) e falhas de contrato (`Erro JSON-RPC`). À direita, o **Client + Adapter LLM** consome `Client.listTools()` dinamicamente e traduz o JSON Schema recebido para **OpenAI**, **Anthropic** e **Gemini**. Na base, a **Depuração Interativa** via `npx @modelcontextprotocol/inspector` valida contratos e latência antes de gastar tokens com modelos reais.

---

<a id="setup-moderno-sdk-zod"></a>
## 1. Setup Moderno com `@modelcontextprotocol/sdk` e Validação Semântica Zod

### 1.1. Projeto ESM Strict (`package.json` e `tsconfig.json` com `NodeNext`)

O `@modelcontextprotocol/sdk` é empacotado exclusivamente como **ECMAScript Modules (ESM)** utilizando *subpath exports* (como `@modelcontextprotocol/sdk/server/mcp.js` e `@modelcontextprotocol/sdk/client/stdio.js`). Compilar o projeto com `"module": "commonjs"` gera erros imediatos de resolução (`ERR_PACKAGE_PATH_NOT_EXPORTED`). Padronize `"type": "module"` no `package.json` e `"module": "NodeNext"` + `"moduleResolution": "NodeNext"` no `tsconfig.json`:

```json
{
  "name": "observability-mcp-server",
  "version": "1.0.0",
  "type": "module",
  "engines": { "node": ">=20.0.0" },
  "bin": { "observability-mcp": "./dist/index.js" },
  "scripts": {
    "build": "tsc", "dev": "tsx watch src/index.ts",
    "test": "node --experimental-strip-types --test tests/**/*.test.ts",
    "inspect": "npx @modelcontextprotocol/inspector node dist/index.js"
  },
  "dependencies": { "@modelcontextprotocol/sdk": "^1.12.0", "zod": "^3.24.2" },
  "devDependencies": { "@types/node": "^22.14.0", "tsx": "^4.19.3", "typescript": "^5.8.2" }
}
```

```json
{
  "compilerOptions": {
    "target": "ES2022", "module": "NodeNext", "moduleResolution": "NodeNext",
    "rootDir": "./src", "outDir": "./dist", "strict": true, "noUncheckedIndexedAccess": true,
    "esModuleInterop": true, "skipLibCheck": true, "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"]
}
```

> **Regra de ouro do `NodeNext`:** Mesmo escrevendo arquivos `.ts`, todas as importações relativas no código-fonte devem referenciar a extensão compilada `.js` (ex.: `import { ObservabilityService } from './services/observability.service.js'`). O compilador `tsc` checa os tipos contra o `.ts` e preserva o `.js` no *output* para o runtime ESM do Node.js.

### 1.2. Inicialização do `McpServer` e Disciplina Rígida de Logs (`console.error` vs. `stdout`)

A classe `McpServer` (`@modelcontextprotocol/sdk/server/mcp.js`) envolve o servidor JSON-RPC de baixo nível, declara automaticamente as `capabilities` no *handshake* `initialize` conforme você registra ferramentas, recursos e prompts, e executa a validação Zod antes de invocar seus *handlers*:

```typescript
// src/server-bootstrap.ts
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

export const server = new McpServer({ name: 'observability-mcp', version: '1.0.0' });

export function logInfo(event: string, meta?: Record<string, unknown>): void {
  // CRÍTICO: Em servidores stdio, logs DEVEM ir exclusivamente para stderr (FD 2)
  console.error(JSON.stringify({ ts: new Date().toISOString(), level: 'info', event, ...meta }));
}

export async function startStdio(): Promise<void> {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  logInfo('mcp_server_connected', { transport: 'stdio' });
}
```

**Por que `console.log()` quebra servidores `stdio`?** No transporte `StdioServerTransport`, o fluxo `stdout` (FD `1`) é reservado exclusivamente para quadros **JSON-RPC 2.0 delimitados por quebra de linha (`\n`)**. Qualquer texto solto impresso em `stdout` — seja um `console.log("Servidor pronto!")` ou um *banner* de biblioteca — corrompe o fluxo JSON-RPC, faz o `JSON.parse()` do **MCP Client** falhar e derruba a sessão imediatamente no Cursor, Claude Desktop ou no seu back-end. Direcione todo log operacional para `console.error()` (`stderr`) ou configure seu logger estruturado (Pino/Winston) para o descritor `2`.

### 1.3. Zod `.describe()` como Engenharia de Prompt em Runtime

Em APIs REST convencionais, metadados de validação raramente saem do código-fonte. No MCP, o `McpServer` converte o schema Zod para **JSON Schema** padrão e o devolve no método `tools/list`. O **MCP Host** injeta esse JSON Schema diretamente na janela de contexto do LLM. Portanto, **cada `.describe()`, `.enum()`, `.min()/.max()` e `.default()` em Zod atua como engenharia de prompt em runtime**, moldando os argumentos gerados pelo modelo:

```typescript
// ❌ ANTI-PADRÃO: Schema ambíguo multiplica chamadas inválidas e alucinação
const BadQuerySchema = z.object({ s: z.string(), env: z.string().optional(), limit: z.number().optional() });

// ✅ PADRÃO DE PRODUÇÃO: Zod restritivo com exemplos canônicos no .describe()
const LatencyQuerySchema = z.object({
  service: z.string().regex(/^[a-z0-9-]+$/).describe('Slug canônico em kebab-case (ex.: "checkout-api", "payments-worker").'),
  env: z.enum(['prod', 'staging', 'dev']).default('prod').describe('Ambiente alvo. Use "prod" para incidentes em produção.'),
  windowMinutes: z.number().int().min(5).max(1440).default(60).describe('Janela retroativa em minutos (5 a 1440).'),
});
```

Se um parâmetro livre aceita $K$ grafias ambíguas (ex.: `"production"`, `"prd"`, `"prod"`), a probabilidade de erro na primeira tentativa ($p_{\text{erro}}$) gera turnos extras caros. O custo esperado de retentativa por chamada obedece a:

$$
\mathbb{E}[C_{\text{retry}}] = p_{\text{erro}} \cdot \left( C_{\text{input\_schema}} + C_{\text{output\_toolcall}} \right)
$$

Restringir domínios com `z.enum(...)`, impor limites numéricos e incluir exemplos concretos em `.describe()` empurra $p_{\text{erro}} \to 0$, reduzindo tanto o gasto em tokens quanto a latência ponta a ponta.

---

<a id="registrando-tools-resources-prompts"></a>
## 2. Registrando `Tools`, `ResourceTemplates` e `Prompts` no `McpServer`

O `McpServer` expõe tanto os métodos modernos com metadados explícitos (`registerTool`, `registerResource`, `registerPrompt`) quanto os *aliases* curtos presentes no Quickstart (`server.tool()`, `server.resource()`, `server.prompt()`). Dominar ambas as assinaturas garante leitura e manutenção fluentes de qualquer servidor TypeScript do ecossistema.

### 2.1. `Tools` (Controladas pelo Modelo): `registerTool` / `server.tool()` e Blocos de Saída

*Tools* são funções executáveis invocadas pelo LLM. O retorno oficial (`CallToolResult`) transporta um array `content` com blocos tipados: `text` (`{ type: "text", text }`), `image` (`{ type: "image", data, mimeType }` em base64) ou `resource` embarcado (`{ type: "resource", resource: { uri, mimeType, text } }`). No trecho abaixo, registramos `consultar_latencia_servico` com `annotations` (`readOnlyHint`, `idempotentHint`) e delegamos a execução ao wrapper `executeWithMcpSemantics` (detalhado na Seção 3), além de mostrar o *shorthand* `server.tool()`:

```typescript
// src/tools/latency.tool.ts
import { z } from 'zod';
import type { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import type { ObservabilityService } from '../services/observability.service.js';
import { executeWithMcpSemantics } from './error-semantics.js';

export function registerLatencyTools(server: McpServer, service: ObservabilityService): void {
  server.registerTool(
    'consultar_latencia_servico',
    {
      title: 'Consultar Latência P50/P95/P99',
      description: 'Retorna percentis de latência (ms), erro 5xx (%) e throughput (req/min) de um serviço.',
      inputSchema: {
        service: z.string().min(2).describe('Slug do microsserviço (ex.: "checkout-api").'),
        env: z.enum(['prod', 'staging']).default('prod').describe('Ambiente ("prod" ou "staging").'),
        windowMinutes: z.number().int().min(5).max(1440).default(30).describe('Janela em minutos (5–1440).'),
      },
      annotations: { readOnlyHint: true, destructiveHint: false, idempotentHint: true },
    },
    async ({ service: svcName, env, windowMinutes }) =>
      executeWithMcpSemantics(async () => {
        const snapshot = await service.getLatencySnapshot(env, svcName, windowMinutes);
        return { content: [{ type: 'text', text: JSON.stringify(snapshot, null, 2) }] };
      }, true)
  );

  // Shorthand equivalente via server.tool() para ferramentas simples sem annotations/title
  server.tool('listar_ambientes_ativos', 'Lista os ambientes monitorados disponíveis para consulta.', {}, async () => ({
    content: [{ type: 'text', text: JSON.stringify(['prod', 'staging']) }],
  }));
}
```

### 2.2. `Resources` Estáticos e URIs Dinâmicas com `ResourceTemplate`

*Resources* expõem dados somente-leitura via URIs (`resources/list` e `resources/read`). Para rotas parametrizadas, instancie `new ResourceTemplate("projeto://{env}/logs/{service}", { list, complete })` (padrão **RFC 6570**): o SDK extrai `{env}` e `{service}` automaticamente e os entrega tipados no segundo argumento do *handler*:

```typescript
// src/resources/logs.resource.ts
import { ResourceTemplate, type McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import type { ObservabilityService } from '../services/observability.service.js';

export function registerObservabilityResources(server: McpServer, service: ObservabilityService): void {
  server.registerResource(
    'catalogo-servicos', 'projeto://catalogo/servicos',
    { title: 'Catálogo de Serviços', description: 'Lista canônica de serviços monitorados.', mimeType: 'application/json' },
    async (uri) => ({ contents: [{ uri: uri.href, mimeType: 'application/json', text: JSON.stringify(await service.listCatalog()) }] })
  );

  server.registerResource(
    'logs-recentes-servico',
    new ResourceTemplate('projeto://{env}/logs/{service}', {
      list: async () => ({
        resources: (await service.listKnownLogStreams()).map((s) => ({
          uri: `projeto://${s.env}/logs/${s.service}`, name: `Logs ${s.env}/${s.service}`, mimeType: 'text/plain',
        })),
      }),
      complete: {
        env: async (prefix) => ['prod', 'staging'].filter((e) => e.startsWith(prefix)),
        service: async (prefix) => service.searchServiceNames(prefix),
      },
    }),
    { title: 'Logs Recentes do Serviço', description: 'Últimas 100 linhas estruturadas.', mimeType: 'text/plain' },
    async (uri, { env, service: svc }) => {
      const lines = await service.tailLogs(String(env), String(svc), 100);
      return { contents: [{ uri: uri.href, mimeType: 'text/plain', text: lines.join('\n') }] };
    }
  );
}
```

> **Quando usar `list: undefined`:** Se o template representar milhões de registros (como `faturas://{invoiceId}`), passe `{ list: undefined }` no `ResourceTemplate` para não enumerar o banco inteiro durante `resources/list`. Mantenha `list` apenas para coleções finitas e seguras para descoberta imediata, e adicione `complete` para habilitar *autocomplete* no Host (`completion/complete`).

### 2.3. `Prompts` (Controlados pelo Usuário): `server.prompt()` e Mensagens Estruturadas

*Prompts* definem *slash commands* parametrizados disparados pelo usuário no Host (`/diagnostico_incidente`), devolvendo um array `messages` com papéis `user`/`assistant` e blocos `text` ou `resource`:

```typescript
// src/prompts/incident.prompt.ts
import { z } from 'zod';
import type { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';

export function registerIncidentPrompts(server: McpServer): void {
  server.prompt(
    'diagnostico_incidente',
    'Monta um roteiro SRE cruzando métricas de latência e logs recentes.',
    {
      env: z.enum(['prod', 'staging']).describe('Ambiente afetado'),
      service: z.string().describe('Nome do serviço sob investigação'),
      sintoma: z.string().describe('Alerta ou sintoma observado'),
    },
    async ({ env, service, sintoma }) => ({
      description: `Triagem inicial de ${service} em ${env}`,
      messages: [{
        role: 'user',
        content: {
          type: 'text',
          text: `Atue como SRE Sênior. Investigue "${sintoma}" em "${service}" (${env}). Execute "consultar_latencia_servico" (janela 30m) e leia "projeto://${env}/logs/${service}". Entregue: (1) Causa raiz provável, (2) Evidências e (3) Ação imediata.`,
        },
      }],
    })
  );
}
```

---

<a id="semantica-erros-iserror-jsonrpc"></a>
## 3. Semântica de Erros: `isError: true` vs. Erros de Protocolo JSON-RPC

Saber distinguir **erro de negócio recuperável** de **erro de protocolo** separa servidores MCP resilientes de integrações frágeis. No JSON-RPC 2.0, uma chamada `tools/call` pode falhar por dois caminhos estruturalmente opostos:

| Dimensão | Falha de Execução (`isError: true`) | Erro de Protocolo (`throw new McpError(...)`) |
| :--- | :--- | :--- |
| **Envelope JSON-RPC** | `result: { content: [...], isError: true }` | `error: { code, message, data }` |
| **Códigos Típicos** | Mensagem semântica no bloco `content` | `-32601` (`MethodNotFound`), `-32602` (`InvalidParams`), `-32603` (`InternalError`) |
| **Destinatário** | O **LLM** recebe a resposta como `tool_result` | O **Client / Host** intercepta antes ou aborta a chamada |
| **Casos de Uso** | Recurso não encontrado (404), argumento fora do catálogo, regra de negócio violada, timeout externo | Ferramenta inexistente, JSON malformado, violação grave de contrato/autenticação, bug não tratado |
| **Comportamento do Agente** | **Autocorreção:** o LLM lê a dica e corrige os argumentos no próximo turno | **Interrupção:** muitos Hosts abortam o loop e exibem erro de sistema ao usuário |

### 3.1. Como `isError: true` Habilita a Autocorreção Agêntica

Imagine que o usuário pergunte: *"Como está a latência do serviço de pagamentos?"* e o LLM chame `consultar_latencia_servico` com `service: "payments"`, quando o nome oficial é `"payments-worker"`. Se o servidor lançar `throw new McpError(ErrorCode.InvalidParams, "Not found")`, o envelope JSON-RPC volta como erro `-32602`; diversos Hosts encerram o turno mostrando um alerta técnico para o usuário final.

Ao devolver `{ isError: true, content: [{ type: "text", text: "Serviço 'payments' não encontrado. Candidatos válidos: payments-worker, checkout-api. Corrija 'service' e tente novamente." }] }`, o payload viaja dentro do `result` válido do JSON-RPC. O Host envia essa observação ao LLM na iteração seguinte do loop, permitindo que o modelo leia o catálogo sugerido, corrija `"payments"` para `"payments-worker"` e conclua a resposta sem intervenção humana.

### 3.2. Implementação Padrão de Validação Dual em TypeScript

O próprio `McpServer` já dispara `-32602` (`InvalidParams`) automaticamente quando o payload viola tipos estruturais do schema Zod (ex.: enviar string onde se espera número). Dentro dos seus *handlers*, isole falhas de domínio/API (`isError: true`) de falhas de segurança ou bugs internos (`McpError`):

```typescript
// src/tools/error-semantics.ts
import { McpError, ErrorCode, type CallToolResult } from '@modelcontextprotocol/sdk/types.js';

export class DomainLookupError extends Error {
  constructor(message: string, public readonly suggestions: string[] = []) { super(message); }
}
export class UpstreamUnavailableError extends Error {}

export function toolError(message: string, hint?: string): CallToolResult {
  return { isError: true, content: [{ type: 'text', text: hint ? `${message}\nSugestão: ${hint}` : message }] };
}

export async function executeWithMcpSemantics(
  fn: () => Promise<CallToolResult>,
  isAuthorizedContext: boolean
): Promise<CallToolResult> {
  if (!isAuthorizedContext) throw new McpError(ErrorCode.InvalidRequest, 'Contexto de sessão não autenticado.');
  try {
    return await fn();
  } catch (err) {
    if (err instanceof DomainLookupError) {
      const hint = err.suggestions.length > 0
        ? `Candidatos válidos: ${err.suggestions.join(', ')}. Corrija o argumento e tente novamente.`
        : 'Leia projeto://catalogo/servicos para consultar identificadores válidos.';
      return toolError(err.message, hint);
    }
    if (err instanceof UpstreamUnavailableError) {
      return toolError(`Telemetria indisponível: ${err.message}`, 'Reduza a janela ou tente novamente em instantes.');
    }
    if (err instanceof McpError) throw err;
    throw new McpError(ErrorCode.InternalError, `Falha interna: ${err instanceof Error ? err.message : String(err)}`);
  }
}
```

---

<a id="consumindo-servidores-client-adapter-multi-llm"></a>
## 4. Consumindo Servidores via `Client` e Adapter Dinâmico Multi-LLM

Do outro lado do fio, quando o seu back-end Node.js ou agente próprio desempenha o papel de **MCP Host**, você utiliza a classe `Client` (`@modelcontextprotocol/sdk/client/index.js`) para descobrir ferramentas em tempo real (`client.listTools()`) e traduzi-las dinamicamente para o formato exigido pelo provedor de LLM ativo.

### 4.1. Conectando o `Client` via `StdioClientTransport` e `StreamableHTTPClientTransport`

A classe `Client` é agnóstica ao transporte. Em processos locais (CLIs ou *sidecars*), utilize `StdioClientTransport`; para servidores remotos modernos em HTTP POST + *streaming* SSE sobre um único endpoint `/mcp`, utilize `StreamableHTTPClientTransport` (mantendo `SSEClientTransport` apenas como fallback para servidores legados `/sse`):

```typescript
// src/client/mcp-connector.ts
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StdioClientTransport } from '@modelcontextprotocol/sdk/client/stdio.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';
import { SSEClientTransport } from '@modelcontextprotocol/sdk/client/sse.js';

export type McpConnectionConfig =
  | { mode: 'stdio'; command: string; args: string[]; env?: Record<string, string> }
  | { mode: 'http'; url: string; bearerToken?: string };

export async function connectMcpClient(cfg: McpConnectionConfig): Promise<Client> {
  const client = new Client({ name: 'enterprise-host-orchestrator', version: '1.0.0' }, { capabilities: {} });
  if (cfg.mode === 'stdio') {
    await client.connect(new StdioClientTransport({ command: cfg.command, args: cfg.args, env: cfg.env }));
    return client;
  }
  const endpoint = new URL(cfg.url);
  const opts = cfg.bearerToken ? { requestInit: { headers: { Authorization: `Bearer ${cfg.bearerToken}` } } } : undefined;
  try {
    await client.connect(new StreamableHTTPClientTransport(endpoint, opts));
    return client;
  } catch {
    // Fallback controlado para endpoints remotos legados (HTTP GET /sse)
    await client.connect(new SSEClientTransport(endpoint, opts));
    return client;
  }
}
```

### 4.2. Adapter Dinâmico Multi-LLM: `client.listTools()` para OpenAI, Anthropic e Gemini

Cada entrada retornada por `await client.listTools()` traz `{ name, description, inputSchema }`. Como OpenAI, Anthropic e Google Gemini empacotam esse JSON Schema com chaves distintas — `parameters` (aninhado em `function` no Chat Completions ou plano no Responses API), `input_schema` na Anthropic e `parametersJsonSchema` no `@google/genai` — encapsulamos essa tradução em um **Adapter único sem hardcoding de ferramentas**:

```typescript
// src/client/llm-tool-adapter.ts
import type Anthropic from '@anthropic-ai/sdk';
import type { FunctionDeclaration } from '@google/genai';
import type { ChatCompletionTool } from 'openai/resources/chat/completions';
import type { FunctionTool } from 'openai/resources/responses/responses';
import type { Tool as McpTool } from '@modelcontextprotocol/sdk/types.js';

function sanitizeJsonSchema(inputSchema: McpTool['inputSchema']): Record<string, unknown> {
  const { $schema: _ignored, ...rest } = inputSchema as Record<string, unknown> & { $schema?: unknown };
  return { type: 'object', properties: {}, ...rest };
}

export const toOpenAIChatTools = (mcpTools: McpTool[]): ChatCompletionTool[] =>
  mcpTools.map((t) => ({
    type: 'function',
    function: { name: t.name, description: t.description ?? `Executa ${t.name}`, parameters: sanitizeJsonSchema(t.inputSchema) },
  }));

export const toOpenAIResponsesTools = (mcpTools: McpTool[]): FunctionTool[] =>
  mcpTools.map((t) => ({
    type: 'function', name: t.name, description: t.description ?? `Executa ${t.name}`,
    parameters: sanitizeJsonSchema(t.inputSchema), strict: false,
  }));

export const toAnthropicTools = (mcpTools: McpTool[]): Anthropic.Tool[] =>
  mcpTools.map((t) => ({
    name: t.name, description: t.description ?? `Executa ${t.name}`,
    input_schema: sanitizeJsonSchema(t.inputSchema) as Anthropic.Tool.InputSchema,
  }));

export const toGeminiFunctionDeclarations = (mcpTools: McpTool[]): FunctionDeclaration[] =>
  mcpTools.map((t) => ({
    name: t.name, description: t.description ?? `Executa ${t.name}`, parametersJsonSchema: sanitizeJsonSchema(t.inputSchema),
  }));
```

### 4.3. Loop Agêntico Completo com Execução via `client.callTool()` e Propagação de `isError`

Com as ferramentas traduzidas dinamicamente, o orquestrador executa o ciclo **LLM $\to$ `client.callTool()` $\to$ Observação $\to$ LLM**, repassando `Boolean(mcpResult.isError)` para o provedor e impondo um limite rígido `maxIterations` contra loops infinitos:

```typescript
// src/client/agent-loop.ts
import Anthropic from '@anthropic-ai/sdk';
import type { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { toAnthropicTools } from './llm-tool-adapter.js';

const extractMcpText = (content: Array<{ type: string; text?: string; mimeType?: string }>): string =>
  content.map((b) => (b.type === 'text' && b.text ? b.text : `[Bloco ${b.type}: ${b.mimeType ?? 'dados'}]`)).join('\n');

export async function runMcpAgentTurn(
  anthropic: Anthropic, mcpClient: Client, userPrompt: string, maxIterations = 6
): Promise<string> {
  const { tools: mcpTools } = await mcpClient.listTools();
  const claudeTools = toAnthropicTools(mcpTools);
  const messages: Anthropic.MessageParam[] = [{ role: 'user', content: userPrompt }];

  for (let step = 0; step < maxIterations; step++) {
    const response = await anthropic.messages.create({
      model: 'claude-sonnet-4-20250514', max_tokens: 1024, tools: claudeTools, messages,
    });
    messages.push({ role: 'assistant', content: response.content });

    const toolUses = response.content.filter((b): b is Anthropic.ToolUseBlock => b.type === 'tool_use');
    if (toolUses.length === 0) {
      return response.content.filter((b): b is Anthropic.TextBlock => b.type === 'text').map((b) => b.text).join('\n');
    }

    const toolResults: Anthropic.ToolResultBlockParam[] = [];
    for (const call of toolUses) {
      const mcpResult = await mcpClient.callTool({ name: call.name, arguments: (call.input ?? {}) as Record<string, unknown> });
      toolResults.push({
        type: 'tool_result', tool_use_id: call.id, is_error: Boolean(mcpResult.isError),
        content: extractMcpText(mcpResult.content as Array<{ type: string; text?: string }>),
      });
    }
    messages.push({ role: 'user', content: toolResults });
  }
  throw new Error(`Limite de ${maxIterations} iterações atingido (proteção contra runaway loop).`);
}
```

---

<a id="arquitetura-camadas-e-mcp-inspector"></a>
## 5. Arquitetura em Camadas e Depuração Visual com MCP Inspector

### 5.1. Organização Modular: `transports/`, `tools/`, `resources/`, `prompts/` e `services/`

À medida que um servidor cresce além de um protótipo, concentrar schemas Zod, regras de negócio e configuração HTTP/stdio em um único arquivo destrói a testabilidade. Seguindo o diagrama da sessão, estruture o projeto com dependências apontando para o núcleo `services/`:

```text
observability-mcp/
├── package.json & tsconfig.json
└── src/
    ├── index.ts                      # Composition root (lê env/CLI e sobe o transporte)
    ├── services/observability.service.ts  # Regra de negócio pura e APIs (zero import de MCP SDK!)
    ├── tools/                        # error-semantics.ts + latency.tool.ts (Zod + ToolResult)
    ├── resources/logs.resource.ts    # ResourceTemplate + list + autocomplete
    ├── prompts/incident.prompt.ts    # Slash commands estruturados
    └── transports/                   # server-factory.ts + stdio.transport.ts + http.transport.ts
```

A função `createAppServer(service)` concentra o registro das primitivas e retorna um `McpServer` pronto para ser plugado no transporte `stdio` (Cursor/CLI), no `StreamableHTTPServerTransport` (containers remotos) ou em testes em memória:

```typescript
// src/transports/server-factory.ts
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import type { ObservabilityService } from '../services/observability.service.js';
import { registerLatencyTools } from '../tools/latency.tool.js';
import { registerObservabilityResources } from '../resources/logs.resource.js';
import { registerIncidentPrompts } from '../prompts/incident.prompt.js';

export function createAppServer(service: ObservabilityService): McpServer {
  const server = new McpServer({ name: 'observability-mcp', version: '1.0.0' });
  registerLatencyTools(server, service);
  registerObservabilityResources(server, service);
  registerIncidentPrompts(server);
  return server;
}
```

### 5.2. Testes Unitários Sem Transporte e Integração em RAM (`InMemoryTransport`) a US\$ 0,00

Como `services/` não importa o SDK MCP, você testa toda a lógica de domínio isoladamente em milissegundos. Além disso, o SDK fornece `InMemoryTransport.createLinkedPair()` (`@modelcontextprotocol/sdk/inMemory.js`), conectando um `Client` real ao seu `McpServer` diretamente na memória RAM — sem subprocessos nem portas TCP e gastando exatamente US\$ 0,00 em tokens de LLM:

```typescript
// tests/mcp-server.test.ts
import test from 'node:test';
import assert from 'node:assert/strict';
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { InMemoryTransport } from '@modelcontextprotocol/sdk/inMemory.js';
import { createAppServer } from '../src/transports/server-factory.js';
import { DomainLookupError } from '../src/tools/error-semantics.js';

test('McpServer lista tools, retorna métricas e propaga isError: true recuperável', async () => {
  const fakeService = {
    async getLatencySnapshot(_env: string, svc: string) {
      if (svc !== 'checkout-api') throw new DomainLookupError(`Serviço "${svc}" não existe.`, ['checkout-api']);
      return { p95Ms: 142, errorRatePct: 0.2 };
    },
    listCatalog: async () => [{ slug: 'checkout-api', owner: 'core-team' }],
    listKnownLogStreams: async () => [{ env: 'prod', service: 'checkout-api' }],
    searchServiceNames: async (p: string) => ['checkout-api'].filter((s) => s.startsWith(p)),
    tailLogs: async () => ['[INFO] Checkout healthy'],
  };
  const server = createAppServer(fakeService as never);
  const client = new Client({ name: 'test-client', version: '1.0.0' }, { capabilities: {} });
  const [clientTransport, serverTransport] = InMemoryTransport.createLinkedPair();
  await Promise.all([server.connect(serverTransport), client.connect(clientTransport)]);
  try {
    const listed = await client.listTools();
    assert.equal(listed.tools[0]?.name, 'consultar_latencia_servico');
    const okRes = await client.callTool({ name: 'consultar_latencia_servico', arguments: { service: 'checkout-api', env: 'prod' } });
    assert.equal(Boolean(okRes.isError), false);
    assert.match(JSON.stringify(okRes.content), /142/);
    const errRes = await client.callTool({ name: 'consultar_latencia_servico', arguments: { service: 'pagamentos', env: 'prod' } });
    assert.equal(errRes.isError, true);
    assert.match(JSON.stringify(errRes.content), /checkout-api/);
  } finally {
    await Promise.all([client.close(), server.close()]);
  }
});
```

### 5.3. Depuração Visual e Smoke Tests Automatizados com `npx @modelcontextprotocol/inspector`

Antes de conectar seu servidor a uma IDE ou agente pagando por inferência, inspecione cada primitiva e quadro JSON-RPC no **MCP Inspector** oficial (`http://localhost:6274`) a custo US\$ 0,00. O mesmo binário também oferece um modo `--cli` ideal para *smoke tests* em CI/CD:

```bash
# 1. Compilar e abrir o MCP Inspector visual conectando via stdio ao servidor local
npm run build && npx @modelcontextprotocol/inspector node dist/index.js

# 2. Repassar variáveis de ambiente e flags após "--" para o servidor
npx @modelcontextprotocol/inspector -e LOG_LEVEL=debug -- node dist/index.js --env staging

# 3. Inspecionar servidor remoto Streamable HTTP
npx @modelcontextprotocol/inspector --transport http --server-url http://localhost:3000/mcp

# 4. Modo headless (--cli) para validação automática em pipelines CI/CD
npx @modelcontextprotocol/inspector --cli node dist/index.js --method tools/list
npx @modelcontextprotocol/inspector --cli node dist/index.js \
  --method tools/call --tool-name consultar_latencia_servico --tool-arg service=checkout-api --tool-arg env=prod
```

Adote este **roteiro de auditoria em 4 etapas** na UI do Inspector antes de abrir qualquer *Pull Request*:
1. **Handshake & Logs:** Confirme que `tools`, `resources` e `prompts` aparecem ativos no painel de capacidades e que seus logs em `stderr` surgem limpos na aba de notificações/erros sem poluir `stdout`.
2. **Aba Tools:** Confira se cada `.describe()` e `enum` foi renderizado no formulário automático; meça a latência de chamadas válidas e verifique se entradas inválidas retornam `isError: true` com instruções claras para o LLM.
3. **Abas Resources & Prompts:** Valide a expansão do `ResourceTemplate` (`projeto://prod/logs/checkout-api`), teste o *autocomplete* e confira as mensagens montadas pelos *Prompts*.
4. **Painel History (JSON-RPC Frames):** Audite o tamanho exato dos envelopes JSON-RPC de ida e volta para garantir que o servidor não devolva *payloads* gigantes que desperdicem contexto do modelo.

---

## Laboratório de Engenharia: Consumindo Servidores MCP em Agentes LangChain.js

### Anatomia do Caso

Em vez de escrever adaptadores manuais para traduzir `tools/list` e `tools/call` de cada servidor MCP para o formato do seu orquestrador, você pode conectar **múltiplos servidores MCP simultâneos** (ex.: um servidor local via `stdio` + um servidor corporativo remoto via `Streamable HTTP`) diretamente em um agente **LangChain.js / LangGraph** usando um adaptador padronizado (`MultiServerMCPClient`). Assim, o grafo agêntico descobre as ferramentas dinamicamente na inicialização e as trata como `StructuredTool` nativas com validação Zod.

### Código-Chave Comentado

```typescript
import { MultiServerMCPClient } from '@langchain/mcp-adapters';
import { ChatOpenAI } from '@langchain/openai';
import { createReactAgent } from '@langchain/langgraph/prebuilt';

export async function runLangChainWithMCP(userQuestion: string): Promise<string> {
  const mcpClient = new MultiServerMCPClient({
    mcpServers: {
      localDocs: {
        transport: 'stdio',
        command: 'node',
        args: ['./dist/docs-mcp-server.js'],
      },
      billingGateway: {
        transport: 'http',
        url: process.env.BILLING_MCP_URL ?? 'http://localhost:4000/mcp',
        headers: { Authorization: `Bearer ${process.env.MCP_SERVICE_TOKEN}` },
      },
    },
  });

  try {
    // Descobre dinamicamente as tools de todos os servidores MCP conectados
    const tools = await mcpClient.getTools();
    const llm = new ChatOpenAI({ model: 'gpt-4o-mini', temperature: 0 });
    const agent = createReactAgent({ llm, tools });

    const response = await agent.invoke({
      messages: [{ role: 'user', content: userQuestion }],
    });
    const lastMessage = response.messages[response.messages.length - 1];
    return String(lastMessage?.content ?? '');
  } finally {
    // Sempre encerre conexões stdio/HTTP para evitar processos filhos órfãos
    await mcpClient.close();
  }
}
```

### Armadilhas de Produção e Trade-offs

- **Processos filhos órfãos (`stdio`):** Esquecer `await mcpClient.close()` em rotas HTTP ou jobs CLI deixa processos Node/Python pendurados consumindo RAM. Use sempre `try / finally` ou reutilize um singleton gerenciado no ciclo de vida da aplicação.
- **Colisão de nomes de tools entre servidores:** Se dois servidores MCP expuserem uma tool chamada `search`, habilite prefixação por nome do servidor (`throwOnLoadError` / `prefixToolNameWithServerName`) para evitar sobrescrita silenciosa no agente.

---

## Resumo Técnico e Ponte para a Sessão 3.5

Nesta sessão você dominou a engenharia de software em TypeScript aplicada ao Model Context Protocol:

1. **Setup ESM & Zod Semântico:** `package.json` com `"type": "module"`, `tsconfig.json` com `"moduleResolution": "NodeNext"`, disciplina estrita de logs em `stderr` (`console.error`) e `.describe()`/enums Zod como engenharia de prompt em *runtime*.
2. **Primitivas Completas no `McpServer`:** Registro tipado de *Tools* (`registerTool`/`server.tool()`), recursos dinâmicos via `ResourceTemplate` (`list` e `complete`) e *Prompts* estruturados (`server.prompt()`).
3. **Semântica Dual de Falhas:** Uso de `{ isError: true, content: [...] }` para viabilizar autocorreção agêntica em erros recuperáveis, reservando `McpError` (`-32601`, `-32602`, `-32603`) para violações de protocolo ou segurança.
4. **Client & Adapter Multi-LLM:** Conexão via `StdioClientTransport` e `StreamableHTTPClientTransport` integrada a um *Adapter* único traduzindo `client.listTools()` para OpenAI, Anthropic e Google Gemini.
5. **Arquitetura em Camadas e Verificação Barata:** Isolamento em `transports/`, `tools/`, `resources/`, `prompts/` e `services/`, testes em RAM com `InMemoryTransport.createLinkedPair()` e depuração no **MCP Inspector** a US\$ 0,00.

**Ponte para a Sessão 3.5 — Transformando sua Empresa em um "MCP" (*AI-Ready Enterprise*):**  
Com a mecânica TypeScript dominada, o próximo passo é arquitetural em escala organizacional. Na **Sessão 3.5**, projetaremos servidores MCP orientados a domínio para **CRM, Billing, Suporte e Analytics**, substituindo endpoints CRUD genéricos por ferramentas de alta intenção semântica e conectando tudo por trás de um **MCP Gateway / Registry Interno** para tornar toda a stack corporativa *AI-Ready*.

* **Referências Oficiais desta Sessão:**
  * [MCP TypeScript SDK Official README](https://github.com/modelcontextprotocol/typescript-sdk) — *Creating a Server (`McpServer`) & Writing MCP Clients*.
  * [MCP Quickstart for Server Developers (Node.js)](https://modelcontextprotocol.io/quickstart/server) — *Building a TypeScript MCP Server*.
  * [MCP Inspector Tool Guide](https://modelcontextprotocol.io/docs/tools/inspector) — *Inspecting Servers Locally & Remotely*.
  * [Zod Official Documentation](https://zod.dev/?id=describe) — *Primitives, Objects and `.describe()` for Tool Metadata*.
