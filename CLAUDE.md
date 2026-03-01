# CLAUDE.md — Weekender Project Guide

This file provides guidance for AI assistants working on the **Weekender** codebase. It describes the project purpose, current state, intended architecture, and conventions to follow when developing.

---

## Project Overview

**Weekender** is a service that sends users a weekly email highlighting cheap weekend trip options to destinations of their choice. The core value proposition:

- Users specify destination preferences (cities, regions, countries)
- A weekly automated job discovers affordable travel options (flights, accommodation)
- A digest email is generated and sent to each user

**Repository:** `sudhirv1/Weekender`
**License:** MIT
**Author:** Sudhir Venkat

---

## Current State

> **This is an early-stage project.** As of the initial commit, only `README.md` and `LICENSE` exist. There is no implementation yet.

Before making code changes, check what has been added since this CLAUDE.md was created by running:

```bash
git log --oneline
ls -la
```

---

## Repository Structure (Intended)

The expected project layout as the codebase grows:

```
Weekender/
├── CLAUDE.md              # This file
├── README.md              # Project description
├── LICENSE                # MIT license
│
├── src/                   # Application source code
│   ├── api/               # REST API or GraphQL layer
│   ├── jobs/              # Scheduled jobs (weekly email trigger)
│   ├── services/          # Business logic (flights, hotels, email)
│   ├── models/            # Database models / schemas
│   └── utils/             # Shared utilities
│
├── tests/                 # Test suite
│   ├── unit/
│   └── integration/
│
├── scripts/               # Dev/ops helper scripts
├── .env.example           # Template for environment variables
├── .gitignore
└── package.json / pyproject.toml / go.mod   # Dependency manifest
```

> Update this section as the actual structure is built out.

---

## Technology Stack

**Not yet finalized.** When the stack is chosen, document it here with versions. Likely candidates for a project of this type:

| Layer | Candidates |
|-------|-----------|
| Language | TypeScript (Node.js), Python, Go |
| API framework | Express, FastAPI, Gin |
| Database | PostgreSQL (user prefs, subscriptions) |
| Job scheduler | Cron, Bull/BullMQ, Celery, or a cloud scheduler |
| Email delivery | SendGrid, Postmark, AWS SES |
| Flight/travel data | Skyscanner API, Google Flights API, Kayak API, Amadeus |
| Hosting | AWS, GCP, Railway, Fly.io |

---

## Git Workflow

### Branches
- `main` — stable, production-ready code
- `master` — legacy alias for main (both exist; prefer `main`)
- `claude/<description>-<sessionId>` — AI-assisted feature branches

### Commit Style
Use clear, imperative commit messages:
```
Add weekly email job scheduler
Fix user preference validation
Refactor flight search service
```

### Branch Naming (for AI agents)
AI branches must follow the pattern:
```
claude/<short-description>-<sessionId>
```
Push with:
```bash
git push -u origin claude/<branch-name>
```

---

## Development Workflow

Since the stack is not yet established, these are placeholder instructions. Update this section once the tech stack is confirmed.

### Initial Setup
```bash
# Clone the repository
git clone <repo-url>
cd Weekender

# Install dependencies (update command once stack is chosen)
npm install        # Node.js
# or
pip install -e .   # Python
# or
go mod download    # Go
```

### Running Locally
```bash
# To be documented once implemented
```

### Environment Variables
Copy `.env.example` to `.env` and fill in values:
```bash
cp .env.example .env
```

Key variables to expect (document here as they are established):
- `DATABASE_URL` — PostgreSQL connection string
- `EMAIL_API_KEY` — API key for email delivery service
- `TRAVEL_API_KEY` — API key for flight/travel data provider
- `PORT` — API server port

### Running Tests
```bash
# To be documented once implemented
npm test           # Node.js
pytest             # Python
go test ./...      # Go
```

---

## Architecture Notes

### Core User Flow
1. User signs up and selects destination preferences
2. Weekly cron job triggers every Sunday/Monday
3. For each user, query travel APIs for cheap weekend departures
4. Filter and rank results by price, duration, interest match
5. Generate a personalized email digest
6. Send via email delivery service

### Key Design Considerations
- **Idempotency:** The weekly job must be safe to re-run (avoid duplicate emails)
- **Rate limiting:** Travel APIs often have strict rate limits; implement caching and backoff
- **Privacy:** User email addresses and travel preferences are PII; handle with care
- **Cost control:** Travel API calls can be expensive; batch and cache aggressively
- **Unsubscribe:** Every email must include a working unsubscribe link (legal requirement in most jurisdictions)

---

## Code Conventions

These apply once the stack is chosen. Update with specifics.

### General
- Keep functions small and single-purpose
- Validate all external input (user data, API responses)
- Never commit secrets or credentials — use environment variables
- Write tests for business logic (flight filtering, email rendering, user prefs)

### API Design
- Use RESTful conventions for user-facing endpoints
- Version the API if it becomes public (`/v1/...`)
- Return consistent error shapes: `{ "error": "...", "code": "..." }`

### Email Templates
- Design for plain-text fallback alongside HTML
- Test rendering in major clients (Gmail, Outlook, Apple Mail)
- Keep unsubscribe link in every email footer

### Database
- Use migrations for all schema changes (never modify production schema manually)
- Index columns used in WHERE clauses (user_id, email, preferences)

---

## Testing Strategy

- **Unit tests:** Business logic (price filtering, destination matching, email formatting)
- **Integration tests:** Database queries, API endpoint behavior
- **End-to-end:** Email delivery pipeline (use sandbox/test mode for external services)

Target: maintain >80% coverage on business logic modules.

---

## Deployment

To be documented once deployment infrastructure is established. Expected:

- Containerized via Docker
- CI/CD via GitHub Actions
- Scheduled jobs via cloud scheduler (e.g., AWS EventBridge, GCP Cloud Scheduler)
- Database hosted on managed PostgreSQL (e.g., AWS RDS, Supabase)

---

## Key Files to Know

| File | Purpose |
|------|---------|
| `README.md` | Brief project description |
| `CLAUDE.md` | This file — AI assistant guidance |
| `LICENSE` | MIT license |
| `.env.example` | Environment variable template (to be created) |

---

## When Starting a New Feature

1. Pull the latest `main`
2. Create a branch: `git checkout -b claude/<feature>-<sessionId>`
3. Read relevant existing source files before modifying them
4. Keep changes focused — don't refactor unrelated code
5. Add or update tests for changed logic
6. Commit with a clear message, then push and open a PR to `main`

---

## Important Constraints for AI Agents

- Do not commit `.env` files or hardcoded secrets
- Do not push directly to `main` or `master`
- Branch names must follow `claude/<description>-<sessionId>` pattern
- Prefer editing existing files over creating new ones
- Do not over-engineer — build only what is asked for
- When in doubt about architecture decisions, surface the question rather than guessing
- Always read a file before editing it
