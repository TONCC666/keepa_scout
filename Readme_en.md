# Amazon Arbitrage Scout

A lightweight AI-powered Amazon arbitrage analysis service built with FastAPI, async SQLAlchemy, Keepa API, and LLM-based natural language querying.

This project allows Amazon sellers to:

- Import ASIN product data from Keepa
- Compute eligibility and ROI metrics
- Query inventory using natural language
- Use a stateful multi-turn AI assistant for arbitrage analysis

---

# Features

## ETL Pipeline

- Reads ASINs + supplier costs from CSV
- Batch fetches product data from Keepa
- Computes:
  - ROI
  - eligibility
  - filter_failed reason
- Performs idempotent upserts into SQLite

---

## Eligibility Engine

Implements all required rules:

| Rule | Description |
|---|---|
| 1 | referral_fee_pct > 0 |
| 2 | sales_rank <= 100000 OR monthly_sold >= 100 |
| 3 | buybox >= 10 |
| 4 | amazon_buybox_pct <= 80 |
| 5 | monthly_sold is null OR monthly_sold >= 100 |

---

## Natural Language Querying

Examples:

- "Show eligible ASINs with ROI over 25%"
- "Top 5 ASINs by ROI"
- "Why is B006JVZXJM not eligible?"
- "Which ASIN is the best opportunity right now?"

The system:

1. Converts NL → SQL using LLM
2. Validates SQL safety
3. Executes query
4. Uses LLM again to summarize grounded results

---

## Stateful Chat

Supports:

- Multi-turn filtering
- Pronoun resolution
- Topic reset
- Persistent user constraints
- Context recovery after out-of-scope questions

---

# Tech Stack

- Python 3.11
- FastAPI
- Async SQLAlchemy
- SQLite
- Keepa Product API
- OpenAI / DeepSeek API

---

# Project Structure

```text
app/
├── main.py
├── api/
│   ├── upc.py
│   ├── eligibility.py
│   ├── ask.py
│   └── chat.py
│
├── db/
│   ├── models.py
│   ├── session.py
│   └── crud.py
│
├── services/
│   ├── keepa_service.py
│   ├── roi_service.py
│   ├── eligibility_service.py
│   ├── llm_service.py
│   ├── sql_guard.py
│   └── chat_memory.py
│
├── prompts/
│   ├── nl_to_sql.txt
│   └── answer_format.txt
│
└── schemas/
    ├── request.py
    └── response.py

etl.py
docker-compose.yml
requirements.txt
README.md
REPORT.md