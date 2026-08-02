# AI-ready data knowledge base (demo)

> Prototype of a **governed knowledge base** that AI agents and engineers use to answer questions about tables, ETL paths, and metric definitions — instead of guessing from raw schemas.

Built with AI-assisted development (Cursor / Claude) as a portable example of a pattern I use in production: version-controlled docs + clear investigation paths + Looker/metric semantics tagged by source confidence.

**Not production data.** All table/metric names below are fictional / sanitized.

---

## Why this exists

When an AI coding agent or analyst asks:

- “Why is `net_revenue` different in Looker vs the warehouse?”
- “Where does `orders_fact` get `status` from?”
- “Is this bronze table safe to join for client X?”

…the answer should come from **documented contracts**, not hallucinated SQL.

This repo is a minimal skeleton of that system.

---

## Layout

```
docs/
  OPERATING_RULES.md     ← how agents should use this knowledge
  SOURCE_TAGS.md         ← databricks vs looker; concrete vs fuzzy
  bronze_orders_raw.md   ← landing/bronze investigation notes
  gold_orders_fact.md    ← gold table contract + known landmines
  looker_revenue.md      ← metric definition (Looker explore)
examples/
  sample_agent_prompt.md ← how an agent should retrieve context
```

---

## Quick start for an AI agent

1. Read `docs/OPERATING_RULES.md` first.
2. Prefer `source: databricks` facts over fuzzy Looker-only notes.
3. If warehouse and BI disagree, say so — don’t invent a join.

---

## What I’d extend next

- Automated weekly refresh from `information_schema` + Looker API
- Per-domain packs (billing, fraud, lifecycle)
- Hook into a natural-language analytics agent on top of the gold layer

---

MIT · Demo only · Built Aug 2026
