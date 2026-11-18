# Probability and markets prep

Mapped to the chapters of Jane Street's own Probability & Markets guide. Download it from `resources.md` and work in this order.

## 1. Randomness

Know: binary, discrete and continuous randomness. Objective randomness versus knowable unknowns. Subjective probability.

Practice: classify five events around you as binary, discrete or continuous. Say what information would change your probability.

## 2. Counting

Know: equal-outcome counting, distinct outcomes, permutations where order matters.

Practice: two dice summing to 7 is 6/36, not 1/11. Explain why the sums are not equally likely. Then compute the probability of a sum of 10 and explain why [5,5] is not doubled.

## 3. Probabilities

Know: probability as a function from an outcome or set of outcomes to a number from 0 to 1.

Practice: convert a non-uniform distribution into equally likely outcomes you can count. The guide uses 30% / 20% / 50% as 10 equally likely events.

## 4. Independence

Know: when outcomes do not affect each other, and when they do.

Practice: compare draws with and without replacement. State which assumption changed the answer.

## 5. Random variables

Know: a numeric outcome of a random process, and how to describe its distribution.

Practice: define a random variable for a simple game and list its full support before computing anything.

## 6. Expected value

Know: linearity of expectation, and the geometric result that a probability p gives an expected 1/p trials to first success.

Practice: expected flips to first head is 2. Then derive expected flips to three heads in a row, using the two-heads result as a stepping stone.

## 7. Confidence intervals

Know: how uncertainty shrinks with more observations, and how to sanity-check a claim against sample size.

## 8. Conditional probability

Know: updating a probability after new information. Watch for the base rate.

Practice: work a small two-case example by enumerating outcomes rather than reaching for a formula.

## 9. Making markets

Know: bids, offers, spread, inventory, and why a market maker quotes both sides.

Practice: explain what happens to your quotes when your inventory gets long. State what you are trying to avoid.

## 10. Adverse selection

Know: the other side may know more than you, and how that changes what you should quote or accept.

Practice: describe a trade you would refuse because the counterparty is better informed.

## 11. Problem-solving tools

Know from the guide:

- Try small cases, then add one player or one step and see what changes.
- Test edge cases: 0, 1, negative numbers, infinity. Look for division by zero.
- Check the order of magnitude of an answer.

## 12. Interview thoughts

The four myths are reproduced in `roles/quantitative.md`. Recite them before every trading mock.

## Rules for every problem

- Restate the question and ask for clarification.
- State your assumptions out loud.
- Start with the smallest case that is not trivial.
- Do the arithmetic slowly and check it.
- Explain why the answer is reasonable.
- If you are wrong, say so and correct it. That is part of the test.
