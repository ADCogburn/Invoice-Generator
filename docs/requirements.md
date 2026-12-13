# Requirements: Accounting Invoice Generator

Living domain model and requirements for the billing / invoice workflow.
This file is the single source of truth. Raw inputs live verbatim in
[`docs/sources/`](sources/); every requirement cites the source(s) it came from.
See [`CLAUDE.md`](../CLAUDE.md) for how this document is maintained.

**Status legend:** `draft` (captured, not confirmed) · `settled` (confirmed, ready to become an issue) · `superseded` (replaced; kept for history)

---

## 1. Workflow overview

```
Source DBs (~6+) ──extract──▶ App DB (staging) ──clean / correct──▶ Invoices table
                                                                        │
                                                              AR review & edit
                                                                        │
                                                                    Confirm
                                                                        │
                                                    ┌───────────────────┴───────────────────┐
                                                 Email                          Print-and-mail list
```

## 2. Glossary

| Term | Meaning | Source |
|---|---|---|
| **Source database** | One of the ~6 (possibly more) external databases holding records of completed services. | S-001 |
| **Service record** | A record in a source database of a service that was completed and needs to be billed. | S-001 |
| **App database** | The database owned and served by this application; receives extracted data and holds the invoices table. | S-001 |
| **Extraction** | Pulling service records from source databases and loading them into the app database. | S-001 |
| **Cleaning** | Sanitizing, correcting, and normalizing extracted data before aggregation. | S-001 |
| **Invoice** | An aggregation of cleaned service records into a billable document, stored in the invoices table. | S-001 |
| **AR team** | The accounts receivable team that reviews, edits, confirms, and sends invoices. | S-001 |
| **Fee** | An additional charge an AR user adds to an invoice during review. | S-001 |
| **Confirmed invoice** | An invoice the AR team has approved for sending. | S-001 |
| **Delivery method** | How a confirmed invoice reaches the customer: email, or printed and mailed. | S-001 |
| **Mail list** | A list of confirmed invoices the AR team must print and mail manually. | S-001 |

## 3. Requirements

### Ingestion

| ID | Requirement | Status | Source |
|---|---|---|---|
| R-001 | The system extracts service records from multiple source databases (about 6 initially) and must allow more sources to be added. | draft | S-001 |
| R-002 | Extracted records are loaded directly into the app database. | draft | S-001 |

### Cleaning and aggregation

| ID | Requirement | Status | Source |
|---|---|---|---|
| R-003 | The system sanitizes, cleans, and corrects extracted data. | draft | S-001 |
| R-004 | Cleaned data is aggregated into an invoices table in the app database. | draft | S-001 |

### Review and editing

| ID | Requirement | Status | Source |
|---|---|---|---|
| R-005 | Invoices are presented as reports that the AR team can view and review. | draft | S-001 |
| R-006 | AR users can make a defined set of edits to an invoice before confirming it. The full set is not yet known (see Q-002). | draft | S-001 |
| R-007 | At minimum, AR users can add fees to an invoice. | draft | S-001 |
| R-008 | AR users can confirm an invoice; only confirmed invoices are sent. | draft | S-001 |

### Delivery

| ID | Requirement | Status | Source |
|---|---|---|---|
| R-009 | Confirmed invoices can be sent by email. | draft | S-001 |
| R-010 | The system produces a list of confirmed invoices to be printed and mailed manually by the AR team. | draft | S-001 |
| R-011 | The design allows additional delivery methods to be added later. | draft | S-001 |

## 4. Open questions

| ID | Question | Related | Raised |
|---|---|---|---|
| Q-001 | Web app, desktop app, or both? AR currently uses a desktop app and may prefer that; a web app is also being considered. | R-005 | S-001 |
| Q-002 | Beyond adding fees, what edits can AR make (discounts, line-item changes, removing records, notes, due dates)? Are edits audited? | R-006, R-007 | S-001 |
| Q-003 | What are the source databases (engines, owners, schemas), and how are they accessed (direct connection, replica, export)? | R-001 | S-001 |
| Q-004 | How often does extraction run (scheduled, on demand, per billing cycle)? | R-001, R-002 | S-001 |
| Q-005 | What counts as "dirty" data, and what are the cleaning and correction rules? Who resolves records that can't be auto-corrected? | R-003 | S-001 |
| Q-006 | How are service records grouped into an invoice (per customer, per billing period, per source)? | R-004 | S-001 |
| Q-007 | How is each customer's delivery method decided (customer setting, AR choice per invoice)? Can one invoice go by both? | R-009, R-010 | S-001 |
| Q-008 | What format do invoices take (PDF, branded template)? What should the print/mail list contain? | R-009, R-010 | S-001 |
| Q-009 | Which other delivery methods are likely (customer portal, EDI, accounting system export)? | R-011 | S-001 |
| Q-010 | Does the system need to track invoices after sending (payment status, reminders, integration with an accounting system)? | — | S-001 |
| Q-011 | Who are the users and roles (AR clerk vs. approver), and how do they sign in? | R-005, R-008 | S-001 |

## 5. Decisions log

| ID | Date | Decision | Rationale | Source |
|---|---|---|---|---|
| D-001 | 2026-12-13 | Keep requirements in this living document with stable IDs; store raw inputs verbatim in `docs/sources/`; fold new inputs in via pull requests. | Requirements will arrive over time; PR diffs make each change reviewable. | Project chat |

## 6. Sources

| ID | File | Summary |
|---|---|---|
| S-001 | [2026-12-13-andrew-initial-overview.md](sources/2026-12-13-andrew-initial-overview.md) | Andrew's initial overview of the billing workflow. |
