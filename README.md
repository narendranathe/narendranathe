# Hi, I’m Narendranath Edara.

Most people call me Naren. I’m a **Data Engineer I at ExponentHR** in the Dallas area. I develop a SQL Server reporting warehouse that serves hundreds of companies and own its releases. I’ve been at ExponentHR since August 2024.

[Portfolio](https://narendranathe.github.io/) · [Résumé (PDF)](https://narendranathe.github.io/static/resume.pdf) · [Email](mailto:edara.narendranath@gmail.com) · [LinkedIn](https://www.linkedin.com/in/narendranathe/) · [Substack](https://narendranathe.substack.com/)

## Where I start when a report looks wrong

A job ran every 30 minutes without an error. The report was months behind. I followed three missing changes from the source to the load history. One job had moved a shared timestamp past records another job still needed. I restored the client’s data, then documented the issue. [Follow the investigation](https://narendranathe.github.io/#systems)

The question I ask next is who else might be affected. When a tester found one client missing a fix, I checked the full maintenance schedule. IT and I had [all 15 affected databases back on schedule in one day](https://narendranathe.github.io/case-studies/postmortems/failed-reload/).

## What I build

- **[A reporting model that preserves history](https://narendranathe.github.io/impact/#rename)** · Rename a code and see how a join can double the total. My SQL rewrite returned identical rows on a test server in 1.4 seconds instead of 66.
- **[Releases and tooling](https://narendranathe.github.io/impact/#measurements)** · In 2026 I ran or coordinated 15 production releases and hotfixes. I also rebuilt the SQL Server copy tool that QA uses to get test databases.
- **[AI assistants and data definitions](https://narendranathe.github.io/lab/#agent)** · At work I connected an onboarding assistant to business definitions through MCP and built a Claude Code tool that helps engineers check joins. I’m defining metrics and relationships in Databricks AI/BI Genie. The linked demo uses sample orders.

## Independent projects you can try

- **[Fraud Score Coverage](https://narendranathe.github.io/#data-platforms)** · A duplicate hides a missing score. I used PostgreSQL and Redis (NoSQL) to track late results and tested a Snowflake SQL view in DuckDB. [Code and tests](https://github.com/narendranathe/fraud-detection-ml-platform/tree/main/projects/score-coverage)
- **[Market data](https://github.com/narendranathe/portfolio-risk-analytics/tree/main/src/streaming)** · A tick arrives three seconds late. My PySpark jobs use Kafka, Spark Structured Streaming and Delta Lake to show why the timestamp matters.
- **[Filing Lens](https://financial-data-lab.narendranath9.chatgpt.site/)** · Pick a date and trace an earnings figure back to the SEC filing available that day. [Metric definitions and retrieval tests](https://github.com/narendranathe/portfolio-risk-analytics/tree/main/projects/filing-lens)

## Before ExponentHR

I worked on monitoring and autoscaling at **Missouri S&T**. At **C2FO** I interviewed suppliers and wrote product requirements for an early payment tool. Before that, I used demand forecasts to stock a warehouse at **Udaan** and replaced weekly pricing reports with a live feed at **Zomato**.

[Career timeline](https://narendranathe.github.io/#about) · [Skills and code](https://narendranathe.github.io/#skills) · [Research](https://narendranathe.github.io/#research) · [Writing](https://narendranathe.github.io/writing/)
