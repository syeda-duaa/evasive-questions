# Evasive Questions

NLP research project: detecting **evasive answers** in Reddit Q&A threads. This repository holds the scraper scaffolding for building the dataset.

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="status" src="https://img.shields.io/badge/status-scaffolding-e0a12e?style=flat-square">
  <img alt="manuscript" src="https://img.shields.io/badge/manuscript-in%20progress-0f766e?style=flat-square">
  <a href="https://github.com/syeda-duaa/evasive-questions/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green?style=flat-square"></a>
</p>

> **Status, stated plainly:** the directory structure and the `.gitignore` are committed; the source files are currently empty stubs. There is a manuscript in progress. There are **no results and no numeric metrics yet** — I would rather leave this page thin than invent numbers for it.

## The question this is trying to answer

In Q&A threads, an answer can be technically on-topic while still not answering the question. It restates the question, gives a conditional, pivots to a tangential point, or answers a nearby question instead. That behaviour is **evasive answering**, and it is not the same as a wrong answer.

A model that detects it could surface unhelpful answers, or flag them for a moderator. The hard part is that evasion is often a matter of degree and depends on what was asked.

## Planned pipeline

```mermaid
flowchart TD
  A[Reddit Q&A threads] --> B[reddit_client<br/>scrape threads and answers]
  B --> C[data_validator<br/>schema and quality checks]
  C --> D[data/raw]
  D --> E[Labelling<br/>evasive vs direct]
  E --> F[data/processed]
  F --> G[Classifier]

  subgraph status["Current state"]
    direction TB
    S1[stubs committed] --> S2[no data collected yet]
    S2 --> S3[no model, no metrics]
  end

  style S3 fill:#9a3412,color:#fff
  style G fill:#0f766e,color:#fff
```

## Repository layout

```
evasive-questions/
├── config/scraping_config.py     # scrape parameters        (stub)
├── scripts/run_scraper.py        # entry point              (stub)
├── src/scraper/reddit_client.py  # Reddit API wrapper       (stub)
├── src/scraper/data_validator.py # quality checks           (stub)
├── src/utils/logging_config.py   # logging setup            (stub)
├── data/raw/                     # git-tracked via .gitkeep
└── data/processed/
```

`.gitignore` excludes `.env`, `data/raw/*`, `data/processed/*`, `__pycache__`, `*.pyc`, `*.log` — scraped data and credentials stay out of the repository.

## Design choices already made

**Credentials from the environment, never from the repo.** Reddit API keys and client secrets go in `.env`, which is ignored. A scraper that hard-codes a secret is the single most common way these projects leak.

**Raw and processed data are separate directories.** Raw scrapes should be reproducible from config; processed data should be regenerable from raw. Mixing them makes both untraceable.

**A validation step exists before anything is used.** Scraped text is messy — deleted comments, archived threads, edited answers, bots. `data_validator` is there so the downstream steps can assume a shape.

## Honest status

- No dataset is committed, so the pipeline cannot be run end-to-end right now.
- No classifier has been trained, so there are no metrics to report.
- The manuscript is **in progress**. There is no results section to point at yet.

I'll fill this README in with real numbers when there are real numbers.

## Author

[Syeda Dua Bukhari](https://github.com/syeda-duaa) — [portfolio](https://syeda-duaa.github.io) · [LinkedIn](https://www.linkedin.com/in/syeda-duaa-bukhari-783911352/)
