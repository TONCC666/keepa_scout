# REPORT

## Overview

This project implements a lightweight Amazon arbitrage analysis service using:

- FastAPI
- Async SQLAlchemy
- SQLite
- Keepa Product API
- LLM-based NL → SQL querying

The system supports:

- UPC → ASIN lookup
- Eligibility analysis
- ROI computation
- Natural language database querying
- Multi-turn conversational context

---

# Architecture Decisions

The project follows a layered architecture:

```text
API Layer
    ↓
Service Layer
    ↓
Database Layer
```

This separation keeps business logic isolated from transport and persistence concerns.

Main modules:

| Module    | Responsibility          |
| --------- | ----------------------- |
| api/      | HTTP routes             |
| services/ | Business logic          |
| db/       | ORM + database access   |
| prompts/  | LLM prompts             |
| schemas/  | Request/response models |

---

# Database Choice

I chose SQLite because:

* Dataset size is small
* Easy local development
* Zero configuration
* Simplifies Docker startup
* Sufficient for required query volume

The schema is intentionally denormalized because the workload is analytical and read-heavy.

Indexes were added on:

* computed_roi_pct
* eligible
* amazon_buybox_pct

to optimize filtering and ranking queries.

---

# Keepa Integration

The ETL pipeline:

1. Reads ASINs from CSV
2. Batch fetches Keepa product data
3. Extracts relevant fields
4. Computes eligibility and ROI
5. Performs idempotent upserts

Keepa requests are batched to reduce API overhead and satisfy assignment requirements.

One implementation detail was handling incomplete Keepa responses safely.

For example:

```python
fba_fees = product.get("fbaFees") or {}
```

instead of assuming the field always exists.

---

# Eligibility Design

Eligibility logic is implemented as deterministic arithmetic rules rather than LLM reasoning.

This improves:

* reliability
* explainability
* consistency

Each rule produces:

* pass/fail
* threshold
* observed value

The first failed rule is stored in `filter_failed`.

---

# ROI Design

ROI follows the assignment formula exactly.

I intentionally avoided modifying the formula or adding extra assumptions to keep outputs aligned with specification expectations.

---

# LLM Design

The `/ask` endpoint uses a two-stage LLM workflow:

## Step 1 — NL → SQL

The model converts natural language into a SQL query.

Example:

```text
Show eligible ASINs with ROI over 25%
```

↓

```sql
SELECT asin, computed_roi_pct
FROM asins
WHERE eligible = 1
AND computed_roi_pct > 25
ORDER BY computed_roi_pct DESC
```

---

## Step 2 — Grounded Answer Generation

The SQL result rows are passed back to the LLM to generate a natural language response grounded in actual database results.

This prevents hallucinated ASINs or metrics.

---

# SQL Safety

Generated SQL is validated before execution.

Restrictions:

* SELECT only
* single statement only
* no DDL/DML keywords

Blocked keywords include:

* DROP
* DELETE
* UPDATE
* INSERT
* ALTER
* CREATE

Unsafe queries are rejected before execution.

---

# Prompt Iteration

## Initial Prompt (v1)

Initially, the model occasionally generated:

* markdown-wrapped SQL
* explanatory text
* unsafe queries

Example failure:

````sql
```sql
SELECT * FROM asins;
````

````

or:

```sql
DELETE FROM asins
````

---

## Improved Prompt (v2)

I improved the prompt by adding:

```text
Only generate ONE SQLite SELECT query.
No markdown.
No explanation.
```

I also added explicit schema information:

```text
asins(
    asin,
    eligible,
    computed_roi_pct,
    amazon_buybox_pct
)
```

This significantly improved reliability.

---

# Chat Memory Design

The `/chat` endpoint uses structured session state rather than plain conversation history.

Each session stores:

```python
{
  "active_filters": {},
  "sort": None,
  "limit": None,
  "last_result_asins": [],
  "resolved_asin": None,
  "user_constraints": {}
}
```

This allows:

* filter accumulation
* pronoun resolution
* threshold replacement
* topic reset
* persistent user preferences

Example:

```text
Show eligible ASINs
```

↓

```text
Now ROI > 25%
```

inherits the previous eligible filter.

---

# AI Tool Usage Disclosure

I used the following AI-assisted tools during development:

* ChatGPT
* Cursor
* Claude

AI assistance was mainly used for:

* brainstorming architecture
* generating boilerplate
* refining prompts
* reviewing edge cases

Core implementation details, debugging, integration, and final architecture decisions were manually reviewed and modified.

---

# Future Improvements

If given more time, I would add:

* Redis-backed persistent chat memory
* Better semantic parsing for conversational filters
* Automatic Keepa API key rotation on 429/402
* Pagination and cursor-based APIs
* LLM response caching
* Structured query planner for `/chat`
* Hybrid vector + SQL retrieval
* Integration tests and benchmark suite

---

# Conclusion

The final system focuses on:

* reliability
* deterministic business logic
* grounded AI responses
* safe SQL execution
* maintainable architecture

while keeping the implementation lightweight and easy to run locally.

