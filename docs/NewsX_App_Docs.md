# NewsX - App Directory Documentation

This document covers the libraries, API calls, and logic of the files located directly in the `app/` directory of the NewsX project.

## Libraries Used
- Built-in: `logging`, `datetime`, `typing`.
- External: `dotenv` (for loading environment variables), `SQLAlchemy` (via database imports).

## API Calls
The files in this directory act as orchestrators and do not make direct external API calls. Instead, they invoke services that make calls to:
- **YouTube API / Transcript API** (via `run_scrapers` and `process_youtube_transcripts`)
- **RSS Feeds** (via `run_scrapers`)
- **OpenAI API** (via `process_digests`)
- **Gmail SMTP** (via `send_digest_email`)
- **PostgreSQL Database** (via `engine` connection creation)

## Module Logic

### 1. `app/daily_runner.py`
**Purpose:** The main orchestrator of the entire daily news aggregation pipeline.
- **Logic (`run_daily_pipeline`):**
  - Instantiates a `results` dictionary to track the process.
  - **[0/5] Database Prep:** Connects to PostgreSQL using `engine` and ensures all SQLAlchemy tables exist.
  - **[1/5] Scraping:** Calls `run_scrapers(hours)` to fetch content from YouTube, OpenAI, and Anthropic sources.
  - **[2/5] Processing Anthropic:** Calls `process_anthropic_markdown()` to convert HTML articles to markdown.
  - **[3/5] Processing YouTube:** Calls `process_youtube_transcripts()` to fetch and process video transcripts.
  - **[4/5] Creating Digests:** Calls `process_digests()` to generate LLM-powered summaries of all processed articles/videos.
  - **[5/5] Emailing:** Calls `send_digest_email(hours, top_n)` to curate the top articles and send a personalized email digest to the user.
  - Returns the pipeline summary and tracks durations and errors via robust error handling and logging.

### 2. `app/runner.py`
**Purpose:** Registers and executes all content scrapers.
- **Logic:**
  - Maintains `SCRAPER_REGISTRY`, a list defining the active scrapers (YouTube, OpenAI, Anthropic), their base classes, and a callback function for saving data.
  - **`_save_youtube_videos`**: Iterates over configured `YOUTUBE_CHANNELS`, fetches the latest videos via `YouTubeScraper`, and bulk-inserts them into the PostgreSQL database via `Repository`.
  - **`_save_rss_articles`**: Generic function used for RSS sources (OpenAI, Anthropic) to fetch articles and bulk-insert them into the database.
  - **`run_scrapers`**: Initializes a `Repository` instance, iterates through `SCRAPER_REGISTRY`, executes their save functions, and collects the results in a dictionary.

### 3. `app/config.py`
**Purpose:** Configuration for specific data sources.
- **Logic:** Hardcodes a list `YOUTUBE_CHANNELS` containing the IDs of channels to scrape (e.g., Matthew Berman's channel).
