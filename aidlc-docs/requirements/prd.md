# Product Requirements Document (PRD)

## Project: Acme Logistics — Fleet and HR Letters Backend

**Document Version:** 1.0
**Status:** Draft
**Authoring BMAD Agent:** Product Manager
**Related Document:** business-requirements.md

---

## 1. Product Overview

The Acme Logistics backend is a REST API-based system for managing fleet compliance, driver trips, client-company data isolation, HR rules, and warning-letter delivery.

The product will provide:
- Backend REST APIs.
- A versioned API for driver mobile clients.
- Database-backed business records.
- Configurable HR rules.
- Automated warning-letter processing.

Building a mobile application is not part of this project.

## 2. Product Goals

1. Prevent assignment and trip start when required driver or vehicle documents have expired.
2. Prevent duplicate trips when mobile clients retry requests.
3. Ensure that client companies can access only their own data.
4. Allow authorized HR users to manage letter rules without a software release.
5. Generate warning letters in English or Bangla.
6. Prevent duplicate letters within the configured cooldown period.
7. Support dry-run testing without sending emails.

## 3. User Roles

### 3.1 Administrator

- Manages authorized users and client-company access.
- Accesses administrative functions according to assigned permissions.

### 3.2 Fleet Operator

- Manages vehicle and driver records.
- Manages driver-to-vehicle assignments.
- Uses the system to verify document compliance.

### 3.3 Driver

- Uses the versioned mobile API.
- Creates and manages trip requests.
- Receives understandable API error messages.

### 3.4 HR Operator

- Creates and updates HR rules.
- Manages warning-letter templates.
- Runs dry-run checks.
- Reviews letter generation and delivery status.

## 4. Product Features

### Feature 1: Fleet Document Compliance

The system must maintain relevant driver and vehicle documents.

Required checks:
- Driver licence expiry.
- Vehicle registration expiry.
- Vehicle insurance expiry.

The system must check these documents during vehicle assignment and trip start.

All expiry decisions must use Dhaka time.

### Feature 2: Versioned Driver Trip API

The system must provide a versioned API for driver trip operations.

The API must support safe request retries.

Submitting the same trip creation request again with the same idempotency key and same payload must not create another trip.

### Feature 3: Client Data Isolation

Every client company's data must remain isolated.

A user belonging to one client company must not access another company's records.

### Feature 4: Configurable HR Rules

Authorized HR users must be able to manage letter-generation rules as data.

Changing an HR rule must not require a software release.

### Feature 5: Warning Letters

The system must support warning-letter generation using configured HR rules.

Letters must:
- Support English and Bangla.
- Respect the configured cooldown period.
- Avoid duplicate generation for the same defined event.
- Use text templates with safe variable substitution.

### Feature 6: Email Delivery Retry

The system must retain delivery status and support retrying failed email deliveries.

A temporary email failure must not silently lose the letter delivery request.

### Feature 7: HR Rule Dry Run

HR users must be able to test a rule without sending an email.

Dry-run must not create an actual email delivery request or send a letter.

The result should explain whether a letter would be generated and why.

## 5. Product Quality Requirements

- API responses must be understandable to client applications.
- API documentation must include examples.
- Automated tests must cover normal and failure scenarios.
- Sensitive credentials must not be committed to source control.
- Database operations must respect client-company boundaries.

## 6. Product Scope

### In Scope

- Backend REST APIs.
- Database and data models.
- Fleet compliance checks.
- Driver trip APIs.
- Idempotency.
- Client-company isolation.
- HR rules and templates.
- Warning-letter generation.
- Email retry handling.
- Dry-run functionality.
- API documentation and tests.

### Out of Scope

- Mobile application development.
- GPS tracking.
- Fuel management.
- Vehicle maintenance management.
- Bulk downloads.

## 7. Acceptance Criteria

| ID | Acceptance Criteria |
|---|---|
| AC-01 | An expired driver licence prevents assignment and trip start. |
| AC-02 | Expired vehicle registration prevents assignment and trip start. |
| AC-03 | Expired insurance prevents assignment and trip start. |
| AC-04 | Expiry decisions use Dhaka time. |
| AC-05 | Retrying a trip request does not create a duplicate trip. |
| AC-06 | One client cannot access another client's records. |
| AC-07 | HR rules can be changed without deploying new code. |
| AC-08 | Letters support English and Bangla. |
| AC-09 | Letter cooldown prevents repeated generation within the configured period. |
| AC-10 | Failed email delivery can be retried. |
| AC-11 | Dry-run sends no actual email. |
| AC-12 | Templates are treated as text and are never executed as code. |

## 8. Open Product Questions

The following details require technical decisions in the SRS:

1. Document expiry behavior on the expiry date.
2. Idempotency key storage and conflict behavior.
3. HR rule data format and validation.
4. Cooldown duration and duplicate-letter identity.
5. Email retry policy and failure handling.
6. Dry-run response structure.

---

**End of Document**