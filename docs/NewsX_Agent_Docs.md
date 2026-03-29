# NewsX - Agent Directory Documentation

This document covers the libraries, API calls, and logic of the files in the `app/agent/` directory.

## Libraries Used
- `openai`: To initialize and interact with the OpenAI API.
- `pydantic`: For defining structured data schemas (`BaseModel`, `Field`) to parse the LLM's responses.
- Built-in: `os`, `abc`, `typing`.

## API Calls
All agents defined in this directory make direct calls to the **OpenAI API** (`client.responses.parse`) using structured outputs to ensure the response adheres to predefined Pydantic models. Models used: `gpt-4.1` (in curator agent) and `gpt-4o-mini` (in digest and email agents).

## Module Logic

### 1. `base.py`
**Purpose:** Defines the abstract base class `BaseAgent` for all LLM agents.
- **Logic:** Loads environment variables and initializes the OpenAI `client` with the API key. Stores the specified `model` name.

### 2. `curator_agent.py`
**Purpose:** Ranks generated digests based on the user's personal profile (interests, background, expertise).
- **Core Models:** `RankedArticle`, `RankedDigestList` (Pydantic schema for scoring).
- **Logic:**
  - Instantiates with the `gpt-4.1` model and the user's profile.
  - `_build_system_prompt()` constructs the dynamic system prompt injecting user interests and preferences.
  - `rank_digests()` takes a list of digests, constructs a prompt string from them, and calls the OpenAI API to rank the articles (1 to N) and score them (0.0 to 10.0) with reasoning.

### 3. `digest_agent.py`
**Purpose:** Summarizes full articles or video transcripts into concise, 2-3 sentence digests.
- **Core Models:** `DigestOutput` (Title and Summary).
- **Logic:** 
  - Uses `gpt-4o-mini` with a focused system prompt.
  - `generate_digest()` takes the title, content (truncated to 8000 chars), and article type, and asks the LLM to provide a compelling headline and short summary highlighting actionable insights.

### 4. `email_agent.py`
**Purpose:** Generates a personalized HTML/Markdown email introduction and curates the final top N articles.
- **Core Models:** `EmailIntroduction`, `EmailDigest`.
- **Logic:**
  - Uses `gpt-4o-mini`.
  - `generate_introduction()` maps the top 10 ranked articles to a short preview and calls OpenAI to generate a friendly greeting and a 2-3 sentence introduction. Includes a fallback if the API fails.
  - `create_email_digest_response()` formats the entire list of articles and the introduction into an overarching `EmailDigestResponse` object, and provides a utility `to_markdown()` method to format the email body.
