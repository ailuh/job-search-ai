# AI Job Search Assistant

Production AI-powered job search assistant for automated resume matching and personalized job discovery.

The system aggregates job postings from multiple sources, evaluates them against user resumes using LLMs, generates concise summaries and tailored cover letters, and delivers results via a Telegram bot. Designed as a cost-efficient, production-ready applied AI system with active users and monetization.


## What It Does

- Aggregates job postings from multiple sources (Telegram channels, APIs)
- Parses resumes using LLM-based document parsing
- Generates structured tags for targeted job search
- Filters and ranks jobs using multi-stage LLM evaluation
- Produces concise summaries and personalized cover letters
- Delivers real-time notifications via Telegram

The platform automates the full job search workflow end-to-end, from data ingestion to personalized output.


## Architecture Overview

The system is built as a single orchestrated backend with asynchronous processing:

- Deterministic filtering (language, keywords, subscription rules) before any LLM calls
- Multi-stage LLM evaluation for relevance and matching quality
- Background processing to keep the bot responsive
- Centralized job storage with deduplication across users
- Session-aware matching to avoid repeated evaluations

The architecture prioritizes simplicity, observability, and cost efficiency over unnecessary complexity.


## Cost-Aware LLM Design

LLM usage is intentionally minimized by design:

- The majority of jobs are filtered without AI involvement
- LLM calls are only triggered for relevant matches
- Rejected matches are cached to prevent re-evaluation
- Cover letters are generated only for confirmed matches

This approach keeps LLM usage predictable and scalable in production.



## Tech Stack

- **Language:** Python
- **Backend:** FastAPI
- **LLM:** Google Gemini
- **Document Parsing:** LlamaParse
- **Async Processing:** asyncio
- **Bot Platform:** Telegram
- **Database:** SQLite
- **Scheduling:** APScheduler
- **Deployment:** Docker


## Status

**Production.**  
Deployed and serving users with active monetization.

Source code is private due to ongoing product development and monetization plans.  
Happy to discuss architecture and design decisions during interviews.
