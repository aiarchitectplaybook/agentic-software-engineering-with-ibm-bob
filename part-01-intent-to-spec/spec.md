# AssetHub — MVP Spec

Derived from [`docs/intent.md`](./intent.md).

## 1. Overview

AssetHub is a REST API that lets an IT Asset Manager track hardware assets, the employees who receive them, and the assignments between the two. It runs on Node.js, TypeScript and Express, and stores data in IBM Db2.

The IT Asset Manager is the only persona.

## 2. Scope

**In scope**
- Create, update, list and get assets.
- Create, list and get employees.
- Assign an available asset to an employee, reclaim it, and list all assignments (active and returned).
- Sample data that `npm run seed` loads.

**Out of scope**
- Deleting assets or employees.
- Search, filters and sorting options (`?status=` and similar).
- Department views and per-asset history endpoints. History is read through `GET /assignments`.
- Any user interface, sign-in or authorization.
- Audit reports beyond the assignment records.

## 3. Requirements

| # | Requirement |
|---|---|
| R1 | Create, update, list and get assets. The asset tag is unique. Statuses are `AVAILABLE`, `ASSIGNED`, `IN_MAINTENANCE` and `RETIRED`. A new asset defaults to `AVAILABLE`. |
| R2 | Create, list and get employees. The email is unique. |
| R3 | Assign an `AVAILABLE` asset to an existing employee. If the asset is not `AVAILABLE` (it is `ASSIGNED`, `IN_MAINTENANCE` or `RETIRED`), return 400. If the employee or asset does not exist, return 404. A failure changes no data. |
| R4 | Reclaim an assignment. This sets its returned date and sets the asset back to `AVAILABLE`. |
| R5 | `ASSIGNED` is only set by assigning. An asset update cannot set it, and an update cannot change an `ASSIGNED` asset. The asset must be reclaimed first. |
| R6 | Two simultaneous assignments of the same asset cannot both succeed. |
| R7 | All lists are newest first: `CREATED_AT DESC, ID DESC`, and for assignments `ASSIGNED_AT DESC, ID DESC`. |
| R8 | Data persists across restarts. `npm run seed` resets the data to the sample set (see section 7). |
| R9 | Every query is parameterized (`?`). Repositories map UPPERCASE Db2 columns to camelCase DTOs. IDs are `INT GENERATED ALWAYS AS IDENTITY`. Foreign keys are enforced. |
| R10 | Errors never expose a Db2 stack trace or SQL error code. |
| R11 | Tests have more than 85% line coverage and `npm run lint` is clean. |

## 4. API

Base path `/api/v1`. Requests and responses are JSON with camelCase fields. Errors have the shape `{ "error": "message" }`.

| Method | Path | Body | Success | Errors |
|---|---|---|---|---|
| POST | `/assets` | `assetTag`, `category`, `status?` | 201 | 400 invalid; 409 `Asset tag already exists` |
| PATCH | `/assets/:id` | `category?`, `status?` | 200 | 400 invalid, `status` is `ASSIGNED`, or the asset is `ASSIGNED`; 404 |
| GET | `/assets` | | 200 | |
| GET | `/assets/:id` | | 200 | 404 |
| POST | `/employees` | `name`, `email`, `department` | 201 | 400 invalid; 409 `Employee email already exists` |
| GET | `/employees` | | 200 | |
| GET | `/employees/:id` | | 200 | 404 |
| POST | `/assignments` | `assetId`, `employeeId` | 201 | 400 asset not available; 404 asset or employee not found |
| POST | `/assignments/:id/reclaim` | | 200 | 400 already returned; 404 |
| GET | `/assignments` | | 200 | |

**Validation rules**
- `category` is free text and must not be empty.
- `status`, when given on create, must be one of the four statuses.
- The status codes follow one pattern: 400 for a rule violation, 404 for a missing record, 409 for a duplicate.

## 5. Data model

```sql
ASSETS (ID, ASSET_TAG VARCHAR(50) UNIQUE NOT NULL, CATEGORY VARCHAR(50) NOT NULL,
        STATUS VARCHAR(20) NOT NULL DEFAULT 'AVAILABLE', CREATED_AT TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP)
EMPLOYEES (ID, NAME VARCHAR(100) NOT NULL, EMAIL VARCHAR(255) UNIQUE NOT NULL,
           DEPARTMENT VARCHAR(100) NOT NULL, CREATED_AT TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP)
ASSET_ASSIGNMENTS (ID, ASSET_ID → ASSETS.ID, EMPLOYEE_ID → EMPLOYEES.ID,
                   ASSIGNED_AT TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP, RETURNED_AT TIMESTAMP NULL)
-- ID is INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY on all tables.
-- Indexes: ASSET_ASSIGNMENTS(ASSET_ID), ASSET_ASSIGNMENTS(EMPLOYEE_ID).
```

DTOs are `Asset`, `Employee` and `Assignment` (`returnedAt: Date | null`). They are the camelCase versions of the columns above.

## 6. Design

### Layers

Strict layers: **routes → services (rules) → repositories (SQL)**. No layer is skipped. The Express app is built in `app.ts`, and `server.ts` only calls `listen`.

```
src/
  app.ts  server.ts
  db/pool.ts            # one ibm_db pool, created at startup
  routes/ services/ repositories/   # assets, employees, assignments
  middleware/errorHandler.ts
  types/index.ts
migrations/001_initial_schema.sql
scripts/seed.ts         # npm run seed
```

### Transactions and concurrency

Assign and reclaim each take one connection from the pool and run `beginTransaction`, then both writes, then commit. On any error they roll back. Then they release the connection.

- **Assign:** the transaction starts with `SELECT … FOR UPDATE` on the asset row.
  - If the asset is missing, roll back and return 404.
  - If its status is not `AVAILABLE`, roll back and return 400.
  - Otherwise insert the assignment and set the asset to `ASSIGNED`.
  - A second simultaneous request waits for the lock, then sees `ASSIGNED` and returns 400.
- **Reclaim:** set `RETURNED_AT` where it is `NULL`, then set the asset to `AVAILABLE`. If no row was updated, return 400 when the assignment exists and 404 when it does not.

### Errors

Services throw a typed `AppError(status, message)`. The error middleware maps it to `{ "error": message }`. Db2 errors and anything else become 500 `Internal server error`, and the details are logged server-side only.

### Configuration

- npm scripts: `dev`, `migrate`, `seed`, `test` and `lint`.
- The API, `migrate`, `seed` and `dev` connect to the Db2 database 

## 7. Sample data

`npm run seed` wipes the data and loads:
- About 20 assets across all four statuses and several categories (laptop, monitor, mobile device).
- 10 employees in a few departments.
- Assignments that include both active and returned ones.

In the sample data, every `ASSIGNED` asset has exactly one active assignment, and no other asset does.

## 8. Testing

- **Services:** Jest unit tests with a mocked repository. They cover every rule in R3, R4, R5 and R6.
- **Routes:** a few Supertest tests against the real Express app, with mocked repositories. They cover status codes, the error shape and newest-first order.
- **No shared database in tests:** because `seed` wipes data.
- **Location and coverage:** tests sit next to the source files. The coverage gate is 85% lines.
- **Manual Db2 check:** a run of `migrate`, `seed` and `dev` against the database verifies connectivity, persistence, the `FOR UPDATE` lock clause and the success criteria in the intent.

## 9. Acceptance

The MVP is done when the success criteria in [`docs/intent.md`](./intent.md) hold:
1. The API starts, connects to the remote Db2 database, and the schema is created from the migrations.
2. An asset, an employee and an assignment can each be created, and each is still there after a restart.
3. Assigning an `AVAILABLE` asset sets it to `ASSIGNED`. Assigning any other status returns 400, and a missing employee returns 404. Neither failure changes data.
4. A duplicate asset tag returns 409.
5. No error response exposes a raw Db2 stack trace or SQL error code.
6. `npm test` passes with more than 85% coverage, and `npm run lint` reports no errors.


The dashboard follows the mockup in docs/mockups/.
