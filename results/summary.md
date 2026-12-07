# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.30 | 0.30 | 1.00 | 940 | 5482 | live |
| base-tool-few | tool | few | 0.40 | 0.40 | 1.00 | 1906 | 9658 | live |
| base-sql-few | sql | few | 0.30 | 0.20 | 0.67 | 471 | 1698 | live |
| adapted-tool-zero | tool | zero | 0.50 | 0.50 | 1.00 | 1000 | 5555 | live |
| adapted-sql-few | sql | few | 0.43 | 0.40 | 1.00 | 471 | 1188 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.4,
  "adapted": 0.5
 },
 "tokens_per_solved": {
  "base_best": 9658,
  "adapted": 5555
 },
 "regression": {
  "contract": "sql",
  "base": 0.2,
  "adapted": 0.4,
  "delta": 0.2
 }
}
```
