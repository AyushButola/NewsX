# NewsX - Profiles Directory Documentation

This document covers the libraries, API calls, and logic of the files in the `app/profiles/` directory.

## Libraries Used
- None (pure Python dictionary).

## API Calls
- No API calls are made from this directory.

## Module Logic

### 1. `user_profile.py`
**Purpose:** Defines the target user's persona to guide the LLM curation and email generation agents.
- **Logic:** Exports a constant dictionary `USER_PROFILE` containing:
  - `name`, `title`, and `background` strings to establish the user's identity.
  - An `interests` list containing topics like "Large Language Models", "RAG systems", "AI safety", and "Production AI systems".
  - A `preferences` dictionary ensuring the LLM focuses on technical depth and practical applications rather than marketing hype.
  - An `expertise_level` string (e.g., "Advanced").
