<img src="docs/brand/logo.svg" width="72" alt="Sana Business logo">

# Sana Business

**An AI assistant for small and medium businesses in Taraz and the Zhambyl region.** It helps an owner find a process to improve, estimate the effect and prepare a task that can be checked.

[Live site](https://sana-business-ai.vercel.app) | [Full documentation in Russian](README.ru.md)

![Sana Business home page](docs/images/sana-home.png)

## What it does

- **Sales analysis:** revenue, cost, gross profit and margin from a CSV. The file is processed in the browser and never uploaded.
- **Business diagnostics:** turns an industry, goal and problem into recommendations and a pilot plan.
- **Effect calculator:** estimates profit, savings and payback from your own assumptions.
- **Pilot check:** compares the values before, planned and after.
- **Work with teams:** publish a task, receive proposals, accept the result.

Diagnostics fall back to built-in rules when no AI provider is available, and the interface says so.

## Run it

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt && cp .env.example .env
npm ci && npm run build
python -m uvicorn app.main:app --port 8000
```

Tests: `python -m pytest -q` and `node --test tests/salesAnalytics.test.mjs`

**Stack:** Python, FastAPI, React, PostgreSQL

## Team

Abilmansur Arystanbay, development. [Karakat Akbayeva](https://karakat-portfolio.vercel.app), UI/UX design.
