# Scoutii Frontend

The web app for the Scoutii research agent (repository name: ScoutIII): a Next.js studio with a landing
page, a chat workspace that streams live research progress, and structured
report views — sentiment charts, rating distribution, price-vs-rating scatter,
a sortable comparison table and insight cards. The full Markdown report stays
available in a collapsed section for when you want the detail.

Talks to the Python backend (`backend/` + `main.py`) at `POST /api/v1/chat`
and reads SSE frames with `fetch` + a `ReadableStream` reader
(`lib/api.ts`).

## Commands

```bash
npm ci         # install dependencies (from the lockfile)
npm run dev    # dev server on http://localhost:3000
npm run lint   # ESLint
npm run build  # production build
```

Requires Node.js 20.9+ (Node 22 LTS recommended; CI uses Node 22).

## Environment

Set the backend base URL in `.env.local` (see `.env.local.example`):

```
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Defaults to `http://localhost:8000` if unset — the address `uv run python
main.py` serves from the repo root.

## Stack

Next.js 16 (App Router) · React 19 · Tailwind CSS 4 · TypeScript · recharts ·
react-markdown

Architecture and the agent pipeline: root [README](../README.md).
