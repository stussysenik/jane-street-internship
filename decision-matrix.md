# Decision Matrix — where the prep hours go

Filled 2026-11-18. Re-score at week 0, week 4 and week 8.

## The decision this actually makes

Jane Street says one application is considered for all open roles globally, and it is common for a candidate to be considered by more than one team.

So there is no "pick one role to apply to" decision. Apply once, name your interests, and let recruiting route you.

The matrix decides **where to spend study hours**. Three tracks, weighted by what you can actually demonstrate.

## Options

| Option | What is tested | Official source |
|---|---|---|
| Software Engineer | Real code in your strongest language; open-ended collaborative problems. No mental math, logic puzzles or OCaml bonus. | SWE prep page |
| Quantitative Trading | Problem solving, probability/statistics, coding, data analysis, general interests; phone then in-person. | Trading interviews page |
| Quantitative Research | A mix of trading and engineering interviews. | Interviewing page |
| Machine Learning | Realistic modeling problems on market-scale data. | Interviewing / ML pages |
| Strategy and Product | Analytical generalists; rotations; how quickly you learn. | SP interview guide |
| Other paths | TDOE, Data Engineering, Fundamental Research, Cybersecurity, Institutional Sales, Creative, Finance/Ops, HR, Legal. | Departments page |

## Criteria and weights

Score each option 1–5. Weighted total = sum(score × weight). Maximum = 130.

| ID | Criterion | Weight | What a 5 looks like |
|---|---|---|---|
| C1 | Demonstrated skill fit | 5 | You have shipped evidence in this domain, not just interest |
| C2 | Overlap with current prep | 4 | You already study most of what the interview tests |
| C3 | Day-to-day interest fit | 4 | You would still like the work after reading the role description |
| C4 | Numeracy comfort | 3 | Probability and mental arithmetic feel easy under time |
| C5 | Coding fluency | 3 | You write real code daily in one language you know deeply |
| C6 | Prep transfers to other firms | 2 | The same practice helps other applications |
| C7 | Visible NY student openings | 3 | Confirmed live listing in the browser, not assumed |
| C8 | Relative odds | 2 | Fewer strong applicants per seat, as far as you can tell |

C7 and C8 are provisional. The live list is JavaScript-rendered. Do not score them from memory: open the URL in `resources.md` and count.

## My scores — working thesis, 2026-11-19

Agent-filled from the accepted SWE-first direction. This is not your self-report. Replace any score you cannot back with evidence; a 4 or 5 without evidence caps at 3. C7 and C8 are guesses until you open the URL and count.

| Option | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | Total |
|---|---|---|---|---|---|---|---|---|---|
| Software Engineer | 5 | 5 | 5 | 2 | 5 | 5 | 3* | 2* | **109** |
| Quantitative Research | 3 | 3 | 4 | 4 | 4 | 3 | 3* | 1* | **84** |
| Quantitative Trading | 2 | 2 | 3 | 3 | 4 | 2 | 3* | 1* | **66** |
| Machine Learning | 2 | 2 | 1 | 3 | 5 | 4 | 3* | 1* | **65** |
| Strategy and Product | 2 | 2 | 3 | 3 | 3 | 2 | 3* | 1* | **63** |
| Other paths | 1 | 1 | 2 | 2 | 2 | 1 | 2* | 1* | **39** |

`*` = unverified. Rule still applies: every score of 4 or 5 needs a link to evidence — a repo, a problem set, a project, a course result. No evidence, cap at 3.

Result: SWE first by 25 points. Top three are SWE, Quantitative Research and Quantitative Trading. Because QR interviews mix trading and engineering, the 30% QR block and the 10% trading block are your probability-and-markets time.

## Example: programmer profile

Strong coder, moderate probability, no finance background.

| Option | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | Total |
|---|---|---|---|---|---|---|---|---|---|
| Software Engineer | 5 | 5 | 5 | 2 | 5 | 5 | 4 | 2 | **112** |
| Machine Learning | 4 | 3 | 4 | 3 | 5 | 4 | 3 | 1 | **91** |
| Quantitative Research | 3 | 3 | 4 | 3 | 5 | 3 | 3 | 1 | **84** |
| Quantitative Trading | 2 | 2 | 3 | 3 | 4 | 2 | 3 | 1 | **66** |

Winner: SWE. The official SWE page says no OCaml, no mental math, no olympiad math, no logic puzzles. This is the shortest correct path to an offer for this profile.

## Example: math-first profile

Strong probability and statistics, moderate coding.

| Option | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | Total |
|---|---|---|---|---|---|---|---|---|---|
| Quantitative Trading | 5 | 5 | 5 | 5 | 3 | 2 | 3 | 1 | **104** |
| Quantitative Research | 4 | 4 | 5 | 5 | 4 | 3 | 3 | 1 | **100** |
| Software Engineer | 3 | 3 | 3 | 4 | 3 | 5 | 4 | 2 | **86** |

Winner: Quantitative Trading, with Research a close second. Trading prep also feeds the research interview.

## Allocation rule

Apply to everything you are eligible for.

Split study hours 60 / 30 / 10 across the top three options by weighted total.

Review the split every four weeks. A score that changes without new evidence does not count.

## Topic priorities

The matrix ranks tracks. This ranks topics inside them. Detail lives in the owning files, not here.

| Order | Topic | Owner |
|---|---|---|
| 1 | Real code in one language: narrated, open-ended reps, standard library fluency | `prep/coding.md` |
| 2 | Counting, probabilities, independence, expected value | `prep/trading-math.md` §§2–6 |
| 3 | Conditional probability, making markets, adverse selection | `prep/trading-math.md` §§8–10 |
| 4 | Problem-solving tools and the four interview myths | `prep/trading-math.md` §§11–12 |
| 5 | Application mechanics, live-role check, recruiter visa question | `prep/application.md`, `resources.md`, `DOCS.md` |
