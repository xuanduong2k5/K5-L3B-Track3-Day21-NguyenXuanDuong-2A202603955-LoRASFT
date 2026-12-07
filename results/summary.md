# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.67 | 0.67 | 1.00 | 954 | 2622 | live |
| base-tool-few | tool | few | 1.00 | 1.00 | 1.00 | 1916 | 3891 | live |
| base-sql-few | sql | few | 0.33 | 0.33 | 0.78 | 473 | 1558 | live |
| adapted-tool-zero | tool | zero | 1.00 | 1.00 | 1.00 | 958 | 1983 | recorded |
| adapted-sql-few | sql | few | 0.22 | 0.00 | 0.89 | 473 | 2344 | recorded |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 1.0,
  "adapted": 1.0
 },
 "tokens_per_solved": {
  "base_best": 3891,
  "adapted": 1983
 },
 "regression": {
  "contract": "sql",
  "base": 0.3333,
  "adapted": 0.0,
  "delta": -0.3333
 }
}
```
