# Execution Modes

## Three modes = connector count

FIM Agent's mode is determined by how many connectors you plug in:

| Connectors | Mode | What you get | Example |
|------------|------|-------------|---------|
| 0 | **Standalone** | General-purpose AI assistant | Chat, search, code execution, knowledge base Q&A |
| 1 | **Copilot** | AI assistant for one specific system | "Finance Copilot" connected to SAP via DB connector |
| 2+ | **Hub** | Cross-system AI orchestration | Agent queries ERP, checks OA approvals, notifies via DingTalk |

The progression is natural: start standalone, add one connector to become a Copilot, add more to become a Hub. No migration required.

## Mode details

### Standalone (0 connectors)

The default mode. FIM Agent works as a full-featured AI assistant:

- Built-in tools: web search, Python execution, calculator, file operations, shell commands
- Knowledge base with RAG (PDF, DOCX, Markdown, HTML, CSV)
- Dynamic DAG planning for complex multi-step tasks
- Real-time streaming with DAG visualization

No external system access needed. Useful for general analysis, research, and code tasks.

### Copilot (1 connector)

Add a single connector to turn FIM Agent into a domain-specific AI assistant:

```
┌────────────────────┐         ┌──────────────────────┐
│   FIM Agent        │         │   Target System      │
│   (Copilot)        │────────►│   (ERP / CRM / OA)   │
│                    │◄────────│                       │
└────────────────────┘         └──────────────────────┘
        ▲
        │ User interacts via Portal / API
```

Examples:
- **Finance Copilot**: Connected to Kingdee (金蝶) via DB connector → query financial statements, generate analysis reports
- **Contract Copilot**: Connected to contract management system via API connector → search contracts, extract clauses, assess risk
- **HR Copilot**: Connected to HR system via API connector → query employee info, generate statistics

The agent uses the same ReAct/DAG engine as Standalone mode, but now has access to real business data through the connector.

### Hub (2+ connectors)

Multiple connectors enable cross-system orchestration — systems communicate *through* the agent:

```
            ┌──────────────────────────┐
 ERP ──────►│                          │◄────── CRM
 Database ──►│    FIM Agent Hub         │◄────── OA
 DingTalk ──►│    (AI orchestration)   │◄────── Custom API
            └──────────────────────────┘
```

Examples:
- "Check overdue contracts in CRM, cross-reference with ERP payments, notify finance team on DingTalk"
- "When OA approval completes, update contract status in CRM and log to audit database"
- "Query sales data from Salesforce, generate forecast using business DB, email summary to management"

Each connector is an independent bridge. Adding or removing one doesn't affect the others.

## Delivery methods (orthogonal to modes)

How you access FIM Agent is independent of which mode you're in:

| Delivery | Description | Works with |
|----------|-------------|------------|
| **Portal (Web UI)** | Built-in Next.js interface | All modes |
| **API (headless)** | HTTP/SSE endpoints (`/api/execute`, `/api/stream`) | All modes |
| **iframe / Embed** | Inject into host system pages (planned) | Copilot & Hub |

You can run a Hub through the Portal UI, or run a Copilot via pure API calls. Delivery and mode are orthogonal.

## Execution engines (internal implementation)

Under the hood, FIM Agent provides two execution engines:

| Engine | Best for | How it works |
|--------|----------|-------------|
| **ReAct** | Single complex queries | Reason → Act → Observe loop with tools |
| **DAG Planning** | Multi-step parallel tasks | LLM generates dependency graph, independent steps run concurrently |

```
DAG Planning (orchestration layer)
  |
  +-- step_1 --> ReAct Agent --> Tools     \
  |                                         |  step_1 & step_2 run in parallel
  +-- step_2 --> ReAct Agent --> Tools     /
  |
  +-- step_3 --> ReAct Agent --> Tools        (waits for step_1 & step_2)
```

ReAct is the atomic unit; DAG is the orchestration layer. Both engines work in all three modes (Standalone, Copilot, Hub). In Hub mode, a single DAG step might call connectors to different systems.

## Why no traditional workflow engine

FIM Agent deliberately does **not** build a drag-and-drop workflow editor. This is a strategic choice:

1. **Workflows already exist elsewhere.** Enterprise clients' fixed processes (approval chains, audit flows) live in their OA, ERP, and legacy systems. They need AI that connects to those systems, not another workflow editor.

2. **Dynamic DAG covers the flexible case.** For tasks not pre-defined, LLM-generated DAGs adapt at runtime — no human pre-design required.

3. **Existing capabilities compose into fixed pipelines.** Scheduled Jobs (planned) trigger a DAG agent with a fixed prompt; the DAG plans the steps; Connectors bridge to target systems. The combination equals a static pipeline — but more flexible, because the LLM adjusts its plan based on data it encounters.

4. **Connector = API call.** Complex workflow operations (transfer, reject, escalate) are the target system's responsibility. From the connector's perspective, each operation is just an HTTP request with parameters. FIM Agent calls the API; the target system manages the state machine.
