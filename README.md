# Narendranath Edara

**Data Engineer at ExponentHR · Dallas, TX**

[Portfolio](https://narendranathe.github.io/) · [Resume (PDF)](https://narendranathe.github.io/static/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/narendranathe/) · [Email](mailto:edara.narendranath@gmail.com)

I started in pricing and demand planning, where a late report meant making a decision with last week’s numbers. Today I design payroll pipelines and lead database releases on a platform with about 400 databases and 70 TB of data.

Our reports needed fresh data every 15 minutes. A full reload took 30. I switched to SQL Server change data capture and made retries safe. **Refreshes now finish in under eight minutes at 67% lower compute cost.**

## Two questions you can test

**Can a report balance and still be wrong?** Two feeds agree on $1,000, but one credits $400 to the wrong account. [Change the payment feed](https://narendranathe.github.io/#reconciliation) or [run the SQL checks](https://github.com/narendranathe/narendranathe.github.io/tree/main/examples) for retries, conflicting amounts and late reversals.

**How would you check an AI assistant’s SQL?** I’m defining join rules across nine business domains for Databricks AI/BI Genie. In a separate [payroll example](https://narendranathe.github.io/#modeling), I tested three queries against six known answers. Two queries looked right until I changed the input. [Inspect the failing cases](https://github.com/narendranathe/narendranathe.github.io/blob/main/examples/evaluate.py).

Both examples use invented data. The tests evaluate SQL without calling a model.

## How I work with other teams

After eight releases, I took ownership of Azure DevOps CI/CD and coordinated sign-off with QA, IT and business owners. Automating reporting deployments helped us shorten the release cycle from three months to 14 days.

I also [led a recovery across 15 client databases](https://narendranathe.github.io/#maintenance-recovery). When the first batch filled the transaction log, I worked with IT to free up space and retry the affected loads. We restored reporting with 90 minutes to spare.

## Independent projects

| Project | Engineering question | Code |
| --- | --- | --- |
| [Fraud detection](https://github.com/narendranathe/fraud-detection-ml-platform) | Can a score still go missing after duplicate writes are handled? | [Kafka consumer](https://github.com/narendranathe/fraud-detection-ml-platform/blob/main/src/data_ingestion/kafka_consumer.py) · [Tests](https://github.com/narendranathe/fraud-detection-ml-platform/blob/main/tests/test_consumer.py) |
| [Portfolio risk analytics](https://github.com/narendranathe/portfolio-risk-analytics) | Which five-second window gets a late market tick? | [Spark job](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/src/streaming/spark_kafka_consumer.py) |
| [repo-context-hooks](https://github.com/narendranathe/repo-context-hooks) | What should a coding assistant do when handoff notes are missing? | [Fallback tests](https://github.com/narendranathe/repo-context-hooks/blob/main/tests/test_script_degradation.py) · [PyPI](https://pypi.org/project/repo-context-hooks/) |
| [JobScout](https://github.com/narendranathe/job-scout) | How do you keep a signing bonus out of the salary field? | [Python tests](https://github.com/narendranathe/job-scout/blob/main/backend/tests/test_utils.py) |

**Open to senior data engineering and data platform roles.** [Get in touch](mailto:edara.narendranath@gmail.com) · [Research](https://doi.org/10.1080/10495142.2025.2525123) · [Engineering notes](https://narendranathe.substack.com/)
