# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working on the **daybits** codebase.

## Project Overview

**daybits** is a lifelog service — a personal journaling and daily-activity tracking application. The project is designed to be built iteratively with LLM assistance.

**README translation**: "lifelog サービスを LLM に作らせてみる" → "Let's have an LLM create a lifelog service"

## Repository State

This project is in its **initial/greenfield phase**. As the codebase grows, keep this file updated to reflect:

- Actual tech stack and dependencies
- Real directory structure
- Working commands (build, test, lint, run)
- Patterns found in the code

---

## Development Workflow

### Git Branches

- `master` — stable, production-ready code
- Feature branches should be named `feature/<short-description>`
- Bugfix branches: `fix/<short-description>`
- Claude-generated branches follow: `claude/<description>-<session-id>`

### Commit Conventions

Use concise, imperative commit messages:

```
Add user authentication module
Fix date parsing in log entry form
Refactor database connection pooling
```

- One logical change per commit
- Reference issue numbers where applicable: `Fix #42: correct timezone handling`

### Before Committing

Run all available checks before committing:

```bash
# (Update these as the project adds real tooling)
npm run lint        # or equivalent linter
npm run test        # or equivalent test runner
npm run build       # verify the build passes
```

---

## Architecture Guidance

When implementing features for a lifelog service, prefer:

### Data Model Considerations

- **Entries**: timestamped records of activity, notes, or events
- **Tags/Categories**: flexible categorization of entries
- **Users**: authentication and ownership of data
- **Attachments**: optional media associated with entries

### API Design Principles

- RESTful endpoints or GraphQL — decide and document before implementation
- Version the API from the start (`/api/v1/...`)
- Return consistent JSON error shapes: `{ error: { code, message } }`
- Use ISO 8601 for all timestamps (include timezone)

### Frontend Principles (if applicable)

- Prioritize fast time-to-first-log UX — minimal friction to capture a log entry
- Progressive enhancement where possible
- Accessible by default (WCAG AA)

---

## Coding Conventions

These conventions apply regardless of the final tech stack chosen:

### General

- **No magic numbers** — use named constants
- **Explicit over implicit** — avoid clever shorthand that obscures intent
- **Small functions** — each function should do one thing
- **Avoid premature abstraction** — don't generalize until there are at least three concrete use cases

### Error Handling

- Always handle errors explicitly; never swallow exceptions silently
- Log errors with enough context to reproduce the issue
- Return meaningful error messages to clients (without leaking internals)

### Security

- Never store plaintext passwords — use bcrypt or equivalent
- Sanitize and validate all user input at the boundary
- Use parameterized queries / ORM to prevent SQL injection
- Set appropriate CORS policies
- Do not commit secrets, API keys, or credentials — use environment variables

### Testing

- Write tests alongside new features, not after
- Prefer testing behavior over implementation details
- Maintain a fast unit test suite; keep integration tests separate
- Aim for meaningful coverage, not 100% line coverage for its own sake

---

## Environment Variables

Document all required environment variables here as they are added. Example pattern:

```
DATABASE_URL=        # Connection string for the database
SECRET_KEY=          # Application secret (JWT signing, sessions, etc.)
PORT=                # Port the server listens on (default: 3000)
NODE_ENV=            # development | test | production
```

Never commit a `.env` file. Provide a `.env.example` with placeholder values.

---

## Adding New Features

1. Understand the existing code before writing new code — read relevant files first
2. Write the smallest change that satisfies the requirement
3. Add or update tests
4. Update this CLAUDE.md if the change affects project conventions, structure, or commands
5. Commit with a clear message

## Updating This File

Update CLAUDE.md whenever:

- A tech stack decision is made (language, framework, database, etc.)
- New tooling is added (linter, formatter, test runner, CI)
- The directory structure changes significantly
- New conventions are established by the team/project
- Build or run commands change

---

## Current Status

| Area | Status |
|------|--------|
| Project initialization | Not started |
| Tech stack decision | Not made |
| Database setup | Not started |
| Authentication | Not started |
| Core log entry CRUD | Not started |
| Frontend | Not started |
| CI/CD | Not started |
| Deployment | Not started |

*Update this table as work progresses.*
