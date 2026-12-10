<h1 align="center">Pedro A. A. Silva</h1>
<p align="center">
  <b>Data Engineer&nbsp;&bull;&nbsp;Analytics Engineer</b><br>
  Databricks · PySpark · dbt · SQL · Python · AWS · Airflow&nbsp;&bull;&nbsp;PhD in Computational Modeling<br>
  Brazil&nbsp;&bull;&nbsp;Remote, U.S./EU time-zone overlap&nbsp;&bull;&nbsp;<b>Open to work</b> (full-time or contract)
</p>

<p align="center">
  <a href="https://pedrororo.github.io/">Portfolio</a> •
  <a href="https://www.linkedin.com/in/pedro-andre-arroyo-silva/">LinkedIn</a> •
  <a href="https://pedrororo.github.io/remote-jobs-index/">Jobs Index (live)</a> •
  <a href="https://github.com/pedrororo/jobs-index-showcase">Case study</a>
</p>

---

I build data pipelines that run every day without anyone watching them: collect messy data from
many sources, clean and enrich it, keep its history, check its quality, and publish something people
can use. At Artemis Smart Data I designed and maintained 20+ scheduled production ELT pipelines on
Databricks, Delta Lake and AWS for multiple clients. Before data engineering I did a PhD and a
postdoc in computational modeling, simulating heart tissue with large numerical models.

## Jobs Index: a job-market data platform I designed and run alone

**[Live site](https://pedrororo.github.io/remote-jobs-index/)**, rebuilt every day ·
**[Case study](https://github.com/pedrororo/jobs-index-showcase)**: architecture, trade-offs, what
failed and how I fixed it, and the real dbt models running on fake data.

**1.5M+ live job postings** (1.1M+ of them posted in the last 90 days) from **34K+ companies** in
100+ countries (Dec 2026), collected every day from 50+ sources: 30+ applicant tracking systems
(Workday, Greenhouse, Ashby, Lever, SmartRecruiters and others), job boards, public APIs and
Brazilian job portals.

- **Lakehouse:** bronze Parquet, then a dbt project (silver and gold, with data tests and unit tests)
  that runs every day on DuckDB. The same layers also run on Databricks Free Edition as an optional
  job: Delta tables in Unity Catalog, Auto Loader, an incremental SCD2 `MERGE`, an Asset Bundle.
- **History:** an SCD Type 2 model keeps first seen, updates and closed dates for every posting,
  so new, closed and reposted jobs are reliable from day to day. Kaplan-Meier estimates how long
  postings stay open.
- **Quality gate:** each run is compared with the median of the previous seven (failed sources,
  volume drops, gaps). A run that collapses never replaces the live site.
- **Streaming fetch:** jobs stream to disk and are enriched in batches, which cut peak memory from
  5.05 GB to 2.81 GB (−44%) with 36% more jobs.
- **$0 infrastructure:** when the daily run outgrew the free CI quota (about 4,300 of 2,000 monthly
  minutes), I moved it to a self-hosted ARM runner on Oracle Cloud Free Tier, validated with tests
  and a dry run before cut-over.
- **Orchestration:** GitHub Actions for the pipeline; the downstream daily alert also ships as an
  Airflow 3 DAG (sensor, retries, quality-gate tasks, Docker Compose).
- **Tested:** 600+ automated tests on every push.

Python · SQL · dbt · DuckDB · Databricks · Delta Lake · Parquet · Airflow · GitHub Actions · Oracle Cloud

## More public work

| Project | What it shows |
|---|---|
| **[de-incident-lab](https://github.com/pedrororo/de-incident-lab)** | 24 production incidents reproduced on a laptop: 19 in a Kafka → Spark Structured Streaming → Airflow → Glue/EMR-style pipeline, 5 in a Snowflake-style warehouse. For each one: reproduce it, diagnose it, fix it, and add the guardrail test that would have caught it (124 tests in CI). Duplicate delivery, consumer lag, poison pills, backfills, Spark skew, SCD2 gaps, `MERGE` duplicates, cost spikes. |
| **[snowflake-dbt-gym](https://github.com/pedrororo/snowflake-dbt-gym)** | A dbt project over fake marketing and sales data with real-world traps (re-sent files, restatements, time zones, late orders, JSON drift): staging, tests, grain and fan-out, SCD2 snapshots, incremental models, selectors and Slim CI. It builds on DuckDB in CI; the Snowflake version of each step is written and syntax-checked. |
| **[portal-dashboards](https://github.com/pedrororo/portal-dashboards)** | A multi-tenant dashboard portal (Next.js, PostgreSQL, Metabase): each client sees only the dashboards an admin grants. Grants can't cross clients (composite foreign keys), every request is checked on the server, and Metabase embeds are signed with the client locked in the token. Tests, an HTTP access matrix, Docker Compose, CI. |

**LLM tooling on the same data** (private; happy to walk through it): an MCP server with agent evals
(a local 7B model went from 9/12 to 11/12 as I improved the tool descriptions), and an LLM fallback
for salary extraction (45/48 correct on hard postings, vs 16/48 for regex rules).

## Stack

**Data:** Python · PySpark · SQL · Pandas · dbt · DuckDB · Databricks · Delta Lake · PostgreSQL · Parquet<br>
**Orchestration & ops:** Airflow · Databricks Workflows · GitHub Actions (self-hosted runners) · Docker · Linux/systemd · Terraform (basic)<br>
**Cloud:** AWS (S3, Lambda, IAM, boto3) · Oracle Cloud (OCI)<br>
**LLM & ML:** Claude API · Ollama · MCP · LLM evals · PyTorch · Hugging Face

## Experience

**Data Engineer, Artemis Smart Data** · Aug 2024 – Sep 2026
- Designed and maintained 20+ scheduled production ELT pipelines (Python, PySpark, SQL, Databricks,
  Delta Lake, AWS S3) that kept data current daily across multiple client environments.
- Added schema, completeness, deduplication and business-rule checks, plus a latest-delivery rule
  after repeated client file deliveries corrupted reports, rolled out from one client to all.
- Modeled financial and operational data into Bronze/Silver/Gold Delta tables in Unity Catalog;
  consolidated per-site extractors into one configuration-driven job after parallel pipelines ran out
  of memory for a large client.

**Multimodal ML Engineer, FrameNet Brasil** · 2023 – 2024 · curated 30,000+ English–Portuguese
image-caption pairs; fine-tuned YOLOv11 and adapted BLIP with PyTorch and Hugging Face.<br>
**Data Analyst, Vox Radar** · 2021 – 2022 · automated social-media data collection and reporting
with Python and Selenium, saving an estimated 500+ hours a year.<br>
**Postdoctoral Researcher, UFJF** · 2019 – 2020 · computational models of cardiac electrophysiology
in Python and C++; published in *Phil. Trans. R. Soc. A*.

## Education and languages

**Ph.D. Computational Modeling**, UFJF (2018): discretization-dependent models of electrical
propagation in excitable media, published in *Physical Review E* and *IEEE Transactions on
Biomedical Engineering*. **M.Sc. Mathematics**, UFJF (2013) · **B.Sc. Mathematics**, UFES (2011).<br>
Portuguese (native) · Spanish (native) · English (C1)

## Contact

**Email:** arroyo.andre@gmail.com · **LinkedIn:** [pedro-andre-arroyo-silva](https://www.linkedin.com/in/pedro-andre-arroyo-silva/) · **Kaggle:** [peterroro](https://www.kaggle.com/peterroro)

Open to remote Data Engineer and Analytics Engineer roles, full-time or contract. Happy to talk about
data pipelines, lakehouses or the job market.
