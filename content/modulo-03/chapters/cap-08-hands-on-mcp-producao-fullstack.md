---
id: "m03-s08"
title: "Sessão 3.8 — Hands-on: Do Zero ao MCP em Produção"
module: 3
session: "3.8"
slug: "cap-08-hands-on-mcp-producao-fullstack"
estimatedMinutes: 120
status: "reviewed"
subtopics:
  - "Etapa 1: MCP Server em Produção com Transporte Duplo (stdio e Streamable HTTP)"
  - "Hardening do Servidor: Resources, Prompts, Tools Zod, Service Token e Rate Limit"
  - "Etapa 2: Back-End Orquestrador (MCP Client + LLM) e Protocolo ReAct"
  - "Front-End UI Reativa com Ferramentas Conectadas e Confirmação Humana"
  - "Etapa 3: Validação Multi-Client (MCP Inspector, Cursor) e Composição de MCPs"
official_docs:
  - title: "MCP Quickstart for Client Developers"
    url: "https://modelcontextprotocol.io/quickstart/client"
    section: "Complete LLM + MCP Client Loop Implementation"
  - title: "MCP TypeScript SDK – Streamable HTTP Server Examples"
    url: "https://github.com/modelcontextprotocol/typescript-sdk#streamable-http"
    section: "Express + StreamableHTTPServerTransport Session Management"
  - title: "MCP Inspector Tool Guide"
    url: "https://modelcontextprotocol.io/docs/tools/inspector"
    section: "Testing Both stdio and Remote HTTP Transports"
media:
  audio_notebooklm: null
  video_url: "https://www.youtube.com/watch?v=utU_hk5U3jE"
  videos:
    - title: "🚀 AI Live Coding Series | Parte 2: Criando um Servidor MCP com TypeScript"
      channel: "Glaucia Lemos"
      url: "https://www.youtube.com/watch?v=utU_hk5U3jE"
      language: "pt-BR"
    - title: "Como Integrar QUALQUER API ao Claude com MCP | Tutorial Prático"
      channel: "Elton Nicolau"
      url: "https://www.youtube.com/watch?v=J7RL_02S3LE"
      language: "pt-BR"
---

# Sessão 3.8: Hands-on — Do Zero ao MCP em Produção

> **Unidade 5 (Projeto Capstone do Módulo 03) — Arquitetura Full-Stack do Protocolo ao Deploy**  
> Ao longo das Sessões 3.1 a 3.7, construímos o repertório arquitetural completo do Model Context Protocol: o desacoplamento $N \times M \to N + M$, as primitivas de servidor e cliente, a decisão estratégica frente ao *Function Calling* proprietário, o SDK TypeScript e as defesas contra *Agent Runaway Loops* e *Indirect Prompt Injection*. Agora consolidamos todas essas camadas em um projeto integrador de produção: o **IncidentOps MCP**, uma plataforma de triagem de incidentes e governança de SLA construída do zero em três etapas progressivas.

O erro mais recorrente em equipes que adotam MCP é acoplar ferramentas e regras de negócio a um script local em `stdio` e descobrir, ao migrar para ambiente corporativo multiusuário, que expor o mesmo servidor via HTTP exige reescrever gestão de sessão, autenticação e validação. Em engenharia de produção, um único núcleo de domínio deve satisfazer a relação $1 \text{ Servidor} \times K \text{ Clientes}$: o mesmo pacote TypeScript atende processos locais em IDEs (`Cursor` e `Windsurf`), auditoria visual no `MCP Inspector` e um back-end web orquestrador com *Human-in-the-Loop*, sem duplicar uma única linha de regra de negócio.

![Projeto Prático Full-Stack: MCP Server Dual-Transport, Back-End/UI com Aprovação Humana e Testes Multi-Client](../assets/cap-08-hands-on-mcp-fullstack-multiclient.png)

---

<a id="etapa1-mcp-server-transporte-duplo"></a>
## 1. Etapa 1: MCP Server em Produção com Transporte Duplo (stdio e Streamable HTTP)

A fundação de um servidor MCP reutilizável reside na separação estrita entre o **domínio protocolar** (a instância de `McpServer` com seus *Resources*, *Prompts* e *Tools*) e os **adaptadores de transporte** (`StdioServerTransport` e `StreamableHTTPServerTransport`). Na arquitetura do `@modelcontextprotocol/sdk`, uma instância de `McpServer` mantém estado de sessão e deve estar conectada a **um único transporte lógico por sessão**. Reutilizar o mesmo transporte entre requisições HTTP de clientes concorrentes provoca colisão de identificadores JSON-RPC 2.0 e vazamento cruzado de contexto.

Adotamos, portanto, o padrão **Shared Server Factory** (`createIncidentMcpServer()`): uma função fábrica pura que cria um `McpServer` isolado e injeta todas as primitivas de negócio. No entrypoint CLI (`src/entrypoints/stdio.ts`), essa fábrica roda uma única vez para o processo filho; já no entrypoint Express (`src/entrypoints/http.ts`), ela é invocada a cada requisição `initialize` válida sem cabeçalho `Mcp-Session-Id`, vinculando o par `(server, transport)` a um UUID criptográfico em um mapa de sessões ativas. Como o SDK oficial publica *subpath exports* nativos em ESM (ex.: `@modelcontextprotocol/sdk/server/mcp.js`), configure `"type": "module"` no `package.json` e `"module": "NodeNext"` / `"moduleResolution": "NodeNext"` no `tsconfig.json` em ambos os pacotes do monorepo (`packages/incident-mcp-server` e `packages/ops-orchestrator`).

| Dimensão Arquitetural | Entrypoint Local (`StdioServerTransport`) | Entrypoint Remoto (`StreamableHTTPServerTransport`) |
| :--- | :--- | :--- |
| **Ciclo de Vida** | Subprocesso 1:1 iniciado pelo Host (IDE, Inspector, Back-end) | Serviço Express contínuo atendendo $K$ clientes simultâneos |
| **Gestão de Sessão** | Implícita pelo ciclo de vida dos pipes `stdin`/`stdout` | Explícita via cabeçalho `Mcp-Session-Id` + `Map<string, SessionEntry>` |
| **Higiene de Logs** | **Somente `stderr`** (`console.error`); `stdout` é exclusivo JSON-RPC | Logger JSON estruturado correlacionado por `sessionId` |
| **Perímetro de Rede** | Isolado ao processo do usuário local | Bearer *Service Token* (*timing-safe*), *Rate Limit* e validação `Host`/`Origin` |

### Entrypoint CLI (`stdio.ts`): Regra de Ouro do Canal `stdout`

No transporte `stdio`, o processo cliente lê cada linha emitida em `stdout` esperando mensagens JSON-RPC 2.0 válidas. Qualquer `console.log()` acidental injeta texto arbitrário no pipe, corrompe o *parser* do cliente e aborta o *handshake* imediatamente. Toda observabilidade local deve sair via `console.error` (`stderr`), acompanhada de *graceful shutdown* em `SIGINT`/`SIGTERM`:

```typescript
// packages/incident-mcp-server/src/entrypoints/stdio.ts
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import { createIncidentMcpServer } from '../server/create-server.js';

async function bootstrapStdio(): Promise<void> {
  const server = createIncidentMcpServer();
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error('[incident-mcp][stdio] Canal JSON-RPC pronto via stdin/stdout.');

  const shutdown = async (sig: string) => {
    console.error(`[incident-mcp][stdio] Encerrando por ${sig}...`);
    await server.close();
    process.exit(0);
  };
  process.on('SIGINT', () => void shutdown('SIGINT'));
  process.on('SIGTERM', () => void shutdown('SIGTERM'));
}
bootstrapStdio().catch((err) => { console.error('[incident-mcp][stdio] Erro fatal:', err); process.exit(1); });
```

### Entrypoint Remoto (`http.ts`): `StreamableHTTPServerTransport`, Sessões e TTL

O transporte **Streamable HTTP** unifica comandos JSON-RPC (`POST /mcp`), stream opcional de notificações via Server-Sent Events (`GET /mcp`) e encerramento explícito (`DELETE /mcp`) em uma única rota. Para operar em produção sem vazamento de memória ou vulnerabilidade a *DNS Rebinding*, implementamos quatro controles integrados: verificação estrita do cabeçalho `Host`, criação de sessão condicionada a `isInitializeRequest(req.body)`, limpeza imediata no callback `transport.onclose` e um coletor periódico para sessões ociosas ($T_{\text{idle}} = 15\text{ min}$):

```typescript
// packages/incident-mcp-server/src/entrypoints/http.ts
import express from 'express';
import { randomUUID } from 'node:crypto';
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { StreamableHTTPServerTransport } from '@modelcontextprotocol/sdk/server/streamableHttp.js';
import { isInitializeRequest } from '@modelcontextprotocol/sdk/types.js';
import { createIncidentMcpServer } from '../server/create-server.js';
import { createAuthAndRateLimitMiddleware } from '../security/auth-ratelimit.js';

interface SessionEntry { server: McpServer; transport: StreamableHTTPServerTransport; lastActivityMs: number; }
const SESSION_IDLE_TTL_MS = 15 * 60 * 1000;
const sessions = new Map<string, SessionEntry>();
const rpcErr = (msg: string, id: unknown = null) => ({ jsonrpc: '2.0', error: { code: -32000, message: msg }, id });

const app = express();
app.use(express.json({ limit: '1mb' }));
app.use('/mcp', (req, res, next) => {
  const allowed = new Set(['localhost:3100', '127.0.0.1:3100', process.env.PUBLIC_HOST ?? '']);
  if (!allowed.has(req.headers.host ?? '')) { res.status(403).json(rpcErr('Forbidden Host header')); return; }
  next();
});
app.use('/mcp', createAuthAndRateLimitMiddleware());

app.post('/mcp', async (req, res) => {
  const sessionId = req.headers['mcp-session-id'] as string | undefined;
  try {
    if (sessionId && sessions.has(sessionId)) {
      const entry = sessions.get(sessionId)!;
      entry.lastActivityMs = Date.now();
      await entry.transport.handleRequest(req, res, req.body);
      return;
    }
    if (!sessionId && isInitializeRequest(req.body)) {
      const server = createIncidentMcpServer();
      const transport = new StreamableHTTPServerTransport({
        sessionIdGenerator: () => randomUUID(),
        onsessioninitialized: (sid) => sessions.set(sid, { server, transport, lastActivityMs: Date.now() }),
      });
      transport.onclose = () => { if (transport.sessionId) sessions.delete(transport.sessionId); };
      await server.connect(transport);
      await transport.handleRequest(req, res, req.body);
      return;
    }
    res.status(400).json(rpcErr('Mcp-Session-Id inválido ou ausente.', req.body?.id ?? null));
  } catch (err) {
    console.error('[incident-mcp][http] Erro no POST /mcp:', err);
    if (!res.headersSent) res.status(500).json(rpcErr('Internal Server Error', req.body?.id ?? null));
  }
});

app.get('/mcp', async (req, res) => {
  const entry = sessions.get(String(req.headers['mcp-session-id'] ?? ''));
  if (!entry) { res.status(400).send('Mcp-Session-Id inválido.'); return; }
  entry.lastActivityMs = Date.now();
  await entry.transport.handleRequest(req, res);
});

app.delete('/mcp', async (req, res) => {
  const sid = String(req.headers['mcp-session-id'] ?? '');
  const entry = sessions.get(sid);
  if (!entry) { res.status(400).send('Mcp-Session-Id inválido.'); return; }
  await entry.transport.handleRequest(req, res);
  await entry.server.close();
  sessions.delete(sid);
});

setInterval(() => {
  const now = Date.now();
  for (const [sid, e] of sessions.entries()) {
    if (now - e.lastActivityMs > SESSION_IDLE_TTL_MS) { void e.transport.close(); void e.server.close(); sessions.delete(sid); }
  }
}, 60_000).unref();

const PORT = Number(process.env.PORT ?? 3100);
app.listen(PORT, '127.0.0.1', () => console.info(`[incident-mcp][http] http://127.0.0.1:${PORT}/mcp`));
```

---

<a id="hardening-resources-prompts-tools-auth-ratelimit"></a>
## 2. Hardening do Servidor: Resources, Prompts, Tools Zod, Service Token e Rate Limit

Com os transportes isolados, implementamos o núcleo funcional em `createIncidentMcpServer()`. Em vez de expor rotas CRUD genéricas com dezenas de colunas, modelamos capacidades semânticas orientadas à intenção operacional:

* **Resource Dinâmico (`ResourceTemplate`):** `runbook://services/{serviceId}` fornece manuais operacionais somente-leitura em Markdown, implementando o callback `list` para descoberta automática via `resources/list`.
* **Prompt Reutilizável (`/triage-incident`):** `registerPrompt('triage-incident', ...)` define um roteiro guiado validado por Zod (`argsSchema`) que instrui o LLM a consultar o *runbook* e o SLA antes de sugerir qualquer escalonamento.
* **Tools Tipadas com Zod e `annotations`:** `consultar_sla` declara `readOnlyHint: true` (execução automática segura), enquanto `escalonar_incidente` declara `readOnlyHint: false` e `destructiveHint: true` (efeito colateral crítico que exige aprovação humana no cliente). Erros de domínio (serviço desconhecido) retornam `{ isError: true }` para permitir autocorreção pelo modelo sem interromper a sessão JSON-RPC:

```typescript
// packages/incident-mcp-server/src/server/create-server.ts
import { McpServer, ResourceTemplate } from '@modelcontextprotocol/sdk/server/mcp.js';
import { z } from 'zod';

const SLA_CATALOG: Record<string, { serviceName: string; slaTarget: number; currentAvail: number; errorBudgetMin: number; onCallTeam: string }> = {
  'payments-api': { serviceName: 'Payments Gateway API', slaTarget: 99.95, currentAvail: 99.89, errorBudgetMin: 4.2, onCallTeam: 'sre-payments-oncall' },
  'auth-core': { serviceName: 'Core Identity & SSO', slaTarget: 99.99, currentAvail: 99.99, errorBudgetMin: 18.5, onCallTeam: 'iam-platform-oncall' },
};
const RUNBOOKS: Record<string, string> = {
  'payments-api': '# Runbook: payments-api\n1. Checar pool PostgreSQL (>85% indica contenção).\n2. Se errorBudgetMin < 10 e P99 > 1500ms, escalonar como SEV-1.',
  'auth-core': '# Runbook: auth-core\n1. Validar latência Redis e rotação JWKS antes de reiniciar pods.',
};

export function createIncidentMcpServer(): McpServer {
  const server = new McpServer({ name: 'incident-ops-mcp', version: '1.0.0' });

  server.registerResource(
    'service-runbook',
    new ResourceTemplate('runbook://services/{serviceId}', {
      list: async () => ({ resources: Object.keys(RUNBOOKS).map((id) => ({ uri: `runbook://services/${id}`, name: `Runbook — ${id}`, mimeType: 'text/markdown' })) }),
    }),
    { title: 'Runbook por Serviço', description: 'Procedimentos verificados de mitigação.', mimeType: 'text/markdown' },
    async (uri, { serviceId }) => {
      const body = RUNBOOKS[String(serviceId)];
      if (!body) throw new Error(`Runbook não encontrado para "${String(serviceId)}".`);
      return { contents: [{ uri: uri.href, mimeType: 'text/markdown', text: body }] };
    }
  );
  server.registerPrompt('triage-incident', {
    title: 'Triagem Estruturada de Incidente',
    description: 'Guia o agente pela leitura do runbook, checagem de SLA e decisão de escalonamento.',
    argsSchema: { serviceId: z.string().min(2).describe('Slug do serviço'), sintoma: z.string().min(5).describe('Resumo do alerta') },
  }, async ({ serviceId, sintoma }) => ({
    messages: [{ role: 'user', content: { type: 'text', text: `Triagem "${serviceId}" (${sintoma}): 1) Leia runbook://services/${serviceId}. 2) Execute consultar_sla. 3) Só proponha escalonar_incidente se SLA violado ou errorBudgetMin < 10.` } }],
  }));
  server.registerTool('consultar_sla', {
    title: 'Consultar SLA e Error Budget',
    description: 'Retorna disponibilidade atual, meta de SLA e minutos restantes de error budget.',
    inputSchema: { serviceId: z.string().min(2).describe('Identificador canônico do serviço') },
    annotations: { readOnlyHint: true, destructiveHint: false, idempotentHint: true, openWorldHint: false },
  }, async ({ serviceId }) => {
    const rec = SLA_CATALOG[serviceId];
    if (!rec) return { isError: true, content: [{ type: 'text', text: `Serviço "${serviceId}" não localizado.` }] };
    return { content: [{ type: 'text', text: JSON.stringify({ serviceId, ...rec, slaViolado: rec.currentAvail < rec.slaTarget }, null, 2) }] };
  });
  server.registerTool('escalonar_incidente', {
    title: 'Escalonar Incidente para Plantão SRE',
    description: 'Aciona o time de plantão e registra incidente oficial de produção.',
    inputSchema: { serviceId: z.string().min(2), severidade: z.enum(['SEV-1', 'SEV-2', 'SEV-3']), resumoTecnico: z.string().min(20).max(500) },
    annotations: { readOnlyHint: false, destructiveHint: true, idempotentHint: false, openWorldHint: true },
  }, async ({ serviceId, severidade, resumoTecnico }) => {
    const rec = SLA_CATALOG[serviceId];
    if (!rec) return { isError: true, content: [{ type: 'text', text: `Serviço "${serviceId}" desconhecido.` }] };
    const incidentId = `INC-${Date.now().toString().slice(-6)}`;
    console.error(`[AUDIT] Escalonamento ${incidentId} -> ${rec.onCallTeam} (${severidade})`);
    return { content: [{ type: 'text', text: JSON.stringify({ status: 'ESCALONADO', incidentId, serviceId, severidade, equipeAcionada: rec.onCallTeam, resumoTecnico }, null, 2) }] };
  });

  return server;
}
```

### Autenticação Timing-Safe e Rate Limiter por Janela Deslizante

Expor `/mcp` na rede sem controle de taxa transforma um *Agent Runaway Loop* em prejuízo financeiro imediato: um agente descontrolado disparando 200 chamadas por minuto eleva o custo de uma sessão típica de `US\$ 0,04` para dezenas de dólares antes que qualquer alerta de faturamento dispare. Nossa camada de segurança combina duas proteções no mesmo middleware Express:

1. **Bearer Service Token via SHA-256 + `crypto.timingSafeEqual`:** Comparações comuns com `===` sofrem ataques de canal lateral temporal (*timing attacks*). Aplicando *digest* SHA-256 de 32 bytes sobre ambos os tokens e iterando todos os candidatos sem saída antecipada (*short-circuit*), a verificação ocorre em tempo constante.
2. **Sliding-Window Rate Limiter por Token:** Janelas fixas dobram o limite na fronteira do minuto. A janela deslizante contabiliza exatamente os carimbos de tempo $\tau_i$ do cliente $k$ dentro do intervalo móvel $(t - \Delta t, t]$:

$$C_{\text{janela}}(k, t) = \left| \left\{ \tau_i \in H_k : t - \Delta t < \tau_i \le t \right\} \right| < L_{\max}$$

Quando $C_{\text{janela}}(k, t) \ge L_{\max}$, o servidor devolve **HTTP 429** com cabeçalho `Retry-After` calculado pela expiração da requisição mais antiga ($\lceil (\tau_{\min} + \Delta t - t) / 1000 \rceil$) e payload JSON-RPC `-32000`:

```typescript
// packages/incident-mcp-server/src/security/auth-ratelimit.ts
import type { Request, Response, NextFunction } from 'express';
import { createHash, timingSafeEqual } from 'node:crypto';

const sha256 = (value: string) => createHash('sha256').update(value, 'utf8').digest();
const verifyBearerToken = (provided: string, expectedList: string[]) => {
  const providedHash = sha256(provided);
  let valid = false;
  for (const c of expectedList) if (timingSafeEqual(providedHash, sha256(c))) valid = true;
  return valid;
};

export function createAuthAndRateLimitMiddleware(windowMs = 60_000, maxRequests = 30) {
  const hitsByTokenHash = new Map<string, number[]>(); // Chave = prefixo SHA-256 (nunca segredo em claro)
  return (req: Request, res: Response, next: NextFunction): void => {
    const tokens = (process.env.MCP_SERVICE_TOKENS ?? 'dev-incident-token-2026').split(',').map((s) => s.trim()).filter(Boolean);
    const token = /^Bearer\s+(.+)$/i.exec(req.headers.authorization ?? '')?.[1]?.trim();
    if (!token || !verifyBearerToken(token, tokens)) {
      res.status(401).json({ jsonrpc: '2.0', error: { code: -32000, message: 'Unauthorized: Bearer Token inválido.' }, id: req.body?.id ?? null });
      return;
    }

    const tokenKey = sha256(token).toString('hex').slice(0, 16);
    const now = Date.now();
    const recent = (hitsByTokenHash.get(tokenKey) ?? []).filter((ts) => ts > now - windowMs);
    if (recent.length >= maxRequests) {
      const retryAfter = Math.max(1, Math.ceil((recent[0]! + windowMs - now) / 1000));
      hitsByTokenHash.set(tokenKey, recent);
      res.setHeader('Retry-After', String(retryAfter));
      res.status(429).json({ jsonrpc: '2.0', error: { code: -32000, message: `Rate limit excedido (${maxRequests} req/${windowMs / 1000}s).` }, id: req.body?.id ?? null });
      return;
    }

    recent.push(now);
    hitsByTokenHash.set(tokenKey, recent);
    res.setHeader('X-RateLimit-Remaining', String(maxRequests - recent.length));
    next();
  };
}
```

---

<a id="etapa2-backend-orquestrador-client-llm"></a>
## 3. Etapa 2: Back-End Orquestrador (MCP Client + LLM) e Protocolo ReAct

Na Etapa 2 construímos a aplicação consumidora: um Back-End Node.js que atua como **MCP Host** conectando-se simultaneamente ao servidor remoto `incidentops` (via `StreamableHTTPClientTransport` com `Authorization: Bearer`) e a servidores auxiliares locais como `postgres` ou `filesystem` (via `StdioClientTransport`).

Conectar múltiplos servidores no mesmo agente introduz risco de **colisão de nomes de ferramentas** (dois servidores expondo `search` ou `query`). Resolvemos isso mantendo um **Tool Namespace Registry** (`serverName__originalToolName`, como `incidentops__consultar_sla` e `postgres__query`). O registro preserva os metadados `annotations` originais de cada servidor para aplicar uma política conservadora: **toda ferramenta que não declarar explicitamente `readOnlyHint: true`, ou que marcar `destructiveHint: true`, exige aprovação humana obrigatória**:

```typescript
// packages/ops-orchestrator/src/backend/mcp-hub.ts
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StdioClientTransport } from '@modelcontextprotocol/sdk/client/stdio.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

export type ServerConfig =
  | { name: string; transport: 'http'; url: string; bearerToken: string }
  | { name: string; transport: 'stdio'; command: string; args: string[] };
export interface RegisteredTool {
  namespacedName: string; serverName: string; originalName: string;
  description: string; inputSchema: Record<string, unknown>; requiresHumanApproval: boolean;
}

export class McpClientHub {
  private clients = new Map<string, Client>();
  private tools = new Map<string, RegisteredTool>();
  private resources: Array<{ serverName: string; uri: string; name: string }> = [];

  async connectServer(cfg: ServerConfig): Promise<void> {
    const client = new Client({ name: 'ops-orchestrator-host', version: '1.0.0' });
    const transport = cfg.transport === 'http'
      ? new StreamableHTTPClientTransport(new URL(cfg.url), { requestInit: { headers: { Authorization: `Bearer ${cfg.bearerToken}` } } })
      : new StdioClientTransport({ command: cfg.command, args: cfg.args });
    await client.connect(transport);
    this.clients.set(cfg.name, client);

    for (const t of (await client.listTools()).tools) {
      const namespacedName = `${cfg.name}__${t.name}`;
      const safeReadOnly = t.annotations?.readOnlyHint === true && t.annotations?.destructiveHint !== true;
      this.tools.set(namespacedName, {
        namespacedName, serverName: cfg.name, originalName: t.name,
        description: `[${cfg.name}] ${t.description ?? ''}`.trim(),
        inputSchema: (t.inputSchema as Record<string, unknown>) ?? { type: 'object', properties: {} },
        requiresHumanApproval: !safeReadOnly,
      });
    }
    try {
      const { resources } = await client.listResources();
      this.resources.push(...resources.map((r) => ({ serverName: cfg.name, uri: r.uri, name: r.name })));
    } catch { /* Servidores sem resources/list permanecem válidos */ }
  }

  getTool = (namespacedName: string) => this.tools.get(namespacedName);
  getCatalogSnapshot = () => ({ servers: [...this.clients.keys()], tools: [...this.tools.values()], resources: this.resources });

  async executeTool(namespacedName: string, args: Record<string, unknown>): Promise<string> {
    const entry = this.tools.get(namespacedName);
    const client = entry ? this.clients.get(entry.serverName) : undefined;
    if (!entry || !client) throw new Error(`Ferramenta indisponível: ${namespacedName}`);
    const res = await client.callTool({ name: entry.originalName, arguments: args });
    const text = (res.content as Array<{ type: string; text?: string }>).filter((b) => b.type === 'text').map((b) => b.text).join('\n');
    return res.isError ? `[TOOL_ERROR] ${text}` : text;
  }
}
```

### Loop ReAct com Streaming SSE e Gate de Confirmação Humana

O endpoint `POST /api/chat/stream` adapta o catálogo MCP para a especificação de *Function Calling* do LLM e conduz o loop **ReAct** (*Thought $\rightarrow$ Action $\rightarrow$ Observation*) emitindo eventos **Server-Sent Events (SSE)** em tempo real. Quando o modelo solicita uma tool sensível (`requiresHumanApproval: true`), o loop suspende a execução antes de invocar `client.callTool()`, emite `approval_required` com um `approvalId` único e aguarda `POST /api/chat/approve`. Se o operador rejeitar, uma observação explícita retorna ao modelo para que ele ajuste sua conclusão sem travar a sessão:

```typescript
// packages/ops-orchestrator/src/backend/react-agent.ts
import express from 'express';
import { randomUUID } from 'node:crypto';
import OpenAI from 'openai';
import { McpClientHub } from './mcp-hub.js';

const openai = new OpenAI();
const pendingApprovals = new Map<string, (approved: boolean) => void>();
const emitSse = (res: express.Response, event: string, data: unknown) => res.write(`event: ${event}\ndata: ${JSON.stringify(data)}\n\n`);
const waitForDecision = (id: string, ms = 120_000) => new Promise<boolean>((resolve) => {
  const timer = setTimeout(() => { pendingApprovals.delete(id); resolve(false); }, ms);
  pendingApprovals.set(id, (ok) => { clearTimeout(timer); pendingApprovals.delete(id); resolve(ok); });
});

export function createOrchestratorRouter(hub: McpClientHub): express.Router {
  const router = express.Router();
  router.get('/capabilities', (_req, res) => res.json(hub.getCatalogSnapshot()));
  router.post('/chat/approve', (req, res) => {
    const { approvalId, approved } = req.body as { approvalId: string; approved: boolean };
    const resolver = pendingApprovals.get(approvalId);
    if (!resolver) { res.status(404).json({ error: 'Aprovação expirada ou inexistente.' }); return; }
    resolver(Boolean(approved));
    res.json({ ok: true, approvalId, approved: Boolean(approved) });
  });

  router.post('/chat/stream', async (req, res) => {
    const { userMessage, maxSteps = 6 } = req.body as { userMessage: string; maxSteps?: number };
    res.setHeader('Content-Type', 'text/event-stream'); res.setHeader('Cache-Control', 'no-cache');
    const llmTools: OpenAI.Chat.Completions.ChatCompletionTool[] = hub.getCatalogSnapshot().tools.map((t) => ({
      type: 'function', function: { name: t.namespacedName, description: t.description, parameters: t.inputSchema },
    }));
    const messages: OpenAI.Chat.Completions.ChatCompletionMessageParam[] = [
      { role: 'system', content: 'Engenheiro SRE Assistente. Consulte SLA/logs antes de propor ações de impacto.' },
      { role: 'user', content: userMessage },
    ];
    try {
      for (let step = 1; step <= maxSteps; step++) {
        emitSse(res, 'step', { step, maxSteps });
        const resp = await openai.chat.completions.create({ model: 'gpt-4o', temperature: 0.1, messages, tools: llmTools });
        const msg = resp.choices[0]?.message;
        if (!msg) break;
        messages.push(msg);
        if (msg.content) emitSse(res, 'thought', { step, text: msg.content });
        if (!msg.tool_calls?.length) { emitSse(res, 'final_answer', { answer: msg.content ?? '' }); return; }

        for (const call of msg.tool_calls) {
          const toolName = call.function.name, args = JSON.parse(call.function.arguments || '{}') as Record<string, unknown>, meta = hub.getTool(toolName);
          emitSse(res, 'tool_requested', { step, toolName, args });
          let observation: string;
          if (meta?.requiresHumanApproval) {
            const approvalId = randomUUID();
            emitSse(res, 'approval_required', { approvalId, toolName, serverName: meta.serverName, originalTool: meta.originalName, args });
            observation = (await waitForDecision(approvalId)) ? await hub.executeTool(toolName, args) : '[REJECTED_BY_OPERATOR] Execução negada pelo operador.';
          } else {
            observation = await hub.executeTool(toolName, args);
          }
          emitSse(res, 'tool_result', { step, toolName, output: observation });
          messages.push({ role: 'tool', tool_call_id: call.id, content: observation });
        }
      }
      emitSse(res, 'final_answer', { answer: 'Orçamento de passos ReAct atingido.' });
    } catch (err) { emitSse(res, 'error', { message: err instanceof Error ? err.message : 'Erro interno.' }); } finally { res.end(); }
  });
  return router;
}
```

---

<a id="frontend-ui-confirmacao-humana"></a>
## 4. Front-End UI Reativa com Ferramentas Conectadas e Confirmação Humana

No Front-End React, transparência e controle precedem autonomia: ao abrir a consola, o usuário visualiza exatamente quais ferramentas e *resources* estão acoplados aos servidores MCP (distinguindo visualmente leitura automática de escrita destrutiva), acompanha cada iteração ReAct via stream SSE e recebe um diálogo explícito de auditoria com visualização *diff* (`+ chave: valor`) dos argumentos propostos antes que `client.callTool()` seja disparado no servidor:

```tsx
// packages/ops-orchestrator/src/frontend/IncidentOpsConsole.tsx
import React, { useEffect, useState } from 'react';

interface ToolBadge { namespacedName: string; requiresHumanApproval: boolean; description: string; }
interface ApprovalPrompt { approvalId: string; toolName: string; serverName: string; originalTool: string; args: Record<string, unknown>; }

export function IncidentOpsConsole() {
  const [tools, setTools] = useState<ToolBadge[]>([]);
  const [resources, setResources] = useState<Array<{ uri: string }>>([]);
  const [prompt, setPrompt] = useState('Analise payments-api (P99 em 2100ms) e verifique se devemos escalonar.');
  const [logs, setLogs] = useState<Array<{ title: string; body: string }>>([]);
  const [pending, setPending] = useState<ApprovalPrompt | null>(null);
  const [running, setRunning] = useState(false);

  useEffect(() => { fetch('/api/capabilities').then((r) => r.json()).then((d) => { setTools(d.tools ?? []); setResources(d.resources ?? []); }); }, []);

  async function runTriage(e: React.FormEvent) {
    e.preventDefault(); setLogs([]); setPending(null); setRunning(true);
    const res = await fetch('/api/chat/stream', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ userMessage: prompt }) });
    const reader = res.body!.getReader(), decoder = new TextDecoder();
    let buffer = '';
    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });
      const frames = buffer.split('\n\n'); buffer = frames.pop() ?? '';
      for (const frame of frames) {
        const ev = /^event:\s*(.+)$/m.exec(frame)?.[1]?.trim(), raw = /^data:\s*(.+)$/m.exec(frame)?.[1];
        if (!ev || !raw) continue;
        const data = JSON.parse(raw);
        if (ev === 'thought') setLogs((p) => [...p, { title: `Raciocínio (Passo ${data.step})`, body: data.text }]);
        if (ev === 'approval_required') setPending(data);
        if (ev === 'tool_result') setLogs((p) => [...p, { title: `Retorno: ${data.toolName}`, body: data.output }]);
        if (ev === 'final_answer') setLogs((p) => [...p, { title: 'Conclusão SRE', body: data.answer }]);
      }
    }
    setRunning(false);
  }

  async function decide(approved: boolean) {
    if (!pending) return;
    await fetch('/api/chat/approve', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ approvalId: pending.approvalId, approved }) });
    setPending(null);
  }

  return (
    <div className="mx-auto max-w-4xl space-y-4 p-6 text-slate-900">
      <div className="flex flex-wrap gap-2 rounded-lg border bg-white p-3">
        {tools.map((t) => (
          <span key={t.namespacedName} title={t.description} className={`rounded-full border px-3 py-1 text-xs font-medium ${t.requiresHumanApproval ? 'border-amber-400 bg-amber-50' : 'border-emerald-300 bg-emerald-50'}`}>
            {t.namespacedName} • {t.requiresHumanApproval ? 'Aprovação Humana' : 'Read-Only'}
          </span>
        ))}
        {resources.map((r) => <span key={r.uri} className="rounded-full border bg-slate-100 px-3 py-1 text-xs">{r.uri}</span>)}
      </div>
      <form onSubmit={runTriage} className="flex gap-2">
        <input value={prompt} onChange={(e) => setPrompt(e.target.value)} className="flex-1 rounded border px-3 py-2 text-sm" />
        <button disabled={running} className="rounded bg-slate-900 px-4 py-2 text-sm text-white disabled:opacity-50">{running ? 'Orquestrando...' : 'Executar Triagem'}</button>
      </form>
      {pending && (
        <div role="dialog" className="rounded-lg border-2 border-amber-500 bg-amber-50 p-4">
          <h3 className="font-bold text-amber-950">Confirmação Humana: {pending.serverName}/{pending.originalTool}</h3>
          <div className="mt-2 rounded bg-white p-3 font-mono text-xs">{Object.entries(pending.args).map(([k, v]) => <div key={k} className="text-emerald-800">+ {k}: {JSON.stringify(v)}</div>)}</div>
          <div className="mt-3 flex gap-3">
            <button onClick={() => void decide(true)} className="rounded bg-emerald-700 px-4 py-1.5 text-sm text-white">Aprovar Execução</button>
            <button onClick={() => void decide(false)} className="rounded bg-rose-700 px-4 py-1.5 text-sm text-white">Rejeitar</button>
          </div>
        </div>
      )}
      <div className="space-y-2">{logs.map((item, i) => <div key={i} className="rounded border bg-slate-50 p-3"><div className="text-xs font-bold uppercase text-slate-600">{item.title}</div><pre className="mt-1 whitespace-pre-wrap text-sm">{item.body}</pre></div>)}</div>
    </div>
  );
}
```

---

<a id="etapa3-validacao-multi-client-composicao"></a>
## 5. Etapa 3: Validação Multi-Client (MCP Inspector, Cursor) e Composição de MCPs

Com o servidor e a interface web concluídos, validamos a portabilidade real do protocolo testando o **exato mesmo código-fonte** da Etapa 1 em clientes independentes.

### Roteiro 1: Inspeção de Transporte Duplo no MCP Inspector e Teste de Rate Limit

O **MCP Inspector** (`npx @modelcontextprotocol/inspector`) audita contratos JSON-RPC diretamente sem consumir tokens de LLM:

```bash
npm run build --workspace=packages/incident-mcp-server
npx @modelcontextprotocol/inspector node packages/incident-mcp-server/dist/entrypoints/stdio.js
# Em outro terminal, subir Streamable HTTP protegido e conectar o Inspector:
MCP_SERVICE_TOKENS="prod-sre-token-99" PORT=3100 node packages/incident-mcp-server/dist/entrypoints/http.js
npx @modelcontextprotocol/inspector --transport http --server-url http://127.0.0.1:3100/mcp --header "Authorization: Bearer prod-sre-token-99"
```

No painel do Inspector, valide quatro cenários: (a) listar `runbook://services/payments-api` em **Resources**; (b) expandir o prompt `triage-incident` em **Prompts**; (c) invocar `consultar_sla` com um slug inexistente confirmando `isError: true`; e (d) validar os cabeçalhos de sessão e o disparo de HTTP 429 + JSON-RPC `-32000` ao exceder 30 requisições por minuto:

```http
POST /mcp HTTP/1.1
Host: 127.0.0.1:3100
Authorization: Bearer prod-sre-token-99
Content-Type: application/json

{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"probe","version":"1.0"}}}

---
HTTP/1.1 429 Too Many Requests
Retry-After: 47
Content-Type: application/json

{"jsonrpc":"2.0","error":{"code":-32000,"message":"Rate limit excedido (30 req/60s)."},"id":1}
```

### Roteiro 2: Composição Multi-MCP no Cursor / Windsurf

Em vez de transformar o `incident-ops` em um monolito que lê discos locais e acessa bancos SQL, compomos nosso servidor ao lado dos servidores oficiais `@modelcontextprotocol/server-postgres` (com usuário `SELECT`-only) e `@modelcontextprotocol/server-filesystem` dentro de `.cursor/mcp.json` (ou `~/.codeium/windsurf/mcp_config.json`):

```json
{
  "mcpServers": {
    "incident-ops": { "url": "http://127.0.0.1:3100/mcp", "headers": { "Authorization": "Bearer ${env:INCIDENT_MCP_TOKEN}" } },
    "postgres-observability": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://readonly_ai:${env:PG_RO_PASS}@127.0.0.1:5432/telemetry"] },
    "service-logs-fs": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "/var/log/payments-api"] }
  }
}
```

Com os três servidores compostos, um único comando do desenvolvedor no Cursor correlaciona os últimos *stack traces* de `/var/log/payments-api/error.log` (Filesystem MCP), contabiliza falhas HTTP 502 na tabela `payment_attempts` (Postgres MCP), lê `runbook://services/payments-api` e consulta o *error budget* via `consultar_sla` (IncidentOps MCP) antes de solicitar confirmação na IDE para executar `escalonar_incidente`.

### Checklist de Lançamento em Produção

| Camada | Controle Obrigatório | Critério de Aceite |
| :--- | :--- | :--- |
| **Transporte & Sessão** | `StreamableHTTPServerTransport` com TTL, `onclose` e validação `Host`/`Origin` | Zero vazamento de sessões após desconexão; HTTP 403 em *Host* não autorizado |
| **Auth & Privilégio** | Bearer Token via `timingSafeEqual` sobre SHA-256 + credenciais SQL `SELECT`-only | Segredos fora de logs; escopo mínimo por usuário/serviço |
| **Resiliência & Custos** | *Sliding-window* Rate Limiter + teto `maxSteps` no agente | Rajadas retornam HTTP 429 (`Retry-After`) + JSON-RPC `-32000` |
| **Segurança Semântica** | `Zod` estrito + `annotations` (`readOnlyHint` / `destructiveHint`) + gate UI | Nenhuma ação destrutiva executa sem aprovação humana explícita |
| **Portabilidade** | Mesma fábrica validada no Inspector, IDE e Web Host composto | Cobertura completa de casos válidos e retornos `isError: true` |

---

## Laboratório de Engenharia: Checklist de Hardening Full-Stack Antes do Deploy em Produção

### Anatomia do Caso

Fechar o ciclo de um servidor MCP em produção exige validar o comportamento de ponta a ponta sob falhas reais — não apenas no caminho feliz do `MCP Inspector`. Antes de liberar um MCP Server dual-transport (`stdio` + `Streamable HTTP`) para times e agentes autônomos, valide os quatro invariantes críticos de produção: isolamento de logs (`stderr` no modo `stdio`), propagação de `requestId` para auditoria, limite rígido de taxa por token e confirmação humana explícita (*Human-in-the-Loop*) para qualquer tool destrutiva ou financeira.

### Código-Chave Comentado

```typescript
export interface McpToolAuditEvent {
  requestId: string;
  actorId: string;
  toolName: string;
  transport: 'stdio' | 'streamable-http';
  durationMs: number;
  outcome: 'ok' | 'tool_error' | 'rate_limited' | 'denied_by_human';
}

export function logMcpAuditSafely(event: McpToolAuditEvent): void {
  // CRÍTICO: No transporte stdio, stdout é reservado exclusivamente ao JSON-RPC 2.0.
  // Toda telemetria estruturada deve sair exclusivamente por stderr!
  process.stderr.write(`${JSON.stringify({ ts: new Date().toISOString(), ...event })}\n`);
}
```

### Armadilhas de Produção e Trade-offs

- **Um único `console.log()` quebra o transporte `stdio`:** Qualquer texto impresso em `stdout` corrompe o framing JSON-RPC 2.0 e desconecta imediatamente clientes como Cursor, Claude Desktop ou MCP Inspector. Padronize o logger para escrever 100% em `process.stderr`.
- **Separação entre ferramentas `read` e `write`:** Exponha metadados/anotações claras (`readOnlyHint`, `destructiveHint`) nas tools para que o cliente e a interface web exijam confirmação explícita do usuário apenas nas mutações sensíveis, mantendo consultas ágeis e fluídas.

---

## Síntese do Módulo 03 e Ponte para o Módulo 04

Encerramos o **Módulo 03: MCP – Model Context Protocol** com uma arquitetura completa em produção: encapsulamos regras de negócio em uma fábrica única servida via `stdio` e `Streamable HTTP`, protegemos a borda com `Zod`, autenticação *timing-safe* e *Rate Limiting* em janela deslizante, construímos um Orquestrador multi-server com loop ReAct via SSE e interface *Human-in-the-Loop*, e validamos a composição multi-MCP no `MCP Inspector`, no Cursor e na aplicação Web.

O MCP fornece a **camada universal de conectividade e contratos** — ele padroniza como modelos enxergam recursos e acionam ferramentas com segurança. Contudo, observe o limite estrutural do nosso orquestrador da Etapa 2: o estado de espera `pendingApprovals` reside em um `Map` em memória volátil de processo único. Se o servidor Node reiniciar enquanto aguarda a aprovação do engenheiro de plantão, ou se a operação exigir subgrafos paralelos, persistência de longo prazo e retomada determinística horas depois, um simples laço `for` em memória torna-se frágil.

No **Módulo 04: Criação de Agentes Autônomos**, daremos esse próximo salto arquitetural: substituiremos o loop artesanal por **grafos de estado persistentes com LangGraph (`StateGraph`)**, *checkpointers* em banco de dados, interrupções nativas de aprovação humana (`interrupt()`), padrões avançados como *Plan-and-Execute* e *Reflection*, e sistemas multiagentes orquestrados sobre os mesmos servidores MCP construídos aqui.

### Documentações Oficiais de Referência (Sessão 3.8)

* [MCP Quickstart for Client Developers](https://modelcontextprotocol.io/quickstart/client) — *Complete LLM + MCP Client Loop Implementation*
* [MCP TypeScript SDK – Streamable HTTP Server Examples](https://github.com/modelcontextprotocol/typescript-sdk#streamable-http) — *Express + StreamableHTTPServerTransport Session Management*
* [MCP Inspector Tool Guide](https://modelcontextprotocol.io/docs/tools/inspector) — *Testing Both stdio and Remote HTTP Transports*
