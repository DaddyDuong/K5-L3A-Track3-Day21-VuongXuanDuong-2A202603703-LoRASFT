# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.10 | 0.08 | 1.00 | 947 | 17684 | live |
| base-tool-few | tool | few | 0.28 | 0.27 | 1.00 | 1917 | 13929 | live |
| base-sql-few | sql | few | 0.30 | 0.18 | 0.65 | 471 | 1682 | live |
| adapted-tool-zero | tool | zero | 0.99 | 0.97 | 1.00 | 1055 | 3420 | live |
| adapted-sql-few | sql | few | 0.36 | 0.25 | 0.96 | 471 | 1438 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9667
 },
 "tokens_per_solved": {
  "base_best": 13929,
  "adapted": 3420
 },
 "regression": {
  "contract": "sql",
  "base": 0.1833,
  "adapted": 0.25,
  "delta": 0.0667
 }
}
```
