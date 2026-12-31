# Ndifreke Ekanem

Data scientist moving into data engineering. I take messy payment and on-chain data and turn it into something people can query, trust and act on.

Open to remote data science, data engineering and analytics roles.

**[See my full portfolio](https://ndifrekeekanem.github.io/)**

## What I have built

**[BlocRA](https://github.com/Blocra-HQ)** ([live app](https://blocra-app.vercel.app))
Indexes Stellar ledgers so anyone can query them with SQL, build dashboards and pull contract reports. Won Best Infrastructure Tooling at the Buidlathon.

**[Stellar Insights](https://github.com/Ndifreke000/stellar-insights)**
Tells payout apps whether a Stellar payment corridor is healthy enough to pay on right now. Rust API, Next.js app, TypeScript and Python SDKs. Open source, 226 forks.

**[AML Detection Pipeline](https://github.com/Ndifreke000/aml-detection-pipeline)**
Finds money laundering patterns in 5 million synthetic bank payments. On days it had never seen, 99 of its top 100 alerts were laundering. Python, SQL, DuckDB, dbt, XGBoost.

**Open source**
[More than 240 pull requests merged](https://github.com/search?q=author%3ANdifreke000+type%3Apr+is%3Amerged+-user%3ANdifreke000&type=pullrequests) into over 80 projects run by other people, mostly Rust and TypeScript.

## Five merged pull requests in data work

All five are open source projects run by other people. The issues came from the Drips Wave programme. [See each one before and after](https://ndifrekeekanem.github.io/#pulls).

| Project | What I did |
|---|---|
| [StellarSwipe](https://github.com/AgesEmpire/StellarSwipe-Backends/pull/1393) | Made a long re-index job save its place after every batch, so a crash does not send it back to the start. It also reports every record that failed, and stops one event sending two notifications. |
| [VaultDAO](https://github.com/NovaGrids/VaultDAO/pull/111) | Built spending forecasts with a likely range, and alerts for unusual amounts, busy periods and new recipients. |
| [Boxmeout](https://github.com/Netwalls/BOXMEOUT_STELLA/pull/32) | Designed the first Postgres database: 12 tables, transactions that undo themselves on failure, and 38 tests. |
| [PrediFi](https://github.com/Web3Novalabs/predifi/pull/1416) | Added Postgres tables and indexes for faster queries, and a payout step that cannot pay the same reward twice. |
| [Xelma](https://github.com/TevaLabs/Xelma-Blockchain/pull/55) | Made the system check incoming price data, and reject it when it is more than 5 minutes old or belongs to the wrong round. |

## What I am building now

**[Fraud Scoring API](https://github.com/Ndifreke000/fraud-scoring-api)**
A prototype that scores digital payments with rules and explains each score. The models are not trained yet. Python and FastAPI.

## Tools

- **I use:** SQL, Python, Rust, TypeScript, Dune
- **I am learning in public:** dbt, Airflow, BigQuery, Terraform, Neo4j ([learning log](https://github.com/Ndifreke000/data-engineering-journey))

## Find me

[LinkedIn](https://www.linkedin.com/in/ndifreke-ekanem3101) | [X](https://x.com/Ndii_Ekanem) | [Dune](https://dune.com/ndii) | [Portfolio](https://ndifrekeekanem.github.io/)
