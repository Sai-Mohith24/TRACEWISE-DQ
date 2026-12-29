# TRACEWISE-DQ: mathematical basis, version 2

22AIE312 Big Data Analytics, Group D-16. E. Sai Mohith, K. Pushpak Siva Sai.
Version 2, 22 December 2026, with section 10 added on 28 December and section 13 (which formulas are new?) on 29 December. It replaces sections 2 to 5 and 9 of the version of 16 December. The glossary, the outcome labels and the metrics of the old file stay valid.

## 0. The idea in one paragraph

Some values are missing, and nobody knows what they were. The system asks one question: **how unfairly would the values have to go missing before the answer changes?** It turns that into one number, B\*. It then looks at the other columns to see how unfairly the values actually seem to go missing. If the answer survives more unfairness than the data shows, the system ANSWERS. If not, it gives a range (QUALIFY) when the range is still useful, and refuses (ABSTAIN) when it is not.

## 1. What changed, and why

| Version of 16 December | Problem | Version 2 |
|---|---|---|
| A few repaired copies ("worlds"), each with one fill value for all groups | When every group has gaps, all groups move together, so a possible change of order is not seen | Every group gets its own range |
| Fill with the lowest and highest allowed value | One missing fare could be 0 or 500, so almost everything is refused | Missing values may differ from present ones only as much as the bias ratio B allows |
| Same strictness for all gaps | Random gaps are harmless, patterned gaps are not | The other columns show which kind it is |
| S, A and J scores with two thresholds | Three scales that cannot be compared | One number, B\*, for every kind of question |

The old rule is still in the code as a baseline ("first design"), so the test shows what the change is worth.

## 2. Safe repairs come first

Some defects have only one sensible repair, so no worlds are needed for them:

- exact repeated rows (same key) are removed once,
- spellings that differ only in capitals, spaces or punctuation are merged,
- codes that mean "unknown", and values outside the allowed range, become missing values.

After this step the gate treats only one kind of uncertainty: **missing values**. There is one exception: when a part of the key is missing, nobody knows whether the row is a repeated one. Section 10 treats this case.

## 3. The bias ratio B

Let `p_i` be the chance that the value in row i goes missing. The odds are `p_i / (1 - p_i)`.

> **Assumption.** No row has odds more than **B times** those of another row.

B = 1 means the values went missing completely at random. B = 3 means that some rows are up to 3 times as likely (in odds) to lose their value as others, for example expensive trips.

This is the "bounded unknown probabilities" idea of survey statistics (Aronow and Lee 2013) and the marginal sensitivity model of causal inference (Zhao, Small and Bhattacharya 2019). As far as we know, using it to decide whether a text-to-SQL answer can be trusted is new.

### 3.1 The average of the missing values

Let `f` be the distribution of the present values and `g` that of the missing ones. By Bayes' rule

    g(x) = f(x) * w(x) / E[w],      w(x) = odds of going missing at value x

After scaling, `w` lies between 1 and B. So the two averages differ by

    mean of missing - mean of present = Cov(x, w) / E[w]

and |Cov(x, w)| <= sd(x) * sd(w). For a variable between 1 and B, the ratio sd(w) / E[w] can be at most `(B - 1) / (2 * sqrt(B))`. (By the Bhatia-Davis inequality, Var(w) <= (B - mu)(mu - 1). Dividing by mu² and choosing the worst mean, mu = 2B / (1 + B), gives (B - 1)² / (4B).) Together:

    |mean of missing - mean of present|  <=  sd * ( sqrt(B) - 1/sqrt(B) ) / 2          (1)

| B | furthest shift, in standard deviations |
|---|---|
| 1 | 0 |
| 1.25 | 0.11 |
| 2 | 0.35 |
| 4 | 0.75 |
| 6 | 1.02 |

The limit (1) is exact for a column with two values, so it cannot be improved in general. The code also keeps the average between the lowest and highest value seen.

### 3.2 The share of the unknown rows

If the borough of a request is missing, does it belong to QUEENS? Let `p` be the share of QUEENS among comparable rows whose borough is known. The same argument for a yes/no value gives

    p / (p + B*(1-p))   <=   share among the unknown rows   <=   B*p / (B*p + 1-p)          (2)

**"Comparable" matters.** Three rules decide which rows are comparable, and `90_tests` checks each of them:

1. **The known columns match.** For the filter `borough = 'QUEENS' AND complaint = 'HEAT'`, a row with a missing borough but a known complaint HEAT is compared only with other HEAT rows.
2. **They have no gaps in the filter columns themselves.** A row with borough BRONX and an unknown complaint fails the filter for sure, but it says nothing about HEAT rows.
3. **They come from all groups.** For `WHERE zone IN (132, 138) GROUP BY zone`, the zones that the filter removes are needed. They show that only a few of the rows without a zone belong to 132 or 138.

The first version of the code broke rules 2 and 3. The first test run showed it (section 12 of `TRACEWISE-DQ_Results.md`).

### 3.3 A small allowance for chance

Even with B = 1 the missing values are only a sample. Two standard errors are added:

    for an average:   2 * sd * sqrt( 1/m + 1/n )
    for a count:      2 * sqrt( k * p * (1-p) )

`n` = present values, `m` = missing values, `k` = rows with an unknown filter result.

Both use the spread of the **present** rows. With a bias ratio of B, the spread of the missing rows can be up to sqrt(B) times as large (1.12 for B = 1.25 and 2.45 for B = 6), because no weight `w / E[w]` is larger than B. So the allowance is approximate. `16_check_formulas` shows how much this matters when a loss uses the whole bias ratio in one direction (100 to 10,000 known rows, 20% gaps):

| Outside the range | B = 1.25 | B = 2 | B = 6 |
|---|---|---|---|
| average | 2.3 to 2.7% | 3.2 to 4.0% | 10.4 to 13.5% |
| count, 30% of the rows pass | 4.4 to 5.5% | 5.1 to 6.2% | 3.5 to 4.6% |
| count, 5% of the rows pass | 6.0 to 9.2% | 11.0 to 15.7% | 23.9 to 28.1% |

With 1,000 known rows, half of these misses are smaller than 5% of the true value. If the gaps have nothing to do with the value, at most 1.6% lie outside with 1,000 or more rows.

## 4. The range of an answer

For one group, let `rows` be the rows that surely belong to it, `n` of them with a value and `m` without, `mean` and `sd` of the present values, and `extra` the number of unknown rows that may belong to it, from (2).

| Question | Lowest and highest value |
|---|---|
| COUNT(\*) | `rows + extra_low` to `rows + extra_high` |
| COUNT(column) | `n + m + extra_low` to `n + m + extra_high` |
| AVG | `mean ± f * (shift + chance)`, with `f = (m + extra_high) / (n + m + extra_high)` and `shift` from (1) |
| SUM | the smallest and largest of `sum + e * v`, with e in {`m + extra_low`, `m + extra_high`} and v in {`mean - shift - chance`, `mean + shift + chance`} |

All ranges get wider when B grows. `90_tests` checks this on 900 random cases, and checks (1) and (2) on 400 random ways of losing rows.

**One assumption belongs to this table.** The bias ratio B has to hold for every kind of unknown rows, also for rows with two gaps. If two columns lose their values independently and each loss keeps to B, a row with both gaps can reach B². `16_check_formulas` tests both cases. If B holds for every kind, none of about 87,000 ranges is wrong. If it holds only for each column on its own, 1 of about 36,000 ranges is wrong with 1% or 5% gaps, and 18 of 36,000 (0.05%) with 20% gaps in three columns, by at most 0.7% of the true value.

In some columns an empty value is normal, such as the delay cause of a flight that was on time. Then only the usual share of the unknown rows is expected to have a value.

Everything needed (counts, sums, sums of squares per group) comes from **one** Spark pass. The number of worlds no longer adds work.

## 5. B\*: how much bias the answer survives

The conclusion **holds at B** if it is the same everywhere inside the ranges:

- number or table: no value moves by more than delta = 1%,
- ranking: every place in the list still beats everything below it. For each group the lowest value must be above the highest value of all later groups.

    B* = the largest B at which the conclusion holds

Because ranges only grow with B, B\* is found by halving the interval 26 times. Two special values: B\* = infinity if no assumption about the missing values can change the answer (for example, because nothing relevant is missing), and B\* = 0 if even random gaps can change it.

### Worked example: which department has the highest average?

| | present | missing | mean | sd |
|---|---|---|---|---|
| CSE | 88 | 12 | 78.2 | 10 |
| ECE | 100 | 0 | 77.9 | |

With B = 1: f = 12/100 = 0.12, chance = 2 \* 10 \* sqrt(1/12 + 1/88) = 6.15, so CSE lies between 78.2 - 0.74 = 77.46 and 78.94. ECE's 77.9 is inside. Even random gaps can change the winner: **B\* = 0, ABSTAIN**.

Now the same averages with 1000 times as many students. The chance part shrinks to 0.02. CSE keeps the lead as long as 0.12 \* 10 \* (sqrt(B) - 1/sqrt(B)) / 2 stays below 0.3 - 0.02 = 0.28, which gives **B\* = 1.58**. If the gaps look random, that is enough to ANSWER. If they follow a pattern, it is not.

The version of 16 December could not make this difference: with fill values 0 and 100 it refuses both cases.

## 6. Do the gaps follow a pattern?

The missing value itself is gone, but the **other columns** of the row are still there. If long trips lose their fare more often, the trip distance shows it.

Take a column with M missing and N present values, and another column split into k bins. `m_b` and `n_b` are the missing and present rows in bin b.

    D² = SUM over bins of (m_b / M)² / (n_b / N)  -  1

This is the chi-square distance between the two groups of rows. It is also the squared spread `(sd(w) / E[w])²` of the odds of going missing, as far as this column shows it. Section 3.1 said how large that spread can be for a given B. Turned around:

    B_seen = ( D + sqrt(D² + 1) )²          (3)

is the **smallest bias ratio that allows a pattern of this strength**. If missing rows are spread like all others, D = 0 and B_seen = 1.

Chance alone also gives a small D². Its size, mean plus three standard deviations, is subtracted first: `(k - 1 + 3 * sqrt(2 * (k - 1))) / M`. The strongest pattern over all other columns counts. With fewer than about 520 missing values, chance could hide a ratio of 1.5, so the result is "too few gaps to tell".

This step runs once per dataset, not once per question. The idea of using observed columns to judge an unobserved bias comes from causal inference (Hsu and Small 2013).

## 7. Decision rule

| The gaps in the columns the question uses | Protection level |
|---|---|
| look random | `B` |
| follow a pattern | the larger of `B_pattern` and `B_seen` |
| are too few to tell | `B_pattern` |

    If the SQL does not match the question           -> ABSTAIN
    Else if B* >= protection level                   -> ANSWER
    Else if it is a number or table, and its range
         at the protection level is at most
         max_width of the value                      -> QUALIFY, with the range
    Else if it is a ranking and
         B* >= square root of the protection level   -> QUALIFY, with a warning
    Else                                             -> ABSTAIN

The rule is plain code. A language model never decides.

## 8. Choosing the three thresholds

Only the calibration half of the taxi and 311 questions is used. All combinations of `B` in {1.25, 1.5, 2, 3, 4}, `B_pattern` in {2, 3, 4, 6, 8} and `max_width` in {5, 10, 20, 30}% are tried. The rule:

> the highest coverage among the settings whose wrong rate is at most 5% **overall and for every type of damage**, and at most 10% overall at the upper end of its one-sided 95% interval.

"For every type of damage" is new. With one average, types that are easy to repair (repeated rows, spelling) would hide wrong answers on patterned gaps.

The values are written to `config/thresholds.json` and committed to git before the test half is opened.

## 9. Statistics

- **Intervals.** The same question appears on many damaged versions, so the pairs are not independent. All bootstrap intervals resample whole questions (1000 times).
- **Comparisons.** The difference between two systems is measured on the same pairs, again resampling whole questions. The p-values for several baselines are corrected with Holm's method.
- **McNemar's test** needs independent pairs, so it uses one random version per question.
- **Risk-coverage curve.** Pairs with the same uncertainty share their average risk, so their order in the file cannot change the area.

## 10. Rows that may be repeated (gate version 2, 28 December)

**The problem.** A repeated row is recognised by its key, for example time, airline, flight number, from and to. When a part of the key is missing, nobody can be sure. Version 1 of the gate kept all of these rows, so repeated ones were counted twice. On the flights this caused 46 of the 65 wrong outputs.

### 10.1 Which rows are marked

A row whose key has a gap **may be repeated** when another row agrees with it in every column in which this row has no gap. A normal empty value, such as the delay cause of a flight that was on time, counts as a value. Of several rows that look the same, one stays unmarked. Database theory calls such rows weakly similar, and uses them to define possible and certain keys (Köhler et al.).

Rows are marked only when the data also has openly repeated rows. If not a single row with a complete key is repeated, the bias assumption of section 3 gives no reason to expect repeated ones among the others.

### 10.2 Two readings

The gate works out its evidence twice: without the marked rows (every marked row is a copy) and with them (every marked row is a real one). The range covers both, and an answer must survive both:

    low = min(low without, low with)        high = max(high without, high with)

The answer that is shown leaves the marked rows out.

Some of the `c` marked rows of a group can be copies and others not. A count then lies between the two readings. A total or an average can lie a little outside, because the copies can be the rows with high values. If a share `q` of them are copies, and no row has more than B times the odds of another one, then the total of the copies differs from `q` times the total of all marked rows by at most

    c * q * sqrt(1 - q) * shift(B)  <=  0.39 * c * shift(B)          with shift(B) from section 3.1 and sd = spread of all marked rows

Why: section 3.1 limits the distance between the average of the copies and the average of the other marked rows to `shift(B)`, where sd is the spread of the *other* rows. The distance to the average of all marked rows is `1 - q` times this. The spread of the others is at most `1 / sqrt(1 - q)` times the spread of all marked rows. Together this gives `q * (1 - q) / sqrt(1 - q) = q * sqrt(1 - q)`, and this is largest at `q = 2/3`.

The gate allows `c * shift(B) / 2`, which is on the safe side, plus two standard errors for chance. For an average it divides this by the number of rows of the group. That is enough as long as at most 33% of the rows of the group are marked.

### 10.3 Copies that cannot be found

If a row lost its airline and its copy lost its delay, neither agrees with the other in all of its own columns. Such a pair stays hidden. But the number of hidden pairs can be estimated from the pairs that were found.

Let `n(g)` be the number of rows whose gaps are exactly the columns `g`. If a row and its copy lose their values independently, the pair has the gaps `(g, h)` in proportion to `n(g) * n(h)`. Take all pairs in which at least one of the two keys has a gap:

- the pair is **found** when one of `g` and `h` is a part of the other,
- the pair is **hidden** when each has a gap that the other one does not have.

    W = sum of n(g) * n(h) over the hidden pairs  /  sum of n(g) * n(h) over the found pairs with g != h

So for every copy that is found and has other gaps than its original, there are about `W` hidden ones. **Example:** 1,000 rows, gaps in the airline (part of the key) in 19% and in the delay in 19%. Then 656 rows have no gap, 154 lost only the airline, 154 only the delay, and 36 both.

    hidden: 154 * 154                                     =  23,716
    found:  154 * 656 + 36 * 656 + 36 * 154 + 36 * 154    = 135,728
    W = 0.175

When copies always have the same gaps as their originals, no copy with other gaps is found, and nothing is added.

For a group with `c'` found copies of this kind, the gate expects at most `x = B * W * c'` hidden ones (or its share of all of them, if that is more). Its range leaves room for `x + 2 * sqrt(x)` rows, rounded: a count can be lower by that many, a total by that many average rows, and an average can move by `shift(B)` for each of them.

### 10.4 What stays the same

There is no new threshold, and the three old ones were not changed. The comparison of the rows is one join of the rows whose key has a gap with the whole table. It runs once for each dataset, and only when openly repeated rows were found. After that, both readings of a question come from the same single pass. Results on new data are in section 13 of `TRACEWISE-DQ_Results.md`.

**What this cannot see:** a copy in which a key value was changed into another believable one. Only the eight most common combinations of gaps are compared, and the pairs of all others count as hidden.

## 11. Limits, stated openly

1. **Patterns that no column shows.** If values vanish because of the value itself, and no other column is related to it, the gaps look random. Then only the level `B` protects. The ablation "pattern hidden" measures this.
2. **Believable wrong values.** A mark of 67 typed as 76, or a distance in the wrong unit, looks normal. No check on the data alone can see it. The test reports this case separately.
3. **B_seen is a lower limit.** The real bias can be stronger than what one other column shows. `B_pattern` is the safety margin for that.
4. **The allowance for chance is approximate.** It uses the spread of the present values for the missing ones. Section 3.3 shows how much this matters.
5. **Only one table and one AVG, SUM or COUNT.** Joins, nested queries, medians, minimum and maximum are answered only if the columns they use have no gaps. Otherwise they are refused.
6. **Hidden copies are an estimate.** Version 1 counted repeated rows with a damaged key twice. Version 2 marks them (section 10), but the number of copies that cannot be found rests on the assumption that a row and its copy lose their values independently.
7. **Every group is protected on its own.** The allowance of two standard errors holds for one group. If only chance plays a role, about 4.6% of the groups lie outside, so in a table with 60 or 90 small groups a few can miss. In the second test, 28 of the 62 wrong ranges come from four questions with one row per day. To protect all `G` groups at the same time, the 2 would have to grow with `G`: 3.1 for 30 groups, 3.3 for 60 and 3.5 for 90 (Bonferroni, 5% for the whole table). This is not built in, because it needs another test on new data.
8. **The search for copies can start by mistake.** It starts when at least one row was removed as a repeated row. Damage can also make different rows equal, for example when both get the same impossible time. Then rows are marked that are no copies. The conclusion stays safe, because everything is worked out both ways, but some plain answers become ranges without need. A range can also miss the true value by the few rows that were removed by mistake.
9. **D\* is clean by our written rules**, not perfectly clean in the real world.

## 12. References

Checked online on 22 December 2026:

- P. M. Aronow, D. K. K. Lee (2013). Interval estimation of population means under unknown but bounded probabilities of sample selection. *Biometrika* 100(1):235-240. <https://ideas.repec.org/a/oup/biomet/v100y2013i1p235-240.html>
- Q. Zhao, D. S. Small, B. B. Bhattacharya (2019). Sensitivity analysis for inverse probability weighting estimators via the percentile bootstrap. *JRSS B* 81(4). <https://arxiv.org/abs/1711.11286v2>
- J. Y. Hsu, D. S. Small (2013). Calibrating sensitivity analyses to observed covariates in observational studies. *Biometrics* 69(4):803-811. <https://ideas.repec.org/a/bla/biomet/v69y2013i4p803-811.html>
- X. Liang, Z. Shang, A. J. Elmore, S. Krishnan, M. J. Franklin. Fast and Reliable Missing Data Contingency Analysis with Predicate-Constraints. <https://arxiv.org/abs/2004.04139v1>
- A.-Z. Zhang, J.-Z. Li, H. Gao (2019). Interval Estimation for Aggregate Queries on Incomplete Data. *JCST* 34(6):1203-1216. <https://jcst.ict.ac.cn/EN/Y2019/V34/I6/1203> (its worst case is our B = infinity)
- Bhatia-Davis inequality: <https://en.wikipedia.org/wiki/Bhatia%E2%80%93Davis_inequality>. Original: R. Bhatia, C. Davis (2000). A Better Bound on the Variance. *American Mathematical Monthly* 107:353-357. <https://repository.ias.ac.in/2603/>

For section 10, checked online on 28 December 2026:

- H. Köhler, U. Leck, S. Link, X. Zhou (2016). Possible and certain keys for SQL. *VLDB Journal* 25(4):571-596. <https://researchportal.hkust.edu.hk/en/publications/possible-and-certain-keys-for-sql/>
- Y. Sismanis, L. Wang, A. Fuxman, P. J. Haas, B. Reinwald (2009). Resolution-aware query answering for business intelligence. *ICDE 2009*, 976-987. It also gives lower and upper bounds while duplicates are not resolved. <https://research.ibm.com/publications/resolution-aware-query-answering-for-business-intelligence>
- G. Beskales, M. A. Soliman, I. F. Ilyas, S. Ben-David (2009). Modeling and querying possible repairs in duplicate detection. *PVLDB* 2(1):598-609. <https://cs.uwaterloo.ca/~ilyas/papers/BeskalesVLDB2009.pdf>

From the version of 16 December, checked online on 24 December 2026:

- T. Imieliński, W. Lipski (1984). Incomplete Information in Relational Databases. *Journal of the ACM* 31(4):761-791. <https://dblp.uni-trier.de/rec/bibtex/journals/jacm/ImielinskiL84>
- M. Arenas, L. Bertossi, J. Chomicki (1999). Consistent Query Answers in Inconsistent Databases. *PODS 1999*, 68-79. <https://researchr.org/publication/ArenasBC99/bibtex>
- Y. Geifman, R. El-Yaniv (2017). Selective Classification for Deep Neural Networks. *NIPS 2017*. <https://arxiv.org/abs/1705.08500>
- Q. McNemar (1947). Note on the sampling error of the difference between correlated proportions or percentages. *Psychometrika* 12:153-157. <https://link.springer.com/doi/10.1007/BF02295996>
- B. Efron (1979). Bootstrap Methods: Another Look at the Jackknife. *Annals of Statistics* 7(1):1-26. <https://projecteuclid.org/euclid.aos/1176344552>

## 13. Which formulas are new, and which exist already?

Compared with the literature on 29 December 2026. "Ours" means worked out in this project. Claude proposed these parts, and the paper says so. A search cannot prove that nobody had the same idea before, so the paper says "to our knowledge".

| Part | In this file | In the paper | New? |
|---|---|---|---|
| Bayes' rule for the missing values | 3.1 | (1) | Known |
| Bias ratio B: the odds differ by at most the factor B | 3 | Definition 1 | Known idea (Aronow and Lee 2013, Tan 2006) |
| Furthest shift of an average | (1) | (2) | Our step from two known inequalities, Cauchy-Schwarz and Bhatia-Davis. Related formulas: Meng 2018, Huang and Pimentel 2025 |
| Range of a share | (2) | (3) | Known: the odds change by at most the factor B |
| Ranges of COUNT, SUM and AVG when the value, the filter or the group is missing | 4 | (4), Table III | Ours |
| B\*, the break-even ratio of a whole SQL result | 5 | Definition 2 | Ours for SQL. Similar numbers exist for one effect: E-value (medicine), robustness value (statistics), breakdown frontier (economics) |
| D², the strength of a pattern | 6 | (5), first part | Known: chi-square distance |
| B_seen, the smallest bias ratio that allows this pattern | (3) | (5), second part | Ours. The idea to use observed columns is from Hsu and Small 2013 |
| The decision: compare B\* with the bias that the gaps show | 7 | Section IV-G | Ours |
| Counting both ways, and the number of hidden copies | 10 | Section VIII, (6) | Ours. Bounds over possible duplicates exist (Sismanis et al. 2009) |

**One sentence for a review:** "We propose a new method that is built on known statistics."

### Are they correct?

Yes. On 29 December 2026 all six formulas of the paper were checked again in `16_check_formulas`. The notebook is written only from the text of the paper, uses no code of the project, and runs in about 10 seconds. Every formula holds: 0 wrong in about 288,000 checks. The steps of the proofs are checked with exact fractions, and both limits (2) and (3) can be reached, so they are not too wide. Examples can find a mistake but cannot prove a formula. The proofs are in the paper, and somebody else should read them once. The two assumptions that the check made visible are in sections 3.3 and 4 above and in Sections IV-D and IV-E of the paper.

Checked online on 29 December 2026:

- Z. Tan (2006). A distributional approach for causal inference using propensity scores. *JASA* 101(476):1619-1637. <https://doi.org/10.1198/016214506000000023>
- T. J. VanderWeele, P. Ding (2017). Sensitivity analysis in observational research: Introducing the E-value. *Annals of Internal Medicine* 167(4):268-274. <https://doi.org/10.7326/M16-2607>
- C. Cinelli, C. Hazlett (2020). Making sense of sensitivity: Extending omitted variable bias. *JRSS B* 82(1):39-67. <https://doi.org/10.1111/rssb.12348>
- M. A. Masten, A. Poirier (2020). Inference on breakdown frontiers. *Quantitative Economics* 11(1):41-111. <https://doi.org/10.3982/QE1288>
- X.-L. Meng (2018). Statistical paradises and paradoxes in big data (I). *Annals of Applied Statistics* 12(2):685-726. It writes the error of an average as correlation x amount of data x standard deviation. <https://doi.org/10.1214/18-AOAS1161SF>
- M. Huang, S. D. Pimentel (2025). Variance-based sensitivity analysis for weighting estimators results in more informative bounds. *Biometrika* 112(1):asae040. <https://doi.org/10.1093/biomet/asae040>
- M. Bücker (2026). Sharp bounds for a mean under bounded response-probability ratios. It gives the tightest range for an average but needs the whole distribution. Ours needs only the average and the standard deviation. <https://arxiv.org/abs/2612.08073>
