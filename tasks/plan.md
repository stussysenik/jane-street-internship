# Implementation Plan: Jane Street Internship Prep Repo

Source spec: owner request, 2026-11-18 — "thorough preparation for any SWE or trading internship; a learning repo; a decision matrix; private."

## Context

One Jane Street application is considered for all open roles globally. The decision matrix therefore allocates study hours, not the application itself. The repo is built from janestyreet.com primary sources fetched on 2026-11-18; the live open-roles list is JavaScript-rendered and must be checked in a browser before applying.

Planned in read-only mode using `planning-and-task-breakdown`. The ledger lives in `DOCS.md` under `## Tasks`, per the house one-ledger rule; this file is the plan, not a second checklist.

```mermaid
mindmap
  root((Land one NY internship))
    Decide where to study
      Decision matrix
      Verify live openings
    Build the tracks
      Coding and real-language reps
      Probability and markets
      Projects with evidence
    Rehearse the interviews
      SWE playbook
      Trading playbook
      Question bank
    Apply
      Resume and application
      Rolling submission
      Mock review loop
```

## Design decisions

- Primary sources only. Official pages and the Probability & Markets PDF; no second-hand interview folklore. Jane Street calls much of the online advice outdated or wrong.
- Two playbooks, not one. SWE tests code and collaboration; trading tests numeracy, probability and reasoning. Research is a mix. Merging them would dilute both.
- Weighted matrix with examples. The owner supplies scores; two example personas show how the ranking changes.
- Private means local. `git init`, no remote, `.gitignore` excludes personal data. Pushing to GitHub is a one-way door left to the owner.
- House doc roles: `README.md` = what, `DOCS.md` = board and ledger, `JOURNAL.md` = why. No `LEARNING.md` until a learning is recorded.

## Task list

Progress lives in `DOCS.md`. Items below are the plan, not a second ledger.

### Phase 1: Foundations
- Task 1: Fetch official internship, interviewing, departments, SWE-prep and trading-interview pages.
- Task 2: Extract Probability & Markets guide topics and the official interview myths.
- Task 3: Write `decision-matrix.md` with weights, blank scores and two example personas.
- Task 4: Write `roles/landscape.md` with disciplines and application mechanics.

### Checkpoint: Foundations
- Every factual claim traces to a URL in `resources.md`.

### Phase 2: Tracks
- Task 5: Write `prep/roadmap.md`, `prep/coding.md`, `prep/trading-math.md`.
- Task 6: Write `prep/projects.md` and `prep/application.md`.
- Task 7: Write `roles/software-engineer.md`, `roles/quantitative.md`, `roles/other-paths.md`.

### Checkpoint: Tracks
- Each track has evidence a human can check, not just reading assignments.

### Phase 3: Rehearsal and handoff
- Task 8: Write `interview/swe.md`, `interview/trading.md`, `interview/question-bank.md`.
- Task 9: Write `resources.md`, `DOCS.md`, `JOURNAL.md`, `README.md`, `.gitignore`.
- Task 10: `git init` and verify no remote exists.

### Checkpoint: Complete
- Owner fills the matrix self-assessment.
- Owner verifies live NY student/new-grad openings in the browser.

## Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Live role list is JS-rendered and unavailable to fetch | High | Link the exact URL and require a browser check before applying |
| Websearch returned HTTP 402 on 2026-11-18 | Medium | Use only primary pages fetched directly; label anything else as provisional |
| Owner scores the matrix on vibes | Medium | Require a link to evidence for every score of 4 or 5 |
| Repo later holds personal data | Medium | `.gitignore` excludes resumes, application answers, offer details; no remote by default |

## Open questions

- Which role wins after the owner scores the matrix? Recommendation: SWE first if coding is the strongest demonstrated skill; the official SWE page removes the math and OCaml barriers.
- Should a GitHub remote be created? One-way door; left to the owner.
