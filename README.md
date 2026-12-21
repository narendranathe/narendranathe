# Narendranath Edara

**Data Engineer · Reliable data platforms and applied AI · Plano, Texas**

[Portfolio](https://narendranathe.github.io/) · [Résumé](https://narendranathe.github.io/static/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/narendranathe/) · [Email](mailto:edara.narendranath@gmail.com)

I own reporting pipelines from the first change in a source database through the release that puts a metric in front of a user. My first questions are practical. What does one row mean? Can we replay a failed load safely? Who decides whether the result is ready?

## What I’ve owned in production

| Engineering decision | How I handled it | Result |
| --- | --- | --- |
| Meet a 15-minute refresh target | Replaced full reloads with SQL Server change data capture and idempotent merges at ExponentHR. Reconciled incremental results against full loads. | Refresh time fell from 30 minutes to under 8. Compute cost fell 67%. |
| Make releases repeatable | Took ownership of database CI/CD after eight releases. Automated deployments in Azure DevOps and coordinated sign-off with QA, IT and business owners. | Release cycles went from three months to 14 days. |
| Recover before reporting reopened | Coordinated a phased rebuild with IT after 15 databases missed maintenance. | Reporting was restored 90 minutes before the window closed. [Incident review](https://narendranathe.github.io/case-studies/postmortems/failed-reload/) |
| Match capacity to demand | At Missouri S&T, moved workloads from a fixed Azure Kubernetes Service cluster to autoscaling. | The cluster ran on 4–8 nodes, down from 20 fixed nodes. |

I also build the semantic models that sit between source systems and users. At ExponentHR, I integrated Model Context Protocol into employee self-service. For developers, I built a Claude Code tool that exposes table keys and relationships so they can catch joins that double-count a measure.

## Independent finance projects

### [Filing Lens](https://financial-data-lab.narendranath9.chatgpt.site/) · Equity research

NVIDIA reported two different diluted earnings figures for the same fiscal year. Change the cutoff date to see which one an analyst could use. A classifier maps the question to a metric, an ontology constrains the calculation, and each answer links to the SEC filing. An early cutoff returns a hold.

[Code and architecture](https://github.com/narendranathe/portfolio-risk-analytics/tree/main/projects/filing-lens) · [46 checks and live tests](https://github.com/narendranathe/portfolio-risk-analytics/actions/runs/50835258877) · [Watch 22 seconds](https://narendranathe.github.io/static/demos/filings.mp4)

### [Settlement Control](https://financial-data-lab.narendranath9.chatgpt.site/?view=settlement) · Payments operations

The batch total matches, but one merchant is $140 short. Inspect the simulated ledger and test a conflicting retry. I checked five JavaScript scenarios against a separate SQLite implementation and measured batch processing on 100,000 synthetic events.

[Code and architecture](https://github.com/narendranathe/fraud-detection-ml-platform/tree/main/projects/settlement-control) · [Test run](https://github.com/narendranathe/fraud-detection-ml-platform/actions/runs/50834905598) · [Watch 22 seconds](https://narendranathe.github.io/static/demos/settlement.mp4)

### [Feed Watch](https://github.com/narendranathe/portfolio-risk-analytics/tree/main/projects/feed-watch) · Market data reliability

On simulated market ticks, four forecasts missed all six late records in the holdout. I separated prediction from the decision to flag a stale feed. [Compare the models](https://narendranathe.github.io/lab/#lstm) · [Review the decision](https://narendranathe.github.io/case-studies/#lstm)

## How I evaluate AI systems

I use small reproducible tests to expose failure modes. [The data quality agent](https://narendranathe.github.io/lab/#agent) investigates a duplicated join. [The retrieval benchmark](https://narendranathe.github.io/lab/#context) shows when a tighter token budget discards required sources. My [peer-reviewed NLP work](https://doi.org/10.1080/10495142.2025.2525123) compares sentiment scores with people’s ratings.

Earlier, I wrote product requirements for a supplier payment workflow at C2FO and worked in operations and analytics at Udaan and Zomato. That background shapes how I design data products. The people who use a result need to know when they can act on it and how to investigate an exception.

**Tools I work with** · Python, SQL, SQL Server, Microsoft Fabric, Power BI, Azure DevOps, Spark, Kafka, Delta Lake, Kubernetes and MCP.
