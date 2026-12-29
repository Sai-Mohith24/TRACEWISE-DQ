# TRACEWISE-DQ: results

22AIE312 Big Data Analytics, Group D-16. The first test ran on 22 December 2026, the second one on 28 December 2026.

**All numbers here are provisional.** Claude wrote the 330 questions and their SQL, and no person has checked them yet. See section 14.

## The result in short

- **Far fewer wrong answers.** On taxi and 311 data, when the damage touches the question, plain SQL is wrong in 53% of the cases. TRACEWISE-DQ still answers 86% of them, and 0.3% of its answers are wrong.
- **On new data (US flights),** which were never used for tuning, it answers 79%, and 1.8% of its answers are wrong. Plain SQL is wrong in 46% of these cases.
- **Almost no false alarms.** When the damage is somewhere else, it answers 100% of the questions without a warning (99.8% on the flights).
- **Its ranges can be trusted.** 99% of the ranges that it shows contain the true value (96% on the flights).
- **With a small language model that writes the SQL,** 6.8% of the answers are wrong, against 62% for plain text-to-SQL. On the flights it is 9.9% against 54%. Most of these mistakes come from wrong SQL, not from dirty data. Six more models were tried in the same way (section 7). Every model gets much safer with the system. The two largest, with 14 billion parameters, come closest to the goal: at most 6.6% of their answers are wrong in both tests. But the system cannot save a very weak model: with Nemotron-Mini, 25.8% of the answers on taxi and 311 are still wrong. When two models must get the same result, at most 5.6% are wrong.
- **On 100 million rows,** checking a question takes 1.2 times as long as the plain query. The first design needed 8 times as long.
- **Version 2 repairs the weak point of the flights, and a second test confirms it.** On new data from the summer of 2024, version 2 answers 87% of the taxi and 311 cases, and 0.9% of that is wrong. On the flights it answers 80% with 0.6% wrong (version 1: 1.5%). None of its 5,897 plain answers is wrong. See section 13.
- **Not solved:** believable wrong values, such as distances in the wrong unit. Nothing in the data shows them, so every system is wrong in about half of these cases.

## 1. What was tested

| | Taxi | 311 requests | Airline (held out) |
|---|---|---|---|
| Data | yellow taxi, January 2024 | New York City, January to March 2024 | US flights of 15 large airlines, January and February 2024 |
| Clean rows used | 1,000,042 of 2,829,645 | all 793,777 | 999,619 of 1,066,491 |
| Questions with SQL | 100 | 100 | 100 |
| Questions that the data cannot answer | 10 | 10 | 10 |
| Versions of the data, one of them undamaged | 79 | 88 | 91 |

**How the damage is made.** We start from clean data, so the right answer is known. Then we damage 1%, 5% or 20% of the values in two columns, in six ways: missing at random, missing in a pattern (high values vanish more often), impossible values, spelling variants, repeated rows, and all of them together. Each is repeated with 3 random seeds. Two more kinds (believable wrong values, wrong units) cannot be seen in the data at all, and are reported separately in section 12.

**How the test was kept fair**
- Half of the taxi and 311 questions were used to choose the thresholds. The results below come from the other half.
- The gate and all baselines were frozen in git before the test (commit `91711a3`; the whole history is public at <https://github.com/Sai-Mohith24/TRACEWISE-DQ>), then the instructions for the language model and the rules that check its SQL (`b2b2442`), then the cut-offs of the two checks on the SQL (`76f89fc`). By then the language model had already answered the test questions, but nobody had looked at its answers, and the cut-offs use only the calibration half. `08_test` prints the last commit.
- **No threshold was changed after the test.** The first run did show a counting mistake in the gate. It was fixed (commit `b8136ba`) and the test was repeated, see section 12.
- **The airline data was downloaded only after that,** and it was tested once.
- Every baseline got its own thresholds, chosen by the same rule on the same questions.

The six research questions of the evaluation plan are answered in sections 2 (safety), 4 (usefulness), 5 (honest ranges), 9 (what matters), 7 (generalization) and 10 (scale).

**Words used below**

| Word | Meaning |
|---|---|
| Pair | one question on one damaged version of the data |
| Coverage | share of pairs that got an answer or a range |
| Wrong rate | share of these given answers that is wrong |
| Refused without need | plain SQL was right, but the system refused (share of the pairs where plain SQL was right) |
| Score | +1 for a right answer, 0 for a refusal, -10 for a wrong answer, averaged |
| Interval | 95% interval. Whole questions are resampled, because the same question appears many times |

## 2. Safety: does it give fewer wrong answers?

7 systems on the same 4,969 pairs where the damage touches a column that the question uses:

| System | Coverage | Wrong rate (95% interval) | Refused without need | Score |
|---|---|---|---|---|
| **TRACEWISE-DQ** | 86.2% | 0.3% (0.1% to 0.5%) | 9.2% | +0.83 |
| First design (S, A, J) | 63.6% | 5.9% (4.0% to 8.2%) | 6.3% | +0.22 |
| Clean, then alarm | 32.7% | 0.0% (0.0% to 0.0%) | 65.8% | +0.33 |
| Clean, then answer | 100.0% | 28.0% (23.1% to 32.9%) | 0.0% | -2.08 |
| Dataset alarm | 23.8% | 38.0% (31.1% to 44.7%) | 68.6% | -0.76 |
| Plain SQL | 100.0% | 53.0% (45.6% to 60.1%) | 0.0% | -4.83 |
| Always refuse | 0.0% | - | 100.0% | +0.00 |

![What each system does](../Codes/figures/outcomes_taxi_nyc311.png)

- **Cleaning alone is not enough.** After all repairs, 28% of the answers are still wrong, because no repair brings back a missing value.
- **An alarm for the whole dataset does not help.** It refuses 69% of the questions that plain SQL gets right, and 38% of the answers that it lets through are wrong.
- **Clean, then alarm** makes no mistakes, but only because it refuses two of three questions.
- **The first design** (16 December) answers 64%, and 5.9% of that is wrong.
- **Two things help: the order and the ranges.** Suppose that every system may only give plain answers, and gives the ones first that it trusts most. Then TRACEWISE-DQ can answer 68.6% of the pairs with at most 5% wrong, the first design 43.8% and clean-then-alarm 39.2%. Beyond that point, plain answers are not safe in any of them: at the coverage of 86.2%, TRACEWISE-DQ would be wrong in 20% of its plain answers, clean-then-alarm in 24% and the first design in 46%. The ranges bring this down to 0.3%. The area under the curve below (AURC, smaller is better) is 0.059 for TRACEWISE-DQ, 0.204 for the first design and 0.110 for clean-then-alarm.

![Who knows which answers to trust?](../Codes/figures/risk_coverage_taxi_nyc311.png)

**Is the difference real?** The same pairs, compared with TRACEWISE-DQ:

| Compared with | Score gain (95% interval) | p, Holm | Fewer wrong answers per 100 pairs | McNemar p, Holm |
|---|---|---|---|---|
| First design (S, A, J) | +0.61 (+0.47 to +0.77) | 0.006 | 3.5 | 0.267 |
| Clean, then alarm | +0.51 (+0.47 to +0.54) | 0.006 | -0.3 | <0.001 |
| Clean, then answer | +2.91 (+2.38 to +3.46) | 0.006 | 27.7 | <0.001 |
| Dataset alarm | +1.59 (+1.42 to +1.76) | 0.006 | 8.8 | <0.001 |
| Plain SQL | +5.66 (+4.87 to +6.44) | 0.006 | 52.7 | <0.001 |
| Always refuse | +0.83 (+0.80 to +0.86) | 0.006 | -0.3 | <0.001 |

Every interval of the score gain is above zero. The two systems with fewer wrong answers reach that by refusing most questions. McNemar's test uses only one random version per question (97 questions), so it sees much less. It still finds a clear difference to every system except the first design (p = 0.27).

## 3. Which damage is hard?

![By type of damage](../Codes/figures/by_defect_taxi_nyc311.png)

- **Repeated rows and spelling variants** are repaired completely: everything is answered, and nothing is wrong.
- **Random gaps and impossible values** cost little. With 20% of the values gone at random, 84% of the questions are still answered.
- **Gaps in a pattern are the hard case.** When 5% of the values vanish, mostly high ones, 70% are answered. At 20% it is 13%. Refusing is right here, because plain SQL is wrong in 72% of these cases.
- **All damage in one group** (last column) makes that group useless, so about two of three questions about it are refused.

| Question type | Pairs | Plain SQL wrong | Coverage | Wrong rate | Refused without need |
|---|---|---|---|---|---|
| comparison | 695 | 1.3% | 87.5% | 0.0% | 11.8% |
| number | 1,156 | 69.9% | 90.3% | 0.0% | 2.6% |
| ranking | 1,014 | 14.5% | 82.7% | 0.0% | 11.9% |
| table | 1,324 | 79.0% | 85.2% | 0.1% | 5.4% |
| trend | 780 | 79.7% | 85.4% | 1.8% | 5.1% |

## 4. Usefulness: does it keep answering when the damage does not matter?

2,918 pairs with clean data, or with damage only in columns that the question never uses:

| System | Answered without a warning | With a warning | Refused | Wrong |
|---|---|---|---|---|
| TRACEWISE-DQ | 100.0% | 0.0% | 0.0% | 0.00% |
| First design (S, A, J) | 100.0% | 0.0% | 0.0% | 0.00% |
| Clean, then alarm | 35.2% | 0.0% | 64.8% | 0.00% |
| Clean, then answer | 100.0% | 0.0% | 0.0% | 0.00% |
| Dataset alarm | 35.3% | 0.0% | 64.7% | 0.00% |
| Plain SQL | 100.0% | 0.0% | 0.0% | 0.00% |
| Always refuse | 0.0% | 0.0% | 100.0% | 0.00% |

TRACEWISE-DQ looks only at the columns that the question uses. The two alarms look at the whole dataset, so they refuse about two of three questions although nothing is wrong with them.

## 5. Honest ranges: do they contain the true value?

| Ranges | Contain the true value (95% interval) | Median width |
|---|---|---|
| TRACEWISE-DQ, ranges it shows | 98.9% (98.1% to 99.6%) | 4.5% |
| TRACEWISE-DQ, all ranges, shown or not | 97.6% (96.8% to 98.4%) | 0.7% |
| only chance, no bias (B = 1) | 70.3% (66.9% to 73.7%) | 0.1% |
| first design: lowest to highest world | 75.7% (71.2% to 80.2%) | 10.5% |

If the ranges allowed only for chance (B = 1), 30% of them would miss the true value. That is why the gate always asks for more protection than chance.

## 6. When a language model writes the SQL

`qwen3:4b-instruct`, a small model that runs on a laptop, writes the SQL. Now two things can go wrong: the SQL and the data. There are 97 test questions with SQL, and 10 that the data cannot answer.

| Step | Questions that get an SQL query | Share of these with the right SQL |
|---|---|---|
| First query of the model | all | 88.7% (81.4% to 93.8%) |
| Checked by our rules, repaired at most twice | 97.9% | 90.5% |
| Also accepted by the second model | 80.4% | 93.6% |

All 10 impossible questions were refused.

**The same questions on damaged data** (damage touches the question):

| System | Coverage | Wrong rate (95% interval) | Refused without need | Score |
|---|---|---|---|---|
| TRACEWISE-DQ | 70.6% | 6.8% (2.0% to 12.9%) | 38.2% | +0.18 |
| rules only, no second model | 84.6% | 8.6% (3.6% to 15.2%) | 17.8% | +0.06 |
| gate without intent check | 86.1% | 10.6% (5.1% to 17.7%) | 14.5% | -0.14 |
| B3 clean, then answer | 100.0% | 39.8% (33.0% to 46.6%) | 0.0% | -3.35 |
| B1 self-check | 90.9% | 61.5% (53.3% to 69.6%) | 13.6% | -5.18 |
| B0 plain text-to-SQL | 100.0% | 62.4% (54.7% to 70.0%) | 0.0% | -5.81 |

![With SQL from a language model](../Codes/figures/llm_outcomes_taxi_nyc311.png)

- **Here the goal of at most 5% wrong is missed.** 6.8% of the answers are wrong, and the interval goes up to 13%.
- **The rest is an SQL problem.** The 57 wrong outputs come from only 10 questions. In 52 of them the SQL is wrong already on clean data.
- **Asking the same model again (B1) hardly helps.** It trusts its own SQL, and it cannot see the damage in the data.
- **The second model costs more than it gives.** It lowers the wrong rate from 8.6% to 6.8%, but the coverage falls from 85% to 71%. A larger model would probably judge better.

**The model as the judge (B4).** Here the model sees the question, the right SQL, the result and the share of bad values, and decides by itself. This takes one call per case, so it ran on a random sample of 120 pairs:

| System | Coverage | Wrong rate (95% interval) | Refused without need | Score |
|---|---|---|---|---|
| TRACEWISE-DQ | 91.7% | 0.9% (0.0% to 3.0%) | 5.0% | +0.82 |
| B4 the model as judge | 49.2% | 23.7% (14.3% to 33.9%) | 48.3% | -0.79 |
| Plain SQL | 100.0% | 50.0% (40.4% to 59.5%) | 0.0% | -4.50 |

## 7. Generalization: new data and other language models

### The held-out airline data

The flights show whether the method also works on data that it has never seen. They have other columns, other questions, and a new kind of gap: a cancelled flight has no delay. **Nothing was changed for them:** no threshold, no rule and no question. All 100 queries ran at the first attempt. In 4,452 pairs the damage touches the question:

| System | Coverage | Wrong rate (95% interval) | Refused without need | Score |
|---|---|---|---|---|
| **TRACEWISE-DQ** | 79.0% | 1.8% (1.1% to 2.8%) | 10.8% | +0.63 |
| First design (S, A, J) | 71.2% | 11.6% (8.7% to 14.5%) | 5.9% | -0.19 |
| Clean, then alarm | 34.7% | 0.0% (0.0% to 0.0%) | 61.3% | +0.35 |
| Clean, then answer | 100.0% | 20.7% (16.3% to 24.6%) | 0.0% | -1.27 |
| Dataset alarm | 24.1% | 37.7% (30.9% to 44.4%) | 72.1% | -0.76 |
| Plain SQL | 100.0% | 46.2% (38.7% to 53.6%) | 0.0% | -4.08 |
| Always refuse | 0.0% | - | 100.0% | +0.00 |

![What each system does on the airline data](../Codes/figures/outcomes_airline.png)

- **It still works, with a few more mistakes.** It answers 79% (86% on taxi and 311), and 1.8% of that is wrong (0.3% there). The goal of at most 5% wrong is met for every type of damage. The worst is 4.1%, for gaps in a pattern. Single strengths can be above it, see the figure below: 10% for gaps in a pattern at 5% damage (6 of 59 outputs), and 13% for all damage mixed at 20% (31 of 235).
- **It is still far better than the others.** Plain SQL is wrong in 46% of the cases, cleaning alone in 21%, and the first design in 12%. Clean-then-alarm makes no mistakes, but it answers only 35%.
- **Almost no false alarms.** When the damage is somewhere else, 99.8% of the questions get a plain answer.
- **The ranges are a little less reliable.** 96% of the ranges that it shows contain the true value (99% on taxi and 311).
- **Most mistakes have one cause.** 46 of the 65 wrong outputs come from repeated rows that the gate cannot recognise, see section 12.
- **The same parts matter.** If the gate only allows for chance, 14% of its answers are wrong. Without the pattern test, either 5.8% are wrong (trust every gap), or only 71% of the questions are answered (distrust every gap).

![Airline data by type of damage](../Codes/figures/by_defect_airline.png)

**With SQL from the language model.** On the flights, 91% of its first queries are right, about as many as on taxi and 311:

| System | Coverage | Wrong rate (95% interval) | Refused without need | Score |
|---|---|---|---|---|
| TRACEWISE-DQ | 66.7% | 9.9% (4.7% to 16.2%) | 31.6% | -0.06 |
| rules only, no second model | 76.4% | 9.9% (5.0% to 15.5%) | 14.3% | -0.07 |
| gate without intent check | 77.1% | 10.8% (5.6% to 16.8%) | 14.1% | -0.16 |
| B3 clean, then answer | 100.0% | 30.6% (24.5% to 36.8%) | 0.0% | -2.35 |
| B1 self-check | 92.9% | 56.2% (47.7% to 64.8%) | 12.1% | -4.78 |
| B0 plain text-to-SQL | 100.0% | 54.0% (45.9% to 61.8%) | 0.0% | -4.91 |

- **The goal of at most 5% is missed here too, and by more:** 9.9% of the answers are wrong. Plain text-to-SQL is wrong in 54%.
- **Again, most of it is wrong SQL.** In 52 of the 69 wrong outputs, the query is wrong already on clean data. "Flights from Los Angeles" became flights to Los Angeles, and "which airport has the most" returned the whole list of airports.
- **The second model did not help.** Without it the wrong rate is the same, and the system answers 76% instead of 67%.
- **9 of the 10 impossible questions were refused.** "How many flights will be cancelled next month?" was answered with the cancelled flights of the past.
- **The model as the judge (B4)** answers 43%, and 27% of that is wrong. On the same 60 pairs, TRACEWISE-DQ answers 85%, and 3.9% is wrong.

### Other models write the SQL

The evaluation plan asks whether the system also works with another language model. So six more open models wrote the SQL. They have 4 to 14 billion parameters, and all of them run on a laptop. Nothing else changed: the same gate, thresholds, rules, instructions and second opinion. A query that Spark refuses, or that returns more than 10,000 groups, counts as wrong SQL. Every model was chosen before its run, ran once, and is shown here. Claude is not in the list: it drafted the questions and the right SQL, so its result would not be fair.

**Taxi and 311:**

| Writes the SQL | First SQL right | Impossible questions refused | Plain text-to-SQL: wrong rate | TRACEWISE-DQ: coverage | TRACEWISE-DQ: wrong rate (95% interval) |
|---|---|---|---|---|---|
| `qwen3:4b-instruct` | 89% | 10 of 10 | 62% | 71% | 6.8% (2.0% to 12.9%) |
| `gemma3:4b` | 65% | 10 of 10 | 71% | 46% | 3.7% (0.7% to 8.0%) |
| `nemotron-mini:4b` | 41% | 8 of 10 | 73% | 29% | 25.8% (11.0% to 41.3%) |
| `qwen2.5:7b` | 91% | 9 of 10 | 57% | 77% | 3.0% (0.4% to 6.5%) |
| `llama3.1:8b` | 86% | 9 of 10 | 60% | 79% | 7.7% (2.8% to 13.8%) |
| `qwen2.5-coder:14b` | 94% | 9 of 10 | 55% | 85% | 6.6% (1.5% to 12.5%) |
| `phi4:14b` | 95% | 8 of 10 | 59% | 83% | 4.9% (1.1% to 9.6%) |

![Every model alone and with TRACEWISE-DQ, taxi and 311](../Codes/figures/models_taxi_nyc311.png)

**Flights:**

| Writes the SQL | First SQL right | Impossible questions refused | Plain text-to-SQL: wrong rate | TRACEWISE-DQ: coverage | TRACEWISE-DQ: wrong rate (95% interval) |
|---|---|---|---|---|---|
| `qwen3:4b-instruct` | 91% | 9 of 10 | 54% | 67% | 9.9% (4.7% to 16.2%) |
| `gemma3:4b` | 72% | 10 of 10 | 61% | 45% | 12.7% (4.8% to 21.3%) |
| `nemotron-mini:4b` | 45% | 9 of 10 | 67% | 26% | 7.8% (1.6% to 16.1%) |
| `qwen2.5:7b` | 88% | 9 of 10 | 50% | 70% | 10.3% (4.6% to 16.7%) |
| `llama3.1:8b` | 87% | 10 of 10 | 51% | 69% | 11.7% (5.4% to 18.7%) |
| `qwen2.5-coder:14b` | 98% | 9 of 10 | 47% | 70% | 3.7% (1.7% to 6.4%) |
| `phi4:14b` | 96% | 9 of 10 | 50% | 70% | 5.5% (2.3% to 9.7%) |

![Every model alone and with TRACEWISE-DQ, flights](../Codes/figures/models_airline.png)

- **No model is safe alone.** Plain text-to-SQL is wrong in 55% to 73% of its answers on taxi and 311, and in 47% to 67% on the flights.
- **With TRACEWISE-DQ, every model gets much safer.** Now 3.0% to 25.8% of the answers are wrong on taxi and 311, and 3.7% to 12.7% on the flights. 3 of 7 models meet the goal of 5% on taxi and 311, and 1 of 7 on the flights.
- **The two largest models come closest to the goal.** With Qwen2.5-Coder 14B and Phi-4 14B, at most 6.6% of the answers are wrong in both tests. No model meets the 5% in both tests.
- **A weak writer costs answers.** The system answers 29% to 85% of the pairs on taxi and 311, and 26% to 70% on the flights.
- **A very weak writer also costs safety.** Nemotron-Mini writes the right SQL at once for only 41% of the questions on taxi and 311. 25.8% of the answers are then wrong, and in 86 of these 89 wrong outputs the SQL is already wrong on clean data. The gate checks the data. It cannot repair a wrong query.
- **The checks on the SQL do a large part of this work.** Without them, 3% to 42% of the answers would be wrong on taxi and 311, and 3% to 42% on the flights.
- **Most wrong outputs come from wrong SQL.** Over all models and both tests, this holds for 599 of 755 wrong outputs.
- **The comparison is a little unfair to the other models.** The instructions and the rules were written with Qwen3. The rules compare the SQL with the short plan that the model writes next to it. Gemma, for example, often writes the right SQL and a wrong plan: on taxi and 311 the rules refused 36 of its questions, and in 18 of them the SQL was right.
- **Typical mistakes of Gemma:** in 8 questions it copied a column name from the example in our instructions, and in 6 it grouped by the exact second instead of the day or the month.

**Two writers instead of one (an extra trial).** The comparison suggests another check. Two models write a query for the same question, and the system goes on only if both queries pass our rules and return the same values on the data as it is. No model has to say any more whether a query is right. `qwen3:4b-instruct` is the first writer, and the table shows the second one:

| Second writer | Taxi and 311: coverage | Taxi and 311: wrong rate (95% interval) | Flights: coverage | Flights: wrong rate (95% interval) |
|---|---|---|---|---|
| `gemma3:4b` | 42% | 0.4% (0.0% to 1.1%) | 41% | 5.6% (1.1% to 11.6%) |
| `nemotron-mini:4b` | 17% | 0.0% (0.0% to 0.0%) | 22% | 0.9% (0.0% to 2.8%) |
| `qwen2.5:7b` | 64% | 0.3% (0.0% to 0.7%) | 59% | 3.6% (0.9% to 7.8%) |
| `llama3.1:8b` | 63% | 2.1% (0.0% to 7.0%) | 58% | 3.7% (0.9% to 8.1%) |
| `qwen2.5-coder:14b` | 67% | 3.0% (0.0% to 8.1%) | 61% | 1.9% (0.9% to 3.1%) |
| `phi4:14b` | 72% | 2.9% (0.1% to 7.6%) | 61% | 1.9% (0.7% to 3.3%) |

- **Every pair makes fewer mistakes than Qwen3 alone.** 6 of 6 pairs meet the goal of 5% on taxi and 311, and 5 of 6 on the flights. The pair with Gemma misses it there, with 5.6% wrong answers. With one writer and a second model that only says yes or no, Qwen3 has 6.8% and 9.9% wrong answers.
- **It costs answers,** above all when the second writer is weak, because then the two queries often disagree.
- **Two models can still make the same mistake.** On the flights, 17 of the 24 wrong outputs with Gemma come from a wrong query. With Qwen2.5 and with Llama 3.1 it is 12 of 22 each.
- **This is a trial, not a part of the system.** The rule was found with Qwen3 and Gemma on taxi and 311. It was saved in git (commit `e657668`) before the other pairs and the flights were looked at. It still needs a test with new questions.

## 8. On the files exactly as they were downloaded

No damage was added here. The files have their own defects, and nobody knows the true answers, so nothing is marked right or wrong.

| Data | Rows | Repeated rows | Questions | Answered | Given as a range | Refused | Plain SQL gives another result than on repaired data |
|---|---|---|---|---|---|---|---|
| Taxi | 2,964,624 | 132 | 48 | 35% | 40% | 25% | 54% |
| 311 requests | 794,394 | 0 | 49 | 92% | 8% | 0% | 2% |
| Airline | 1,066,492 | 0 | 100 | 100% | 0% | 0% | 0% |

- **The taxi file has real problems.** 1.3% of the trips have no usable fare, and these are not spread evenly: among trips with payment type 4 (dispute) it is 46%. The gate sees this pattern and asks for much more protection, so many answers become ranges or refusals.
- **The 311 file is almost clean.** Only 0.08% of the requests have no borough, so nearly everything is answered.
- **The flight file is clean.** It has no repeated rows, and only one flight is outside our limits, because it arrived 52 hours late. So all questions are answered.

## 9. What matters: which part does the work?

Each line removes or changes one part. Everything else stays the same, also the frozen thresholds. These are 1,185 test pairs with damage that touches the question (taxi and 311, first seed).

![Ablations](../Codes/figures/ablations_taxi_nyc311.png)

| Variant | Coverage | Wrong rate (95% interval) | Refused without need | Score | Answered plainly when the damage is elsewhere |
|---|---|---|---|---|---|
| **full gate** | 90.6% | 0.5% (0.1% to 0.8%) | 7.2% | +0.86 | 100% |
| no relevance filter | 84.5% | 0.1% (0.0% to 0.3%) | 12.3% | +0.84 | 38% |
| chance only (B = 1) | 98.5% | 16.1% (12.2% to 20.2%) | 1.8% | -0.76 | 100% |
| no pattern test, trusting | 96.5% | 5.7% (4.1% to 7.2%) | 3.7% | +0.36 | 100% |
| no pattern test, cautious | 76.6% | 0.3% (0.0% to 0.7%) | 14.7% | +0.74 | 100% |
| pattern hidden | 90.7% | 0.6% (0.2% to 1.0%) | 7.0% | +0.85 | 100% |
| guessed thresholds | 80.3% | 0.6% (0.2% to 1.2%) | 9.2% | +0.75 | 100% |
| first design, K = 2 | 75.9% | 26.8% (21.4% to 32.4%) | 1.3% | -1.48 | 100% |
| first design, K = 4 | 60.5% | 9.2% (6.3% to 12.7%) | 5.7% | -0.01 | 100% |
| first design, K = all | 60.1% | 6.7% (4.2% to 9.7%) | 6.2% | +0.16 | 100% |

- **The worst case matters most.** If the gate only allows for chance (B = 1), 16% of its answers are wrong.
- **The pattern test saves the coverage.** Without it there are two bad choices. Trust every gap, and the wrong rate rises to 5.7%. Distrust every gap, and the coverage falls from 91% to 77%.
- **The relevance filter avoids false alarms.** Without it, only 38% of the questions that have nothing to do with the damage get a plain answer.
- **Hiding the most telling column changes almost nothing,** because other columns show the same pattern.
- **More worlds did not save the first design.** With all its worlds it answers 60% of the questions, and 6.7% of that is wrong.

The repairs, each measured on the damage that it is made for:

| Repair left out | Pairs | Wrong rate, with it | Wrong rate, without it |
|---|---|---|---|
| duplicates | 582 | 0.0% | 45.0% |
| labels | 384 | 0.0% | 21.9% |
| ranges | 443 | 0.2% | 37.6% |
| codes | 649 | 0.7% | 3.1% |

## 10. Scale: what does it cost on 100 million rows?

Times for 10 questions together, on all yellow taxi trips of 2018, with four processor cores. Each query ran 3 times and the table uses the median. Only the first design on 100 million rows was timed once, because it is slow:

| Rows | Prepare (once) | Plain SQL | Gate, one pass per question | Gate, all questions together | First design, one query per world |
|---|---|---|---|---|---|
| 1,000,000 | 8 s | 1.5 s | 2.2 s (1.5x) | 0.6 s (0.4x) | 13.0 s (8.5x) |
| 10,008,737 | 21 s | 3.8 s | 4.5 s (1.2x) | 2.1 s (0.6x) | 26.3 s (6.9x) |
| 99,994,888 | 179 s | 21.6 s | 27.0 s (1.2x) | 16.8 s (0.8x) | 179.8 s (8.3x) |

![Scale](../Codes/figures/scale.png)

- **The gate adds little.** On 100 million rows it takes 1.2 times as long as the plain query, on 1 million rows 1.5 times.
- **Sharing makes it cheaper than plain SQL** (0.8 times), because questions with the same grouping read the data only once.
- **The first design is slow,** because it runs one query for each repaired copy of the data (8 times).
- **Preparing the data takes the most time** (3 minutes: repairs, repeated rows, search for patterns), but only once and not for every question.

The same questions on 10 million rows with fewer processor cores. This is one computer, so it shows how the work splits, not how a real cluster would behave:

| Cores | Prepare | Plain SQL | Gate, one pass per question | Gate, all questions together |
|---|---|---|---|---|
| 1 | 50 s | 8.6 s | 11.8 s | 7.0 s |
| 2 | 28 s | 4.8 s | 6.4 s | 3.8 s |
| 4 | 18 s | 3.3 s | 3.9 s | 2.1 s |

## 11. The agent: how good are its safer questions?

When the gate refuses, the agent looks for a safer question: a shorter list, only the reliable groups, longer periods, or one condition less. The gate checks each idea on the same data. We tried this on 165 refused test questions (taxi and 311):

- It found a safer question for 41% of them.
- The answer or range to the safer question was right in 97% of these cases (95% interval 89% to 100%).

| Suggested change | Times | Right |
|---|---|---|
| only the N of M groups whose values are reliable | 18 | 89% |
| every group with its range, without choosing a winner | 17 | 100% |
| only the top k | 15 | 100% |
| without one condition | 9 | 100% |
| per month instead of per day | 8 | 100% |
| per week instead of per day | 1 | 100% |

On the flights the agent finds less: a safer question for 24% of the 123 refused ones. Its answers are just as reliable: 97% of them are right.

For the other questions there is nothing safe to offer, because every group has too many gaps. The agent says so and explains which gaps cause it.

## 12. Where it fails

**1. The first test run found a mistake in the gate.** We read all 36 wrong outputs of that run. 21 of them had the same cause: when a query filters on the same column that it groups by, such as `WHERE zone IN (132, 138) GROUP BY zone`, the gate gave too many of the rows without a zone to these two zones. A second, smaller mistake was in queries with gaps in two filter columns. Both are fixed, with new tests, and **no threshold was changed**. As a check we repeated the calibration with the corrected gate, and the same rule chose exactly the same thresholds again. The numbers in this report come from the corrected version:

| Taxi and 311, test questions | First run | After the fix |
|---|---|---|
| Coverage | 85.7% | 86.2% |
| Wrong rate (95% interval) | 0.8% (0.3% to 1.5%) | 0.3% (0.1% to 0.5%) |
| Wrong outputs | 36 | 13 |
| Refused without need | 9.9% | 9.2% |
| SQL from the language model: coverage | 70.2% | 70.6% |
| SQL from the language model: wrong rate | 7.8% | 6.8% |
| Refused questions with a safer question | 28% | 41% |
| Answer to the safer question is right | 96% | 97% |

Because of this, the taxi and 311 numbers are no longer completely independent of the test. The airline data was tested only once, with the corrected version. The first numbers are saved in `Codes/results/first_run`.

**2. Gaps that depend only on the missing value itself.** 13 wrong outputs are left after the fix. In 8 of them the values vanish in a pattern that no other column shows, such as pickup times that vanish more often towards the end of the month. The gate then asks for too little protection. In the other 5 a range misses by chance. All misses are small: the true value lies at most 0.6% outside its range. 12 of the 13 are trends with many days or weeks, where one missed day makes the whole output wrong.

**3. Repeated rows with a damaged key.** The airline test showed this one. The gate recognises a repeated flight by its departure time, airline, number and route. When the time, the airline or the airport is gone, it keeps both copies, because they could be two different flights. So it counts up to 1% too many rows without knowing it, and gives a plain answer. This caused 46 of the 65 wrong outputs on the flights. Most of these errors are small, but they are large when an average is close to zero, such as a mean delay of half a minute. The taxi data has the same weakness: it caused 3 wrong outputs in the calibration half and none in the test half. We did not repair this for the results above, because the airline test may run only once. Version 2 of the gate repairs it, and section 13 tests it on new data. The other 19 wrong outputs are ranges that narrowly miss: the true value lies at most 4% outside.

**4. Believable wrong values and wrong units.** Every number looks normal, so the gate answers all of these questions, just like the other systems:

| System | Coverage | Wrong rate (95% interval) |
|---|---|---|
| TRACEWISE-DQ | 99.5% | 51.9% (42.2% to 62.1%) |
| First design (S, A, J) | 100.0% | 52.1% (42.4% to 62.3%) |
| Clean, then alarm | 100.0% | 52.1% (42.4% to 62.3%) |
| Clean, then answer | 100.0% | 52.1% (42.4% to 62.3%) |
| Dataset alarm | 100.0% | 52.1% (42.4% to 62.3%) |
| Plain SQL | 100.0% | 52.1% (42.4% to 62.3%) |

**5. The language model.** Its remaining mistakes are small and hard to notice. "Weekdays" left out Friday, and one borough was written as 'BRooklyn'. Some of them come from unclear questions: for "between midnight and 5 am" the model also counted the hour from 5 to 6 (section 14). The gate cannot help here, because the data is fine and the SQL is wrong. Since 28 December the app writes labels in a query the way the data writes them, so 'BRooklyn' becomes 'BROOKLYN' before the query runs. This is newer than the tests, so it is not part of any number in this report.

**6. What counts as right?** A number is right when it is within 1% of the true value. With another limit the picture stays the same:

| Right means within | Plain SQL wrong | Coverage | Wrong rate | Refused without need |
|---|---|---|---|---|
| 0.1% | 62.6% | 90.6% | 0.6% | 7.2% |
| 1.0% | 54.1% | 90.6% | 0.5% | 7.2% |
| 5.0% | 39.5% | 90.6% | 0.3% | 6.1% |

## 13. Version 2 of the gate, and a second test on new data

**What changed.** A row whose key has a gap *may be repeated* when another row agrees with it in every column in which it has a value. Version 2 marks such rows and works out everything twice, without and with them. A conclusion must hold both times, and a range covers both. It also estimates how many copies cannot be found, because the row and its copy have gaps in different columns. **No threshold was changed, and there is no new one.** The mathematics is in section 10 of `TRACEWISE-DQ_Maths_v2.md`, the code and all tables are in `14_version_2`.

### On the data that showed the weak point

These are the flights and the taxi trips of the first test, with all questions and only the damage that repeats rows. This checks the repair. It is not a fair test, because we knew these data. "Copies have other gaps" is new: here the rows are repeated first, and then every row gets its own damage.

| Data | Damage | Strength | Cases | Version 1: answered | Version 1: wrong | Version 2: answered | Version 2: wrong |
|---|---|---|---|---|---|---|---|
| Taxi | all mixed, copies have the same gaps | 1% | 300 | 99.0% | 0.0% (0) | 98.7% | 0.0% (0) |
| Taxi | all mixed, copies have the same gaps | 5% | 300 | 95.0% | 0.0% (0) | 91.3% | 0.0% (0) |
| Taxi | all mixed, copies have the same gaps | 20% | 300 | 91.0% | 0.0% (0) | 86.7% | 0.0% (0) |
| Taxi | all mixed, copies have other gaps | 1% | 300 | 98.0% | 0.3% (1) | 98.0% | 0.3% (1) |
| Taxi | all mixed, copies have other gaps | 5% | 300 | 97.0% | 1.4% (4) | 94.3% | 0.0% (0) |
| Taxi | all mixed, copies have other gaps | 20% | 300 | 87.7% | 24.3% (64) | 78.0% | 0.0% (0) |
| Flights | all mixed, copies have the same gaps | 1% | 300 | 90.0% | 1.1% (3) | 90.0% | 1.1% (3) |
| Flights | all mixed, copies have the same gaps | 5% | 300 | 84.0% | 2.0% (5) | 83.3% | 0.0% (0) |
| Flights | all mixed, copies have the same gaps | 20% | 300 | 78.3% | 13.2% (31) | 75.7% | 0.0% (0) |
| Flights | all mixed, copies have other gaps | 1% | 300 | 91.7% | 2.5% (7) | 91.7% | 1.5% (4) |
| Flights | all mixed, copies have other gaps | 5% | 300 | 84.3% | 4.7% (12) | 83.3% | 0.4% (1) |
| Flights | all mixed, copies have other gaps | 20% | 300 | 78.0% | 34.6% (81) | 73.0% | 0.5% (1) |

- **The weak point is gone.** Wrong outputs fall from 39 to 3 when a copy has the same gaps as its original, and from 169 to 7 when it has other gaps.
- **The price is a few answers less.** With 20% damage on the flights, version 2 answers 76% instead of 78%, and 73% instead of 78% when the copies have other gaps.

### The second test

Version 2 was saved in git first (commit `eebc973`). Then we downloaded data that nobody had opened before: taxi trips of July 2024, 311 requests of July to September, and flights of July and August. All dates were moved back by 26 weeks, so that the same questions and the same dictionaries fit. The damage has new random seeds. For taxi and 311 we use the test half of the questions again, for the flights all of them. A question would be left out if its result on the clean new data were empty or had a tie. This did not happen. Both versions decide on the same evidence, and the test ran once.

| System | Taxi and 311: answered | Taxi and 311: wrong (95% interval) | Flights: answered | Flights: wrong (95% interval) |
|---|---|---|---|---|
| **version 2** | 86.6% | 0.9% (0.3% to 1.8%) | 79.8% | 0.6% (0.3% to 1.1%) |
| version 1 | 87.0% | 0.9% (0.3% to 1.8%) | 80.0% | 1.5% (0.8% to 2.3%) |
| First design (S, A, J) | 63.8% | 6.1% (4.3% to 8.2%) | 72.5% | 12.0% (9.2% to 14.8%) |
| Clean, then answer | 100.0% | 27.7% (22.8% to 32.5%) | 100.0% | 19.0% (15.3% to 22.7%) |
| Plain SQL | 100.0% | 52.4% (44.9% to 59.6%) | 100.0% | 44.1% (37.1% to 50.8%) |

- **Version 2 meets the goal of at most 5% wrong,** in total and for every kind of damage. Version 1 meets it in total. For gaps with a pattern on taxi and 311 it is just above the limit (21 of 418 answers, 5.02%). The results are close to those of the first test.
- **On the flights, version 2 makes less than half as many mistakes:** 23 instead of 54 in 4,452 cases. That is 0.7 points less (95% interval 0.3 to 1.1, p = 0.001).
- **On taxi and 311 there is no real difference:** 39 and 40 mistakes (p = 0.74).
- **No plain answer of version 2 is wrong.** All 62 mistakes are ranges that miss the true value, and 31 of them miss it by less than 1%. With version 1, 31 plain answers on the flights were wrong.

By kind of damage, taxi and 311:

| Damage | Cases | Plain SQL wrong | Version 1: answered | Version 1: wrong | Version 2: answered | Version 2: wrong (95% interval) |
|---|---|---|---|---|---|---|
| missing at random | 716 | 52.9% | 82.3% | 1.0% | 82.3% | 1.0% (0.0% to 3.0%) |
| missing in a pattern | 713 | 59.9% | 58.6% | 5.0% | 58.1% | 4.8% (2.0% to 8.4%) |
| impossible values | 605 | 57.9% | 81.0% | 1.4% | 80.8% | 1.4% (0.0% to 4.1%) |
| spelling variants | 316 | 56.3% | 100.0% | 0.0% | 100.0% | 0.0% |
| all mixed, copies have the same gaps | 1,455 | 50.2% | 92.4% | 0.4% | 91.5% | 0.5% (0.0% to 1.4%) |
| repeated rows | 1,164 | 46.2% | 100.0% | 0.0% | 100.0% | 0.0% |

By kind of damage, flights:

| Damage | Cases | Plain SQL wrong | Version 1: answered | Version 1: wrong | Version 2: answered | Version 2: wrong (95% interval) |
|---|---|---|---|---|---|---|
| missing at random | 514 | 43.8% | 64.4% | 0.9% | 64.4% | 0.9% (0.0% to 2.1%) |
| missing in a pattern | 519 | 57.4% | 40.1% | 4.3% | 40.1% | 4.3% (1.1% to 8.2%) |
| impossible values | 375 | 67.7% | 49.9% | 2.7% | 49.6% | 2.7% (0.0% to 6.6%) |
| spelling variants | 344 | 37.5% | 100.0% | 0.0% | 100.0% | 0.0% |
| all mixed, copies have the same gaps | 1,500 | 40.1% | 86.1% | 2.9% | 85.5% | 0.5% (0.1% to 0.9%) |
| repeated rows | 1,200 | 37.8% | 100.0% | 0.0% | 100.0% | 0.0% |

**Where do the mistakes come from?**

- **Long tables with small groups (28 of 62).** Four questions ask for one number per day, for 60 or 90 days. A range protects every day on its own, so one or two days of a long table can lie outside. The question about heating complaints alone gives 17 mistakes: in summer the city gets only about 108 of them per day, in winter it was 1,170. A larger allowance for long tables would repair this. We did not add it, because these data can only be used once.
- **Gaps in a pattern that no other column shows (14).** Pickup times vanish more often towards the end of the month, and nothing else in the row tells it. This was also the main cause in the first test.
- **Gaps with a pattern stay close to the limit.** There 4.8% of the answers are wrong on taxi and 311 (version 1: 5.0%) and 4.3% on the flights. The 95% intervals go up to 8.4% and 8.2%, so for this kind of damage the goal is met, but not with certainty.

**The price of version 2.** When the damage does not touch the question, version 2 gives a plain answer in 99.0% of the taxi and 311 cases and 99.5% of the flight cases. With version 1 it was 100.0% and 99.8%. 7 of these 7,377 outputs are ranges that miss the true value, by at most 9 rows. The reason is a false start: the damage made a few different rows look equal, the repairs removed up to 18 of them as copies, and so version 2 began to search for more. It then marked up to 55,988 rows that are no copies.

### Damaged copies on the new data

| System | Taxi and 311: answered | Taxi and 311: wrong (95% interval) | Flights: answered | Flights: wrong (95% interval) |
|---|---|---|---|---|
| **version 2** | 96.2% | 0.7% (0.0% to 2.1%) | 84.0% | 0.8% (0.0% to 1.7%) |
| version 1 | 97.7% | 4.7% (2.6% to 6.9%) | 85.9% | 10.5% (7.7% to 13.4%) |
| Clean, then answer | 100.0% | 30.7% (24.6% to 36.7%) | 100.0% | 22.8% (17.8% to 28.0%) |
| Plain SQL | 100.0% | 48.7% (41.9% to 55.6%) | 100.0% | 41.7% (35.2% to 48.2%) |

This is the hardest case for version 1. With 20% damage, 31.2% of its answers on the flights are wrong, and 12.4% on taxi and 311. With version 2 it is 0.9% and 0.0%. The price is that some plain answers become ranges: on the flights with 20% damage, 34% of the cases get a plain answer instead of 63%.

![First and second test](../Codes/figures/version_2.png)

### What version 2 costs

Measured on one computer with four cores. The data has 10% mixed damage with repeated rows. Each time is the middle one of three runs.

| Data | Rows | Prepare once, version 1 | Prepare once, version 2 | Ten questions, version 1 | Ten questions, version 2 |
|---|---|---|---|---|---|
| Taxi | 2,924,040 | 3.7 s | 5.5 s | 1.7 s | 1.7 s |
| Flights | 1,101,848 | 4.6 s | 8.6 s | 1.7 s | 1.9 s |

The search for rows that may be repeated runs once for each dataset. Without openly repeated rows it does not run at all.

**What this test cannot show.** The data is new, but the questions, the kinds of damage and the sources are the same as before. The language models did not run again, so section 6 still describes version 1.

## 14. Before you present this

1. **Check the questions.** `15_check_questions` shows them one by one in the browser and saves who checked what. It starts with a short list: 98 questions instead of 330. Until you have checked them, say "provisional" next to every number.

   A second reading on 24 December found no wrong SQL, but 12 questions with an unclear wording. The same test without these 12 (9 of them are in the test sets):

   | Test, damage touches the question | Answered | Wrong | Answered, without the unclear ones | Wrong, without the unclear ones |
   |---|---|---|---|---|
   | Taxi and 311, our SQL | 86.2% | 0.3% | 86.2% | 0.3% |
   | Airline, our SQL | 79.0% | 1.8% | 79.1% | 1.9% |
   | Taxi and 311, SQL from Qwen3 | 70.6% | 6.8% | 72.6% | 4.1% |
   | Airline, SQL from Qwen3 | 66.7% | 9.9% | 66.0% | 9.4% |

   So the results of the gate do not depend on them. With SQL from a language model, a part of the wrong answers comes from unclear questions. Use the numbers with all questions in your report, because this list was made after the test and by looking at where the model disagreed.
2. **Know how the rules came about.** Three choices were made while looking at calibration results, before any test: the pattern test, the rule "5% wrong for every type of damage", and the rules of the intent check. The rules of the intent check were written while looking at the correct SQL of the taxi and 311 questions, so its results on these two may be a little too good. The airline data has no such problem.
3. **The damage is made by us.** How strongly high values vanish is our choice (`lib_injector`): in number columns the highest tenth of the values vanishes 19 times as often as the lowest tenth. Real gaps can be weaker or stronger. The gate also reads the same data dictionary as the damage generator, so impossible values and spelling variants are easier to find here than with an incomplete dictionary.
4. If you change a question or a rule, run the test again and report that you did.

## Where everything is

| File | Content |
|---|---|
| `Codes/08_test.ipynb`, `09_ablations.ipynb`, `10_scale.ipynb`, `11_agent.ipynb` | all tables and figures with the code that made them |
| `Codes/results/*.json` | all numbers of this report |
| `Codes/14_version_2.ipynb` | version 2 of the gate and the second test |
| `Codes/results/evidence*.zip` | the evidence of every run, so that `08_test`, `09_ablations` and `14_version_2` can be repeated in minutes. The first file holds the first test, the second everything about version 2, and the others the other language models |
| `Codes/figures/` | all figures |
| `TRACEWISE-DQ_Maths_v2.md` | the mathematics |
| `How_to_Run.md` | how to run everything |
| `Report and Slides/` | the project report, and the slides for the first and the final review |

