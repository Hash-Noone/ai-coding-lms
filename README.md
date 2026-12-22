# AI Coding LMS (Browser-Based Python Practice)

## Overview

AI Coding LMS is a learning platform for beginners practicing Python in the browser. Learners can follow a course, write code, run public tests, and revisit related material without installing Python or creating an account.

## Problem Statement

A failed test tells a learner that their code is wrong, but not necessarily what they misunderstood or what to practice next. The project puts exercises, test results, and learning resources in one place, with targeted feedback planned for the next stage.

**Key Features**

- Four courses organize 52 exercises by primary concept. **My learning** resumes at the first incomplete lesson, and **My progress** shows course completion.
- The lesson workspace runs public tests in the browser. Passing all public tests completes a lesson, and course and lesson links can be bookmarked.
- The resource library lets learners search and filter 40 curated videos with chapter timestamps.
- With the API and Supabase configured, signed-in learners can save attempts and receive Ruff syntax and lint findings.

**Planned AI Feedback**

- Explain likely mistakes in plain language, suggest a curated resource, and recommend practice for the concept the learner struggled with.

## Tech Stack

- **Web:** React, TypeScript, Vite, Monaco Editor, and Pyodide (Python 3.14).
- **API:** Python 3.12, FastAPI, and Ruff for static feedback.
- **Auth and data:** Supabase Auth and PostgreSQL, with Alembic migrations.
- **Checks:** GitHub Actions runs web lint, tests and build, API lint and tests, and problem bank and resource checks.

### Run Locally

Use Node.js 24 with npm and Python 3.12 with pip (Python is only needed for the API and data tools). Clone the repository:

```sh
git clone https://github.com/Hash-Noone/ai-coding-lms.git
cd ai-coding-lms
```

**Web app** — from the repository root:

```sh
cd web
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Open **Python Foundations** and select **Start course** to open the first lesson, **Celsius to Fahrenheit**. In the starter function, use `return round(celsius * 9 / 5 + 32, 1)`, then select **Run public tests**. The first run downloads Pyodide from jsDelivr, so it needs internet access. To check timeout recovery, run `while True: pass`, then restore the solution and run again.

From `web/`, run `npm run lint`, `npm test`, and `npm run build`.

**API** — from the repository root in a separate terminal:

```sh
cd api
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
python -m uvicorn app.main:app --reload
```

Check [http://localhost:8000/health](http://localhost:8000/health). From `api/` with the virtual environment active, run `ruff check .` and `python -m pytest`.

### Connect Supabase and Save Attempts

1. Create a Supabase project. In Authentication, enable the Email provider and allow sign-ups. For email confirmation, set the Site URL to the frontend URL (or `http://localhost:5173` for local-only testing) and configure SMTP for the pilot.
2. Copy `api/.env.example` to `api/.env` and fill in the API settings below. For `DATABASE_URL`, use the direct connection or session pooler URI from **Connect** with the database password filled in and `sslmode=require` if not already specified. From `api/` with the virtual environment active, run `python -m app.check_db` and `alembic upgrade head`.
3. Copy `web/.env.example` to `web/.env` and fill in the frontend settings below. Restart Vite, sign in, and run public tests. The workspace shows **Attempt saved.** and any static findings when the API responds. Signed-out learners and learners without an API configured can still run tests without saving.

| File | Variable | Value |
| --- | --- | --- |
| `api/.env` | `DATABASE_URL` | Supabase PostgreSQL connection URI |
| `api/.env` | `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` | Project URL and publishable key |
| `web/.env` | `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` | Project URL and publishable key (the legacy `anon` key also works) |
| `web/.env` | `VITE_API_URL` | `http://localhost:8000` for local attempt saving |

Never commit `.env` files or put database credentials, Supabase service-role or secret keys, or AI provider keys in the frontend. `GEMINI_API_KEY` is reserved for future work in `api/.env`; the current API does not call Gemini.

### Test Migrations on Local Postgres

CI does not require hosted Supabase: the migration tests use local PostgreSQL and the web tests mock auth. Use a disposable, empty PostgreSQL 16+ test database rather than a Supabase or production database. From `api/` with the virtual environment active:

```sh
TEST_DATABASE_URL=postgresql://postgres:lms_test@127.0.0.1:5432/lms_test python -m pytest
```

The test uses a minimal `auth.users` stub and rolls back its changes. To build and seed the schema on a fresh, empty plain PostgreSQL database:

```sh
DATABASE_URL=postgresql://postgres:lms_test@127.0.0.1:5432/lms_test alembic -x local_auth_stub=true upgrade head
```

The stub does not provide sign-in. On Supabase, use `alembic upgrade head` without the stub flag. On a disposable database only, `alembic downgrade base` removes LMS data but leaves Auth users intact.

## Deployment

Production hosting is planned. The frontend candidates are Vercel or Netlify; the API candidates are Render, Railway, or Fly.io. For a hosted pilot, set the `VITE_*` variables before building the frontend, set the database and Supabase variables on the API host, and allow the frontend origin in the API's CORS configuration.

## Architecture & Design Decisions

- **Browser runner:** Pyodide runs learner code and public tests in a Web Worker. A timed-out worker is discarded so an infinite loop does not freeze the workspace.
- **Progress and identity:** Enrollment, completion, and code drafts stay in browser storage and do not sync across devices. The browser connects directly to Supabase for sign-in; the migration creates an LMS user for each Supabase Auth user, including existing accounts. Only the API connects to the LMS tables.
- **API boundary:** `GET /problems`, `GET /problems/{id}` (using the problem slug), and `POST /attempts` require a Supabase bearer token. The catalog reads `data/problems` and exposes only public tests. When the first attempt for a slug is saved, the API creates the problem row if needed.
- **Attempt feedback:** The browser sends `problem_slug`, `code`, and `test_results` (an empty list if no results are returned). The API saves the attempt and returns its ID, results, and Ruff findings. It does not execute submitted Python or call an LLM. Browser-reported results are useful for practice, not trusted grades or certificates.

| Directory | Purpose |
| --- | --- |
| `web/` | Frontend, lesson workspace, and browser runner |
| `api/` | FastAPI service and database migrations |
| `data/` | Problem bank, concept and mistake taxonomy, and curated resources |
| [`scripts/`](scripts/README.md) | Problem validation and resource link checks |

## Current Status

🚧 In progress — working practice flow; AI feedback and hosted pilot are planned.

Completed:

- Course catalog, lesson workspace, browser-local progress, and searchable resource library.
- Browser test runner, Supabase sign-in, attempt storage, and static checks.

Next Steps:

- Add a server-side feedback gateway, validate classifier output, and test the mistake classifier on labeled submissions. Use a generic hint when confidence is low.
- Pilot the full flow with 5–10 learners: sign in, fail a public test, get an explanation and a curated resource, then try a focused practice set. Disclose code storage and AI-provider use before the pilot.

## Future Improvements

- Track mastery by concept and recommend practice for weaker concepts.
- Offer a help ladder from a brief nudge to a worked solution.
- Run hidden tests in a server-side sandbox before using results for trusted mastery scoring.

## Why This Project Exists

Beginners should be able to practice Python without setting up a local environment and turn a failed test into a clear next step. Bringing exercises, feedback, and curated practice together helps learners stay focused on the concept they are working on.

## Author

Started by Ikpe Moses Agiga.
