# NewsX - Scrapers Directory Documentation

This document covers the libraries, API calls, and logic of the files in the `app/scrapers/` directory.

## Libraries Used
- `feedparser`: To parse standard RSS/XML feeds.
- `requests`: To make HTTP GET requests to fetch raw HTML pages.
- `html_to_markdown`: To convert scraped HTML blog posts into readable Markdown text.
- `youtube_transcript_api`: To programmatically download transcripts for a given YouTube Video ID.
- `pydantic`: For defining data structures (`BaseModel`).
- Built-in: `datetime`, `typing`, `abc`, `os`.

## API Calls
- **Anthropic Blog RSS:** Fetches updates from hosted Anthropic XML feeds on GitHub.
- **OpenAI Blog RSS:** Fetches updates from `https://openai.com/news/rss.xml`.
- **YouTube RSS:** Fetches video metadata using `https://www.youtube.com/feeds/videos.xml?channel_id={channel_id}`.
- **YouTube Transcripts API:** Uses an unofficial abstraction layer to download the closed captions/transcripts from YouTube. Optionally routes traffic through Webshare Proxy (if `WEBSHARE_USERNAME` and `WEBSHARE_PASSWORD` are configured).
- **General HTTP (Anthropic scraper):** Fetches the actual web page HTML once a new RSS URL is identified.

## Module Logic

### 1. `base.py`
**Purpose:** Defines the abstract `BaseScraper` for RSS feed scraping.
- **Core Models:** `Article` (contains URL, title, description, GUID, timestamp, category).
- **Logic:**
  - `get_articles(hours)`: Reads `self.rss_urls` (defined by subclasses), downloads and parses the feeds using `feedparser`, and yields all unique articles published within the last N hours.

### 2. `anthropic.py`
**Purpose:** Scrapes articles related to Anthropic.
- **Logic:**
  - Inherits from `BaseScraper`.
  - Defines `rss_urls` pointing to raw XML feeds containing Anthropic news, research, and engineering.
  - `url_to_markdown(url)`: Adds specific functionality to take an Anthropic article URL, fetch its HTML payload with `requests`, and use `html_to_markdown` to extract core text from the webpage.

### 3. `openai.py`
**Purpose:** Scrapes the latest OpenAI announcements.
- **Logic:**
  - Inherits from `BaseScraper`.
  - Defines `rss_urls` pointing to the official OpenAI RSS feed.
  - Simply maps RSS items to the common `OpenAIArticle` schema.

### 4. `youtube.py`
**Purpose:** Scrapes the latest YouTube videos from specific channels and extracts their transcripts.
- **Core Models:** `Transcript`, `ChannelVideo`.
- **Logic:**
  - Does NOT inherit from `BaseScraper`, but implements a custom `scrape_channel` method.
  - Initialization (`__init__`): Configures proxy authentication via Webshare if environment variables exist (to bypass YouTube IP bans when fetching transcripts frequently).
  - `get_latest_videos(channel_id, hours)`: Retrieves channel metadata via YouTube's public XML feed. Skips "shorts".
  - `get_transcript(video_id)`: Uses `YouTubeTranscriptApi` to download spoken dialogue for a video.
  - `scrape_channel()` encapsulates both retrieving video metadata and subsequently downloading the full transcript for each new video.
