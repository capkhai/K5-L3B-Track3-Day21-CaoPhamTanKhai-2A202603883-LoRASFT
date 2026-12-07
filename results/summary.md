# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.07 | 1.00 | 947 | 16457 | live |
| base-tool-few | tool | few | 0.29 | 0.25 | 1.00 | 1919 | 13565 | live |
| base-sql-few | sql | few | 0.27 | 0.18 | 0.72 | 471 | 1854 | live |
| adapted-tool-zero | tool | zero | 1.00 | 1.00 | 1.00 | 1056 | 3396 | live |
| adapted-sql-few | sql | few | 0.43 | 0.38 | 1.00 | 471 | 1175 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.25,
  "adapted": 1.0
 },
 "tokens_per_solved": {
  "base_best": 13565,
  "adapted": 3396
 },
 "regression": {
  "contract": "sql",
  "base": 0.1833,
  "adapted": 0.3833,
  "delta": 0.2
 }
}
```
