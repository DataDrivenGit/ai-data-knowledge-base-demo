# Operating rules (for humans + AI agents)

1. **Read docs before inventing joins.** If a join isn’t documented, ask — don’t invent grain.
2. **Prefer warehouse truth.** Tag facts as `source: databricks` or `source: looker`. When they conflict, report the conflict.
3. **Never invent metric definitions.** Revenue and similar KPIs must cite the Looker explore + field or the gold column contract.
4. **Landmines are real.** If a note says “single-client filter” or “disabled write,” treat it as a hard constraint.
5. **Investigation path:** metric mismatch → Looker definition → gold contract → silver keys → bronze raw event sample.
