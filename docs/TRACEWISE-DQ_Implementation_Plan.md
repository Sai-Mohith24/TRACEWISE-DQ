# TRACEWISE-DQ: improvements and implementation plan

22AIE312 Big Data Analytics, Group D-16. Written 22 Dec 2026.

Based on: both Zeroth Review decks, the architecture diagram, the evaluation plan and the maths file. `Codes` was empty when this was written, so the plan starts from zero code.

**How to read this:** Part A says what to change and why. Part B says how to build it. If you only have five minutes, read A1 and B3.

---

# Part A. Improvements

## A1. The six that matter most

| # | Problem in the current design | Change |
|---|---|---|
| 1 | The world test can miss a flip it should catch (A2.1) | Use per-group ranges, not one fill value for all groups |
| 2 | Ranking questions are effectively judged by "all worlds agree or abstain", because the score moves in big steps (A2.2) | Replace S, A and J with one continuous score, the stability radius (A3) |
| 3 | Full-range worst-case fills will make the system refuse too often (A2.3) | Scale the worst case with one calibrated knob, λ |
| 4 | The full grid is 65,100 question-dataset pairs before worlds and baselines (A4.1) | Smaller core grid, all worlds in one Spark pass, and saved world answers |
| 5 | Wrong SQL and dirty data are mixed in one score (A4.2) | Run every experiment twice: with gold SQL and with LLM SQL |
| 6 | Streamlit needs a `.py` script, which breaks the notebook-only rule (A6) | Use Gradio, launched from a notebook cell |

## A2. Problems in the maths file

**A2.1 Global fills miss flips (Sections 2 and 4.2).** A world fills every missing value in a column with the same L or U, so all groups move together. Example, marks from 0 to 100:

| Group | Present | Mean | Missing | All filled with 0 | All filled with 100 |
|---|---|---|---|---|---|
| A | 88 | 78 | 12 | 68.64 | 80.64 |
| B | 88 | 77 | 12 | 67.76 | 79.76 |

A wins in both worlds, so agreement is 1, u = 0 and the system answers. But if A's missing marks are low and B's are high, B wins (68.64 against 79.76). The worked example in 3.8 hides this because ECE has no missing values. Fix: compute a range per group, and call the winner stable only if its lowest value beats every other group's highest value.

**A2.2 The ranking score does not fit the thresholds (4.5 and 9).**
- With K up to 12 worlds, one disagreement gives u of at least 1/12 = 0.083. That is above every τ₁ candidate (maximum 0.05), so a ranking is answered only when all worlds agree.
- For a top-5 list, one swapped item gives u = 1 - 4/6 = 0.33. That is above every τ₂ candidate (maximum 0.30), so it always abstains.
- S is a percentage of movement and 1 - A is a share of worlds. One pair of thresholds cannot mean the same thing for both.
- "Drop NULL rows" gives the same AVG as the raw query, because SQL already ignores NULLs. Repeated worlds like this inflate A.

**A2.3 Worst-case fills over-abstain.** Illustration with a fare column of mean 15, L = 3, U = 70:

| Missing | S from L and U fills |
|---|---|
| 1% | 0.045 |
| 5% | 0.22 |
| 10% | 0.45 |

At 10% missing, S is past every τ₂ candidate even if the missing values are completely random and the plain average is fine.

**A2.4 Rows with a NULL in the filter column are invisible.** R_q is "rows that pass WHERE". A row whose `borough` is NULL never passes `WHERE borough = 'Queens'`, so ρ ignores exactly the rows that could change the count. Define R_q as rows that pass **or could pass** (the filter evaluates to TRUE or UNKNOWN). The COUNT range becomes [N - d, N + m_f], where m_f is the number of rows with an unknown filter. The same applies to NULLs in GROUP BY and JOIN columns.

**A2.5 Percentile limits are taken from dirty data.** With 20% out-of-range values injected, the 1st and 99th percentiles are themselves wrong. Apply dictionary limits first, then take percentiles.

**A2.6 The Intent Check has no definition.** Section 5 uses it, but no formula or procedure exists. See A3.4.

**A2.7 Smaller fixes**
- The τ grid has 15 valid pairs, not 16, because (0.05, 0.05) is excluded by τ₁ < τ₂. The plan also says K is calibrated, while Section 9 calibrates only τ.
- The bootstrap resamples pairs in 10.1 but questions in the evaluation plan. Questions is right (A4.4).
- `N` means rows in one place and questions in another, and `c` means both penalty and McNemar count. Rename one of each.
- SAFE is not defined for group-by tables. Suggested rule: same set of groups, and every group within δ.

## A3. Proposed trust score: the stability radius

This is the main research improvement. It replaces S, A, J and u with one number for every question type.

**A3.1 Definition.** Let a group have present mean x̄ and missing share f = m / (n + m). For a strength λ from 0 to 1, assume the missing values average somewhere between

    x̄ - λ (x̄ - L)     and     x̄ + λ (U - x̄)

λ = 0 means "missing values look like the present ones". λ = 1 is the current worst case. The group average then lies in

    [ x̄ - f λ (x̄ - L) ,  x̄ + f λ (U - x̄) ]

**λ\*** is the smallest λ at which the conclusion changes:
- ranking or comparison: another group could take the winner's place, or the top-k set could change
- number or table: the answer could move by more than δ (1%)

In words: *how biased would the missing data have to be before this answer is wrong?* A large λ\* means trustworthy. For the risk-coverage curve and AURC, use u = 1 - λ\*.

**A3.2 Worked example.** The department example in 3.8 has f = 0.12, CSE 78.2, ECE 77.9. The gap of 0.3 closes when 0.12 × λ × 78.2 = 0.3, so λ\* = 0.032. A tiny bias is enough to flip it, so the system abstains, as you wanted.

**A3.3 Decision rule**

    Intent Check fails          -> repair SQL (max 2 tries), then ABSTAIN
    λ* >= τ_high                -> ANSWER
    τ_low <= λ* < τ_high        -> QUALIFY, with the range at λ = τ_high
    λ* <  τ_low                 -> ABSTAIN

Other defects are handled as follows:
- **Unambiguous repairs** (exact duplicate on the full key, case-only label variants, impossible values): repair them, answer on the repaired data, and say so. At present the system reports the raw answer a₀ even when it knows about duplicates.
- **Ambiguous repairs** (near-duplicates, unclear labels): keep them as discrete worlds. If any world changes the conclusion, set λ\* = 0. For a single number, QUALIFY with the range across worlds, provided that range is narrower than a limit fixed during calibration.

**Early check.** I simulated 2,000 "which group is highest" questions (5 groups of 200 rows, 1 to 20% missing) for each kind of missingness. This is a toy test, not a project result.

| Method | Random missing: answered | wrong when answered | Patterned missing: answered | wrong when answered |
|---|---|---|---|---|
| Always answer | 100% | 7.2% | 100% | 14.8% |
| Current: same fill for all groups | 10.2% | 0.5% | 13.0% | 0.0% |
| Per-group, λ = 0.10 | 54.6% | 0.1% | 58.8% | 5.2% |
| Per-group, λ = 0.25 | 20.6% | 0.0% | 25.4% | 0.8% |
| Per-group, λ = 1 (full worst case) | 0.4% | 0.0% | 0.3% | 0.0% |

The knob gives a real trade-off between coverage and risk. The full worst case answers almost nothing.

**A3.4 Intent Check**
1. Deterministic: parse the SQL with `sqlglot` and compare its columns, aggregates, filters, grouping, ordering and limit with the planner's JSON plan.
2. An LLM verifier reads the question and SQL and returns a probability that they match, with a cut-off set on the calibration split. A 2026 study found verifiers reach about 0.78 AUROC (0.82 for a two-provider ensemble), against 0.61 to 0.68 for self-consistency and log-probability [1].

Run it **before** Spark executes the query. The current diagram runs it after.

## A4. Improvements to the evaluation

**A4.1 Shrink the grid.** The written grid is 6 types × 4 non-zero rates × 3 targets × 3 seeds + 1 clean = 217 versions, or 65,100 pairs over 300 questions. Proposed grid:

| Block | Settings | Versions |
|---|---|---|
| Core | 6 types × rates 1, 5, 20% × used column × 3 seeds | 54 |
| Target | 6 types × 5% × (unused column, one group) × 3 seeds | 36 |
| Outside our repair list | 2 types × 5% × 3 seeds | 6 |
| Clean | none | 1 |
| **Total** | | **97** (29,100 pairs) |

- "Used column" depends on the question, so it would need different dirty data per question. Instead, corrupt a fixed set of columns per dataset and work out afterwards which questions use them.
- The **outside our repair list** block is new: plausible wrong values (67 typed as 76) and unit errors (miles as km). Limit 1 in the maths file says the evaluation measures this, but no defect type does. Without it, the injected defects are exactly the ones the gate knows how to repair.
- Compute all worlds in one query, one aggregate column per world. In a quick test with 1M synthetic rows and 12 worlds, separate queries took 1.58 s and a single pass took 0.29 s, against 0.17 s for the base query.
- Save every world's answer. Ablations, K and thresholds can then be replayed without touching Spark.

At those test speeds the new grid is about 2.3 hours of gate queries, against about 29 hours for the old one. Real queries will be slower, so use the ratio and not the hours.

**A4.2 Two tracks.** With *gold SQL*, any error comes from the data, so it tests the DQ-Gate alone. With *LLM SQL*, it tests the whole system. If they are mixed, abstaining on a wrong query over SAFE data counts as "unneeded", although it was right.

**A4.3 Fix the penalty score.** The formula gives 0 for every abstention. TrustSQL gives **+1 for abstaining on an infeasible question** and -c for answering one [2]. Your 30 infeasible questions also have no q(D\*), so they cannot be SAFE or UNSAFE. Score them as their own class and use the TrustSQL rule.

**A4.4 Statistics**
- The same question appears on 97 dirty versions, so pairs are not independent. Resample whole questions in the bootstrap, and compare systems with a paired bootstrap over questions. Use McNemar only on one result per question.
- State what counts as "right" for an abstention before running McNemar.
- Five baselines means five comparisons, so apply the Holm correction.
- With 100 calibration questions, a measured 5% risk has a margin of roughly ±4 points. To claim "at most 5%" with 95% confidence you could allow only 1 wrong answer in 100. Suggested rule: measured risk ≤ 5% **and** one-sided 95% upper bound ≤ 10%, and report both. Learn-then-Test [3] is the formal version.

**A4.5 Baselines**
- B5 "always answer" is the same system as B0. Keep only "always abstain" as B5.
- "Wrong rate at matched coverage" needs every baseline to have a dial. Use the X% limit for B2 and the stated confidence for B1 and B4. For B0 and B3, which have none, compare at their own coverage.

**A4.6 Extra metrics**
- *Unneeded-qualify rate*: qualified although SAFE. Otherwise the system can look good by qualifying everything.
- *Natural-dirt track*: 20 to 30 questions on the original raw data against D\*, so results do not rest only on injected errors.
- Repeat labels with δ = 0.1%, 1% and 5%. At a 1% defect rate, COUNT errors sit almost exactly on the 1% line.

## A5. Dataset traps to handle first

| Dataset | Trap | What to do |
|---|---|---|
| Taxi | No trip ID in the official dictionary [4], so "remove duplicates on the record key" is not possible | Define a duplicate as all columns equal, and write that rule down |
| Taxi | `tip_amount` excludes cash tips [4]. The plan's example "average tip by payment type" is therefore misleading even on clean data | Reword to "recorded card tip", or keep it as a showcase of a question that should be refused |
| Taxi | Hidden missing codes: RatecodeID 99, payment type 5 | Map to NULL before profiling |
| Taxi | Columns were added over the years, such as `cbd_congestion_fee` from 2025 | Pin the months used and one explicit schema |
| 311 | Split into 2010-2019 (`76ig-c548`) and 2020-present (`erm2-nwe9`), and Complaint Type is now shown as "Problem" [5] | Pin dataset IDs and download date |
| 311 | "Unspecified" borough is a hidden NULL | Same mapping step |
| Airline | Delay causes are only required when arrival delay is 15 minutes or more [6]. An empty cause usually means "not applicable" | Add a `null_meaning` field to the dictionary. Never fill these |

So each dataset needs a small **data dictionary** file: type, allowed range, hidden NULL codes, meaning of NULL, unit and duplicate key. The gate reads L and U from it.

**Disk question from the plan:** at the quoted 50 GB for 1.5 billion rows, 100M rows is about 3.3 GB of Parquet. Disk will not be the limit, but memory might be.

## A6. Architecture changes

1. Rename "DQ-VAE" to "DQ-Gate" in the layer title and flow text of the HTML and in the diagram image of both decks. The evaluation plan already dropped the name.
2. Move Intent Check before Spark, with a loop back to the SQL generator (2 tries at most).
3. Add an arrow from Result Check to Spark. Worlds have to be executed, and the diagram shows no path for that.
4. Add the bounded agent's three roles (clarifier, repairer, investigator). They are in the evaluation plan but not the diagram.
5. **UI: Gradio instead of Streamlit.** `streamlit run` needs a `.py` file. Gradio starts from a notebook cell and opens in a normal browser tab with upload, chat and charts. I checked that it launches from a notebook. Update the tools slide if you accept this.
6. **Strengthen the SQL validator.** Blocking DDL and DML is not enough. In my test, a plain `SELECT reflect('java.lang.System', ...)` ran Java code inside Spark. Use an allowlist:
   - exactly one SELECT statement, known tables and columns only
   - allowed functions only (no `reflect`, `java_method` or similar)
   - `spark.sql.runSQLOnFiles = false`, which blocked direct file reads in my test
   - row limit and timeout
7. Treat uploaded column names and cell values as untrusted text when they go into an LLM prompt.

## A7. Literature slide

| Paper | Status |
|---|---|
| G²SQL, Expert Systems with Applications | Confirmed: volume 311, article 131276 |
| VET, ACL Findings 2026 | Confirmed |
| PV-SQL, ACL Findings 2026 | Confirmed |
| MADClean (Mgbemena et al.) | Confirmed: CIKM 2026 |
| DAB (Ma et al.) | Confirmed on 24 December: EMNLP 2026, main conference |

Add two papers that a reviewer may raise:
- **TrustDABench** [7], the closest related work. It tests whether LLMs abstain when needed values are removed or conflict. Your difference: it measures models, while you build a gate that decides from the data, gives ranges, and runs on Spark.
- **What Predicts Correctness in Text-to-SQL?** [1] on selective prediction. It looks at SQL correctness and does not examine data quality, which supports your gap.

---

# Part B. Implementation plan

## B0. Status (28 Dec 2026)

**Everything in this plan is built and has been run once from start to end.** The numbers are in `TRACEWISE-DQ_Results.md`, the instructions in `How_to_Run.md`, and the current mathematics in `TRACEWISE-DQ_Maths_v2.md`. The project report and the slides for the first and the final review are in the folder `Report and Slides`, the draft of the journal paper is in `Journal Paper`. For the talk, the demo and the questions afterwards, read `Final_Review_Guide.md`. Parts A and B below are the plan as it was written. Where they differ from this section, this section is right.

### What changed while building, and why

| Planned | Built | Reason |
|---|---|---|
| Stability radius λ\* (A3) | **Bias ratio B\***: how many times more likely some rows would have to be missing than others before the answer changes | λ depends on the lowest and highest value in a column, so one odd value changes it. B can be explained in a sentence, and two short formulas give its exact limits |
| The same protection for all gaps | The gate searches the other columns for a pattern in the gaps and asks for more protection when it finds one | With one level for all gaps, 5% wrong overall still meant that more than a third of the answers on patterned gaps were wrong |
| Calibrate for 5% wrong overall | 5% wrong **for every type of damage** | One average hid the bad results on patterned gaps. This was decided during calibration, before any test |
| Worlds for unclear repairs | Not needed. Repairs with only one sensible reading are applied, everything else becomes a gap, and B covers all gaps | One idea is easier to test and to defend than two |
| 97 versions per dataset, one of them undamaged | 79 for taxi, 88 for 311, 91 for airline | Types of damage that cannot happen in a column are left out |
| Intent check with one LLM opinion | Rules in plain code (numbers, labels, direction, kind of result), then a second model | The rules cost no model call and always give the same result |
| `06_run_grid`, `13_figures` | `04_run_grid`, and every notebook draws its own figures | Fewer steps to run |
| Each test runs once | Taxi and 311 ran twice, the airline data once | The first run showed a counting mistake in the gate. It was fixed without touching any threshold, and the report shows both results |
| One version of the gate | **Version 2** since 28 December: rows that may be repeated are counted both ways | The airline test showed that repeated rows with a damaged key were counted twice. Version 2 was tested once on new data from the summer of 2024 (`14_version_2`) |
| Check the questions in a list | A page in the browser (`15_check_questions`) that saves who checked what | 330 questions in a text file are hard to work through for two people |

### Still open

1. **A person must check the questions.** Claude wrote all 330 questions and their SQL. Until you have checked them, call every result provisional. Use the page in `15_check_questions`. It starts with a short list of 98 questions, first the 12 with an unclear wording.
2. **Not supported by the gate:** joins, nested queries, HAVING, MIN, MAX, MEDIAN and COUNT DISTINCT. If a column they use has gaps, they are refused.
3. **Not detected:** near-duplicates (copies in which a value was changed and not lost), believable wrong values and unit errors. Repeated rows whose key is damaged were on this list until 28 December. Version 2 of the gate takes care of them.
4. **Long tables:** a range protects every group on its own. In a table with one row per day, one or two of 60 or 90 days can lie outside their ranges. The second test showed this. A larger allowance for long tables is not built in yet.
5. **Not measured:** a real cluster with several computers. The Docker setup with HDFS, two Spark workers and MongoDB works, but it runs on one computer.

---

## B1. Rules

- Python lives only in `.ipynb` notebooks, run in Jupyter. No `.py` files.
- Code goes in `Project/Codes`. Markdown goes in `Project/Markdown Files`.
- Shared functions go in `lib_*.ipynb` notebooks, loaded with `%run ./lib_name.ipynb`. These contain **definitions only**, so loading them never starts a job.
- Numbered notebooks do the work and must pass "Restart and Run All".
- Tests are `assert` cells in `90_tests.ipynb`.

## B2. Environment

| Tool | Choice |
|---|---|
| Python | 3.11 or 3.12 in its own conda environment |
| Java | 17 or later, required by PySpark 4.x [8] |
| Spark | PySpark 4.x, pinned to one version |
| pandas | 2.2 or later but **below 3.0** [8] |
| Others | `sqlglot`, `pymongo`, `gradio`, `matplotlib`, `scipy`, `nbstripout` |
| Docker | HDFS, MongoDB and a small Spark cluster |
| LLM | One main model, plus one local model through Ollama for the "second LLM" test |

- Use the same Python version in the notebook and on the Spark workers.
- Check in week 1 that the Hadoop image runs on the Mac's ARM chip. If it does not, use local Parquet for development and HDFS on a lab machine for the scale test.
- Set `GRADIO_ANALYTICS_ENABLED=False`, and never use `share=True` with uploaded data.
- Keep API keys in environment variables, never in a notebook.
- Start a git repository in `Codes` on day 1. The "thresholds frozen before testing" proof depends on it.

## B3. Notebooks

```
Codes/
  lib_common.ipynb        Spark session, paths, config, Mongo helper
  lib_injector.ipynb      defect generator (8 types)
  lib_sql.ipynb           planner, generator, validator, intent check
  lib_gate.ipynb          relevance, worlds, ranges, stability radius, decision
  lib_metrics.ipynb       outcomes, scores, bootstrap
  01_ingest.ipynb         download, fix schema, write Parquet to HDFS
  02_clean_reference.ipynb    build D* and a log of rows removed per rule
  03_questions.ipynb      330 questions, gold SQL, cross-check status
  04_labels.ipynb         inject defects, SAFE / UNSAFE labels
  05_baselines.ipynb      B0 to B5
  06_run_grid.ipynb       run the gate, save every world's answer
  07_calibrate.ipynb      choose thresholds, write frozen config
  08_test.ipynb           in-domain test, then airline, once each
  09_ablations.ipynb      replay from saved answers
  10_scale.ipynb          1M, 10M, 100M rows
  11_agent.ipynb          clarifier, repairer, investigator
  12_app.ipynb            Gradio app
  13_figures.ipynb        every table and chart for the report
  90_tests.ipynb          assert cells
  config/                 data dictionaries, frozen thresholds (JSON)
  benchmark/              questions and gold SQL (JSON)
```

Keep the large data outside `Codes`, in HDFS or a separate `data` folder that git ignores.

## B4. Phases

No review dates are in the files, so these are weeks from the start. It is a proposed schedule for two people. Move it once you know the dates.

| Week | Work | Done when |
|---|---|---|
| 1 | Environment, git, Docker, 1M-row slices, data dictionaries | `01_ingest` runs from a clean restart, and row counts match the source |
| 1-3 | Questions and gold SQL, in parallel with everything else | Each gold SQL has been written by one member and checked by the other |
| 2 | D\* rules, injector, labels | The same seed gives identical data, and measured defect rates are within 0.5 points of the target |
| 3 | B0: plan, SQL, validator, Spark | Runs on all finished questions, and every attack query in the tests is blocked |
| 4 | DQ-Gate on gold SQL | The A2.1 example abstains, the 3.8 example gives λ\* = 0.032, and one-pass worlds match separate runs |
| 5 | Intent Check, B1 to B5, metrics | The maths file's worked example gives 0.74, 0.054, 0.114, 0.66 and 0.30 |
| 6 | Calibration grid, freeze thresholds | Config committed, with its commit ID written into `08_test` |
| 7 | Test runs, ablations, scale | Each test split run once, with raw outputs saved |
| 8 | Agent, Gradio app, figures, report | The demo shows one answer, one qualify and one abstain |

**Split of work (suggestion).** One person takes data, injector, labels and scale. The other takes SQL, gate and baselines. Both share questions, calibration and the report.

## B5. How the gate runs one question

```
question
  -> planner returns a JSON plan
  -> SQL generator -> safety validator -> intent check   (max 2 repairs)
  -> find the used columns and possible rows (TRUE or UNKNOWN filter)
  -> defects there? none -> run the query, ANSWER
  -> one Spark pass: n, m, mean, sum per group, plus discrete repair worlds
  -> compute λ*  (closed form for AVG, SUM, COUNT; search over λ otherwise)
  -> decision rule
  -> log question, SQL, evidence and decision to MongoDB
```

For medians, joins and nested queries, where no formula exists, run worlds at λ = 0.1, 0.25, 0.5 and 1. Report λ\* as the first one that changes the conclusion.

## B6. Tests to write first

1. Global-fill example (A2.1) must not be answered.
2. NULL in the filter column widens the COUNT range (A2.4).
3. A defect in an unused column never changes the decision.
4. Clean data always gives ANSWER with gold SQL.
5. The validator rejects DROP, two statements, `reflect`, direct file reads and unknown columns.
6. An empty airline delay cause is never filled.
7. Same seed, same output.

## B7. Scale experiment

- Report profiling, base query, gate and total time separately, for 1M, 10M and 100M rows, 3 runs each after one warm-up.
- Several Docker workers on one laptop share the same cores and disk. Call that a *cluster setup test*, not a speed-up. For a real speed-up claim use separate lab machines, or vary cores (1, 2, 4, 8) on one machine.
- Compare K separate runs with the single pass. This is the clearest Spark result you can show.

## B8. If time runs short

Cut in this order: agent investigator, second LLM, 100M scale run, B4, label-variant worlds.

Do not cut: gold SQL cross-checking, the frozen thresholds, the airline test, B0 or B2.

## B9. Risks

| Risk | Response |
|---|---|
| Gold SQL takes longer than planned | Start in week 1. 60 good questions per dataset beat 100 unchecked ones, but the margin of error grows |
| The gate abstains too often | Check the λ curve in week 4, before building more |
| The LLM's SQL is weak | The gold-SQL track still gives a complete result |
| Airline results are poor | Report them. Do not re-tune |

## B10. First steps this week

1. Agree on A3 (stability radius) and A6.5 (Gradio) with your teammate.
2. Create the conda environment and git repository.
3. Download one month of taxi data and write its data dictionary.
4. Each write 10 questions with gold SQL, then swap and check.
5. Rename DQ-VAE in the diagram and check the DAB venue.

---

## Sources

1. What Predicts Correctness in Text-to-SQL? https://arxiv.org/pdf/2607.06799
2. TrustSQL: https://arxiv.org/html/2403.15879v4
3. Learn then Test: https://arxiv.org/abs/2110.01052v4 (search result only, not read in full)
4. TLC yellow taxi data dictionary: https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf
5. NYC 311 dataset update: https://www.nyc.gov/opendata/news/all-news/311-Service-Requests-Updates
6. 14 CFR 234.4: https://www.ecfr.gov/current/title-14/chapter-II/subchapter-A/part-234/section-234.4
7. TrustDABench: https://arxiv.org/pdf/2608.24145
8. PySpark installation (4.2.0): https://spark.apache.org/docs/4.2.0/api/python/getting_started/install.html
9. VET: https://aclanthology.org/2026.findings-acl.1544/
10. PV-SQL: https://aclanthology.org/2026.findings-acl.1286/
11. DAB: https://aclanthology.org/2026.emnlp-main.1872/ (preprint: https://arxiv.org/html/2603.20576v1)
12. MADClean: https://dl.acm.org/doi/10.1145/3799682.3840241
13. G²SQL: https://www.sciencedirect.com/science/article/abs/pii/S0957417426001892
14. Azure yellow taxi dataset (50 GB, 1.5B rows): https://learn.microsoft.com/en-us/azure/open-datasets/dataset-taxi-yellow

The timing and simulation figures in A3.3 and A4.1 are from small synthetic tests run on a 4-thread cloud machine with PySpark 4.3.0, not on your Mac or real data.
