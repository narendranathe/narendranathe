# Hi, I’m Naren.

I build AI agents for financial data. My favorite test so far is a payment batch that balances to the cent while one shop is still $140 short.

[Portfolio](https://narendranathe.github.io/) · [Résumé (PDF)](https://narendranathe.github.io/static/resume.pdf) · [Email](mailto:edara.narendranath@gmail.com) · [LinkedIn](https://www.linkedin.com/in/narendranathe/) · [Substack](https://narendranathe.substack.com/)

## What did the agent miss?

I gave Qwen four read-only tools and a synthetic ledger. On the first attempt it checked the batch total and the fraud scores, then stopped. It hadn’t checked who got paid. I kept that run because it shows why I put a separate verifier between the model and the decision.

**[Replay Qwen and test another batch](https://narendranathe.github.io/#investigate)** · [Watch the two attempts · 24s](https://narendranathe.github.io/static/demos/planner.mp4) · [Read the code](https://github.com/narendranathe/narendranathe.github.io/tree/main/trace)

[![Settlement agent tracing a $140 underpayment in a synthetic ledger](https://narendranathe.github.io/static/demos/trace.jpg)](https://narendranathe.github.io/#trace)

I rewrote the task and tool descriptions. Qwen then requested all four reads, even when I reversed the order of the choices. I tried keeping the dollar amounts and IDs in the verifier. The prompt went from **595 to 456 input tokens** across four calls with the same result on that batch. [Compare the six recorded runs](https://narendranathe.github.io/#model).

The live browser version uses a decision tree with the same tools. You can change the amount, remove a score, or ask it to move money. [See all 15 regression cases](https://narendranathe.github.io/#evaluation).

## Other work with agents

- [Filing Lens](https://financial-data-lab.narendranath9.chatgpt.site/) gives an agent access to SEC facts through [MCP tools](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/projects/filing-lens/ops/tools_server.py). Try moving the research date across a stock split.
- I built [repo-context-hooks](https://github.com/narendranathe/repo-context-hooks) so coding assistants could pick up a previous session. Five Claude agents reviewed the same change. [Here’s how I checked their findings](https://narendranathe.github.io/content/posts/repo-context-hooks-supply-chain.html).
- I tested [which source disappears when I trim a prompt](https://narendranathe.github.io/#budget) and [what a KV cache can reuse after an edit](https://narendranathe.github.io/lab/#kv).

## Financial data projects

[Walk through four engineering decisions](https://narendranathe.github.io/case-studies/). Start with a [shop that’s short $140](https://narendranathe.github.io/case-studies/payments/) or [an assistant with two different revenue totals](https://narendranathe.github.io/case-studies/agent/). Each example includes the tradeoffs, a cost estimate you can change and a way to reproduce the result.

| Open a project | What I wanted to find out | Source and tests |
| --- | --- | --- |
| [Filing Lens](https://github.com/narendranathe/portfolio-risk-analytics/tree/main/projects/filing-lens) | [Could an analyst have known this number on that date?](https://narendranathe.github.io/case-studies/filing-lens/) | [SEC retrieval](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/projects/filing-lens/engine.mjs) · [Tests](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/projects/filing-lens/tests.mjs) · [Run](https://github.com/narendranathe/portfolio-risk-analytics/actions/runs/51125649071) |
| [Fraud Score Coverage](https://github.com/narendranathe/fraud-detection-ml-platform/tree/main/projects/score-coverage) | [How can 50 receipts leave one of 50 transactions unscored?](https://narendranathe.github.io/#data-platforms) | [PostgreSQL](https://github.com/narendranathe/fraud-detection-ml-platform/blob/main/projects/score-coverage/coverage.sql) · [Redis test](https://github.com/narendranathe/fraud-detection-ml-platform/blob/main/projects/score-coverage/integration.py) · [Run](https://github.com/narendranathe/fraud-detection-ml-platform/actions/runs/50949722247) |
| [Portfolio Risk Analytics](https://github.com/narendranathe/portfolio-risk-analytics/tree/main/src/streaming) | [Where does Spark count a trade that arrives three seconds late?](https://narendranathe.github.io/case-studies/market-data/) | [PySpark](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/src/streaming/spark_kafka_consumer.py) · [Replay](https://github.com/narendranathe/portfolio-risk-analytics/blob/main/tests/test_market_windows.py) · [Run](https://github.com/narendranathe/portfolio-risk-analytics/actions/runs/51130200939) |

**[Browse all project code, tests and commits](https://github.com/narendranathe/narendranathe.github.io/blob/main/PROJECTS.md)** · [Try Filing Lens](https://financial-data-lab.narendranath9.chatgpt.site/) · [Replay a late score](https://narendranathe.github.io/#data-platforms)

## What I own at work

I’m Narendranath Edara, a Data Engineer I at ExponentHR in the Dallas area. I coordinate warehouse releases across seven repositories. I connected an onboarding assistant to business definitions through MCP and built a Claude Code tool that helps engineers check joins. I’m now defining metrics and relationships in Databricks AI/BI Genie.

A job ran every 30 minutes without an error. The report was months behind. I followed three missing changes from the source to the load history. One job had moved a shared timestamp past records another job still needed. I restored the client’s data, then documented the issue. [Follow the investigation](https://narendranathe.github.io/#systems)

The question I ask next is who else might be affected. When a tester found one client missing a fix, I checked the full maintenance schedule. IT and I had [all 15 affected databases back on schedule in one day](https://narendranathe.github.io/case-studies/postmortems/failed-reload/).

### Releases and query performance

- **[A reporting model that preserves history](https://narendranathe.github.io/impact/#rename)** · Rename a code and see how a join can double the total. Try the [sample SQL](https://github.com/narendranathe/narendranathe.github.io/blob/main/impact/history.sql). At work, my SQL rewrite returned identical rows on a test server in 1.4 seconds instead of 66.
- **[Releases and tooling](https://narendranathe.github.io/impact/#measurements)** · In 2026 I ran or coordinated 15 production releases and hotfixes. I also rebuilt the SQL Server copy tool that QA uses to get test databases.

## Before ExponentHR

I worked on monitoring and autoscaling at **Missouri S&T**. At **C2FO** I interviewed suppliers and wrote product requirements for an early payment tool. Before that, I used demand forecasts to stock a warehouse at **Udaan** and replaced weekly pricing reports with a live feed at **Zomato**.

[Career timeline](https://narendranathe.github.io/#about) · [Skills and code](https://narendranathe.github.io/#skills) · [Research](https://narendranathe.github.io/#research) · [Writing](https://narendranathe.github.io/writing/)

Outside work I shoot street photos.
