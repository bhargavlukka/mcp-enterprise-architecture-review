# MCP Architecture Design Review
## An Enterprise-Scale MCP Strategy for a Multi-Department Organization

---

## 1. Architecture Roles → Departments & AI Applications

The core design decision this whole review turns on: **servers are organized by data
domain/ownership, not by consuming department.** The anti-pattern leadership wants to
avoid — each team standing up its own ad hoc integration — happens precisely when a
department builds a server around itself instead of around the system it's exposing.
Instead:

- **Host** = each department's AI application: the Support chatbot, a Sales copilot
  embedded in the CRM, a Data Science notebook assistant, an Engineering on-call agent.
  Each host is built and owned by its department.
- **Client** = the MCP client library embedded inside each host, one connection per
  server it needs. A host commonly holds multiple clients (e.g., the Sales copilot
  connects to both the CRM server and the shared Analytics server).
- **Server** = built and owned by whoever owns the underlying system, exposed once, and
  reused by every department that needs it. A department is a *consumer* of a server it
  doesn't own far more often than it is an *owner*.

This mapping is what turns "N departments × M systems" ad hoc integrations into
"M systems, M servers, N hosts consuming them" — the reuse leadership is actually asking
for.

## 2. MCP Servers: What Each Exposes, and Why Organized That Way

**Support/Ticketing MCP Server** (owned by Support engineering, backed by the ticket
system):

- *Tools*: `search_tickets`, `get_ticket`, `add_ticket_note`, `close_ticket`
- *Resources*: `ticket://{ticket_id}` (a single record), `policy://sla` (the SLA policy
  document)
- *Prompt*: `triage_ticket` (classify severity, suggest an owning team, draft a first
  response)

**Analytics/Data MCP Server** (owned by the data platform team, backed by the data
warehouse):

- *Tools*: `run_metric_query` (parameterized, pre-approved metric definitions only — never
  arbitrary SQL), `get_dataset_schema`, `list_available_datasets`
- *Resources*: `dataset://{name}/schema`, `dashboard://{id}`
- *Prompt*: `explain_metric` (given a metric name and a time range, produce a plain-language
  summary of what changed and why it might have)

**Why organized this way, not per-department:** both servers are consumed by more than one
department (Analytics is used by Data Science, Sales, and Engineering; Support's server is
used by the Support team's own tooling and by an Engineering on-call agent that needs
ticket context during an incident). Building either one "for" a single department would
have guaranteed a second, duplicate integration the moment a second department needed the
same data — exactly the ad hoc sprawl this review is meant to prevent. A third server
(Engineering/CodeOps — repo search, deployment status) would follow the identical pattern
and isn't detailed further here only for length, not because it's architecturally
different.

## 3. Transport Strategy Per Server

**Support/Ticketing → Streamable HTTP.** Multiple departments' hosts need to reach this
server concurrently and remotely — it is a genuinely shared, always-on service, and HTTP
is the only transport that supports "many independent clients, one long-running server"
with per-client authentication. stdio has no meaningful concept of a shared remote
service.

**Analytics/Data → Streamable HTTP for shared hosts, with a stdio-wrapped variant for
individual data-scientist workstations.** The same underlying tool logic is exposed two
ways: the shared HTTP endpoint serves the Sales copilot and Engineering's on-call agent
(remote, multi-client, needs auth), while a thin stdio wrapper lets an individual data
scientist run the same tools locally inside a notebook or CLI session against their own
already-authenticated warehouse credentials — no network hop, no token to manage, because
the trust boundary is just "this is my own machine." This is the one place in the design
where "who needs to reach it" genuinely produces two different answers for the same
server, rather than one blanket transport choice.

## 4. Security Design

**Authentication.** Both HTTP-transport servers require a bearer token validated against
the organization's real identity provider (OAuth/JWT via a `TokenVerifier`-style JWKS
check, not a hardcoded token list — that pattern is fine for a demo, not for production).
Each department's host authenticates as itself, not as an individual end user, with scopes
reflecting what that department's use case actually needs (e.g., the Sales copilot gets
`read:metrics`, never `write:tickets`).

**Least-privilege scoping via roots.** Roots let a *client* declare which portion of a
resource space a server-side tool may operate within, rather than relying on the server to
correctly guess the caller's boundary. Concretely: the Engineering on-call agent's client
declares a root scoping the Analytics server to only production-incident-relevant
datasets, and the CodeOps server's filesystem-facing tools to only the repositories that
team owns — the same server binary serves every department, but each client's declared
roots keep any one host from ever seeing more than its own department needs, independent
of whatever token scope it holds. Roots and token scopes are deliberately two separate
mechanisms here: a token scope says "this client type may use write tools at all," a root
says "and only within this specific slice of data" — losing either one narrows the
boundary, so both apply, not just one.

**Secrets handling.** No credential for a backing system (warehouse, ticket store) is ever
passed through the model or embedded in a tool's input/output. Each server holds its own
service credentials (warehouse read replica creds, ticketing API key) in a secrets
manager, resolved server-side at request time; the MCP layer only ever carries the bearer
token identifying the *caller*, never the backing system's own credentials.

## 5. Sampling and Elicitation for Higher-Risk Workflows

**Elicitation — `close_ticket` (Support server).** Closing a ticket is hard to reverse, so
the tool calls `ctx.elicit()` to request confirmation, and the *client's* elicitation
handler — not the model — decides what counts as a real "yes." This mirrors the
human-in-the-loop pattern for any destructive action across the whole design: the
capability to act is separated from the decision to act.

**Sampling — anomaly explanation in `run_metric_query` (Analytics server).** When a query
result looks anomalous (a large week-over-week swing), the tool uses MCP's sampling
capability (`ctx.sample()`) to ask the *host's already-authenticated model* to draft a
plain-language explanation of the anomaly, rather than the Analytics server needing its
own separate LLM API credential and cost line. This is the distinguishing reason sampling
is the right tool here and elicitation isn't: the workflow needs *model reasoning*
(explain a pattern), not a *human decision* (approve an action) — using elicitation for
this would incorrectly interrupt the user for something that isn't actually a judgment
call, and standing up a separate model credential for the server would duplicate
infrastructure the host already has.

## 6. Scalability

Both shared servers are built stateless (session/auth state lives in the token and a
shared cache, not in server process memory), so they scale horizontally behind a load
balancer as usage grows — adding replicas requires no application change. Read-mostly,
slow-changing content is cached: `policy://sla` and dataset schema resources use a
short-TTL cache in front of their backing store, and MCP discovery responses (tool/resource
lists, which change only on deploy) are cached client-side so every host doesn't
re-discover the same static catalog on every connection. Backing-system connection pools
(one per server replica, not per request) keep the warehouse and ticket store from being
overwhelmed as replica count grows. This is deliberately a different caching layer from
model-side prompt caching (Anthropic's `cache_control` on the host's system prompt/tool
definitions) — the two are complementary, not the same mechanism, and both apply
independently at their own layer.

## 7. Observability

Every tool call is logged with: caller identity (from the token), department (derived from
client_id), tool name, a hash of the input (not raw content, to avoid logging sensitive
query parameters), latency, and result status — to an append-only audit store separate
from application logs, the same principle as an audit trail that the agent or a
misbehaving client can't quietly edit. Metrics tracked operationally: p50/p95 latency and
error rate per tool (catches a degrading backing system before users report it), per-
department call volume and cost attribution (informs both capacity planning for §6's
replica scaling and internal chargeback), and elicitation/sampling frequency (a spike in
`close_ticket` elicitation declines, for instance, is a signal worth investigating, not
just a number). This data feeds two operational loops: SLO alerting (latency/error
thresholds) and a periodic access review (who's actually using which scope, informing
whether a department's token scope should be narrowed).

## 8. Architectural Risks & Trade-offs

**Risk 1 — shared servers concentrate blast radius.** A bug or outage in the Analytics
server now affects Sales, Engineering, and Data Science simultaneously, where three
separate ad hoc integrations would have failed independently. *Mitigation*: per-server
process isolation (a Support server incident cannot take down Analytics — they are
separate deployments, not shared infrastructure beyond the platform layer), replicas
per §6, and per-client rate limiting so one noisy consumer can't degrade the server for
everyone else.

**Risk 2 — centralization creates a cross-department data-leakage surface that ad hoc
integrations wouldn't have had.** A misconfigured root or an over-broad token scope on the
shared Analytics server could expose one department's data to another's host in a way that
was structurally impossible when each team ran its own isolated integration. *Mitigation*:
roots and token scopes are treated as two independent, both-required controls (§4), plus
the periodic access review from §7 specifically to catch scope creep before it becomes an
incident, not just after.

**Trade-off worth stating plainly, not hiding**: centralizing onto shared servers is not
free — it trades the duplication and inconsistency of ad hoc integrations for a real
increase in coordination cost (schema/API changes to a shared server now require
cross-department communication) and the two risks above. This design accepts that trade
because the alternative — N independent integrations per system — doesn't actually avoid
those risks, it just makes them harder to see, spread across N codebases instead of
concentrated in one that can be reviewed, monitored, and audited as a single surface.
