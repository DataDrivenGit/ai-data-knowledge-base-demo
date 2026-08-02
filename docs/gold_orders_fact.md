# `demo.gold.orders_fact`

`source: databricks` · `confidence: concrete`

## What it is
Current-state order fact for analytics and ML features. One row per `order_id`.

## Population
- Built from silver typed orders (deduped CDC)
- Status normalized: `pending` | `paid` | `declined` | `refunded`
- `net_amount_usd` = amount − refunds (USD), computed in gold

## Keys / joins
- Primary key: `order_id`
- Join to `demo.gold.clients_dim` on `client_id`
- Do **not** join bronze raw for reporting totals

## Landmines
- Test clients (`client_id` starting with `9`) are excluded in the published gold view used by BI
- `status = declined` orders can still have a later `paid` row after retry — use latest status, not first event

## Downstream
- Looker explore: `demo_orders` (see `looker_revenue.md`)
- Feature pipelines read `net_amount_usd`, `status`, `paid_at`
