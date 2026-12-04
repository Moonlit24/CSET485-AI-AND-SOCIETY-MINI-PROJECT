# ResearchRadar

AI-powered research discovery and intelligence platform.

This repository contains the consolidated Milestone 1–3 release, including abstract-based AI research summarization (the selected scope through Phase 4.1).

## Documentation
- `docs/USER_GUIDE.md` — feature walkthrough and usage instructions
- `docs/PROJECT_REPORT.md` — formal project report organized into three milestones
- `docs/ARCHITECTURE.md` — system architecture
- `docs/MILESTONE_1_FOUNDATION.md` — application foundation
- `docs/MILESTONE_2_DISCOVERY.md` — academic discovery and data pipeline
- `docs/MILESTONE_3_AI_INTELLIGENCE.md` — AI intelligence functionality

## Technology
Next.js, FastAPI, PostgreSQL, pgvector, Sentence Transformers, Docker Compose.

## Setup
1. Copy `.env.example` to `.env` and configure the required values.
2. Run `docker compose build backend frontend`.
3. Run `docker compose up`.
4. Open `http://localhost:3000`.

Do not commit `.env`, API keys, credentials, or local database files.

See `docs/USER_GUIDE.md` for the full walkthrough and known limitations. Backend tests are in `backend/tests/`.
