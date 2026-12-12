---
id: "m03-s03"
title: "Sessão 3.3 — MCPs vs. Tools Tradicionais (Function Calling Proprietário)"
module: 3
session: "3.3"
slug: "cap-03-mcp-vs-function-calling-tradicional"
estimatedMinutes: 85
status: "reviewed"
subtopics:
  - "Anatomia das Tools Tradicionais e Acoplamento ao Provedor"
  - "Desacoplamento em Nível de Processo e Rede com MCP"
  - "Descoberta Dinâmica (tools/list) vs. Injeção Estática de Schemas"
  - "Versionamento Independente, Portabilidade e Custo de Contexto"
  - "Framework de Decisão Arquitetural: Quando Usar Function Calling vs. MCP"
official_docs:
  - title: "MCP Concepts – Tools & Dynamic Discovery"
    url: "https://modelcontextprotocol.io/docs/concepts/tools"
    section: "Discovery (tools/list) vs Invocation (tools/call)"
  - title: "MCP Architecture – Design Principles"
    url: "https://modelcontextprotocol.io/docs/concepts/architecture"
    section: "Composability and Host Isolation"
media:
  audio_notebooklm: null
  video_url: "https://www.youtube.com/watch?v=WT2XOYFOcmM"
  videos:
    - title: "FDE Engenharia de Requisitos e IA | MCP Não É Sua Arquitetura de IA"
      channel: "Nil Alisson"
      url: "https://www.youtube.com/watch?v=WT2XOYFOcmM"
      language: "pt-BR"
    - title: "Pare de errar em MCP e Skills"
      channel: "Rocketseat"
      url: "https://www.youtube.com/watch?v=rnGpl_pHhYU"
      language: "pt-BR"
---

# Sessão 3.3: MCPs vs. Tools Tradicionais (Function Calling Proprietário)

> **Unidade 1 – Decisão Arquitetural em Sistemas de IA**  
> **Foco de Engenharia:** Ao evoluir de protótipos isolados para plataformas com múltiplos agentes, provedores de LLM e IDEs, escolher entre **Function Calling tradicional** e **Model Context Protocol (MCP)** torna-se uma decisão estrutural de fronteiras de processo, governança de credenciais, ciclo de deploy e economia de tokens.

---

## Introdução: Além da Sintaxe de Ferramentas

No Módulo 02 (Sessões 2.2 e 2.3), vimos como os SDKs de **OpenAI**, **Anthropic** e **Google Gemini** declaram contratos JSON Schema para *tool calling* e saídas estruturadas. Nas Sessões 3.1 e 3.2, estudamos como o **MCP** resolve a matriz $N \times M$ via JSON-RPC 2.0, a tríade **Host–Client–Server** e os transportes `stdio` e `Streamable HTTP`.

Surge uma dúvida recorrente entre engenheiros: **se o LLM continua usando seu mecanismo nativo de *Function Calling* para decidir qual ferramenta chamar, por que — e exatamente quando — introduzir um servidor MCP?**

![Comparativo Arquitetural entre Tools Tradicionais Acopladas e MCP Desacoplado](../assets/cap-03-function-calling-acoplado-vs-mcp.png)

O diagrama sintetiza essa dicotomia. À esquerda, **Tools Tradicionais Acopladas** confinam schemas JSON fixos e implementação local no **Monólito do Agente**, ligados por acoplamento rígido a um único provedor. À direita, o **MCP Desacoplado em Rede/Processo** isola capacidades em servidores especializados (**Banco de Dados**, **Repositórios / Git**, **APIs Corporativas**), permitindo que clientes diversos (`OpenAI`, `Anthropic`, `Gemini`, `Cursor`, `Web Apps`) descubram (`tools/list`) e invoquem (`tools/call`) ferramentas em *runtime*. A matriz na base resume o trade-off: simplicidade inicial contra escala e reúso.

---

<a id="anatomia-tools-tradicionais-acoplamento"></a>
## 1. Anatomia das Tools Tradicionais e Acoplamento ao Provedor

Para decidir com rigor quando manter ou substituir *Function Calling* proprietário, precisamos examinar o que vive dentro de um agente acoplado diretamente ao SDK de um provedor.

### 1.1. A Dualidade Interna do Monólito do Agente

Toda *tool* agêntica combina duas partes inseparáveis em tempo de execução:
1. **Interface Declarativa (Schema):** Nome, descrição semântica e contrato `JSON Schema` enviados no payload HTTP ao LLM.
2. **Implementação Imperativa (Handler):** O código TypeScript/Python que consulta o PostgreSQL, aciona um gateway de pagamento ou lê arquivos locais quando o modelo solicita a chamada.

Na abordagem clássica do Módulo 02, **ambas as metades residem no mesmo repositório, no mesmo processo e no mesmo ciclo de deploy do agente**. O orquestrador envia um array estático `tools[]`, recebe a intenção estruturada, resolve o nome em um `switch` local, executa o *handler* em memória e devolve o resultado na iteração seguinte.

### 1.2. Divergência entre Provedores: OpenAI, Anthropic e Gemini

Cada fornecedor impõe um dialeto próprio para declarar parâmetros, parsear argumentos e correlacionar IDs de retorno. Observe a mesma ferramenta `buscar_pedido(pedidoId)` nos três SDKs estudados nas Sessões 2.2 e 2.3:

```typescript
import { Type } from '@google/genai';

// 1) OpenAI Chat Completions (`strict: true` dentro de `function`)
const openAiChatTool = {
  type: 'function' as const,
  function: {
    name: 'buscar_pedido',
    description: 'Consulta status e valor de um pedido pelo identificador.',
    strict: true,
    parameters: {
      type: 'object',
      properties: { pedidoId: { type: 'string' } },
      required: ['pedidoId'],
      additionalProperties: false
    }
  }
};
// Na Responses API (Sessão 2.2), `name`, `description` e `parameters` ficam na raiz do item.

// 2) Anthropic (@anthropic-ai/sdk): usa `input_schema` em vez de `parameters`
const anthropicTool = {
  name: 'buscar_pedido',
  description: 'Consulta status e valor de um pedido pelo identificador.',
  input_schema: {
    type: 'object' as const,
    properties: { pedidoId: { type: 'string' } },
    required: ['pedidoId'],
    additionalProperties: false
  }
};

// 3) Google Gemini (@google/genai): usa `functionDeclarations` e enum `Type`
const geminiTool = {
  functionDeclarations: [{
    name: 'buscar_pedido',
    description: 'Consulta status e valor de um pedido pelo identificador.',
    parameters: {
      type: Type.OBJECT,
      properties: { pedidoId: { type: Type.STRING } },
      required: ['pedidoId']
    }
  }]
};
```

No caminho de retorno (*tool output*), a divergência continua nas chaves de correlação e no formato do histórico:

| Dimensão | OpenAI Chat Completions | OpenAI Responses API | Anthropic Messages API | Google Gemini (`@google/genai`) |
| :--- | :--- | :--- | :--- | :--- |
| **Schema** | `function.parameters` | `parameters` (raiz) | `input_schema` (raiz) | `functionDeclarations[].parameters` |
| **Bloco de Saída** | `message.tool_calls[i]` | `output[i]` (`function_call`) | `content[i]` (`tool_use`) | `functionCalls[i]` / `functionCall` |
| **Argumentos** | String JSON (`JSON.parse`) | String JSON (`JSON.parse`) | Objeto já parseado (`input`) | Objeto já parseado (`args`) |
| **Correlação** | `tool_call_id` (`call_...`) | `call_id` (`call_...`) | `tool_use_id` (`toolu_...`) | `name` (e `id` opcional) |
| **Retorno** | `role: 'tool'` | `function_call_output` | `role: 'user'` (`tool_result`) | `functionResponse` em `parts` |
| **Restrição** | `strict: true` veta `.optional()` | Aceita `previous_response_id` | Preservar `signature` (2.2) | Subconjunto de JSON Schema |

### 1.3. Os Três Eixos de Acoplamento e o Imposto de Reimplementação

Mesmo isolando dialetos atrás de um *Adapter* `AiGateway` (Sessão 2.6), ferramentas tradicionais acumulam **três passivos arquiteturais**:

1. **Acoplamento de Dialeto:** Tradutores internos precisam acompanhar regras específicas de cada SDK (`strict: true`, `signature` de *Extended Thinking*, `Type.OBJECT`).
2. **Acoplamento de Runtime e Segredos:** Como o *handler* roda no processo do agente, o serviço de chat importa drivers de banco (`pg`, `prisma`), SDKs externos e segredos críticos (`DATABASE_URL`, chaves de ERP). Uma falha na ferramenta ameaça toda a API do agente.
3. **Imposto de Reimplementação ($N \times M$):** Se a empresa opera um agente web (Node.js + OpenAI), um bot no Slack (Python + Claude) e desenvolvedores no Cursor, a lógica de `buscar_pedido` fica presa ao primeiro repositório. Cada novo consumidor exige duplicar schemas e handlers ou construir APIs REST e conectores dedicados.

> **Regra Central:** *Function Calling* proprietário resolve **como o LLM aciona código no próprio processo**. Ele **não resolve** compartilhamento seguro, padronizado e portável de capacidades entre múltiplos agentes, equipes e IDEs.

---

<a id="desacoplamento-processo-rede-mcp"></a>
## 2. Desacoplamento em Nível de Processo e Rede com MCP

O MCP dissolve o monólito ao inserir uma fronteira explícita de **processo de sistema operacional** (`stdio`) ou de **rede** (`Streamable HTTP`) entre o orquestrador (**Host + Client**) e o executor da capacidade (**MCP Server**).

### 2.1. Separação Física: Orquestrador vs. Executor

Segundo o guia *MCP Architecture – Design Principles*, o aplicativo conectado ao LLM não embute mais drivers corporativos nem regras de acesso direto:
- **Host / Client:** Gerencia histórico, prompts, adaptação de schemas para o LLM alvo (`OpenAI`, `Anthropic`, `Gemini`), aprovações humanas (*Human-in-the-Loop*) e conexões 1:1 com servidores via JSON-RPC 2.0.
- **MCP Server:** Processo ou serviço isolado focado em **um único domínio** (PostgreSQL, Git/GitHub, ERP), expondo `Tools`, `Resources` e `Prompts` sem conhecer qual LLM ou UI está consumindo sua interface.

### 2.2. Quatro Garantias da Fronteira de Processo e Rede

1. **Contenção de Raio de Explosão (*Blast Radius Isolation*):** Ferramentas com Playwright/Chromium ou bibliotecas C++ de OCR são propensas a *memory leaks* e crashes nativos (`SIGSEGV`). No monólito, um crash derruba o servidor de chat e corta streams SSE ativos (Sessão 2.6). Em um servidor MCP isolado (`stdio` ou container HTTP), apenas o processo filho ou *pod* cai; o *Client* detecta `EOF` ou HTTP `503` e devolve erro controlado ao LLM sem afetar o Host.
2. **Isolamento de Host e Privilégio Mínimo (*Host Isolation*):** Na especificação oficial, servidores não inspecionam uns aos outros nem acessam a memória do Host. O `github-mcp` nunca vê as credenciais do `postgres-mcp`, e nenhum servidor recebe acesso irrestrito ao histórico ou a segredos de outros domínios.
3. **Stacks Poliglotas:** Como o fio condutor é JSON-RPC 2.0 sobre UTF-8, um orquestrador em **TypeScript** consome simultaneamente servidores em **Python** (`pandas`, modelos ML), **Go** (infraestrutura) e **Java/.NET** (legado corporativo).
4. **Componibilidade Horizontal (*Composability*):** O mesmo Host combina servidores independentes (**Banco de Dados**, **Repositórios / Git**, **APIs Corporativas** no diagrama) apenas registrando seus endpoints — sem código de integração cruzada entre servidores.

### 2.3. Quadro Comparativo Estrutural

| Critério | Tools Tradicionais (Acopladas) | MCP Desacoplado (`stdio` / `Streamable HTTP`) |
| :--- | :--- | :--- |
| **Fronteira de Execução** | Mesmo heap e event loop do agente | Processo separado (`stdio`) ou rede (`HTTP/SSE`) |
| **Descoberta de Schemas** | Estática (arrays no código do agente) | Dinâmica em *runtime* (`tools/list`) |
| **Stack Tecnológica** | Restrita à linguagem do agente | **Poliglota** (Host TS + servers Python, Go, Rust) |
| **Raio de Explosão** | Total: crash/OOM derruba a API | Contido: falha isola-se no processo/container |
| **Escopo de Credenciais** | Concentradas no processo do agente | Segregadas por servidor (*Least Privilege*) |
| **Latência por Chamada** | Sub-milissegundo ($\approx 0{,}01\text{–}0{,}1\text{ ms}$) | IPC local ($\approx 1\text{–}5\text{ ms}$) ou HTTP ($\approx 10\text{–}40\text{ ms}$) |
| **Portabilidade** | Nula entre apps e IDEs | Imediata (Cursor, Claude Desktop, App próprio) |
| **Ciclo de Deploy** | Acoplado ao deploy do agente | Independente por servidor de domínio |

---

<a id="descoberta-dinamica-vs-injecao-estatica"></a>
## 3. Descoberta Dinâmica (`tools/list`) vs. Injeção Estática de Schemas

A diferença operacional mais marcante entre *Function Calling* tradicional e MCP está em **quando e como** o catálogo de ferramentas é conhecido pelo orquestrador.

### 3.1. Introspecção, Invocação e Hot-Reload no Protocolo

De acordo com *MCP Concepts – Tools*, o protocolo divide o ciclo de vida em descoberta e execução:

1. **Descoberta (`tools/list`):** Após o *handshake* `initialize` (Sessão 3.1), o Client solicita `tools/list` (com suporte opcional a paginação via `cursor` / `nextCursor`). O servidor devolve `name`, `description`, `inputSchema` (JSON Schema padrão) e **`annotations`** opcionais (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) para orientar travas de confirmação na UI.
2. **Invocação (`tools/call`):** O Client envia `{ name, arguments }`. Falhas de regra de negócio retornam dentro do resultado com `isError: true` e descrição em `content[]`, permitindo autocorreção pelo LLM no turno seguinte sem derrubar o canal JSON-RPC.
3. **Hot-Reload (`notifications/tools/list_changed`):** Servidores que anunciam `capabilities: { tools: { listChanged: true } }` emitem essa notificação (sem `id`) sempre que permissões ou ferramentas mudam em tempo de execução — por exemplo, após login OAuth ou troca de *feature flag*. O Client reconsulta `tools/list` e atualiza o LLM **sem reiniciar nem reimplantar o Host**.

```json
// Descoberta em runtime (Client -> Server -> Client)
{ "jsonrpc": "2.0", "id": 2, "method": "tools/list", "params": {} }

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [{
      "name": "consultar_fatura",
      "description": "Retorna status, vencimento e valor em centavos de uma fatura.",
      "inputSchema": {
        "type": "object",
        "properties": { "faturaId": { "type": "string", "pattern": "^FAT-[0-9]{6}$" } },
        "required": ["faturaId"],
        "additionalProperties": false
      },
      "annotations": { "readOnlyHint": true, "idempotentHint": true }
    }]
  }
}

// Push notification indicando alteração no catálogo sem redeploy do Host
{ "jsonrpc": "2.0", "method": "notifications/tools/list_changed" }
```

### 3.2. Comparativo TypeScript: Switch Monolítico vs. Loop Dinâmico MCP

Compare abaixo os dois modelos implementando o mesmo agente financeiro em TypeScript:

**Padrão A — Monólito Estático com OpenAI SDK (Schemas Fixos + `switch`):**

```typescript
import OpenAI from 'openai';
import { Pool } from 'pg';

const openai = new OpenAI();
const pgPool = new Pool({ connectionString: process.env.BILLING_DATABASE_URL });

const STATIC_TOOLS: OpenAI.Chat.Completions.ChatCompletionTool[] = [{
  type: 'function',
  function: {
    name: 'consultar_fatura',
    description: 'Busca fatura por ID no banco financeiro.',
    parameters: {
      type: 'object',
      properties: { faturaId: { type: 'string' } },
      required: ['faturaId'],
      additionalProperties: false
    }
  }
}];

async function executeLocalTool(name: string, rawArgs: string): Promise<string> {
  const args = JSON.parse(rawArgs) as Record<string, string>;
  switch (name) {
    case 'consultar_fatura': {
      const { rows } = await pgPool.query('SELECT id, status, amount_cents FROM invoices WHERE id = $1', [args.faturaId]);
      return JSON.stringify(rows[0] ?? { error: 'Fatura não encontrada' });
    }
    default:
      throw new Error(`Ferramenta desconhecida: ${name}`);
  }
}

export async function runMonolithicAgent(userPrompt: string) {
  const messages: OpenAI.Chat.Completions.ChatCompletionMessageParam[] = [{ role: 'user', content: userPrompt }];
  for (let turn = 0; turn < 5; turn++) {
    const res = await openai.chat.completions.create({ model: 'gpt-4o-mini', messages, tools: STATIC_TOOLS });
    const msg = res.choices[0].message;
    messages.push(msg);
    if (!msg.tool_calls?.length) return msg.content ?? '';

    for (const call of msg.tool_calls) {
      if (call.type !== 'function') continue;
      messages.push({ role: 'tool', tool_call_id: call.id, content: await executeLocalTool(call.function.name, call.function.arguments) });
    }
  }
  throw new Error('Limite de iterações excedido');
}
```

**Padrão B — Loop Dinâmico Orientado a MCP (Descoberta via `listTools` + Despacho Genérico):**

```typescript
import OpenAI from 'openai';
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { ToolListChangedNotificationSchema } from '@modelcontextprotocol/sdk/types.js';

const openai = new OpenAI();

export class McpDynamicOrchestrator {
  private cachedTools: OpenAI.Chat.Completions.ChatCompletionTool[] = [];

  constructor(private readonly mcpClient: Client) {
    this.mcpClient.setNotificationHandler(ToolListChangedNotificationSchema, async () => {
      await this.refreshCatalog();
    });
  }

  async refreshCatalog(): Promise<void> {
    const { tools } = await this.mcpClient.listTools();
    // Ordenação alfabética preserva o prefixo KV-Cache entre turnos (Sessão 2.4)
    this.cachedTools = [...tools]
      .sort((a, b) => a.name.localeCompare(b.name))
      .map((t) => ({
        type: 'function' as const,
        function: {
          name: t.name,
          description: t.description ?? '',
          parameters: t.inputSchema as Record<string, unknown>
        }
      }));
  }

  async run(userPrompt: string): Promise<string> {
    if (this.cachedTools.length === 0) await this.refreshCatalog();
    const messages: OpenAI.Chat.Completions.ChatCompletionMessageParam[] = [{ role: 'user', content: userPrompt }];

    for (let turn = 0; turn < 5; turn++) {
      const res = await openai.chat.completions.create({ model: 'gpt-4o-mini', messages, tools: this.cachedTools });
      const msg = res.choices[0].message;
      messages.push(msg);
      if (!msg.tool_calls?.length) return msg.content ?? '';

      for (const call of msg.tool_calls) {
        if (call.type !== 'function') continue;
        const args = JSON.parse(call.function.arguments) as Record<string, unknown>;
        const rpc = await this.mcpClient.callTool({ name: call.function.name, arguments: args });
        messages.push({ role: 'tool', tool_call_id: call.id, content: JSON.stringify(rpc.content) });
      }
    }
    throw new Error('Limite de iterações excedido');
  }
}
```

No Padrão B, o orquestrador não importa `pg`, não conhece `BILLING_DATABASE_URL` e não mantém nenhum `switch`. Novas ferramentas publicadas pelo time financeiro aparecem automaticamente no próximo `tools/list`.

> **Atenção ao KV-Cache (Sessão 2.4):** Como `tools[]` compõe o prefixo inicial do contexto, mutar o catálogo no meio de uma conversa via `notifications/tools/list_changed` invalida o *Prompt Caching* daquele ponto em diante. Acione atualizações dinâmicas apenas em transições reais de permissão ou ambiente — nunca a cada turno — e preserve sempre a ordenação determinística (`.sort()`).

---

<a id="versionamento-portabilidade-custo-contexto"></a>
## 4. Versionamento Independente, Portabilidade e Custo de Contexto

O desacoplamento via MCP transforma o fluxo de entrega entre times, mas traz um trade-off financeiro e cognitivo severo caso os catálogos cresçam sem controle.

### 4.1. Versionamento Independente e CI/CD Desacoplado

Em plataformas de IA multi-equipe, o ganho organizacional é imediato: o squad de **Dados** mantém `analytics-mcp-server` com testes e pipeline próprios. Otimizações de query, correções de bug e adições opcionais em `inputSchema` vão ao ar sem abrir *Pull Requests* nos repositórios consumidores. Para não quebrar prompts e *evals* em produção, aplique **SemVer rigoroso**: adições opcionais são compatíveis em *runtime*, enquanto renomeações ou novos campos obrigatórios exigem versionamento e janela de depreciação.

### 4.2. Portabilidade *Write-Once, Run-Everywhere*

Um mesmo servidor MCP roda sem alterações em clientes distintos:
- **IDEs (Cursor / Windsurf):** Engenheiros consultam schemas, logs e faturas diretamente no editor.
- **Clientes Desktop (Claude Desktop):** Analistas operam ferramentas de negócio com auditoria unificada.
- **QA (MCP Inspector):** Validação interativa de contratos JSON Schema antes do deploy.
- **App Web / Back-end:** O orquestrador próprio consome o mesmo servidor usando OpenAI, Anthropic ou Gemini.

### 4.3. O Custo Oculto: *Token Bloat* e *Tool Explosion*

A facilidade de conectar $S = 6$ servidores MCP (GitHub, Jira, Slack, Postgres, Stripe, Datadog) cria uma armadilha clássica: injetar $M = 100$ ferramentas simultaneamente no contexto. Ao contrário de APIs REST, **no LLM você paga em dinheiro, latência e acurácia por TODA ferramenta declarada no prompt em TODA iteração do loop**, mesmo pelas 98% que não serão acionadas.

Modelando o custo estático de definições por turno, onde cada ferramenta $j \in \{1, \dots, M\}$ soma $\tau_{\text{meta}}(j)$ tokens de nome/descrição e $\tau_{\text{schema}}(j)$ tokens de JSON Schema:

$$T_{\text{tools}} = \sum_{j=1}^{M} \left( \tau_{\text{meta}}(j) + \tau_{\text{schema}}(j) \right) \approx M \cdot \bar{\tau}_{\text{tool}}$$

Em um loop com $K$ turnos por tarefa e $Q$ tarefas mensais, o volume bruto de tokens consumido apenas por schemas é:

$$N_{\text{tools,mês}} = Q \cdot K \cdot T_{\text{tools}} = Q \cdot K \cdot M \cdot \bar{\tau}_{\text{tool}}$$

Com fator efetivo de cache miss $\alpha_{\text{miss}} \in (0, 1]$ (em que $\alpha_{\text{miss}} = 1$ sem cache e $\alpha_{\text{miss}} \approx 0{,}25$ com alto *hit rate* em *Prompt Caching*) e preço de entrada $P_{\text{in}}$ por milhão de tokens:

$$C_{\text{tools,mês}} = \frac{N_{\text{tools,mês}}}{10^6} \cdot P_{\text{in}} \cdot \alpha_{\text{miss}}$$

Um cenário realista ilustra o risco:
- Com $M = 100$ ferramentas e média $\bar{\tau}_{\text{tool}} = 320$ tokens, cada chamada carrega **$T_{\text{tools}} = 32.000$ tokens fixos** antes mesmo da pergunta do usuário.
- Em $K = 5$ turnos, são $160.000$ tokens de schemas por tarefa. A uma tarifa de referência de US\$ 3,00 por milhão de tokens de entrada ($P_{\text{in}} = 3{,}00$) e $\alpha_{\text{miss}} = 1$, cada tarefa custa **US\$ 0,48 só em definições de ferramentas** — totalizando **US\$ 48.000,00/mês** para $Q = 100.000$ tarefas, além de elevar o $\text{TTFT}$ de *prefill* e causar *selection confusion* (erros de escolha quando dezenas de ferramentas concorrem na atenção do modelo).

### 4.4. Quatro Mitigações contra *Tool Explosion*

1. **Filtragem Semântica (*Tool RAG*):** Indexe os embeddings de `(name + description)` obtidos via `tools/list` em memória ($< 5\text{ ms}$); a cada requisição, envie ao LLM apenas as **Top-$k$** ($k \in [6, 12]$) ferramentas relevantes, reduzindo $T_{\text{tools}}$ em $85\%\text{–}92\%$.
2. **Carregamento Preguiçoso (*Lazy Tool Loading*):** Exponha um catálogo mínimo com um *meta-tool* (ex.: `habilitar_modulo_mcp(dominio)`) que injeta schemas especializados sob demanda.
3. **Granularidade Orientada à Intenção:** Evite mapear endpoints CRUD granulares 1:1; consolide 12 ações cruas em 2 ferramentas de negócio coesas (tema central da Sessão 3.5).
4. **Prefixo Estável + Prompt Caching:** Ordene deterministicamente o subconjunto ativo no início da requisição para obter $50\%\text{–}90\%$ de desconto nos turnos $2 \dots K$.

---

<a id="framework-decisao-arquitetural"></a>
## 5. Framework de Decisão Arquitetural: Quando Usar Function Calling vs. MCP

Tratar toda função simples como um servidor MCP gera burocracia operacional gratuita; manter integrações corporativas presas em `tools[]` locais multiplica o custo de manutenção.

### 5.1. Matriz de Decisão por Cenário Real

| Cenário | Escolha Recomendada | Justificativa | Anti-Padrão a Evitar |
| :--- | :--- | :--- | :--- |
| **MVP / 1 único agente isolado** | **Function Calling Local** | Zero infraestrutura extra; depuração no mesmo *stack trace*. | Criar 4 servidores MCP antes de validar o produto. |
| **Ações de estado de UI / Canvas** | **Function Calling Local** | Exige latência $< 2\text{ ms}$ e acesso direto ao estado em memória. | Trafegar mutações de componentes visuais via RPC remoto. |
| **Helper exclusivo de um pipeline** | **Function Calling Local** | Usa objetos/transações efêmeras daquela requisição (ex.: `emit_verdict`). | Expor funções internas privadas como microserviços MCP. |
| **Banco, CRM, ERP ou Git corporativo** | **MCP Server Dedicado** | Reúso imediato em Web, Slack e Cursor com RBAC e auditoria únicos. | Replicar schemas SQL e senhas em cada repositório de agente. |
| **Runtime pesado / Stack diferente** | **MCP Server Dedicado** | Contém *blast radius* (Playwright/OCR) e isola Python/Go de um Host TS. | Embutir headless browser ou bindings C++ na API SSE principal. |
| **Plataforma multi-time** | **MCP Server Dedicado** | Squad dono do domínio evolui e publica sem depender do time de IA. | Bloquear ferramentas de negócio na fila de deploy do agente. |

### 5.2. Rubrica Quantitativa (*Scoring Rubric* 0–10)

Avalie cada nova capacidade nos **cinco critérios** abaixo (`0`, `1` ou `2` pontos cada, soma $S = \sum_{i=1}^{5} w_i \in [0, 10]$):

1. **Reúso Multi-Cliente ($w_1$):** `0` = 1 agente; `1` = 2+ agentes internos futuros; `2` = múltiplos apps e IDEs (Cursor, Claude, Web).
2. **Independência de Time/Deploy ($w_2$):** `0` = mesmo repo/squad; `1` = pacotes separados no monorepo; `2` = outro squad com CI/CD próprio.
3. **Fronteira de Segurança ($w_3$):** `0` = usa só dados da requisição; `1` = API externa simples; `2` = exige *Least Privilege*, RBAC ou isolamento de segredos.
4. **Heterogeneidade e *Blast Radius* ($w_4$):** `0` = TS/JS puro leve; `1` = I/O externo sujeito a falhas; `2` = Python/Go/Rust, binários nativos ou legado frágil.
5. **Tolerância a IPC / Estado ($w_5$):** `0` = acoplado à memória/UI ($< 2\text{ ms}$); `1` = assíncrono tolerando $2\text{–}15\text{ ms}$ via `stdio`; `2` = I/O-bound ($> 30\text{ ms}$).

- **$S \in [0, 3]$ $\rightarrow$ Function Calling Local** (atrás de um *Adapter* limpo).
- **$S \in [4, 6]$ $\rightarrow$ Padrão Híbrido / Porta Preparatória** (`LocalToolHandler` pronto para futura extração).
- **$S \in [7, 10]$ $\rightarrow$ MCP Server Dedicado** (`stdio` ou `Streamable HTTP`).

### 5.3. O Padrão Híbrido de Produção (*Hybrid Tool Router*)

Aplicações maduras **combinam ambas as abordagens no mesmo loop**. Ferramentas efêmeras de UI/memória (`aplicar_filtro_ui`) rodam nativamente via *Function Calling* ($< 1\text{ ms}$), enquanto sistemas corporativos (`postgres`, `erp`) rodam via **MCP Servers** isolados. O `HybridToolRouter` abaixo unifica as duas fontes aplicando **namespacing** (`mcp__<servidor>__<tool>`) contra colisões:

```typescript
// hybrid-tool-router.ts — Roteador unificado: Tools Locais Nativas + MCP Servers
import type OpenAI from 'openai';
import type { Client } from '@modelcontextprotocol/sdk/client/index.js';

export interface LocalNativeTool {
  name: string;
  description: string;
  parameters: Record<string, unknown>;
  execute: (args: Record<string, unknown>) => Promise<unknown>;
}

type RouteTarget =
  | { kind: 'local'; tool: LocalNativeTool }
  | { kind: 'mcp'; client: Client; remoteName: string };

export class HybridToolRouter {
  private readonly routes = new Map<string, RouteTarget>();

  constructor(
    private readonly localTools: LocalNativeTool[],
    private readonly mcpClients: ReadonlyMap<string, Client>
  ) {}

  async buildToolCatalog(): Promise<OpenAI.Chat.Completions.ChatCompletionTool[]> {
    this.routes.clear();
    const compiled: OpenAI.Chat.Completions.ChatCompletionTool[] = [];

    for (const local of this.localTools) {
      this.routes.set(local.name, { kind: 'local', tool: local });
      compiled.push({
        type: 'function',
        function: { name: local.name, description: local.description, parameters: local.parameters }
      });
    }

    for (const [alias, client] of this.mcpClients.entries()) {
      const { tools } = await client.listTools();
      for (const remote of tools) {
        const namespaced = `mcp__${alias}__${remote.name}`;
        this.routes.set(namespaced, { kind: 'mcp', client, remoteName: remote.name });
        compiled.push({
          type: 'function',
          function: {
            name: namespaced,
            description: `[${alias}] ${remote.description ?? ''}`.trim(),
            parameters: remote.inputSchema as Record<string, unknown>
          }
        });
      }
    }

    return compiled.sort((a, b) =>
      a.type === 'function' && b.type === 'function' ? a.function.name.localeCompare(b.function.name) : 0
    );
  }

  async dispatch(toolName: string, rawJsonArgs: string): Promise<string> {
    const target = this.routes.get(toolName);
    if (!target) throw new Error(`Ferramenta não registrada: ${toolName}`);
    const args = JSON.parse(rawJsonArgs) as Record<string, unknown>;

    if (target.kind === 'local') {
      return JSON.stringify(await target.tool.execute(args));
    }
    const result = await target.client.callTool({ name: target.remoteName, arguments: args });
    return JSON.stringify({ isError: Boolean(result.isError), content: result.content });
  }
}
```

---

## Resumo Técnico, Documentações Oficiais e Ponte para a Sessão 3.4

1. **Function Calling Tradicional:** Acopla schema e implementação ao repositório do agente nos dialetos de OpenAI (`parameters`), Anthropic (`input_schema` + `tool_use`) e Gemini (`functionDeclarations`), gerando o imposto $N \times M$ entre sistemas.
2. **Desacoplamento MCP:** Isola executores via `stdio` ou `Streamable HTTP`, garantindo contenção de *blast radius*, *Host Isolation*, stacks poliglotas e componibilidade horizontal.
3. **Descoberta Dinâmica:** `tools/list`, `tools/call` (`isError`) e `notifications/tools/list_changed` eliminam `switch` estáticos — preservando o KV-Cache com ordenação determinística.
4. **Custo de Contexto:** $M = 100$ schemas sem filtro geram *Token Bloat* severo ($T_{\text{tools}} \approx 32\text{k}$ tokens/turno); mitigue com *Tool RAG*, *lazy loading*, design orientado à intenção e cache ordenado.
5. **Decisão Híbrida:** Aplique a rubrica $0\text{–}10$ e combine *tools* locais de UI/memória com servidores MCP corporativos via *namespacing*.

| Documentação Oficial | Seção de Referência | Aplicação na Sessão |
| :--- | :--- | :--- |
| [MCP Concepts – Tools & Dynamic Discovery](https://modelcontextprotocol.io/docs/concepts/tools) | *Discovery (`tools/list`) vs Invocation (`tools/call`)* | Introspecção, `annotations`, `isError` e `list_changed` |
| [MCP Architecture – Design Principles](https://modelcontextprotocol.io/docs/concepts/architecture) | *Composability and Host Isolation* | Fronteiras de processo/rede, isolamento e composição |

### Ponte para a Sessão 3.4: MCP em JavaScript e TypeScript

Com o modelo de decisão consolidado, a **Sessão 3.4** leva essa arquitetura diretamente para o código com **`@modelcontextprotocol/sdk`**: implementaremos servidores com `McpServer`, `server.tool()`, `ResourceTemplate` e `server.prompt()`, conectaremos clientes com `StdioClientTransport` e `StreamableHTTPClientTransport`, construiremos o *Adapter* real que converte `client.listTools()` para OpenAI, Anthropic e Gemini, e validaremos tudo no **MCP Inspector**.
