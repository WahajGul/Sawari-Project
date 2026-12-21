# Contributing to Sawari

Thanks for helping build Sawari. This guide covers local setup, the workflow we follow, and the standards we expect in a pull request.

Read [`PLAN.md`](./docs/PLAN.md) first. It is the source of truth for the schema, endpoints, business rules, and milestones.

## Before you start

- Pick work from the current milestone in the plan, or ask the team lead before starting something new.
- Comment on the issue or task you are taking so two people don't build the same thing.
- If a task needs a schema change, say so early. Schema changes ripple into everyone's branch.

## Local setup

### Prerequisites

- Node.js LTS (22 or newer), npm or pnpm
- Git
- Docker (local PostgreSQL)
- Expo Go on a phone, or an emulator
- VS Code with the ESLint and Prettier extensions is recommended

### First run

```bash
git clone <repository-url>
cd Sawari-Project

# Database
docker run --name sawari-db -e POSTGRES_PASSWORD=dev123 -p 5432:5432 -d postgres:16

# API
cd api
npm install
cp .env.example .env        # fill in DATABASE_URL and the Google client ID
npm run db:migrate
npm run dev                 # http://localhost:3000/health

# App (in a second terminal)
cd app
npm install
npx expo start
```

Use `npx expo install <package>` instead of `npm install <package>` for anything Expo-related, so the version matches the SDK.

### Daily loop

```bash
git checkout main && git pull
git checkout -b feat/short-description
# ... work ...
npm run lint && npm test    # in api/ and app/ as relevant
```

## Workflow

### Branches

Branch from an up-to-date `main` and use a prefix:

| Prefix | Use for |
|---|---|
| `feat/` | New feature |
| `fix/` | Bug fix |
| `refactor/` | Restructuring without behavior change |
| `docs/` | Documentation only |
| `chore/` | Tooling, dependencies, CI |

Examples: `feat/post-ride`, `fix/seat-race`, `docs/test-checklist`.

### Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(bookings): accept a booking in one transaction
fix(rides): return seat when a confirmed booking is cancelled
docs(readme): document the local Postgres setup
```

Keep each commit focused. Do not mix formatting-only changes with logic changes.

### Pull requests

- Keep PRs small enough to review in one sitting. Split large features into stacked PRs.
- Title the PR like a commit, e.g. `feat(rides): search by area and time window`.
- Describe what changed, how you tested it, and anything reviewers should look at closely.
- Link the task or issue.
- Get **one review** before merging. Anything touching **bookings or migrations needs two reviewers**.
- Rebase or merge `main` into your branch before merging; do not merge with failing checks.
- Squash-merge to keep `main` history readable.

## Code standards

### General

- TypeScript everywhere, `strict` on. Avoid `any`; if you must use it, explain why in a comment.
- Match the structure, naming, and patterns of the code around you.
- Validate input at the boundary (route or screen) and keep business logic in `api/src/services/`.
- Return the standard response shape: `{ data, error }`. Throw `AppError(code, message, status)` and let the error middleware format it.
- Never log secrets, session tokens, or full request bodies containing tokens.

### API

- Routes stay thin: parse, authorize, call a service, respond.
- All protected routes go through the auth middleware, which resolves the session token hash and attaches the user.
- Status codes: `400` validation, `401` unauthenticated, `403` not allowed, `404` missing, `409` conflict (no seats, duplicate booking), `422` business rule violation.
- Any check that protects data integrity belongs in the service, not only in the app.

### Mobile

- Follow the planned navigation: login and register stack before the bottom tabs (Rides, Book, Post, My Rides, Profile).
- Use TanStack Query for server data and a small auth store for the session token.
- Store the token in `expo-secure-store`, never in AsyncStorage or source code.
- Handle the three states of every screen: loading, empty, error. An empty ride list needs a useful message, not a blank view.
- Keep screens free of raw `fetch` calls; go through the typed API client in `app/src/api/`.

## Database changes

1. Edit `api/src/db/schema.ts`.
2. Run `npm run db:generate` and review the generated SQL in `api/src/migrations/`.
3. Run `npm run db:migrate` locally and confirm the API still works.
4. Commit the schema change and the migration together, in the same PR.
5. Never edit a migration that has already been merged — add a new one.

Migrations run as the migration user that owns the schema. The app connects as `sawari_app`, which only has `SELECT`, `INSERT`, `UPDATE`, and `DELETE` on application tables.

## Rules that must not break

These are the invariants from [`PLAN.md`](./docs/PLAN.md#5-key-business-rules). If your change touches them, add or update a test in the same PR.

- **No overselling.** Accepting a booking decrements `seats_left` with a conditional update inside a transaction (`seats_left > 0` and `status = 'open'`). A failed update means no seats, and the request fails cleanly with `409`.
- **Capacity.** Bike rides carry exactly one passenger; cars carry `seats - 1`.
- **No self-booking.** A driver cannot book their own ride.
- **Fare offers.** An offer must be positive and at least 50% of the listed fare.
- **Cancellations.** Cancelling a confirmed booking returns the seat in the same transaction. Cancelling a ride cancels all open requests and notifies passengers.
- **Ratings.** Only after departure time, only once per booking, score between 1 and 5.
- **Approval.** New accounts start as `pending`: they can browse but cannot post or book until an admin verifies them.

## Testing

Before pushing:

```bash
cd api && npm run lint && npm test
cd app && npm run lint && npx tsc --noEmit
```

Expectations:

- **Unit tests** (Vitest) for fare rules, seat rules, capacity, and offer validation.
- **Integration tests** (Supertest with a test Postgres database) for the booking flow, cancellations, admin approval, and the race for the last seat.
- **Migrations** must apply cleanly to an empty database.
- Bug fixes come with a test that fails before the fix.
- New screens get manual testing on at least one real device before the PR is merged.

Do not weaken or delete an existing test to make a PR pass. If a test looks wrong, raise it with the team first.

## Review checklist

A reviewer should be able to answer yes to all of these:

- [ ] The change matches the plan, or the plan is updated to match it.
- [ ] Input is validated and errors use the standard shape.
- [ ] Business rules above are enforced in the service layer and covered by tests.
- [ ] Schema change includes a migration; no migration was edited after merge.
- [ ] No secrets, tokens, or real student data in the diff.
- [ ] Lint, typecheck, and tests pass.
- [ ] Screens handle loading, empty, and error states.

## Security and data

- Never commit `.env`, service account keys, or client secrets. If you do, tell the team immediately and rotate the credential.
- Use fake names and student IDs in tests and seed data. Never commit real student records.
- Report a suspected vulnerability privately to the team lead instead of opening a public issue.

## Communication

- Update the milestone table in `PLAN.md` weekly, and flag a slipping week early.
- Ask questions in the team channel rather than sitting blocked; a short question is cheaper than a wasted evening.
- If scope grows, add it to the "Future" list in the plan instead of the current sprint.
- When a deadline slips, cut "should have" items first — never the booking transaction or its tests.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](./LICENSE).
