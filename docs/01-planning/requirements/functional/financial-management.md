# 3.5 Financial Management

[System Requirements](../README.md) |
[Functional Requirements](README.md)

## FR--FIN-001 - Rental Charge Generation

The system shall generate rental charges in accordance
with the applicable rental obligations and payment
schedules established for each tenancy.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.5 and 8.2
- **Verification Criteria:**
  - Rental charges reflect applicable rental amounts
    and payment frequencies.
  - Each rental charge has an associated tenancy,
    rental period and due date.
  - Duplicate rental charges for the same obligation
    and rental period are prevented.
  - Charge generation respects applicable tenancy dates.

## FR--FIN-002 - Rental Charge Retrieval

The system shall allow authorised users to retrieve
rental charges associated with tenancies within their
authorised scope.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.5 and 8.2
- **Verification Criteria:**
  - Existing rental charges can be retrieved.
  - Rental charge information includes amounts, due dates
    and outstanding balances.
  - Unauthorised rental charges are not disclosed.

## FR--FIN-003 - Rental Payment Recording

The system shall allow authorised agency staff to
manually record rental payments received from tenants.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.5 and 8.2
- **Verification Criteria:**
  - Valid rental payments can be recorded.
  - Payments include an amount, payment date and
    associated tenancy.
  - Zero-value and negative payment amounts are rejected.
  - Unauthorised payment recording is prevented.

## FR--FIN-004 - Rental Payment Allocation

The system shall allow authorised agency staff to
allocate recorded rental payments against outstanding
rental charges.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.5 and 8.2
- **Verification Criteria:**
  - Payments can be allocated across multiple rental charges.
  - Rental charges can receive multiple payment allocations.
  - Total allocations cannot exceed the recorded payment amount.
  - Allocations cannot exceed the outstanding charge amount.
  - Allocations between unrelated tenancies are prevented.

## FR--FIN-005 - Outstanding Rental Balance Tracking

The system shall calculate and maintain outstanding
rental balances for individual rental charges and
their associated tenancies.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.5 and 8.2
- **Verification Criteria:**
  - Outstanding balances reflect rental charges and
    applicable payment allocations.
  - Partial payments reduce outstanding balances accordingly.
  - Fully settled rental charges have no outstanding balance.
  - Financial adjustments are reflected in balance calculations.

## FR--FIN-006 - Rental Payment Status Tracking

The system shall determine the settlement and overdue
status of rental charges based on their due dates and
outstanding balances.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.5 and 8.2
- **Verification Criteria:**
  - Unpaid, partially paid and fully paid charges
    can be distinguished.
  - Charges with outstanding balances beyond their
    due dates are identifiable as overdue.
  - Payment statuses reflect applicable payment allocations.
  - Authorised users can retrieve rental payment statuses.

## FR--FIN-007 - Financial Transaction Adjustments

The system shall allow authorised agency staff to
correct erroneous rental charges, payments and
payment allocations through traceable adjustments
or reversals.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.5 and 8.2
- **Verification Criteria:**
  - Eligible financial transactions can be adjusted
    or reversed.
  - Adjustment and reversal reasons are recorded.
  - Original financial transaction records are retained.
  - Outstanding balances reflect completed adjustments
    and reversals.

## FR--FIN-008 - Rental Transaction History

The system shall allow authorised users to retrieve
historical rental charges, payments, allocations
and financial adjustments within their authorised scope.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.5 and 8.2
- **Verification Criteria:**
  - Historical rental transactions can be retrieved.
  - Transactions can be filtered by relevant date ranges.
  - Historical transactions remain accessible following
    tenancy renewal or termination.
  - Unauthorised financial records are not disclosed.

## FR--FIN-009 - Property Income Management

The system shall allow authorised agency staff to
record and review income associated with managed
residential properties.

- **Priority:** Must Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.5
- **Verification Criteria:**
  - Valid property income records can be established.
  - Income records are associated with relevant properties.
  - Rental payments are reflected without duplicate
    income recognition.
  - Historical property income records can be retrieved.

## FR--FIN-010 - Property Expense Management

The system shall allow authorised agency staff to
record and manage expenses associated with managed
residential properties.

- **Priority:** Must Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.5
- **Verification Criteria:**
  - Valid property expenses can be recorded.
  - Expenses include an amount, date, category and
    associated property.
  - Invalid expense records are rejected.
  - Historical property expenses can be retrieved.

## FR--FIN-011 - Contractor Invoice Management

The system shall allow authorised contractors and
agency staff to submit, review and manage invoices
associated with maintenance work.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.5
- **Verification Criteria:**
  - Contractors can submit invoices for authorised work.
  - Invoices are associated with relevant maintenance
    work and properties.
  - Authorised agency staff can review invoice information.
  - Invoice approval and settlement statuses can be tracked.

## FR--FIN-012 - Financial Summary Retrieval

The system shall allow authorised users to retrieve
financial summaries for properties and agencies
within their authorised scope.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.5
- **Verification Criteria:**
  - Summaries include rental charges, recorded payments
    and outstanding rental balances.
  - Summaries can be retrieved for supported date ranges.
  - Summary values reconcile with underlying
    financial transaction records.
  - Unauthorised financial information is not disclosed.
