# Business Requirements Document (BRD)

## Project: Acme Logistics — Fleet and HR Letters Backend

**Document Version:** 1.0
**Status:** Draft
**Authoring BMAD Agent:** Business Analyst
**Project Type:** Backend Application (REST API)

---

## 1. Business Overview

Acme Logistics operates a logistics business with:

- 80 trucks
- 110 drivers
- 3 client companies
- 1 depot

The company needs a reliable backend system to manage fleet compliance, driver trips, HR rules, and warning letters.

The proposed system will provide REST APIs and a versioned mobile API for drivers. This project does not include building a mobile application.

## 2. Current Business Problems

The company currently faces the following problems:

### 2.1 Fleet Compliance Problem

A truck previously left the depot with an expired driving licence and expired insurance. Police stopped the truck, and the client threatened to leave.

This indicates that the existing process does not reliably prevent non-compliant vehicles and drivers from being used.

### 2.2 HR Letter Management Problem

- Warning letters are handwritten.
- Letters are sometimes sent late.
- Duplicate letters are sometimes generated.
- Letters are available only in English.
- Approximately half of the drivers read Bangla.

### 2.3 Duplicate Trip Problem

The driver's mobile application may create two trip records when network connectivity is interrupted and a request is retried.

### 2.4 Client Data Isolation Problem

The system must ensure that information belonging to one client company is not visible to another client company.

## 3. Business Objectives

The new backend system must achieve the following objectives:

1. Prevent unsafe trips involving expired driver or vehicle documents.
2. Support reliable trip creation when mobile network connectivity is poor.
3. Prevent duplicate trips caused by request retries.
4. Allow HR staff to change warning-letter rules without requiring a software release.
5. Generate warning letters in the driver's preferred language.
6. Prevent duplicate warning letters within the configured cooldown period.
7. Keep each client's business data isolated from other clients.
8. Support testing HR rules without actually sending letters.

## 4. Business Requirements

| ID | Requirement | Priority |
|---|---|---|
| BR-01 | Expired driving licence must block assignment and trip start. | Critical |
| BR-02 | Expired vehicle registration must block assignment and trip start. | Critical |
| BR-03 | Expired vehicle insurance must block assignment and trip start. | Critical |
| BR-04 | Document expiry checks must use Dhaka time. | Critical |
| BR-05 | Driver trips must use a versioned mobile API. | High |
| BR-06 | Retrying a trip request must not create a duplicate trip. | Critical |
| BR-07 | Each client company's data must remain isolated. | Critical |
| BR-08 | HR rules must be changeable without a software release. | High |
| BR-09 | Warning letters must respect configured cooldown rules. | High |
| BR-10 | Warning letters must support English and Bangla. | High |
| BR-11 | Failed email deliveries must be retryable. | High |
| BR-12 | HR rules must support a dry-run mode that sends nothing. | High |
| BR-13 | Letter templates must be treated as text, not executable code. | Critical |

## 5. Project Scope

### 5.1 In Scope

- Backend REST API.
- Database design and implementation.
- Fleet document compliance validation.
- Driver and vehicle assignment validation.
- Versioned driver mobile API.
- Idempotent trip creation.
- Client-company data isolation.
- Configurable HR rules.
- Warning-letter generation.
- English and Bangla letter support.
- Email delivery retry handling.
- HR rule dry-run functionality.
- API documentation and automated tests.

### 5.2 Out of Scope

- Building a mobile application.
- GPS tracking.
- Fuel management.
- Vehicle maintenance management.
- Bulk downloads.

## 6. Business Constraints

1. The backend must use Dhaka time for document expiry decisions.
2. A driver or vehicle with expired required documents must not be assigned or allowed to start a trip.
3. Trip request retries must not create duplicate trips.
4. Client data must not cross company boundaries.
5. HR rules must be managed as data rather than requiring code changes.
6. Templates must never execute as code.

## 7. Expected Business Outcome

After implementation, Acme Logistics should have a backend system that improves fleet compliance, provides reliable trip processing, reduces HR letter duplication, supports Bangla-speaking drivers, and protects client-company data.

## 8. Open Business Decisions

The following decisions must be documented in the Software Requirements Specification (SRS):

1. Whether a document expiring today remains valid until the end of that day in Dhaka time.
2. The HR rule configuration format and validation approach.
3. How conflicting active HR rules will be handled.
4. The warning-letter cooldown duration.
5. How the system identifies two warning letters as duplicates.

These decisions must be justified before implementation.

---

**End of Document**