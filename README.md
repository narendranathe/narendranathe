# Narendranath Edara

**Data Engineer · AI agents and data platforms · Plano, TX**

[Portfolio](https://narendranathe.github.io/) · [Resume (PDF)](https://narendranathe.github.io/static/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/narendranathe/) · [Email](mailto:edara.narendranath@gmail.com)

I build data systems for AI agents. At ExponentHR I integrated Model Context Protocol into an employee self-service workflow. I also built a tool for Claude Code that gives developers the table relationships and business definitions they need to review AI-generated SQL.

## Three projects you can run

Each project includes the input data, a command to run locally, tests and saved results. The short videos explain the underlying technique.

| Business question | What the replay showed | Code and demo |
| --- | --- | --- |
| [Can JobScout process listings with less repeated work?](https://narendranathe.github.io/case-studies/#kv) | Grouping requests cut K/V projections from 24,684 to 13,788 across 27 fixture requests. All outputs matched. | [GitHub project](https://github.com/narendranathe/job-scout/tree/main/projects/prefix-cache) · [Test run](https://github.com/narendranathe/job-scout/actions/runs/50662046515) · [Demo](https://narendranathe.github.io/lab/#kv) · [MP4](https://narendranathe.github.io/static/demos/kv.mp4) |
| [Can we catch a stale market feed in time?](https://narendranathe.github.io/case-studies/#lstm) | Four models missed six late records in a 411-target Kinesis holdout. A separate watchdog flags delays and silence. | [GitHub project](https://github.com/narendranathe/portfolio-risk-analytics/tree/main/projects/feed-watch) · [Test run](https://github.com/narendranathe/portfolio-risk-analytics/actions/runs/50662172384) · [Demo](https://narendranathe.github.io/lab/#lstm) · [MP4](https://narendranathe.github.io/static/demos/lstm.mp4) |
| [50 transactions. 50 receipts. One missing score.](https://narendranathe.github.io/case-studies/#rust) | The Rust release rule agreed with Python on 90 synthetic batches. Four were held, including a missing score masked by a duplicate. | [GitHub project](https://github.com/narendranathe/fraud-detection-ml-platform/tree/main/projects/score-reconciliation) · [Test run](https://github.com/narendranathe/fraud-detection-ml-platform/actions/runs/50662178086) · [Demo](https://narendranathe.github.io/lab/#rust) · [MP4](https://narendranathe.github.io/static/demos/rust.mp4) |

## Agent workflows

[![A synthetic eight-question benchmark cut document input from 3,856 to 601 tokens while retaining the required sources.](https://narendranathe.github.io/static/og-image.jpg?v=20b3005f)](https://narendranathe.github.io/lab/#context)

| Run an independent project | Try this | Watch |
| --- | --- | --- |
| [Context budget](https://narendranathe.github.io/lab/#context) | Drop the limit from 90 to 60 tokens and see which questions lose a required source. | [20 seconds](https://narendranathe.github.io/static/demos/context.mp4) |
| [Data quality agent](https://narendranathe.github.io/lab/#agent) | Find the join that turns $960 in sales into $1,280. See how the agent picks a tool and checks the result. | [23 seconds](https://narendranathe.github.io/static/demos/agent.mp4) |
| [JobScout MCP](https://narendranathe.github.io/lab/#claims) | Replay 20 concurrent claims on one SQLite record and inspect the approval check that follows. | [21 seconds](https://narendranathe.github.io/static/demos/claims.mp4) |

The lab uses synthetic data. [Read the code and reproduce the tests](https://github.com/narendranathe/narendranathe.github.io/tree/main/lab).

## Operating a data platform

I replaced full reloads with SQL Server change data capture and retry-safe merges. A 30-minute refresh now takes under eight minutes, with 67% lower compute cost. I also automated releases in Azure DevOps and worked with QA, IT and business owners to cut the release cycle from three months to 14 days.

One weekend a transaction log filled during a [15-database rebuild](https://narendranathe.github.io/case-studies/postmortems/failed-reload/). I worked with IT to free up space and rerun the affected loads. We restored reporting 90 minutes before the window closed.

## More projects

| Project | What the code does | Code |
| --- | --- | --- |
| [Fraud detection](https://github.com/narendranathe/fraud-detection-ml-platform) | PostgreSQL filters out duplicate writes. A crash can still leave a transaction unscored if Kafka commits the offset too soon. | [Kafka consumer](https://github.com/narendranathe/fraud-detection-ml-platform/blob/main/src/data_ingestion/kafka_consumer.py) · [Tests](https://github.com/narendranathe/fraud-detection-ml-platform/blob/main/tests/test_consumer.py) |
| [Portfolio risk analytics](https://github.com/narendranathe/portfolio-risk-analytics) | Spark groups trades into five-second windows based on when it processes them. A separate Delta Lake writer saves the original events. | [Spark job](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/src/streaming/spark_kafka_consumer.py) |
| [repo-context-hooks](https://github.com/narendranathe/repo-context-hooks) | If project notes are missing, the tool suggests how to create them and leaves the repository untouched. | [Fallback tests](https://github.com/narendranathe/repo-context-hooks/blob/main/tests/test_script_degradation.py) · [PyPI](https://pypi.org/project/repo-context-hooks/) |
| [JobScout](https://github.com/narendranathe/job-scout) | The parser uses nearby words to tell base pay from a signing bonus. | [Python tests](https://github.com/narendranathe/job-scout/blob/main/backend/tests/test_utils.py) |

**Open to data engineering, AI platform and agent infrastructure roles.** [Get in touch](mailto:edara.narendranath@gmail.com) · [Research](https://doi.org/10.1080/10495142.2025.2525123) · [Engineering notes](https://narendranathe.substack.com/)
