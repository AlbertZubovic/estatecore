# EP-FIN - Financial Management

[User Stories](README.md) | [User Roles and Personas](personas.md) | [Functional Requirements](../requirements/functional/financial-management.md)

## 1. Epic Overview

### 1.1 Description

The Financial Management epic establishes the capabilities
required for real estate agencies to manage financial
information associated with residential rental portfolios.

This epic encompasses rental charge generation, rental
payment recording, payment allocation, outstanding balance
tracking, payment status tracking, financial transaction
adjustments, historical transaction retrieval, property
income, property expenses, contractor invoices and
financial summaries.

### 1.2 Business Objectives

- Centralise rental financial information.
- Generate rental charges according to applicable
  rental obligations.
- Maintain accurate records of received rental payments.
- Support partial payments and multiple payment allocations.
- Prevent invalid and excessive payment allocations.
- Maintain accurate outstanding rental balances.
- Identify unpaid, partially paid, fully paid and
  overdue rental charges.
- Preserve historical financial transaction records.
- Support traceable financial adjustments and reversals.
- Enable authorised stakeholders to retrieve relevant
  financial information.
- Establish a foundation for property-level income and
  expense management.
- Support contractor invoice management.
- Provide accurate financial summaries.

### 1.3 Associated Personas

| Persona Identifier | Persona              | Relationship                                                                                  |
|--------------------|----------------------|-----------------------------------------------------------------------------------------------|
| PER-AGY            | Agency Administrator | Oversees agency financial operations and financial information.                               |
| PER-MGR            | Property Manager     | Manages rental charges, payments, allocations and financial adjustments.                      |
| PER-OWN            | Property Owner       | Requires access to authorised financial information associated with owned properties.         |
| PER-TEN            | Tenant               | Requires visibility into rental charges, payment history and outstanding obligations.         |
| PER-CON            | Contractor           | Requires invoice submission and settlement status visibility for authorised maintenance work. |

### 1.4 Business Value

This epic enables real estate agencies to maintain
consistent, accurate and traceable financial information
associated with residential rental arrangements.

The associated capabilities reduce manual reconciliation
effort, improve visibility into outstanding rental
obligations and support accountability through the
preservation of historical financial records.

Financial management also establishes the foundation for
property income and expense management, contractor invoice
management and subsequent financial reporting capabilities.

### 1.5 Scope

The scope of this epic includes:

- Rental charge generation.
- Rental charge retrieval.
- Manual rental payment recording.
- Rental payment allocation.
- Outstanding rental balance tracking.
- Rental payment status tracking.
- Financial transaction adjustments and reversals.
- Historical rental transaction retrieval.
- Property income management.
- Property expense management.
- Contractor invoice management.
- Financial summary retrieval.

The MVP records and manages financial information without
directly processing or transferring real funds.

Regulated trust accounting, automated bank reconciliation
and direct electronic payment processing are outside the
MVP scope.

### 1.6 Requirement References

- FR-FIN-001 - Rental Charge Generation.
- FR-FIN-002 - Rental Charge Retrieval.
- FR-FIN-003 - Rental Payment Recording.
- FR-FIN-004 - Rental Payment Allocation.
- FR-FIN-005 - Outstanding Rental Balance Tracking.
- FR-FIN-006 - Rental Payment Status Tracking.
- FR-FIN-007 - Financial Transaction Adjustments.
- FR-FIN-008 - Rental Transaction History.
- FR-FIN-009 - Property Income Management.
- FR-FIN-010 - Property Expense Management.
- FR-FIN-011 - Contractor Invoice Management.
- FR-FIN-012 - Financial Summary Retrieval.

### 1.7 Dependencies

- EP-AGY - Agency and Organisation Management.
- EP-IAM - User and Access Management.
- EP-PRP - Property and Portfolio Management.
- EP-TEN - Tenancy Management.
- EP-MNT - Maintenance and Contractor Management
  for Post-MVP contractor invoice management.

Financial management depends on established tenancy
records, rental agreement terms and applicable rental
obligations.

Contractor invoice management additionally depends on
established contractor associations and maintenance
work orders.

### 1.8 Release Coverage

- **Priority:** Must Have
- **Release:** MVP and Post-MVP

## 2. Feature Catalogue

| Feature Identifier | Feature                                            | Priority    | Release  |
|--------------------|----------------------------------------------------|-------------|----------|
| FT-FIN-001         | Rental Charge Management                           | Must Have   | MVP      |
| FT-FIN-002         | Rental Payment Management                          | Must Have   | MVP      |
| FT-FIN-003         | Rental Balance and Payment Status Tracking         | Must Have   | MVP      |
| FT-FIN-004         | Financial Adjustments and Transaction History      | Must Have   | MVP      |
| FT-FIN-005         | Property Income, Expenses and Contractor Invoicing | Must Have   | Post-MVP |
| FT-FIN-006         | Financial Summaries                                | Should Have | MVP      |

## 3. Features and User Stories

### 3.1 FT-FIN-001 - Rental Charge Management

#### Feature Description

Enables the generation and retrieval of rental charges
according to applicable tenancy agreements, rental
obligations and payment schedules.

Rental charges represent individual financial obligations
associated with defined rental periods and due dates.

#### Feature Attributes

- **Parent Epic:** EP-FIN
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-001
  - FR-FIN-002
  - FR-TEN-009
  - DR-STO-003
  - DR-INT-005
  - NFR-REL-003
- **Dependencies:**
  - US-TEN-001
  - US-TEN-004
  - US-TEN-009
  - EP-IAM
  - EP-AGY

#### Business Value

Establishes accurate and consistent rental obligations
for individual rental periods, reducing manual charge
creation and preventing duplicate financial obligations.

#### Associated User Stories

| Identifier | User Story              | Priority  | Release |
|------------|-------------------------|-----------|---------|
| US-FIN-001 | Generate Rental Charges | Must Have | MVP     |
| US-FIN-002 | View Rental Charges     | Must Have | MVP     |

#### US-FIN-001 - Generate Rental Charges

**User Story**

As a property manager,
I want rental charges to be generated according to
applicable rental obligations and payment schedules,
so that tenants' rental obligations are accurately
represented without manually creating every charge.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-001
  - FR-TEN-009
  - DR-STO-003
  - DR-INT-005
  - NFR-REL-001
  - NFR-REL-002
  - NFR-REL-003
- **Dependencies:**
  - US-TEN-001
  - US-TEN-004
  - US-TEN-009

**Acceptance Criteria**

**Scenario 1: Successful rental charge generation**

- **Given** an eligible tenancy with an applicable
  rental obligation.
- **When** rental charges are generated for an eligible
  rental period.
- **Then** the corresponding rental charge is created.
- **And** the charge amount reflects the applicable
  rental obligation.
- **And** the charge is associated with the relevant
  tenancy.

**Scenario 2: Rental charge information**

- **Given** an eligible rental obligation.
- **When** a rental charge is generated.
- **Then** the charge contains the applicable rental
  amount, rental period and due date.
- **And** the charge can be traced to its originating
  rental obligation.

**Scenario 3: Payment frequency consistency**

- **Given** a tenancy with an established payment
  frequency.
- **When** rental charges are generated.
- **Then** the generated charges reflect the applicable
  payment frequency.
- **And** the rental periods and due dates remain
  consistent with the payment schedule.

**Scenario 4: Duplicate rental charge prevention**

- **Given** an existing rental charge for a particular
  rental obligation and rental period.
- **When** charge generation is repeated for the same
  obligation and period.
- **Then** no duplicate rental charge is created.
- **And** the existing charge remains consistent.

**Scenario 5: Concurrent rental charge generation**

- **Given** multiple concurrent charge generation
  operations for the same rental obligation and period.
- **When** the operations are processed.
- **Then** no more than one ordinary rental charge is
  established for that obligation and period.
- **And** financial records remain consistent.

**Scenario 6: Rental obligation changes**

- **Given** a tenancy containing an effective-dated
  rental obligation change.
- **When** charges are generated for an applicable
  rental period.
- **Then** the charge amount reflects the rental
  obligation applicable to that period.
- **And** future obligation changes are not applied
  prematurely.

**Scenario 7: Partial rental periods**

- **Given** a rental period that is partially covered
  by an applicable tenancy or rental obligation.
- **When** a rental charge is generated.
- **Then** the charge reflects the applicable
  partial-period calculation rules.
- **And** the calculation does not include rent outside
  the applicable obligation period.

**Scenario 8: Charge generation outside tenancy dates**

- **Given** a tenancy with defined commencement and
  conclusion boundaries.
- **When** charge generation is evaluated for a period
  outside those boundaries.
- **Then** no ordinary recurring rental charge is
  generated for the ineligible period.

**Scenario 9: Missing or invalid rental obligation**

- **Given** a tenancy without a valid applicable
  rental obligation.
- **When** rental charge generation is attempted.
- **Then** no invalid rental charge is created.
- **And** the unsuccessful operation is appropriately
  reported.

**Scenario 10: Rental charge generation failure**

- **Given** a rental charge generation operation.
- **When** a failure occurs before the relevant
  transaction is completed.
- **Then** incomplete financial records are not
  persisted.
- **And** the operation can be safely retried without
  creating duplicate charges.

#### US-FIN-002 - View Rental Charges

**User Story**

As a tenant,
I want to view rental charges associated with my tenancy,
so that I can understand my rental obligations, due dates
and outstanding amounts.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-001
- **Persona:** PER-TEN
- **Additional Beneficiaries:** PER-AGY, PER-MGR, PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-002
  - FR-FIN-005
  - FR-IAM-009
  - FR-AGY-009
- **Dependencies:**
  - US-FIN-001
  - US-FIN-005
  - EP-IAM

**Acceptance Criteria**

**Scenario 1: Retrieve rental charges**

- **Given** a tenancy containing existing rental charges.
- **When** an authorised user retrieves the charges.
- **Then** rental charges within the user's authorised
  scope are returned.

**Scenario 2: Rental charge details**

- **Given** an existing rental charge.
- **When** an authorised user retrieves its details.
- **Then** the charge amount, rental period, due date
  and outstanding balance are available.

**Scenario 3: Tenant rental charge access**

- **Given** a tenant with an authorised tenancy
  association.
- **When** the tenant retrieves rental charges.
- **Then** only rental charges permitted by the tenant's
  access scope are returned.

**Scenario 4: Property owner rental charge access**

- **Given** a property owner with an applicable ownership
  association.
- **When** the owner retrieves authorised rental
  financial information.
- **Then** only information permitted by the ownership
  association and applicable permissions is disclosed.

**Scenario 5: Tenancy without rental charges**

- **Given** a tenancy without existing rental charges.
- **When** an authorised user retrieves its rental charges.
- **Then** an empty result is returned.
- **And** the operation completes without an unexpected
  error.

**Scenario 6: Unauthorised rental charge retrieval**

- **Given** a user without access to a particular
  rental charge.
- **When** the user attempts to retrieve the charge.
- **Then** access is denied.
- **And** protected financial information is not
  disclosed.

### 3.2 FT-FIN-002 - Rental Payment Management

#### Feature Description

Enables authorised agency staff to manually record
received rental payments and allocate recorded payments
against outstanding rental charges.

A payment represents a recorded receipt of funds, while
a payment allocation represents the application of all
or part of that payment against a rental charge.

#### Feature Attributes

- **Parent Epic:** EP-FIN
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-003
  - FR-FIN-004
  - DR-STO-003
  - DR-INT-005
  - NFR-REL-001
  - NFR-REL-002
  - NFR-REL-003
- **Dependencies:**
  - US-TEN-001
  - FT-FIN-001
  - EP-IAM
  - EP-AGY

#### Business Value

Provides accurate records of received rental payments
and supports flexible settlement of rental charges while
preventing invalid financial allocations.

#### Associated User Stories

| Identifier | User Story                | Priority  | Release |
|------------|---------------------------|-----------|---------|
| US-FIN-003 | Record a Rental Payment   | Must Have | MVP     |
| US-FIN-004 | Allocate a Rental Payment | Must Have | MVP     |

#### US-FIN-003 - Record a Rental Payment

**User Story**

As a property manager,
I want to manually record rental payments received
from tenants,
so that received payments are accurately represented
within EstateCore.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-003
  - DR-STO-003
  - DR-INT-005
  - DR-AUD-001
  - NFR-REL-003
- **Dependencies:**
  - US-TEN-001
  - EP-IAM
  - EP-AGY

**Acceptance Criteria**

**Scenario 1: Successful payment recording**

- **Given** an authorised agency staff member and an
  existing tenancy.
- **When** the staff member submits valid rental
  payment information.
- **Then** the rental payment is successfully recorded.
- **And** the payment is associated with the relevant
  tenancy.

**Scenario 2: Required payment information**

- **Given** an authorised agency staff member recording
  a rental payment.
- **When** valid payment information is submitted.
- **Then** the recorded payment includes its amount,
  payment date and associated tenancy.

**Scenario 3: Zero-value payment**

- **Given** an authorised agency staff member.
- **When** the staff member attempts to record a
  payment with a zero amount.
- **Then** the operation is rejected.
- **And** no payment record is created.

**Scenario 4: Negative payment amount**

- **Given** an authorised agency staff member.
- **When** the staff member attempts to record a
  negative payment amount.
- **Then** the operation is rejected.
- **And** no invalid payment record is created.

**Scenario 5: Invalid payment information**

- **Given** an authorised agency staff member.
- **When** incomplete or invalid payment information
  is submitted.
- **Then** the operation is rejected.
- **And** appropriate validation feedback is provided.

**Scenario 6: Monetary precision**

- **Given** an authorised agency staff member recording
  a valid monetary amount.
- **When** the payment is recorded and subsequently
  retrieved.
- **Then** the recorded monetary value remains accurate.
- **And** unsupported monetary precision is handled
  according to applicable validation rules.

**Scenario 7: Duplicate operation prevention**

- **Given** a successfully completed payment recording
  operation.
- **When** the same logical operation is retried using
  its applicable operation identifier.
- **Then** no duplicate payment is recorded.
- **And** the original payment remains unchanged.

**Scenario 8: Separate payments with identical amounts**

- **Given** two legitimate rental payments containing
  identical amounts.
- **When** the payments are recorded as separate
  financial transactions.
- **Then** both legitimate payments can be recorded.
- **And** duplicate prevention does not incorrectly
  reject distinct payments solely because their
  amounts are identical.

**Scenario 9: Unallocated payment**

- **Given** a valid rental payment.
- **When** the payment is recorded without an allocation.
- **Then** the payment remains available for subsequent
  allocation.
- **And** no rental charge is incorrectly marked as
  settled solely because the payment was recorded.

**Scenario 10: Payment following tenancy termination**

- **Given** a concluded tenancy with outstanding
  rental obligations.
- **When** an authorised staff member records an eligible
  payment received against those obligations.
- **Then** the payment can be recorded against the
  concluded tenancy.
- **And** the tenancy is not incorrectly reactivated.

**Scenario 11: Unauthorised payment recording**

- **Given** a user without the required financial
  permissions or tenancy access.
- **When** the user attempts to record a rental payment.
- **Then** the operation is rejected.
- **And** no unauthorised financial record is created.

#### US-FIN-004 - Allocate a Rental Payment

**User Story**

As a property manager,
I want to allocate recorded rental payments against
outstanding rental charges,
so that received payments correctly reduce the
associated rental obligations.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-004
  - FR-FIN-005
  - DR-INT-005
  - DR-STO-003
  - NFR-REL-001
  - NFR-REL-002
  - NFR-REL-003
- **Dependencies:**
  - US-FIN-001
  - US-FIN-003

**Acceptance Criteria**

**Scenario 1: Successful payment allocation**

- **Given** a recorded rental payment with an available
  unallocated amount and an outstanding rental charge.
- **When** an authorised staff member submits a valid
  payment allocation.
- **Then** the allocation is successfully established.
- **And** the allocation is associated with the relevant
  payment and rental charge.

**Scenario 2: Full payment allocation**

- **Given** a rental payment of AUD 550 and an
  outstanding rental charge of AUD 550.
- **When** the full payment amount is allocated against
  the rental charge.
- **Then** the charge has an outstanding balance of
  AUD 0.
- **And** the payment has an unallocated amount of
  AUD 0.

**Scenario 3: Partial payment allocation**

- **Given** a rental charge with an outstanding balance
  of AUD 550 and a recorded payment of AUD 400.
- **When** AUD 400 is allocated against the charge.
- **Then** the outstanding rental balance becomes
  AUD 150.
- **And** the charge remains partially settled.

**Scenario 4: Payment allocated across multiple charges**

- **Given** a recorded rental payment of AUD 1,000 and
  two outstanding rental charges of AUD 550 each.
- **When** AUD 550 is allocated against the first charge
  and AUD 450 against the second charge.
- **Then** the first charge has an outstanding balance
  of AUD 0.
- **And** the second charge has an outstanding balance
  of AUD 100.
- **And** the payment is fully allocated.

**Scenario 5: Multiple payments allocated to one charge**

- **Given** an outstanding rental charge of AUD 550
  and two recorded payments of AUD 300 and AUD 250.
- **When** both payments are validly allocated against
  the rental charge.
- **Then** the charge becomes fully settled.
- **And** both payment allocations remain traceable.

**Scenario 6: Payment exceeding outstanding obligations**

- **Given** a recorded rental payment of AUD 700 and
  an outstanding rental charge of AUD 550.
- **When** AUD 550 is allocated against the charge.
- **Then** the charge becomes fully settled.
- **And** AUD 150 remains unallocated.
- **And** no artificial negative charge balance is
  established.

**Scenario 7: Allocation exceeding available payment amount**

- **Given** a recorded payment with an available
  unallocated amount of AUD 200.
- **When** an allocation of AUD 250 is attempted.
- **Then** the allocation is rejected.
- **And** existing payment allocations remain unchanged.

**Scenario 8: Allocation exceeding outstanding charge amount**

- **Given** a rental charge with an outstanding balance
  of AUD 150.
- **When** an allocation of AUD 200 is attempted.
- **Then** the allocation is rejected.
- **And** the outstanding charge balance remains
  unchanged.

**Scenario 9: Allocation between unrelated tenancies**

- **Given** a payment associated with one tenancy and
  a rental charge associated with an unrelated tenancy.
- **When** an allocation between those records is
  attempted.
- **Then** the allocation is rejected.
- **And** neither tenancy's financial information is
  modified.

**Scenario 10: Cross-agency payment allocation**

- **Given** a payment and rental charge belonging to
  different agencies.
- **When** an allocation between those records is
  attempted.
- **Then** the operation is rejected.
- **And** no cross-agency financial relationship is
  established.

**Scenario 11: Invalid allocation amount**

- **Given** an existing payment and rental charge.
- **When** a zero-value, negative or otherwise invalid
  allocation amount is submitted.
- **Then** the allocation is rejected.
- **And** existing financial records remain unchanged.

**Scenario 12: Concurrent payment allocations**

- **Given** a recorded payment with an unallocated
  amount of AUD 500.
- **When** two concurrent operations attempt to allocate
  AUD 400 each against eligible charges.
- **Then** the combined successful allocations do not
  exceed AUD 500.
- **And** invalid over-allocation is prevented.

**Scenario 13: Concurrent charge settlement**

- **Given** a rental charge with an outstanding balance
  of AUD 300.
- **When** two concurrent operations each attempt to
  allocate AUD 300 from different payments.
- **Then** the combined successful allocations do not
  exceed the outstanding charge amount.
- **And** the charge balance remains valid.

**Scenario 14: Allocation transaction failure**

- **Given** an eligible payment allocation operation.
- **When** a failure occurs before the transaction
  completes.
- **Then** no incomplete allocation is persisted.
- **And** payment and rental charge balances remain
  consistent.

**Scenario 15: Repeated allocation operation**

- **Given** a successfully completed payment allocation.
- **When** the same logical allocation operation is
  retried.
- **Then** no duplicate allocation is established.
- **And** the financial balances remain consistent.

**Scenario 16: Unauthorised payment allocation**

- **Given** a user without the required financial
  management permissions.
- **When** the user attempts to allocate a payment.
- **Then** the operation is rejected.
- **And** existing financial records remain unchanged.

### 3.3 FT-FIN-003 - Rental Balance and Payment Status Tracking

#### Feature Description

Enables the calculation and retrieval of outstanding
rental balances and the determination of rental charge
settlement and overdue statuses.

Balances and statuses reflect applicable rental charges,
payment allocations and completed financial adjustments.

#### Feature Attributes

- **Parent Epic:** EP-FIN
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-005
  - FR-FIN-006
  - DR-STO-003
  - DR-INT-005
- **Dependencies:**
  - US-FIN-001
  - US-FIN-003
  - US-FIN-004

Financial balance calculations shall additionally
incorporate completed adjustments and reversals once
FT-FIN-004 is implemented.

#### Business Value

Provides agencies and authorised stakeholders with
accurate visibility into rental obligations, settlement
progress and overdue amounts.

#### Associated User Stories

| Identifier | User Story                       | Priority  | Release |
|------------|----------------------------------|-----------|---------|
| US-FIN-005 | View Outstanding Rental Balances | Must Have | MVP     |
| US-FIN-006 | View Rental Payment Statuses     | Must Have | MVP     |

#### US-FIN-005 - View Outstanding Rental Balances

**User Story**

As a property manager,
I want to view outstanding rental balances for
individual charges and tenancies,
so that I can determine the rental amounts that
remain unpaid.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-003
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-TEN, PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-005
  - FR-FIN-004
  - FR-FIN-007
  - DR-STO-003
  - DR-INT-005
- **Dependencies:**
  - US-FIN-001
  - US-FIN-004

**Acceptance Criteria**

**Scenario 1: Unpaid rental charge balance**

- **Given** a rental charge of AUD 550 without any
  applicable payment allocations or adjustments.
- **When** its outstanding balance is calculated.
- **Then** the outstanding balance is AUD 550.

**Scenario 2: Partially settled rental charge balance**

- **Given** a rental charge of AUD 550 and a valid
  payment allocation of AUD 400.
- **When** its outstanding balance is calculated.
- **Then** the outstanding balance is AUD 150.

**Scenario 3: Fully settled rental charge balance**

- **Given** a rental charge of AUD 550 with applicable
  allocations totalling AUD 550.
- **When** its outstanding balance is calculated.
- **Then** the outstanding balance is AUD 0.

**Scenario 4: Tenancy-level outstanding balance**

- **Given** a tenancy with outstanding rental charge
  balances of AUD 150, AUD 200 and AUD 0.
- **When** the tenancy's outstanding rental balance
  is calculated.
- **Then** the outstanding rental balance is AUD 350.

**Scenario 5: Unallocated payment balance**

- **Given** a rental charge of AUD 550 and an unallocated
  payment of AUD 400.
- **When** the outstanding charge balance is calculated.
- **Then** the outstanding charge balance remains
  AUD 550.
- **And** the unallocated payment amount is represented
  separately.

**Scenario 6: Balance following a financial adjustment**

- **Given** an existing rental charge and a completed
  financial adjustment.
- **When** the outstanding balance is calculated.
- **Then** the balance reflects the effective adjusted
  financial amount.

**Scenario 7: Balance following allocation reversal**

- **Given** a rental charge of AUD 550 with an effective
  allocation of AUD 400.
- **When** the allocation is fully reversed through an
  authorised operation.
- **Then** the outstanding charge balance returns to
  AUD 550.

**Scenario 8: Monetary calculation accuracy**

- **Given** multiple rental charges, allocations and
  adjustments containing valid monetary amounts.
- **When** the outstanding balances are calculated.
- **Then** the resulting monetary values are accurate
  to the supported monetary precision.
- **And** cumulative calculation errors are prevented.

**Scenario 9: Historical outstanding obligations**

- **Given** a concluded tenancy with unpaid rental
  obligations.
- **When** an authorised user retrieves its outstanding
  rental balance.
- **Then** the unpaid obligations remain represented.
- **And** tenancy termination does not automatically
  remove outstanding financial amounts.

**Scenario 10: Unauthorised balance retrieval**

- **Given** a user without access to particular rental
  financial information.
- **When** the user attempts to retrieve outstanding
  balances.
- **Then** access is denied.
- **And** protected financial information is not
  disclosed.

#### US-FIN-006 - View Rental Payment Statuses

**User Story**

As a property manager,
I want to identify the settlement and overdue statuses
of rental charges,
so that I can determine which rental obligations
require further attention.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-003
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-TEN, PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-006
  - FR-FIN-005
  - FR-FIN-004
- **Dependencies:**
  - US-FIN-001
  - US-FIN-005

**Acceptance Criteria**

**Scenario 1: Unpaid rental charge**

- **Given** a rental charge with a positive amount
  and no effective settlement allocations.
- **When** its settlement status is evaluated.
- **Then** the rental charge is identified as unpaid.

**Scenario 2: Partially paid rental charge**

- **Given** a rental charge with effective allocations
  that settle only part of its amount.
- **When** its settlement status is evaluated.
- **Then** the rental charge is identified as
  partially paid.

**Scenario 3: Fully paid rental charge**

- **Given** a rental charge fully settled through
  applicable payment allocations.
- **When** its settlement status is evaluated.
- **Then** the rental charge is identified as fully paid.

**Scenario 4: Outstanding charge before its due date**

- **Given** a rental charge with an outstanding balance
  and a due date that has not passed.
- **When** its overdue status is evaluated.
- **Then** the charge is not identified as overdue.

**Scenario 5: Outstanding charge beyond its due date**

- **Given** a rental charge with a positive outstanding
  balance beyond its applicable due date.
- **When** its overdue status is evaluated.
- **Then** the rental charge is identified as overdue.

**Scenario 6: Partially paid overdue charge**

- **Given** a partially settled rental charge with
  an outstanding balance beyond its due date.
- **When** its settlement and overdue statuses are
  evaluated.
- **Then** the charge is identified as partially paid.
- **And** the charge is identified as overdue.

**Scenario 7: Fully settled charge beyond its due date**

- **Given** a fully settled rental charge whose due
  date has passed.
- **When** its current overdue status is evaluated.
- **Then** the rental charge is not identified as
  currently overdue.

**Scenario 8: Status following payment allocation**

- **Given** a rental charge with an outstanding balance.
- **When** a valid payment allocation is completed.
- **Then** the settlement and overdue statuses reflect
  the resulting outstanding balance.

**Scenario 9: Status following financial reversal**

- **Given** a previously settled rental charge.
- **When** an applicable payment allocation is reversed.
- **Then** the settlement status reflects the resulting
  financial position.
- **And** the overdue status is evaluated using the
  resulting balance and applicable due date.

**Scenario 10: Authorised status retrieval**

- **Given** an authorised user with access to rental
  financial information.
- **When** the user retrieves rental payment statuses.
- **Then** statuses within the user's authorised scope
  are returned.

**Scenario 11: Unauthorised status retrieval**

- **Given** a user without access to a particular
  rental charge.
- **When** the user attempts to retrieve its financial
  status.
- **Then** access is denied.
- **And** protected financial information is not
  disclosed.

### 3.4 FT-FIN-004 - Financial Adjustments and Transaction History

#### Feature Description

Enables authorised agency staff to correct erroneous
financial transactions through traceable adjustments
and reversals.

This feature additionally enables authorised users to
retrieve historical rental charges, payments, payment
allocations and financial adjustments.

#### Feature Attributes

- **Parent Epic:** EP-FIN
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-007
  - FR-FIN-008
  - DR-RET-002
  - DR-AUD-003
  - DR-INT-005
  - NFR-REL-001
  - NFR-REL-002
- **Dependencies:**
  - FT-FIN-001
  - FT-FIN-002
  - FT-FIN-003

#### Business Value

Supports financial accountability and operational
reconciliation by preserving original transaction
records and establishing traceable correction
mechanisms.

#### Associated User Stories

| Identifier | User Story                      | Priority  | Release |
|------------|---------------------------------|-----------|---------|
| US-FIN-007 | Correct Financial Transactions  | Must Have | MVP     |
| US-FIN-008 | View Rental Transaction History | Must Have | MVP     |

#### US-FIN-007 - Correct Financial Transactions

**User Story**

As a property manager,
I want to correct erroneous rental charges, payments
and payment allocations through traceable adjustments
or reversals,
so that financial inaccuracies can be resolved without
destroying historical transaction information.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-004
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-007
  - FR-FIN-005
  - FR-FIN-006
  - DR-INT-005
  - DR-RET-002
  - DR-AUD-003
  - NFR-REL-001
  - NFR-REL-002
  - NFR-REL-003
- **Dependencies:**
  - US-FIN-001
  - US-FIN-003
  - US-FIN-004
  - US-FIN-005
  - US-FIN-006

**Acceptance Criteria**

**Scenario 1: Rental charge adjustment**

- **Given** an existing rental charge eligible for
  financial adjustment.
- **When** an authorised staff member submits a valid
  adjustment.
- **Then** the adjustment is successfully recorded.
- **And** the adjustment is associated with the original
  rental charge.
- **And** the effective charge amount reflects the
  completed adjustment.

**Scenario 2: Rental charge reduction**

- **Given** an unpaid rental charge of AUD 550 that
  requires a valid reduction of AUD 50.
- **When** the authorised adjustment is completed.
- **Then** the effective charge amount becomes AUD 500.
- **And** the original charge and adjustment remain
  traceable.

**Scenario 3: Rental charge reversal**

- **Given** an existing rental charge eligible for
  reversal.
- **When** an authorised staff member completes a valid
  reversal.
- **Then** the reversal is recorded.
- **And** the original charge no longer contributes
  an effective outstanding obligation.
- **And** the original charge record is retained.

**Scenario 4: Unallocated payment reversal**

- **Given** a recorded rental payment that has not
  been allocated and is eligible for reversal.
- **When** an authorised staff member reverses the
  payment.
- **Then** the payment reversal is recorded.
- **And** the reversed payment is no longer available
  for allocation.
- **And** the original payment record is retained.

**Scenario 5: Allocated payment reversal**

- **Given** a recorded payment containing effective
  payment allocations.
- **When** an authorised payment reversal is completed.
- **Then** affected allocations are resolved through
  traceable reversal operations.
- **And** affected rental charge balances are updated.
- **And** the reversed payment is no longer available
  for allocation.
- **And** the resulting financial records remain
  consistent.

**Scenario 6: Payment allocation reversal**

- **Given** a rental charge of AUD 550 with an effective
  payment allocation of AUD 400.
- **When** an authorised staff member fully reverses
  the allocation.
- **Then** the outstanding charge balance returns to
  AUD 550.
- **And** the AUD 400 becomes available for subsequent
  allocation if the originating payment remains valid.
- **And** the original allocation remains traceable.

**Scenario 7: Adjustment affecting existing allocations**

- **Given** a rental charge containing existing
  payment allocations.
- **When** a proposed charge adjustment would cause
  effective allocations to exceed the adjusted charge
  amount.
- **Then** the adjustment cannot complete unless the
  affected allocations are resolved through authorised
  financial operations.
- **And** no inconsistent financial state is established.

**Scenario 8: Adjustment reason recording**

- **Given** an eligible financial transaction.
- **When** an authorised adjustment or reversal is
  completed.
- **Then** the reason for the correction is recorded.
- **And** the responsible user and operation timestamp
  are retained.

**Scenario 9: Missing adjustment reason**

- **Given** an authorised agency staff member.
- **When** an adjustment or reversal is attempted
  without its required reason.
- **Then** the operation is rejected.
- **And** existing financial records remain unchanged.

**Scenario 10: Original transaction preservation**

- **Given** a completed financial transaction.
- **When** the transaction is adjusted or reversed.
- **Then** the original transaction remains available
  for authorised historical retrieval.
- **And** the correction can be distinguished from
  the original transaction.

**Scenario 11: Duplicate financial reversal**

- **Given** a financial transaction that has already
  been fully reversed.
- **When** another full reversal is attempted.
- **Then** no additional effective reversal is
  established.
- **And** financial balances remain consistent.

**Scenario 12: Invalid financial adjustment**

- **Given** an existing financial transaction.
- **When** an adjustment that violates applicable
  financial constraints is submitted.
- **Then** the operation is rejected.
- **And** no invalid financial adjustment is recorded.

**Scenario 13: Concurrent financial corrections**

- **Given** an existing financial transaction.
- **When** multiple concurrent adjustment or reversal
  operations are processed.
- **Then** the resulting financial state satisfies all
  applicable financial constraints.
- **And** incompatible corrections are prevented.

**Scenario 14: Financial correction transaction failure**

- **Given** a financial correction affecting multiple
  related financial records.
- **When** a failure occurs before the correction
  transaction completes.
- **Then** incomplete correction effects are rolled back.
- **And** the original financial state remains consistent.

**Scenario 15: Unauthorised financial correction**

- **Given** a user without the required financial
  adjustment permissions.
- **When** the user attempts to adjust or reverse a
  financial transaction.
- **Then** the operation is rejected.
- **And** existing financial records remain unchanged.

#### US-FIN-008 - View Rental Transaction History

**User Story**

As a property manager,
I want to retrieve historical rental charges, payments,
allocations and financial adjustments,
so that I can review and reconcile financial activity
associated with managed tenancies.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-004
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-TEN, PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-008
  - FR-FIN-007
  - DR-RET-002
  - DR-AUD-003
  - FR-IAM-009
- **Dependencies:**
  - US-FIN-001
  - US-FIN-003
  - US-FIN-004
  - US-FIN-007

**Acceptance Criteria**

**Scenario 1: Retrieve rental transaction history**

- **Given** a tenancy containing historical financial
  transactions.
- **When** an authorised user retrieves its transaction
  history.
- **Then** the applicable historical transactions are
  returned.

**Scenario 2: Retrieve different transaction types**

- **Given** a tenancy containing rental charges,
  payments, allocations and financial adjustments.
- **When** an authorised user retrieves the transaction
  history.
- **Then** the applicable transaction types can be
  distinguished.

**Scenario 3: Filter transactions by date range**

- **Given** historical financial transactions recorded
  across multiple dates.
- **When** an authorised user applies a supported date
  range filter.
- **Then** only transactions matching the applicable
  date range criteria are returned.

**Scenario 4: Financial adjustment traceability**

- **Given** a financial transaction containing an
  associated adjustment or reversal.
- **When** an authorised user retrieves its historical
  information.
- **Then** the original transaction and associated
  correction remain traceable.

**Scenario 5: Payment allocation traceability**

- **Given** a rental payment allocated against multiple
  rental charges.
- **When** an authorised user retrieves its transaction
  information.
- **Then** the associated allocations can be identified.
- **And** each allocation can be traced to its
  corresponding rental charge.

**Scenario 6: History following tenancy renewal**

- **Given** a tenancy containing historical financial
  transactions.
- **When** the tenancy is renewed.
- **Then** historical financial transactions remain
  available to authorised users.

**Scenario 7: History following tenancy termination**

- **Given** a concluded tenancy containing financial
  transactions.
- **When** an authorised user retrieves its financial
  history.
- **Then** retained financial transactions remain
  accessible.

**Scenario 8: Transaction history without records**

- **Given** a tenancy without financial transactions.
- **When** an authorised user retrieves its transaction
  history.
- **Then** an empty result is returned.
- **And** the operation completes without an unexpected
  error.

**Scenario 9: Unauthorised transaction history retrieval**

- **Given** a user without access to particular
  financial transactions.
- **When** the user attempts to retrieve those
  transactions.
- **Then** access is denied.
- **And** protected financial information is not
  disclosed.

### 3.5 FT-FIN-005 - Property Income, Expenses and Contractor Invoicing

#### Feature Description

Enables authorised agency staff to manage property-level
income and expense information and enables authorised
contractors and agency staff to manage invoices associated
with maintenance work.

This feature extends the foundational rental financial
management capabilities introduced within the MVP.

#### Feature Attributes

- **Parent Epic:** EP-FIN
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-CON
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-FIN-009
  - FR-FIN-010
  - FR-FIN-011
  - DR-STO-003
  - DR-INT-005
- **Dependencies:**
  - EP-PRP
  - FT-FIN-002
  - FT-FIN-004
  - EP-MNT for contractor invoicing

#### Business Value

Extends rental financial management into broader
property-level financial operations, supporting income
and expense visibility and maintenance-related
financial accountability.

#### Associated User Stories

| Identifier | User Story                 | Priority    | Release  |
|------------|----------------------------|-------------|----------|
| US-FIN-009 | Manage Property Income     | Must Have   | Post-MVP |
| US-FIN-010 | Manage Property Expenses   | Must Have   | Post-MVP |
| US-FIN-011 | Manage Contractor Invoices | Should Have | Post-MVP |

#### US-FIN-009 - Manage Property Income

**User Story**

As a property manager,
I want to record and review income associated with
managed residential properties,
so that property-level income can be accurately
represented and reviewed.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-005
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-OWN
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-FIN-009
  - DR-STO-003
  - DR-INT-005
  - DR-RET-002
- **Dependencies:**
  - EP-PRP
  - US-FIN-003
  - US-FIN-004
  - US-FIN-007
  - US-FIN-008

**Acceptance Criteria**

**Scenario 1: Record property income**

- **Given** an authorised agency staff member and an
  existing managed property.
- **When** the staff member submits valid property
  income information.
- **Then** the income record is successfully established.
- **And** the income is associated with the relevant
  property.

**Scenario 2: Retrieve property income**

- **Given** a property containing recorded income.
- **When** an authorised user retrieves its income
  information.
- **Then** the applicable property income records
  are returned.

**Scenario 3: Rental payment recognition**

- **Given** a property associated with recorded rental
  payments.
- **When** property income is evaluated.
- **Then** applicable rental payments are reflected
  according to the defined income recognition rules.

**Scenario 4: Duplicate income recognition prevention**

- **Given** a rental payment already reflected in
  property income.
- **When** the same financial receipt is evaluated
  through another income recognition operation.
- **Then** the receipt is not recognised more than once.
- **And** property income remains accurate.

**Scenario 5: Invalid property income**

- **Given** an authorised agency staff member.
- **When** invalid or incomplete income information
  is submitted.
- **Then** the operation is rejected.
- **And** no invalid income record is established.

**Scenario 6: Income following financial correction**

- **Given** property income derived from an eligible
  financial transaction.
- **When** the originating transaction is adjusted
  or reversed.
- **Then** the applicable income representation
  reflects the completed financial correction.

**Scenario 7: Historical income preservation**

- **Given** a property containing historical income
  records.
- **When** an authorised user retrieves historical
  property income.
- **Then** retained income information remains
  accessible.

**Scenario 8: Unauthorised property income access**

- **Given** a user without access to a property's
  financial information.
- **When** the user attempts to retrieve or modify
  its income records.
- **Then** the operation is rejected.
- **And** protected financial information is not
  disclosed or modified.

#### US-FIN-010 - Manage Property Expenses

**User Story**

As a property manager,
I want to record and manage expenses associated with
managed residential properties,
so that property-related expenditure can be accurately
tracked and reviewed.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-005
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-OWN
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-FIN-010
  - DR-STO-003
  - DR-INT-005
  - DR-RET-002
  - DR-AUD-003
- **Dependencies:**
  - EP-PRP
  - US-FIN-007

**Acceptance Criteria**

**Scenario 1: Record a property expense**

- **Given** an authorised agency staff member and an
  existing managed property.
- **When** the staff member submits valid expense
  information.
- **Then** the property expense is successfully
  recorded.
- **And** the expense is associated with the relevant
  property.

**Scenario 2: Required expense information**

- **Given** an authorised agency staff member recording
  a property expense.
- **When** valid expense information is submitted.
- **Then** the expense contains its amount, date,
  category and associated property.

**Scenario 3: Retrieve property expenses**

- **Given** a property containing recorded expenses.
- **When** an authorised user retrieves its expense
  information.
- **Then** the applicable property expense records
  are returned.

**Scenario 4: Invalid expense information**

- **Given** an authorised agency staff member.
- **When** invalid or incomplete expense information
  is submitted.
- **Then** the operation is rejected.
- **And** no invalid expense record is established.

**Scenario 5: Correct a property expense**

- **Given** an existing property expense eligible
  for correction.
- **When** an authorised staff member completes a
  valid correction.
- **Then** the correction is recorded.
- **And** applicable historical financial information
  remains traceable.

**Scenario 6: Expense category management**

- **Given** supported property expense categories.
- **When** an authorised staff member records an
  expense using a valid category.
- **Then** the expense is associated with the
  selected category.

**Scenario 7: Historical expense preservation**

- **Given** a property containing historical expense
  records.
- **When** an authorised user retrieves historical
  property expenses.
- **Then** retained expense information remains
  accessible.

**Scenario 8: Unauthorised expense management**

- **Given** a user without the required financial
  permissions or property access.
- **When** the user attempts to retrieve or manage
  property expenses.
- **Then** the operation is rejected.
- **And** protected financial information is not
  disclosed or modified.

#### US-FIN-011 - Manage Contractor Invoices

**User Story**

As a contractor,
I want to submit invoices for authorised maintenance
work and view their approval and settlement statuses,
so that I can track financial activity associated
with completed or otherwise billable maintenance work.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-005
- **Persona:** PER-CON
- **Additional Beneficiaries:** PER-MGR, PER-AGY
- **Priority:** Should Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-FIN-011
  - FR-MNT-005
  - FR-MNT-006
  - DR-STO-003
  - DR-INT-005
- **Dependencies:**
  - EP-MNT
  - US-FIN-010
  - EP-IAM
  - EP-PRP

**Acceptance Criteria**

**Scenario 1: Contractor invoice submission**

- **Given** an authorised contractor associated with
  eligible maintenance work.
- **When** the contractor submits valid invoice
  information.
- **Then** the invoice is successfully recorded.
- **And** the invoice is associated with the relevant
  maintenance work.

**Scenario 2: Invoice property association**

- **Given** maintenance work associated with a
  managed property.
- **When** an eligible contractor invoice is submitted.
- **Then** the invoice is associated with the relevant
  maintenance work and property context.

**Scenario 3: Agency invoice review**

- **Given** a submitted contractor invoice.
- **When** an authorised agency staff member retrieves
  the invoice.
- **Then** the invoice information is available for
  review.

**Scenario 4: Invoice approval**

- **Given** a submitted invoice eligible for approval.
- **When** an authorised agency staff member approves
  the invoice.
- **Then** the applicable approval status is updated.
- **And** the approval decision is recorded.

**Scenario 5: Invoice rejection**

- **Given** a submitted invoice eligible for rejection.
- **When** an authorised agency staff member rejects
  the invoice.
- **Then** the applicable rejection status is recorded.
- **And** the invoice is not incorrectly represented
  as approved.

**Scenario 6: Invoice settlement recording**

- **Given** an invoice eligible for settlement recording.
- **When** an authorised agency staff member records
  its settlement information.
- **Then** the applicable settlement status is updated.
- **And** the operation does not imply that EstateCore
  has directly transferred funds.

**Scenario 7: Contractor invoice status retrieval**

- **Given** a contractor with an associated invoice.
- **When** the contractor retrieves its status.
- **Then** the applicable approval and settlement
  statuses are available.

**Scenario 8: Invalid invoice information**

- **Given** an authorised contractor or agency staff
  member.
- **When** invalid or incomplete invoice information
  is submitted.
- **Then** the operation is rejected.
- **And** no invalid invoice record is established.

**Scenario 9: Duplicate expense recognition prevention**

- **Given** a contractor invoice already represented
  within property expenses.
- **When** the same invoice is evaluated through
  another expense recognition operation.
- **Then** the associated expense is not recognised
  more than once.

**Scenario 10: Invalid invoice status transition**

- **Given** an invoice in a particular lifecycle state.
- **When** an operation attempts a prohibited invoice
  status transition.
- **Then** the operation is rejected.
- **And** the existing invoice status remains unchanged.

**Scenario 11: Unauthorised contractor invoice submission**

- **Given** a contractor without an authorised
  association to particular maintenance work.
- **When** the contractor attempts to submit an invoice
  for that work.
- **Then** the operation is rejected.
- **And** no unauthorised invoice is established.

**Scenario 12: Unauthorised invoice retrieval**

- **Given** a user without access to a particular
  contractor invoice.
- **When** the user attempts to retrieve or modify
  the invoice.
- **Then** the operation is rejected.
- **And** protected invoice information is not
  disclosed or modified.

### 3.6 FT-FIN-006 - Financial Summaries

#### Feature Description

Enables authorised users to retrieve financial summaries
for managed properties and agencies.

Financial summaries provide consolidated visibility into
rental charges, recorded payments and outstanding rental
balances.

#### Feature Attributes

- **Parent Epic:** EP-FIN
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-012
  - FR-FIN-005
  - DR-STO-003
  - DR-INT-005
  - FR-IAM-009
- **Dependencies:**
  - FT-FIN-001
  - FT-FIN-002
  - FT-FIN-003
  - FT-FIN-004
  - EP-PRP

#### Business Value

Provides agencies and authorised property owners with
consolidated financial information, reducing the need
to manually aggregate individual rental transactions.

#### Associated User Stories

| Identifier | User Story               | Priority    | Release |
|------------|--------------------------|-------------|---------|
| US-FIN-012 | View Financial Summaries | Should Have | MVP     |

#### US-FIN-012 - View Financial Summaries

**User Story**

As an agency administrator,
I want to retrieve financial summaries for managed
properties and my agency,
so that I can understand rental financial activity
and outstanding rental obligations.

**Attributes**

- **Parent Epic:** EP-FIN
- **Parent Feature:** FT-FIN-006
- **Persona:** PER-AGY
- **Additional Beneficiaries:** PER-MGR, PER-OWN
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-FIN-012
  - FR-FIN-005
  - FR-FIN-008
  - DR-STO-003
  - DR-INT-005
  - FR-IAM-009
- **Dependencies:**
  - US-FIN-001
  - US-FIN-003
  - US-FIN-004
  - US-FIN-005
  - US-FIN-007
  - US-FIN-008

**Acceptance Criteria**

**Scenario 1: Retrieve property financial summary**

- **Given** a managed property containing rental
  financial transactions.
- **When** an authorised user retrieves its financial
  summary.
- **Then** the applicable property-level financial
  summary is returned.

**Scenario 2: Retrieve agency financial summary**

- **Given** an agency containing multiple managed
  properties with financial transactions.
- **When** an authorised agency administrator retrieves
  the agency's financial summary.
- **Then** financial information is aggregated across
  the applicable agency portfolio.

**Scenario 3: Required financial summary information**

- **Given** an authorised user retrieving a financial
  summary.
- **When** the summary is generated.
- **Then** it includes applicable rental charges,
  recorded payments and outstanding rental balances.

**Scenario 4: Financial summary date range**

- **Given** financial transactions recorded across
  multiple dates.
- **When** an authorised user requests a summary for
  a supported date range.
- **Then** the summary reflects the applicable date
  range and defined balance reporting rules.

**Scenario 5: Financial summary reconciliation**

- **Given** a set of underlying financial transactions.
- **When** a financial summary is generated.
- **Then** each reported financial value reconciles
  with the applicable underlying records.
- **And** financial transactions are not incorrectly
  counted more than once.

**Scenario 6: Financial summary with unallocated payments**

- **Given** recorded payments that have not been
  fully allocated against rental charges.
- **When** a financial summary is generated.
- **Then** recorded payments are represented according
  to the applicable reporting rules.
- **And** outstanding balances reflect effective
  payment allocations.
- **And** unallocated payments are not incorrectly
  treated as settled rental charges.

**Scenario 7: Financial summary following adjustments**

- **Given** financial transactions containing completed
  adjustments and reversals.
- **When** a financial summary is generated.
- **Then** the summary reflects the effective financial
  values according to the applicable reporting period.

**Scenario 8: Financial summary without transactions**

- **Given** a property or agency without applicable
  financial transactions.
- **When** an authorised user retrieves its financial
  summary.
- **Then** the applicable financial totals are zero.
- **And** the operation completes without an unexpected
  error.

**Scenario 9: Property owner financial summary**

- **Given** a property owner with an applicable
  ownership association.
- **When** the owner retrieves financial summaries.
- **Then** only financial information permitted by
  the owner's access scope is returned.

**Scenario 10: Cross-agency financial summary isolation**

- **Given** multiple agencies containing financial
  transactions.
- **When** an authorised user retrieves a financial
  summary for one agency.
- **Then** financial information belonging to unrelated
  agencies is excluded.

**Scenario 11: Unauthorised financial summary retrieval**

- **Given** a user without access to a particular
  property or agency's financial information.
- **When** the user attempts to retrieve its financial
  summary.
- **Then** access is denied.
- **And** protected financial information is not
  disclosed.

## 4. Requirement Traceability

The following table establishes traceability between
financial management functional requirements, features
and user stories.

| Requirement | Feature    | User Story | Priority    | Release  |
|-------------|------------|------------|-------------|----------|
| FR-FIN-001  | FT-FIN-001 | US-FIN-001 | Must Have   | MVP      |
| FR-FIN-002  | FT-FIN-001 | US-FIN-002 | Must Have   | MVP      |
| FR-FIN-003  | FT-FIN-002 | US-FIN-003 | Must Have   | MVP      |
| FR-FIN-004  | FT-FIN-002 | US-FIN-004 | Must Have   | MVP      |
| FR-FIN-005  | FT-FIN-003 | US-FIN-005 | Must Have   | MVP      |
| FR-FIN-006  | FT-FIN-003 | US-FIN-006 | Must Have   | MVP      |
| FR-FIN-007  | FT-FIN-004 | US-FIN-007 | Must Have   | MVP      |
| FR-FIN-008  | FT-FIN-004 | US-FIN-008 | Must Have   | MVP      |
| FR-FIN-009  | FT-FIN-005 | US-FIN-009 | Must Have   | Post-MVP |
| FR-FIN-010  | FT-FIN-005 | US-FIN-010 | Must Have   | Post-MVP |
| FR-FIN-011  | FT-FIN-005 | US-FIN-011 | Should Have | Post-MVP |
| FR-FIN-012  | FT-FIN-006 | US-FIN-012 | Should Have | MVP      |

Additional non-functional, data and technical requirements
shall be addressed through applicable acceptance criteria,
implementation tasks, architectural decisions and
verification activities.

## 5. Implementation Dependencies

Financial management depends on foundational agency,
identity, property and tenancy management capabilities.

The implementation of financial operations shall
prioritise monetary accuracy, transaction consistency,
historical record preservation and organisational
data isolation.

### 5.1 Proposed Implementation Sequence

| Sequence | Capability                                          | Backlog Reference | Release          |
|----------|-----------------------------------------------------|-------------------|------------------|
| 1        | Foundational identity and access management         | EP-IAM            | MVP              |
| 2        | Foundational agency management and data isolation   | EP-AGY            | MVP              |
| 3        | Property and rental unit management                 | EP-PRP            | MVP              |
| 4        | Tenancy and rental agreement management             | EP-TEN            | MVP              |
| 5        | Rental obligation management                        | US-TEN-009        | MVP              |
| 6        | Rental charge generation                            | US-FIN-001        | MVP              |
| 7        | Rental payment recording                            | US-FIN-003        | MVP              |
| 8        | Rental payment allocation                           | US-FIN-004        | MVP              |
| 9        | Outstanding rental balance tracking                 | US-FIN-005        | MVP              |
| 10       | Rental charge retrieval                             | US-FIN-002        | MVP              |
| 11       | Rental payment status tracking                      | US-FIN-006        | MVP              |
| 12       | Financial adjustments and reversals                 | US-FIN-007        | MVP              |
| 13       | Rental transaction history                          | US-FIN-008        | MVP              |
| 14       | Financial summaries                                 | US-FIN-012        | MVP              |
| 15       | Property income management                          | US-FIN-009        | Post-MVP         |
| 16       | Property expense management                         | US-FIN-010        | Post-MVP         |
| 17       | Maintenance and contractor management prerequisites | EP-MNT            | MVP prerequisite |
| 18       | Contractor invoice management                       | US-FIN-011        | Post-MVP         |

This sequence represents an initial implementation
proposal and may be refined during system design and
development planning.

Foundational monetary calculations, transaction
integrity constraints and historical record preservation
shall be introduced alongside the financial operations
that depend on them.

Financial balance and status calculations shall be
extended to account for adjustments and reversals when
the associated correction functionality is introduced.

### 5.2 Cross-Epic Dependencies

| Epic   | Relationship                                                                                                |
|--------|-------------------------------------------------------------------------------------------------------------|
| EP-IAM | Provides authentication, financial permissions and resource-level access control.                           |
| EP-AGY | Provides agency context, staff memberships and organisational data isolation.                               |
| EP-PRP | Provides property, rental unit and ownership associations required for property-level financial operations. |
| EP-TEN | Provides tenancy records, rental agreement terms, rental obligations and lifecycle information.             |
| EP-MNT | Provides maintenance work orders and contractor associations required for Post-MVP invoicing.               |
| EP-COM | May consume financial events for authorised operational notifications.                                      |
| EP-RPT | Consumes financial transaction records and financial summaries for reporting capabilities.                  |

### 5.3 Cross-Cutting Constraints

The following constraints shall be addressed throughout
financial management functionality:

- Organisational data isolation.
- Resource-level authorisation.
- Accurate monetary representation.
- Financial transaction atomicity.
- Concurrent operation consistency.
- Duplicate operation prevention.
- Rental charge uniqueness.
- Payment allocation integrity.
- Outstanding balance consistency.
- Financial status consistency.
- Effective-date consistency.
- Financial adjustment traceability.
- Historical financial record preservation.
- Financial summary reconciliation.
- Auditability of financial operations.

Detailed monetary calculations, allocation constraints,
financial lifecycle rules and correction mechanisms
shall be established within the Business Rules
specification.

### 5.4 Financial Integrity Considerations

Financial management shall distinguish between:

- Contractual rental obligations.
- Generated rental charges.
- Recorded rental payments.
- Payment allocations.
- Unallocated payment amounts.
- Outstanding rental balances.
- Financial adjustments and reversals.
- Property income records.
- Property expense records.
- Contractor invoices.

These concepts represent different financial
responsibilities and shall not be treated as
interchangeable records.

The detailed domain representation of these concepts
shall be established during domain modelling and
database design.

## 6. Release Summary

### 6.1 MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Epics        |         1 |           0 |     1 |
| Features     |         4 |           1 |     5 |
| User Stories |         8 |           1 |     9 |

The MVP establishes the foundational capabilities
required to manage rental charges, recorded payments,
payment allocations, outstanding balances, financial
adjustments and historical rental transactions.

Basic financial summaries are included as Should Have
functionality.

### 6.2 Post-MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Features     |         1 |           0 |     1 |
| User Stories |         2 |           1 |     3 |

Post-MVP functionality extends financial management
through property income management, property expense
management and contractor invoice management.

### 6.3 Future External Payment Integration

The System Requirements specification identifies
Stripe payment service integration as a Post-MVP
technical requirement under TR-EXT-003.

The associated business capabilities, functional
requirements, user stories and acceptance criteria
shall be established through subsequent backlog
refinement and approved scope changes.

External payment integration shall not be treated as
a prerequisite for MVP financial management.

The recording of rental payments within the MVP
does not represent direct payment processing,
custody of funds or regulated trust accounting.

### 6.4 MVP Epic Completion Criteria

The MVP portion of this epic shall be considered
complete when:

- All MVP Must Have user stories have been implemented.
- All applicable acceptance criteria have been satisfied.
- All mandatory MVP financial management requirements
  have been verified.
- Rental charges reflect applicable rental obligations
  and payment schedules.
- Duplicate rental charge generation is prevented.
- Valid rental payments can be recorded.
- Invalid rental payment amounts are rejected.
- Payments can be allocated across multiple rental
  charges.
- Rental charges can receive multiple payment
  allocations.
- Payment allocations cannot exceed available payment
  amounts.
- Payment allocations cannot exceed outstanding
  rental charge amounts.
- Allocations between unrelated tenancies are prevented.
- Cross-agency financial relationships are prevented.
- Concurrent financial operations maintain consistent
  financial records.
- Outstanding rental balances accurately reflect
  applicable financial transactions.
- Rental charge settlement and overdue statuses
  accurately reflect applicable financial information.
- Financial transactions can be corrected through
  traceable adjustments and reversals.
- Original financial transaction records are retained.
- Financial correction reasons are recorded.
- Historical rental transactions remain accessible
  following tenancy renewal and termination.
- Financial transaction failures do not establish
  incomplete financial records.
- Unauthorised financial access and modification
  are prevented.
- Applicable security and data integrity requirements
  have been satisfied.
- Relevant documentation and verification artefacts
  have been updated.
- No unresolved defects prevent release acceptance.
- Any deferred Should Have functionality has been
  documented.

### 6.5 Post-MVP Epic Completion Criteria

The Post-MVP portion of this epic shall be considered
complete when:

- All applicable Post-MVP Must Have user stories have
  been implemented.
- All applicable acceptance criteria have been satisfied.
- Property income can be recorded and retrieved.
- Rental payments are reflected without duplicate
  income recognition.
- Property expenses can be recorded and retrieved.
- Historical income and expense records are preserved.
- Applicable financial integrity constraints are
  satisfied.
- Implemented contractor invoice functionality
  satisfies its associated acceptance criteria.
- Any deferred Should Have functionality has been
  documented.
- Relevant documentation and verification artefacts
  have been updated.
- No unresolved defects prevent release acceptance.
