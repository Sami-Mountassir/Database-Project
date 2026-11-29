A project for area 3, "System-versioned tables: history for free" for the [MariaDB student database projects, 2026-09](https://mariadb.org/bachelor_hackathon_2026-09/).

# Wikipedia Time Machine

A Wikipedia-like "time machine" built on MariaDB system-versioned tables: choose an article and a moment, and see the article exactly as it was.

The project loads real Wikipedia revision histories into MariaDB, checks them revision by revision, measures how the temporal database grows and performs, and provides a small interface to browse the history.

- Quick start: section 12 (Setup).
- Results: sections 8 to 10 (three experiments) and the summary in section 14.
- Team notes: `README_PERSON1.md` (schema and temporal model) and `README_PERSON2.md` (data pipeline and real dataset).

## 1. Project Goal

The goal of this project is to investigate how a temporal database can be used to build a Wikipedia-like "time machine".

Instead of storing only the current state of an article, the database should preserve its historical versions so that the state of an article can be retrieved at a specific point in time.

The project focuses on using MariaDB system-versioned tables to maintain this historical information and evaluating whether this approach is suitable for storing and querying a large collection of article revisions.

The project therefore has two main aspects:

- **Correctness:** Can we accurately reconstruct an article as it existed at a particular point in time?
- **Scalability:** How does the database behave as the amount of historical data grows?

## 2. Why System-Versioned Tables?

A Wikipedia article can be modified many times during its lifetime.

If we only keep the latest version, historical information is lost:

```
Version 1
   ↓
UPDATE
   ↓
Version 2
   ↓
UPDATE
   ↓
Version 3

Only Version 3 remains
```

A system-versioned table instead preserves the different states:

```
Version 1 ────────┐
Version 2 ────────┤
Version 3 ────────┤──→ Temporal history
Version 4 ────────┘
```

This makes it possible to query the database according to a point in time. For example:

```sql
FOR SYSTEM_TIME AS OF ...
```

can be used to ask which version of an article was present at a particular moment.

## 3. Temporal Model

The central entity of the project is an article and its historical revisions.

The database keeps one row per article (its current state). MariaDB's system versioning keeps every earlier state of that row as history, so each revision becomes one version of the article's row.

The `article` table (full definition in `person1_temporal_schema.sql`):

```
article
├── article_id      primary key: identifies the article
├── revision_id     Wikipedia revision id of this version
├── title
├── content         full article text (wikitext)
├── author
├── revision_date   historical date of the revision, DATETIME(6)
├── row_start       start of validity of this version (system time)  ┐ managed by MariaDB:
└── row_end         end of validity of this version (system time)    ┘ PERIOD FOR SYSTEM_TIME
```

Conceptually:

```
                 ARTICLE
                    │
              has revisions
                    │
                    ▼
              ARTICLE VERSION
                    │
          ┌─────────┼─────────┐
          │         │         │
     article_id  row_start  content
```

In the first design we proposed identifying a version by `(article_id, ver_date)`. In the implementation the role of `ver_date` is played by `row_start`, the system time of the version, while `revision_date` is kept as ordinary data. `FOR SYSTEM_TIME AS OF T` returns the version with `row_start <= T < row_end`.

The table is partitioned by system time into a history partition and a current partition (`p_history`, `p_current`). Experiment 3 compares this with interval partitioning.

## 4. Historical Revision Dates

A major issue in this project is the difference between the historical revision date and the time at which the data is imported into MariaDB.

For example:

```
Historical data:

Article 42
Revision date: 2019-04-12

Import:

2026
```

If the historical revision is simply inserted into a system-versioned table during the 2026 import, MariaDB's temporal information may naturally correspond to the database operation rather than the historical revision.

That would not represent the historical timeline we are trying to reconstruct.

### Our approach

The import controls the temporal context. The stored procedure `apply_wikipedia_revision` receives the historical system time of each revision and sets the session clock (`@@timestamp`) to it just before the insert or update, so MariaDB records that historical moment in `row_start`:

```
Historical revision date
          │
          ▼
apply_wikipedia_revision(..., p_system_time)
    SET @@timestamp = UNIX_TIMESTAMP(p_system_time)
          │
          ▼
INSERT / UPDATE on the system-versioned table
          │
          ▼
row_start = the historical moment
```

Two details matter:

- Revisions are loaded in chronological order for each article. When two revisions share the same second, the loader adds one microsecond to the later one, so both versions exist.
- The conversion depends on the session time zone, so every project tool uses UTC.

Experiment 1 (section 8) validated this mechanism on test data, and Experiment 2 (section 9) validated it on real data.

## 5. Architecture

The overall architecture is:

```
              Wikipedia API
                    │   pipeline/download.py, pipeline/transform.py
                    ▼
        Cleaned revisions (JSON)
                    │   pipeline/load_real.py  (historical dates)
                    ▼
      apply_wikipedia_revision (procedure)
                    │
                    ▼
        MariaDB `article` table (system-versioned)
              ┌─────┴──────┐
              ▼            ▼
      Current article   Temporal history
                           │
                           ▼
                FOR SYSTEM_TIME AS OF
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
   pipeline/verify_load.py       ui/app.py (Streamlit)
   independent check             article at time T
```

The architecture separates the historical data source from the temporal database and allows the database to be evaluated independently through controlled experiments.

## 6. MariaDB Version

The project uses:

```
MariaDB: 13.0.2-MariaDB-ubu2604
```

The exact version is important because temporal-table behaviour and available system-versioning functionality depend on the database version. All experiments were run on this version (Docker image `mariadb:latest` at the time of the experiments).

One version-dependent detail: the end of validity of current rows is `2106-02-07`, not `2038-01-19`, because recent MariaDB versions have a larger TIMESTAMP range (see section 8).

## 7. Experimental Methodology

The project is not only an implementation exercise.

An important part of the work was experimentally determining whether our temporal model behaves as expected.

Each experiment follows a controlled process:

```
Question
   ↓
Experiment setup
   ↓
Database operation
   ↓
Observe temporal history
   ↓
Compare with expected result
   ↓
Record measurements
   ↓
Conclusion
```

The experiments (sections 8 to 10) are documented together with:

- the hypothesis or question being investigated
- the database state before the experiment
- the SQL operations performed
- the expected result
- the observed result
- measurements
- the conclusion

This allows the results to be reproduced and compared between experiments.

## 8. Experiment 1 — Temporal Correctness

### Research Question

Does our temporal model actually work?

The first experiment focuses on validating the fundamental temporal behaviour of the system.

The main chain being tested is:

```
Revision date
      ↓
System timestamp
      ↓
FOR SYSTEM_TIME AS OF
      ↓
Correct article version?
```

The experiment therefore verifies that a historical revision can be inserted with the intended temporal information and subsequently retrieved correctly using MariaDB's temporal querying functionality.

### Example

Suppose an article has a historical revision:

```
article_id = 42
revision date = 2020-05-17
```

We want to verify that a temporal query corresponding to that point in time returns the expected version of article 42.

Conceptually:

```
Historical revision
        │
        ▼
2020-05-17
        │
        ▼
MariaDB temporal history
        │
        ▼
FOR SYSTEM_TIME AS OF
        │
        ▼
Expected article version
```

### Measurements

Counts from the test database (`docs/experiment1_output.txt`):

| Item | Value |
|---|---|
| Articles | 2 |
| Revisions loaded | 7 |
| Stored versions (`FOR SYSTEM_TIME ALL`) | 7 |
| Current rows | 2 |

### Result

**Goal.** Show that `FOR SYSTEM_TIME AS OF` returns the revision that was current at any chosen moment.

**Method.** 7 revisions of 2 test articles were loaded through `apply_wikipedia_revision`, including two revisions in the same second. They were then queried at 16 moments: before, on and between revisions, one microsecond around boundaries, and under a different session time zone.

**Result.** 16 of 16 cases returned the expected revision on MariaDB 13.0.2 (output in `docs/experiment1_output.txt`). The two revisions in the same second (1003 and 1004) were stored one microsecond apart and both were returned correctly. The current rows end at `2106-02-07` rather than `2038-01-19`, because recent MariaDB versions have a larger TIMESTAMP range.

**Conclusion.** The time model is correct to the microsecond when the session time zone is UTC, which every project tool sets.

## 9. Experiment 2 — Real Wikipedia History Import

### Research Question

Can we load real, multi-year Wikipedia revision histories so that every revision is stored exactly once, in the right order, with the right content, and can be retrieved at its own moment in time?

Experiment 1 validated the temporal model on a few hand-made revisions. This experiment checks the same promise on real data.

### Setup

```
Wikipedia API
     │   pipeline/download.py   (all revisions of selected articles, oldest first)
     ▼
raw JSON
     │   pipeline/transform.py  (keep id, title, timestamp, author, content; skip hidden revisions)
     ▼
cleaned JSON
     │   pipeline/load_real.py  (replay revisions in time order through apply_wikipedia_revision)
     ▼
MariaDB system-versioned table `article`
     │   pipeline/verify_load.py (independent check against the JSON)
     ▼
report: "checked N revisions, 0 problem(s)"
```

Two revisions of the same article can share the same second. The loader separates them by one microsecond each, so no revision is lost.

### Method

`verify_load.py` re-reads the cleaned JSON and, for every revision, asks the database:

- `FOR SYSTEM_TIME AS OF <revision time>` must return this revision (same revision id and same content hash).
- `FOR SYSTEM_TIME AS OF <one microsecond earlier>` must return the previous revision (or nothing for the first one).
- The number of stored versions of each article must equal the number of loaded revisions.

### Expected result

0 problems: the database holds exactly the revisions of the source file, in the right order.

### Observed result and measurements

All rows use the selected window 2024-01-01T00:00:00Z through 2026-10-22T00:00:00Z, inclusive UTC. Text MB means decimal UTF-8 content MB, excluding JSON metadata and database storage overhead.

| Article | Usable revisions | Stored versions, including current* | Text MB |
|---|---|---|---|
| Great Wall of China | 111 | 111 | 6.628311 |
| Photosynthesis | 129 | 129 | 14.518570 |
| Apollo 11 | 227 | 227 | 43.510335 |
| Leonardo da Vinci | 217 | 217 | 30.314905 |
| Coffee | 333 | 333 | 47.618482 |
| **Total** | **1017** | **1017** | **142.590603** |

\*Stored counts are inferred from the successful verifier's per-article `FOR SYSTEM_TIME ALL` count-equality checks, not a separately retained SQL count listing. These counts include each article's current version.

| Measurement | Result | Repository evidence |
|---|---|---|
| Dataset window, article counts and text sizes | As above | Person 2 dataset measurements, cross-checked against the local approved manifest and JSON |
| Cleaned JSON size | 143,662,715 bytes | Person 2 dataset measurements |
| Full verification | `checked 1017 revisions, 0 problem(s)` | Committed database output |
| Stored version counts | Equal to usable counts above | Verifier count checks and successful committed output |
| Actual measured load time for this import | Missing: no timing record tied to this verified import was found | Verification output contains no duration; benchmark CSV timings concern separate Experiment 3 runs |
| Database storage size for this import | Not recorded in the retained Experiment 2 output | Dataset text/JSON sizes above are not database sizes |
| Timestamp drift | `bad_drift = 0` reported in the earlier handover | Person 2 handover attribution; no raw real-data drift-query output is committed |

The local manifest is distributed with the approved dataset; large data files are excluded from Git. The committed Person 2 README records its measured values and checksum. Rebuild commands and distribution details are at the top of `README_PERSON2.md`.

The load time of the verified real import was not recorded. For reference, Experiment 3 (section 10) measured loading the same 1,017 revisions in 24.3 to 49.6 seconds per load, depending on the configuration.

### Conclusion

The committed full-verification result supports that the selected articles have the expected number of stored versions and that every checked revision is retrievable at its effective historical timestamp with the expected revision ID and content hash. Checks immediately before each timestamp also passed. This validates the imported history against the approved source file under the verifier's checks; content equality is assessed through hashes. It does not establish import throughput, query scalability or storage efficiency. Load-time evidence remains missing, so no performance conclusion is drawn. The verified database was not reset or reloaded for this documentation review.

## 10. Experiment 3 — Growth and Partitioning

The benchmark loaded successive oldest-first subsets of the five approved articles and repeated the historical query test five times per configuration. The growth datasets contain 257 revisions (25%), 511 revisions (50%), and 1,017 revisions (100%). They come from `data/real/cleaned_25.json`, `data/real/cleaned_50.json`, and `data/real/cleaned.json`. Each revision produces one temporal stored version, because one article row is inserted and subsequent revisions update that row.

Four configurations were measured: system-time interval partitioning or a single history partition, with and without the `(article_id, row_start, row_end)` index. Load time is the mean milliseconds for 5 repeated loads, query time is the mean across all query points and repetitions, and storage values are MariaDB data/index sizes from the summaries.

| Dataset | Revisions | Temporal versions | Data MB | Index MB | Load mean ms | Query mean ms | Partition count |
|---|---|---|---|---|---|---|---|
| 25% | 257 | 257 | 76.406 | 0.219 max | 6,317.143-7,417.566 | 1.3747-1.4861 | 14 interval / 2 history |
| 50% | 511 | 511 | 152.047 | 0.359 max | 12,302.778-15,361.860 | 1.2811-1.6732 | 23 interval / 2 history |
| 100% | 1,017 | 1,017 | 303.047 | 0.578 max | 24,283.883-49,637.475 | 1.1274-2.3592 | 35 interval / 2 history |

The detailed configuration rows are in `benchmarks/growth_25_summary.csv`, `benchmarks/growth_50_summary.csv`, and `benchmarks/growth_100_summary.csv`.

### Answers

**How many temporal rows are generated as revisions accumulate?**
The benchmark stored 257, 511, and 1,017 versions for the 257-, 511-, and 1,017-revision datasets. Each count equals the number of revisions because each article has one current row and all earlier states remain in its history.

**How does database size grow with revisions?**
Data storage was 76.406 MB at 257 revisions, 152.047 MB at 511 revisions, and 303.047 MB at 1,017 revisions. It approximately doubled at each 2x growth step.

**How does query performance change as the dataset grows?**
Overall query means remained close to 1 ms: 1.3747-1.4861 ms at 25%, 1.2811-1.6732 ms at 50%, and 1.1274-2.3592 ms at 100%, across the four configurations. The 100% interval-row-period case was the slowest overall at 2.3592 ms, but no clear monotonic slowdown appears from these runs.

**Does partitioning improve management or performance?**
Interval partitioning increased partition count and storage index size, but did not consistently improve query time. Its 25%, 50%, and 100% overall means were 1.4024-1.4440, 1.4527-1.6732, and 1.6521-2.3592 ms; the corresponding single-history means were 1.3747-1.4861, 1.2811-1.2862, and 1.1274-1.2561 ms. It therefore helps management more clearly than measured query performance on this dataset.

**What partitioning strategy is appropriate for larger history?**
For a larger history, interval partitioning over a year-aligned or month-aligned time window, with the article-and-period index retained, is the cautious choice, provided the window is chosen from the real data and old partitions are scheduled for archive or drop. For the current dataset a single history partition is sufficient. The benchmark used one-year interval partitions; no strategy should be selected only from these 257-1017 revisions.

**Recommendation:** Use a single history partition for the current small dataset and add interval partitioning only when history and operations justify it, while retaining the article-period index and repeating this benchmark on a larger machine.

## 11. Experimental Metrics

The following metrics were tracked across the experiments.

| Metric | Purpose |
|---|---|
| Number of articles | Measures dataset size |
| Number of revisions | Measures historical density |
| Number of rows | Measures temporal storage growth |
| Database size | Measures storage requirements |
| Import time | Measures loading performance |
| Query time | Measures temporal query performance |
| Number of partitions | Evaluates partitioning configuration |

The same metrics were collected for the comparable growth runs (section 10). Counts and sizes of the real dataset are in section 9. The import time of the verified real import was not recorded (section 9).

## 12. Setup

All commands are for Windows PowerShell and are run from the repository root (the folder that contains `pipeline/` and `README.md`).

**Two kinds of prompt.** `PS C:\...>` is PowerShell: use it for `docker`, `python` and `git`. `MariaDB [...]>` is the SQL client: use it only for SQL. Type `exit` to leave the SQL client.

### Requirements

- Docker Desktop (running)
- Python 3 (the team uses 3.13) and pip
- Git
- The Python packages PyMySQL and streamlit
- MariaDB 13.0.2 (from the Docker image, see below)

### 1. Get the code

```powershell
git clone https://github.com/Sami-Mountassir/Database-Project
cd Database-Project
python -m pip install PyMySQL streamlit
```

### 2. Start MariaDB

Choose your own root password.

```powershell
docker run --name wikipedia-mariadb -e MARIADB_ROOT_PASSWORD=choose_a_password -p 3306:3306 -d mariadb:latest --max-allowed-packet=134217728
docker ps
```

`docker ps` must show `wikipedia-mariadb` with status `Up`. Wait about 20 seconds on the first start. Later, use `docker stop wikipedia-mariadb` and `docker start wikipedia-mariadb`; do not run the `docker run` line twice.

If port 3306 is already used on your machine, use `-p 3307:3306` and add `--port 3307` to every Python command below.

### 3. Create the database, the user and the schema

```powershell
docker cp person1_temporal_schema.sql wikipedia-mariadb:/tmp/person1_temporal_schema.sql
docker exec -it wikipedia-mariadb mariadb -u root -p
```

In the SQL client:

```sql
DROP DATABASE IF EXISTS wikipedia_time_machine;
CREATE DATABASE wikipedia_time_machine CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'bench'@'%' IDENTIFIED BY 'bench';
GRANT ALL PRIVILEGES ON wikipedia_time_machine.* TO 'bench'@'%';
GRANT ALL PRIVILEGES ON timemachine_bench_repeat.* TO 'bench'@'%';
GRANT ALL PRIVILEGES ON exp1_temporal.* TO 'bench'@'%';
FLUSH PRIVILEGES;
USE wikipedia_time_machine;
SOURCE /tmp/person1_temporal_schema.sql
SHOW TABLES;
```

`SHOW TABLES` must list `article`. Type `exit` to leave the client. (`DROP DATABASE` deletes everything in that database: use it only on a fresh setup.)

Check that the `bench` user can set the session clock, which the loader needs:

```powershell
docker exec -it wikipedia-mariadb mariadb -u bench -pbench -e "SET timestamp = 1700000000; SELECT @@timestamp;"
```

It must print `1700000000.000000`.

### 4. Load and verify the sample data

```powershell
python pipeline/load_real.py --input samples/wikipedia_revisions.json --database wikipedia_time_machine --user bench --password bench
python pipeline/verify_load.py --input samples/wikipedia_revisions.json --database wikipedia_time_machine
```

The second command must end with `checked 20 revisions, 0 problem(s)`. Load into an **empty** database only: loading twice corrupts the timeline. To start over, repeat step 3.

### 5. Run the tests

```powershell
python -m unittest discover -s tests -v
```

The last line must be `OK`.

### 6. Run the interface

```powershell
python -m streamlit run ui/app.py
```

The browser opens at <http://localhost:8501>. The sidebar defaults (host `127.0.0.1`, port `3306`, user `bench`, password `bench`, database `wikipedia_time_machine`) match the setup above.

1. Choose an article.
2. Choose the moment either with the revision slider or with exact date and time (UTC).
3. The page shows the article as it was at that moment: title, revision id, author, edit date and the stored text.
4. A date before the first stored version shows "did not exist yet".
5. The *Changes vs previous version* tab shows a side-by-side comparison with the previous version.

Limits of this version: the content is wikitext (raw `[[links]]` and `{{templates}}`), not a rendered web page, and all times are UTC.

### Screenshots

![Old version of an article](docs/screenshots/01_old_version.png)

![Recent version with the changes tab](docs/screenshots/02_recent_changes.png)

![Date before the first version](docs/screenshots/03_not_existing_yet.png)

### 7. Load the full dataset (optional)

The downloaded data is large and is not stored in Git (`data/` is ignored). The exact commands, the article list, the time window and the dataset size are in `README_PERSON2.md`. The order is always: download, transform, reset the database (step 3), load, verify.

### Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `docker: error during connect` | Docker Desktop is not running. Start it and wait until it says it is running. |
| `port is already allocated` | Something else uses 3306. Use `-p 3307:3306` and `--port 3307`. |
| `docker cp ... file not found` / `No such file or directory` | You are not in the repository root. Run `dir` and check that `person1_temporal_schema.sql` is listed. |
| `ERROR: Failed to open file '/tmp/person1_temporal_schema.sql'` | The `docker cp` line of step 3 was skipped. Run it, then `SOURCE` again. |
| A docker or python command typed after `MariaDB [...]>` shows `->` lines | You are inside the SQL client. Type `\c`, then `exit`, then run it in PowerShell. |
| `Can't connect to MySQL server` | The container is still starting (check `docker logs wikipedia-mariadb` for "ready for connections") or the port is wrong. |
| `Access denied for user 'bench'` | The user lines of step 3 did not run. Run them again, then `FLUSH PRIVILEGES;`. |
| `Access denied; you need ... SUPER privilege` | Add `--user root --password <root password>` to the Python command. |
| `versions stored=X, expected=Y` from `verify_load.py` | The database was not empty before loading. Repeat step 3, then load again. |
| `Got a packet bigger than 'max_allowed_packet'` | Start the container with `--max-allowed-packet=134217728` as in step 2. |
| `ModuleNotFoundError: No module named 'pymysql'` or `streamlit` | Install with `python -m pip install PyMySQL streamlit` (use `python -m pip`, not `pip`). |
| `Start directory is not importable: 'tests'` | You are not in the repository root. |

## 13. Repository Structure

```
.
├── README.md                      this file
├── README_PERSON1.md              schema and temporal-model notes
├── README_PERSON2.md              data pipeline and real dataset
├── person1_temporal_schema.sql    schema + apply_wikipedia_revision procedure
├── bench.py, bench_repeat.py      repeated benchmark (Experiment 3)
├── benchmarks/                    benchmark results (growth 25/50/100%, interval run)
│
├── pipeline/
│   ├── download.py                download revisions from the Wikipedia API
│   ├── transform.py               clean the raw JSON
│   ├── load_real.py               replay revisions into MariaDB in time order
│   ├── verify_load.py             check the database against the JSON
│   ├── make_subset.py             create 25% / 50% datasets for growth runs
│   └── prepare_2024_candidate.py  rebuild the 2024-window dataset from preserved source files
│
├── sql/
│   └── experiments/temporal/      Experiment 1 (temporal correctness)
│
├── samples/
│   └── wikipedia_revisions.json   small sample (3 articles, 20 revisions)
│
├── ui/
│   ├── app.py                     Streamlit interface
│   └── queries.py                 all SQL used by the interface
│
├── tests/                         unit tests (python -m unittest discover -s tests)
├── docs/                          experiment outputs, verification logs and screenshots
└── data/                          downloaded datasets (not in Git)
```

Each experiment folder or file contains enough information to reproduce its results.

## 14. Results

| Experiment | Result | Evidence |
|---|---|---|
| 1. Temporal correctness | 16 of 16 test cases returned the expected revision on MariaDB 13.0.2, including revisions one microsecond apart and two revisions in the same second. | `docs/experiment1_output.txt` (section 8) |
| 2. Real history import | 1,017 revisions of 5 articles (window 2024-01-01 to 2026-10-22) were loaded and checked one by one: `checked 1017 revisions, 0 problem(s)`. | `docs/real_data_verification.txt` (section 9) |
| 3. Growth and partitioning | 257, 511 and 1,017 stored versions for 257, 511 and 1,017 revisions. Data size grew about linearly (76.4, 152.0 and 303.0 MB). Mean query time stayed around 1 to 2.4 ms. Partitioning did not consistently reduce query time. | `benchmarks/growth_*_summary.csv` (section 10) |

**What the three experiments show together**

- The temporal model is correct: a revision date becomes the system timestamp, and `FOR SYSTEM_TIME AS OF` returns the revision that was current at that moment.
- The same holds on real data: every imported revision is retrievable at its own moment, and the revision one microsecond earlier is the previous one.
- Cost grows with the amount of history, because every revision is stored as a full version. At this size, query time does not grow noticeably.

**Limits**

- Five articles, a time window and not the full history of Wikipedia.
- One machine and a single Docker container; timings are indicative, not general.
- Content is stored and shown as wikitext, not rendered pages.
- The load time of the verified real import was not recorded (section 9).

## 15. Open Questions

The following questions are currently part of the investigation:

**How should historical revision dates be mapped to MariaDB system timestamps?**
The stored procedure `apply_wikipedia_revision` sets `@@timestamp` to the revision's own time before each insert or update, so `row_start` is the historical moment (`person1_temporal_schema.sql`; `docs/experiment1_output.txt`, `drift_us` is 0 for every row except 1004, which is 1 on purpose).

**Can historical revisions be imported while preserving their intended temporal order?**
Yes. The loader sorts each article's revisions chronologically and `verify_load.py` found 0 problems across 1,017 real revisions (`docs/real_data_verification.txt`).

**Does `FOR SYSTEM_TIME AS OF` return the expected article version?**
Yes, 16 of 16 test cases passed, including boundaries one microsecond apart (`docs/experiment1_output.txt`).

**How many temporal rows are generated as revisions accumulate?**
The benchmark generated 257, 511, and 1,017 stored temporal versions for datasets of the same revision counts (`benchmarks/growth_25_summary.csv`, `benchmarks/growth_50_summary.csv`, `benchmarks/growth_100_summary.csv`).

**How does database size grow with the number of revisions?**
Measured data storage grew from 76.406 MB to 152.047 MB to 303.047 MB for 257, 511, and 1,017 revisions, with approximately linear 2x growth (`benchmarks/growth_*_summary.csv`).

**How does temporal query performance change as the dataset grows?**
Overall mean query time stayed roughly 1-2 ms across 257, 511, and 1,017 revisions; the 100% interval-row-period configuration reached 2.3592 ms, while the fastest 100% mean was 1.1274 ms (`benchmarks/growth_100_summary.csv`).

**Does partitioning improve the management or performance of the temporal data?**
It did not consistently reduce measured query time, although it increased partition count and showed larger index storage; the single-history configurations were generally as fast or faster (`benchmarks/growth_25_summary.csv`, `benchmarks/growth_50_summary.csv`, `benchmarks/growth_100_summary.csv`).

**What partitioning strategy is appropriate for the resulting history?**
A year-aligned interval partitioning strategy with an article-period index is the cautious default for larger history, but the current one-machine, 1,017-revision benchmark is too small to demonstrate a clear performance benefit.

## 16. Current Status

### Project setup

- [x] Define project goal
- [x] Identify temporal database approach
- [x] Define initial temporal model
- [x] Identify historical-date challenge
- [x] Finalize schema
- [x] Finalize MariaDB environment

### Temporal experiments

- [x] Establish baseline MariaDB temporal behaviour
- [x] Test historical timestamp handling
- [x] Validate `FOR SYSTEM_TIME AS OF`
- [x] Record revision/row/storage/import measurements

### Growth and partitioning

- [x] Define dataset sizes
- [x] Measure database growth
- [x] Measure import performance
- [x] Measure query performance
- [x] Implement/test partitioning
- [x] Compare results

### Implementation

- [x] Complete database implementation
- [x] Implement data import
- [ ] Implement required queries
- [ ] Run final tests

### Real data and interface

- [x] Download, transform and load pipeline for real revisions
- [x] Independent verification tool (`verify_load.py`)
- [x] Interface version 0 (article, moment, side-by-side changes)
- [x] Real multi-year dataset loaded and verified
- [x] Interface checked on the real dataset

## 17. Project Timeline

The project is divided into four main tasks.

```
Task 1
Temporal experiments
        │
        ▼
Validate temporal model
        │
        ▼
Task 2
Real-data import and interface
        │
        ▼
Task 3
Growth + partitioning experiment
        │
        ▼
Evaluate scalability
        │
        ▼
Task 4
Coding / final implementation
```

The README was updated throughout the project so that the documented architecture and experimental results remain synchronized with the implementation.

## 18. Conclusion

The Wikipedia Time Machine project investigated whether MariaDB system-versioned tables can preserve and query the historical evolution of Wikipedia articles.

**Correctness.** The temporal model works. By setting the session clock to each revision's own timestamp, the loader makes the historical moment the system time, and `FOR SYSTEM_TIME AS OF` returns the revision that was current at any chosen moment (16 of 16 test cases, correct to the microsecond). Revisions that share the same second are kept apart by one microsecond, so none is lost.

**Real data.** 1,017 real revisions of five articles were imported and independently verified: each revision is retrievable at its own time, the revision one microsecond earlier is the previous one, and the number of stored versions equals the number of revisions (0 problems).

**Scalability.** Storage grows about linearly with the number of revisions (76.4 MB, 152.0 MB and 303.0 MB for 257, 511 and 1,017 revisions), because each revision is stored as a full version. Query time stayed around 1 to 2.4 ms across these sizes. Interval partitioning increased the number of partitions but did not consistently reduce query time, so for a dataset of this size a single history partition is enough. Interval partitioning becomes worthwhile when the history grows and old partitions need to be archived or dropped.

**Interface.** A small Streamlit application lets a user choose an article and a moment (UTC) and see the page as it was, with a side-by-side comparison to the previous version. It shows the wikitext as stored, not a rendered page.

**What history in the database replaces, and where it stops.** Wikipedia keeps its history in application-level revision tables. Here the table definition (`WITH SYSTEM VERSIONING`) and one query clause (`FOR SYSTEM_TIME AS OF`) replace separate revision tables, triggers and the application code that reads them. It stops being the right answer when history must be cheap to store (every revision is kept as a full version, so storage grows linearly: 303.0 MB for 1,017 revisions), when the loader cannot set the session clock (the import relies on `@@timestamp`, so the loading user needs the privilege to set it), and when the history is far larger than one machine and one container, where archiving partitions (section 10) becomes necessary.

**Limits and next steps.** The results come from five articles on one machine and a time window rather than the full Wikipedia history, so they indicate the behaviour but do not prove it for much larger data. Natural next steps are a larger dataset on a larger machine, compression or delta storage for old versions, and rendering the wikitext as HTML in the interface.

## 19. Team

Team "Last Minute": Ranim, Moaz, Ghofrane and Sami.

- Schema and temporal model: see `README_PERSON1.md`.
- Data pipeline and real dataset: see `README_PERSON2.md`.
