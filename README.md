# README — what this repo is

A private, local prep repo for a Jane Street student or new-grad internship.

One application is considered for all open roles, so this repo decides where to
spend study hours, not which application box to tick. Software Engineer and
Quantitative Trading are two separate tracks. Quantitative Research is a mix.

## Quick start

1. Read `resources.md` for the official source links.
2. Open the live New York student and new-grad roles URL in a browser. Listings
   are JavaScript-rendered; a plain fetch returns only filter controls.
3. Fill the "My scores" table in `decision-matrix.md`. Every score of 4 or 5
   needs a link to evidence.
4. Write the 60 / 30 / 10 hour split across the top three options.
5. Follow `prep/roadmap.md` from week 1.

## What is where

| File | Role |
|---|---|
| `README.md` | What this repo is and how to use it |
| `DOCS.md` | Board and single ledger; open work and closed tasks |
| `JOURNAL.md` | Why each decision was made, dated, append-only |
| `decision-matrix.md` | Weighted ranking of six tracks; owner scores and hour split |
| `resources.md` | Official links and sourcing notes |
| `roles/landscape.md` | Disciplines, application mechanics, timeline |
| `roles/software-engineer.md` | SWE role specifics |
| `roles/quantitative.md` | Trading, research and ML specifics |
| `roles/other-paths.md` | Remaining departments and roles |
| `prep/roadmap.md` | 12-week plan with checkpoints |
| `prep/coding.md` | Coding practice loop and real-language reps |
| `prep/trading-math.md` | Probability & Markets chapters and worked topics |
| `prep/projects.md` | Project ideas with checkable evidence |
| `prep/application.md` | Resume and application mechanics; no cover letter |
| `interview/swe.md` | SWE interview playbook and rubric |
| `interview/trading.md` | Trading interview playbook and rubric |
| `interview/question-bank.md` | Recorded mock prompts |
| `tasks/plan.md` | Build plan; not a ledger |

## Repo rules

- Primary sources only. Official Jane Street pages and the Probability & Markets
  PDF. Web search returned HTTP 402 on 2026-11-18, so no second-hand summaries
  were used.
- No OCaml prep. Official guidance says use your strongest language; there is
  no OCaml bonus.
- No remote. This is a local git repo. Publishing to GitHub is an owner
  decision.
- Personal data stays out. `.gitignore` excludes resumes, application answers
  and offer details.

## Keeping it current

- Re-score the matrix in weeks 0, 4 and 8. A score that changes without new
  evidence does not count.
- Record a new decision in `JOURNAL.md` with a date; never rewrite an old entry.
- Close tasks in `DOCS.md` only. `tasks/plan.md` is a plan, not a second ledger.
