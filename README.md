# TRACEWISE-DQ

**Trustworthy text-to-SQL over dirty big data.** You ask a question in plain English. A small language model writes the SQL, Apache Spark runs it, and then tested code decides whether the data can carry the answer.

| Decision | What you see |
|---|---|
| **Answer** | the result, because the damage in the data cannot change it |
| **Qualify** | a range for the true value, or a warning |
| **Abstain** | no result, but the reason and a safer question |

A correct SQL query can still give a wrong answer when the data has gaps, repeated rows or impossible values. So the gate asks for every answer: *how unevenly would the missing values have to be spread before this answer changes?* This number is the break-even bias ratio B\*. The gate compares it with the pattern of the gaps in the data. No language model takes part in this decision.

![How TRACEWISE-DQ works: a language model writes the SQL, one pass over the data collects the evidence, and the gate answers, gives a range or refuses](Codes/figures/paper/fig2_system.png)

> **The results are provisional.** The 330 test questions and their SQL were drafted with an AI assistant, and no person has checked them all yet.

## Results

We damaged three public datasets on purpose, in 255 versions, and asked the same questions again. The table counts the cases in which the damage touches the question.

| Test | Plain SQL: wrong | TRACEWISE-DQ: answered | TRACEWISE-DQ: wrong |
|---|---|---|---|
| NYC taxi trips and 311 requests | 53.0% | 86.2% | 0.3% |
| US flights, never used for tuning | 46.2% | 79.0% | 1.8% |
| Second test with version 2 of the gate, new data: taxi and 311 | 52.4% | 86.6% | 0.9% |
| Second test with version 2 of the gate, new data: flights | 44.1% | 79.8% | 0.6% |

- **When a small language model writes the SQL** (Qwen3 4B), 6.8% of the answers on taxi and 311 are wrong, and 9.9% on the flights. Without the gate it is 62.4% and 54.0%. This misses our goal of 5%, because the gate checks the data and cannot repair a wrong query.
- **Seven language models compared.** Every one makes far fewer mistakes with the gate than alone. The two largest, with 14 billion parameters, come closest to the goal: at most 6.6% of their answers are wrong in both tests. A very weak writer cannot be saved, see Nemotron-Mini on taxi and 311.
- **On 100 million rows,** the check takes about 1.2 times as long as the plain query.
- **Not solved:** believable wrong values, such as a distance in the wrong unit. Nothing in the data shows them.

| Writes the SQL | Taxi and 311: wrong alone | Wrong with the gate | Answered with the gate | Flights: wrong alone | Wrong with the gate | Answered with the gate |
|---|---|---|---|---|---|---|
| Qwen3 4B | 62.4% | 6.8% | 70.6% | 54.0% | 9.9% | 66.7% |
| Gemma 3 4B | 70.8% | 3.7% | 46.0% | 61.2% | 12.7% | 45.3% |
| Nemotron-Mini 4B | 73.5% | 25.8% | 29.1% | 67.5% | 7.8% | 25.8% |
| Qwen2.5 7B | 57.2% | 3.0% | 77.2% | 50.4% | 10.3% | 69.9% |
| Llama 3.1 8B | 60.3% | 7.7% | 78.6% | 51.4% | 11.7% | 68.8% |
| Qwen2.5-Coder 14B | 55.4% | 6.6% | 84.9% | 47.0% | 3.7% | 69.8% |
| Phi-4 14B | 59.0% | 4.9% | 83.4% | 50.0% | 5.5% | 69.6% |

All numbers and limits are in [the results](docs/TRACEWISE-DQ_Results.md), the formulas and what is new about them in [the mathematics](docs/TRACEWISE-DQ_Maths_v2.md).

**Frozen before the tests.** The history of this repository shows it: the thresholds ([`91711a3`](https://github.com/Sai-Mohith24/TRACEWISE-DQ/commit/91711a3)), the instructions and rules for the language model ([`b2b2442`](https://github.com/Sai-Mohith24/TRACEWISE-DQ/commit/b2b2442)), and version 2 of the gate before the second test ([`eebc973`](https://github.com/Sai-Mohith24/TRACEWISE-DQ/commit/eebc973)).

## Start

Everything is a Jupyter notebook.

```bash
git clone https://github.com/Sai-Mohith24/TRACEWISE-DQ.git
cd TRACEWISE-DQ/Codes
conda env create -f environment.yml
conda activate tracewise
jupyter lab
```

1. Run `90_tests`. The last line must say `ALL TESTS PASSED`.
2. Run `01_ingest` and `02_clean_reference`. They download about 170 MB of public data.
3. Run `12_app` and open <http://127.0.0.1:7860>.

The example questions work without a language model. For your own questions in English you also need [Ollama](https://ollama.com). More is in [How to run](docs/How_to_Run.md).

## What is where

| Folder | Content |
|---|---|
| [`Codes`](Codes) | all notebooks. `lib_*` hold the shared functions, the numbers show the order |
| [`Codes/benchmark`](Codes/benchmark) | the 330 questions with their SQL, and the replies of the language models |
| [`Codes/results`](Codes/results) | all numbers, and the saved evidence of every run. With it, `08_test` and `09_ablations` can be repeated in a minute, without Spark and without a language model |
| [`Codes/docker`](Codes/docker) | a small cluster with HDFS, Spark, MongoDB and Jupyter |
| [`docs`](docs) | results, mathematics, how to run, the plan, and the list for checking the questions |
| [`Report and Slides`](Report%20and%20Slides) | project report, slides, and a film of the app (87 seconds) |

## Data

The data is not in this repository. The notebooks download it from the public sources: trip records of the [NYC Taxi and Limousine Commission](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page), 311 service requests from [NYC Open Data](https://www.nyc.gov/opendata/news/all-news/311-Service-Requests-Updates) (dataset `erm2-nwe9`), and on-time performance of the [US Bureau of Transportation Statistics](https://transtats.bts.gov).

## Use of AI tools

Claude (Anthropic) proposed the bias ratio, the pattern test, version 2 of the gate and the rule for two writers as improvements of the first design. It was also used to write the code, the draft questions with their SQL, and the drafts of the documents.

## Authors

E. Sai Mohith and K. Pushpak Siva Sai, Group D-16, 22AIE312 Big Data Analytics, Amrita Vishwa Vidyapeetham.

No licence has been chosen yet, so please ask before you use the code or the texts.
