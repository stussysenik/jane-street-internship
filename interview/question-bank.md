# Question bank

Practice prompts built from the topics Jane Street publishes. These are not leaked or recalled interview questions. No "aha" puzzles by design.

## SWE prompts

Use real code, narrate, test edge cases.

- Implement an order book with add, cancel and price-time matching. Expose best bid, best offer and spread.
- Build a rate limiter that supports two different windows. Explain the tradeoff between accuracy and memory.
- Write a replay tool that processes timestamped events deterministically. Discuss what happens when timestamps tie.
- Implement a small cache with eviction. Defend the eviction policy you chose.
- Parse a large delimited file and compute a statistic without loading it all into memory. Change your mind mid-problem if a better shape appears.
- Expose an API over a mutable collection. Decide out loud what happens under concurrent access.

For each: state assumptions, write runnable code, test zero/one/empty/duplicate/large, and explain one decision you would change with more time.

## Probability and counting prompts

- Two dice: probability of a sum of 7; probability of a sum of 10. Explain why the outcomes are not equally likely.
- A game has outcomes 0, 1 and 2 with probabilities 30%, 20% and 50%. Re-express it as equally likely outcomes and compute its expectation.
- Expected flips to the first head. Then expected flips to three heads in a row.
- Draw two cards without replacement. Compute a conditional probability by enumeration before using a formula.
- Repeated trials with success probability p. Derive the expected number of trials to first success and test the formula at p = 0, p = 1 and p = 1/2.
- Estimate a quantity from a small sample. What would make you doubt the estimate?

## Markets prompts

- You quote both sides of a market. Your inventory gets long. What happens to your quotes and why?
- A counterparty trades only when they know more than you. What do you change?
- Explain a spread widening in plain language to someone with no finance background.
- A trade looks profitable. Name three ways it could be an artifact of the data.

## Data and research prompts

- Given a table of events, decide which fields are noise and how you would test that.
- A model performs well in sample and badly out of sample. List causes and one test for each.
- Describe an experiment that would separate a real signal from a data-quality problem.

## How to use this bank

- Two mocks per week in phase 3, alternating tracks.
- Record the session. Score it with the rubric in `interview/swe.md` or `interview/trading.md`.
- Revisit a prompt only after a gap of at least two weeks. Re-solving from memory is not practice.
