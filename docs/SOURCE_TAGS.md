# Source tags

| Tag | Meaning |
|---|---|
| `source: databricks` | Verified against warehouse / pipeline docs |
| `source: looker` | From LookML / explore definition |
| `confidence: concrete` | Exact field, filter, or join documented |
| `confidence: fuzzy` | Directional only — pin before using in production logic |

Rule of thumb: **Databricks concrete > Looker concrete > either fuzzy.**
