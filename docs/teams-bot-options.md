# Teams AI Chatbot → PostgreSQL: Your Two Real Options

Goal: users in Microsoft Teams ask things like *"Which hosts were patched last
week?"* or *"Show servers missing the July patch"* and get answers straight
from the `patch_data` database.

## Option A — Microsoft Copilot Studio agent (low-code, fastest)

**How it works:** Build an agent in Copilot Studio, publish it to Teams with a
few clicks. It can't talk to Postgres natively, so you expose a small
**read-only REST API** in front of Postgres (deployed on OpenShift via this
repo) and register it as a **custom connector / action**. The agent's built-in
LLM decides when to call your API and phrases the answer.

```
Teams ──> Copilot Studio agent ──> custom action (REST) ──> query-api pod
                                                                │ read-only SQL
                                                                ▼
                                                            PostgreSQL
```

**Pros:** no bot code, native Teams publishing, auth handled by M365, IT-admin
friendly.
**Cons:** Copilot Studio licensing (message packs or per-user), less control
over SQL generation, the REST API still has to be built (small FastAPI app).

**Best if:** your org already has M365 Copilot / Power Platform licensing and
you want something demo-able in days.

## Option B — Custom bot on OpenShift (full control, better resume artifact)

**How it works:** A containerized bot (Bot Framework SDK or Teams AI Library —
Python or Node) deployed on OpenShift (manifests already in
`apps/teams-bot/base/`). Registered in Azure Bot Service so Teams can reach it
via the HTTPS Route. Inside, an LLM (Azure OpenAI, or Anthropic's API) does
natural-language-to-SQL against a **hard-guardrailed** query layer.

```
Teams ──> Azure Bot Service ──> Route ──> bot pod on OpenShift
                                             │  LLM: NL -> SQL (SELECT-only)
                                             ▼
                                         PostgreSQL (read-only user)
```

**Pros:** everything lives in your GitOps pipeline (GitHub → Actions → ArgoCD),
full control over prompts/guardrails, no Power Platform licensing, and it's a
genuine AI-agent engineering artifact you own end-to-end.
**Cons:** more build effort; you own security and maintenance.

**Best if:** you want this in the same CI/CD story as everything else — which,
given the architecture you're building, you probably do.

## Non-negotiable guardrails (either option)

1. **Dedicated read-only DB user** — the bot's credentials physically cannot
   write:
   ```sql
   CREATE USER bot_reader WITH PASSWORD '...';
   GRANT CONNECT ON DATABASE infra_dashboard TO bot_reader;
   GRANT SELECT ON patch_data TO bot_reader;
   ```
2. **SELECT-only enforcement in code** — validate generated SQL before
   execution (reject anything that isn't a single SELECT; use a statement
   allowlist or SQL parser, never string matching alone).
3. **Statement timeout + row limits** — `SET statement_timeout = '5s'`,
   always append `LIMIT 200`.
4. **Never interpolate user text into SQL directly** — the LLM proposes SQL,
   your code parameterizes/validates it.
5. **Log every question + generated SQL** — for audit and for improving the
   prompt.

## Suggested system prompt skeleton (Option B)

```
You translate questions about server patching into PostgreSQL SELECT queries.
Schema:
  patch_data(hostname varchar, patch_date date, patch varchar, loaded_at timestamptz)
Rules:
- Output ONLY a single SELECT statement, no explanation.
- Never use INSERT/UPDATE/DELETE/DROP/ALTER or multiple statements.
- Always include LIMIT 200.
- Dates: interpret relative terms ("last week") against CURRENT_DATE.
If the question cannot be answered from this schema, output: CANNOT_ANSWER
```

The bot then: validates the SQL → runs it as `bot_reader` → hands the rows
back to the LLM to phrase a friendly answer (or renders an Adaptive Card
table in Teams).

## Recommendation

Start with **Option B skinny**: one table, SELECT-only, Adaptive Card output.
It slots into the ArgoCD pipeline you already have, and the guardrail design
(read-only role, SQL validation, timeouts) is the part worth being able to
talk about in depth. If the org later standardizes on Copilot Studio, the
read-only query API you build for B becomes the custom action for A — nothing
is wasted.
