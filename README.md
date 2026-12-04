# DigitalNomadAgent (fork)

> Fork of [edanperetz2/DigitalNomadAgent](https://github.com/edanperetz2/DigitalNomadAgent), a three-person Technion course project (team "Shani, Idan & Ilay"). The original authors are credited below. This fork exists to show my part of the work.

DigitalNomadAgent is an autonomous, evidence-based agent that recommends cities, regions or destinations from a free-text request (remote work, study, vacation, relocation). It proposes candidates with an LLM, filters them deterministically, researches the finalists with tools over open data, scores them, and returns a ranked, source-cited recommendation through a FastAPI service with a web UI.

## My contribution

**Agent logic: budget scope and evidence (merged into main)**
My branch of agent updates was merged by the repository owner (commit `649412a`, "Merge Ilay's improvements") and added:
- Budget-scope-aware affordability comparisons: accommodation-only vs. total living cost vs. excluding accommodation.
- A student-housing proxy disclosure.
- A four-state hard-constraint evidence model: Verified, Borderline, No Evidence, Requirement Not Met.
- Deterministic repair of missing or malformed per-candidate sections in the LLM-written recommendation.
- A frontend update with clickable citation links and a Fit Score / Evidence Coverage split on result cards.

The owner fixed a few issues on top of this before merging (a test-isolation default and two stray edits). The merge note records a full test run of 973 passed, 1 skipped.

**Frontend redesign (PlaceMatch interface)**
- Redesigned the UI: new hero landing page, restyled CSS (about 1,500 lines), a larger `app.js` for interaction, and a new template. Commit `02a7713`, delivered in [PR #1](https://github.com/edanperetz2/DigitalNomadAgent/pull/1).
- Added saved-search history: a new `saved_searches.py` module, database support, route wiring, and an integration test (`test_saved_search_history.py`).

**Architecture diagram and documentation**
- Updated the architecture diagram, its renderer script (`scripts/render_architecture.py`) and `ARCHITECTURE.md` / README text (commit `82993cd`).

I am one of three team members. The project owner's account made most commits, and Shani Goren made many of the commits on answer quality and validation.

## Tech stack

Python, FastAPI, Pydantic, httpx, SQLite (aiosqlite), Jinja2, vanilla HTML/CSS/JS, LLM calls with JSON repair and tracing, Pillow for diagram rendering, pytest and Ruff, deployed on Vercel.

## Credits

Original project by [edanperetz2](https://github.com/edanperetz2) (Idan Peretz), Shani Goren and Ilay Braunshtein. Original repository: https://github.com/edanperetz2/DigitalNomadAgent. Licensed under MIT, as in the original.

The original README is kept in the repository as [README_ORIGINAL.md](README_ORIGINAL.md). It has the API contracts, architecture overview and setup steps.
