# Projects

One or two finished projects beat a folder of starters. Done means it runs, has a README, and you can explain every design decision.

Pick from the tracks your matrix ranked highest.

## For the SWE track

### Limit order book and matcher

- Implement an order book with add, cancel and match on price-time priority.
- Track bid and offer, spread and depth; expose them as a simple view.
- Why it signals: real data structures, correctness under edge cases, a domain Jane Streeters recognize.
- Done: a test suite that covers partial fills, cancels and crossed books, plus a README explaining the data structure choice.

### Event-driven replay tool

- Read a stream of timestamped events and replay them deterministically at adjustable speed.
- Why it signals: systems thinking, time handling, reproducible debugging.
- Done: same input produces the same output on every run; a documented decision about ordering.

## For the quantitative track

### Probability puzzle solver

- Implement small simulators for the guide's problems: dice sums, waiting times, simple games.
- Compare simulation with the analytic answer.
- Why it signals: numeracy plus code, and respect for checking an answer two ways.
- Done: a table of simulated versus analytic results with error explained.

### Market-making toy

- A simple quoting agent with inventory and a spread that responds to inventory.
- Add an informed counterparty and show how the agent's losses change.
- Why it signals: makes the Making Markets and Adverse Selection chapters concrete.
- Done: a short write-up of one parameter change and its effect.

## For either track

### Functional-language exploration, after the interview

- Write a small program in OCaml or another functional language purely to understand the ideas.
- Why it signals: intellectual curiosity, not interview optics.
- Explicitly not interview prep. Jane Street awards no bonus for OCaml and strongly encourages using your strongest language in the interview.
- Done: a program that does something real and a note on one idea that did not exist in your main language.

## Recommended pick: limit order book and matcher

SWE ranks first in the working matrix, so pick the SWE project with the strongest domain signal.

Why this one:

- Real data structures and correctness under edge cases, which is what the SWE interview tests.
- A setting Jane Streeters already know, so no time goes to explaining the domain.
- Open-ended. You decide what "done" means, which is the skill being measured.

Milestones, weeks 4–8:

- M1: add and cancel orders; expose best bid, best offer and spread. Tests for an empty book.
- M2: price-time priority matching, partial fills and a resting remainder. Tests for partial and full fills.
- M3: edge cases — zero quantity, duplicate order ids, cancel of a filled order, crossed book.
- M4: a view that prints the book, and a README explaining one design decision and one tradeoff.

Evidence to show:

- A passing test suite.
- The README that `prep/coding.md` requires.
- A three-minute recording of you explaining the code without notes.

Done means all four milestones pass and you can change one design choice on the fly and explain the consequence.

## Selection rule

Choose one project that matches your top matrix row. Spend weeks 4–8 on it. If a second project is genuinely useful, start it only after the first one is finished and explained.
