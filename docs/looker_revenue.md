# Looker: Net Revenue

`source: looker` · `confidence: concrete`

## Explore
- Model: `demo_analytics`
- Explore: `demo_orders`
- Measure: `net_revenue`

## Definition (intended)
Sum of `orders_fact.net_amount_usd` for orders with `status = paid` in the selected date range (using `paid_at`).

## Common mismatch vs warehouse
| Symptom | Likely cause |
|---|---|
| Looker > gold | Explore missing test-client exclude |
| Looker < gold | Date filter on `created_at` instead of `paid_at` |
| Totals diverge after refunds | Measure not subtracting refunds (check view SQL) |

## Agent instruction
If asked “what is revenue?”, answer with this definition and cite explore + measure. If the user wants “all money movement,” clarify that is **not** `net_revenue`.
