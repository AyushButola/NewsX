# NewsX - Services Directory Documentation

This document covers the libraries, API calls, and logic of the files in the `app/services/` directory.

## Libraries Used
- `smtplib`, `email.mime`: Standard Python libraries for constructing and sending emails.
- `markdown`: To convert Markdown-formatted text into HTML strings for the email body.
- `dotenv`: To access email credentials safely.
- `logging`: heavily utilized across all services to display process logs.
- Built-in: `typing`, `abc`, `os`, `html`.

## API Calls
- **Gmail SMTP (Port 465 SSL)**: `email.py` uses `smtplib.SMTP_SSL("smtp.gmail.com", 465)` to send out the final personalized daily digest email.
- This directory wraps the logic of *other* directories, so indirectly, it invokes the OpenAI API (through the `agent/` classes) and YouTube Transcript API / RSS feeds (through the `scrapers/` classes).

## Module Logic

### 1. `base.py`
**Purpose:** Defines `BaseProcessService`, an abstract class ensuring every processing step acts uniformly.
- **Logic:**
  - Standardizes the `process(limit)` workflow: `get_items_to_process()` -> `process_item(item)` -> `save_result(item, result)`.
  - Maintains detailed logging for successes and failures tracking exact IDs and titles of what's being processed.

### 2. `process_anthropic.py`
**Purpose:** Converts raw Anthropic HTML blog posts to Markdown format.
- **Logic:** Instantiates `AnthropicScraper`. Unprocessed articles are fetched from the database, converted to markdown format using the scraper's native method `url_to_markdown()`, and then the result is saved back to the database.

### 3. `process_youtube.py`
**Purpose:** Fetches transcripts for recently scraped YouTube videos.
- **Logic:** Instantiates `YouTubeScraper`. Unprocessed videos (without transcripts) are fetched. The scraper accesses the transcript API; if a transcript is unavailable, the video is marked with the special flag `__UNAVAILABLE__` in the database to prevent repetitive failed scraping attempts.

### 4. `process_digest.py`
**Purpose:** Generates 2-3 sentence summaries for all raw content.
- **Logic:** Instantiates `DigestAgent`. Queries the database for all content pieces (from any source) that lack a corresponding digest. Sends them individually to the LLM agent to be summarized, then saves the generated summary, title, and article type to the database as a `Digest` row.

### 5. `process_curator.py`
**Purpose:** Filters and ranks the generated digests according to the user's profile.
- **Logic:** Specifically pulls `recent_digests` (defaults to last 24h), logs the current `USER_PROFILE`, and yields them to the `CuratorAgent`. Logs out the final sorted list of items locally with their relevance reasoning score.

### 6. `process_email.py`
**Purpose:** Orchestrates the final curation phase and constructs the email payload.
- **Logic:** First forces the curation step, taking the top Top-N (`top_n`, defaults to 10) articles. It instantiates the `EmailAgent` to generate an LLM-crafted HTML/Markdown introduction. It then combines the introduction, the Top-N articles, and passes them to `send_email`. Finally, it marks all sent digests as "sent" in the DB.

### 7. `email.py`
**Purpose:** Pure utility for email drafting and connection handling.
- **Logic:**
  - `send_email()`: Composes a dual-format email (`MIMEMultipart("alternative")`) with a fallback plaintext body and a styled HTML body. Signs into Gmail via SMTP explicitly using OS env vars (`MY_EMAIL`, `APP_PASSWORD`), and transmits the packet.
  - `digest_to_html()`: Provides the inline CSS formatting for styling the raw markdown into a clean, modern readable HTML template prior to sending.
