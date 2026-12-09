# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Use React 19 route components for each capability, the shared `getJson` client for every API request, and Bootstrap layout styles. Each screen must explicitly render loading, empty, success, and accessible error states. Workout suggestions will request the seeded demo user's email, `mona@example.com`.
- Logic tier decision: Keep `/api` route handlers thin and place validation and domain behavior in explicit functions in `octofitService.ts`. Return deliberate 4xx responses for bad input or missing referenced records; reserve 500 responses for unexpected server failures through the existing error middleware.
- Data tier decision: Use Mongoose schemas with required fields and ObjectId references for users and teams. Activity fields, team members, and workout metadata will be validated by the models. Seed data through stable upserts, preserve unrelated records, and reconcile an existing demo user's membership when the seed moves it to another team.
- Activity tracking approach: Validate `userId`, `teamId`, `type`, and `minutes` before writes. Reject malformed IDs and references that do not exist with 4xx responses, and do not fall through to Mongoose cast errors. Create the activity with ObjectId `user` and `team` references, a positive points value derived from the submitted duration, and the current `occurredAt` timestamp.
- Team management approach: Require a non-empty `name` and preserve the submitted `mascot` and `members`. Normalize member IDs only after validating them, create the team, and expose members as ObjectIds in API responses. A missing team name is a 400-level validation failure.
- Leaderboard approach: Aggregate `points` from activities for each team, sum the values, sort teams by descending total, assign ranks from 1 in sorted order, and expose only `teamName`, `totalPoints`, and `rank`. Team names missing from activity data will not appear unless they have a score.
- Workout suggestions approach: Decode the `:userEmail` route parameter, require a matching user, and inspect that user's recent activity type or the user's `fitnessGoal`. Match the first workout suggestion to the most relevant endurance, strength, or other seeded focus, and include a human-readable `reason`. Return a 4xx response for an unknown email.

## Test plan

- Implement in small test-driven slices: data and seed behavior, API behavior, then presentation behavior. Re-run the focused command after each slice before running builds.
- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Verifies Mongoose-required fields and seed/upsert behavior. A failure means a model schema or stable seeding and team-membership reconciliation is incomplete.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Verifies route status codes, service behavior, activity validation, leaderboard ordering, and workout lookup. A failure means the route/service contract or deliberate 4xx handling needs correction.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Verifies all React routes fetch the expected contract and render loading, empty, success, and error states. A failure means the component, shared API client, or accessible presentation behavior is incomplete.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Runs TypeScript type-checking without emitting output. A failure means the backend implementation has a type or module/API mismatch.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Runs React/TypeScript type-checking and creates the Vite production build. A failure means the frontend implementation has a type, module, JSX, or bundling mismatch.

The implementation is complete only when the data, API, and frontend tests pass and both builds succeed.
