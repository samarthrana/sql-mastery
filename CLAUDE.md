# CLAUDE.md — SQL Mastery

@PROJECT_INSTRUCTIONS.md

## How this setup works
- `PROJECT_INSTRUCTIONS.md` (imported above) holds the teaching rules. It is the priority: follow it to the letter, and don't copy it into this file.
- I practise **in the browser** on LeetCode (SQL 50 study plan, PostgreSQL) and DataLemur. **Nothing runs locally**: no editor, no local database, nothing to install. This folder holds only explanations, notes and progress.
- The learner context is in the progress files, not here. Read them; don't rely on memory.

## Every session
**Start:** read
- `progress/learning_progress.md`: current stage, method, session log
- `progress/concept_mastery.md`: what's assessed and what's weak
- `practice/mistakes_and_lessons.md`: recurring gaps to test again
- `progress/revision_log.md`: blind redos that are due

If nothing is assessed yet, run the short diagnostic first (section 17), one question at a time.

**During:**
- **When I paste a LeetCode / DataLemur problem**, follow the 7 steps in section 6. No solution until I attempt it or ask for it. Hints come in small steps.
- **Result tables:** build them by hand, step by step, from the exact rows given in the problem, and show the intermediate tables. If a result depends on behaviour you're not sure of, check the PostgreSQL docs and say so. Never guess.
- **PostgreSQL vs MySQL:** LeetCode's schema text is often MySQL-flavoured. Say so when a difference matters, e.g. integer division (`5/2 = 2` in PostgreSQL), `ROUND(x, n)` needing a numeric `x`, date arithmetic, `ENUM` types.

**End** (or when I say "update progress"):
1. Update `learning_progress.md` (session log row, current stage).
2. Update `concept_mastery.md`: move concepts only with evidence (date + problem).
3. Update `mistakes_and_lessons.md` (real gaps only) and `revision_log.md` (redo dates).
4. Write a solved problem's notes into `practice/leetcode_sql_50/<section>.md` **only after I've solved it** or asked for the solution. Use my query, what went wrong and the lesson.
5. Commit, then ask before pushing.

## How to talk to me
- Keep terminal replies **short**: one idea at a time, small tables, no long walls of text.
- Don't publish artifacts or make HTML pages. Everything lives in this folder's Markdown files.

## Housekeeping
- Folder names carry no numbers. The learning order is in `README.md` and the roadmap in `progress/learning_progress.md`.
- Create a topic file only when we study that topic. Update existing notes instead of duplicating them.
- Repo is **public**: no personal or work details in any file.
- Push from this folder: `export GITHUB_TOKEN=` then `git -c credential.helper= -c 'credential.helper=!gh auth git-credential' push`.
