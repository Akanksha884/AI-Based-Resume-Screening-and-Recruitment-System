# Development Workflow

This document describes the **intended** high-level development workflow for
this project. It will be expanded with concrete commands and tooling once the
backend and frontend scaffolding are in place.

## Guiding Principles
1. `main` is always in a working state.
2. All work happens on feature branches, merged via Pull Request.
3. Each layer (backend, frontend, AI, database) is developed and testable as
   independently as reasonably possible.
4. Configuration and secrets are never committed — they are provided through
   environment files that are git-ignored (see `.gitignore`).
5. Documentation is updated alongside code changes, not as an afterthought.

## Planned Repository Layout
```
ai-resume-screening/
├── backend/     # FastAPI application (API, business logic, auth)
├── frontend/    # React + TypeScript + Vite application
├── ai/          # AI/NLP components (resume parsing, matching, LLM integration)
├── database/    # Database schema, migrations, seed data
├── docs/        # Project documentation
├── tests/       # Automated tests, mirroring backend/frontend/ai
├── scripts/     # Developer utility and automation scripts
└── ...          # Root-level project files (README, LICENSE, etc.)
```

## Planned High-Level Workflow (once scaffolding exists)
1. **Backend (Person 1)**
   - Develop the FastAPI application inside `backend/`.
   - Run locally with Uvicorn during development.
   - Connect to a local PostgreSQL instance for development/testing.
2. **Frontend (Person 2)**
   - Develop the React + TypeScript application inside `frontend/` using Vite.
   - Run the Vite dev server locally, pointed at the local backend API.
3. **AI Layer (Person 1, primarily)**
   - Developed inside `ai/`, initially runnable/testable independently of the
     web backend before being integrated as a service or library.
4. **Database**
   - Schema and migrations tracked inside `database/`.
   - Local development database configured via environment variables
     (never hardcoded).
5. **Testing**
   - Tests live in `tests/`, mirroring the structure of `backend/`,
     `frontend/`, and `ai/`.
   - Testing frameworks and CI will be introduced in a later stage.
6. **Docker (planned, later stage)**
   - Used to standardize local development and eventually deployment, once
     individual components are functional.

## Environment Configuration (planned)
- Each runnable component (`backend/`, `frontend/`, `ai/`) will have its own
  `.env.example` file documenting required environment variables, once those
  components exist.
- Actual `.env` files are never committed (see `.gitignore`).

## Definition of "Done" for a Task
A task is considered done when:
- The relevant code is implemented and runs locally without errors.
- Relevant documentation is updated.
- The change has been reviewed and merged into `main` via Pull Request.

## Next Steps (not yet started)
This document intentionally does not yet include concrete build/run commands,
since no backend, frontend, or AI scaffolding exists in the repository yet.
Those instructions will be added as each component is created.
## Development Status

Repository foundation completed. Application implementation has not started yet.