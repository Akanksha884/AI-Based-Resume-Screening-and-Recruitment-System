# AI-Based Resume Screening and Recruitment System

## Overview
The **AI-Based Resume Screening and Recruitment System** is an academic software
engineering project that explores how AI can assist — not replace — human
recruiters in the hiring process. The system is being built by a two-person
team as a full-stack application with a Python/FastAPI backend, a React
(TypeScript) frontend, a PostgreSQL database, and a dedicated AI/NLP layer for
resume analysis and candidate-job matching.

> **Status:** 🚧 Project foundation stage. No application features are
> implemented yet. See [Current Development Status](#current-development-status).

## Problem Being Solved
Manual resume screening is slow, repetitive, and inconsistent. Recruiters and
HR teams often receive far more applications than they can carefully review,
which can lead to:
- Long time-to-hire
- Inconsistent evaluation criteria between candidates
- Qualified candidates being overlooked due to reviewer fatigue
- Difficulty comparing large candidate pools objectively

## Project Goal
Build a decision-support platform that helps recruiters screen and rank
candidates faster and more consistently, by:
- Extracting structured information from uploaded resumes
- Matching candidates against job requirements
- Producing **explainable** match scores (not just a black-box number)
- Helping recruiters focus their attention where it matters most

**Important:** This system is a *decision-support tool only*. It does not
make hiring decisions. The final decision always remains with a human
recruiter.

## Main Users
- **Candidates** — register, maintain a profile, and upload resumes to apply
  for jobs.
- **Recruiters / HR staff** — post jobs, review AI-assisted candidate
  rankings, and manage the recruitment pipeline.

## High-Level Planned Architecture
```
                ┌────────────────────┐
                │   React + TS SPA    │   (frontend/)
                │   (Vite build)      │
                └─────────┬───────────┘
                          │ REST API (HTTPS/JSON)
                ┌─────────▼───────────┐
                │   FastAPI backend    │  (backend/)
                │  (routing, auth,     │
                │   business logic)    │
                └───┬─────────────┬────┘
                    │             │
        ┌───────────▼───┐   ┌─────▼──────────┐
        │  PostgreSQL     │   │  AI / NLP layer │  (ai/)
        │  (database/)    │   │ (resume parsing,│
        │                 │   │  matching, LLM) │
        └─────────────────┘   └─────────────────┘
```
This diagram reflects the **planned** architecture. It will evolve as
implementation progresses and design decisions are made.

## Planned Technology Stack

| Layer        | Technology                                   |
|--------------|-----------------------------------------------|
| Frontend     | React, TypeScript, Vite                       |
| Backend      | Python, FastAPI, Uvicorn                      |
| Database     | PostgreSQL                                    |
| AI Layer     | Python-based NLP/AI components, LLM integration where appropriate |
| Tooling      | Git, GitHub, Docker (planned), automated tests (planned) |

## Current Development Status
This repository currently contains **only the project foundation**:
repository structure, documentation, and configuration. No backend,
frontend, database, or AI code has been implemented yet.

Planned upcoming milestones (not yet started):
- [ ] Backend project scaffolding (FastAPI app skeleton)
- [ ] Frontend project scaffolding (React + Vite + TypeScript skeleton)
- [ ] Database schema design
- [ ] Candidate registration/profile
- [ ] Recruiter/HR functionality
- [ ] Job creation
- [ ] Resume upload
- [ ] Resume information extraction
- [ ] Candidate-job matching
- [ ] AI-assisted screening with explainable scores
- [ ] Candidate ranking
- [ ] Application tracking / recruitment pipeline
- [ ] Recruiter analytics

## Team Roles
| Member    | Responsibility                                             |
|-----------|--------------------------------------------------------------|
| Person 1  | Backend, AI/ML, backend infrastructure (FastAPI, database, AI layer) |
| Person 2  | Frontend (React, TypeScript, Vite, UI/UX)                     |

## Getting Started
> Placeholder — setup instructions will be added once the backend and
> frontend scaffolding exist.

### Prerequisites
_To be documented._

### Backend Setup
_To be documented._

### Frontend Setup
_To be documented._

### Database Setup
_To be documented._

### Running Tests
_To be documented._

## Documentation
Further documentation lives in [`docs/`](docs/), including architecture
notes, API documentation, setup guides, and meeting notes as the project
progresses.

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md) for collaboration guidelines and
[DEVELOPMENT.md](DEVELOPMENT.md) for the intended development workflow.

## License
This project is licensed under the MIT License — see [LICENSE](LICENSE).
