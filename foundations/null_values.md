# NULL values

## The idea
NULL means **unknown**. It does not mean empty or zero. If a person's department is NULL, we don't know their department. It might even be IT.

## Comparisons with NULL give UNKNOWN
A condition in SQL can come out three ways: **TRUE, FALSE or UNKNOWN**.
Any `=`, `<>`, `<`, `>` with NULL gives UNKNOWN, even `NULL = NULL`.

**WHERE keeps a row only when the condition is TRUE.** FALSE and UNKNOWN are both dropped.

| dept | `dept <> 'IT'` | Kept by WHERE? |
|---|---|---|
| Sales | TRUE | yes |
| IT | FALSE | no |
| NULL | UNKNOWN | **no** |

To keep the NULL rows, ask for them explicitly:
```sql
WHERE dept <> 'IT' OR dept IS NULL
```
`col = NULL` never works. Use `IS NULL` / `IS NOT NULL`.

## AND / OR with UNKNOWN
| | Result |
|---|---|
| TRUE OR UNKNOWN | TRUE |
| FALSE OR UNKNOWN | UNKNOWN |
| TRUE AND UNKNOWN | UNKNOWN |
| FALSE AND UNKNOWN | FALSE |
| NOT UNKNOWN | UNKNOWN |

## Sorting NULLs (PostgreSQL)
ORDER BY never drops rows, so NULL needs a fixed place. PostgreSQL sorts NULL **as if it were larger than any value**:

| Sort | NULLs go |
|---|---|
| `ASC` (default) | last |
| `DESC` | **first** |

You can override it: `ORDER BY salary DESC NULLS LAST`.
⚠️ MySQL does the opposite (NULL counts as the smallest value). LeetCode problem text is often written with MySQL in mind.

## Habit
Before writing a query, go through the sample rows one by one. For each row with a NULL in a column you filter or sort on, ask: **TRUE, FALSE or UNKNOWN?**

## Sources
- [Comparison operators, IS NULL](https://www.postgresql.org/docs/current/functions-comparison.html)
- [Logical operators (truth tables)](https://www.postgresql.org/docs/current/functions-logical.html)
- [Sorting rows, NULLS FIRST / LAST](https://www.postgresql.org/docs/current/queries-order.html)
