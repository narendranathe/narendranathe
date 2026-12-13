# Narendranath Edara

**Data Engineer at ExponentHR · Dallas, TX**

[Portfolio](https://narendranathe.github.io/) · [Resume (PDF)](https://narendranathe.github.io/static/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/narendranathe/) · [Email](mailto:edara.narendranath@gmail.com)

Our payroll reports needed fresh data every 15 minutes, but a full refresh took 30. I switched to SQL Server change data capture so we could load only what changed. Refreshes now take under eight minutes.

The harder part was making sure we could trust the results. Customers were often the first to spot missing records or duplicate allocations. I built SQL checks to compare full and incremental loads and worked with our infrastructure team to set up a shared test environment. Now an engineer can add a check by entering a rule in a table.

I also lead database releases. One weekend, we had four hours to [rebuild 15 client databases](https://narendranathe.github.io/#maintenance-recovery). I grouped the rebuilds into three batches by workload. When the first batch filled the transaction log, I worked with IT to free up space and reran the affected loads. We had reporting back up in two and a half hours.

## Two examples you can run

I used invented data for both examples.

[Payment reconciliation](https://narendranathe.github.io/#reconciliation) shows how a report can balance even when $400 goes to the wrong account. The [SQL tests](https://github.com/narendranathe/narendranathe.github.io/tree/main/examples) also cover retries, conflicting amounts and late reversals.

[Payroll SQL](https://narendranathe.github.io/#modeling) shows how a second deduction can make a paycheck appear twice. I [tested three queries](https://github.com/narendranathe/narendranathe.github.io/blob/main/examples/evaluate.py) against six examples. These tests check the SQL directly without calling an AI model.

## Independent projects

| Project | What the code does | Code |
| --- | --- | --- |
| [Fraud detection](https://github.com/narendranathe/fraud-detection-ml-platform) | PostgreSQL filters out duplicate writes. A crash can still leave a transaction unscored if Kafka commits the offset too soon. | [Kafka consumer](https://github.com/narendranathe/fraud-detection-ml-platform/blob/main/src/data_ingestion/kafka_consumer.py) · [Tests](https://github.com/narendranathe/fraud-detection-ml-platform/blob/main/tests/test_consumer.py) |
| [Portfolio risk analytics](https://github.com/narendranathe/portfolio-risk-analytics) | Spark groups trades into five-second windows based on when it processes them. A separate Delta Lake writer saves the original events. | [Spark job](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/src/streaming/spark_kafka_consumer.py) |
| [repo-context-hooks](https://github.com/narendranathe/repo-context-hooks) | If project notes are missing, the tool suggests how to create them and leaves the repository untouched. | [Fallback tests](https://github.com/narendranathe/repo-context-hooks/blob/main/tests/test_script_degradation.py) · [PyPI](https://pypi.org/project/repo-context-hooks/) |
| [JobScout](https://github.com/narendranathe/job-scout) | The parser uses nearby words to tell base pay from a signing bonus. | [Python tests](https://github.com/narendranathe/job-scout/blob/main/backend/tests/test_utils.py) |

**Open to senior data engineering and data platform roles.** [Get in touch](mailto:edara.narendranath@gmail.com) · [Research](https://doi.org/10.1080/10495142.2025.2525123) · [Engineering notes](https://narendranathe.substack.com/)
