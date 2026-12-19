# Software Requirements Specification (SRS)

## Project: Acme Logistics — Fleet and HR Letters Backend

**Document Version:** 1.0
**Status:** Draft
**Authoring BMAD Agent:** Product Manager
**Project Type:** Backend Application (REST API)
**Source Documents:**
- [business-requirements.md](file:///C:/Users/Ikmat/acme-fleet-hr/aidlc-docs/requirements/business-requirements.md) (BRD v1.0, authored by Business Analyst)
- [brainstorm-acme-open-business-decisions.md](file:///C:/Users/Ikmat/acme-fleet-hr/_bmad-output/brainstorm-acme-open-business-decisions/brainstorm-acme-open-business-decisions.md)
- [ideas.md](file:///C:/Users/Ikmat/acme-fleet-hr/_bmad-output/brainstorm-acme-open-business-decisions/ideas.md)

---

## 1. Purpose, Scope & System Context

### 1.1 Purpose
This Software Requirements Specification (SRS) translates the Business Requirements Document (BRD) and all approved business and API design decisions into verifiable backend requirements, acceptance criteria, and edge cases for **Acme Logistics — Fleet and HR Letters Backend**.

### 1.2 Operational Context
Acme Logistics operates with:
- **80 trucks**
- **110 drivers**
- **3 client companies**
- **1 depot**
- **Reference timezone:** Dhaka time (`Asia/Dhaka`)

### 1.3 Scope
**In Scope (from BRD Section 5.1):**
- Backend REST API and versioned driver mobile API.
- Database design and implementation.
- Fleet document compliance validation and driver/vehicle assignment validation.
- Idempotent trip creation and end-trip handling.
- Client-company data isolation.
- Configurable HR rules, dry-run evaluation, and warning-letter generation (English and Bangla).
- Email delivery retry handling.
- API documentation and automated tests.

**Out of Scope (from BRD Section 5.2):**
- Building a mobile application.
- GPS tracking.
- Fuel management.
- Vehicle maintenance management.
- Bulk downloads.

---

## 2. Core Design Principle

> **"No Silent Guessing — Verify Explicitly & Configure as Data."**

Every business rule replaces silent assumptions with explicit verification, fail-closed safety checks (block when required data is missing or cannot be verified), and database-driven configuration maintainable without software releases.

---

## 3. Business Requirements Traceability (BR-01 to BR-13)

All 13 business requirements from the BRD are preserved below and mapped to their corresponding SRS sections:

| ID | BRD Requirement | Priority | SRS Section |
|---|---|---|---|
| **BR-01** | Expired driving licence must block assignment and trip start. | Critical | Section 4.1 |
| **BR-02** | Expired vehicle registration must block assignment and trip start. | Critical | Section 4.1 |
| **BR-03** | Expired vehicle insurance must block assignment and trip start. | Critical | Section 4.1 |
| **BR-04** | Document expiry checks must use Dhaka time. | Critical | Section 4.1 |
| **BR-05** | Driver trips must use a versioned mobile API. | High | Section 4.2 |
| **BR-06** | Retrying a trip request must not create a duplicate trip. | Critical | Section 4.2 |
| **BR-07** | Each client company's data must remain isolated. | Critical | Section 4.3 |
| **BR-08** | HR rules must be changeable without a software release. | High | Section 4.4, 4.5 |
| **BR-09** | Warning letters must respect configured cooldown rules. | High | Section 4.5 |
| **BR-10** | Warning letters must support English and Bangla. | High | Section 4.4 |
| **BR-11** | Failed email deliveries must be retryable. | High | Section 4.5 |
| **BR-12** | HR rules must support a dry-run mode that sends nothing. | High | Section 4.4 |
| **BR-13** | Letter templates must be treated as text, not executable code. | Critical | Section 4.4 |

---

## 4. Functional Requirements, Decisions & Acceptance Criteria

### 4.1 Fleet Document Compliance & Safety Rules
**Covers:** BR-01, BR-02, BR-03, BR-04, and Resolved Decision 1.

#### Reasoning Behind Key Decisions
- **Dhaka-time end-of-day boundary & 10:00 PM return cutoff:** A document expiring today is legally valid until 11:59:59 PM Dhaka time, but traffic and loading delays mean a trip estimated to return right at midnight risks becoming non-compliant mid-trip. Requiring an estimated depot return at or before **10:00 PM Dhaka time** provides an approximate 2-hour safety buffer.
- **No hardcoded padding/warning defaults:** Operational conditions differ between city and highway routes and may change over time, so Fleet Admin configures and adjusts City padding, Highway padding, and the assignment-time warning threshold as configuration data without software releases.
- **Increase-only dispatcher overrides & Fleet Admin route approval:** Preventing Dispatchers from inventing routes or shortening durations stops accidental or intentional bypassing of the 10:00 PM cutoff.
- **Dispatcher depot confirmation (Option 1):** A driver tapping `End Trip` in the mobile app is not proof that the truck has physically returned to the depot. Requiring physical verification by a Dispatcher prevents premature re-assignment.

#### Confirmed Requirements
1. **Dhaka-Time Expiry Boundary (BR-04):** All document expiry evaluations must use Dhaka time. A document expiring on today's calendar date remains valid until **11:59:59 PM** Dhaka time. From **12:00:00 AM** on the next calendar day, it is fully expired and all new vehicle/driver assignments and trip starts using it must be blocked.
2. **Strictest-Document Check (BR-01, BR-02, BR-03):** Every assignment and trip-start check must evaluate all three required documents: **Driver Licence**, **Vehicle Registration**, and **Vehicle Insurance**.
   - If *any* one of the three is already expired → block the assignment/trip start.
   - If *any* one of the three expires today → apply the 10:00 PM estimated depot-return cutoff.
3. **10:00 PM Estimated Depot-Return Cutoff:** On any required document's expiry date, a new trip may start only if its estimated return time to the depot is **at or before 10:00 PM Dhaka time**.
4. **Standard Route Table & Missing Routes:** Estimated trip durations must come from the approved Standard Route Table. Fleet Admin must create and approve any missing route before it can be used; Dispatchers cannot assign missing routes or enter temporary/custom durations.
5. **Configurable Delay Padding & Assignment Warning:**
   - Estimated return calculation uses general **City** or **Highway** delay padding with optional per-route overrides.
   - No fixed numeric defaults are defined in this specification for **City delay padding**, **Highway delay padding**, or the **assignment-time warning threshold**. All three must be **stored as configuration data** (never hardcoded), **entered by Fleet Admin before launch**, and **adjustable by Fleet Admin without a software release**.
   - An assignment-time warning is returned when the estimated return time is within the configured warning threshold of 10:00 PM.
6. **Duration Overrides:** Dispatcher duration overrides are **increase-only**. Shorter one-off trips require either a separate configured route or a **Fleet Admin override** with a mandatory reason recorded in an audit log.
7. **Start-Trip Re-Check & Fail-Closed:** The backend must re-check all three documents and the 10:00 PM estimated return rule at actual `Start Trip` (not only at assignment time). If route or estimate data is missing on a document's expiry date, the backend must **block the trip** (fail-closed).
8. **In-Progress Trips Crossing Midnight:** The backend must not automatically cancel or interrupt a trip that started before the cutoff. If a trip is still active when a required document expires at midnight, the backend must create a **compliance alert** for Fleet/HR review.
9. **Truck Depot Availability (Option 1 — Dispatcher Confirms):**
   - Driver ends trip → truck status becomes **`Trip Ended – Pending Depot Confirmation`**.
   - Dispatcher physically verifies return at the depot and selects **`Confirm at Depot & Mark Available`**.
   - Backend logs **who** confirmed and **when**, after which the truck becomes eligible for new assignments (subject to document and safety checks).
10. **Driver Active-Trip Guard:** A driver who already has an active trip must be blocked from starting another trip until the current trip is ended.

#### Acceptance Criteria & Edge Cases
- **AC-1.1:** Assigning or starting a trip when any of the 3 documents expired yesterday (or earlier in Dhaka time) returns a validation error and blocks the operation.
- **AC-1.2:** On a document's expiry date, starting a trip with `estimated_return <= 22:00` Dhaka time succeeds; starting with `estimated_return > 22:00` Dhaka time is blocked.
- **AC-1.3:** An assignment that passed at 2:00 PM but is started at 8:30 PM (now pushing estimated return past 10:00 PM) is **blocked** when `Start Trip` re-evaluates the rule.
- **AC-1.4:** Attempting to assign a route not present in the Standard Route Table, or a Dispatcher attempting to decrease a route duration, is rejected.
- **AC-1.5:** A Fleet Admin shortening a duration without providing a reason is rejected; with a reason, it succeeds and writes an audit log entry.
- **AC-1.6:** If `Start Trip` is called on a document's expiry date and route/padding configuration is missing, the trip is blocked (fail-closed).
- **AC-1.7:** A trip active at 12:00 AM Dhaka time when a document expires remains active and generates a compliance alert.
- **AC-1.8:** Attempting to assign a truck in `Trip Ended – Pending Depot Confirmation` status is blocked until a Dispatcher executes `Confirm at Depot & Mark Available`.
- **AC-1.9:** A driver with an active trip attempting to start a second trip is blocked.

---

### 4.2 Versioned Driver Mobile API & Trip Idempotency
**Covers:** BR-05, BR-06, and confirmed API/idempotency decisions.

#### Reasoning Behind Key Decisions
- **URL path versioning (`/api/v1/mobile/...`):** Allows the backend to evolve without breaking older versions of the driver mobile app that cannot all be updated simultaneously.
- **Mandatory `Idempotency-Key` on `Start Trip` and `End Trip`:** Mobile drivers experience poor connectivity and automatic app retries. Requiring an `Idempotency-Key` guarantees that retried requests return the original outcome without creating duplicate trip records.

#### Confirmed Requirements
1. **Versioned Mobile API (BR-05):** Driver-facing trip and compliance endpoints must be exposed under URL path versioning: `/api/v1/mobile/...`.
2. **Mobile API Capabilities:** The `/api/v1/mobile/` API must support:
   - Viewing the driver's assigned trip(s).
   - `Start Trip` and `End Trip`.
   - Viewing the driver's own warning letters (in English/Bangla).
   - Viewing the driver's own document expiry status.
3. **Mandatory Idempotency Key (BR-06):** Both `Start Trip` and `End Trip` endpoints must require an `Idempotency-Key` request header. Requests omitting this header must be rejected (fail-closed).
4. **Deduplication & Retention:** Idempotency keys must be stored **permanently on the trip record** (or retained for at least 7+ days in a dedicated idempotency store) with a unique constraint so concurrent or retried requests with the same key cannot create duplicate trips and instead return the original response.

#### Acceptance Criteria & Edge Cases
- **AC-2.1:** All driver mobile endpoints are accessible under `/api/v1/mobile/...`.
- **AC-2.2:** Calling `Start Trip` or `End Trip` without an `Idempotency-Key` header is rejected with a client error.
- **AC-2.3:** Retrying `Start Trip` with the exact same `Idempotency-Key` after a network interruption returns the already-created trip and does **not** create a second trip record.
- **AC-2.4:** Two concurrent `Start Trip` requests with the same `Idempotency-Key` result in exactly one trip record (enforced at the database/transaction level).
- **AC-2.5:** A driver calling `Start Trip` with a *different* `Idempotency-Key` while already on an active trip is blocked by the Driver Active-Trip Guard (Section 4.1).

---

### 4.3 Client-Company Data Isolation
**Covers:** BR-07 and confirmed multi-tenancy decisions.

#### Reasoning Behind Key Decisions
- **Server-derived `client_id` & clear ownership boundary:** Acme Logistics serves 3 client companies using a shared fleet of 80 trucks and 110 drivers. Trips and assignments belong to a specific client company, while trucks, drivers, HR rules, and warning letters remain internal to Acme Logistics. Deriving `client_id` strictly from authenticated server-side credentials prevents horizontal privilege escalation (a client guessing another client's trip ID).

#### Confirmed Requirements
1. **Data Ownership Boundary:**
   - **Client-owned (`client_id`):** Trips and assignments belong to a specific client company.
   - **Internal to Acme Logistics:** Trucks, drivers, HR rules, and warning letters are internal to Acme Logistics.
2. **Authentication & Server-Derived Scope:** Client-company users authenticate via JWT or API credentials scoped to their `client_id`. The backend must derive `client_id` exclusively from the authenticated identity on the server and never trust a `client_id` supplied in request bodies, query parameters, or path parameters for authorization.
3. **Strict Query Isolation (BR-07):** Every query executed on behalf of a client-company user must filter strictly by their server-derived `client_id`. Data belonging to one client company must never be visible to another client company.

#### Acceptance Criteria & Edge Cases
- **AC-3.1:** A user authenticated for Client A listing trips receives only Client A's trips.
- **AC-3.2:** A user authenticated for Client A requesting a specific trip ID belonging to Client B is denied (e.g., `404 Not Found` or `403 Forbidden`) and receives zero Client B data.
- **AC-3.3:** A user authenticated for Client A passing `client_id=<Client B>` in a query parameter or request body cannot access or create data for Client B.

---

### 4.4 HR Rule Configuration, Validation & Dry-Run
**Covers:** BR-08, BR-10, BR-12, BR-13, and Resolved Decision 2.

#### Reasoning Behind Key Decisions
- **Structured JSON / Fixed-Field Schema & plain-text templates:** Storing rules as structured data enables HR to manage policy without software releases (BR-08) while preventing arbitrary code execution or template injection (BR-13).
- **Strict save-time validation & dry-run preview:** Catching bad thresholds, missing translations, or unknown placeholders at save time—and letting HR preview affected drivers before activation—prevents accidental mass warning letters.
- **Forward-only edits:** Changing a rule must not rewrite historical compliance records or retroactively issue/cancel letters.

#### Confirmed Requirements
1. **Data-Driven Rule Format (BR-08):** HR rules must be stored and managed using a **Structured JSON / Fixed-Field Rule Schema** in the database so HR can create and update rules without a software release.
2. **Plain-Text Bilingual Templates (BR-10, BR-13):** Each rule must include both **English** and **Bangla** letter templates stored as plain text with approved safe placeholders. Templates must never be evaluated or executed as code.
3. **Strict Save-Time Validation:** Saving an HR rule must reject:
   - Invalid values (e.g., non-positive numbers).
   - Missing English or Bangla templates.
   - Unapproved or invalid placeholders.
4. **Dry-Run Preview (BR-12):** Before activating a rule, HR must be able to execute a dry-run preview showing which drivers would be affected and why, without generating, persisting, or emailing any warning letters.
5. **Forward-Only Edits:** Edits to active HR rules apply **forward-only** to future evaluations (never retroactively) and must be recorded in an audit log.

#### Acceptance Criteria & Edge Cases
- **AC-4.1:** Creating or updating a rule with a non-positive threshold, missing Bangla/English template, or unapproved placeholder (e.g., `{{__import__('os')}}` or unknown field) is rejected at save time.
- **AC-4.2:** Templates containing script/code syntax are rendered strictly as literal text and never executed.
- **AC-4.3:** Running a dry-run returns the list of matching drivers and trigger reasons while creating zero warning-letter records and sending zero emails.
- **AC-4.4:** Editing an active rule updates an audit log and does not alter previously generated warning letters.

---

### 4.5 Conflicting HR Rules, Cooldown & Duplicate Prevention
**Covers:** BR-09, BR-11, and Resolved Decisions 3, 4, 5.

#### Reasoning Behind Key Decisions
- **Highest-priority-wins & unique ranks:** Prevents a driver from receiving multiple overlapping warning letters for the same incident.
- **Per-rule cooldown (`per driver + per rule`):** Prevents spamming a driver for the same repeated issue while still allowing a different, unrelated rule to fire if triggered.
- **Business-key matching & original-letter-ID retries:** Guarantees that email network failures and retries never produce duplicate warning-letter records.

#### Confirmed Requirements
1. **Highest Priority / Severity Wins:** When multiple active HR rules match a trigger at the same time, **only the single highest-priority matching rule fires**.
2. **Unique Priority Ranks & Overlap Warning:**
   - Every active rule must have a **unique priority number**; duplicate priority ranks among active rules must be rejected at save time.
   - During Dry-Run or Save, if two active rules could match the same trigger, the system must display a **non-blocking overlap warning**.
3. **Per-Rule Configurable Cooldown (BR-09):**
   - Each HR rule configures its own `cooldown_days`, with a **default of 7 days**.
   - Cooldown scope is **per driver + per rule**: during an active cooldown window, the same rule cannot generate another warning letter for that driver, while a different rule may still fire if its conditions are met.
   - Cooldown windows are evaluated in **Dhaka time** with a safe minimum of **≥ 1 day** (or an Admin-configured minimum).
4. **Duplicate Letter Identification:** Duplicate warning letters are detected using the unique business key **`Driver + Rule + Trigger Period/Event + Cooldown`**.
5. **Email Retries Tied to Original Letter ID (BR-11):** Retrying a failed email delivery must always reuse the **existing warning letter ID** and must never create a second warning letter.
6. **Retry Exhaustion (`delivery_failed`):** The maximum email retry count is **5**. After **5 failed delivery attempts**, the backend must mark the warning letter status as **`delivery_failed`** for HR manual follow-up, without creating a duplicate letter.

#### Acceptance Criteria & Edge Cases
- **AC-5.1:** If two active rules match the same driver event simultaneously, only the rule with the higher priority rank generates a warning letter.
- **AC-5.2:** Saving an active rule with a priority number already used by another active rule is rejected.
- **AC-5.3:** Saving or dry-running a rule whose trigger overlaps another active rule succeeds (if valid) and returns a non-blocking overlap warning.
- **AC-5.4:** Driver A receives a letter from Rule X (`cooldown_days = 7`). Within 7 Dhaka calendar days, Rule X is blocked from generating another letter for Driver A, but Rule Y can still generate a letter for Driver A.
- **AC-5.5:** Creating a rule with `cooldown_days < 1` (or below Admin-configured minimum) is rejected.
- **AC-5.6:** Attempting to generate a letter with an already-existing business key (`Driver + Rule + Trigger Period/Event + Cooldown`) is prevented from creating a duplicate.
- **AC-5.7:** When email delivery fails and is retried up to 5 times, all attempts reference the same letter ID; after the 5th failed attempt, the letter status becomes `delivery_failed` and HR can view it for manual follow-up.

---

## 5. Non-Functional & Operational Constraints

1. **Timezone Consistency:** All document expiry checks (BR-04) and HR cooldown evaluations must use **Dhaka time (`Asia/Dhaka`)**.
2. **Fail-Closed Safety:** Missing route/estimate data on an expiry date, missing `Idempotency-Key` on trip state changes, or invalid HR rule configurations must be rejected/blocked rather than guessed.
3. **Configuration as Data:** Route tables, City/Highway delay padding, assignment-time warning thresholds, and HR rules must be stored as database configuration data and modifiable without software releases.
4. **Auditability:** Fleet Admin shorter-duration overrides (with mandatory reason), Dispatcher `Confirm at Depot & Mark Available` actions (who and when), and active HR rule edits must be logged.
5. **Security & Isolation:** Client data must never cross `client_id` boundaries (BR-07), and letter templates must never execute as code (BR-13).

---

## 6. Confirmed Requirements vs. Assumptions vs. Unresolved Details

### 6.1 Confirmed Requirements
- All **13 BRD requirements** (BR-01 through BR-13).
- All **5 Resolved Open Business Decisions** in [brainstorm-acme-open-business-decisions.md](file:///C:/Users/Ikmat/acme-fleet-hr/_bmad-output/brainstorm-acme-open-business-decisions/brainstorm-acme-open-business-decisions.md) (including max email retry count = **5** and no fixed defaults for City/Highway delay padding or assignment warning threshold).
- All **BR-05, BR-06, BR-07** design decisions confirmed during requirements review (`/api/v1/mobile/...` versioning, 4 driver mobile capabilities, mandatory `Idempotency-Key` on `Start Trip` and `End Trip` with permanent / 7+ day retention, client-owned trips/assignments vs. internal Acme resources, and server-derived `client_id` from JWT/API credentials).

### 6.2 Assumptions
- **Role-Based Access:** Distinct operational roles exist (e.g., Fleet Admin, Dispatcher, HR, Driver, and Client-Company User) and will be enforced via authentication/authorization middleware.
- **Mobile Client Behavior:** The external mobile app (out of scope to build) generates a unique `Idempotency-Key` per user action and reuses that same key when retrying after network failure.
- **Driver Language Preference:** Each driver record stores a preferred language (English or Bangla) so warning letters are generated in the appropriate template (BR-10).
- **Email Transport:** An external SMTP/email service is available for the backend to dispatch warning-letter emails and report delivery success/failure for retry tracking.

### 6.3 Unresolved Details (To Be Finalized Before Launch / During Application Design)
1. **Pre-Launch Fleet Admin Configuration Values (No Fixed Defaults in SRS):**
   - Initial **City delay padding** value.
   - Initial **Highway delay padding** value.
   - Initial **Assignment-time warning threshold** before 10:00 PM Dhaka time.
2. **Optional Admin-Configured Minimum Cooldown:** Whether the HR cooldown minimum remains `1 day` or a higher Admin-configured minimum.
3. **Technical Schema & API Contract Details (Application Design Scope):**
   - Exact list of structured HR rule trigger types/fields and approved plain-text template placeholders.
   - Exact error codes, HTTP status codes, and JSON payloads for REST and `/api/v1/mobile/...` endpoints.
   - Exact retry backoff schedule for the 5 email delivery attempts.

---

**End of Document**
