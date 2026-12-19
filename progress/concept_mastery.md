# Concept Mastery

Judged only from my real attempts, with date and evidence. A concept is **mastered** only when I can:
1. explain it in my own words,
2. tell when it's needed,
3. apply it in a practical problem,
4. debug a mistake involving it,
5. combine it with other concepts.

One correct answer is not enough.

## A. Understood
_Nothing yet. The diagnostic comes first._

| Concept | Evidence (date, problem) |
|---|---|

## B. Needs reinforcement
| Concept | What goes wrong | Evidence |
|---|---|---|
| Combining 2–3 concepts in an unfamiliar problem | Self-reported: I know the parts but can't put them together | 2026-12-19, my own assessment |
| `<>` (not equal) | Read it as `=` on the first try; fixed after one explanation | 2026-12-19, diagnostic Q1 |
| NULL in WHERE (three-valued logic) | Kept a row with dept NULL for `dept <> 'IT'`. Didn't know a comparison with NULL gives UNKNOWN, and WHERE drops it. I had already solved Find Customer Referee (the same trap), so I'd likely learned the pattern without the reason behind it | 2026-12-19, diagnostic Q1 |
| NULL sort order (PostgreSQL) | Put NULL last under `DESC`, and kept that answer after the rule was explained ("unknown goes last"). PostgreSQL puts NULL first under DESC | 2026-12-19, diagnostic Q1 |
| SELF JOIN / joining to look up a value | Described the logic correctly ("get the manager's name from manager_id") but couldn't turn it into a query. Needed ChatGPT for Product Sales Analysis I (basic join) and Average Time of Process per Machine (self join) | 2026-12-19, diagnostic Q2 + LeetCode |
| Habit: checking each row on the sample data | Skipped the row-by-row check twice when asked; that check would have caught the NULL row | 2026-12-19, diagnostic Q1 |

## Encountered, not yet assessed
The diagnostic and practice will move each of these into A or B:

SELECT / FROM · WHERE · ORDER BY (DESC on plain numbers was right in Q1, one data point only) · GROUP BY · HAVING · COUNT / SUM / AVG / MIN / MAX · INNER JOIN · LEFT JOIN · CASE WHEN · date comparisons · CURRENT_DATE / CURRENT_TIME / CURRENT_TIMESTAMP · INTERVAL · EXTRACT / DATE_PART · DATE_TRUNC · TO_CHAR · CAST() and `::numeric` · ROUND() · basic subqueries

## C. Not yet learned
`NULLS FIRST` / `NULLS LAST` · `IS DISTINCT FROM` · RIGHT JOIN · FULL OUTER JOIN · CROSS JOIN · COALESCE / NULLIF · DISTINCT and DISTINCT ON · EXISTS / NOT EXISTS · correlated subqueries · CTEs (WITH) · window functions (ranking, LAG / LEAD, running totals, frames) · UNION / INTERSECT / EXCEPT · string functions and regex · constraints · indexes · EXPLAIN
