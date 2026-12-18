<div align="center">

# ScoutIII / Scoutii

**Scoutii — a research agent for the Amazon marketplace.**

Ask a plain-English question about a product or category — get a grounded
market report with charts, a competitor table and review sentiment, streamed
live while the agent works.

[![CI](https://github.com/MohitRawat017/ScoutIII/actions/workflows/ci.yml/badge.svg)](https://github.com/MohitRawat017/ScoutIII/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-informational.svg)](LICENSE)
![Python 3.12](https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white)
![Node 22](https://img.shields.io/badge/node-22-339933?logo=nodedotjs&logoColor=white)
![uv](https://img.shields.io/badge/uv-managed-de5c21?logo=uv&logoColor=white)

</div>

---

## Contents

- [How a query flows](#how-a-query-flows)
- [Features](#features)
- [Report generation](#report-generation)
- [Tech stack](#tech-stack)
- [Project layout](#project-layout)
- [Getting started](#getting-started)
- [Environment configuration](#environment-configuration)
- [API](#api)
- [Testing](#testing)
- [Limitations](#limitations)
- [Branding note](#branding-note)
- [License](#license)

---

## How a query flows

The backend is a compiled LangGraph graph with five nodes:

```mermaid
flowchart TD
    Q["User question"] --> QU["query_understanding<br/>Gemini Flash picks an intent:<br/>search / analyze / compare / deep-dive"]
    QU --> RA["react_agent<br/>ReAct tool loop: search_products + get_product_details<br/>(up to 8 detail fetches per request)"]
    RA --> AG["aggregation<br/>merge/dedupe products, score them,<br/>compute market stats and revenue estimates"]
    AG --> AN["analysis<br/>Gemini Pro writes the report,<br/>grounded in fetched data"]
    AN --> RF["response_formatter<br/>streams progress + final report over SSE"]
    RF --> UI["Next.js chat workspace<br/>progress rail, charts, comparison table, usage/cost chips"]
```

1. **`query_understanding`** — reads the question and selects an intent. The intent shapes how the later analysis is structured and which products are kept.
2. **`react_agent`** — an autonomous tool loop. `search_products` calls the SerpApi `amazon` engine; `get_product_details` calls the `amazon_product` engine and embeds Amazon's AI-generated review insights. The tool layer enforces a hard cap of 8 detail fetches per request.
3. **`aggregation`** — merges search results with detail records, deduplicates products, scores them, and computes market statistics such as price range, average rating, total products analyzed, and estimated monthly revenue.
4. **`analysis`** — asks Gemini Pro for a structured report (pros, cons, sentiment themes, customer complaints, buying reasons, comparison) using only the fetched data.
5. **`response_formatter`** — streams progress events and the final Markdown answer, structured data, usage records, duration, and cost estimate to the client over Server-Sent Events (SSE).

If a data source fails, the graph returns a partial-results notice instead of inventing facts.

## Features

- **Grounded reports** — the LLM sees only fetched SerpApi data; the report fails soft with a partial-results warning.
- **Autonomous research loop** — the ReAct agent decides which tools to call, in what order, and when it has enough data.
- **Review intelligence** — Amazon's AI-synthesized review summaries: per-topic sentiment, mention counts, and star distributions.
- **Structured views** — sentiment charts, rating distribution, price-vs-rating scatter, a sortable comparison table, and insight cards, plus the full Markdown report.
- **Live progress** — every pipeline node streams a progress event to the UI.
- **API-budget controls** — SQLite TTL cache for product and search responses, retries with exponential backoff for transient SerpApi failures, an in-process per-IP rate limit (default 10 requests/minute), an 8-product detail-fetch cap, and per-request cost tracking in USD.

## Report generation

The final SSE `data` event carries:

- `answer` — the full Markdown report.
- `structured` — intent, insight lists (pros, cons, sentiment themes, complaints, buying reasons), slim product records, market stats, and analysis metadata.
- `usage` — per-node LLM token usage records and SerpApi call counts.
- `duration_ms` and an estimated request cost.

Cost figures use configurable per-1K-token and per-call estimates from `.env`; they are estimates for budgeting, not billing statements.

## Tech stack

| Layer | Technology |
|---|---|
| Orchestration | LangGraph (5-node compiled graph) |
| Reasoning | Google Gemini via `langchain-google-genai` — `gemini-3-flash-preview` for routing/tool calls, `gemini-3.1-pro-preview` for analysis (model IDs set in `backend/src/config.py`) |
| Data | SerpApi `amazon` search and `amazon_product` engines |
| API | FastAPI + SSE (`sse-starlette`) |
| Web app | Next.js 16 (App Router), React 19, Tailwind CSS 4, TypeScript, recharts, react-markdown |
| Caching / resilience | SQLite TTL cache, tenacity retries, in-process rate limiter, per-request cost tracking |
| Testing / tooling | pytest (51 tests: unit + integration, external calls mocked), ruff, uv, GitHub Actions (backend + frontend jobs) |

## Project layout

```text
ScoutIII/
├── backend/
│   ├── src/
│   │   ├── agent.py            # graph wiring and compiled graph
│   │   ├── api.py              # FastAPI router: POST /api/v1/chat and /chat/sync
│   │   ├── config.py           # env vars, Gemini/SerpApi clients, retries
│   │   ├── cache.py            # SQLite TTL cache
│   │   ├── rate_limit.py       # in-process sliding-window limiter
│   │   ├── cost.py             # per-request cost estimation
│   │   ├── instrumentation.py  # timed nodes + structured logs
│   │   ├── models.py           # state and report schemas
│   │   ├── nodes/              # query_understanding, react_agent, aggregation, analysis, response_formatter
│   │   └── tools/              # search_products, get_product_details
│   └── tests/                  # unit + integration tests (mocked external calls)
├── frontend/                   # Next.js web app (landing page, chat workspace, report views)
├── main.py                     # FastAPI app entry point (:8000)
├── langgraph.json              # LangGraph Platform / Studio config
├── .env.example
├── .github/workflows/ci.yml    # backend quality job + frontend lint/build job
└── pyproject.toml              # dependencies, ruff and pytest config
```

## Getting started

### Prerequisites

- Python 3.12+ and [uv](https://docs.astral.sh/uv/)
- Node.js 20.9+ (Node 22 LTS recommended; CI uses Node 22)
- A [SerpApi](https://serpapi.com/) API key
- A [Google Gemini](https://aistudio.google.com/apikey) API key

### 1. Backend

```bash
git clone https://github.com/MohitRawat017/ScoutIII.git
cd ScoutIII
uv sync

cp .env.example .env      # add SERPAPI_KEY and GEMINIAPI_KEY
```

Start the API on port 8000:

```bash
uv run python main.py
```

**Verify the backend health:**

```bash
curl http://localhost:8000/health
# {"status":"ok","service":"scoutii-agent"}
```

OpenAPI docs are available at <http://localhost:8000/docs>.

Optional: run the graph in LangGraph Studio instead:

```bash
uv run langgraph dev
```

### 2. Frontend

In a second terminal:

```bash
cd frontend
cp .env.local.example .env.local
npm ci
npm run dev
```

Open <http://localhost:3000>, ask a question such as *"analyze the espresso machine market under $200"*, and watch progress events stream in.

Build checks (what CI runs on Node 22):

```bash
npm run lint
npm run build
```

## Environment configuration

Backend variables (`.env` at the repository root; see `.env.example`):

| Variable | Required | Purpose |
|---|---|---|
| `SERPAPI_KEY` | Yes | SerpApi access for `amazon` search and `amazon_product` detail calls |
| `GEMINIAPI_KEY` | Yes | Google Gemini API key. The variable name is exactly `GEMINIAPI_KEY` (no underscore between `GEMINI` and `API`); `backend/src/config.py` reads it into `GEMINI_API_KEY` |
| `LANGSMITH_API_KEY` | No | LangSmith tracing key for LangGraph runs |
| `PRODUCT_CACHE_TTL_SECONDS` | No | Product-detail cache TTL (default `86400`) |
| `SEARCH_CACHE_TTL_SECONDS` | No | Search cache TTL (default `3600`) |
| `CACHE_DB_PATH` | No | SQLite cache file (default `.cache/scoutii_cache.db`; the filename is kept for compatibility) |
| `RATE_LIMIT_PER_MINUTE` | No | Per-IP request limit per minute (default `10`) |
| `LLM_MAX_RETRIES` | No | Retry attempts for transient LLM failures (default `3`) |
| `FLASH_COST_PER_1K_INPUT`, `FLASH_COST_PER_1K_OUTPUT`, `PRO_COST_PER_1K_INPUT`, `PRO_COST_PER_1K_OUTPUT`, `SERPAPI_COST_PER_CALL` | No | Cost-estimate rates (defaults in `.env.example`) |

Frontend variable (`frontend/.env.local`; see `.env.local.example`):

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_API_URL` | Base URL of the FastAPI backend. Defaults to `http://localhost:8000` if unset |

Never commit `.env` or `.env.local`.

## API

| Endpoint | Method | Description |
|---|---|---|
| `/api/v1/chat` | POST | SSE stream: `progress` events, final `data` event, `error` on failure, `done` |
| `/api/v1/chat/sync` | POST | Synchronous JSON chat (returns the full report) |
| `/health` | GET | Health check |

```bash
curl -N -X POST http://localhost:8000/api/v1/chat/sync \
  -H "Content-Type: application/json" \
  -d '{"message": "analyze the yoga mat market on Amazon"}'
```

With the backend and frontend running, the same flow works from the UI at <http://localhost:3000>. Live quotes use the configured SerpApi and Gemini keys; nothing in this repository can run a real research query without them.

## Testing

Backend (all external calls mocked; placeholder keys are enough):

```bash
uv run ruff check backend/ main.py
uv run ruff format --check backend/ main.py
uv run pytest
```

In this review environment on Python 3.12 the suite passed: **51 tests collected and passed** (with two upstream deprecation warnings from LangGraph and Starlette's TestClient). Frontend checks also passed: `npm ci`, `npm run lint`, and `npm run build`.

CI (`.github/workflows/ci.yml`) runs the same backend lint, format check, and pytest with coverage, plus the frontend lint and build on Node 22.

## Limitations

- **Paid external APIs required.** A real research request needs SerpApi and Gemini credentials. The app constructs the Gemini client at import time, so the backend (even `/health`) does not start unless `GEMINIAPI_KEY` and `SERPAPI_KEY` are set; tests use placeholder values.
- **Rate limiting is in-process and per worker.** It is a temporary guard, not per-user auth; the project has no authentication yet.
- **CORS allows all origins** (`*`) in `main.py`; tighten it before a public deployment.
- **Costs are estimates.** The per-request cost values come from configurable rates and may drift from actual provider pricing.
- **Amazon data depends on SerpApi.** If Amazon changes its pages or SerpApi responses, tool parsing may need updates; reports may return partial-results warnings.
- **Deprecation warning.** `create_react_agent` from LangGraph is deprecated in favor of `langchain.agents.create_agent` and should be migrated before the next major LangGraph upgrade.
- **Single-process cache.** The cache is a local SQLite file and is not shared between workers.
- **No live demo link** is configured in this repository.

## Branding note

The GitHub repository is named **ScoutIII**, while the app name shown in the UI, API metadata, package, and docs is **Scoutii** (and internal IDs use `scoutii`). This review does not rename the brand; any decision to standardize one name is left to the owner and orchestrator.

## License

[MIT](LICENSE)
