# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CameraIA is a SaaS platform for AI-powered surveillance camera monitoring with WhatsApp alerts. It targets small businesses (pilot phase). The system has four components: a Python FastAPI backend, a Next.js frontend, a Node.js WhatsApp gateway (Baileys), and a Kotlin Android app for camera discovery/setup.

All user-facing text, prompts, and responses are in **Brazilian Portuguese**.

## Repository Layout

```
cameraia/
├── backend/          # Python FastAPI + Celery + FTP server
├── frontend/         # Next.js 14 (App Router) + shadcn/ui
├── whatsapp-gateway/ # Express + Baileys (headless WhatsApp)
├── android/          # Kotlin Jetpack Compose app (MVVM + Hilt)
├── docker-compose.yml
└── .env.example
```

## Commands

### Full Stack (Docker)
```bash
cd cameraia
docker compose up --build -d       # Build and start all services
docker compose down                 # Stop all
docker compose logs -f backend      # Stream backend logs
docker compose logs -f celery       # Stream Celery worker logs
docker compose logs -f whatsapp     # WhatsApp gateway logs (QR code here)
```

### Backend (Python, from `cameraia/backend/`)
```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000           # Dev server
celery -A app.workers.celery_app:celery_app worker --loglevel=info  # Celery worker
alembic upgrade head                                        # Run migrations
alembic revision --autogenerate -m "description"            # Generate migration
pytest --cov=app tests/                                     # All tests with coverage
pytest tests/test_auth.py -v                                # Single test file
pytest tests/test_auth.py::test_login -v                    # Single test function
```

Tests use SQLite in-memory (aiosqlite) and mock all external services (FTP, WhatsApp, Claude Vision, XMeye). See `backend/tests/conftest.py` for fixtures.

### Frontend (from `cameraia/frontend/`)
```bash
npm install
npm run dev      # Dev server on :3000
npm run build    # Production build
npm run lint     # ESLint
```

### WhatsApp Gateway (from `cameraia/whatsapp-gateway/`)
```bash
npm install
npm run dev      # ts-node dev mode on :3001
npm run build    # Compile TypeScript
npm run start    # Run compiled JS
```

### Android (from `cameraia/android/`)
```bash
./gradlew assembleDebug    # Debug APK
./gradlew assembleRelease  # Release APK
```

## Architecture

### Request Flow (Camera Event)
```
Camera → FTP upload → pyftpdlib handler → Redis pub/sub ("ftp_uploads")
  → Celery task (process_ftp_upload) → Claude Vision analysis
  → Event saved to PostgreSQL → If alert ≥ medium: WhatsApp alert via gateway
```

### Request Flow (WhatsApp Command)
```
User WhatsApp message → Baileys → POST /api/whatsapp/incoming on backend
  → Command Parser (regex-based, Portuguese) → Command Executor
  → Response (text + optional image) → Baileys → WhatsApp reply
```

### Key Services (`backend/app/services/`)
- **vision.py**: `ClaudeVision` singleton — analyzes images via Anthropic SDK with alert-type-specific prompts (movement/trespassing/proximity). Returns `{detections, alert_level, summary, people_count}`.
- **ftp_server.py**: pyftpdlib with custom handler, publishes to Redis on upload. Dynamic FTP user creation per camera.
- **whatsapp.py**: HTTP client to WhatsApp gateway with API key auth.
- **command_parser.py**: Regex-based parser for Portuguese commands (snapshot, summary, enable/disable alerts, status, free_text).
- **command_executor.py**: Executes parsed commands, returns text + optional image.
- **xmeye_client.py**: XMeye/Xiongmai camera protocol support (DVRIP + HTTP snapshot fallback).
- **camera_discovery.py**: ONVIF WS-Discovery (server-side, being replaced by Android-side discovery in v2).

### Celery Workers (`backend/app/workers/`)
- **celery_app.py**: Celery config (Redis broker, JSON serializer, America/Sao_Paulo timezone).
- **tasks.py**: `process_ftp_upload` (image analysis pipeline) and `send_whatsapp_alert`. Has a duplicate `celery_app` definition — the canonical one is in `celery_app.py`.
- **ftp_watcher.py**: Redis pub/sub listener that dispatches Celery tasks.

### Database
- PostgreSQL 15 with SQLAlchemy 2.0 async (asyncpg). Sync engine also available for Celery tasks.
- Models: `User`, `Camera` (with auto-generated FTP credentials), `Event` (with Claude analysis results).
- Migrations via Alembic (`backend/alembic/`).
- On startup, `Base.metadata.create_all()` runs as a fallback.

### Authentication
- JWT tokens (PyJWT + bcrypt). Expiration: 7 days.
- `JWT_SECRET` must be ≥16 characters (enforced by Pydantic).

### Service Ports
| Service   | Port  | Notes                      |
|-----------|-------|----------------------------|
| Backend   | 8000  | FastAPI                    |
| Frontend  | 3000  | Next.js dev                |
| WhatsApp  | 3001  | Express + Baileys          |
| FTP       | 8021  | pyftpdlib (passive: 50000-50100) |
| PostgreSQL| 5432  |                            |
| Redis     | 6379  |                            |

## Environment Setup

Copy `cameraia/.env.example` to `cameraia/.env`. Required variables:
- `JWT_SECRET` (≥16 chars)
- `ANTHROPIC_API_KEY` (for Claude Vision)
- `WHATSAPP_API_KEY` (shared secret between backend and gateway)
- `FTP_PUBLIC_HOST` (IP/domain cameras will connect to)

## Conventions

- Backend config is centralized in `backend/app/config.py` (Pydantic BaseSettings, reads from `.env`).
- API routes are under `/api/*` prefix. Health check at `GET /health`.
- Claude Vision responses must be valid JSON — the parser handles `\`\`\`json` markdown blocks as fallback.
- WhatsApp gateway authenticates incoming requests via `X-API-Key` header.
- Camera FTP credentials are auto-generated at camera creation (UUID-based username/password).
- Docker volumes: `postgres_data`, `ftp_data` (shared between backend, celery, whatsapp), `whatsapp_auth` (Baileys session).
