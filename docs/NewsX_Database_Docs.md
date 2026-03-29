# NewsX - Database Directory Documentation

This document covers the libraries, API calls, and logic of the files in the `app/database/` directory.

## Libraries Used
- `sqlalchemy`: Core ORM for interacting with the database (`create_engine`, `sessionmaker`, `Column`, `String`, `DateTime`, `Text`, `declarative_base`).
- `dotenv`: For loading environment variables regarding DB connections.
- Built-in: `os`, `datetime`.

## API Calls
There are no external web HTTP API calls. These files interact directly with the **PostgreSQL Database** through SQLAlchemy engines over a TCP connection.

## Module Logic

### 1. `connection.py`
**Purpose:** Handles environment reading and establishes the connection to PostgreSQL.
- **Logic:**
  - Reads `DATABASE_URL` or builds it from individual postges env vars.
  - Corrects `postgres://` to `postgresql://` (common for Render.com databases).
  - Determines if the environment is LOCAL or PRODUCTION.
  - Exposes `engine` (the SQLAlchemy connections pool) and `get_session()` (a generator for `SessionLocal`) for database transactions.

### 2. `models.py`
**Purpose:** Defines the SQLAlchemy ORM schema.
- **Logic:** Contains classes inheriting from `declarative_base()`:
  - `YouTubeVideo`: Stores `video_id` (PK), title, URL, channel, description, and transcript.
  - `OpenAIArticle`: Stores RSS elements (guid, title, url, description).
  - `AnthropicArticle`: Stores RSS elements plus a `markdown` column for processed content.
  - `Digest`: Stores the summarized output of any scraped article (`article_type`, `article_id`, title, summary, `sent_at` timestamp).

### 3. `repository.py`
**Purpose:** Centralizes all database read/write queries via a `Repository` class.
- **Logic:**
  - Provides `create_*` and `bulk_create_*` methods for YouTube, OpenAI, and Anthropic articles efficiently inserting non-duplicate records.
  - Contains fetchers like `get_anthropic_articles_without_markdown()` and `get_youtube_videos_without_transcript()` to power the processing pipelines.
  - `get_articles_without_digest()` joins/aggregates unprocessed rows from all three source tables into a generic `dict` format for the `digest_agent` to consume.
  - `create_digest()`, `get_recent_digests()`, and `mark_digests_as_sent()` manage the lifecycle of digested articles, ensuring we don't email the user the same articles twice.
