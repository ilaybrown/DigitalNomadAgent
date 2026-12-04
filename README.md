# DigitalNomadAgent - Autonomous Evidence-Based Place Recommendation Agent

[![CI](https://github.com/ilaybrown/DigitalNomadAgent/actions/workflows/ci.yml/badge.svg)](https://github.com/ilaybrown/DigitalNomadAgent/actions/workflows/ci.yml)

**[Live Demo](https://digitalnomadagent.vercel.app/)**

> A three-person course project at the Technion (team "Shani, Idan & Ilay"). This repository is my copy of the team's work: [edanperetz2/DigitalNomadAgent](https://github.com/edanperetz2/DigitalNomadAgent).

## Overview

DigitalNomadAgent recommends cities, regions or destinations from a free-text request (remote work, study, vacation, relocation). It proposes candidates with an LLM, filters them deterministically, researches the finalists with tools over open data, scores them, and returns a ranked, source-cited recommendation through a FastAPI service with a web UI.

## Technologies

Python · FastAPI · Pydantic · LLMs · SQLite · httpx · REST APIs · Docker · pytest · Ruff · Vercel

## Key Features

- Hard constraints (such as budget and car-free living) and soft preferences extracted from natural language
- Deterministic filtering to 8 finalists, then research with tools chosen per request from 13 open-data tools
- Evidence memory with a four-state constraint model: Verified, Borderline, No Evidence, Requirement Not Met
- Ranked answer with clickable source citations, a Fit Score and an Evidence Coverage score
- Budget control, graceful degradation and a recommendation validator

## My Contributions

- **Agent logic (merged into main, commit `649412a`):** budget-scope-aware affordability comparisons (accommodation-only, total living cost, excluding accommodation), a student-housing proxy disclosure, the four-state hard-constraint evidence model, and deterministic repair of missing or malformed per-candidate sections in the LLM answer.
- **Frontend:** clickable citation links and the Fit Score / Evidence Coverage split on result cards, then a redesign of the interface ("PlaceMatch") with a new hero landing page, restyled CSS and interaction code (commit `02a7713`, [PR #1](https://github.com/edanperetz2/DigitalNomadAgent/pull/1)).
- **Saved-search history:** new `saved_searches.py` module, database support, route wiring and an integration test.
- **Architecture documentation:** updated the architecture diagram, its renderer (`scripts/render_architecture.py`), `ARCHITECTURE.md` and README text (commit `82993cd`).

## System Architecture

```mermaid
flowchart LR
    U[User request] --> RI[Request Interpreter]
    RI --> AR[Agentic Research: recall, filter, tool selection]
    AR --> TR[Tool Registry: 13 research tools]
    TR --> EM[Evidence Memory]
    EM --> DE[Dynamic Evaluation]
    DE --> RV[Recommendation Validator]
    RV -- gaps found: one extra research round --> AR
    RV -- approved --> RG[Recommendation Generator]
    RG --> A[Ranked, cited answer]
```

The standard execution flow uses four LLM-powered modules, with bounded retries and deterministic validation, filtering, and fallback mechanisms; everything else is deterministic Python.

![System Architecture](assets/model_architecture.png)

Full explanation: [ARCHITECTURE.md](ARCHITECTURE.md).

## Testing & Results

From the team's validation report ([docs/VALIDATION.md](docs/VALIDATION.md), last updated 2026-08-19):

- `pytest -q`: **1003 passed, 1 skipped, 0 failed**
- `ruff check .`: all checks passed
- Live runtime checks of the API endpoints in the exact spec format, backend and UI

## Getting Started

```
python -m pip install --upgrade pip
pip install -r requirements.txt
copy .env.example .env      # cp on macOS/Linux
pytest -q
uvicorn app.main:app --reload
```

Environment variables, API contracts and deployment steps are in [README_ORIGINAL.md](README_ORIGINAL.md).

## Team & Credits

Built by [edanperetz2](https://github.com/edanperetz2) (Idan Peretz), Shani Goren and Ilay Braunshtein ([@ilaybrown](https://github.com/ilaybrown)). Original repository: https://github.com/edanperetz2/DigitalNomadAgent. Licensed under MIT, as in the original.

The team's original README is kept as [README_ORIGINAL.md](README_ORIGINAL.md).
