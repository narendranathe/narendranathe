# Hi, I’m Narendranath Edara.

I’m a data engineer at ExponentHR and I live in Plano, Texas. I look after the pipelines behind our reports, work with the people who use them and help get things running again when a load fails.

[Portfolio](https://narendranathe.github.io/) · [Résumé (PDF)](https://narendranathe.github.io/static/resume.pdf) · [Email](mailto:edara.narendranath@gmail.com) · [LinkedIn](https://www.linkedin.com/in/narendranathe/) · [Substack](https://narendranathe.substack.com/)

## How I got here

I used to be the person waiting for a report. At Zomato, I worked with restaurant owners and replaced a weekly pricing report with a live feed. Later, at Udaan, my team used demand forecasts to decide what to buy for a new warehouse in Nashik.

During graduate school I interviewed suppliers at C2FO about withdrawing early payment offers. I went on to work as a data engineer at Missouri S&T, where I tuned alerts for university services and coauthored a [paper on what museum visitors wrote in their reviews](https://doi.org/10.1080/10495142.2025.2525123).

## What I work on now

At ExponentHR, our reports needed fresh data every 15 minutes. A full reload took 30. I switched to SQL Server change data capture, made it safe to replay a batch and checked the results against the full load. Refreshes now finish in under eight minutes and compute costs fell 67%.

I also manage database releases. I automated deployments in Azure DevOps and worked with QA, IT and business owners to bring the release cycle down from three months to 14 days. I wrote about [the weekend a transaction log filled up and which loads we had to run again](https://narendranathe.github.io/case-studies/postmortems/failed-reload/).

Lately I’ve been working on how AI assistants interpret our data. I connected an employee assistant to business definitions through MCP and built a tool that gives Claude Code the keys and relationships behind our tables. [Try a small example](https://narendranathe.github.io/lab/#agent) where a perfectly ordinary join adds $320 to a sales report.

## A few things I’ve built outside work

- **[Filing Lens](https://financial-data-lab.narendranath9.chatgpt.site/)** shows why NVIDIA reported two different earnings figures for the same year. Move the date to see which SEC filing was available then. [Code and tests](https://github.com/narendranathe/portfolio-risk-analytics/tree/main/projects/filing-lens)
- **[Settlement Control](https://financial-data-lab.narendranath9.chatgpt.site/?view=settlement)** follows a simulated payout to two shops. The total is right, but one shop is short $140. [Code and tests](https://github.com/narendranathe/fraud-detection-ml-platform/tree/main/projects/settlement-control)
- **[Feed Watch](https://narendranathe.github.io/case-studies/#lstm)** started with a failed experiment. Four forecasts missed all six late updates in my test. I added a separate check for a feed that goes quiet. [Code and tests](https://github.com/narendranathe/portfolio-risk-analytics/tree/main/projects/feed-watch)

[See all six demos](https://narendranathe.github.io/#projects) · [Read my engineering notes](https://narendranathe.github.io/writing/) · [Get in touch](mailto:edara.narendranath@gmail.com)
