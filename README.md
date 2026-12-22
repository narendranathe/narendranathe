# Hi, I’m Narendranath Edara.

Most people call me Naren. I’m a **Data Engineer I at ExponentHR** in the Dallas area. I develop a SQL Server reporting warehouse that serves hundreds of companies and own its releases. I’ve been at ExponentHR since August 2024.

[Portfolio](https://narendranathe.github.io/) · [Résumé (PDF)](https://narendranathe.github.io/static/resume.pdf) · [Email](mailto:edara.narendranath@gmail.com) · [LinkedIn](https://www.linkedin.com/in/narendranathe/) · [Substack](https://narendranathe.substack.com/)

## Independent projects

[Walk through four engineering decisions](https://narendranathe.github.io/case-studies/). Start with a [shop that’s short $140](https://narendranathe.github.io/case-studies/payments/) or [an assistant with two different revenue totals](https://narendranathe.github.io/case-studies/agent/). Each example includes the tradeoffs, a cost estimate you can change and a way to reproduce the result.

| Open a project | What I wanted to find out | Source and tests |
| --- | --- | --- |
| [Filing Lens](https://github.com/narendranathe/portfolio-risk-analytics/tree/main/projects/filing-lens) | [Could an analyst have known this number on that date?](https://narendranathe.github.io/case-studies/filing-lens/) | [SEC retrieval](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/projects/filing-lens/engine.mjs) · [Tests](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/projects/filing-lens/tests.mjs) · [Run](https://github.com/narendranathe/portfolio-risk-analytics/actions/runs/51125649071) |
| [Fraud Score Coverage](https://github.com/narendranathe/fraud-detection-ml-platform/tree/main/projects/score-coverage) | [How can 50 receipts leave one of 50 transactions unscored?](https://narendranathe.github.io/#data-platforms) | [PostgreSQL](https://github.com/narendranathe/fraud-detection-ml-platform/blob/main/projects/score-coverage/coverage.sql) · [Redis test](https://github.com/narendranathe/fraud-detection-ml-platform/blob/main/projects/score-coverage/integration.py) · [Run](https://github.com/narendranathe/fraud-detection-ml-platform/actions/runs/50949722247) |
| [Portfolio Risk Analytics](https://github.com/narendranathe/portfolio-risk-analytics/tree/main/src/streaming) | [Where does Spark count a trade that arrives three seconds late?](https://narendranathe.github.io/case-studies/market-data/) | [PySpark](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/src/streaming/spark_kafka_consumer.py) · [Replay](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/tests/test_market_windows.py) · [Run](https://github.com/narendranathe/portfolio-risk-analytics/actions/runs/51130200939) |

**[Browse all project code, tests and commits](https://github.com/narendranathe/narendranathe.github.io/blob/main/PROJECTS.md)** · [Try Filing Lens](https://financial-data-lab.narendranath9.chatgpt.site/) · [Replay a late score](https://narendranathe.github.io/#data-platforms)

## Where I start when a report looks wrong

A job ran every 30 minutes without an error. The report was months behind. I followed three missing changes from the source to the load history. One job had moved a shared timestamp past records another job still needed. I restored the client’s data, then documented the issue. [Follow the investigation](https://narendranathe.github.io/#systems)

The question I ask next is who else might be affected. When a tester found one client missing a fix, I checked the full maintenance schedule. IT and I had [all 15 affected databases back on schedule in one day](https://narendranathe.github.io/case-studies/postmortems/failed-reload/).

## What I build

- **[A reporting model that preserves history](https://narendranathe.github.io/impact/#rename)** · Rename a code and see how a join can double the total. Try the [sample SQL](https://github.com/narendranathe/narendranathe.github.io/blob/main/impact/history.sql). At work, my SQL rewrite returned identical rows on a test server in 1.4 seconds instead of 66.
- **[Releases and tooling](https://narendranathe.github.io/impact/#measurements)** · In 2026 I ran or coordinated 15 production releases and hotfixes. I also rebuilt the SQL Server copy tool that QA uses to get test databases.
- **[AI assistants and data definitions](https://narendranathe.github.io/lab/#agent)** · At work I connected an onboarding assistant to business definitions through MCP and built a Claude Code tool that helps engineers check joins. I’m defining metrics and relationships in Databricks AI/BI Genie. The [demo code](https://github.com/narendranathe/narendranathe.github.io/blob/main/lab/agent.mjs) uses sample orders.

## Before ExponentHR

I worked on monitoring and autoscaling at **Missouri S&T**. At **C2FO** I interviewed suppliers and wrote product requirements for an early payment tool. Before that, I used demand forecasts to stock a warehouse at **Udaan** and replaced weekly pricing reports with a live feed at **Zomato**.

[Career timeline](https://narendranathe.github.io/#about) · [Skills and code](https://narendranathe.github.io/#skills) · [Research](https://narendranathe.github.io/#research) · [Writing](https://narendranathe.github.io/writing/)
