# How to run TRACEWISE-DQ

Everything is a Jupyter notebook. The notebooks are in `Codes`, the documents in `Markdown Files`. The project report and the slides are in `Report and Slides`, the journal paper is in `Journal Paper`. For the final review, read `Final_Review_Guide.md` first.

## 1. Set up once (Terminal)

```bash
cd Codes
conda env create -f environment.yml
conda activate tracewise
jupyter lab
```

In every notebook use **Kernel > Restart Kernel and Run All Cells**. The `lib_` notebooks hold shared functions. The others load them, so you never run them yourself.

Run `90_tests` first (3 minutes). The last line must say `ALL TESTS PASSED`. On your Mac, `90_tests`, `01_ingest` and `02_clean_reference` ran on 23 December 2026, with the same row counts as before. On 24 December all tests passed there again, and the app answered typed questions with both language models. On 28 December the new version passed all tests on your Mac as well (in 71 seconds), the app gave the right answers of the demo, and the page for checking the questions opened. All other notebooks, and all times below, are from a Linux computer in the cloud with 4 cores and 16 GB of memory.

The notebooks use the Spark, Java and Python of this environment, so an older Spark or Java on your Mac does no harm. In VS Code, choose the kernel `tracewise`.

## 2. Try the app first (about 5 minutes)

1. The notebooks look for the data in the folder `dataset` next to the project folder (`Big Data/dataset`). If the data is not there yet, run `01_ingest` and `02_clean_reference` once. They download about 170 MB and build the clean reference.
2. Run `12_app` and open <http://127.0.0.1:7860>. The app uses all rows, so the first view of a dataset takes a few seconds. After that, an answer takes about a second, or a few seconds if a language model writes the SQL.
3. Pick an example question and press **Ask**.
4. Under **Damage the data on purpose**, choose "gaps with a pattern", press **Apply**, and watch the decision change.

**Live demo for the review (3 minutes, no language model needed).** Start `12_app` before the review and keep the page open. What to say at each step is in `Final_Review_Guide.md`:

1. Data: **NYC yellow taxi**. Pick the example "Which payment type has the highest average fare?" and press **Ask**. It answers "0 (Flex Fare)".
2. Under **Damage the data on purpose**, choose "gaps with a pattern", the column `fare_amount` and 10 percent. Press **Apply**. Now it refuses, says what caused it, and offers a safer question.
3. Press **Ask the safer question**. You get all five groups, each with its possible range.
4. Choose "none" and press **Apply**. The data is clean again, and so is the answer.

If the app does not start during the review, show the film `TRACEWISE-DQ demo.mp4` in `Report and Slides`. It has the same steps, 87 seconds, without sound.

To type your own questions in English, you need [Ollama](https://ollama.com) and two models (4.5 GB). On your Mac both are installed since 24 December 2026; `ollama list` shows them. On another computer, plug it in and leave the lid open while they download, because a download that breaks off can start again from the beginning. `caffeinate -i` keeps a Mac awake until the command has finished:

```bash
caffeinate -i ollama pull qwen3:4b-instruct
caffeinate -i ollama pull llama3.2:3b
```

Without the models, the examples and your own SQL still work. When a model is missing, `12_app` says which one and shows the command to get it.

## 3. See the results without running anything

Open `07_calibrate` to `11_agent`, and `14_version_2` for the second test. They are saved with their tables and figures. The copies that end in `_airline` show the same for the held-out flight data. The report is `TRACEWISE-DQ_Results.md`.

You can also run `08`, `09` and `14` again. `08` and `09` take about a minute each. They need no Spark and no language model, because the evidence of all runs is saved in the zip files `results/evidence*.zip`. `14` also uses the saved evidence. Only its last part, the time that version 2 needs, starts Spark, and only when the cleaned data from `02` is there. `07` stops on purpose, because the thresholds are frozen.

## 4. All notebooks

| Notebook | What it does | Time on that computer |
|---|---|---|
| `90_tests` | Checks everything on small made-up data. The last line must say `ALL TESTS PASSED` | 3 min |
| `01_ingest` | Downloads the data and saves Parquet | 3 min |
| `02_clean_reference` | Builds the clean reference D\* and logs what each rule removed | 1 min |
| `03_questions` | Runs automatic checks on the draft questions | 5 min |
| `05_pilot` | A quick look at the whole idea with 15 questions | 3 min |
| `04_run_grid` | Runs all questions on all damaged versions of the data. Can be stopped and continued | 20 to 30 min per dataset |
| `06_llm_sql` | The language model writes SQL for every question. Can be stopped and continued | about 1 hour per dataset |
| `07_calibrate` | Chooses the thresholds. **Locked**: it stops when they are already frozen | 1 min |
| `08_test` | The main results | 1 min |
| `09_ablations` | Removes one part at a time | 1 min |
| `10_scale` | 1M, 10M and 100M rows. Downloads about 1.5 GB | about 25 min |
| `11_agent` | How good are the suggested safer questions? | 5 min |
| `12_app` | The demo | |
| `13_paper` | The figures of the journal paper and two extra checks. It reads saved results and changes nothing in the gate | 2 min |
| `14_version_2` | Version 2 of the gate, and the second test on data from the summer of 2024 | 4 min |
| `15_check_questions` | A page in the browser on which you two check the questions | |
| `16_check_formulas` | Checks the six formulas of the paper again on random data. It uses no code of the project and no data. The end must say `ALL SIX FORMULAS HOLD` | 10 sec |

`04`, `06`, `08`, `09` and `11` use taxi and 311. The copies `06_llm_sql_airline`, `08_test_airline`, `09_ablations_airline` and `11_agent_airline` use the flights. For `04`, start Jupyter with `export TRACEWISE_DATASETS=airline`.

**Version 1 and version 2.** `05` to `11` show the first test, and they use version 1 of the gate, so that their numbers stay the same. The app, `90_tests` and `14` use version 2. To make the evidence of the second test again, start Jupyter with `export TRACEWISE_PERIOD=summer TRACEWISE_DATA=<a new folder>` and run `01`, `02` and `04`. This needs about 400 MB and two to three hours.

**Other models that write the SQL.** Get the model, for example with `ollama pull gemma3:4b`, and run `06_llm_sql` twice:

1. taxi and 311: start Jupyter with `export TRACEWISE_MODEL=gemma3:4b TRACEWISE_SPLIT=test TRACEWISE_JUDGED=0`
2. flights: start Jupyter with `export TRACEWISE_MODEL=gemma3:4b TRACEWISE_DATASETS=airline TRACEWISE_JUDGED=0`

Then start Jupyter without these settings and run `08_test` and `08_test_airline`. They show all models next to each other. A model that is not in the list `OTHER_MODELS` in the first cell of these two notebooks has to be added there.

## 5. Settings

Set these in the Terminal before you start Jupyter, for example `export TRACEWISE_DATA=/Volumes/disk/tracewise`.

| Setting | Meaning | Default |
|---|---|---|
| `TRACEWISE_DATA` | where the data goes, a folder or an `hdfs://` address | the folder `dataset` next to the project folder. If there is no such folder, `~/tracewise_data` |
| `TRACEWISE_MASTER` | Spark cluster, such as `spark://master:7077` | this computer |
| `TRACEWISE_MONGO` | MongoDB address for the audit log | a local file |
| `TRACEWISE_MODEL`, `TRACEWISE_VERIFIER` | models that write and check the SQL | `qwen3:4b-instruct`, `llama3.2:3b` |
| `TRACEWISE_LLM_URL`, `TRACEWISE_LLM_KEY` | another server with the OpenAI chat format. Never write the key into a notebook | Ollama on this computer |
| `TRACEWISE_LLM_WORKERS` | questions asked at the same time. Start Ollama with `OLLAMA_NUM_PARALLEL` set to the same number | 1 |
| `TRACEWISE_APP_ROWS` | rows used by the app. If it is slow on your computer, set a smaller number such as `300000`. Then the app takes a random part, and says so on the page | all rows |
| `TRACEWISE_QUERY_SECONDS` | a query in the app is stopped after this time | 120 |
| `TRACEWISE_PERIOD` | `summer` loads the data of the second test (July to September 2024) | the data of the first test |
| `TRACEWISE_GRID` | `repeats` runs `04` only on damage that repeats rows | the whole grid |

What is in the folder `dataset`:

| Folder | Content |
|---|---|
| `downloads` | the original files: taxi trips (Parquet), 311 requests (CSV) and flights (zip and CSV) |
| `raw` | the same rows as Parquet with the right column types. Nothing is cleaned here |
| `clean` | the clean reference D\* |
| `results` | the evidence of the runs, one file per damaged version |

## 6. HDFS, a Spark cluster and MongoDB

With Docker Desktop running and at least 8 GB of memory for Docker:

```bash
docker compose -f docker/compose.yaml up -d --build
docker compose -f docker/compose.yaml logs jupyter | grep 127.0.0.1
```

The second command shows the address of Jupyter with a secret that is new at every start. Open it and run the same notebooks. They now use HDFS, two Spark workers and MongoDB. The Spark page is at <http://127.0.0.1:8080>, the HDFS page at <http://127.0.0.1:9870>. Stop with `docker compose -f docker/compose.yaml down`.

## 7. Safety

- The app, the Spark status pages and all containers can be opened from this computer only. Do not change that, because they have no login.
- Every query is checked against a list of allowed parts: one SELECT, known tables and columns, no files and no Java calls. `90_tests` tries 23 attacks. A query that takes too long is stopped.
- HDFS and MongoDB in Docker have no password. Do not put private data there, and stop the containers when you do not need them.
- API keys belong in environment variables, never in a notebook.

## 8. What you still have to do

1. **Check the questions.** Claude wrote the questions and the SQL. Until a person has checked them, all results are provisional. `Draft_Questions_Review.md` starts with a short list: 98 questions instead of 330, and first the 12 with an unclear wording. The quickest way is `15_check_questions`: run all cells, open <http://127.0.0.1:7861>, write your name and press **Right**, **Wrong** or **Not sure** for each question. Everything is saved at once. Then the second person does the same.
2. **Check the rules** in `Codes/config/dictionary_*.json`, such as fares from 0.01 to 500.
3. **Complete the report.** Add what each of you did (section "Use of AI tools"). When the questions are checked, change the word "provisional" in the slides and the report.
4. If you change a question or a rule, run `02`, `04`, `06`, `07` and `08` again. To unlock `07`, start Jupyter with `export TRACEWISE_RECALIBRATE=1`, and say in your report that you did this. Delete the files `results/evidence*.zip` first, so that the old evidence is not used.
