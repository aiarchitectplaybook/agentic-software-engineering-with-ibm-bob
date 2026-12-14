# Product & Technical Intent: AssetHub

## 1. Product Vision & Problem Statement
IT Asset Managers struggle to track corporate hardware assets (laptops, monitors, mobile devices) assigned to employees. This leads to lost equipment and double-assignment.

**AssetHub** is a lightweight, reliable REST API that manages the lifecycle of hardware assets and enforces assignment integrity, using an enterprise-grade relational database (**IBM Db2**).

---

## 2. Proposed Outcome

AssetHub is a hardware asset management system that starts as a REST API. This first version, the MVP, is a simple asset tracker for one IT team, connecting to a Db2 database. Its responses should be consistent, predictable and easy to read.

### Three resources

The API exposes three resources:

- **Assets**: the hardware catalog. Create, update, list and fetch assets.
- **Employees**: the people who receive hardware. Create, list and fetch employees.
- **Assignments**: the record of which asset is with which employee. Assign an available asset to an employee, reclaim it when it comes back, and list the records, including returned ones.

Each list returns its records newest first.

### Three kinds of record

- **Asset**: asset tag (unique, e.g. `LAP-2024-001`), category (e.g. laptop, monitor or mobile device), and a status (`AVAILABLE`, `ASSIGNED`, `IN_MAINTENANCE` or `RETIRED`).
- **Employee**: name, email (unique), and the department they belong to.
- **Assignment**: the asset, the employee, the date it was assigned, and the date it was returned, if it has been.

### Sample data

AssetHub comes with sample data, so every resource has something in it the first time it starts: about twenty assets across every status and category, ten employees across a few departments, and assignments that include both active and returned ones.

### API conventions

Requests and responses are JSON with camelCase fields. Errors use the right HTTP status (400 for a rule violation, 404 for a missing record, 409 for a duplicate asset tag or employee email) and a short, sanitized message.

---

## 3. Affected Users and Systems

- IT Asset Managers, using the API.
- The only other system is the Db2 database, hosted on a remote VM.

---

## 4. Core Persona
- **IT Asset Manager:** Assigns, tracks, and reclaims hardware assets. This is the only persona in the MVP.

---

## 5. Functional Scope & User Stories

### Story 1: Asset Lifecycle Management
- **As an** IT Asset Manager,
- **I want to** create and update hardware assets with tags and categories,
- **So that** we have a central inventory catalog.
- **Acceptance Criteria:**
  - Asset tag must be unique (e.g., `LAP-2024-001`). A duplicate returns HTTP 409.
  - Statuses supported: `AVAILABLE`, `ASSIGNED`, `IN_MAINTENANCE`, `RETIRED`. A new asset defaults to `AVAILABLE`.
  - `ASSIGNED` is only set by assigning. An update cannot set it, and an update cannot change an `ASSIGNED` asset (returns HTTP 400). The asset must be reclaimed first.

### Story 2: Employee Asset Assignment (Core Flow)
- **As an** IT Asset Manager,
- **I want to** assign an available asset to an existing employee,
- **So that** employee equipment handoffs are formally recorded.
- **Acceptance Criteria:**
  - Only an `AVAILABLE` asset can be assigned. An `ASSIGNED`, `IN_MAINTENANCE` or `RETIRED` asset returns HTTP 400.
  - Cannot assign to a non-existent employee ID or asset ID (returns HTTP 404).
  - On assignment, atomic state change: create record in `ASSET_ASSIGNMENTS` and update asset status to `ASSIGNED`.
  - Two simultaneous requests for the same asset cannot both succeed.

### Story 3: Asset Reclaim and Assignment History
- **As an** IT Asset Manager,
- **I want to** reclaim an assigned asset when it comes back,
- **So that** it can be assigned again.
- **As an** IT Asset Manager,
- **I want to** list all assignment records, newest first,
- **So that** I can see which asset is with which employee, and what has been returned.
- **Acceptance Criteria:**
  - Reclaiming sets the returned date and the asset status to `AVAILABLE`, in one atomic change.
  - Reclaiming an assignment that is already returned returns HTTP 400. A non-existent assignment returns HTTP 404.

---

## 6. Constraints

- The technology is Node.js (v18+), TypeScript, Express.js and IBM Db2, kept as simple as possible.
- The code keeps three layers and no layer is skipped: routes, then services (business rules), then repositories (database access).
- Every record added is still there after a restart of the API.
- `npm run seed` resets the data to the sample data.
- The tests are unit tests for the services and a few integration tests for the API routes, with more than 85% coverage. Both use mocked repositories, so the tests never touch the database.
- Not in the MVP: deleting assets or employees, search, sorting or filters, a user interface, sign-in, department views, or an audit report beyond the assignment records.

---

## 7. Success Criteria

1. The API starts and connects to the remote Db2 database, and the schema is created from the SQL migrations.
2. An asset, an employee and an assignment can each be created through the API, and each one is still there after a restart of the API.
3. Assigning an `AVAILABLE` asset to an existing employee succeeds and sets the asset status to `ASSIGNED`. Assigning an `ASSIGNED`, `IN_MAINTENANCE` or `RETIRED` asset returns HTTP 400, and assigning to a non-existent employee returns HTTP 404. Neither failure changes any data.
4. Creating an asset with a duplicate asset tag is rejected with HTTP 409.
5. No error response exposes a raw Db2 stack trace or SQL error code.
6. `npm test` passes with more than 85% coverage, and `npm run lint` reports no errors.
