# Enterprise MCP Architecture Design Review

A design review for a single, coherent MCP strategy serving multiple departments
(Support, Engineering, Sales, Data Science) at a mid-size enterprise, rather than each
department standing up its own ad hoc AI integration. Built for the "MCP Architecture
Design Review" assessment.

This repo is a **design review document**, not a running application.

## Contents

- [`docs/design-review.md`](docs/design-review.md) — the full design review, addressing all 8 required points
- Architecture diagram — below

## Architecture

```mermaid
flowchart TD
    subgraph Hosts["Hosts (one per department's AI application)"]
        H1["Support chatbot"]
        H2["Sales copilot\n(in CRM)"]
        H3["Data Science\nnotebook assistant"]
        H4["Engineering\non-call agent"]
    end

    H1 -->|client| SUPPORT
    H4 -->|client| SUPPORT
    H2 -->|client| ANALYTICS_HTTP
    H4 -->|client| ANALYTICS_HTTP
    H3 -->|client, stdio,\nlocal notebook| ANALYTICS_STDIO

    subgraph SupportServer["Support/Ticketing MCP Server -- Streamable HTTP"]
        SUPPORT["Tools: search_tickets, get_ticket,\nadd_ticket_note, close_ticket\n(close_ticket gated by elicitation)\nResources: ticket://{id}, policy://sla\nPrompt: triage_ticket"]
    end
    SUPPORT --> TICKETSTORE[("Ticket system")]

    subgraph AnalyticsServer["Analytics/Data MCP Server -- same tool logic,\ntwo transport bindings"]
        ANALYTICS_HTTP["Streamable HTTP endpoint\n(shared, multi-department, bearer-token auth)"]
        ANALYTICS_STDIO["stdio-wrapped variant\n(local, single data scientist,\nno network hop)"]
        ANALYTICS_HTTP -.->|same tools/resources| CORE["run_metric_query (sampling for\nanomaly explanation), get_dataset_schema,\nlist_available_datasets\nResources: dataset://{name}/schema, dashboard://{id}\nPrompt: explain_metric"]
        ANALYTICS_STDIO -.-> CORE
    end
    CORE --> WAREHOUSE[("Data warehouse")]

    SUPPORT -.->|audit log| AUDIT[("Append-only audit store\n(caller, tool, latency, status)")]
    ANALYTICS_HTTP -.->|audit log| AUDIT
```

**Key point the diagram is making**: servers are organized by *data domain* (who owns the
ticket system, who owns the warehouse), not by *department* — which is what lets four
different department hosts share two servers instead of each building its own. See
`docs/design-review.md` §1–2 for why.

## Requirements mapping

| Requirement | Where it's addressed |
|---|---|
| 1. Architecture roles → departments/AI apps | `docs/design-review.md` §1 |
| 2. ≥2 MCP servers, tools/resources/prompts, and rationale | §2 |
| 3. Transport strategy per server, justified | §3 |
| 4. Security: auth, least-privilege roots, secrets | §4 |
| 5. Sampling/elicitation for a higher-risk workflow | §5 |
| 6. Scalability: growth, caching, replicas | §6 |
| 7. Observability: what's logged/monitored and how it's used | §7 |
| 8. ≥2 architectural risks/trade-offs and mitigations | §8 |
