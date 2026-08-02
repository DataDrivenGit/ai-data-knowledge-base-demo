# Sample agent prompt

You are helping debug a metric mismatch.

User: “Net revenue in Looker for last week is higher than `demo.gold.orders_fact`. Why?”

Steps you should take (using this repo):

1. Open `docs/looker_revenue.md` — confirm measure definition and date field (`paid_at`).
2. Open `docs/gold_orders_fact.md` — confirm test-client exclusion and status rules.
3. If needed, check `docs/bronze_orders_raw.md` only to verify events exist — don’t sum bronze for revenue.
4. Reply with the most likely cause from the mismatch table, and what SQL/filter to verify next.

Do not invent a new revenue formula.
