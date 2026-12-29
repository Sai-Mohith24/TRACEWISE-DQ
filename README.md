# TRACEWISE-DQ

A data-quality-aware framework for trustworthy natural-language (text-to-SQL) analytics over dirty big data, on Apache Spark.

A correct SQL query can still give a wrong answer when the data has gaps, repeated rows or impossible values. TRACEWISE-DQ checks each answer before showing it: it measures how unevenly the missing values would have to be spread before the answer changes (the break-even bias ratio B\*), compares this with the pattern of the gaps, and then answers, gives a range, or refuses with a reason.

> **The results are provisional.** The 330 test questions and their SQL were drafted with an AI assistant (Claude), which also wrote much of the code, and they have not all been checked by a person yet.

## Results in short

| Test (cases where the damage touches the question) | Plain SQL wrong | TRACEWISE-DQ answers | of these wrong |
|---|---|---|---|
| NYC taxi and 311 requests | 53% | 86% | 0.3% |
| US flights (held out, never used for tuning) | 46% | 79% | 1.8% |

When a small language model (Qwen3 4B) writes the SQL, 6.8% (taxi and 311) and 9.9% (flights) of the answers are wrong, which misses the goal of 5%. On 100 million rows the check takes 1.2 times as long as the plain query. Details and limits: [docs/TRACEWISE-DQ_Results.md](docs/TRACEWISE-DQ_Results.md).

## Start

```bash
cd Codes
conda env create -f environment.yml
conda activate tracewise
jupyter lab
```

Run `90_tests` first; the last line must say `ALL TESTS PASSED`. Then run `01_ingest` and `02_clean_reference` (about 170 MB of public data is downloaded) and open the app with `12_app`. The data is not in this repository. See [docs/How_to_Run.md](docs/How_to_Run.md).

## Contents

- `Codes/`: all notebooks (`lib_*` hold the shared functions), the benchmark questions, settings, figures, and saved results
- `Codes/results/evidence*.zip`: the evidence of all runs, so `08`, `09` and `14` can be repeated without Spark or a language model
- `Codes/docker/`: a small cluster with HDFS, Spark, MongoDB and Jupyter
- `docs/`: results, mathematics, implementation plan, question review and how to run

Some documents mention files that are not in this repository, such as the report and the slides.
