# Project Instructions

## Stack (fixed - do not change without an ADR)
- Backend `backend/`: Python 3.11+, Flask, SQLAlchemy, Alembic, Flask-JWT-Extended, pytest, ruff, Marshmallow.
- Frontend `frontend/`: React 18, Vite, TypeScript, SASS modules, Tailwind CSS, Tanstack, Vitest + React Testing Library, ESLint/Prettier, pnpm, Playwrite.
- Database: SQLite for dev and test. It will be located in the `db/` directory.
- All the api are builded first in the backend with pytghon flask framework and then the frontend will call REST api directly.
- API: REST under `/api/*`.
- Roles: `customer` and `admin`.

## Source of truth - read in this order before any task
1. `docs/requirements.md`
2. `docs/analysis.md`
3. `docs/ARCHITECTURE.md` and `docs/adr/*.md`
4. `docs/plan.md` (roadmap index, ticket status, dependencies, estimates, and links)
5. `docs/tickets/Ticket-*.md` (the single canonical, detailed ticket specification)

Each ticket has exactly one canonical `Ticket-*.md` file containing its full
specification. Do not create a separate `M01-*` specification or a second local
tracker-payload file. Keep `docs/plan.md` concise; update the canonical ticket
file first, then its plan summary. Derive any external tracker description from
the canonical file and record its ID and URL in that same file.
If code and docs disagree, stop and ask the user. Never silently "fix" the docs.

## Engineering rules
- TDD: write or extend tests first, implement, then run `pytest` (backend) and `pnpm test` (frontend) until green.
- Touch only files that belong to the tickets named in the current ticket. If you must touch something else, say so first and get the confirmation from the user.
- All the rest api will be implemented in the backedn by the python flask framework with the proper authentication and authorization.
- All the rest api except register, login, refresh token, reset/forgot password and verify email will be protected by the JWT access token.
- Transfers must be atomic (single DB transaction) and idempotent (client-supplied `idempotency_key`).
- Commit messages follow Conventional Commits: `feat(accounts): ...`, `fix(auth): ...`, `test(transfers): ...`, `docs: ...`, `ci: ...`.
- No secrets in code. Use `.env.example` with placeholder values.
- Do not commit any secrets or credentials to the repo. Use environment variables for sensitive information.
- Keep tickets `PROPOSED` until the user approves their scope; mark approved
  work `TODO` in the plan and canonical ticket file. Mark it `IN PROGRESS` when
  implementation starts. When implementation is verified and accepted, mark it
  `DONE` and update the ticket with completion notes. Plan approval alone does
  not approve individual ticket scopes or mean implementation is complete.
- Do not change the database schema without an ADR. If you need to, write an ADR first and get it approved.
- Do not alter the requirements or architecture without an ADR. If you need to, write an ADR first and get it approved.
- If you need to change the frontend stack (e.g., add a new library), write an ADR first and get it approved.
- If found any security vulnerability, report it to the project owner immediately. Do not fix it yourself without approval.
- Do not change the project structure without an ADR. If you need to, write an ADR first and get it approved.

## Instructions for commands
- All commands are run from the project root.
- First check either system have the python or python3 command available or not. 
- Then use the python or python3 command to run the backend commands.
- The similier check goes for the pip or pip3 command. Use the available one to install the dependencies.

## Commands
- Backend: `cd backend && [available python] -m venv .venv && . .venv/bin/activate && [available pip] install -r requirements-dev.txt && pytest`
- Frontend: `cd frontend && pnpm install && pnpm test && pnpm build`