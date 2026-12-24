# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

AgentLurkk: a local prototype chat assistant that manages Google Calendar events (create / list / delete / move) and otherwise answers general prompts with a local LLM (Ollama, model `qwen-8k`, run with `--think=false`). FastAPI backend in `agent/backend/`, static HTML/JS frontend in `agent/frontend/`. Windows + PowerShell, virtualenv at `.venv/` in the repo root.

## Commands

All backend commands must run **from `agent/backend/`**: `backend.py` uses relative paths for `logs/`, `memory_db/`, `token.json` and `credentials.json`, and imports `memory`/`calendar_api` as top-level modules.

```powershell
# Install deps
..\..\.venv\Scripts\python.exe -m pip install -r requirements.txt

# Backend (port 8000)
..\..\.venv\Scripts\python.exe -m uvicorn backend:app --host 127.0.0.1 --port 8000

# Frontend (port 8001), from agent/frontend/
..\..\.venv\Scripts\python.exe -m http.server 8001

# Tests
..\..\.venv\Scripts\python.exe -m pytest test_backend.py
..\..\.venv\Scripts\python.exe -m pytest test_backend.py::test_format_event_time_handles_date_only_events

# Health check
Invoke-WebRequest -Uri "http://127.0.0.1:8000/health" -UseBasicParsing
```

There is no linter or build step configured.

Note: importing `backend` (including in tests) instantiates `MemoryStore` at module load, which opens ChromaDB at `memory_db/` and loads the `all-MiniLM-L6-v2` SentenceTransformer model, so tests need those dependencies installed. Tests stub the LLM by monkeypatching `backend.call_llm`.

## Architecture

Request flow for `POST /chat` (`agent/backend/backend.py`):

1. **Keyword intent detection** (`detect_calendar_intent`): plain substring matching on the message decides `create` / `list` / `delete` / `move` or none. The LLM does not choose the intent. Any message containing "move" triggers the move path.
2. **Calendar path** (`handle_calendar_actions`): for create/delete/move, a separate prompt is sent to the LLM to pull out structured fields (`extract_event_json`, `extract_delete_target`, `extract_move_details`). The JSON is recovered by slicing from the first `{` to the last (or, for move, the first) `}` of the raw output. Natural-language dates are turned into datetimes by `dateparser` in `calendar_api.parse_start_end` (languages en/de, timezone hard-coded to `Europe/Vienna`, prefers future dates). Calendar results return immediately; no memory is read or stored.
3. **General chat path**: retrieves the top 5 similar past messages from ChromaDB (`memory.MemoryStore`), puts them into the prompt, calls the LLM, then stores the user's message as a `conversation` memory.

Key implementation details:
- `call_llm` shells out to `ollama run <OLLAMA_MODEL> <OLLAMA_RUN_FLAGS>` via `subprocess` (no HTTP API) and strips ANSI escapes from stdout. Change the model or flags via those two constants at the top of that section.
- "Move" is done as delete + recreate (not `calendar_api.move_event`, which exists but is unused), so the event ID and any fields besides the summary are lost. Delete removes the first `search_events` match without confirmation.
- `calendar_api.get_calendar_service()` re-runs the OAuth flow (opens a browser) whenever `token.json` is missing or invalid. It does not refresh tokens.
- Logs go to `agent/backend/logs/app.log`.
- The frontend (`script.js`) posts to the hard-coded `http://127.0.0.1:8000/chat` with a fixed `user_id`. CORS on the backend is fully open.

Git-ignored local state in `agent/backend/`: `credentials.json`, `token.json`, `memory_db/`, `logs/`.

## Troubleshooting (from README)

- `WinError 10013` on startup: a stale process holds port 8000/8001. Find it with `Get-NetTCPConnection -LocalPort 8000,8001` and stop that PID.
- LLM errors: make sure Ollama is running and the model is pulled (`ollama run qwen-8k`).
