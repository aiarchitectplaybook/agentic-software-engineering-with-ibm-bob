# AssetHub — MVP Implementation Plan

Derived from [`docs/intent.md`](./intent.md) and [`docs/spec.md`](./spec.md). No code is written by this plan. The repository is currently docs only, so every file below is new.

Requirement IDs (R1–R11) refer to the table in spec section 3.

## 1. Files that change

### Project setup (new)

| File | Purpose |
|---|---|
| `package.json` | Dependencies (`express`, `ibm_db`, `dotenv`; dev: `typescript`, `ts-node-dev`, `jest`, `ts-jest`, `supertest`, `eslint`, type packages). Scripts: `dev`, `migrate`, `seed`, `test`, `lint`. |
| `tsconfig.json` | Strict TypeScript, Node 18 target. |
| `jest.config.ts` | `ts-jest`, tests next to source, coverage threshold 85% lines. |
| `eslint.config.mjs` | TypeScript lint rules (`npm run lint` must be clean). |
| `.gitignore` | `node_modules`, `.env`, `dist`, `coverage`. |

### Database (new)

| File | Purpose |
|---|---|
| `migrations/001_initial_schema.sql` | `ASSETS`, `EMPLOYEES`, `ASSET_ASSIGNMENTS`, identity PKs, FKs, unique constraints, two indexes (R9). |
| `scripts/migrate.ts` | Runs the SQL migrations for `npm run migrate`. The spec lists the script but not this file. |
| `scripts/seed.ts` | Wipes and loads about 20 assets, 10 employees and mixed assignments (R8). |

### Application (new)

| Layer | Files |
|---|---|
| Entry | `src/app.ts` (builds Express app, mounts `/api/v1`, error middleware), `src/server.ts` (only `listen`). |
| Types | `src/types/index.ts` (`Asset`, `Employee`, `Assignment`, status type, `AppError`). |
| Middleware | `src/middleware/errorHandler.ts` (R10). |
| Routes | `src/routes/assets.ts`, `employees.ts`, `assignments.ts` |
| Services | `src/services/assetService.ts`, `employeeService.ts`, `assignmentService.ts` |
| Repositories | `src/repositories/assetRepository.ts`, `employeeRepository.ts`, `assignmentRepository.ts` |

### Tests (new, next to source)

- `src/services/assetService.test.ts`, `employeeService.test.ts`, `assignmentService.test.ts`
- `src/middleware/errorHandler.test.ts`
- `src/routes/assets.test.ts`, `employees.test.ts`, `assignments.test.ts` (Supertest)
- Repository mapping tests with a mocked `ibm_db` connection, so the coverage gate holds without a real database.

### Existing files

- `docs/intent.md`, `docs/spec.md`, `AGENTS.md`: no change.
- `docs/mockups/dashboard.html`: not touched. See risk 8.

## 2. Order of work (phases)

Each phase ends with `npm run lint` and `npm test` passing. Later phases depend on the earlier ones.

### Phase 0: Scaffold
1. `package.json`, `tsconfig.json`, `eslint.config.mjs`, `jest.config.ts`, `.gitignore`.
2. `npm install`.
3. Gate: lint and an empty Jest run succeed.

### Phase 1: Foundation
1. `src/types/index.ts` with the DTOs and `AppError`.
2. `src/middleware/errorHandler.ts` and its unit test.
3. `src/db/pool.ts`.
4. `src/app.ts` and `src/server.ts`, with the error handler wired and a mounted `/api/v1` router.
5. Gate: error-handler tests pass.

### Phase 2: Schema and sample data
1. `migrations/001_initial_schema.sql` and `scripts/migrate.ts`.
2. `scripts/seed.ts`.
3. Run `npm run migrate` and `npm run seed`. This is the first real Db2 contact, and it catches DDL and connectivity problems before any feature code depends on them.

### Phase 3: Assets and employees (R1, R2, R5, R7, R9)
1. Repositories for assets and employees: parameterized SQL, uppercase to camelCase mapping, `ORDER BY CREATED_AT DESC, ID DESC`.
2. Services: tag and email uniqueness mapped to 409, validation, default status, and the R5 rules (PATCH cannot set or change `ASSIGNED`).
3. Routes for assets and employees.
4. Unit tests for the services, then Supertest tests for the routes.

### Phase 4: Assignments (R3, R4, R6, R7)
1. Assignment repository with transaction helpers: `beginTransaction`, `SELECT … FOR UPDATE`, insert, update, commit, rollback, release.
2. `assignmentService.assign`: lock the asset row, then return 404 for a missing asset or employee, 400 for an asset that is not `AVAILABLE`, otherwise insert the assignment and set the asset to `ASSIGNED`.
3. `assignmentService.reclaim`: conditional update on `RETURNED_AT IS NULL`, then set the asset to `AVAILABLE`. Return 400 if already returned and 404 if missing.
4. Routes: `POST /assignments`, `POST /assignments/:id/reclaim`, `GET /assignments`.
5. Unit tests for every branch, then route tests.

### Phase 5: Hardening and acceptance
1. Check coverage against the 85% gate and close gaps.
2. Manual Db2 verification (section 4, end-to-end).
3. Walk through the six acceptance items in spec section 9.

## 3. Risks

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| 1 | `ibm_db` native install fails (compiler, Node version, driver download blocked). | Nothing runs. | Install in Phase 0. Pin Node 18+. Record any workaround in the README. |
| 2 | Db2 is unreachable. | `dev`, `migrate` and `seed` cannot be verified. | Test connectivity in Phase 2, before feature work. Unit and route tests do not depend on it. |
| 3 | The `FOR UPDATE` lock behaves differently than assumed on this Db2 version, such as isolation level or a missing `WITH RS`/`USE AND KEEP EXCLUSIVE LOCKS` clause. This is the core of R6. | Double assignment is possible. | Mocks cannot prove this. Verify with a real concurrent test (section 4). Adjust the SQL clause if needed. |
| 4 | Transaction or connection handling leaks connections after an error (a missing rollback or release). | The pool is exhausted over time. | Use one `try/catch/finally` that always rolls back and releases. Unit-test the failure paths with a mocked connection. |
| 5 | Db2 returns uppercase keys and driver-specific types, such as timestamps as strings. | Wrong field names or types in responses. | Map in one place per repository. Test the mapping, including `returnedAt: null`. |
| 6 | Db2 duplicate errors (SQLSTATE 23505) are not recognized, so 409 never fires. | Duplicate returns 500. | Translate the unique-violation error in the repository or service into `AppError(409)`. Never put the SQL code in the response (R10). |
| 7 | Mocked tests give false confidence because they never run real SQL. | SQL errors reach production. | Keep the manual Db2 check in Phase 5. Keep SQL in repositories so it can be reviewed in one place. |
| 8 | The last line of `docs/spec.md` says "The dashboard follows the mockup in docs/mockups/". This conflicts with `docs/intent.md`, which has no user interface in the MVP, and with `AGENTS.md`. | Scope creep. | Treat it as out of scope and do not build any UI. Ask the spec owner to remove the line. |
| 9 | `seed` wipes data. | Data loss on a shared database. | Seed only on the dedicated AssetHub database. Delete in FK-safe order (assignments, then assets and employees). |
| 10 | Sample data breaks the invariant that every `ASSIGNED` asset has exactly one active assignment and no other asset does. | Inconsistent demo data. | Build the seed assignments from the same list as the asset statuses, and check with a query after seeding. |
| 11 | The error middleware leaks details for non-`AppError` errors (R10). | Security failure. | Return a fixed 500 `Internal server error`, log details server-side only. Test with a fake Db2 error. |

## 4. Proof

Unit tests use Jest with mocked repositories. End-to-end tests are in two forms: Supertest against the real Express app with mocked repositories (automated), and a manual run(the only way to prove persistence, locking and real SQL).

### Unit tests (Jest, mocked repositories)

**`assetService`**
- Create with no status defaults to `AVAILABLE` (R1).
- Create with an invalid status or empty category returns 400.
- Create with a duplicate asset tag returns 409 `Asset tag already exists`.
- Update with `status: ASSIGNED` returns 400 (R5).
- Update of an `ASSIGNED` asset returns 400 (R5).
- Update of a missing asset returns 404.
- Update of an `AVAILABLE`, `IN_MAINTENANCE` or `RETIRED` asset succeeds.
- Get of a missing asset returns 404.

**`employeeService`**
- Create succeeds with valid input.
- Missing name, email or department returns 400.
- Duplicate email returns 409 `Employee email already exists`.
- Get of a missing employee returns 404.

**`assignmentService`**
- Assign an `AVAILABLE` asset to an existing employee: creates the assignment and sets the asset to `ASSIGNED`, then commits (R3).
- Assign an `ASSIGNED`, `IN_MAINTENANCE` or `RETIRED` asset returns 400, rolls back, and writes nothing (R3).
- Assign with a missing asset or employee returns 404, rolls back, and writes nothing (R3).
- A repository error during assign rolls back and releases the connection.
- Concurrent assign (R6): the second call sees the status `ASSIGNED` after the lock and returns 400.
- Reclaim an active assignment sets `RETURNED_AT` and sets the asset to `AVAILABLE`, in one transaction (R4).
- Reclaim an already returned assignment returns 400.
- Reclaim a missing assignment returns 404.
- A repository error during reclaim rolls back and releases the connection.

**`errorHandler`**
- `AppError` maps to its status and `{ "error": message }`.
- A raw Db2 error becomes 500 `Internal server error`, with no stack trace or SQL code in the body (R10).

### End-to-end: Supertest against the real Express app (mocked repositories)

- `POST /api/v1/assets` returns 201, 400 and 409, and the error body is `{ "error": "..." }`.
- `PATCH /api/v1/assets/:id` returns 200, 400 for `ASSIGNED` input, 400 for an `ASSIGNED` asset, and 404.
- `GET /api/v1/assets` and `GET /api/v1/assets/:id` return 200 and 404, and the list is newest first.
- `POST`, `GET` list and `GET` by id for `/api/v1/employees` return 201, 400, 409, 200 and 404.
- `POST /api/v1/assignments` returns 201, 400 and 404.
- `POST /api/v1/assignments/:id/reclaim` returns 200, 400 and 404.
- `GET /api/v1/assignments` returns 200 with active and returned records, newest first.
- A forced internal error returns 500 with no stack trace or SQL code.
- Responses use camelCase fields only.

### End-to-end: manual run against the Db2

| Check | Pass condition | Covers |
|---|---|---|
| `npm run migrate` | Schema is created with no errors. Re-running does not corrupt data. | Success criterion 1 |
| `npm run seed` | About 20 assets across 4 statuses and several categories, 10 employees, and mixed assignments. An SQL check confirms every `ASSIGNED` asset has exactly one active assignment and no other asset has one. | R8 |
| `npm run dev` | The API starts and connects. | Success criterion 1 |
| Create an asset, an employee and an assignment, restart the API, then `GET` each | All three are still there. | Success criterion 2, R8 |
| Assign an `AVAILABLE` asset | 201, asset becomes `ASSIGNED`. | Success criterion 3 |
| Assign an `ASSIGNED`, `IN_MAINTENANCE` and `RETIRED` asset | 400 each, no data change. | Success criterion 3 |
| Assign to a missing employee or asset | 404, no data change. | Success criterion 3 |
| Create a duplicate asset tag and a duplicate employee email | 409 each. | Success criterion 4 |
| Send two simultaneous `POST /assignments` for the same asset | One 201 and one 400. Only one active assignment exists afterwards. | R6, `FOR UPDATE` |
| Reclaim, then reclaim again | 200, asset `AVAILABLE`, then 400. | R4 |
| Trigger a database error, such as a bad foreign key | 500 `Internal server error` with no SQL code or stack trace. | Success criterion 5 |
| `npm test -- --coverage` and `npm run lint` | Tests pass, coverage above 85% lines, lint has no errors. | Success criterion 6, R11 |

### Definition of done

Every unit and Supertest test passes, every manual check passes, and the six acceptance items in spec section 9 hold.
