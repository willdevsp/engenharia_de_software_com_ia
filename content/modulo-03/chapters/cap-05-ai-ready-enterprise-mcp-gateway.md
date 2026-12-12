---
id: "m03-s05"
title: "Sessão 3.5 — Transformando sua Empresa em um \"MCP\" (AI-Ready Enterprise)"
module: 3
session: "3.5"
slug: "cap-05-ai-ready-enterprise-mcp-gateway"
estimatedMinutes: 90
status: "reviewed"
subtopics:
  - "O Paradigma AI-Ready Enterprise e Exposição de Domínios Internos"
  - "Mapeando Domínios Corporativos via MCP: CRM, Billing, Suporte e Analytics"
  - "Arquitetura de MCP Gateway e Registry Interno Corporativo"
  - "Granularidade Semântica vs. Armadilha do Wrapper CRUD de 50 Campos"
  - "Governança de Catálogo, Versionamento e Context Budgeting na Empresa"
official_docs:
  - title: "MCP Server Design Best Practices"
    url: "https://modelcontextprotocol.io/docs/concepts/tools#best-practices"
    section: "Tool Definition, Semantic Descriptions & Granularity"
  - title: "MCP Core Architecture – Server Design & Composability"
    url: "https://modelcontextprotocol.io/docs/concepts/architecture"
    section: "Enterprise Integration Topologies"
media:
  audio_notebooklm: null
  video_url: "https://www.youtube.com/watch?v=48gjz4ZRHOk"
  videos:
    - title: "AI Gateway: como funciona o MCP Gateway?"
      channel: "Sensedia"
      url: "https://www.youtube.com/watch?v=48gjz4ZRHOk"
      language: "pt-BR"
    - title: "Como conectar o sistema da sua empresa ao Claude com MCP"
      channel: "BIX Tecnologia"
      url: "https://www.youtube.com/watch?v=NLJ4ruFpUKs"
      language: "pt-BR"
---

# Sessão 3.5: Transformando sua Empresa em um "MCP" (AI-Ready Enterprise)

> **Unidade 3 – Arquitetura Corporativa Orientada a Contexto**  
> **Foco de Engenharia:** Evolução do `AiGateway` de aplicação única (Sessão 2.6) para um **Plano de Contexto Corporativo** sobre MCP; fronteiras de domínio via *Bounded Contexts* de DDD (CRM, Billing, Suporte e Analytics); topologia de **MCP Gateway + Service Registry** com *allowlist* por persona e isolamento `domain__tool`; refatoração de wrappers CRUD de 50 campos em ferramentas semânticas; e governança matemática de *Context Budgeting*, versionamento e *Golden Prompts*.

---

## Introdução: Do Gateway de Aplicação ao Plano de Contexto Corporativo

Na **Sessão 2.6**, resolvemos a fronteira de **saída (*egress*)** da inferência em um back-end Node.js/TypeScript: a interface hexagonal `AiGateway` desacoplou controllers HTTP dos SDKs da OpenAI e do Gemini. Nas **Sessões 3.1 a 3.4**, exploramos o **Model Context Protocol (MCP)**, suas primitivas (`Resources`, `Tools`, `Prompts`) e a implementação com `@modelcontextprotocol/sdk`. Ao tentar escalar IA por toda a organização, porém, surge o gargalo inverso: os sistemas internos da empresa permanecem inacessíveis.

Sem uma camada corporativa unificada, colaboradores viram roteadores manuais de contexto — copiando um `customer_id` do CRM, cruzando uma fatura do Billing, checando chamados de Suporte e colando logs em um chatbot isolado. Quando times tentam automatizar isso sem protocolo padrão, recaem no acoplamento $N \times M$: cada agente ou plugin de IDE escreve conectores proprietários contra APIs REST internas distintas.

![Arquitetura AI-Ready Enterprise com MCP Gateway Corporativo e Granularidade Semântica](../assets/cap-05-enterprise-mcp-gateway-dominios.png)

O diagrama acima sintetiza a arquitetura de uma **AI-Ready Enterprise**. No topo, múltiplos consumidores (**IDE / Copilot**, **Agente Interno** e **App Corporativo**) conectam-se via JSON-RPC 2.0 a um plano de controle central: o **MCP Gateway / Registry Interno**. Abaixo, os domínios de negócio são encapsulados em servidores dedicados (**CRM Server**, **Billing Server**, **Suporte Server** e **Analytics Server**). Na base, a regra essencial de design contrapõe o anti-padrão **CRUD Cru (50 campos)** ao modelo ideal de **Tool Orientada à Intenção de Negócio**.

---

<a id="paradigma-ai-ready-enterprise-dominios"></a>
## 1. O Paradigma AI-Ready Enterprise e Exposição de Domínios Internos

### 1.1. Superando Chatbots Isolados e Integrações Ponto a Ponto

A maturidade de IA corporativa evolui em três estágios. No **Estágio 1 (Chatbots Isolados)**, interfaces conversacionais operam desconectadas do estado transacional, gerando o gargalo do *"humano no Ctrl+C/Ctrl+V"*. No **Estágio 2 (Integrações Ponto a Ponto)**, cada agente acopla schemas de *Function Calling* diretamente às APIs REST internas (Sessão 3.3), multiplicando manutenção. No **Estágio 3 (AI-Ready Enterprise)**, a empresa expõe suas capacidades por meio de um **Plano de Contexto MCP** reutilizável, complementar ao `AiGateway` da Sessão 2.6:

| Dimensão Arquitetural | Integrações Ponto a Ponto ($N \times M$) | `AiGateway` de Aplicação (Sessão 2.6) | Plano de Contexto MCP (Sessão 3.5) |
| :--- | :--- | :--- | :--- |
| **Direção do Desacoplamento** | Nenhuma; agente acopla LLM e API REST | *Egress* de inferência (OpenAI vs. Gemini) | *Ingress* de contexto entre Hosts e domínios internos |
| **Reuso Organizacional** | Zero; preso a um único repositório | Restrito ao back-end de uma aplicação | Universal para IDEs, agentes e apps corporativos |
| **Descoberta de Capacidades** | Estática em tempo de compilação | Lista fixa de `modes` no servidor HTTP | Dinâmica via `tools/list`, `resources/list` e `prompts/list` |
| **Linguagem de Contrato** | DTOs internos de banco/ERP vazados | Schemas Zod de chat/streaming SSE | Primitivas semânticas com *Ubiquitous Language* |

### 1.2. Bounded Contexts de DDD como Fronteiras de Servidores MCP

Consolidar toda a empresa em um único **Monolito Enterprise MCP Server** falha rapidamente por três razões: (1) **acoplamento organizacional** entre times com cadências distintas de deploy; (2) **colisão de Linguagem Ubíqua** — *"Conta"* no CRM significa relacionamento e *pipeline*, no Billing significa entidade fiscal/CNPJ, e no Analytics representa um `tenant_id` de eventos; e (3) **explosão do raio de impacto (*blast radius*)** caso uma falha em logs derrube operações financeiras.

Aplicando **Domain-Driven Design (DDD)**, cada **Bounded Context** maduro publica seu próprio servidor MCP, atuando como **Camada Anticorrupção (*Anti-Corruption Layer* – ACL)** sobre bancos relacionais ou ERPs legados. Colunas internas opacas (`tb_fat_nr_seq_01`) nunca atravessam a fronteira do protocolo.

### 1.3. Arquitetura Baseada em Capacidades (*Capability-Based Enterprise*)

Durante o *handshake* `initialize` da especificação **MCP Core Architecture**, servidor e cliente negociam capacidades (`resources`, `tools`, `prompts`). Em uma arquitetura orientada a capacidades, um agente de retenção combina na mesma sessão o contexto comercial do **CRM Server**, a adimplência do **Billing Server**, incidentes do **Suporte Server** e métricas de uso do **Analytics Server**, sem acoplamento direto entre esses sistemas.

---

<a id="mapeando-dominios-crm-billing-suporte-analytics"></a>
## 2. Mapeando Domínios Corporativos via MCP: CRM, Billing, Suporte e Analytics

### 2.1. Critério de Classificação: Resource vs. Tool vs. Prompt

Para evitar sobrecarga de ferramentas no LLM, distribua cada capacidade de domínio segundo o agente controlador da primitiva MCP:
- **Resources (Controlados pelo Host/Aplicação):** Dados somente leitura, determinísticos e endereçáveis por URI (`crm://...`, `billing://...`), anexados ao contexto sem exigir inferência de parâmetros complexos pelo modelo.
- **Tools (Controladas pelo Modelo/LLM):** Consultas filtráveis ou ações com efeitos colaterais validadas via JSON Schema, invocadas autonomamente pelo modelo.
- **Prompts (Controlados pelo Usuário):** Receitas padronizadas (*slash commands*) que combinam *Resources* e *Tools* em rituais auditáveis da organização.

### 2.2. Matriz Arquitetural dos Quatro Domínios Centrais

| Domínio (`MCP Server`) | **Resources** (URIs Somente Leitura) | **Tools** (Intenções de Negócio) | **Prompts** (Fluxos Padronizados) | Guardrails de Dados & PII |
| :--- | :--- | :--- | :--- | :--- |
| **CRM Server** (`crm__*`) | `crm://accounts/{accountId}/profile-360`<br>`crm://deals/{dealId}/timeline` | `consultar_historico_renovacao`<br>`registrar_nota_estrategica_conta` | `/preparar-qbr-conta`<br>`/resumir-risco-negociacao` | Ocultar CPF/RG; expor apenas cargo, nome corporativo e histórico comercial. |
| **Billing Server** (`billing__*`) | `billing://subscriptions/{accountId}/entitlements`<br>`billing://invoices/{invoiceId}/summary` | `emitir_nota_credito_fatura`<br>`diagnosticar_inadimplencia_assinatura` | `/auditar-divergencia-cobranca`<br>`/avaliar-upgrade-plano` | Proibir PAN/CVV e dados bancários; expressar valores em centavos inteiros + ISO-4217. |
| **Suporte Server** (`support__*`) | `support://tickets/{ticketId}/thread`<br>`support://runbooks/{serviceSlug}` | `buscar_runbook_por_sintoma`<br>`escalar_incidente_com_evidencias` | `/triagem-incidente-n2`<br>`/redigir-resposta-cliente` | Mascarar tokens `Bearer`, chaves de API e senhas coladas em tickets. |
| **Analytics Server** (`analytics__*`) | `analytics://tenants/{tenantId}/health-metrics`<br>`analytics://traces/{correlationId}/summary` | `diagnosticar_risco_churn`<br>`comparar_adocao_coortes` | `/postmortem-degradacao-tenant`<br>`/investigar-queda-conversao` | **Zero PII:** substituir e-mail/userId por `actorHash` HMAC e truncar IPs em `/16`. |

### 2.3. Projeções Seguras e Redação de PII no `Analytics Server`

Telemetria e logs de erro carregam alto risco de vazamento de PII e **Indirect Prompt Injection** (strings controladas por usuários finais dentro de stack traces). O servidor de Analytics aplica sanitização determinística na Camada Anticorrupção antes de responder via `ResourceTemplate` e `registerPrompt`:

```typescript
// src/domains/analytics/analytics-server.ts
import { createHmac } from "node:crypto";
import { McpServer, ResourceTemplate } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";

interface RawTelemetryEvent {
  eventId: string; userEmail: string; clientIp: string;
  feature: string; latencyMs: number; errorMessage?: string;
}

const HMAC_KEY = process.env.ANALYTICS_HMAC_KEY ?? "rotate-in-vault";

function sanitizeTelemetrySample(raw: RawTelemetryEvent) {
  const actorHash = createHmac("sha256", HMAC_KEY).update(raw.userEmail.toLowerCase()).digest("hex").slice(0, 12);
  const safeError = raw.errorMessage
    ?.replace(/Bearer\s+[A-Za-z0-9\-._~+/]+=*/gi, "Bearer [REDACTED]")
    .replace(/\b\d{3}\.\d{3}\.\d{3}-\d{2}\b/g, "[CPF_REDACTED]")
    .slice(0, 240);

  return {
    eventId: raw.eventId,
    actorHash: `usr_${actorHash}`,
    ipSubnet: `${raw.clientIp.split(".").slice(0, 2).join(".")}.0.0/16`,
    feature: raw.feature,
    latencyMs: raw.latencyMs,
    safeError,
  };
}

export function createAnalyticsMcpServer(): McpServer {
  const server = new McpServer({ name: "analytics-domain-server", version: "1.4.0" });

  server.registerResource(
    "tenant-health-metrics",
    new ResourceTemplate("analytics://tenants/{tenantId}/health-metrics", { list: undefined }),
    { title: "Saúde do Tenant (30d)", description: "Métricas agregadas e logs anonimizados sem PII.", mimeType: "application/json" },
    async (uri, { tenantId }) => {
      const projection = {
        tenantId: String(tenantId),
        windowDays: 30,
        activeSeatsRatio: 0.41,
        p95LatencyMs: 1380,
        errorRatePct: 2.84,
        anonymizedErrors: [sanitizeTelemetrySample({
          eventId: "evt_9912", userEmail: "maria.silva@cliente.com.br", clientIp: "187.45.22.109",
          feature: "checkout_api", latencyMs: 1420,
          errorMessage: "Timeout Bearer eyJhbGciOiJIUzI1NiJ9.abc CPF 123.456.789-00",
        })],
      };
      return { contents: [{ uri: uri.href, mimeType: "application/json", text: JSON.stringify(projection, null, 2) }] };
    }
  );

  server.registerPrompt(
    "postmortem-degradacao-tenant",
    {
      title: "Postmortem de Degradação por Tenant",
      description: "Cruza métricas anonimizadas e risco de churn sem expor dados pessoais.",
      argsSchema: z.object({
        tenantId: z.string().describe("ID canônico do tenant (ex.: tnt_acme)"),
        janelaHoras: z.string().default("24").describe("Janela retrospectiva em horas"),
      }),
    },
    ({ tenantId, janelaHoras }) => ({
      messages: [{
        role: "user",
        content: {
          type: "text",
          text: `Leia analytics://tenants/${tenantId}/health-metrics, execute analytics__diagnosticar_risco_churn nas últimas ${janelaHoras}h e sintetize sintoma, hipótese técnica e risco de renovação sem PII.`,
        },
      }],
    })
  );

  return server;
}
```

---

<a id="arquitetura-mcp-gateway-registry-interno"></a>
## 3. Arquitetura de MCP Gateway e Registry Interno Corporativo

### 3.1. Configs Descentralizadas vs. Plano de Controle Centralizado

Manter arquivos `mcp.json` locais espalhados pelas IDEs dos desenvolvedores e pelos repositórios de agentes cria **deriva de configuração**, proliferação de *Shadow MCP Servers*, exposição de segredos em texto plano e ausência total de auditoria. A solução corporativa substitui conexões ponto a ponto por um **MCP Gateway + Service Registry Interno** consumido via `Streamable HTTP`:

| Critério Operacional | Topologia Descentralizada (`mcp.json`) | MCP Gateway + Service Registry Centralizado |
| :--- | :--- | :--- |
| **Endpoint nos Clientes** | $K$ URLs e tokens replicados por estação | Endpoint único (`https://mcp.empresa.internal/mcp`) |
| **Catálogo e Descoberta** | Manual em wikis desatualizadas | **Service Registry** vivo com *health checks* e *owner* |
| **Visibilidade de Tools** | Irrestrita; toda IDE vê todas as tools | **Allowlist dinâmica por persona** em `tools/list` |
| **Colisão de Nomes** | `buscar_cliente` colide entre CRM e Billing | **Namespace determinístico** (`crm__...`, `billing__...`) |
| **Telemetria e Schema** | Logs fragmentados ou inexistentes | Rastreamento único (`correlationId`, latência, schema hash) |

### 3.2. Os Quatro Pilares do MCP Gateway Corporativo

Alinhado ao bloco central do diagrama de abertura (**MCP Gateway / Registry Interno**), o plano de controle executa quatro funções essenciais (preparando a fronteira para OAuth 2.1, Rate Limiting e WAF na **Sessão 3.6**):
1. **Service Registry Interno:** Inventaria servidores aprovados (`crm`, `billing`, `support`, `analytics`), URLs `Streamable HTTP`, equipe proprietária, versão e estado operacional.
2. **Allowlisting Dinâmico por Persona:** Em `tools/list`, o Gateway filtra capacidades conforme o perfil (`backend-sre` recebe `support__*` e `analytics__*`, nunca escrita financeira). Esse **Princípio do Menor Contexto** reduz erro operacional e consumo de tokens.
3. **Isolamento de Namespace (`domain__tool`):** Na agregação, o Gateway prefixa cada ferramenta com `<domain>__` (compatível com regex `[a-zA-Z0-9_-]+` dos provedores de LLM). No `tools/call`, remove o prefixo e roteia para o upstream correto via `Client` + `StreamableHTTPClientTransport`.
4. **Telemetria e Governança de Schema:** Registra `correlationId`, `persona`, `namespace`, `tool`, `durationMs` e `isError`, detectando *schema drift* em servidores upstream antes que cheguem aos Hosts.

### 3.3. Implementação do Roteador/Agregador MCP Gateway em TypeScript

Para encaminhar JSON Schemas dinâmicos dos upstreams sem redefini-los manualmente com Zod no Gateway, usamos a classe de baixo nível `Server` (`@modelcontextprotocol/sdk/server/index.js`) combinada a `ListToolsRequestSchema` e `CallToolRequestSchema`:

```typescript
// src/gateway/mcp-enterprise-gateway.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";
import { CallToolRequestSchema, ListToolsRequestSchema } from "@modelcontextprotocol/sdk/types.js";

export type DomainNamespace = "crm" | "billing" | "support" | "analytics";
export type EnterprisePersona = "backend-sre" | "finops-analyst" | "retention-agent";

export interface RegisteredDomainServer {
  namespace: DomainNamespace; endpointUrl: string; ownerTeam: string; status: "active" | "degraded";
}

const SERVICE_REGISTRY: RegisteredDomainServer[] = [
  { namespace: "crm", endpointUrl: "http://crm-mcp.internal:4001/mcp", ownerTeam: "revops-eng", status: "active" },
  { namespace: "billing", endpointUrl: "http://billing-mcp.internal:4002/mcp", ownerTeam: "payments-core", status: "active" },
  { namespace: "support", endpointUrl: "http://support-mcp.internal:4003/mcp", ownerTeam: "cx-platform", status: "active" },
  { namespace: "analytics", endpointUrl: "http://analytics-mcp.internal:4004/mcp", ownerTeam: "data-plat", status: "active" },
];

const PERSONA_ALLOWLIST: Record<EnterprisePersona, ReadonlyArray<string>> = {
  "backend-sre": ["support__*", "analytics__*"],
  "finops-analyst": ["billing__*", "crm__consultar_historico_renovacao"],
  "retention-agent": ["crm__*", "billing__diagnosticar_inadimplencia_assinatura", "analytics__diagnosticar_risco_churn"],
};

function isAllowed(persona: EnterprisePersona, namespacedTool: string): boolean {
  return (PERSONA_ALLOWLIST[persona] ?? []).some((rule) =>
    rule.endsWith("*") ? namespacedTool.startsWith(rule.slice(0, -1)) : rule === namespacedTool
  );
}

export class EnterpriseMcpGateway {
  private readonly upstreams = new Map<DomainNamespace, Client>();

  async connectUpstreams(registry = SERVICE_REGISTRY): Promise<void> {
    await Promise.all(
      registry.filter((e) => e.status === "active").map(async (entry) => {
        const client = new Client({ name: "enterprise-mcp-gateway", version: "1.0.0" }, { capabilities: {} });
        await client.connect(new StreamableHTTPClientTransport(new URL(entry.endpointUrl)));
        this.upstreams.set(entry.namespace, client);
      })
    );
  }

  createSessionServer(persona: EnterprisePersona, correlationId: string): Server {
    const gateway = new Server({ name: "ai-ready-enterprise-gateway", version: "1.0.0" }, { capabilities: { tools: {} } });

    gateway.setRequestHandler(ListToolsRequestSchema, async () => {
      const aggregated = [];
      for (const [ns, client] of this.upstreams.entries()) {
        const { tools } = await client.listTools();
        for (const tool of tools) {
          const namespacedName = `${ns}__${tool.name}`;
          if (!isAllowed(persona, namespacedName)) continue;
          aggregated.push({ ...tool, name: namespacedName, description: `[${ns.toUpperCase()}] ${tool.description ?? ""}`.trim() });
        }
      }
      return { tools: aggregated };
    });

    gateway.setRequestHandler(CallToolRequestSchema, async (req) => {
      const fullName = req.params.name;
      if (!isAllowed(persona, fullName)) {
        return { isError: true, content: [{ type: "text", text: `Acesso negado para persona '${persona}' em '${fullName}'.` }] };
      }
      const sepIdx = fullName.indexOf("__");
      const ns = (sepIdx > 0 ? fullName.slice(0, sepIdx) : "") as DomainNamespace;
      const upstreamTool = sepIdx > 0 ? fullName.slice(sepIdx + 2) : "";
      const client = this.upstreams.get(ns);
      if (!client || !upstreamTool) {
        return { isError: true, content: [{ type: "text", text: `Destino inválido ou indisponível para '${fullName}'.` }] };
      }

      const start = performance.now();
      const result = await client.callTool({ name: upstreamTool, arguments: req.params.arguments ?? {} });
      console.info(JSON.stringify({ event: "mcp_gateway_call", correlationId, persona, ns, tool: upstreamTool, durationMs: Math.round(performance.now() - start), isError: Boolean(result.isError) }));
      return result;
    });

    return gateway;
  }
}
```

Se o time de `payments-core` migrar o **Billing Server** de um ERP legado para um novo serviço TypeScript por trás do mesmo contrato MCP, apenas o registro no `SERVICE_REGISTRY` muda — IDEs, agentes e apps corporativos seguem intactos.

---

<a id="granularidade-semantica-vs-crud-50-campos"></a>
## 4. Granularidade Semântica vs. Armadilha do Wrapper CRUD de 50 Campos

### 4.1. Por Que Geradores Automáticos OpenAPI-to-MCP Falham em Produção

Converter cegamente uma especificação OpenAPI/Swagger corporativa em ferramentas MCP gera quatro falhas graves em produção (destacadas em **MCP Server Design Best Practices**):
1. ***Schema Token Bloat*:** 40 endpoints CRUD com DTOs inchados consomem de $18.000$ a $39.000$ tokens no prompt de sistema antes da primeira mensagem do usuário.
2. **Alucinação de Parâmetros Internos:** O modelo não consegue deduzir `gl_cost_center_id`, `proration_mode` ou `tax_jurisdiction_code` a partir de *"estorne US\$ 120 da fatura do cliente Acme"* e acaba inventando códigos.
3. **Latência *Multi-Round-Trip*:** Concluir uma operação via CRUD exige encadear 5–6 chamadas (`GET /customers` $\rightarrow$ `GET /invoices` $\rightarrow$ `POST /credit-notes` $\rightarrow$ `PATCH /invoices`), somando $1{,}5\text{ s}$–$4\text{ s}$ por turno e risco de estado parcial em falhas intermediárias.
4. **Quebra de Invariantes de Domínio:** Regras de alçada, cálculo fiscal e idempotência são delegadas a um gerador probabilístico em vez de código determinístico.

### 4.2. Antes (Anti-Padrão): O Wrapper CRUD de 50 Campos

```typescript
// ANTI-PADRÃO: Wrapper CRUD gerado de OpenAPI/Swagger (~1.450 tokens de schema para 1 única tool)
server.registerTool(
  "billing_post_v1_internal_invoice_adjustments",
  {
    description: "Calls POST /v1/internal/invoices/adjustments.",
    inputSchema: z.object({
      cust_ext_ref: z.string(), org_subsidiary_code: z.string(), inv_uuid: z.string(),
      adj_type_flag: z.enum(["CR", "DB", "WO", "PR"]), gross_amount_minor: z.number().int(),
      net_amount_minor: z.number().int(), tax_jurisdiction_code: z.string(),
      tax_override_pct: z.number().optional(), gl_account_segment_1: z.string(),
      gl_cost_center_id: z.string(), proration_mode: z.enum(["NONE", "DAILY", "EXACT_SECOND"]),
      effective_epoch_ms: z.number(), currency_iso_num: z.number().int(), idempotency_hash: z.string(),
      // ... +36 campos internos de ERP (ledger_batch_id, fx_spot_rate, sap_doc_type, fiscal_period_lock, etc.)
    }),
  },
  async (rawDto) => {
    const res = await fetch("http://legacy-erp.internal/v1/internal/invoices/adjustments", { method: "POST", body: JSON.stringify(rawDto) });
    return { content: [{ type: "text", text: await res.text() }] };
  }
);
```

### 4.3. Depois (Padrão Ideal): Tools Coesas Orientadas à Intenção de Negócio

Na modelagem **AI-Ready**, expomos ações alinhadas à intenção do operador, usando `.describe()` semântico, `ToolAnnotations` (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`), invariantes no servidor e orientação acionável via `isError: true`:

```typescript
// src/domains/billing/semantic-tools.ts
import { createHash } from "node:crypto";
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";

const MAX_AUTONOMOUS_CREDIT_CENTS = 50_000; // Teto autônomo: USD 500.00

export function registerBillingSemanticTools(server: McpServer, billing: BillingDomainService) {
  server.registerTool(
    "emitir_nota_credito_fatura",
    {
      title: "Emitir Nota de Crédito em Fatura",
      description:
        "Emite nota de crédito para fatura em aberto ou paga, resolvendo impostos, GL e idempotência no ERP. " +
        "Valores acima de USD 500.00 (50000 centavos) exigem aprovação humana e são bloqueados.",
      inputSchema: z.object({
        invoiceId: z.string().regex(/^inv_[a-zA-Z0-9]+$/).describe("ID da fatura (ex.: inv_2026_8841)."),
        amountCents: z.number().int().positive().describe("Crédito líquido em centavos inteiros (12000 = USD 120.00)."),
        reasonCode: z.enum(["sla_downtime", "duplicate_charge", "commercial_goodwill"]).describe("Código auditável do motivo."),
        justification: z.string().min(12).max(300).describe("Evidência factual ou ID do ticket de SLA."),
      }),
      annotations: { readOnlyHint: false, destructiveHint: false, idempotentHint: true, openWorldHint: false },
    },
    async ({ invoiceId, amountCents, reasonCode, justification }) => {
      if (amountCents > MAX_AUTONOMOUS_CREDIT_CENTS) {
        return {
          isError: true,
          content: [{ type: "text", text: `Valor (${amountCents} centavos) excede o teto autônomo de USD 500.00. Acione o prompt '/auditar-divergencia-cobranca' para aprovação FinOps.` }],
        };
      }
      const invoice = await billing.findInvoiceWithAccount(invoiceId);
      if (!invoice) {
        return { isError: true, content: [{ type: "text", text: `Fatura '${invoiceId}' inexistente. Consulte billing://invoices/{invoiceId}/summary.` }] };
      }
      if (amountCents > invoice.refundableBalanceCents) {
        return { isError: true, content: [{ type: "text", text: `Saldo estornável insuficiente: disponível ${invoice.refundableBalanceCents} centavos.` }] };
      }

      const idempotencyKey = createHash("sha256").update(`${invoice.id}:${amountCents}:${reasonCode}:${invoice.cycleMonth}`).digest("hex");
      const creditNote = await billing.issueCreditNote({ invoice, amountCents, reasonCode, justification, idempotencyKey });
      return {
        content: [{ type: "text", text: JSON.stringify({ creditNoteId: creditNote.id, creditedAmountCents: amountCents, currency: invoice.currency }, null, 2) }],
      };
    }
  );

  server.registerTool(
    "diagnosticar_risco_churn",
    {
      title: "Diagnosticar Risco de Churn da Conta",
      description: "Diagnóstico composto read-only cruzando queda de uso, faturas vencidas, tickets P1 e renovação no CRM.",
      inputSchema: z.object({
        accountId: z.string().describe("ID canônico da conta (ex.: acc_acme)."),
        lookbackDays: z.number().int().min(7).max(90).default(30).describe("Janela em dias (7 a 90)."),
      }),
      annotations: { readOnlyHint: true, destructiveHint: false, idempotentHint: true, openWorldHint: false },
    },
    async ({ accountId, lookbackDays }) => {
      const report = await billing.computeChurnDiagnosis(accountId, lookbackDays);
      return { content: [{ type: "text", text: JSON.stringify(report, null, 2) }] };
    }
  );
}
```

> **Regra de Confiança em `ToolAnnotations`:** Embora `readOnlyHint: true` instrua IDEs e Hosts a dispensarem pop-ups de confirmação em leituras como `diagnosticar_risco_churn`, a especificação MCP determina que *annotations* são apenas dicas de UX — limites financeiros (`MAX_AUTONOMOUS_CREDIT_CENTS`) e controle de acesso pertencem sempre ao código do servidor.

### 4.4. Comparativo Direto de Engenharia

| Propriedade | Wrapper CRUD Cru (50 Campos) | Tool Semântica Orientada à Intenção |
| :--- | :--- | :--- |
| **Consumo por Tool no Contexto** | $\sim 1.200$–$1.800$ tokens | $\sim 200$–$280$ tokens |
| **Round-Trips por Tarefa** | $4$ a $7$ chamadas encadeadas | $1$ a $2$ chamadas coesas |
| **Risco de Alucinação** | Alto (colunas ERP/GL opacas) | Mínimo (Zod estreito + `.describe()`) |
| **Invariantes & Recuperação** | Delegadas ao LLM; erros HTTP `422` crus | Garantidas no servidor; `isError: true` orientativo |

---

<a id="governanca-catalogo-versionamento-context-budgeting"></a>
## 5. Governança de Catálogo, Versionamento e Context Budgeting na Empresa

### 5.1. Modelagem Matemática do Orçamento de Contexto (*Context Budgeting*)

Cada ferramenta retornada por `tools/list` ocupa tokens da janela $W_{\max}$ em **todos** os turnos do agente. Expor ferramentas em excesso degrada a precisão de seleção (*Lost in the Middle*) e multiplica o custo por chamada. Para uma persona $\mathcal{P}$ com servidores autorizados $\mathcal{S}_{\mathcal{P}}$ e ferramentas filtradas $\mathcal{T}_{s,\mathcal{P}}$, definimos o orçamento de tokens de ferramentas $T_{\text{tools}}(\mathcal{P})$:

$$T_{\text{tools}}(\mathcal{P}) = \sum_{s \in \mathcal{S}_{\mathcal{P}}} \sum_{t \in \mathcal{T}_{s,\mathcal{P}}} \Big(\tau_{\text{meta}}(t) + \tau_{\text{schema}}(t)\Big)$$

onde $\tau_{\text{meta}}(t)$ conta tokens do nome e da descrição e $\tau_{\text{schema}}(t)$ conta tokens do JSON Schema. Limitamos a **Pressão de Orçamento de Ferramentas** $\rho_{\text{tools}}(\mathcal{P})$ a um teto $\beta_{\text{tools}} \in [0{,}10;\; 0{,}15]$ sobre a capacidade útil restante da janela:

$$\rho_{\text{tools}}(\mathcal{P}) = \frac{T_{\text{tools}}(\mathcal{P})}{W_{\max} - T_{\text{sys}} - T_{\text{hist}} - T_{\text{out\_res}}} \leq \beta_{\text{tools}}$$

Sobre $N_{\text{turnos}}$ execuções mensais, média de $k$ *round-trips* por tarefa, payload médio $\bar{T}_{\text{payload}}$ e tarifa de entrada $p_{\text{in}}$ por $1\text{M}$ de tokens, o custo mensal de contexto de entrada resulta em:

$$C_{\text{mensal}} = N_{\text{turnos}} \cdot k \cdot \left(\frac{T_{\text{tools}}(\mathcal{P}) + \bar{T}_{\text{payload}}}{10^6}\right) \cdot p_{\text{in}}$$

Considere $N_{\text{turnos}} = 30.000$ tarefas/mês a US\$ 2,50 por $1\text{M}$ de tokens de entrada:
- **Catálogo CRUD sem Gateway:** $4$ domínios $\times 15$ tools $\times 650$ tokens $= 39.000$ tokens de schema por turno. Com $\bar{T}_{\text{payload}} = 4.000$ tokens e $k = 5$ round-trips, o custo mensal alcança $30.000 \cdot 5 \cdot 0{,}043 \cdot 2{,}50 =$ **US\$ 16.125,00**/mês.
- **Gateway com Allowlist + Granularidade Semântica:** $8$ tools semânticas $\times 240$ tokens $= 1.920$ tokens ($95{,}1\%$ menos overhead), $\bar{T}_{\text{payload}} = 2.080$ tokens e $k = 1{,}4$ round-trips médios, reduzindo o custo para $30.000 \cdot 1{,}4 \cdot 0{,}004 \cdot 2{,}50 =$ **US\$ 420,00**/mês (**97,4% de economia**).

### 5.2. Versionamento de Capacidades e Depreciação Sem Quebrar IDEs

Como os consumidores de um servidor MCP são modelos operando em IDEs e agentes distribuídos sem deploy sincronizado, o **Service Registry** deve aplicar evolução controlada:
1. **Evolução Compatível (*Minor*):** Somente novos campos opcionais com `.default(...)` no Zod ou ajustes de `.describe()`, mantendo o identificador da ferramenta.
2. **Quebra de Contrato (*Major*):** Publicar um sufixo explícito (ex.: `crm__consultar_conta_360_v2`) preservando a `v1` em **Dual-Run** por 60–90 dias.
3. **Sinalização e Sunset:** Marcar `description` da `v1` com `[DEPRECATED - migrar para v2]`, emitir alerta discreto em `_meta` e só descomissionar `v1` quando a telemetria `mcp_gateway_call` registrar zero usos por 14 dias consecutivos.

### 5.3. Golden Prompts Registry e Evals de Seleção de Ferramentas

Evoluindo o registro SHA-256 da Sessão 2.6, o **Golden Prompts Registry** versiona tanto os `Prompts` MCP corporativos quanto as descrições das `Tools`. Antes de promover qualquer alteração no catálogo, um pipeline de CI executa **Tool-Selection Evals** sobre 30–50 intenções reais da persona exigindo $\text{PassRate}_{\text{tool}} \geq 0{,}95$ na escolha correta da ferramenta/argumentos e conformidade com $\rho_{\text{tools}}(\mathcal{P}) \leq \beta_{\text{tools}}$.

### 5.4. Checklist de Prontidão Organizacional (*AI-Ready Enterprise*)

1. **Fronteira DDD:** Cada servidor MCP encapsula um único *Bounded Context* com equipe dona e SLA no Registry.
2. **Granularidade Semântica:** Zero wrappers CRUD de tabela/OpenAPI; toda tool reflete intenção de negócio com `.describe()` e `ToolAnnotations`.
3. **Projeção Limpa:** `Resources` e `Tools` mascaram PII, CPFs, tokens e segredos na Camada Anticorrupção.
4. **Orçamento Aprovado:** Cada persona respeita $\rho_{\text{tools}}(\mathcal{P}) \leq 0{,}15$ (meta $< 4.000$ tokens de schema).
5. **Erros Acionáveis:** Violações retornam `isError: true` com próximo passo claro para autorrecuperação do agente.
6. **Telemetria Unificada:** Todas as chamadas passam pelo Gateway emitindo `correlationId`, `persona`, `ns`, `tool` e `durationMs`.
7. **Golden Evals em CI:** Nenhuma descrição de tool ou prompt corporativo vai à produção sem passar no *Golden Dataset*.

---

## Laboratório de Engenharia: Empacotamento e Publicação de MCP Server em Registry NPM Privado

### Anatomia do Caso

Quando um servidor MCP corporativo (ex.: `@empresa/mcp-billing-tools`) precisa ser distribuído com segurança para centenas de desenvolvedores (rodando via `npx` em IDEs como Cursor/VS Code ou em pipelines de CI), copiar pastas manualmente ou clonar repositórios quebra governança e versionamento. A solução corporativa padrão é empacotar o MCP Server como um **pacote NPM privado com binário executável (`bin`)**, publicado em registry interno (GitHub Packages, Artifactory ou Verdaccio) com versionamento semântico (SemVer) e autenticação por token de escopo.

### Código-Chave Comentado

Configuração de `package.json` pronta para distribuição privada via `npx`:

```json
{
  "name": "@acme/mcp-billing-server",
  "version": "1.2.0",
  "type": "module",
  "private": false,
  "bin": {
    "acme-mcp-billing": "./dist/index.js"
  },
  "files": ["dist", "README.md"],
  "publishConfig": {
    "registry": "https://npm.pkg.github.com",
    "access": "restricted"
  },
  "scripts": {
    "build": "tsc",
    "prepublishOnly": "npm run build"
  }
}
```

Cabeçalho obrigatório no entry point `src/index.ts` (compilado para `dist/index.js`) e configuração `.npmrc` no cliente:

```typescript
#!/usr/bin/env node
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import { createBillingMcpServer } from './server.js';

const server = createBillingMcpServer();
const transport = new StdioServerTransport();
await server.connect(transport);
```

### Armadilhas de Produção e Trade-offs

- **Esquecer o shebang `#!/usr/bin/env node` ou permissão executável:** Sem o shebang no topo do arquivo compilado `dist/index.js`, o comando `npx @acme/mcp-billing-server` falha ao iniciar no Linux/macOS.
- **Vazamento acidental para o NPM público:** Defina sempre `publishConfig.registry` apontando para o registry privado e `"access": "restricted"`, além de configurar `.npmrc` com escopo `@acme:registry=...` para impedir publicação acidental no registry público.
- **Pinning de versão nas IDEs:** Em ambientes regulados, fixe `@acme/mcp-billing-server@1.2.0` em vez de `@latest` na configuração MCP dos hosts para evitar mudanças inesperadas de schema de tools.

---

## Resumo Técnico, Documentações Oficiais e Ponte para a Sessão 3.6

1. **Plano de Contexto:** O MCP Gateway complementa o `AiGateway` (Sessão 2.6) desacoplando IDEs, agentes e apps corporativos dos sistemas internos.
2. **Domínios via DDD:** CRM, Billing, Suporte e Analytics expõem `Resources`, `Tools` e `Prompts` independentes, com redação de PII na fronteira.
3. **MCP Gateway + Service Registry:** Unifica descoberta, aplica *allowlist* por persona, isola namespaces (`domain__tool`) e centraliza telemetria.
4. **Semântica vs. CRUD de 50 Campos:** Ferramentas orientadas à intenção (`emitir_nota_credito_fatura`, `diagnosticar_risco_churn`) eliminam alucinação de campos e protegem invariantes.
5. **Context Budgeting & Ciclo de Vida:** Limitar $T_{\text{tools}}(\mathcal{P})$, versionar em *dual-run* e validar *Golden Prompts* mantém custo e precisão previsíveis.

### Documentações Oficiais de Referência
* [MCP Server Design Best Practices](https://modelcontextprotocol.io/docs/concepts/tools#best-practices) — *Tool Definition, Semantic Descriptions & Granularity*.
* [MCP Core Architecture – Server Design & Composability](https://modelcontextprotocol.io/docs/concepts/architecture) — *Enterprise Integration Topologies*.

### Ponte para a Sessão 3.6: Segurança e Governança em MCPs
Ao centralizar CRM, Billing, Suporte e Analytics atrás de um único **MCP Gateway**, criamos tanto a espinha dorsal da **AI-Ready Enterprise** quanto o perímetro mais crítico da rede corporativa. Na implementação desta sessão, assumimos uma `persona` confiável e agentes cooperativos. Na **Sessão 3.6 (*Segurança e Governança em MCPs*)**, blindaremos essa fronteira com **OAuth 2.1 e propagação de identidade *On-Behalf-Of* (OBO/RBAC)** para impedir privilégios de *super-admin*, **Rate Limiting por token e Circuit Breakers** contra *Agent Runaway Loops*, e um **WAF para MCP** focado em neutralizar **Indirect Prompt Injection**, SSRF, SQL Injection e exfiltração de dados.
