# NewsX - Root Directory Documentation

This document covers the libraries, API calls, and logic of the root-level files in the NewsX project.

## Libraries & Tech Stack (from pyproject.toml)
The project is built using Python 3.12+ and managed with `uv`. Key dependencies include:
- `feedparser`: Over parsing RSS feeds.
- `html-to-markdown`, `markdown`: For HTML to Markdown conversion.
- `openai`: For interacting with OpenAI API (LLM processing).
- `psycopg2-binary`, `sqlalchemy`: For PostgreSQL database interaction and ORM.
- `pydantic`: For data validation.
- `python-dotenv`: For loading environment variables.
- `requests`: For making HTTP requests.
- `youtube-transcript-api`: For extracting transcripts from YouTube videos.

## API Calls
- The root files themselves don't make explicit API calls, but they set up the environment required for the application to make calls to:
  - **OpenAI API**
  - **YouTube Transcripts API**
  - **Anthropic / OpenAI RSS feeds**
  - **Gmail SMTP endpoint**

## Module Logic

### 1. `main.py`
**Purpose:** Entry point for the application pipeline.
- **Logic:** 
  - Imports `run_daily_pipeline` from `app.daily_runner`.
  - Parses command-line arguments `hours` (default: 24) and `top_n` (default: 10).
  - Executes `run_daily_pipeline(hours, top_n)`.
  - Exits with an OS exit code based on the success of the pipeline.

### 2. `pyproject.toml`
**Purpose:** Project configuration and dependency management.
- **Logic:** Declares project metadata (name, version, description), Python version requirements (>=3.12), core dependencies, and development dependencies (like `ipykernel`).
