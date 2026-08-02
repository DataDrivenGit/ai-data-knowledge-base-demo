# `demo.bronze.orders_raw`

`source: databricks` · `confidence: concrete`

## What it is
Landing table for order CDC events from the app DB (Kafka → bronze). Append-only; late-arriving updates expected.

## Population
- Ingest: streaming CDC (demo stack)
- Grain: one row per change event (`event_id`)
- Not a current-state table — do **not** sum revenue here

## How to investigate
1. Filter `event_ts` + `order_id`
2. Check `op` in (`c`,`u`,`d`) for create/update/delete
3. If gold looks wrong, confirm the event exists here **before** blaming silver transforms

## Landmines
- Duplicate `event_id` can appear during replay — prefer latest by `event_ts` when debugging
- `amount` is in **cents** at this layer
