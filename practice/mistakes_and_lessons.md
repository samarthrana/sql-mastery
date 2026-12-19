# Mistakes and Lessons

Only log mistakes that show a real gap, not typos. Each row should answer: what did I think SQL would do, and what did it actually do?

**Categories:** 1 Concept · 2 JOIN condition · 3 Filter condition · 4 Aggregation · 5 GROUP BY logic · 6 WHERE vs HAVING · 7 NULL handling · 8 Data type · 9 Syntax · 10 Assumption about the data · 11 Output format · 12 PostgreSQL-specific behaviour

| Date | Problem | What I expected | What SQL actually did | Category | Lesson (how I'll catch it myself next time) | Redo on |
|---|---|---|---|---|---|---|
| 2026-12-19 | Diagnostic Q1: `WHERE dept <> 'IT'` | Keeps the IT rows | Keeps rows whose dept is **not** IT | 1 Concept | `<>` (and `!=`) means "is not equal to". Read it aloud as "is not". | 2026-12-26 |
| 2026-12-19 | Diagnostic Q1: Priya, dept NULL | `NULL <> 'IT'` is true, so the row is kept | `NULL <> 'IT'` is UNKNOWN, so WHERE drops it | 7 NULL handling | NULL means unknown. Any `=`, `<>`, `<`, `>` with NULL gives UNKNOWN, and WHERE keeps only TRUE. To keep NULL rows, add `OR col IS NULL`. Check every row of the sample, especially rows with blanks. | 2026-12-26 |
| 2026-12-19 | Diagnostic Q1: `ORDER BY salary DESC`, one NULL salary | NULL goes last ("unknown goes at the bottom") | PostgreSQL puts NULL **first** under DESC | 12 PostgreSQL-specific | ORDER BY never drops rows, so NULL needs a fixed place. PostgreSQL sorts NULL as larger than any value: last under ASC, first under DESC. Override with `NULLS LAST` / `NULLS FIRST`. MySQL does the opposite. | 2026-12-26 |
| 2026-12-19 | Diagnostic Q2: list each employee with their manager's name | Knew the logic, couldn't write it | (no query) | 2 JOIN condition | Picture two copies of the same table with different aliases. Ask: which column in copy A matches which column in copy B? Which join keeps rows that have no match? | After the Stage 2 self-join lesson |
