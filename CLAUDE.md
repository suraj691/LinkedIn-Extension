# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Chrome Extension (Manifest V3) + FastAPI backend that analyzes LinkedIn profiles and matches them against job descriptions using OpenAI. The extension scrapes LinkedIn DOM data and sends it to the backend, which calls OpenAI to return structured JSON analysis.

## Running the Backend

```bash
# Local development (from repo root)
cd backend
pip install -r requirements.txt
cp .env.example .env   # then fill in OPENAI_API_KEY
uvicorn backend.main:app --reload --port 8000

# Docker
docker-compose up --build
```

The API runs at `http://localhost:8000`. Health check: `GET /health`.

## Environment Configuration

`backend/.env` (copy from `backend/.env.example`):
```
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini   # default; override to use a different model
```

Config is loaded in [backend/config.py](backend/config.py) via `python-dotenv`.

## Loading the Chrome Extension

1. Open `chrome://extensions/`
2. Enable **Developer mode**
3. Click **Load unpacked** → select the `extension/` directory

The extension's API base URL defaults to `http://localhost:8000` and is stored in `chrome.storage.sync` (`apiBase` key). It can be updated at runtime via the `setApiBase` message action in [extension/background.js](extension/background.js).

## Architecture

### Data Flow

```
LinkedIn Page (DOM)
  → content.js (extractProfileData / extractJobData)
  → popup.js (sends Chrome message)
  → background.js (fetch to backend)
  → FastAPI backend (routers → services → OpenAI)
  → response bubbled back to popup.js for rendering
```

### Backend (`backend/`)

- **[main.py](backend/main.py)** — FastAPI app, CORS middleware, router registration
- **[config.py](backend/config.py)** — reads `OPENAI_API_KEY` and `OPENAI_MODEL` from `.env`
- **[models/schemas.py](backend/models/schemas.py)** — Pydantic models: `ProfileData`, `AnalysisResponse`, `MatchRequest`, `MatchResponse`
- **[routers/](backend/routers/)** — thin route handlers; each delegates to a service:
  - `POST /api/analyze` → `openai_service.analyze_profile`
  - `POST /api/match` → `openai_service.match_profile`
  - `POST /api/upload-cv` → `cv_parser.extract_text_from_cv` (accepts PDF/DOCX, 5 MB max)
- **[services/openai_service.py](backend/services/openai_service.py)** — formats prompts, calls OpenAI with `response_format={"type": "json_object"}`, parses the response into Pydantic models
- **[services/cv_parser.py](backend/services/cv_parser.py)** — extracts plain text from PDF (PyPDF2) or DOCX (python-docx)

### Extension (`extension/`)

- **[manifest.json](extension/manifest.json)** — MV3 manifest; content scripts run on `linkedin.com/in/*` and `linkedin.com/jobs/*`
- **[content.js](extension/content.js)** — DOM scraper; uses heading-based section detection (`findSectionByHeading`) for resilience against LinkedIn class changes. Responds to `extractProfile` and `extractJob` messages.
- **[background.js](extension/background.js)** — service worker; handles `analyzeProfile`, `matchProfile`, `setApiBase`, `getApiBase` messages by proxying fetch calls to the backend
- **[popup.js](extension/popup.js)** — UI controller; detects page type (profile/job/other), manages `chrome.storage.local` for saved profile and CV text, renders results
- **[popup.html](extension/popup.html)** / **[popup.css](extension/popup.css)** — popup UI

### Key Design Decisions

- Profile and CV data are stored in `chrome.storage.local` so job-matching works when navigated away from the profile page.
- The background service worker acts as the HTTP proxy because content scripts cannot call the backend directly in MV3.
- Job description extraction retries up to 3 times with 1-second delays to handle LinkedIn's dynamic loading.
- OpenAI responses use `response_format: json_object` at `temperature=0.3`; the prompts specify exact JSON keys that map 1:1 to the Pydantic response models.
