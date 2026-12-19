# Learning Progress

_Last updated: 2026-12-19_

## Where I am now
- **Studied:** DataLemur SQL Basics and Intermediate tutorials, including their in-lesson questions. It felt like a lot to remember at once.
- **Practising now:** LeetCode "SQL 50" study plan in PostgreSQL, first four sections only: Select (5), Basic Joins (9), Basic Aggregate Functions (8), Sorting and Grouping (7). That's 29 problems. LeetCode tracks which ones are solved. Skip any Premium-locked problem.
- **My known gap (self-reported):** I understand concepts one at a time but struggle when a problem needs two or three of them together.
- **Level (diagnostic, 2026-12-19):** beginner. I know the clauses and have solved some easy problems. The diagnostic stopped after Q2 because I chose to end it. What it showed: NULL handling and turning logic into a JOIN are the first gaps. See `concept_mastery.md`.
- **LeetCode solved (as of 2026-12-19):** Select 5/5. Basic Joins 5 so far: Replace Employee ID With The Unique Identifier, Product Sales Analysis I*, Customer Who Visited but Did Not Make Any Transactions, Rising Temperature, Average Time of Process per Machine*. (* = solved with ChatGPT's help, so not counted as independent.) Next unsolved: Employee Bonus.
- **Current stage:** Stage 1 (Foundations), focus on NULL and three-valued logic, then the LeetCode Select section.
- **How I like to learn:** short replies, small tables, one thing at a time. Long walls of text in the terminal don't work for me.

## How I practise
1. Have an honest **10-minute attempt** before asking for any hint.
2. Hints come in small steps, never the full solution unless I ask for it.
3. Every mistake that shows a real gap goes in `../practice/mistakes_and_lessons.md`.
4. **Redo it blind a week later**, logged in `revision_log.md`.
5. Pace: about 2 problems per 30-minute weekday session.
6. Advanced topics come later, one lesson at a time: learn the lesson, then 2–3 problems that use it.
7. HackerRank SQL is only for quick drills on a weak topic.

## Roadmap
Each stage ends with a **gate**. A stage is done when I meet the gate, not when the time runs out.

| # | Stage | What it covers | Practice | Gate (done when…) |
|---|---|---|---|---|
| 1 | Foundations | How a query reads data, logical execution order, SELECT / WHERE / ORDER BY / LIMIT, NULL and three-valued logic, data types, casting (`::numeric`, integer division) | LeetCode: Select | I can explain the execution order with an example and predict what a query returns, NULL rows included |
| 2 | Joins | INNER / LEFT, matched vs unmatched rows, finding missing records, SELF JOIN, CROSS JOIN, join fan-out (rows multiplying), a condition in ON vs in WHERE | LeetCode: Basic Joins | I can draw the joined table by hand before writing the query |
| 3 | Aggregations | COUNT(*) vs COUNT(col) vs COUNT(DISTINCT), SUM / AVG with NULLs, GROUP BY and the grain, HAVING vs WHERE, conditional aggregation with CASE, ROUND with numeric, NULLIF to avoid dividing by zero | LeetCode: Basic Aggregate + Sorting and Grouping | I say the grain ("one row per ___") before writing, and pick WHERE vs HAVING correctly every time |
| ★ | **Checkpoint** | All of stages 1–3 combined | DataLemur SQL questions | DataLemur Easy without notes; most Mediums with ≤1 lookup, about 15 min each |
| 4 | Subqueries and CTEs | Scalar subqueries, IN / EXISTS / NOT EXISTS, correlated subqueries, derived tables, WITH (CTEs) | LeetCode: Advanced Select and Joins, Subqueries | I can split a hard problem into named steps with CTEs |
| 5 | Window functions | ROW_NUMBER / RANK / DENSE_RANK, PARTITION BY, LAG / LEAD, running totals, frames | DataLemur Advanced + matching LeetCode problems | I can explain why a window keeps rows when GROUP BY collapses them, and solve "top N per group" |
| 6 | Dates and strings | Dates are woven in from stage 1; this adds string functions, pattern matching and regex | LeetCode: Advanced String Functions / Regex / Clause | I can work out date and string logic without looking up syntax every time |
| 7 | Under the hood | Constraints, indexes, reading EXPLAIN, basic optimisation | Use The Index, Luke | I can explain why a query is slow and what an index changes |

Why CTEs come before window functions: "top 3 per group" needs a window function **inside** a CTE or subquery, because window results can't be filtered in WHERE.

## Session log
| Date | What we did | Next |
|---|---|---|
| 2026-12-19 | Set up the project, roadmap and progress files | Diagnostic assessment (a few practical questions) |
| 2026-12-19 | Diagnostic Q1 (WHERE `<>` + NULL + ORDER BY DESC) and Q2 (self join, started). Ended early by choice. Placed at Stage 1. | Employee Bonus (LeetCode, Basic Joins): LEFT JOIN + the NULL gap. Then the rest of Basic Joins |
