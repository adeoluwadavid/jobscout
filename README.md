[README.md](https://github.com/user-attachments/files/36864397/README.md)
# JobScout

**An AI agent team that finds remote backend engineering jobs, scores each one against my CV, and publishes the best matches to a web dashboard every week, automatically.**

I built JobScout to solve my own problem: as a backend engineer based in Nigeria, most job listings are either not remote, not open to applicants in Africa, or a poor fit for my skills. Searching several job boards by hand every week was slow, and judging fit across dozens of postings was inconsistent. JobScout does the searching, filtering and ranking for me, and explains each recommendation.

It has run unattended every Monday since October 2026, committing a fresh set of ranked jobs each week.

---

## How it works

Four AI agents, built with [CrewAI](https://crewai.com), work in sequence. Each agent has one job and passes its output to the next.

```
                ┌─────────────────────────────────────────────┐
  CV (PDF) ───▶ │ 1. Resume Parser                            │
                │    Extracts a structured profile: stack,    │
                │    seniority, recent roles, achievements    │
                └──────────────────────┬──────────────────────┘
                                       ▼
                ┌─────────────────────────────────────────────┐
  Remotive ───▶ │ 2. Job Searcher                             │
  Adzuna   ───▶ │    Queries 4 job APIs, keeps backend roles  │
  The Muse ───▶ │    that are remote and open to Nigeria,     │
  Jobicy   ───▶ │    applies a salary floor, removes dupes    │
                └──────────────────────┬──────────────────────┘
                                       ▼
                ┌─────────────────────────────────────────────┐
                │ 3. Job Matcher                              │
                │    Scores every job 0–100 against the       │
                │    profile and keeps the top 20, each with  │
                │    3 reasons and an apply / skip verdict    │
                └──────────────────────┬──────────────────────┘
                                       ▼
                ┌─────────────────────────────────────────────┐
                │ 4. Job Publisher                            │
                │    Validates the output, flags jobs that    │
                │    are new since last week, writes JSON     │
                └──────────────────────┬──────────────────────┘
                                       ▼
                         data/jobs.json  ──▶  Next.js dashboard
```

### The scoring rubric

The matcher scores each job out of 100 using an explicit rubric, so results are consistent and explainable rather than a vague "AI says so":

| Criterion | Points | How it is judged |
|---|---|---|
| Tech stack overlap | 40 | How many required skills match the candidate's stack |
| Experience level fit | 30 | Whether the required seniority matches |
| Remote accessibility | 20 | 20 = fully remote, worldwide · 10 = remote but timezone/region-restricted · 0 = requires relocation (job discarded) |
| Role and domain relevance | 10 | Whether the role fits the candidate's career direction |

Jobs scoring **65 or above** are marked *should apply*. The agent is instructed not to inflate scores, and every score comes with three specific reasons shown on the dashboard.

### Job sources

| Source | Coverage |
|---|---|
| [Remotive](https://remotive.com) | Worldwide remote roles |
| [Jobicy](https://jobicy.com) | Worldwide remote roles |
| [The Muse](https://www.themuse.com) | Company job boards |
| [Adzuna](https://www.adzuna.com) | Country endpoints across North America, Europe, Africa and Asia |

---

## Automation and deployment

JobScout needs no server. The whole pipeline runs on free tiers:

- **GitHub Actions** runs the crew every Monday at 08:00 UTC (and on demand). The workflow installs dependencies with `uv`, runs the agents, and commits the updated `data/jobs.json` back to the repository only if it changed.
- **Next.js on Vercel** reads `jobs.json` and serves the dashboard. A small API route can trigger a manual run through the GitHub Actions API.
- **Secrets** (OpenAI and Adzuna keys) live in GitHub Actions secrets, never in the code.

The only running cost is the OpenAI API, a few dollars a month. See [DEPLOYMENT.md](./DEPLOYMENT.md) for the options I compared and why I chose this design: an agent run takes 5–20 minutes, which rules out typical serverless functions.

---

## The dashboard

The Next.js frontend shows each run's status and the ranked jobs, with:

- a colour-coded match score and source badge for every job
- the three match reasons, expandable on each card
- a *new this week* flag and the date each job was found
- filters to narrow the list

<!-- Add a screenshot here: ![JobScout dashboard](docs/dashboard.png) -->

---

## Tech stack

| Layer | Technology |
|---|---|
| Agents | Python 3.12, CrewAI, OpenAI GPT-4o (configurable) |
| Tools | `requests` for the job APIs, `pdfplumber` for CV parsing |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS |
| Automation | GitHub Actions (cron + manual trigger) |
| Hosting | Vercel |
| Data | `data/jobs.json`, versioned in Git |

---

## Project structure

```
jobscout/
├── .github/workflows/jobscout.yml   # Weekly schedule + manual trigger
├── crewai-agent/
│   └── src/jobscout/
│       ├── config/agents.yaml       # Role, goal and backstory of each agent
│       ├── config/tasks.yaml        # Task instructions, filters and scoring rubric
│       ├── crew.py                  # Wires agents and tasks into a sequential crew
│       ├── main.py                  # Entry point (uv run jobscout)
│       └── tools/
│           ├── resume_tool.py       # Reads the CV PDF
│           ├── job_search_tools.py  # Remotive, Adzuna, The Muse, Jobicy clients
│           └── publisher_tool.py    # Dedupes, flags new jobs, writes jobs.json
├── data/jobs.json                   # Latest ranked results
├── frontend/                        # Next.js dashboard
├── resume/                          # CV used for matching
└── DEPLOYMENT.md                    # Deployment options and trade-offs
```

---

## Running it locally

**Requirements:** Python 3.10–3.13, [uv](https://docs.astral.sh/uv/), Node.js 20+, an OpenAI API key and (optionally) Adzuna API credentials.

**1. Run the agents**

```bash
cd crewai-agent
# create a .env file with the variables below, then:
uv sync
uv run jobscout
```

```env
OPENAI_API_KEY=your-key
MODEL=gpt-4o
RESUME_DIR=../resume
JOBS_OUTPUT_PATH=../data/jobs.json
ADZUNA_APP_ID=your-app-id
ADZUNA_API_KEY=your-api-key
```

**2. Start the dashboard**

```bash
cd frontend
npm install
npm run dev
```

Then open http://localhost:3000.

To scout for a different profile, replace the PDF in `resume/` and adjust the filters in `config/tasks.yaml`.

---

## What I learned

- **Splitting work across focused agents beats one large prompt.** Giving each agent a single responsibility made failures easy to trace and fix.
- **Explicit rubrics make AI output trustworthy.** Asking for a score alone gave inconsistent results; a points-based rubric with required reasons made rankings stable and explainable.
- **The hardest open question is trust.** I can check each ranking, but I cannot yet explain *why* the model weighs one posting above another, or measure how reliable its scores are. That gap is a large part of why I want to study AI more deeply.

---

## Author

**David Adewole** · Senior Software Engineer · [GitHub](https://github.com/adeoluwadavid)
