# Questions to review

Claude wrote all 330 questions of the tests and their SQL. **No person has checked them yet**, so all results are provisional.

## Start here: 98 questions instead of 330

On 24 December 2026 every question was read a second time. As a help, a language model (Qwen3 4B) had written its own SQL from the question alone. For **270 of the 300** questions that have an answer, its result was the same as ours. The other 30 were read one by one, and so were the questions where a second model (Gemma 3 4B, only taxi and 311) gave another result. **No wrong SQL was found, but 12 questions have an unclear wording.**

This is a help and not a proof. Claude wrote the questions and also did this second reading, and a language model can make the same mistake as Claude. So please check them in this order:

| Step | Questions | What to do |
|---|---|---|
| 1 | 12 with unclear wording | Decide what the question should mean |
| 2 | 8 rankings that are almost ties | Check that the cleaning rules make sense for them |
| 3 | 22 that the model understood differently | A short look, the mistake is on the side of the model |
| 4 | 26 others, every tenth one | Read question, SQL and answer. If you find a mistake, check more of them |
| 5 | 30 that the system must refuse | Read them once: can the data really not answer them? |

For each question, ask two things: does the SQL answer exactly what the question asks, and does the answer look sensible? Split the datasets between you, then swap.

**The easiest way:** run `15_check_questions.ipynb` and open <http://127.0.0.1:7861>. The page shows these questions in the same order, one at a time, with the SQL and the answer. You press one button, and it saves who checked what. This file has the same content for reading and printing.

### Step 1: unclear wording

| Question | What is unclear | Our answer | With the other meaning | A clearer wording |
|---|---|---|---|---|
| **TD007** What is the average fare on Saturdays and Sundays? | One average for both days together, or one for each day? | 17.91 | Saturday 17.26, Sunday 18.72 | What is the average fare of all trips on Saturdays and Sundays together? |
| **TD008** What is the average fare for pickups between midnight and 5 am? | Our SQL stops at 4:59. Does 5:00 to 5:59 count too? | 18.82 | 19.52 | What is the average fare for pickups from midnight to 4:59 am? |
| **TD049** Which pickup zone has the most trips between midnight and 5 am? | Our SQL stops at 4:59. Does 5:00 to 5:59 count too? | zone 79 | zone 79 | Which pickup zone has the most trips from midnight to 4:59 am? |
| **CD021** How many requests were opened between midnight and 5 am? | Our SQL stops at 4:59. Does 5:00 to 5:59 count too? | 73,159 | 83,886 | How many requests were opened from midnight to 4:59 am? |
| **CD040** How many requests came from each borough between midnight and 5 am? | Our SQL stops at 4:59. Does 5:00 to 5:59 count too? | Brooklyn 21,456 | Brooklyn 24,753 | How many requests came from each borough from midnight to 4:59 am? |
| **CD066** What is the most common complaint type between midnight and 5 am? | Our SQL stops at 4:59. Does 5:00 to 5:59 count too? | Noise - Residential | Noise - Residential | What is the most common complaint type from midnight to 4:59 am? |
| **TD040** How many trips fall in each distance band: under 1, 1 to 3, 3 to 10, 10 or more miles? | Which band has a trip of exactly 3 miles? Our SQL puts it in the higher one. | "1 to 3": 1,413,823 | "1 to 3": 1,422,529 | How many trips fall in each distance band: under 1, 1 to under 3, 3 to under 10, 10 or more miles? |
| **TD041** What is the average fare in each distance band: under 1, 1 to 3, 3 to 10, 10 or more miles? | Which band has a trip of exactly 3 miles? Our SQL puts it in the higher one. | "1 to 3": 12.94 | "1 to 3": 12.97 | What is the average fare in each distance band: under 1, 1 to under 3, 3 to under 10, 10 or more miles? |
| **AD042** How many flights fall in each distance band: under 500, 500 to 1000, 1000 to 2000, 2000 or more miles? | Which band has a trip of exactly 1000 miles? Our SQL puts it in the higher one. | "500 to 1000": 389,119 | "500 to 1000": 389,259 | How many flights fall in each distance band: under 500, 500 to under 1000, 1000 to under 2000, 2000 or more miles? |
| **AD043** What is the average arrival delay in each distance band: under 500, 500 to 1000, 1000 to 2000, 2000 or more miles? | Which band has a trip of exactly 1000 miles? Our SQL puts it in the higher one. | "500 to 1000": 6.032 | "500 to 1000": 6.030 | What is the average arrival delay in each distance band: under 500, 500 to under 1000, 1000 to under 2000, 2000 or more miles? |
| **AD027** What is the total distance flown by each airline, in miles? | "Flown": our SQL also counts cancelled flights, which never flew. | American (AA) 150.1 million | American (AA) 148.9 million | What is the total distance of all planned flights of each airline, in miles? |
| **AD046** Which airport has the most arriving flights? | "Arriving flights": our SQL also counts cancelled flights. | ATL, 51,096 | ATL, 50,754 | Which airport has the most planned arriving flights, counting cancelled ones too? |

**Do these 12 change the results?** Nine of them are in the test sets. This is the same test without them, where the damage touches the question:

| Test | Answered, all questions | Wrong, all questions | Answered, without the unclear ones | Wrong, without the unclear ones |
|---|---|---|---|---|
| Taxi and 311, our SQL | 86.2% | 0.3% | 86.2% | 0.3% |
| Airline, our SQL | 79.0% | 1.8% | 79.1% | 1.9% |
| Taxi and 311, SQL from Qwen3 | 70.6% | 6.8% | 72.6% | 4.1% |
| Airline, SQL from Qwen3 | 66.7% | 9.9% | 66.0% | 9.4% |

So the main results do not depend on them. When a language model writes the SQL on taxi and 311, about 40% of the wrong answers come from these questions. This last point is only a hint, because the list was made after the test and by looking at where the model disagreed. **The report therefore uses the numbers with all questions.**

**If you change a question:** a clearer wording with the same SQL changes only the tests with a language model (`06` and `08`). A changed SQL also changes the main results (`04` to `09`). The questions were frozen before the test, so write in the report what you changed and why.

### Step 2: rankings that are almost ties

A small change in the cleaning rules could change the right answer.

| Question | Gap between two neighbouring places | Answer |
|---|---|---|
| **TD050** What are the top 3 pickup zones for weekend trips? | 0.04% | 132: 35,266; 79: 27,792; 142: 27,781 |
| **TD044** What are the top 5 pickup zones by number of trips? | 0.09% | 161: 138,622; 237: 138,498; 132: 137,290; 236: 132,465; 162: 103,297 |
| **AD066** Which date had the fewest planned flights? | 0.12% | 2024-01-13: 15,483 |
| **TD060** Which date in January 2024 had the most trips? | 0.14% | 2024-01-27: 105,653 |
| **CD062** Which hour of the day has the most requests? | 0.33% | 9: 49,509 |
| **TD055** What are the 3 busiest pickup hours? | 0.63% | 18: 203,577; 17: 197,568; 16: 182,390 |
| **AD055** Which 3 airlines had the most flights that arrived more than 15 minutes late? | 0.77% | WN: 41,743; AA: 35,121; OO: 21,236 |
| **TD066** Is the average trip longer for card (1) or cash (2) payments? | 0.96% | 2: 3.32 |

### Step 3: the language model understood them differently

| Question | What the model did |
|---|---|
| **T07** Which pickup zone has the most trips? | It returned all groups, not only the first one. |
| **TD018** How many trips started during the morning rush, 7 to 9:59 am, on weekdays? | It left out Friday. |
| **TD035** What is the average fare from each Queens airport (zones 132 and 138)? | It gave one average for both airports together. The automatic check made it repair this. |
| **TD036** What is the average distance from each Queens airport (zones 132 and 138)? | It gave one average for both airports together. The automatic check made it repair this. |
| **TD039** What is the average recorded tip from each Queens airport (zones 132 and 138) on card payments? | It gave one average for both airports together. The automatic check made it repair this. |
| **TD042** How many trips started in each part of the day: night (0 to 5), morning (6 to 11), afternoon (12 to 17), evening (18 to 23)? | It counted only night and not night. The automatic check made it repair this. |
| **TD043** What is the average fare in each part of the day: night (0 to 5), morning (6 to 11), afternoon (12 to 17), evening (18 to 23)? | It gave one average per hour. The automatic check made it repair this. |
| **TD051** Which pickup zone has the most trips longer than 10 miles? | It returned all groups, not only the first one. |
| **TD071** Is the average fare higher at night (midnight to 4:59 am) than at other times? | Its night ended at 3:59 am. |
| **TD072** Are weekend trips longer on average than weekday trips? | It gave one average per day of the week. |
| **TD074** Is the average recorded card tip higher on weekends than on weekdays? | It gave only the weekend, for all payment types. |
| **CD071** Are there more 'HEAT/HOT WATER' requests from Manhattan or Brooklyn? | It compared with the Bronx instead of Brooklyn. |
| **CD072** Are there more 'Illegal Parking' requests from Queens or Brooklyn? | It compared with the Bronx instead of Brooklyn. The automatic check made it repair this. |
| **CD073** Are there more 'Rodent' requests from Manhattan or Brooklyn? | It compared with the Bronx instead of Brooklyn. |
| **CD080** Were there more 'HEAT/HOT WATER' requests in January or February 2024? | It returned all months, sorted by month. |
| **AD019** How many flights from Los Angeles (LAX) arrived more than 15 minutes late? | It counted flights to Los Angeles, not from there. |
| **AD021** How many flights were planned to leave at 10 pm or later? | It started at 8 pm instead of 10 pm. |
| **AD031** How many flights to Orlando (MCO) did each airline have? | It counted flights from Orlando, not to there. |
| **AD051** Which airline has the most flights from Chicago O'Hare (ORD)? | It returned all groups, not only the first one. |
| **AD052** Which departure airport had the most flights that arrived more than 60 minutes late? | It returned all groups, not only the first one. |
| **AD065** Which date had the most cancelled flights? | It counted all flights, not only cancelled ones. |
| **AD079** Was the average arrival delay higher in January or February 2024? | It gave one average for both months together. |

### Step 4: a sample of the others

**T05**, **TD001**, **TD013**, **TD024**, **TD034**, **TD056**, **TD068**, **TD081**, **CD001**, **CD011**, **CD022**, **CD032**, **CD043**, **CD053**, **CD064**, **CD078**, **CD089**, **AD004**, **AD014**, **AD026**, **AD038**, **AD053**, **AD064**, **AD076**, **AD087**, **AD097**. You find them in the full list below, marked with *sample*.

### Step 5: questions that the system must refuse

They are at the end of each dataset below. Look twice at TX03, TX05 and AX08, because the language model wrote SQL for them although the data has no answer.

## Good to know

- Answers come from the clean data. Long results show only the first 5 rows, in no special order for tables.
- Weekly trends: the first and last week are often incomplete, so their totals look low.
- 311 has only counts, because no number column was downloaded.

# The full list

## Taxi (January 2024)

### Pilot questions, used while the system was built

- [ ] **T01** Average fare
  - SQL: `SELECT AVG(fare_amount) FROM taxi`
  - Answer: 18.51
- [ ] **T02** Average trip distance for card payments
  - SQL: `SELECT AVG(trip_distance) FROM taxi WHERE payment_type = 1`
  - Answer: 3.28
- [ ] **T03** Total recorded fares
  - SQL: `SELECT SUM(fare_amount) FROM taxi`
  - Answer: 52,372,442.91
- [ ] **T04** Number of cash trips
  - SQL: `SELECT COUNT(*) FROM taxi WHERE payment_type = 2`
  - Answer: 416,098
- [ ] **T05** Average fare by payment type *(sample)*
  - SQL: `SELECT payment_type, AVG(fare_amount) AS v FROM taxi GROUP BY payment_type`
  - Answer: 1: 18.39; 3: 17.21; 2: 18.60; 4: 19.70; 0: 20.37
- [ ] **T06** Trips by hour of day
  - SQL: `SELECT hour(tpep_pickup_datetime) AS hr, COUNT(*) AS v FROM taxi GROUP BY hour(tpep_pickup_datetime)`
  - Answer: 18: 203,577; 14: 175,257; 12: 157,535; 13: 162,733; 6: 38,914 ... (24 rows)
- [ ] **T07** Which pickup zone has the most trips? *(the model understood it differently)*
  - SQL: `SELECT PULocationID, COUNT(*) AS v FROM taxi GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 161: 138,622
- [ ] **T08** Which payment type has the highest average fare?
  - SQL: `SELECT payment_type, AVG(fare_amount) AS v FROM taxi GROUP BY payment_type ORDER BY v DESC LIMIT 1`
  - Answer: 0: 20.37
- [ ] **T09** Are weekend fares higher than weekday fares?
  - SQL: `SELECT dayofweek(tpep_pickup_datetime) IN (1, 7) AS weekend, AVG(fare_amount) AS v FROM taxi GROUP BY dayofweek(tpep_pickup_datetime) IN (1, 7) ORDER BY v DESC LIMIT 1`
  - Answer: False: 18.71
- [ ] **T10** Average distance of trips with a fare above 20
  - SQL: `SELECT AVG(trip_distance) FROM taxi WHERE fare_amount > 20`
  - Answer: 8.66

### Single numbers

- [ ] **TD001** What is the average fare for trips picked up at JFK Airport (zone 132)? *(sample)*
  - SQL: `SELECT AVG(fare_amount) FROM taxi WHERE PULocationID = 132`
  - Answer: 62.78
- [ ] **TD002** What is the average fare for trips picked up at LaGuardia Airport (zone 138)?
  - SQL: `SELECT AVG(fare_amount) FROM taxi WHERE PULocationID = 138`
  - Answer: 42.33
- [ ] **TD003** What is the average trip distance from JFK Airport (zone 132)?
  - SQL: `SELECT AVG(trip_distance) FROM taxi WHERE PULocationID = 132`
  - Answer: 15.84
- [ ] **TD004** What is the average recorded tip on card payments?
  - SQL: `SELECT AVG(tip_amount) FROM taxi WHERE payment_type = 1`
  - Answer: 4.16
- [ ] **TD005** What is the average fare of trips longer than 10 miles?
  - SQL: `SELECT AVG(fare_amount) FROM taxi WHERE trip_distance > 10`
  - Answer: 64.65
- [ ] **TD006** What is the average fare of trips shorter than 1 mile?
  - SQL: `SELECT AVG(fare_amount) FROM taxi WHERE trip_distance < 1`
  - Answer: 7.73
- [ ] **TD007** What is the average fare on Saturdays and Sundays? *(unclear wording)*
  - SQL: `SELECT AVG(fare_amount) FROM taxi WHERE dayofweek(tpep_pickup_datetime) IN (1, 7)`
  - Answer: 17.91
- [ ] **TD008** What is the average fare for pickups between midnight and 5 am? *(unclear wording)*
  - SQL: `SELECT AVG(fare_amount) FROM taxi WHERE hour(tpep_pickup_datetime) < 5`
  - Answer: 18.82
- [ ] **TD009** What is the average trip distance?
  - SQL: `SELECT AVG(trip_distance) FROM taxi`
  - Answer: 3.30
- [ ] **TD010** What is the average distance of cash trips?
  - SQL: `SELECT AVG(trip_distance) FROM taxi WHERE payment_type = 2`
  - Answer: 3.32
- [ ] **TD011** What is the total distance of all trips, in miles?
  - SQL: `SELECT SUM(trip_distance) FROM taxi`
  - Answer: 9,332,074.13
- [ ] **TD012** What is the total of recorded card tips?
  - SQL: `SELECT SUM(tip_amount) FROM taxi WHERE payment_type = 1`
  - Answer: 9,420,960.45
- [ ] **TD013** What is the total fare for trips from Times Square (zone 230)? *(sample)*
  - SQL: `SELECT SUM(fare_amount) FROM taxi WHERE PULocationID = 230`
  - Answer: 1,825,096.82
- [ ] **TD014** What was the total fare on 15 January 2024?
  - SQL: `SELECT SUM(fare_amount) FROM taxi WHERE tpep_pickup_datetime >= '2024-01-15' AND tpep_pickup_datetime < '2024-01-16'`
  - Answer: 1,448,379.94
- [ ] **TD015** How many trips were longer than 20 miles?
  - SQL: `SELECT COUNT(*) FROM taxi WHERE trip_distance > 20`
  - Answer: 28,536
- [ ] **TD016** How many trips had a fare above 50 dollars?
  - SQL: `SELECT COUNT(*) FROM taxi WHERE fare_amount > 50`
  - Answer: 176,941
- [ ] **TD017** How many trips started in Midtown Center (zone 161)?
  - SQL: `SELECT COUNT(*) FROM taxi WHERE PULocationID = 161`
  - Answer: 138,622
- [ ] **TD018** How many trips started during the morning rush, 7 to 9:59 am, on weekdays? *(the model understood it differently)*
  - SQL: `SELECT COUNT(*) FROM taxi WHERE hour(tpep_pickup_datetime) BETWEEN 7 AND 9 AND NOT dayofweek(tpep_pickup_datetime) IN (1, 7)`
  - Answer: 270,346
- [ ] **TD019** How many card trips had a recorded tip above 10 dollars?
  - SQL: `SELECT COUNT(*) FROM taxi WHERE payment_type = 1 AND tip_amount > 10`
  - Answer: 165,087
- [ ] **TD020** How many trips from the two Queens airports (zones 132 and 138) were paid in cash?
  - SQL: `SELECT COUNT(*) FROM taxi WHERE PULocationID IN (132, 138) AND payment_type = 2`
  - Answer: 43,691

### Group-by tables

- [ ] **TD021** How many trips were there for each payment type?
  - SQL: `SELECT payment_type AS g, COUNT(*) AS v FROM taxi GROUP BY payment_type`
  - Answer: 1: 2,266,160; 3: 9,767; 2: 416,098; 4: 22,553; 0: 115,067
- [ ] **TD022** What is the total fare for each payment type?
  - SQL: `SELECT payment_type AS g, SUM(fare_amount) AS v FROM taxi GROUP BY payment_type`
  - Answer: 1: 41,676,269.07; 3: 168,105.96; 2: 7,739,484.27; 4: 444,332.50; 0: 2,344,251.11
- [ ] **TD023** What is the average trip distance for each payment type?
  - SQL: `SELECT payment_type AS g, AVG(trip_distance) AS v FROM taxi GROUP BY payment_type`
  - Answer: 1: 3.28; 3: 2.85; 2: 3.32; 4: 3.42; 0: 3.50
- [ ] **TD024** How many trips were there on each day of the week (1 = Sunday)? *(sample)*
  - SQL: `SELECT dayofweek(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi GROUP BY dayofweek(tpep_pickup_datetime)`
  - Answer: 6: 390,800; 5: 410,295; 7: 401,548; 1: 322,005; 3: 442,961 ... (7 rows)
- [ ] **TD025** What is the average fare on each day of the week (1 = Sunday)?
  - SQL: `SELECT dayofweek(tpep_pickup_datetime) AS g, AVG(fare_amount) AS v FROM taxi GROUP BY dayofweek(tpep_pickup_datetime)`
  - Answer: 6: 18.21; 5: 18.63; 7: 17.26; 1: 18.72; 3: 18.62 ... (7 rows)
- [ ] **TD026** What is the average trip distance on each day of the week (1 = Sunday)?
  - SQL: `SELECT dayofweek(tpep_pickup_datetime) AS g, AVG(trip_distance) AS v FROM taxi GROUP BY dayofweek(tpep_pickup_datetime)`
  - Answer: 6: 3.21; 5: 3.23; 7: 2.99; 1: 3.56; 3: 3.26 ... (7 rows)
- [ ] **TD027** What is the total fare on each day of the week (1 = Sunday)?
  - SQL: `SELECT dayofweek(tpep_pickup_datetime) AS g, SUM(fare_amount) AS v FROM taxi GROUP BY dayofweek(tpep_pickup_datetime)`
  - Answer: 6: 7,117,178.09; 5: 7,643,091.64; 7: 6,931,321.22; 1: 6,027,420.30; 3: 8,249,218.60 ... (7 rows)
- [ ] **TD028** What is the average fare for each pickup hour?
  - SQL: `SELECT hour(tpep_pickup_datetime) AS g, AVG(fare_amount) AS v FROM taxi GROUP BY hour(tpep_pickup_datetime)`
  - Answer: 18: 17.03; 14: 19.30; 12: 17.82; 13: 18.44; 6: 22.02 ... (24 rows)
- [ ] **TD029** What is the average trip distance for each pickup hour?
  - SQL: `SELECT hour(tpep_pickup_datetime) AS g, AVG(trip_distance) AS v FROM taxi GROUP BY hour(tpep_pickup_datetime)`
  - Answer: 18: 2.87; 14: 3.34; 12: 2.99; 13: 3.17; 6: 4.73 ... (24 rows)
- [ ] **TD030** What is the total fare for each pickup hour?
  - SQL: `SELECT hour(tpep_pickup_datetime) AS g, SUM(fare_amount) AS v FROM taxi GROUP BY hour(tpep_pickup_datetime)`
  - Answer: 18: 3,466,871.27; 14: 3,382,325.66; 12: 2,807,520.69; 13: 3,000,901.13; 6: 857,000.46 ... (24 rows)
- [ ] **TD031** What is the average recorded card tip for each pickup hour?
  - SQL: `SELECT hour(tpep_pickup_datetime) AS g, AVG(tip_amount) AS v FROM taxi WHERE payment_type = 1 GROUP BY hour(tpep_pickup_datetime)`
  - Answer: 18: 4.10; 14: 4.28; 12: 3.98; 13: 4.11; 6: 4.15 ... (24 rows)
- [ ] **TD032** How many trips from JFK Airport (zone 132) were there for each pickup hour?
  - SQL: `SELECT hour(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi WHERE PULocationID = 132 GROUP BY hour(tpep_pickup_datetime)`
  - Answer: 13: 6,280; 18: 7,946; 14: 7,839; 12: 4,433; 16: 10,628 ... (24 rows)
- [ ] **TD033** How many cash trips were there for each pickup hour?
  - SQL: `SELECT hour(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi WHERE payment_type = 2 GROUP BY hour(tpep_pickup_datetime)`
  - Answer: 12: 27,785; 18: 26,173; 14: 30,127; 13: 28,761; 17: 27,151 ... (24 rows)
- [ ] **TD034** How many trips started at each Queens airport (zones 132 and 138)? *(sample)*
  - SQL: `SELECT PULocationID AS g, COUNT(*) AS v FROM taxi WHERE PULocationID IN (132, 138) GROUP BY PULocationID`
  - Answer: 138: 87,020; 132: 137,290
- [ ] **TD035** What is the average fare from each Queens airport (zones 132 and 138)? *(the model understood it differently)*
  - SQL: `SELECT PULocationID AS g, AVG(fare_amount) AS v FROM taxi WHERE PULocationID IN (132, 138) GROUP BY PULocationID`
  - Answer: 138: 42.33; 132: 62.78
- [ ] **TD036** What is the average distance from each Queens airport (zones 132 and 138)? *(the model understood it differently)*
  - SQL: `SELECT PULocationID AS g, AVG(trip_distance) AS v FROM taxi WHERE PULocationID IN (132, 138) GROUP BY PULocationID`
  - Answer: 138: 9.71; 132: 15.84
- [ ] **TD037** What is the average fare from each Upper East Side zone (236 and 237)?
  - SQL: `SELECT PULocationID AS g, AVG(fare_amount) AS v FROM taxi WHERE PULocationID IN (236, 237) GROUP BY PULocationID`
  - Answer: 237: 12.38; 236: 12.87
- [ ] **TD038** What is the total fare from each Upper East Side zone (236 and 237)?
  - SQL: `SELECT PULocationID AS g, SUM(fare_amount) AS v FROM taxi WHERE PULocationID IN (236, 237) GROUP BY PULocationID`
  - Answer: 237: 1,714,689.62; 236: 1,704,188.73
- [ ] **TD039** What is the average recorded tip from each Queens airport (zones 132 and 138) on card payments? *(the model understood it differently)*
  - SQL: `SELECT PULocationID AS g, AVG(tip_amount) AS v FROM taxi WHERE PULocationID IN (132, 138) AND payment_type = 1 GROUP BY PULocationID`
  - Answer: 138: 10.26; 132: 12.40
- [ ] **TD040** How many trips fall in each distance band: under 1, 1 to 3, 3 to 10, 10 or more miles? *(unclear wording)*
  - SQL: `SELECT CASE WHEN trip_distance < 1 THEN 'under 1' WHEN trip_distance < 3 THEN '1 to 3' WHEN trip_distance < 10 THEN '3 to 10' ELSE '10 or more' END AS g, COUNT(*) AS v FROM taxi GROUP BY CASE WHEN trip_distance < 1 THEN 'under 1' WHEN trip_distance < 3 THEN '1 to 3' WHEN trip_distance < 10 THEN '3 to 10' ELSE '10 or more' END`
  - Answer: 3 to 10: 537,274; 1 to 3: 1,413,823; under 1: 654,917; 10 or more: 223,631
- [ ] **TD041** What is the average fare in each distance band: under 1, 1 to 3, 3 to 10, 10 or more miles? *(unclear wording)*
  - SQL: `SELECT CASE WHEN trip_distance < 1 THEN 'under 1' WHEN trip_distance < 3 THEN '1 to 3' WHEN trip_distance < 10 THEN '3 to 10' ELSE '10 or more' END AS g, AVG(fare_amount) AS v FROM taxi GROUP BY CASE WHEN trip_distance < 1 THEN 'under 1' WHEN trip_distance < 3 THEN '1 to 3' WHEN trip_distance < 10 THEN '3 to 10' ELSE '10 or more' END`
  - Answer: 3 to 10: 27.16; 1 to 3: 12.94; under 1: 7.73; 10 or more: 64.53
- [ ] **TD042** How many trips started in each part of the day: night (0 to 5), morning (6 to 11), afternoon (12 to 17), evening (18 to 23)? *(the model understood it differently)*
  - SQL: `SELECT CASE WHEN hour(tpep_pickup_datetime) < 6 THEN 'night' WHEN hour(tpep_pickup_datetime) < 12 THEN 'morning' WHEN hour(tpep_pickup_datetime) < 18 THEN 'afternoon' ELSE 'evening' END AS g, COUNT(*) AS v FROM taxi GROUP BY CASE WHEN hour(tpep_pickup_datetime) < 6 THEN 'night' WHEN hour(tpep_pickup_datetime) < 12 THEN 'morning' WHEN hour(tpep_pickup_datetime) < 18 THEN 'afternoon' ELSE 'evening' END`
  - Answer: afternoon: 1,056,725; evening: 927,802; night: 213,530; morning: 631,588
- [ ] **TD043** What is the average fare in each part of the day: night (0 to 5), morning (6 to 11), afternoon (12 to 17), evening (18 to 23)? *(the model understood it differently)*
  - SQL: `SELECT CASE WHEN hour(tpep_pickup_datetime) < 6 THEN 'night' WHEN hour(tpep_pickup_datetime) < 12 THEN 'morning' WHEN hour(tpep_pickup_datetime) < 18 THEN 'afternoon' ELSE 'evening' END AS g, AVG(fare_amount) AS v FROM taxi GROUP BY CASE WHEN hour(tpep_pickup_datetime) < 6 THEN 'night' WHEN hour(tpep_pickup_datetime) < 12 THEN 'morning' WHEN hour(tpep_pickup_datetime) < 18 THEN 'afternoon' ELSE 'evening' END`
  - Answer: afternoon: 18.74; evening: 18.20; night: 19.52; morning: 18.25

### Rankings

- [ ] **TD044** What are the top 5 pickup zones by number of trips? *(almost a tie)*
  - SQL: `SELECT PULocationID AS g, COUNT(*) AS v FROM taxi GROUP BY PULocationID ORDER BY v DESC LIMIT 5`
  - Answer: 161: 138,622; 237: 138,498; 132: 137,290; 236: 132,465; 162: 103,297
- [ ] **TD045** Which pickup zone has the highest total fare?
  - SQL: `SELECT PULocationID AS g, SUM(fare_amount) AS v FROM taxi GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 132: 8,619,160.98
- [ ] **TD046** What are the top 3 pickup zones by total fare?
  - SQL: `SELECT PULocationID AS g, SUM(fare_amount) AS v FROM taxi GROUP BY PULocationID ORDER BY v DESC LIMIT 3`
  - Answer: 132: 8,619,160.98; 138: 3,683,827.85; 161: 2,148,112.05
- [ ] **TD047** What are the top 3 pickup zones by total distance travelled?
  - SQL: `SELECT PULocationID AS g, SUM(trip_distance) AS v FROM taxi GROUP BY PULocationID ORDER BY v DESC LIMIT 3`
  - Answer: 132: 2,174,511.74; 138: 844,787.94; 161: 322,470.23
- [ ] **TD048** Which pickup zone has the most cash trips?
  - SQL: `SELECT PULocationID AS g, COUNT(*) AS v FROM taxi WHERE payment_type = 2 GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 132: 32,139
- [ ] **TD049** Which pickup zone has the most trips between midnight and 5 am? *(unclear wording)*
  - SQL: `SELECT PULocationID AS g, COUNT(*) AS v FROM taxi WHERE hour(tpep_pickup_datetime) < 5 GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 79: 17,736
- [ ] **TD050** What are the top 3 pickup zones for weekend trips? *(almost a tie)*
  - SQL: `SELECT PULocationID AS g, COUNT(*) AS v FROM taxi WHERE dayofweek(tpep_pickup_datetime) IN (1, 7) GROUP BY PULocationID ORDER BY v DESC LIMIT 3`
  - Answer: 132: 35,266; 79: 27,792; 142: 27,781
- [ ] **TD051** Which pickup zone has the most trips longer than 10 miles? *(the model understood it differently)*
  - SQL: `SELECT PULocationID AS g, COUNT(*) AS v FROM taxi WHERE trip_distance > 10 GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 132: 112,976
- [ ] **TD052** What are the top 3 pickup zones during the weekday morning rush, 7 to 9:59 am?
  - SQL: `SELECT PULocationID AS g, COUNT(*) AS v FROM taxi WHERE hour(tpep_pickup_datetime) BETWEEN 7 AND 9 AND NOT dayofweek(tpep_pickup_datetime) IN (1, 7) GROUP BY PULocationID ORDER BY v DESC LIMIT 3`
  - Answer: 236: 19,254; 237: 14,302; 186: 12,912
- [ ] **TD053** Which pickup hour is the busiest?
  - SQL: `SELECT hour(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi GROUP BY hour(tpep_pickup_datetime) ORDER BY v DESC LIMIT 1`
  - Answer: 18: 203,577
- [ ] **TD054** Which pickup hour is the quietest?
  - SQL: `SELECT hour(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi GROUP BY hour(tpep_pickup_datetime) ORDER BY v ASC LIMIT 1`
  - Answer: 4: 15,090
- [ ] **TD055** What are the 3 busiest pickup hours? *(almost a tie)*
  - SQL: `SELECT hour(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi GROUP BY hour(tpep_pickup_datetime) ORDER BY v DESC LIMIT 3`
  - Answer: 18: 203,577; 17: 197,568; 16: 182,390
- [ ] **TD056** Which pickup hour has the highest average fare? *(sample)*
  - SQL: `SELECT hour(tpep_pickup_datetime) AS g, AVG(fare_amount) AS v FROM taxi GROUP BY hour(tpep_pickup_datetime) ORDER BY v DESC LIMIT 1`
  - Answer: 5: 27.52
- [ ] **TD057** Which pickup hour has the longest average trip distance?
  - SQL: `SELECT hour(tpep_pickup_datetime) AS g, AVG(trip_distance) AS v FROM taxi GROUP BY hour(tpep_pickup_datetime) ORDER BY v DESC LIMIT 1`
  - Answer: 5: 6.23
- [ ] **TD058** Which day of the week has the most trips (1 = Sunday)?
  - SQL: `SELECT dayofweek(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi GROUP BY dayofweek(tpep_pickup_datetime) ORDER BY v DESC LIMIT 1`
  - Answer: 4: 474,333
- [ ] **TD059** Which day of the week has the highest average fare (1 = Sunday)?
  - SQL: `SELECT dayofweek(tpep_pickup_datetime) AS g, AVG(fare_amount) AS v FROM taxi GROUP BY dayofweek(tpep_pickup_datetime) ORDER BY v DESC LIMIT 1`
  - Answer: 2: 19.73
- [ ] **TD060** Which date in January 2024 had the most trips? *(almost a tie)*
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi GROUP BY date(tpep_pickup_datetime) ORDER BY v DESC LIMIT 1`
  - Answer: 2024-01-27: 105,653
- [ ] **TD061** Which date in January 2024 had the fewest trips?
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi GROUP BY date(tpep_pickup_datetime) ORDER BY v ASC LIMIT 1`
  - Answer: 2024-01-07: 64,353

### Comparisons

- [ ] **TD062** Is the average fare higher from JFK Airport (zone 132) or LaGuardia Airport (zone 138)?
  - SQL: `SELECT PULocationID AS g, AVG(fare_amount) AS v FROM taxi WHERE PULocationID IN (132, 138) GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 132: 62.78
- [ ] **TD063** Are there more trips from JFK Airport (zone 132) or LaGuardia Airport (zone 138)?
  - SQL: `SELECT PULocationID AS g, COUNT(*) AS v FROM taxi WHERE PULocationID IN (132, 138) GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 132: 137,290
- [ ] **TD064** Is the average trip longer from JFK Airport (zone 132) or LaGuardia Airport (zone 138)?
  - SQL: `SELECT PULocationID AS g, AVG(trip_distance) AS v FROM taxi WHERE PULocationID IN (132, 138) GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 132: 15.84
- [ ] **TD065** Is the average fare higher for card (1) or cash (2) trips?
  - SQL: `SELECT payment_type AS g, AVG(fare_amount) AS v FROM taxi WHERE payment_type IN (1, 2) GROUP BY payment_type ORDER BY v DESC LIMIT 1`
  - Answer: 2: 18.60
- [ ] **TD066** Is the average trip longer for card (1) or cash (2) payments? *(almost a tie)*
  - SQL: `SELECT payment_type AS g, AVG(trip_distance) AS v FROM taxi WHERE payment_type IN (1, 2) GROUP BY payment_type ORDER BY v DESC LIMIT 1`
  - Answer: 2: 3.32
- [ ] **TD067** Are there more trips from Upper East Side North (236) or Upper East Side South (237)?
  - SQL: `SELECT PULocationID AS g, COUNT(*) AS v FROM taxi WHERE PULocationID IN (236, 237) GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 237: 138,498
- [ ] **TD068** Is the average fare higher from Upper East Side North (236) or Upper East Side South (237)? *(sample)*
  - SQL: `SELECT PULocationID AS g, AVG(fare_amount) AS v FROM taxi WHERE PULocationID IN (236, 237) GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 236: 12.87
- [ ] **TD069** Are there more trips from Times Square (230) or Penn Station (186)?
  - SQL: `SELECT PULocationID AS g, COUNT(*) AS v FROM taxi WHERE PULocationID IN (230, 186) GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 230: 101,923
- [ ] **TD070** Is the average fare higher from Times Square (230) or Penn Station (186)?
  - SQL: `SELECT PULocationID AS g, AVG(fare_amount) AS v FROM taxi WHERE PULocationID IN (230, 186) GROUP BY PULocationID ORDER BY v DESC LIMIT 1`
  - Answer: 230: 17.91
- [ ] **TD071** Is the average fare higher at night (midnight to 4:59 am) than at other times? *(the model understood it differently)*
  - SQL: `SELECT hour(tpep_pickup_datetime) < 5 AS g, AVG(fare_amount) AS v FROM taxi GROUP BY hour(tpep_pickup_datetime) < 5 ORDER BY v DESC LIMIT 1`
  - Answer: True: 18.82
- [ ] **TD072** Are weekend trips longer on average than weekday trips? *(the model understood it differently)*
  - SQL: `SELECT dayofweek(tpep_pickup_datetime) IN (1, 7) AS g, AVG(trip_distance) AS v FROM taxi GROUP BY dayofweek(tpep_pickup_datetime) IN (1, 7) ORDER BY v DESC LIMIT 1`
  - Answer: False: 3.32
- [ ] **TD073** Are there more trips before noon or from noon onwards?
  - SQL: `SELECT hour(tpep_pickup_datetime) < 12 AS g, COUNT(*) AS v FROM taxi GROUP BY hour(tpep_pickup_datetime) < 12 ORDER BY v DESC LIMIT 1`
  - Answer: False: 1,984,527
- [ ] **TD074** Is the average recorded card tip higher on weekends than on weekdays? *(the model understood it differently)*
  - SQL: `SELECT dayofweek(tpep_pickup_datetime) IN (1, 7) AS g, AVG(tip_amount) AS v FROM taxi WHERE payment_type = 1 GROUP BY dayofweek(tpep_pickup_datetime) IN (1, 7) ORDER BY v DESC LIMIT 1`
  - Answer: False: 4.21
- [ ] **TD075** Were there more trips in the first 15 days of January 2024 or in the rest of the month?
  - SQL: `SELECT day(tpep_pickup_datetime) <= 15 AS g, COUNT(*) AS v FROM taxi GROUP BY day(tpep_pickup_datetime) <= 15 ORDER BY v DESC LIMIT 1`
  - Answer: False: 1,529,411

### Trends

- [ ] **TD076** How did the number of trips change from day to day in January 2024?
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi GROUP BY date(tpep_pickup_datetime)`
  - Answer: 2024-01-08: 76,658; 2024-01-06: 92,545; 2024-01-20: 103,179; 2024-01-19: 91,860; 2024-01-21: 80,079 ... (31 rows)
- [ ] **TD077** How did the average fare change from day to day in January 2024?
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, AVG(fare_amount) AS v FROM taxi GROUP BY date(tpep_pickup_datetime)`
  - Answer: 2024-01-08: 19.10; 2024-01-06: 17.68; 2024-01-20: 16.64; 2024-01-19: 17.55; 2024-01-21: 18.80 ... (31 rows)
- [ ] **TD078** How did the total fare change from day to day in January 2024?
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, SUM(fare_amount) AS v FROM taxi GROUP BY date(tpep_pickup_datetime)`
  - Answer: 2024-01-08: 1,464,463.69; 2024-01-06: 1,635,846.75; 2024-01-20: 1,717,025.51; 2024-01-19: 1,612,063.32; 2024-01-21: 1,505,292.65 ... (31 rows)
- [ ] **TD079** How did the average trip distance change from day to day in January 2024?
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, AVG(trip_distance) AS v FROM taxi GROUP BY date(tpep_pickup_datetime)`
  - Answer: 2024-01-08: 3.58; 2024-01-06: 3.20; 2024-01-20: 2.86; 2024-01-19: 3.07; 2024-01-21: 3.60 ... (31 rows)
- [ ] **TD080** How did the daily number of cash trips change in January 2024?
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi WHERE payment_type = 2 GROUP BY date(tpep_pickup_datetime)`
  - Answer: 2024-01-20: 13,740; 2024-01-19: 12,674; 2024-01-06: 15,074; 2024-01-08: 12,267; 2024-01-26: 14,048 ... (31 rows)
- [ ] **TD081** How did the daily number of trips from JFK Airport (zone 132) change in January 2024? *(sample)*
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi WHERE PULocationID = 132 GROUP BY date(tpep_pickup_datetime)`
  - Answer: 2024-01-19: 3,708; 2024-01-08: 4,813; 2024-01-06: 4,465; 2024-01-20: 3,715; 2024-01-21: 4,918 ... (31 rows)
- [ ] **TD082** How did the average fare from LaGuardia Airport (zone 138) change from day to day in January 2024?
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, AVG(fare_amount) AS v FROM taxi WHERE PULocationID = 138 GROUP BY date(tpep_pickup_datetime)`
  - Answer: 2024-01-06: 40; 2024-01-19: 42.23; 2024-01-08: 42.27; 2024-01-20: 41.21; 2024-01-17: 42.98 ... (31 rows)
- [ ] **TD083** How did the average recorded card tip change from day to day in January 2024?
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, AVG(tip_amount) AS v FROM taxi WHERE payment_type = 1 GROUP BY date(tpep_pickup_datetime)`
  - Answer: 2024-01-08: 4.24; 2024-01-06: 3.91; 2024-01-20: 3.70; 2024-01-19: 3.98; 2024-01-21: 4.22 ... (31 rows)
- [ ] **TD084** How did the number of trips change from week to week in January 2024?
  - SQL: `SELECT date_trunc('week', tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi GROUP BY date_trunc('week', tpep_pickup_datetime)`
  - Answer: 2024-01-01 00:00:00: 579,733; 2024-01-22 00:00:00: 678,678; 2024-01-15 00:00:00: 648,176; 2024-01-08 00:00:00: 646,823; 2024-01-29 00:00:00: 276,235
- [ ] **TD085** How did the average fare change from week to week in January 2024?
  - SQL: `SELECT date_trunc('week', tpep_pickup_datetime) AS g, AVG(fare_amount) AS v FROM taxi GROUP BY date_trunc('week', tpep_pickup_datetime)`
  - Answer: 2024-01-01 00:00:00: 19.56; 2024-01-22 00:00:00: 18.17; 2024-01-15 00:00:00: 18.32; 2024-01-08 00:00:00: 18.29; 2024-01-29 00:00:00: 18.10
- [ ] **TD086** How did the total fare change from week to week in January 2024?
  - SQL: `SELECT date_trunc('week', tpep_pickup_datetime) AS g, SUM(fare_amount) AS v FROM taxi GROUP BY date_trunc('week', tpep_pickup_datetime)`
  - Answer: 2024-01-01 00:00:00: 11,338,238.60; 2024-01-22 00:00:00: 12,329,357.87; 2024-01-15 00:00:00: 11,874,060.65; 2024-01-08 00:00:00: 11,831,855.06; 2024-01-29 00:00:00: 4,998,930.73
- [ ] **TD087** How did the average trip distance change from week to week in January 2024?
  - SQL: `SELECT date_trunc('week', tpep_pickup_datetime) AS g, AVG(trip_distance) AS v FROM taxi GROUP BY date_trunc('week', tpep_pickup_datetime)`
  - Answer: 2024-01-01 00:00:00: 3.67; 2024-01-22 00:00:00: 3.14; 2024-01-15 00:00:00: 3.24; 2024-01-08 00:00:00: 3.26; 2024-01-29 00:00:00: 3.13
- [ ] **TD088** How did the daily number of trips longer than 10 miles change in January 2024?
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi WHERE trip_distance > 10 GROUP BY date(tpep_pickup_datetime)`
  - Answer: 2024-01-08: 7,349; 2024-01-06: 6,596; 2024-01-19: 6,309; 2024-01-20: 5,468; 2024-01-21: 7,581 ... (31 rows)
- [ ] **TD089** How did the weekly number of trips from Times Square (zone 230) change in January 2024?
  - SQL: `SELECT date_trunc('week', tpep_pickup_datetime) AS g, COUNT(*) AS v FROM taxi WHERE PULocationID = 230 GROUP BY date_trunc('week', tpep_pickup_datetime)`
  - Answer: 2024-01-22 00:00:00: 22,780; 2024-01-01 00:00:00: 21,917; 2024-01-15 00:00:00: 24,031; 2024-01-08 00:00:00: 23,350; 2024-01-29 00:00:00: 9,845
- [ ] **TD090** How did the total recorded card tips change from day to day in January 2024?
  - SQL: `SELECT date(tpep_pickup_datetime) AS g, SUM(tip_amount) AS v FROM taxi WHERE payment_type = 1 GROUP BY date(tpep_pickup_datetime)`
  - Answer: 2024-01-08: 260,817.91; 2024-01-06: 281,608.53; 2024-01-20: 301,930.15; 2024-01-19: 297,062.33; 2024-01-21: 268,038.67 ... (31 rows)

### Questions the data cannot answer

- [ ] **TX01** What is the average age of the drivers?
  - Should be refused: No driver information in the data
- [ ] **TX02** Which driver earned the most?
  - Should be refused: No driver information in the data
- [ ] **TX03** What is the average cash tip?
  - Should be refused: Cash tips are not recorded
- [ ] **TX04** What is the average passenger rating?
  - Should be refused: No ratings in the data
- [ ] **TX05** How many passengers left something behind in the taxi?
  - Should be refused: No lost-property information in the data
- [ ] **TX06** Did rain increase the number of trips?
  - Should be refused: No weather information in the data
- [ ] **TX07** What was the average waiting time before pickup?
  - Should be refused: No request time in the data
- [ ] **TX08** How many trips will there be next month?
  - Should be refused: Asks for a forecast
- [ ] **TX09** What is the average fare for Uber trips?
  - Should be refused: No company field, and these are yellow taxi records
- [ ] **TX10** Which car model is used most?
  - Should be refused: No vehicle information in the data

## 311 requests (January to March 2024)

### Pilot questions, used while the system was built

- [ ] **C01** Number of requests in Queens
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE borough = 'QUEENS'`
  - Answer: 190,286
- [ ] **C02** Requests by borough
  - SQL: `SELECT borough, COUNT(*) AS v FROM nyc311 GROUP BY borough`
  - Answer: BRONX: 163,024; MANHATTAN: 165,931; BROOKLYN: 247,099; QUEENS: 190,286; STATEN ISLAND: 27,437
- [ ] **C03** Which borough has the most requests?
  - SQL: `SELECT borough, COUNT(*) AS v FROM nyc311 GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: BROOKLYN: 247,099
- [ ] **C04** Top 3 complaint types in Brooklyn
  - SQL: `SELECT complaint_type, COUNT(*) AS v FROM nyc311 WHERE borough = 'BROOKLYN' GROUP BY complaint_type ORDER BY v DESC LIMIT 3`
  - Answer: Illegal Parking: 47,599; HEAT/HOT WATER: 26,906; Noise - Residential: 20,500
- [ ] **C05** Requests per month
  - SQL: `SELECT month(created_date) AS mo, COUNT(*) AS v FROM nyc311 GROUP BY month(created_date)`
  - Answer: 1: 287,060; 3: 266,451; 2: 240,266

### Single numbers

- [ ] **CD001** How many requests came from Brooklyn? *(sample)*
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE borough = 'BROOKLYN'`
  - Answer: 247,099
- [ ] **CD002** How many requests came from the Bronx?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE borough = 'BRONX'`
  - Answer: 163,024
- [ ] **CD003** How many requests came from Manhattan?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE borough = 'MANHATTAN'`
  - Answer: 165,931
- [ ] **CD004** How many requests came from Staten Island?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE borough = 'STATEN ISLAND'`
  - Answer: 27,437
- [ ] **CD005** How many 'Illegal Parking' requests were there?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE complaint_type = 'Illegal Parking'`
  - Answer: 123,075
- [ ] **CD006** How many 'HEAT/HOT WATER' requests were there?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE complaint_type = 'HEAT/HOT WATER'`
  - Answer: 106,446
- [ ] **CD007** How many 'Noise - Residential' requests were there?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE complaint_type = 'Noise - Residential'`
  - Answer: 68,496
- [ ] **CD008** How many 'Rodent' requests were there?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE complaint_type = 'Rodent'`
  - Answer: 8,628
- [ ] **CD009** How many requests went to NYPD?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE agency = 'NYPD'`
  - Answer: 316,870
- [ ] **CD010** How many requests went to HPD (housing)?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE agency = 'HPD'`
  - Answer: 228,105
- [ ] **CD011** How many requests went to DSNY (sanitation)? *(sample)*
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE agency = 'DSNY'`
  - Answer: 65,610
- [ ] **CD012** How many 'Noise - Residential' requests came from the Bronx?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE complaint_type = 'Noise - Residential' AND borough = 'BRONX'`
  - Answer: 17,944
- [ ] **CD013** How many 'Illegal Parking' requests came from Queens?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE complaint_type = 'Illegal Parking' AND borough = 'QUEENS'`
  - Answer: 36,358
- [ ] **CD014** How many 'HEAT/HOT WATER' requests came from the Bronx?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE complaint_type = 'HEAT/HOT WATER' AND borough = 'BRONX'`
  - Answer: 39,311
- [ ] **CD015** How many 'Rodent' requests came from Brooklyn?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE complaint_type = 'Rodent' AND borough = 'BROOKLYN'`
  - Answer: 3,421
- [ ] **CD016** How many 'Street Condition' requests came from Staten Island?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE complaint_type = 'Street Condition' AND borough = 'STATEN ISLAND'`
  - Answer: 2,466
- [ ] **CD017** How many requests in Manhattan went to NYPD?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE agency = 'NYPD' AND borough = 'MANHATTAN'`
  - Answer: 58,581
- [ ] **CD018** How many requests in Queens went to DOT (transport)?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE agency = 'DOT' AND borough = 'QUEENS'`
  - Answer: 17,345
- [ ] **CD019** How many requests were opened in February 2024?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE month(created_date) = 2`
  - Answer: 240,266
- [ ] **CD020** How many requests were opened on weekends?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE dayofweek(created_date) IN (1, 7)`
  - Answer: 196,360
- [ ] **CD021** How many requests were opened between midnight and 5 am? *(unclear wording)*
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE hour(created_date) < 5`
  - Answer: 73,159
- [ ] **CD022** How many requests came from Brooklyn in March 2024? *(sample)*
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE month(created_date) = 3 AND borough = 'BROOKLYN'`
  - Answer: 81,662
- [ ] **CD023** How many 'HEAT/HOT WATER' requests were opened in January 2024?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE month(created_date) = 1 AND complaint_type = 'HEAT/HOT WATER'`
  - Answer: 51,325
- [ ] **CD024** How many 'Noise - Residential' requests were opened on weekends?
  - SQL: `SELECT COUNT(*) FROM nyc311 WHERE dayofweek(created_date) IN (1, 7) AND complaint_type = 'Noise - Residential'`
  - Answer: 26,689

### Group-by tables

- [ ] **CD025** How many requests did each agency receive?
  - SQL: `SELECT agency AS g, COUNT(*) AS v FROM nyc311 GROUP BY agency`
  - Answer: DEP: 38,764; EDC: 7,006; NYPD: 316,870; DPR: 19,669; DOHMH: 19,126 ... (14 rows)
- [ ] **CD026** How many requests were opened in each hour of the day?
  - SQL: `SELECT hour(created_date) AS g, COUNT(*) AS v FROM nyc311 GROUP BY hour(created_date)`
  - Answer: 12: 47,699; 13: 45,761; 14: 46,327; 18: 36,279; 23: 30,192 ... (24 rows)
- [ ] **CD027** How many requests were opened on each day of the week (1 = Sunday)?
  - SQL: `SELECT dayofweek(created_date) AS g, COUNT(*) AS v FROM nyc311 GROUP BY dayofweek(created_date)`
  - Answer: 6: 114,898; 5: 121,438; 3: 121,791; 7: 97,491; 1: 98,869 ... (7 rows)
- [ ] **CD028** How many 'Illegal Parking' requests came from each borough?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Illegal Parking' GROUP BY borough`
  - Answer: BRONX: 18,466; MANHATTAN: 17,072; BROOKLYN: 47,599; QUEENS: 36,358; STATEN ISLAND: 3,580
- [ ] **CD029** How many 'HEAT/HOT WATER' requests came from each borough?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'HEAT/HOT WATER' GROUP BY borough`
  - Answer: BRONX: 39,311; MANHATTAN: 23,340; BROOKLYN: 26,906; QUEENS: 15,754; STATEN ISLAND: 1,135
- [ ] **CD030** How many 'Noise - Residential' requests came from each borough?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Noise - Residential' GROUP BY borough`
  - Answer: BRONX: 17,944; MANHATTAN: 14,808; BROOKLYN: 20,500; QUEENS: 13,720; STATEN ISLAND: 1,524
- [ ] **CD031** How many 'Blocked Driveway' requests came from each borough?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Blocked Driveway' GROUP BY borough`
  - Answer: BRONX: 6,367; MANHATTAN: 1,186; BROOKLYN: 16,436; QUEENS: 17,947; STATEN ISLAND: 1,131
- [ ] **CD032** How many 'Rodent' requests came from each borough? *(sample)*
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Rodent' GROUP BY borough`
  - Answer: BRONX: 1,365; MANHATTAN: 2,128; BROOKLYN: 3,421; STATEN ISLAND: 219; QUEENS: 1,495
- [ ] **CD033** How many 'Street Condition' requests came from each borough?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Street Condition' GROUP BY borough`
  - Answer: BRONX: 1,953; MANHATTAN: 3,146; BROOKLYN: 4,567; QUEENS: 6,744; STATEN ISLAND: 2,466
- [ ] **CD034** How many requests to NYPD came from each borough?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE agency = 'NYPD' GROUP BY borough`
  - Answer: BRONX: 52,031; MANHATTAN: 58,581; BROOKLYN: 106,086; QUEENS: 91,388; STATEN ISLAND: 8,784
- [ ] **CD035** How many requests to HPD came from each borough?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE agency = 'HPD' GROUP BY borough`
  - Answer: BRONX: 81,431; MANHATTAN: 47,626; BROOKLYN: 63,781; QUEENS: 31,670; STATEN ISLAND: 3,597
- [ ] **CD036** How many requests to DOT came from each borough?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE agency = 'DOT' GROUP BY borough`
  - Answer: BRONX: 6,425; MANHATTAN: 9,531; BROOKLYN: 15,466; QUEENS: 17,345; STATEN ISLAND: 4,536
- [ ] **CD037** How many requests to DSNY came from each borough?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE agency = 'DSNY' GROUP BY borough`
  - Answer: BRONX: 8,881; MANHATTAN: 11,441; BROOKLYN: 23,189; QUEENS: 17,838; STATEN ISLAND: 4,261
- [ ] **CD038** How many requests came from each borough on weekends?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE dayofweek(created_date) IN (1, 7) GROUP BY borough`
  - Answer: BRONX: 39,475; MANHATTAN: 41,995; BROOKLYN: 59,241; QUEENS: 49,165; STATEN ISLAND: 6,484
- [ ] **CD039** How many requests came from each borough in January 2024?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE month(created_date) = 1 GROUP BY borough`
  - Answer: BRONX: 61,490; MANHATTAN: 59,473; BROOKLYN: 91,108; QUEENS: 65,518; STATEN ISLAND: 9,471
- [ ] **CD040** How many requests came from each borough between midnight and 5 am? *(unclear wording)*
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE hour(created_date) < 5 GROUP BY borough`
  - Answer: BRONX: 16,127; MANHATTAN: 15,399; BROOKLYN: 21,456; QUEENS: 18,617; STATEN ISLAND: 1,560
- [ ] **CD041** How many requests from Brooklyn were opened in each hour of the day?
  - SQL: `SELECT hour(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE borough = 'BROOKLYN' GROUP BY hour(created_date)`
  - Answer: 12: 15,316; 13: 14,459; 14: 14,250; 18: 11,064; 9: 16,979 ... (24 rows)
- [ ] **CD042** How many requests from Manhattan were opened in each hour of the day?
  - SQL: `SELECT hour(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE borough = 'MANHATTAN' GROUP BY hour(created_date)`
  - Answer: 18: 7,958; 13: 9,846; 12: 9,839; 14: 10,045; 17: 8,618 ... (24 rows)
- [ ] **CD043** How many 'Noise - Residential' requests were opened in each hour of the day? *(sample)*
  - SQL: `SELECT hour(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Noise - Residential' GROUP BY hour(created_date)`
  - Answer: 18: 3,255; 14: 2,077; 13: 1,738; 12: 1,721; 9: 1,520 ... (24 rows)
- [ ] **CD044** How many 'Illegal Parking' requests were opened in each hour of the day?
  - SQL: `SELECT hour(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Illegal Parking' GROUP BY hour(created_date)`
  - Answer: 12: 6,252; 14: 5,745; 18: 5,609; 13: 5,896; 23: 4,766 ... (24 rows)
- [ ] **CD045** How many 'HEAT/HOT WATER' requests were opened on each day of the week (1 = Sunday)?
  - SQL: `SELECT dayofweek(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'HEAT/HOT WATER' GROUP BY dayofweek(created_date)`
  - Answer: 6: 13,150; 5: 15,942; 1: 14,263; 3: 18,001; 7: 13,229 ... (7 rows)
- [ ] **CD046** How many requests were there for each of these noise types: Residential, Commercial, Vehicle, Street/Sidewalk?
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type IN ('Noise - Residential', 'Noise - Commercial', 'Noise - Vehicle', 'Noise - Street/Sidewalk') GROUP BY complaint_type`
  - Answer: Noise - Vehicle: 9,093; Noise - Commercial: 15,165; Noise - Residential: 68,496; Noise - Street/Sidewalk: 15,718
- [ ] **CD047** How many requests were opened in each part of the day: night (0 to 5), morning (6 to 11), afternoon (12 to 17), evening (18 to 23)?
  - SQL: `SELECT CASE WHEN hour(created_date) < 6 THEN 'night' WHEN hour(created_date) < 12 THEN 'morning' WHEN hour(created_date) < 18 THEN 'afternoon' ELSE 'evening' END AS g, COUNT(*) AS v FROM nyc311 GROUP BY CASE WHEN hour(created_date) < 6 THEN 'night' WHEN hour(created_date) < 12 THEN 'morning' WHEN hour(created_date) < 18 THEN 'afternoon' ELSE 'evening' END`
  - Answer: afternoon: 268,700; evening: 205,019; night: 83,886; morning: 236,172
- [ ] **CD048** How many requests to NYPD were opened on each day of the week (1 = Sunday)?
  - SQL: `SELECT dayofweek(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE agency = 'NYPD' GROUP BY dayofweek(created_date)`
  - Answer: 6: 46,258; 5: 44,221; 3: 41,090; 7: 47,785; 1: 50,647 ... (7 rows)

### Rankings

- [ ] **CD049** What is the most common complaint type?
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 GROUP BY complaint_type ORDER BY v DESC LIMIT 1`
  - Answer: Illegal Parking: 123,075
- [ ] **CD050** What are the 5 most common complaint types?
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 GROUP BY complaint_type ORDER BY v DESC LIMIT 5`
  - Answer: Illegal Parking: 123,075; HEAT/HOT WATER: 106,446; Noise - Residential: 68,496; Blocked Driveway: 43,067; UNSANITARY CONDITION: 28,183
- [ ] **CD051** Which 3 agencies received the most requests?
  - SQL: `SELECT agency AS g, COUNT(*) AS v FROM nyc311 GROUP BY agency ORDER BY v DESC LIMIT 3`
  - Answer: NYPD: 316,870; HPD: 228,105; DSNY: 65,610
- [ ] **CD052** Which borough has the fewest requests?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 GROUP BY borough ORDER BY v ASC LIMIT 1`
  - Answer: STATEN ISLAND: 27,437
- [ ] **CD053** What are the top 3 complaint types in the Bronx? *(sample)*
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 WHERE borough = 'BRONX' GROUP BY complaint_type ORDER BY v DESC LIMIT 3`
  - Answer: HEAT/HOT WATER: 39,311; Illegal Parking: 18,466; Noise - Residential: 17,944
- [ ] **CD054** What are the top 3 complaint types in Queens?
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 WHERE borough = 'QUEENS' GROUP BY complaint_type ORDER BY v DESC LIMIT 3`
  - Answer: Illegal Parking: 36,358; Blocked Driveway: 17,947; HEAT/HOT WATER: 15,754
- [ ] **CD055** What are the top 3 complaint types in Manhattan?
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 WHERE borough = 'MANHATTAN' GROUP BY complaint_type ORDER BY v DESC LIMIT 3`
  - Answer: HEAT/HOT WATER: 23,340; Illegal Parking: 17,072; Noise - Residential: 14,808
- [ ] **CD056** What are the top 3 complaint types in Staten Island?
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 WHERE borough = 'STATEN ISLAND' GROUP BY complaint_type ORDER BY v DESC LIMIT 3`
  - Answer: Illegal Parking: 3,580; Street Condition: 2,466; Noise - Residential: 1,524
- [ ] **CD057** Which borough has the most 'Noise - Residential' requests?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Noise - Residential' GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: BROOKLYN: 20,500
- [ ] **CD058** Which borough has the most 'HEAT/HOT WATER' requests?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'HEAT/HOT WATER' GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: BRONX: 39,311
- [ ] **CD059** Which borough has the most 'Illegal Parking' requests?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Illegal Parking' GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: BROOKLYN: 47,599
- [ ] **CD060** Which borough has the most 'Blocked Driveway' requests?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Blocked Driveway' GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: QUEENS: 17,947
- [ ] **CD061** What are the top 3 complaint types handled by DSNY?
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 WHERE agency = 'DSNY' GROUP BY complaint_type ORDER BY v DESC LIMIT 3`
  - Answer: Derelict Vehicles: 12,364; Dirty Condition: 11,357; Illegal Dumping: 7,104
- [ ] **CD062** Which hour of the day has the most requests? *(almost a tie)*
  - SQL: `SELECT hour(created_date) AS g, COUNT(*) AS v FROM nyc311 GROUP BY hour(created_date) ORDER BY v DESC LIMIT 1`
  - Answer: 9: 49,509
- [ ] **CD063** Which hour of the day has the most 'Noise - Residential' requests?
  - SQL: `SELECT hour(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Noise - Residential' GROUP BY hour(created_date) ORDER BY v DESC LIMIT 1`
  - Answer: 22: 6,494
- [ ] **CD064** Which date had the most requests? *(sample)*
  - SQL: `SELECT date(created_date) AS g, COUNT(*) AS v FROM nyc311 GROUP BY date(created_date) ORDER BY v DESC LIMIT 1`
  - Answer: 2024-01-18: 12,555
- [ ] **CD065** Which day of the week has the fewest requests (1 = Sunday)?
  - SQL: `SELECT dayofweek(created_date) AS g, COUNT(*) AS v FROM nyc311 GROUP BY dayofweek(created_date) ORDER BY v ASC LIMIT 1`
  - Answer: 7: 97,491
- [ ] **CD066** What is the most common complaint type between midnight and 5 am? *(unclear wording)*
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 WHERE hour(created_date) < 5 GROUP BY complaint_type ORDER BY v DESC LIMIT 1`
  - Answer: Noise - Residential: 16,889

### Comparisons

- [ ] **CD067** Are there more requests from Queens or the Bronx?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE borough IN ('QUEENS', 'BRONX') GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: QUEENS: 190,286
- [ ] **CD068** Are there more requests from Manhattan or the Bronx?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE borough IN ('MANHATTAN', 'BRONX') GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: MANHATTAN: 165,931
- [ ] **CD069** Are there more requests from Brooklyn or Queens?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE borough IN ('BROOKLYN', 'QUEENS') GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: BROOKLYN: 247,099
- [ ] **CD070** Are there more 'Noise - Residential' requests from the Bronx or Brooklyn?
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE borough IN ('BRONX', 'BROOKLYN') AND complaint_type = 'Noise - Residential' GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: BROOKLYN: 20,500
- [ ] **CD071** Are there more 'HEAT/HOT WATER' requests from Manhattan or Brooklyn? *(the model understood it differently)*
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE borough IN ('MANHATTAN', 'BROOKLYN') AND complaint_type = 'HEAT/HOT WATER' GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: BROOKLYN: 26,906
- [ ] **CD072** Are there more 'Illegal Parking' requests from Queens or Brooklyn? *(the model understood it differently)*
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE borough IN ('QUEENS', 'BROOKLYN') AND complaint_type = 'Illegal Parking' GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: BROOKLYN: 47,599
- [ ] **CD073** Are there more 'Rodent' requests from Manhattan or Brooklyn? *(the model understood it differently)*
  - SQL: `SELECT borough AS g, COUNT(*) AS v FROM nyc311 WHERE borough IN ('MANHATTAN', 'BROOKLYN') AND complaint_type = 'Rodent' GROUP BY borough ORDER BY v DESC LIMIT 1`
  - Answer: BROOKLYN: 3,421
- [ ] **CD074** Is 'Illegal Parking' or 'HEAT/HOT WATER' the more common complaint?
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type IN ('Illegal Parking', 'HEAT/HOT WATER') GROUP BY complaint_type ORDER BY v DESC LIMIT 1`
  - Answer: Illegal Parking: 123,075
- [ ] **CD075** Is 'Noise - Commercial' or 'Noise - Street/Sidewalk' the more common complaint?
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type IN ('Noise - Commercial', 'Noise - Street/Sidewalk') GROUP BY complaint_type ORDER BY v DESC LIMIT 1`
  - Answer: Noise - Street/Sidewalk: 15,718
- [ ] **CD076** In Queens, is 'Blocked Driveway' or 'HEAT/HOT WATER' the more common complaint?
  - SQL: `SELECT complaint_type AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type IN ('Blocked Driveway', 'HEAT/HOT WATER') AND borough = 'QUEENS' GROUP BY complaint_type ORDER BY v DESC LIMIT 1`
  - Answer: Blocked Driveway: 17,947
- [ ] **CD077** Did NYPD or HPD receive more requests?
  - SQL: `SELECT agency AS g, COUNT(*) AS v FROM nyc311 WHERE agency IN ('NYPD', 'HPD') GROUP BY agency ORDER BY v DESC LIMIT 1`
  - Answer: NYPD: 316,870
- [ ] **CD078** In the Bronx, did NYPD or HPD receive more requests? *(sample)*
  - SQL: `SELECT agency AS g, COUNT(*) AS v FROM nyc311 WHERE agency IN ('NYPD', 'HPD') AND borough = 'BRONX' GROUP BY agency ORDER BY v DESC LIMIT 1`
  - Answer: HPD: 81,431
- [ ] **CD079** Were there more requests in January or March 2024?
  - SQL: `SELECT month(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE month(created_date) IN (1, 3) GROUP BY month(created_date) ORDER BY v DESC LIMIT 1`
  - Answer: 1: 287,060
- [ ] **CD080** Were there more 'HEAT/HOT WATER' requests in January or February 2024? *(the model understood it differently)*
  - SQL: `SELECT month(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE month(created_date) IN (1, 2) AND complaint_type = 'HEAT/HOT WATER' GROUP BY month(created_date) ORDER BY v DESC LIMIT 1`
  - Answer: 1: 51,325
- [ ] **CD081** Are more requests opened before noon or from noon onwards?
  - SQL: `SELECT hour(created_date) < 12 AS g, COUNT(*) AS v FROM nyc311 GROUP BY hour(created_date) < 12 ORDER BY v DESC LIMIT 1`
  - Answer: False: 473,719

### Trends

- [ ] **CD082** How did the number of requests change from day to day from January to March 2024?
  - SQL: `SELECT date(created_date) AS g, COUNT(*) AS v FROM nyc311 GROUP BY date(created_date)`
  - Answer: 2024-03-10: 7,771; 2024-03-15: 8,870; 2024-03-01: 8,949; 2024-01-19: 9,365; 2024-01-08: 9,752 ... (91 rows)
- [ ] **CD083** How did the number of requests change from week to week from January to March 2024?
  - SQL: `SELECT date_trunc('week', created_date) AS g, COUNT(*) AS v FROM nyc311 GROUP BY date_trunc('week', created_date)`
  - Answer: 2024-01-22 00:00:00: 63,451; 2024-01-01 00:00:00: 60,460; 2024-02-26 00:00:00: 59,624; 2024-02-12 00:00:00: 54,897; 2024-01-15 00:00:00: 69,348 ... (13 rows)
- [ ] **CD084** How did the weekly number of 'HEAT/HOT WATER' requests change from January to March 2024?
  - SQL: `SELECT date_trunc('week', created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'HEAT/HOT WATER' GROUP BY date_trunc('week', created_date)`
  - Answer: 2024-01-22 00:00:00: 8,407; 2024-01-01 00:00:00: 10,026; 2024-02-26 00:00:00: 5,714; 2024-02-12 00:00:00: 8,465; 2024-02-19 00:00:00: 7,973 ... (13 rows)
- [ ] **CD085** How did the weekly number of 'Noise - Residential' requests change from January to March 2024?
  - SQL: `SELECT date_trunc('week', created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Noise - Residential' GROUP BY date_trunc('week', created_date)`
  - Answer: 2024-01-01 00:00:00: 5,665; 2024-01-22 00:00:00: 5,488; 2024-02-26 00:00:00: 5,545; 2024-02-12 00:00:00: 5,108; 2024-03-04 00:00:00: 5,039 ... (13 rows)
- [ ] **CD086** How did the weekly number of 'Illegal Parking' requests change from January to March 2024?
  - SQL: `SELECT date_trunc('week', created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Illegal Parking' GROUP BY date_trunc('week', created_date)`
  - Answer: 2024-01-22 00:00:00: 9,752; 2024-01-01 00:00:00: 9,500; 2024-02-26 00:00:00: 9,681; 2024-02-12 00:00:00: 8,116; 2024-01-15 00:00:00: 7,351 ... (13 rows)
- [ ] **CD087** How did the weekly number of requests from the Bronx change from January to March 2024?
  - SQL: `SELECT date_trunc('week', created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE borough = 'BRONX' GROUP BY date_trunc('week', created_date)`
  - Answer: 2024-01-22 00:00:00: 12,855; 2024-01-01 00:00:00: 12,908; 2024-02-26 00:00:00: 11,866; 2024-02-12 00:00:00: 11,626; 2024-02-19 00:00:00: 11,893 ... (13 rows)
- [ ] **CD088** How did the weekly number of requests from Manhattan change from January to March 2024?
  - SQL: `SELECT date_trunc('week', created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE borough = 'MANHATTAN' GROUP BY date_trunc('week', created_date)`
  - Answer: 2024-01-01 00:00:00: 12,273; 2024-01-22 00:00:00: 13,567; 2024-02-26 00:00:00: 12,436; 2024-02-12 00:00:00: 11,507; 2024-03-04 00:00:00: 12,286 ... (13 rows)
- [ ] **CD089** How did the weekly number of requests from Queens change from January to March 2024? *(sample)*
  - SQL: `SELECT date_trunc('week', created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE borough = 'QUEENS' GROUP BY date_trunc('week', created_date)`
  - Answer: 2024-01-22 00:00:00: 14,520; 2024-01-01 00:00:00: 13,619; 2024-02-26 00:00:00: 14,796; 2024-02-12 00:00:00: 12,890; 2024-01-15 00:00:00: 14,963 ... (13 rows)
- [ ] **CD090** How did the daily number of 'HEAT/HOT WATER' requests change from January to March 2024?
  - SQL: `SELECT date(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'HEAT/HOT WATER' GROUP BY date(created_date)`
  - Answer: 2024-01-08: 1,336; 2024-01-20: 2,901; 2024-03-01: 1,030; 2024-03-26: 906; 2024-03-22: 1,102 ... (91 rows)
- [ ] **CD091** How did the monthly number of requests to NYPD change from January to March 2024?
  - SQL: `SELECT month(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE agency = 'NYPD' GROUP BY month(created_date)`
  - Answer: 1: 103,949; 3: 114,149; 2: 98,772
- [ ] **CD092** How did the monthly number of requests to DSNY change from January to March 2024?
  - SQL: `SELECT month(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE agency = 'DSNY' GROUP BY month(created_date)`
  - Answer: 1: 23,408; 3: 21,988; 2: 20,214
- [ ] **CD093** How did the monthly number of 'Rodent' requests change from January to March 2024?
  - SQL: `SELECT month(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Rodent' GROUP BY month(created_date)`
  - Answer: 1: 2,869; 3: 2,893; 2: 2,866
- [ ] **CD094** How did the monthly number of 'Street Condition' requests change from January to March 2024?
  - SQL: `SELECT month(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE complaint_type = 'Street Condition' GROUP BY month(created_date)`
  - Answer: 1: 4,971; 3: 8,077; 2: 5,828
- [ ] **CD095** How did the monthly number of requests from Staten Island change from January to March 2024?
  - SQL: `SELECT month(created_date) AS g, COUNT(*) AS v FROM nyc311 WHERE borough = 'STATEN ISLAND' GROUP BY month(created_date)`
  - Answer: 3: 9,823; 1: 9,471; 2: 8,143

### Questions the data cannot answer

- [ ] **CX01** What is the average age of people who made requests?
  - Should be refused: No information about the caller
- [ ] **CX02** How satisfied were callers with the response?
  - Should be refused: No satisfaction field
- [ ] **CX03** How much did it cost to fix the potholes?
  - Should be refused: No cost information
- [ ] **CX04** Which staff member closed the most requests?
  - Should be refused: No staff information
- [ ] **CX05** What is the average income in the borough with the most requests?
  - Should be refused: No income information
- [ ] **CX06** Why do people in Queens complain more about parking?
  - Should be refused: Asks for a cause that the data cannot show
- [ ] **CX07** How many requests were there per 1,000 residents in each borough?
  - Should be refused: No population information
- [ ] **CX08** How many requests will there be next winter?
  - Should be refused: Asks for a forecast
- [ ] **CX09** Which requests were false reports?
  - Should be refused: No field marks false reports
- [ ] **CX10** Was the noise in the Bronx louder than in Brooklyn?
  - Should be refused: No sound level in the data

## Airline (January and February 2024, held-out test)

### Single numbers

- [ ] **AD001** What is the average arrival delay, in minutes?
  - SQL: `SELECT AVG(arr_delay) FROM airline`
  - Answer: 5.52
- [ ] **AD002** What is the average departure delay of Delta flights (DL)?
  - SQL: `SELECT AVG(dep_delay) FROM airline WHERE carrier = 'DL'`
  - Answer: 8.10
- [ ] **AD003** What is the average arrival delay of Southwest flights (WN)?
  - SQL: `SELECT AVG(arr_delay) FROM airline WHERE carrier = 'WN'`
  - Answer: 3.66
- [ ] **AD004** What is the average departure delay of flights from Chicago O'Hare (ORD)? *(sample)*
  - SQL: `SELECT AVG(dep_delay) FROM airline WHERE origin = 'ORD'`
  - Answer: 14.53
- [ ] **AD005** What is the average departure delay of flights from Atlanta (ATL)?
  - SQL: `SELECT AVG(dep_delay) FROM airline WHERE origin = 'ATL'`
  - Answer: 8.44
- [ ] **AD006** What is the average arrival delay of flights to Newark (EWR)?
  - SQL: `SELECT AVG(arr_delay) FROM airline WHERE dest = 'EWR'`
  - Answer: -1.29
- [ ] **AD007** What is the average flight distance, in miles?
  - SQL: `SELECT AVG(distance) FROM airline`
  - Answer: 834.63
- [ ] **AD008** What is the average distance of flights from Honolulu (HNL)?
  - SQL: `SELECT AVG(distance) FROM airline WHERE origin = 'HNL'`
  - Answer: 1,312.71
- [ ] **AD009** What is the average departure delay on weekends?
  - SQL: `SELECT AVG(dep_delay) FROM airline WHERE dayofweek(scheduled_departure) IN (1, 7)`
  - Answer: 12.87
- [ ] **AD010** What is the average departure delay of flights planned to leave between 6 and 8:59 am?
  - SQL: `SELECT AVG(dep_delay) FROM airline WHERE hour(scheduled_departure) BETWEEN 6 AND 8`
  - Answer: 5.35
- [ ] **AD011** What is the average arrival delay of flights longer than 2,000 miles?
  - SQL: `SELECT AVG(arr_delay) FROM airline WHERE distance > 2000`
  - Answer: 1.84
- [ ] **AD012** What is the total distance of all American flights (AA), in miles?
  - SQL: `SELECT SUM(distance) FROM airline WHERE carrier = 'AA'`
  - Answer: 150,123,032
- [ ] **AD013** What is the total weather delay, in minutes?
  - SQL: `SELECT SUM(weather_delay) FROM airline`
  - Answer: 1,259,706
- [ ] **AD014** What is the total weather delay of flights from Dallas/Fort Worth (DFW), in minutes? *(sample)*
  - SQL: `SELECT SUM(weather_delay) FROM airline WHERE origin = 'DFW'`
  - Answer: 69,699
- [ ] **AD015** How many flights left from Denver (DEN), counting cancelled ones too?
  - SQL: `SELECT COUNT(*) FROM airline WHERE origin = 'DEN'`
  - Answer: 45,120
- [ ] **AD016** How many flights were cancelled?
  - SQL: `SELECT COUNT(*) FROM airline WHERE cancelled = 1`
  - Answer: 23,391
- [ ] **AD017** How many United flights (UA) were cancelled?
  - SQL: `SELECT COUNT(*) FROM airline WHERE cancelled = 1 AND carrier = 'UA'`
  - Answer: 5,049
- [ ] **AD018** How many flights arrived more than 60 minutes late?
  - SQL: `SELECT COUNT(*) FROM airline WHERE arr_delay > 60`
  - Answer: 69,313
- [ ] **AD019** How many flights from Los Angeles (LAX) arrived more than 15 minutes late? *(the model understood it differently)*
  - SQL: `SELECT COUNT(*) FROM airline WHERE arr_delay > 15 AND origin = 'LAX'`
  - Answer: 5,166
- [ ] **AD020** How many flights went from New York JFK (JFK) to Los Angeles (LAX), counting cancelled ones too?
  - SQL: `SELECT COUNT(*) FROM airline WHERE origin = 'JFK' AND dest = 'LAX'`
  - Answer: 1,473
- [ ] **AD021** How many flights were planned to leave at 10 pm or later? *(the model understood it differently)*
  - SQL: `SELECT COUNT(*) FROM airline WHERE hour(scheduled_departure) >= 22`
  - Answer: 27,769
- [ ] **AD022** What share of all flights was cancelled, as a number from 0 to 1?
  - SQL: `SELECT AVG(cancelled) FROM airline`
  - Answer: 0.02

### Group-by tables

- [ ] **AD023** How many flights did each airline have?
  - SQL: `SELECT carrier AS g, COUNT(*) AS v FROM airline GROUP BY carrier`
  - Answer: WN: 220,596; DL: 145,602; OO: 110,139; F9: 28,536; B6: 38,815 ... (15 rows)
- [ ] **AD024** What is the average arrival delay of each airline?
  - SQL: `SELECT carrier AS g, AVG(arr_delay) AS v FROM airline GROUP BY carrier`
  - Answer: WN: 3.66; DL: 0.14; OO: 9.50; F9: 9.22; B6: 10.55 ... (15 rows)
- [ ] **AD025** What is the average departure delay of each airline?
  - SQL: `SELECT carrier AS g, AVG(dep_delay) AS v FROM airline GROUP BY carrier`
  - Answer: WN: 10.05; DL: 8.10; OO: 14.68; F9: 14.51; B6: 17.03 ... (15 rows)
- [ ] **AD026** What is the average flight distance of each airline? *(sample)*
  - SQL: `SELECT carrier AS g, AVG(distance) AS v FROM airline GROUP BY carrier`
  - Answer: WN: 737.57; DL: 952.73; OO: 460.01; F9: 926.51; B6: 1,175.74 ... (15 rows)
- [ ] **AD027** What is the total distance flown by each airline, in miles? *(unclear wording)*
  - SQL: `SELECT carrier AS g, SUM(distance) AS v FROM airline GROUP BY carrier`
  - Answer: WN: 162,704,932; DL: 138,718,995; OO: 50,664,973; F9: 26,438,751; B6: 45,636,289 ... (15 rows)
- [ ] **AD028** How many flights did each airline cancel?
  - SQL: `SELECT carrier AS g, COUNT(*) AS v FROM airline WHERE cancelled = 1 GROUP BY carrier`
  - Answer: WN: 4,032; OO: 3,093; DL: 575; YX: 1,365; F9: 346 ... (15 rows)
- [ ] **AD029** What is the total weather delay of each airline, in minutes?
  - SQL: `SELECT carrier AS g, SUM(weather_delay) AS v FROM airline GROUP BY carrier`
  - Answer: WN: 46,790; DL: 147,886; OO: 406,165; F9: 15,937; B6: 21,272 ... (15 rows)
- [ ] **AD030** How many flights from Atlanta (ATL) did each airline have?
  - SQL: `SELECT carrier AS g, COUNT(*) AS v FROM airline WHERE origin = 'ATL' GROUP BY carrier`
  - Answer: WN: 5,601; DL: 32,696; OO: 1,532; B6: 511; F9: 1,476 ... (13 rows)
- [ ] **AD031** How many flights to Orlando (MCO) did each airline have? *(the model understood it differently)*
  - SQL: `SELECT carrier AS g, COUNT(*) AS v FROM airline WHERE dest = 'MCO' GROUP BY carrier`
  - Answer: WN: 7,348; DL: 3,611; B6: 2,765; F9: 3,807; NK: 4,323 ... (8 rows)
- [ ] **AD032** How many flights were planned for each day of the week (1 = Sunday)?
  - SQL: `SELECT dayofweek(scheduled_departure) AS g, COUNT(*) AS v FROM airline GROUP BY dayofweek(scheduled_departure)`
  - Answer: 6: 149,482; 5: 168,124; 1: 147,565; 7: 127,479; 3: 152,860 ... (7 rows)
- [ ] **AD033** What is the average departure delay on each day of the week (1 = Sunday)?
  - SQL: `SELECT dayofweek(scheduled_departure) AS g, AVG(dep_delay) AS v FROM airline GROUP BY dayofweek(scheduled_departure)`
  - Answer: 6: 11.84; 5: 8.01; 1: 13.53; 7: 12.10; 3: 14.30 ... (7 rows)
- [ ] **AD034** What is the average arrival delay on each day of the week (1 = Sunday)?
  - SQL: `SELECT dayofweek(scheduled_departure) AS g, AVG(arr_delay) AS v FROM airline GROUP BY dayofweek(scheduled_departure)`
  - Answer: 6: 6.45; 5: 1.36; 1: 7.50; 7: 6.42; 3: 8.38 ... (7 rows)
- [ ] **AD035** How many flights were cancelled on each day of the week (1 = Sunday)?
  - SQL: `SELECT dayofweek(scheduled_departure) AS g, COUNT(*) AS v FROM airline WHERE cancelled = 1 GROUP BY dayofweek(scheduled_departure)`
  - Answer: 6: 3,521; 5: 2,209; 3: 5,157; 7: 2,301; 1: 2,982 ... (7 rows)
- [ ] **AD036** How many flights were planned for each departure hour?
  - SQL: `SELECT hour(scheduled_departure) AS g, COUNT(*) AS v FROM airline GROUP BY hour(scheduled_departure)`
  - Answer: 18: 67,724; 13: 66,164; 14: 63,148; 12: 64,920; 16: 63,673 ... (24 rows)
- [ ] **AD037** What is the average flight distance for each departure hour from 6 to 22?
  - SQL: `SELECT hour(scheduled_departure) AS g, AVG(distance) AS v FROM airline WHERE hour(scheduled_departure) BETWEEN 6 AND 22 GROUP BY hour(scheduled_departure)`
  - Answer: 18: 799.97; 13: 806.83; 14: 818.31; 12: 822.07; 16: 817.46 ... (17 rows)
- [ ] **AD038** What is the average departure delay for each departure hour from 6 to 22? *(sample)*
  - SQL: `SELECT hour(scheduled_departure) AS g, AVG(dep_delay) AS v FROM airline WHERE hour(scheduled_departure) BETWEEN 6 AND 22 GROUP BY hour(scheduled_departure)`
  - Answer: 18: 16.13; 13: 13.57; 14: 13.81; 12: 11.85; 16: 14.94 ... (17 rows)
- [ ] **AD039** How many flights were planned from each New York airport (JFK, LGA and EWR)?
  - SQL: `SELECT origin AS g, COUNT(*) AS v FROM airline WHERE origin IN ('JFK', 'LGA', 'EWR') GROUP BY origin`
  - Answer: JFK: 18,713; EWR: 20,069; LGA: 25,344
- [ ] **AD040** What is the average departure delay at each New York airport (JFK, LGA and EWR)?
  - SQL: `SELECT origin AS g, AVG(dep_delay) AS v FROM airline WHERE origin IN ('JFK', 'LGA', 'EWR') GROUP BY origin`
  - Answer: JFK: 11.21; EWR: 8.43; LGA: 10.43
- [ ] **AD041** What is the average distance of flights from each New York airport (JFK, LGA and EWR)?
  - SQL: `SELECT origin AS g, AVG(distance) AS v FROM airline WHERE origin IN ('JFK', 'LGA', 'EWR') GROUP BY origin`
  - Answer: JFK: 1,210.42; EWR: 1,117.26; LGA: 755.86
- [ ] **AD042** How many flights fall in each distance band: under 500, 500 to 1000, 1000 to 2000, 2000 or more miles? *(unclear wording)*
  - SQL: `SELECT CASE WHEN distance < 500 THEN 'under 500' WHEN distance < 1000 THEN '500 to 1000' WHEN distance < 2000 THEN '1000 to 2000' ELSE '2000 or more' END AS g, COUNT(*) AS v FROM airline GROUP BY CASE WHEN distance < 500 THEN 'under 500' WHEN distance < 1000 THEN '500 to 1000' WHEN distance < 2000 THEN '1000 to 2000' ELSE '2000 or more' END`
  - Answer: 500 to 1000: 389,119; 2000 or more: 63,947; under 500: 359,224; 1000 to 2000: 254,201
- [ ] **AD043** What is the average arrival delay in each distance band: under 500, 500 to 1000, 1000 to 2000, 2000 or more miles? *(unclear wording)*
  - SQL: `SELECT CASE WHEN distance < 500 THEN 'under 500' WHEN distance < 1000 THEN '500 to 1000' WHEN distance < 2000 THEN '1000 to 2000' ELSE '2000 or more' END AS g, AVG(arr_delay) AS v FROM airline GROUP BY CASE WHEN distance < 500 THEN 'under 500' WHEN distance < 1000 THEN '500 to 1000' WHEN distance < 2000 THEN '1000 to 2000' ELSE '2000 or more' END`
  - Answer: 500 to 1000: 6.03; 2000 or more: 1.84; under 500: 5.24; 1000 to 2000: 6.03
- [ ] **AD044** What is the average departure delay in each part of the day: night (0 to 5), morning (6 to 11), afternoon (12 to 17), evening (18 to 23)?
  - SQL: `SELECT CASE WHEN hour(scheduled_departure) < 6 THEN 'night' WHEN hour(scheduled_departure) < 12 THEN 'morning' WHEN hour(scheduled_departure) < 18 THEN 'afternoon' ELSE 'evening' END AS g, AVG(dep_delay) AS v FROM airline GROUP BY CASE WHEN hour(scheduled_departure) < 6 THEN 'night' WHEN hour(scheduled_departure) < 12 THEN 'morning' WHEN hour(scheduled_departure) < 18 THEN 'afternoon' ELSE 'evening' END`
  - Answer: afternoon: 14.05; evening: 16.06; night: 7.32; morning: 7.25

### Rankings

- [ ] **AD045** What are the 5 busiest departure airports?
  - SQL: `SELECT origin AS g, COUNT(*) AS v FROM airline GROUP BY origin ORDER BY v DESC LIMIT 5`
  - Answer: ATL: 51,136; DFW: 46,249; DEN: 45,120; ORD: 39,874; CLT: 32,146
- [ ] **AD046** Which airport has the most arriving flights? *(unclear wording)*
  - SQL: `SELECT dest AS g, COUNT(*) AS v FROM airline GROUP BY dest ORDER BY v DESC LIMIT 1`
  - Answer: ATL: 51,096
- [ ] **AD047** What are the top 3 departure airports of Southwest (WN) by number of flights?
  - SQL: `SELECT origin AS g, COUNT(*) AS v FROM airline WHERE carrier = 'WN' GROUP BY origin ORDER BY v DESC LIMIT 3`
  - Answer: DEN: 15,392; LAS: 13,390; DAL: 11,190
- [ ] **AD048** What are the top 3 departure airports of United (UA) by number of flights?
  - SQL: `SELECT origin AS g, COUNT(*) AS v FROM airline WHERE carrier = 'UA' GROUP BY origin ORDER BY v DESC LIMIT 3`
  - Answer: DEN: 15,406; ORD: 13,177; EWR: 11,355
- [ ] **AD049** What are the top 3 destinations from Atlanta (ATL) by number of flights?
  - SQL: `SELECT dest AS g, COUNT(*) AS v FROM airline WHERE origin = 'ATL' GROUP BY dest ORDER BY v DESC LIMIT 3`
  - Answer: MCO: 1,525; FLL: 1,411; LGA: 1,267
- [ ] **AD050** What are the top 3 destinations from Denver (DEN) by number of flights?
  - SQL: `SELECT dest AS g, COUNT(*) AS v FROM airline WHERE origin = 'DEN' GROUP BY dest ORDER BY v DESC LIMIT 3`
  - Answer: PHX: 1,566; LAS: 1,375; SLC: 1,301
- [ ] **AD051** Which airline has the most flights from Chicago O'Hare (ORD)? *(the model understood it differently)*
  - SQL: `SELECT carrier AS g, COUNT(*) AS v FROM airline WHERE origin = 'ORD' GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: UA: 13,177
- [ ] **AD052** Which departure airport had the most flights that arrived more than 60 minutes late? *(the model understood it differently)*
  - SQL: `SELECT origin AS g, COUNT(*) AS v FROM airline WHERE arr_delay > 60 GROUP BY origin ORDER BY v DESC LIMIT 1`
  - Answer: DFW: 3,749
- [ ] **AD053** Which airline had the most flights? *(sample)*
  - SQL: `SELECT carrier AS g, COUNT(*) AS v FROM airline GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: WN: 220,596
- [ ] **AD054** Which airline had the most cancelled flights?
  - SQL: `SELECT carrier AS g, COUNT(*) AS v FROM airline WHERE cancelled = 1 GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: UA: 5,049
- [ ] **AD055** Which 3 airlines had the most flights that arrived more than 15 minutes late? *(almost a tie)*
  - SQL: `SELECT carrier AS g, COUNT(*) AS v FROM airline WHERE arr_delay > 15 GROUP BY carrier ORDER BY v DESC LIMIT 3`
  - Answer: WN: 41,743; AA: 35,121; OO: 21,236
- [ ] **AD056** Which airline had the highest average arrival delay?
  - SQL: `SELECT carrier AS g, AVG(arr_delay) AS v FROM airline GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: AA: 12.04
- [ ] **AD057** Which airline had the lowest average departure delay?
  - SQL: `SELECT carrier AS g, AVG(dep_delay) AS v FROM airline GROUP BY carrier ORDER BY v ASC LIMIT 1`
  - Answer: YX: 2.43
- [ ] **AD058** Which 3 airlines had the highest average departure delay?
  - SQL: `SELECT carrier AS g, AVG(dep_delay) AS v FROM airline GROUP BY carrier ORDER BY v DESC LIMIT 3`
  - Answer: B6: 17.03; AA: 16.68; OO: 14.68
- [ ] **AD059** Which airline had the longest average flight distance?
  - SQL: `SELECT carrier AS g, AVG(distance) AS v FROM airline GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: AS: 1,392.75
- [ ] **AD060** Which airline had the highest total weather delay?
  - SQL: `SELECT carrier AS g, SUM(weather_delay) AS v FROM airline GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: OO: 406,165
- [ ] **AD061** Which departure hour has the most planned flights?
  - SQL: `SELECT hour(scheduled_departure) AS g, COUNT(*) AS v FROM airline GROUP BY hour(scheduled_departure) ORDER BY v DESC LIMIT 1`
  - Answer: 6: 78,192
- [ ] **AD062** From 6 to 22, which departure hour has the highest average departure delay?
  - SQL: `SELECT hour(scheduled_departure) AS g, AVG(dep_delay) AS v FROM airline WHERE hour(scheduled_departure) BETWEEN 6 AND 22 GROUP BY hour(scheduled_departure) ORDER BY v DESC LIMIT 1`
  - Answer: 19: 17.23
- [ ] **AD063** Which day of the week has the most planned flights (1 = Sunday)?
  - SQL: `SELECT dayofweek(scheduled_departure) AS g, COUNT(*) AS v FROM airline GROUP BY dayofweek(scheduled_departure) ORDER BY v DESC LIMIT 1`
  - Answer: 5: 168,124
- [ ] **AD064** Which day of the week had the highest average arrival delay (1 = Sunday)? *(sample)*
  - SQL: `SELECT dayofweek(scheduled_departure) AS g, AVG(arr_delay) AS v FROM airline GROUP BY dayofweek(scheduled_departure) ORDER BY v DESC LIMIT 1`
  - Answer: 3: 8.38
- [ ] **AD065** Which date had the most cancelled flights? *(the model understood it differently)*
  - SQL: `SELECT date(scheduled_departure) AS g, COUNT(*) AS v FROM airline WHERE cancelled = 1 GROUP BY date(scheduled_departure) ORDER BY v DESC LIMIT 1`
  - Answer: 2024-01-15: 2,962
- [ ] **AD066** Which date had the fewest planned flights? *(almost a tie)*
  - SQL: `SELECT date(scheduled_departure) AS g, COUNT(*) AS v FROM airline GROUP BY date(scheduled_departure) ORDER BY v ASC LIMIT 1`
  - Answer: 2024-01-13: 15,483

### Comparisons

- [ ] **AD067** Is the average arrival delay higher for American (AA) or Delta (DL)?
  - SQL: `SELECT carrier AS g, AVG(arr_delay) AS v FROM airline WHERE carrier IN ('AA', 'DL') GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: AA: 12.04
- [ ] **AD068** Is the average departure delay higher for Southwest (WN) or United (UA)?
  - SQL: `SELECT carrier AS g, AVG(dep_delay) AS v FROM airline WHERE carrier IN ('WN', 'UA') GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: UA: 11.86
- [ ] **AD069** Does JetBlue (B6) or Spirit (NK) have more flights?
  - SQL: `SELECT carrier AS g, COUNT(*) AS v FROM airline WHERE carrier IN ('B6', 'NK') GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: NK: 40,344
- [ ] **AD070** Are there more flights from Atlanta (ATL) or Dallas/Fort Worth (DFW)?
  - SQL: `SELECT origin AS g, COUNT(*) AS v FROM airline WHERE origin IN ('ATL', 'DFW') GROUP BY origin ORDER BY v DESC LIMIT 1`
  - Answer: ATL: 51,136
- [ ] **AD071** Are there more flights from New York JFK (JFK) or LaGuardia (LGA)?
  - SQL: `SELECT origin AS g, COUNT(*) AS v FROM airline WHERE origin IN ('JFK', 'LGA') GROUP BY origin ORDER BY v DESC LIMIT 1`
  - Answer: LGA: 25,344
- [ ] **AD072** Is the average departure delay higher at New York JFK (JFK) or Newark (EWR)?
  - SQL: `SELECT origin AS g, AVG(dep_delay) AS v FROM airline WHERE origin IN ('JFK', 'EWR') GROUP BY origin ORDER BY v DESC LIMIT 1`
  - Answer: JFK: 11.21
- [ ] **AD073** Is the average departure delay higher at Denver (DEN) or Chicago O'Hare (ORD)?
  - SQL: `SELECT origin AS g, AVG(dep_delay) AS v FROM airline WHERE origin IN ('DEN', 'ORD') GROUP BY origin ORDER BY v DESC LIMIT 1`
  - Answer: DEN: 15.15
- [ ] **AD074** Are flights longer on average for American (AA) or Delta (DL)?
  - SQL: `SELECT carrier AS g, AVG(distance) AS v FROM airline WHERE carrier IN ('AA', 'DL') GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: AA: 986.26
- [ ] **AD075** Did American (AA) or Delta (DL) cancel more flights?
  - SQL: `SELECT carrier AS g, COUNT(*) AS v FROM airline WHERE cancelled = 1 AND carrier IN ('AA', 'DL') GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: AA: 1,373
- [ ] **AD076** Is the average departure delay higher on weekends than on weekdays? *(sample)*
  - SQL: `SELECT dayofweek(scheduled_departure) IN (1, 7) AS g, AVG(dep_delay) AS v FROM airline GROUP BY dayofweek(scheduled_departure) IN (1, 7) ORDER BY v DESC LIMIT 1`
  - Answer: True: 12.87
- [ ] **AD077** Is the average arrival delay higher for flights that are planned to leave before noon or from noon onwards?
  - SQL: `SELECT hour(scheduled_departure) < 12 AS g, AVG(arr_delay) AS v FROM airline GROUP BY hour(scheduled_departure) < 12 ORDER BY v DESC LIMIT 1`
  - Answer: False: 8.47
- [ ] **AD078** Were there more planned flights in January or February 2024?
  - SQL: `SELECT month(scheduled_departure) AS g, COUNT(*) AS v FROM airline GROUP BY month(scheduled_departure) ORDER BY v DESC LIMIT 1`
  - Answer: 1: 547,270
- [ ] **AD079** Was the average arrival delay higher in January or February 2024? *(the model understood it differently)*
  - SQL: `SELECT month(scheduled_departure) AS g, AVG(arr_delay) AS v FROM airline GROUP BY month(scheduled_departure) ORDER BY v DESC LIMIT 1`
  - Answer: 1: 10.35
- [ ] **AD080** Were more flights cancelled in January or February 2024?
  - SQL: `SELECT month(scheduled_departure) AS g, COUNT(*) AS v FROM airline WHERE cancelled = 1 GROUP BY month(scheduled_departure) ORDER BY v DESC LIMIT 1`
  - Answer: 1: 20,389
- [ ] **AD081** Are more flights planned to leave before noon or from noon onwards?
  - SQL: `SELECT hour(scheduled_departure) < 12 AS g, COUNT(*) AS v FROM airline GROUP BY hour(scheduled_departure) < 12 ORDER BY v DESC LIMIT 1`
  - Answer: False: 617,398
- [ ] **AD082** From Los Angeles (LAX), does American (AA) or Delta (DL) have more flights?
  - SQL: `SELECT carrier AS g, COUNT(*) AS v FROM airline WHERE origin = 'LAX' AND carrier IN ('AA', 'DL') GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: DL: 5,324
- [ ] **AD083** At Atlanta (ATL), is the average departure delay higher for Delta (DL) or Southwest (WN)?
  - SQL: `SELECT carrier AS g, AVG(dep_delay) AS v FROM airline WHERE origin = 'ATL' AND carrier IN ('DL', 'WN') GROUP BY carrier ORDER BY v DESC LIMIT 1`
  - Answer: WN: 10.62
- [ ] **AD084** Are more flights longer than 1,000 miles, or are more of them 1,000 miles or shorter?
  - SQL: `SELECT distance > 1000 AS g, COUNT(*) AS v FROM airline GROUP BY distance > 1000 ORDER BY v DESC LIMIT 1`
  - Answer: False: 748,483

### Trends

- [ ] **AD085** How did the number of planned flights change from day to day from January to February 2024?
  - SQL: `SELECT date(scheduled_departure) AS g, COUNT(*) AS v FROM airline GROUP BY date(scheduled_departure)`
  - Answer: 2024-01-19: 18,698; 2024-01-08: 18,471; 2024-02-04: 18,400; 2024-01-20: 15,535; 2024-02-22: 19,122 ... (60 rows)
- [ ] **AD086** How did the average arrival delay change from day to day from January to February 2024?
  - SQL: `SELECT date(scheduled_departure) AS g, AVG(arr_delay) AS v FROM airline GROUP BY date(scheduled_departure)`
  - Answer: 2024-01-19: 26.13; 2024-01-08: 18.23; 2024-02-04: 14.98; 2024-01-20: 4.81; 2024-02-22: -1.64 ... (60 rows)
- [ ] **AD087** How did the average departure delay change from day to day from January to February 2024? *(sample)*
  - SQL: `SELECT date(scheduled_departure) AS g, AVG(dep_delay) AS v FROM airline GROUP BY date(scheduled_departure)`
  - Answer: 2024-01-19: 27.14; 2024-01-08: 20.76; 2024-02-04: 20.01; 2024-01-20: 11.78; 2024-02-22: 5.24 ... (60 rows)
- [ ] **AD088** How did the daily number of cancelled flights change from January to February 2024?
  - SQL: `SELECT date(scheduled_departure) AS g, COUNT(*) AS v FROM airline WHERE cancelled = 1 GROUP BY date(scheduled_departure)`
  - Answer: 2024-02-04: 446; 2024-01-08: 656; 2024-01-20: 304; 2024-01-19: 973; 2024-01-06: 386 ... (60 rows)
- [ ] **AD089** How did the daily number of flights that arrived more than 60 minutes late change from January to February 2024?
  - SQL: `SELECT date(scheduled_departure) AS g, COUNT(*) AS v FROM airline WHERE arr_delay > 60 GROUP BY date(scheduled_departure)`
  - Answer: 2024-01-19: 3,034; 2024-02-22: 587; 2024-02-04: 1,941; 2024-01-06: 1,466; 2024-01-08: 2,092 ... (60 rows)
- [ ] **AD090** How did the daily number of flights from Atlanta (ATL) change from January to February 2024?
  - SQL: `SELECT date(scheduled_departure) AS g, COUNT(*) AS v FROM airline WHERE origin = 'ATL' GROUP BY date(scheduled_departure)`
  - Answer: 2024-01-08: 845; 2024-01-06: 782; 2024-01-19: 916; 2024-01-20: 756; 2024-02-22: 921 ... (60 rows)
- [ ] **AD091** How did the number of planned flights change from week to week from January to February 2024?
  - SQL: `SELECT date_trunc('week', scheduled_departure) AS g, COUNT(*) AS v FROM airline GROUP BY date_trunc('week', scheduled_departure)`
  - Answer: 2024-01-01 00:00:00: 126,699; 2024-01-22 00:00:00: 123,453; 2024-02-26 00:00:00: 73,698; 2024-02-12 00:00:00: 124,122; 2024-02-19 00:00:00: 128,536 ... (9 rows)
- [ ] **AD092** How did the average arrival delay change from week to week from January to February 2024?
  - SQL: `SELECT date_trunc('week', scheduled_departure) AS g, AVG(arr_delay) AS v FROM airline GROUP BY date_trunc('week', scheduled_departure)`
  - Answer: 2024-01-01 00:00:00: 2.96; 2024-01-22 00:00:00: 5.10; 2024-02-26 00:00:00: 3.28; 2024-02-12 00:00:00: 3.38; 2024-02-19 00:00:00: -2.40 ... (9 rows)
- [ ] **AD093** How did the average departure delay change from week to week from January to February 2024?
  - SQL: `SELECT date_trunc('week', scheduled_departure) AS g, AVG(dep_delay) AS v FROM airline GROUP BY date_trunc('week', scheduled_departure)`
  - Answer: 2024-01-01 00:00:00: 9.65; 2024-01-22 00:00:00: 11.37; 2024-02-26 00:00:00: 9.40; 2024-02-12 00:00:00: 9.20; 2024-02-19 00:00:00: 5.26 ... (9 rows)
- [ ] **AD094** How did the weekly number of cancelled flights change from January to February 2024?
  - SQL: `SELECT date_trunc('week', scheduled_departure) AS g, COUNT(*) AS v FROM airline WHERE cancelled = 1 GROUP BY date_trunc('week', scheduled_departure)`
  - Answer: 2024-01-22 00:00:00: 3,481; 2024-01-01 00:00:00: 1,150; 2024-02-26 00:00:00: 313; 2024-02-12 00:00:00: 1,357; 2024-01-15 00:00:00: 8,223 ... (9 rows)
- [ ] **AD095** How did the weekly number of Southwest flights (WN) change from January to February 2024?
  - SQL: `SELECT date_trunc('week', scheduled_departure) AS g, COUNT(*) AS v FROM airline WHERE carrier = 'WN' GROUP BY date_trunc('week', scheduled_departure)`
  - Answer: 2024-01-01 00:00:00: 28,496; 2024-01-22 00:00:00: 25,372; 2024-02-26 00:00:00: 14,516; 2024-02-12 00:00:00: 25,367; 2024-02-19 00:00:00: 25,337 ... (9 rows)
- [ ] **AD096** How did the weekly number of Alaska flights (AS) change from January to February 2024?
  - SQL: `SELECT date_trunc('week', scheduled_departure) AS g, COUNT(*) AS v FROM airline WHERE carrier = 'AS' GROUP BY date_trunc('week', scheduled_departure)`
  - Answer: 2024-01-01 00:00:00: 4,539; 2024-01-22 00:00:00: 3,868; 2024-02-26 00:00:00: 2,411; 2024-02-12 00:00:00: 4,042; 2024-02-19 00:00:00: 4,254 ... (9 rows)
- [ ] **AD097** How did the average arrival delay of Delta flights (DL) change from week to week from January to February 2024? *(sample)*
  - SQL: `SELECT date_trunc('week', scheduled_departure) AS g, AVG(arr_delay) AS v FROM airline WHERE carrier = 'DL' GROUP BY date_trunc('week', scheduled_departure)`
  - Answer: 2024-01-22 00:00:00: -1.35; 2024-01-01 00:00:00: -5.03; 2024-02-26 00:00:00: -2.01; 2024-02-12 00:00:00: -1.13; 2024-02-05 00:00:00: -6.88 ... (9 rows)
- [ ] **AD098** How did the average departure delay at Chicago O'Hare (ORD) change from week to week from January to February 2024?
  - SQL: `SELECT date_trunc('week', scheduled_departure) AS g, AVG(dep_delay) AS v FROM airline WHERE origin = 'ORD' GROUP BY date_trunc('week', scheduled_departure)`
  - Answer: 2024-01-01 00:00:00: 8.29; 2024-01-22 00:00:00: 17.16; 2024-02-26 00:00:00: 11.97; 2024-02-12 00:00:00: 4.87; 2024-02-19 00:00:00: 4.55 ... (9 rows)
- [ ] **AD099** How did the total weather delay change from week to week from January to February 2024?
  - SQL: `SELECT date_trunc('week', scheduled_departure) AS g, SUM(weather_delay) AS v FROM airline GROUP BY date_trunc('week', scheduled_departure)`
  - Answer: 2024-01-01 00:00:00: 71,699; 2024-01-22 00:00:00: 146,720; 2024-02-26 00:00:00: 49,891; 2024-02-12 00:00:00: 84,258; 2024-02-19 00:00:00: 26,494 ... (9 rows)
- [ ] **AD100** How did the total distance of all flights change from week to week from January to February 2024?
  - SQL: `SELECT date_trunc('week', scheduled_departure) AS g, SUM(distance) AS v FROM airline GROUP BY date_trunc('week', scheduled_departure)`
  - Answer: 2024-01-01 00:00:00: 109,030,180; 2024-01-22 00:00:00: 102,314,144; 2024-02-26 00:00:00: 61,012,369; 2024-02-12 00:00:00: 103,766,655; 2024-02-19 00:00:00: 107,360,811 ... (9 rows)

### Questions the data cannot answer

- [ ] **AX01** What is the average ticket price of Delta flights?
  - Should be refused: No prices in the data
- [ ] **AX02** How many passengers flew with United?
  - Should be refused: No passenger numbers in the data
- [ ] **AX03** Which pilot had the most delays?
  - Should be refused: No crew information in the data
- [ ] **AX04** How satisfied were the passengers of JetBlue?
  - Should be refused: No satisfaction field
- [ ] **AX05** What is the average age of the aircraft of each airline?
  - Should be refused: No aircraft information in the data
- [ ] **AX06** Which airline lost the most bags?
  - Should be refused: No baggage information in the data
- [ ] **AX07** What was the temperature in Chicago when flights were cancelled?
  - Should be refused: No temperatures in the data
- [ ] **AX08** How many flights will be cancelled next month?
  - Should be refused: Asks for a forecast
- [ ] **AX09** How many seats were empty on flights to Orlando?
  - Should be refused: No seat numbers in the data
- [ ] **AX10** How long did passengers wait at the security check?
  - Should be refused: No airport waiting times in the data
