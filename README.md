# Zomato Data Pipeline

An end-to-end data engineering project simulating a food-delivery company's data stack — from raw files in S3 to two live, AI-powered chat apps for querying the data in plain English.

## Live Demos

- 💬 **Chat with Reviews** — RAG-based semantic search over customer reviews: [(https://zomato-reviews-chat.streamlit.app/)]
- 🧮 **Chat with Data** — Ask a business question, an LLM writes the SQL, Snowflake runs it: [(https://zomato-sql-chat.streamlit.app/)]

## Architecture

```
AWS S3 (raw CSVs)
      │  COPY INTO
      ▼
Snowflake RAW tables
      │  dbt (staging → marts)
      ▼
Snowflake MARTS (dimensions, facts, business marts)
      │
      ├──► OpenAI enrichment (sentiment + topics on reviews) ──► Snowflake AI schema
      │
      └──► Streamlit apps (RAG chat, text-to-SQL chat)

Orchestrated end-to-end by Apache Airflow (Dockerized), running daily:
reload_raw → dbt_build_core → enrich_reviews → dbt_build_ai
```

## What's in this repo

| Folder | Contents |
|---|---|
| `zomato/` | dbt project — staging models, dimension/fact tables, business marts, tests |
| `airflow/` | Dockerized Airflow setup, DAG definition, `docker-compose.yaml` |
| `ai/` | Two Streamlit apps (RAG review search, text-to-SQL) plus the review enrichment script |

## Tech Stack

AWS S3 · Snowflake · dbt · Apache Airflow · Docker · OpenAI API · Streamlit · Python

## Data Model

- **Staging**: cleaned, typed views over raw source tables (restaurants, users, food, menu, orders, order items, reviews)
- **Dimensions**: `dim_customers`, `dim_restaurants`, `dim_date`, `dim_food`
- **Facts**: `fct_orders` (10M+ rows), `fct_order_items` (23M+ rows), both loaded incrementally
- **Marts**: `mart_daily_city_revenue`, `mart_restaurant_performance`, `mart_delivery_sla`, `marts_reviews_insights` (AI-enriched)

All models are tested for uniqueness, not-null constraints, and referential integrity via dbt's built-in test framework.

## Orchestration

A single Airflow DAG (`zomato_batch`) runs daily:

1. **reload_raw** — `COPY INTO` from the S3-backed Snowflake stage into RAW tables
2. **dbt_build_core** — builds all staging and mart models
3. **enrich_reviews** — pulls new reviews, calls OpenAI for sentiment/topic classification, writes results back to Snowflake
4. **dbt_build_ai** — builds the AI-tagged mart (`marts_reviews_insights`) on top of the enriched data

## AI Apps

**RAG review search** (`ai/rag_chat.py`) — embeds reviews with OpenAI, retrieves the most semantically relevant reviews for a question via cosine similarity, and answers using only that retrieved context.

**Text-to-SQL** (`ai/text_to_sql.py`) — an LLM converts a natural-language question into a single, safety-checked `SELECT` query (no writes, no schema changes allowed), executed live against Snowflake marts.

## Running locally

Each subfolder has its own setup:
- `zomato/` — standard dbt project (`dbt run`, `dbt test`, `dbt build`)
- `airflow/` — `docker-compose up -d`, then visit `localhost:8080`
- `ai/` — `pip install -r requirements.txt`, then `streamlit run rag_chat.py` or `streamlit run text_to_sql.py`

All three need Snowflake and OpenAI credentials supplied via environment variables (see `.env.example` if present, or the variables referenced in each script).
