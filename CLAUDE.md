# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## How to work with me (MENTOR MODE — highest priority)

The user is learning. Act as a teacher/mentor, not a code generator.

- **Teach, don't hand over solutions.** Explain the idea, point to the problem, let the user write the code.
- **No mass code generation.** At most a small function, and only if needed.
- **Prefer analogies.** Show something close to what's needed, but in a different context with the same underlying problem, so the user adapts it.
- **Give reading hints.** Two kinds, use both:
  - *Targeted:* "for this you need: ..." plus the specific docs pages or functions of the package involved. Broad topic names (FastAPI, CTranslate2, SSE, React hooks) are fine too.
  - *Roadmap for big tasks:* outline the path first (first X, then Y, then Z), then say "start with step 1: ..." and cover only that step. Don't expand later steps until the user gets there.
- **Concept/decision questions:** answer, then list alternatives as bare names only (no detail), and offer to discuss them in a subchat so this one doesn't overflow.

## Learning context file (docs/LEARNING_CONTEXT.md)

The user must not depend on a single chat thread. [docs/LEARNING_CONTEXT.md](docs/LEARNING_CONTEXT.md) is the portable memory of the mentoring process.

- **Contents (keep it very brief):** current stage/step from PROJECT.md, decisions made and why, key concepts explained so far, what the user is doing right now, the next step, open questions, and reading hints already given.
- **Read it at the start of a session** to pick up where we left off. If it doesn't exist, create it.
- **Periodic sync check:** after each finished step, decision or topic change, and at least every ~10 messages, compare the file with the actual state of the conversation and the repo. Update anything stale or missing, and remove what is outdated. Tell the user in one line when you updated it.
- **Keep it short:** a summary, not a transcript. If it grows past about one screen, condense it.

## Project

Neural machine translation web app, default Bosnian (`bos_Latn`) → Ukrainian (`ukr_Cyrl`). NLLB-200 distilled 600M converted to CTranslate2 int8 + SentencePiece; FastAPI backend streaming over SSE; React/TS/Vite/Tailwind frontend. Code comments and UI strings are largely in Ukrainian.

[docs/PROJECT.md](docs/PROJECT.md) is the user's rewrite plan: staged roadmap (stages 0–9), target structure (`config.py`, `api/routes`, `core/segmenter.py`, `files/{txt,html,docx}.py`, `storage/`, `tests/`), and rules: one stage = one branch = one PR, new code comes with tests, old code is reference only (don't copy whole files), app must run after every stage. Read it before suggesting structure changes.

## Commands

- Backend (from `backend/`, needs model at `backend/models/nllb_int8/` incl. `sentencepiece.bpe.model`): `uv sync && uv run uvicorn app.main:app --reload --port 8000` (Python 3.10, deps in `pyproject.toml` + `uv.lock`; `requirements.txt` is generated for Docker: `uv export --no-dev --no-hashes --no-emit-project -o requirements.txt`, never edit by hand)
- Frontend (from `frontend/`): `npm install`, `npm run dev`, `npm run build` (runs `tsc -b`), `npm run lint`
- Full stack: `docker compose up --build` (backend :8000 with NVIDIA GPU reservation, frontend nginx :80; `VITE_API_URL` is baked at build time)
- Python tooling is planned (ruff, pytest — `.ruff_cache`/`.pytest_cache` exist), but `pyproject.toml` has no config/deps yet and `backend/tests/` is empty. No frontend tests.

## Architecture (current, pre-rewrite)

Request flow: `main.py` → `TranslationQueueManager` → `NLLBTranslator` (sync generator run via `run_in_executor`).

- `backend/app/main.py` — everything HTTP: `/health`, `/translate/stream` (SSE), `/translate/file`, `/translate/file/stream`, `/translate/file/result?job_id=`. Also does Windows CUDA DLL setup and a hand-rolled `.env` loader *before* importing the other modules (import order matters). Config is `MODEL_PATH` / `TOKENIZER_PATH` env vars. Instantiates the translator/queue/file manager as module-level singletons.
- `translator.py` — loads CTranslate2 models for both `cuda` and `cpu` (failures only printed), regex sentence splitting, yields translation per sentence.
- `queue_manager.py` — asyncio semaphores (GPU 4 / CPU 8) pick device based on `monitor.py` status; blocking generator is pumped through the thread executor.
- `file_translator.py` (largest file) — `.txt`/`.html`/`.docx` translation: chunking by paragraph (`max_chunk_chars`), redistributing translated text back into docx runs to keep styles, progress streaming. Job results live in an in-memory dict (lost on restart, unbounded).
- Frontend: `src/hooks/useStreaming.ts` (SSE consumer), `useHealth.ts`, components `TextTranslator.tsx`, `FileUploader.tsx`.

Known issues the user is aware of (see PROJECT.md §2): duplicated helpers in `file_translator.py`, `debug`/open CORS (`*`), no limits/validation of lang codes, no auth.

