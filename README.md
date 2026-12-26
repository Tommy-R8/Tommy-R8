# Tommy-R8

**AI Systems & Automation Engineer | Industrial Engineer**

I build, evaluate, and operate production AI systems, context architectures, and internal tooling across fintech and developer-platform teams. Most of my work sits at the gap between a working LLM demo and a reliable daily system—structured retrieval, token budgets, model evaluation, access control, and observability.

---

## Selected Shipped Systems

### 1. Context Engine — Internal MCP Gateway & Knowledge Layer *(Gnosis, private repo)*
Architected and operate a shared Model Context Protocol (MCP) server on Cloudflare Workers serving non-engineering teams (marketing, brand, and product) with live, queryable context at the moment agents act.

```mermaid
flowchart LR
    subgraph Sources["Connected Sources"]
        S1["11 Live PostgreSQL Sources"]
        S2["~500 Brand & Strategy Docs"]
        S3["Figma, Notion, Ahrefs, Typefully"]
    end

    subgraph Gateway["MCP Gateway (Cloudflare Workers)"]
        W["Data-Freshness Watchdog"]
        R["Structured Retrieval & Routing"]
        G["Per-Tool RBAC & Audit Logs"]
    end

    subgraph Outputs["Agents & Internal Workflows"]
        O1["Brand-Asset Retrieval (Figma-first)"]
        O2["Automated Reports & Newsletters"]
        O3["Product & Marketing Teams"]
    end

    S1 --> W --> R
    S2 --> R
    S3 --> R
    R --- G
    R --> O1
    R --> O2
    R --> O3
    G -. "audit telemetry" .-> R
```

**Key engineering tradeoffs & production lessons:**
* **Observability-driven routing & brand tooling:** Built a read-only Figma tool letting agents browse brand assets and export PNG/SVG frames. MCP usage audit logs revealed agents pulling stale visual copies and hitting 18 permission errors on design tokens and logo guidelines—leading to Figma-first visual routing and scoped read access to approved color, typography, and spacing files.
* **Token budgets & on-demand retrieval ([docs.gnosis.io](https://docs.gnosis.io/)):** Co-built the Next.js/Docusaurus developer docs with a reusable *Copy page* menu for AI assistants, exposed 134 pages as Markdown, and replaced a 563K-character documentation dump with a 26K-character build-time index so agents fetch only what they need.
* **Model benchmarking & reliability gates:** Benchmarked Claude vs. Gemini on editorial quality vs. cost for automated quarterly reports and monthly newsletters (~15 hrs/month saved; 2 quarterly reports shipped, 6 newsletters drafted). Added a data-freshness watchdog that blocked stale publishes, caught 5 upstream data incidents, and exposed a silent 20-post forum pagination cutoff (recovering 89 missing posts across 37 threads).
* **Privacy & governance:** Centralized credentials with per-tool RBAC and audit logging, plus a GDPR-pseudonymized Discord/Telegram feedback pipeline (n8n, PostgreSQL/Supabase) delivering biweekly bug, sentiment, and feature-request digests to 4 product teams.

---

### 2. Rentoid — AI-Powered Rental Search Platform *(Buenos Aires, pre-launch)*
Co-built a hosted rental search web app (Vercel) indexing ~32,000 active Buenos Aires listings across 4 property portals with daily Python/Linux ingestion, Georef/USIG geocoding, and OpenStreetMap transit commute filters.

**Key engineering tradeoffs:**
* **Cutting token spend before calling the LLM:** Designed photo-based listing deduplication across portals—estimated to cut AI extraction calls by **~28%** across a 5-day capture analysis before multimodal processing runs.
* **Golden-set evaluation & unit economics:** Defined 21 structured rental attributes, audited disputed labels (19 reviewed, 10 corrected), and benchmarked multimodal models on accuracy, false negatives, latency, and capacity using a hand-labeled 60-listing golden set—reaching **88% field-level accuracy at ~$0.007/listing** on the initial benchmark.
* **Designing UX around model uncertainty:** Built search filters that let renters decide whether to include listings with unconfirmed attributes alongside strictly verified matches.

---

### 3. [Personal Accounting System](https://github.com/Tommy-R8/personal-accounting-system) *(public repo)*
Agent-agnostic personal ledger built on PostgreSQL and Supabase PostgREST—no custom frontend or backend app server. Any LLM agent (Claude, Telegram bot, import script) interacts with the database over HTTP via a single contract ([`docs/agent-playbook.md`](https://github.com/Tommy-R8/personal-accounting-system/blob/main/docs/agent-playbook.md)).

**Key architectural choices:**
* **Deterministic validation in the database:** Business rules, constraints, triggers, and daily FX conversion (`pg_cron`) live in SQL RPCs rather than fragile prompts; bad inputs fail with descriptive errors that guide the agent to self-correct.
* **Minimal agent surface & locked-down defaults:** One contract doc instead of a custom SDK, stable `external_ref` deduplication for statement imports, and `service_role`-only access with no public/anon exposure.

---

### 4. Billy — WhatsApp & Voice AI Bill-Negotiation Agent *(Hackatwin)*
Built in a 4-person team: a WhatsApp and LiveKit voice AI agent that negotiates recurring utility and telecom bill discounts in Argentina. Owned the end-to-end WhatsApp onboarding funnel and payment confirmation flow.

---

## Core Stack

* **AI & Context Systems:** Model Context Protocol (MCP), context architecture, RAG, LLM pipelines & golden-set evals, AI agents, Claude / Gemini / OpenAI / DeepSeek APIs, Figma API
* **Engineering & Data:** Python, SQL, PostgreSQL (Supabase), REST APIs, ETL, Cloudflare Workers, GitHub Actions (CI/CD), Next.js, Docusaurus, n8n, Docker, Linux, Vercel, Google Cloud Run
* **Governance & Operations:** Access control (RBAC), audit logging, observability & data quality, GDPR pseudonymization, QA & testing
