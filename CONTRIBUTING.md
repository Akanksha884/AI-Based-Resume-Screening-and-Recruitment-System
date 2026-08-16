# Contributing Guide

This is a two-person academic project. These guidelines keep our collaboration
organized and our Git history clean and understandable — both for grading and
for our own sanity.

## Team Roles
- **Person 1** — Backend, AI/ML, backend infrastructure
- **Person 2** — Frontend

Roles indicate primary ownership, not strict boundaries. Cross-review of each
other's work is encouraged.

## Branching Strategy
- `main` — always kept stable and working. Nothing broken is merged here.
- Feature branches — all work happens on a branch created from `main`, named
  descriptively, e.g.:
  - `backend/setup-fastapi-skeleton`
  - `frontend/setup-vite-project`
  - `ai/resume-parser-prototype`
  - `docs/architecture-notes`

## Commit Message Convention
We use [Conventional Commits](https://www.conventionalcommits.org/) style
prefixes to keep history readable:

| Prefix       | Use for                                         |
|--------------|--------------------------------------------------|
| `feat:`      | A new feature                                    |
| `fix:`       | A bug fix                                        |
| `docs:`      | Documentation-only changes                       |
| `chore:`     | Repository/project maintenance, no source change |
| `refactor:`  | Code change that neither fixes a bug nor adds a feature |
| `test:`      | Adding or updating tests                         |
| `style:`     | Formatting only, no logic change                 |

Example: `feat: add job posting endpoint`

## Pull Requests
- Every change to `main` goes through a Pull Request, even on a two-person
  team — this creates a review trail and avoids accidental breakage.
- Keep PRs small and focused on a single change where possible.
- Write a short description of **what** changed and **why**.
- The other team member should review and approve before merging.

## Code Review Expectations
- Be respectful and constructive — we are both still learning.
- Reviewers should check for clarity, not just correctness.
- It is okay to ask "why" — a review is also a learning opportunity.

## Issue Tracking
- Use GitHub Issues to track planned work, bugs, and ideas.
- Link Pull Requests to the Issue they resolve where applicable.

## Keeping the Project Clean
- Do not commit secrets, credentials, or `.env` files (see `.gitignore`).
- Do not commit build artifacts, dependency folders (`node_modules/`,
  virtual environments), or IDE-specific files.
- Do not add placeholder/fake implementation files just to make folders look
  "complete" — empty planned folders are fine and expected at this stage.

## Communication
- Significant design decisions should be documented in `docs/` rather than
  only discussed verbally, so both team members (and graders) can trace the
  reasoning later.
