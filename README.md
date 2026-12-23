<div align="center">

<a href="https://on-estop-placement.vercel.app"><img src="docs/screenshots/banner.webp" alt="ONEstopPlacement: your placement journey, in one place" width="100%"/></a>

<br/><br/>

**An AI-powered placement workspace for students: a live portfolio website, a resume tailored to the job,<br/>a day-wise interview plan and every coding profile, all connected.**

[![Live app](https://img.shields.io/badge/Live_app-Open-1F8A67?style=for-the-badge&logo=vercel&logoColor=white)](https://on-estop-placement.vercel.app)
[![Demo video](https://img.shields.io/badge/Demo_video-Watch-C4302B?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=R2dpkvRwat8)
[![CI](https://img.shields.io/github/actions/workflow/status/mohityadav24952-ai/ONEstopPlacement/ci.yml?branch=main&style=for-the-badge&label=CI)](https://github.com/mohityadav24952-ai/ONEstopPlacement/actions/workflows/ci.yml)

![Next.js](https://img.shields.io/badge/Next.js_16-000?style=flat-square&logo=nextdotjs) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_4-0B1120?style=flat-square&logo=tailwindcss) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-1C1C1C?style=flat-square&logo=supabase) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

[Features](#what-it-does) · [How the AI stays honest](#how-the-ai-stays-honest) · [Architecture](#architecture) · [Run locally](#run-it-locally) · [Full guide](docs/GUIDE.md)

</div>

## Why I built it

Placement preparation is spread over a dozen tabs: a resume editor, a portfolio builder, a DSA sheet, notes for OS and DBMS, and five coding profiles. ONEstopPlacement puts all of it in one signed-in workspace, so what you enter once is used everywhere.

| 97 | 30 | 387 | 13 | 5 |
|:-:|:-:|:-:|:-:|:-:|
| REST endpoints | PostgreSQL tables | automated tests | versioned AI prompts | coding platforms |

## What it does

### Turn a resume into a live website

<img src="docs/screenshots/portfolio-templates.webp" alt="Portfolio templates: DevOS, Neural Bento, DevSearch and ShipLog Brutalist" width="100%"/>

Upload a resume PDF, check the extracted data, choose one of **6 templates** and publish at `/p/your-name`. Share it with a QR code, download it as a ZIP, or deploy it to Vercel in one click.

### Tailor a resume to the job, truthfully

<table>
<tr>
<td width="50%"><img src="docs/screenshots/resume-match.webp" alt="A job description matched against the student's profile: 5 of 7 requirements matched"/></td>
<td width="50%"><img src="docs/screenshots/resume-review.webp" alt="Every resume line waits for the student to approve or reject it"/></td>
</tr>
<tr>
<td valign="top"><b>Match.</b> Paste a job description to see which requirements your profile meets, with evidence, and which are missing.</td>
<td valign="top"><b>Approve.</b> You accept or reject every line. Only approved lines reach the one-page, ATS-readable PDF.</td>
</tr>
</table>

It also reads your GitHub READMEs and suggests a better project for the role, showing which skills each swap gains and loses.

### Prepare for one company, day by day

<img src="docs/screenshots/interview-plan.webp" alt="Day 1 of a Google interview plan with practice links and progress" width="100%"/>

Enter the company, the role and the days you have left. You get a plan covering DSA, OOP, DBMS, OS, networks, HR and **questions about your own projects**, with a DSA sheet link for 45 companies and 109 core-subject questions with answers. **Ask Placey** answers with cited web sources.

### See all your coding in one view

<img src="docs/screenshots/coding-dashboard.webp" alt="Coding dashboard with repositories, languages and activity" width="100%"/>

GitHub, LeetCode, CodeChef, Codeforces and HackerRank together. Every number shows its source and how fresh it is, and missing data is never shown as zero.

## How the AI stays honest

A model can suggest. Code and the student decide.

| Risk | What stops it |
|---|---|
| Invented job requirements | A requirement counts only if its quote appears **word for word** in the job description. |
| Invented resume claims | A validator rejects any rewrite that adds a number, skill or tool missing from the student's own facts. |
| Provider down or out of quota | Resume parsing rotates two Gemini keys, falls back to Groq, then to a **rule-based parser**. |
| Broken output | Responses are validated with **Pydantic** and retried once. |
| Instructions hidden in a resume | Uploaded text is wrapped and escaped as data, never treated as a prompt. |
| No record of AI use | Each run logs prompt version, model, tokens and latency, never the text itself. |

The interview planner, job matching and project suggestions use plain rules, not an LLM, so their results can be explained.

## Architecture

```mermaid
flowchart LR
    U([Student]) --> FE["Next.js 16<br/>Vercel"]
    FE -->|JWT| API["FastAPI<br/>Render, Docker"]
    U <-->|sign in| AUTH["Supabase Auth"]
    API -->|verify via JWKS| AUTH
    API --> DB[("PostgreSQL")]
    API --> ST[("Private storage")]
    API --> AI["AI layer<br/>prompts, validators, audit"]
    AI --> LLM["Gemini, Groq, OpenAI"]
    AI --> WEB["Tavily search"]
    API --> CP["GitHub, LeetCode, CodeChef<br/>Codeforces, HackerRank"]
    API --> VC["Vercel API<br/>one-click deploys"]
```

| Layer | Built with |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Backend | Python 3.12, FastAPI, SQLAlchemy 2, Alembic, Pydantic 2 |
| Data and sign-in | PostgreSQL, Auth and Storage on Supabase |
| AI | Gemini, Groq and OpenAI over REST, behind one interface with a mock model |
| Quality | pytest, Vitest, Playwright with axe, GitHub Actions |

**Security:** tokens verified against Supabase's public keys, every query limited to its owner, per-user and per-IP rate limits, uploads checked by file signature, and secrets kept on the server. More in [SECURITY.md](docs/SECURITY.md).

## Run it locally

You need Python 3.12 and Node.js 20 or newer. This setup needs **no API keys and no Supabase account**.

**1. Backend**

```bash
git clone https://github.com/mohityadav24952-ai/ONEstopPlacement.git
cd ONEstopPlacement/backend
python -m venv venv
venv\Scripts\activate            # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
copy .env.example .env           # macOS/Linux: cp .env.example .env
```

In `backend/.env`, set `ENVIRONMENT=development`, `DEV_AUTH_BYPASS=true` and `LLM_PROVIDER=mock`, then run:

```bash
uvicorn app.main:app --reload    # http://localhost:8000
```

**2. Frontend**, in a second terminal

```bash
cd ONEstopPlacement/frontend
npm install
copy .env.example .env.local     # macOS/Linux: cp .env.example .env.local
```

In `frontend/.env.local`, set `NEXT_PUBLIC_DEV_AUTH_BYPASS=true`, then run:

```bash
npm run dev                      # http://localhost:3000
```

**3. Tests**

```bash
cd backend && pytest -q          # offline: in-memory SQLite, mocked AI
cd frontend && npm test
```

For real accounts, AI keys and hosting, see the [full guide](docs/GUIDE.md) and [DEPLOYMENT.md](docs/DEPLOYMENT.md).

## What's next

- Deploying a portfolio to the student's **own** Vercel account (today it uses the platform's).
- Background jobs for long steps such as resume parsing.
- A shared store for rate limits, so they survive a restart.
- Browser tests for signed-in pages.

---

<div align="center">

Built by **Mohit Kumar Yadav**

[Portfolio](https://mohit-kumar-yadav.vercel.app) · [LinkedIn](https://www.linkedin.com/in/mohit-kumar-yadav-177642350/) · [GitHub](https://github.com/mohityadav24952-ai) · [Email](mailto:mohityadav24952@gmail.com)

</div>
