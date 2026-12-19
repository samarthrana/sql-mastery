# Problem-Solving Framework

Go through this **before** writing any SQL. If I'm blank, go back to step 1. Being blank usually means I haven't pinned down the output yet.

## Three things to hold (look up everything else)
1. **The order SQL works in:** FROM / JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT. That's why WHERE can't see a column alias or an aggregate.
2. **Say the grain:** "the output has one row per ___." If I can't fill the blank, I don't understand the question yet.
3. **Joins multiply rows:** joining one row to many repeats the "one" side. Count rows after every join.

## The 7 steps
1. **The requirement:** rewrite the question in plain English. What are the final columns, and what does each one mean?
2. **The data:** what is one row of each table? What are the keys, and how do the tables relate?
3. **The real problem:** do I need to…
   - combine tables?
   - compare rows of the same table?
   - find missing records?
   - calculate something?
   - aggregate?
   - filter rows (WHERE) or filter groups (HAVING)?
   - compare dates?
4. **Logical operations:** list them in plain English, with no SQL yet. For example: "pair each start with its end → subtract → average per machine → round".
5. **SQL concepts:** only now map each operation to a clause, and say why it's needed.
6. **Write it myself:** build in steps and check the intermediate result after each one.
7. **Check:** does the output match the grain? Did I handle NULLs, ties, duplicates from joins and integer division?

## When it's wrong, ask
- What did I **intend** SQL to do, and what did it **actually** do?
- Which step's intermediate result first looks different from what I expected?
