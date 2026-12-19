# Recommended Resources

One main source and one practice source per stage. More links isn't more learning. Links checked 2026-12-19.

| Stage | Learn from | Practise on |
|---|---|---|
| Foundations | [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) · [SQLBolt](https://sqlbolt.com/) for quick interactive lessons | LeetCode SQL 50: Select |
| Joins | [DataLemur SQL tutorial](https://datalemur.com/sql-tutorial) · [PG: joins in FROM](https://www.postgresql.org/docs/current/queries-table-expressions.html) | LeetCode SQL 50: Basic Joins · [SQLZoo](https://sqlzoo.net/) |
| Aggregations | [PG: aggregate functions](https://www.postgresql.org/docs/current/functions-aggregate.html) · [PG: CASE / COALESCE / NULLIF](https://www.postgresql.org/docs/current/functions-conditional.html) | LeetCode SQL 50: Basic Aggregate, Sorting and Grouping |
| Checkpoint | — | [DataLemur SQL questions](https://datalemur.com/questions?category=SQL) |
| Subqueries and CTEs | [PG: WITH queries](https://www.postgresql.org/docs/current/queries-with.html) · [PG: subquery expressions](https://www.postgresql.org/docs/current/functions-subquery.html) | LeetCode SQL 50: Advanced Select and Joins, Subqueries · [PG Exercises](https://pgexercises.com/) |
| Window functions | [PG tutorial: window functions](https://www.postgresql.org/docs/current/tutorial-window.html) · [PG: window function list](https://www.postgresql.org/docs/current/functions-window.html) | DataLemur Advanced questions |
| Dates and strings | [PG: date/time functions](https://www.postgresql.org/docs/current/functions-datetime.html) · [PG: string functions](https://www.postgresql.org/docs/current/functions-string.html) | LeetCode SQL 50: Advanced String Functions / Regex / Clause |
| Under the hood | [Use The Index, Luke](https://use-the-index-luke.com/) · [PG: using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) | — |

**Look things up here:** the [PostgreSQL docs](https://www.postgresql.org/docs/current/) are the final word on PostgreSQL behaviour. [Mode SQL tutorial](https://mode.com/sql-tutorial/) and [Select Star SQL](https://selectstarsql.com/) are good second explanations when one source doesn't click.

**Problem banks:** [LeetCode database problems](https://leetcode.com/problemset/database/) · [HackerRank SQL](https://www.hackerrank.com/domains/sql) (quick drills only).

## From GitHub (checked 2026-12-19)
- **Use:** [SQL Murder Mystery](https://mystery.knightlab.com/) ([repo](https://github.com/NUKnightLab/sql-mysteries)). A detective story you solve with WHERE, JOINs and aggregates, in the browser. Good as a fun mixed test at the ★ Checkpoint. It runs SQLite, not PostgreSQL, so a few functions differ.
- **Skipped on purpose:**
  - LeetCode SQL 50 solution repos: they show answers before I've tried, which breaks the attempt-first rule. Many are MySQL too.
  - [XD-DENG/SQL-exercise](https://github.com/XD-DENG/SQL-exercise) and [WebDevSimplified/Learn-SQL](https://github.com/WebDevSimplified/Learn-SQL): both need a local database (SQLite / MySQL), and I only practise in the browser.
