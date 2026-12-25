# Financial Management Business Rules

[Business Rules Specification](README.md) | [Cross-Domain Business Rules](cross-domain.md) | [Functional Requirements](../requirements/functional/financial-management.md) | [Epics, Features and User Stories](../user-stories/financial-management.md)

## 1. Introduction

### 1.1 Purpose

This document establishes the business rules governing rental charge generation, rental payment recording, payment allocation, outstanding balance tracking, financial adjustments, transaction history, property income, property expenses, contractor invoicing and financial summaries within EstateCore.

The purpose of these rules is to ensure that financial information remains accurate, consistent, attributable, historically interpretable and appropriately protected throughout its operational lifecycle.

Financial Management depends on authoritative tenancy relationships and effective contractual rental obligations.

### 1.2 Scope

This specification establishes business rules governing:

- Financial record identity.
- Financial record organisational ownership.
- Financial operation authority.
- Monetary representation and precision.
- Monetary rounding.
- Rental charge generation.
- Rental billing periods.
- Rental charge due dates.
- Partial-period rental calculations.
- Rental obligation amendments.
- Duplicate charge prevention.
- Rental payment recording.
- Payment allocation.
- Partial payments.
- Excess and unallocated payments.
- Outstanding rental balances.
- Rental payment status.
- Overdue rental obligations.
- Financial transaction adjustments.
- Payment and allocation reversals.
- Financial transaction integrity.
- Concurrent financial operations.
- Financial transaction history.
- Property income management.
- Property expense management.
- Contractor invoice management.
- Financial summary calculation.
- Financial reconciliation.
- Financial information access.
- Financial activity accountability.
- Historical financial record preservation.
- Future external payment service integration.

### 1.3 Associated Epic

- **Epic Identifier:** EP-FIN
- **Epic Name:** Financial Management
- **Epic Specification:** [Financial Management](../user-stories/financial-management.md)

### 1.4 Associated Personas

| Persona Identifier | Persona                | Relationship                                                                                                                            |
|--------------------|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| PER-AGY            | Agency Administrator   | Oversees agency financial operations and financial accountability.                                                                      |
| PER-MGR            | Property Manager       | Manages rental charges, recorded payments and property financial information.                                                           |
| PER-OWN            | Property Owner         | Reviews authorised financial information concerning associated properties.                                                              |
| PER-TEN            | Tenant                 | Reviews applicable rental charges, payments and outstanding obligations.                                                                |
| PER-CON            | Contractor             | Reviews authorised invoice information where contractor invoicing is supported.                                                         |
| PER-PLA            | Platform Administrator | Performs explicitly authorised platform administrative activities without automatically receiving unrestricted agency financial access. |

### 1.5 References

| Reference                                                                                 | Description                                                                |
|-------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| [Project Scope](../scope.md)                                                              | Establishes financial management scope and exclusions.                     |
| [Financial Management Requirements](../requirements/functional/financial-management.md)   | Establishes applicable financial functional requirements.                  |
| [Tenancy Management Requirements](../requirements/functional/tenancy-management.md)       | Establishes contractual rental obligation requirements.                    |
| [Property Management Requirements](../requirements/functional/property-management.md)     | Establishes property and rental unit relationships.                        |
| [Reporting and Analytics Requirements](../requirements/functional/reporting-analytics.md) | Establishes financial reporting requirements.                              |
| [Non-Functional Requirements](../requirements/non-functional.md)                          | Establishes security, reliability and performance requirements.            |
| [Data Requirements](../requirements/data.md)                                              | Establishes monetary representation, integrity and retention requirements. |
| [Technical Requirements](../requirements/technical.md)                                    | Establishes applicable technical and external integration requirements.    |
| [Financial Management Epic](../user-stories/financial-management.md)                      | Establishes associated features and user stories.                          |
| [Cross-Domain Business Rules](cross-domain.md)                                            | Establishes shared business invariants.                                    |
| [Tenancy Management Business Rules](tenancy-management.md)                                | Establishes contractual rental obligation policies.                        |
| [Property Management Business Rules](property-management.md)                              | Establishes property-related financial context.                            |
| [User and Access Management Business Rules](user-access-management.md)                    | Establishes financial resource access boundaries.                          |
| [Business Rule Conventions](README.md#2-business-rule-conventions)                        | Establishes business rule documentation conventions.                       |

### 1.6 Financial and Regulatory Boundaries

EstateCore initially provides operational rental financial record management.

The MVP shall not independently:

- Receive or hold tenant funds.
- Process actual rental payments.
- Operate regulated trust accounts.
- Distribute rental proceeds to property owners.
- Execute contractor payments.
- Manage regulated rental bonds.
- Provide statutory financial statements.
- Determine taxation obligations.
- Certify financial or regulatory compliance.

Recorded payments represent externally received or simulated financial transactions.

Financial balances represent operational rental obligations and recorded settlement information rather than verified bank account balances.

The proposed rental ledger must not be represented as a complete general accounting system or compliant trust accounting ledger.

Future payment processing and regulated financial functionality require separate scope, security, contractual and regulatory review.

## 2. Business Rule Catalogue

| Identifier | Business Rule                             | Category      | Enforcement | Release  |
|------------|-------------------------------------------|---------------|-------------|----------|
| BR-FIN-001 | Independent Financial Record Identity     | Structural    | Mandatory   | MVP      |
| BR-FIN-002 | Financial Record Organisational Ownership | Structural    | Mandatory   | MVP      |
| BR-FIN-003 | Financial Relationship Integrity          | Constraint    | Mandatory   | MVP      |
| BR-FIN-004 | Financial Operation Authority             | Authorisation | Mandatory   | MVP      |
| BR-FIN-005 | Supported Financial Currency              | Constraint    | Mandatory   | MVP      |
| BR-FIN-006 | Exact Monetary Representation             | Constraint    | Mandatory   | MVP      |
| BR-FIN-007 | Monetary Rounding Consistency             | Calculation   | Mandatory   | MVP      |
| BR-FIN-008 | Financial Amount Validity                 | Constraint    | Mandatory   | MVP      |
| BR-FIN-009 | Financial Date Classification             | Temporal      | Mandatory   | MVP      |
| BR-FIN-010 | Rental Charge Contractual Origin          | Structural    | Mandatory   | MVP      |
| BR-FIN-011 | Rental Charge Generation Eligibility      | Operational   | Mandatory   | MVP      |
| BR-FIN-012 | Rental Charge Period Validity             | Temporal      | Mandatory   | MVP      |
| BR-FIN-013 | Rental Billing Frequency                  | Temporal      | Mandatory   | MVP      |
| BR-FIN-014 | Rental Billing Anchor Consistency         | Temporal      | Mandatory   | MVP      |
| BR-FIN-015 | Monthly Billing Boundary Treatment        | Temporal      | Mandatory   | MVP      |
| BR-FIN-016 | Rental Charge Due Date Determination      | Temporal      | Mandatory   | MVP      |
| BR-FIN-017 | Partial-Period Rental Calculation         | Calculation   | Mandatory   | MVP      |
| BR-FIN-018 | Rental Amendment Boundary Calculation     | Calculation   | Mandatory   | MVP      |
| BR-FIN-019 | Rental Charge Amount Determination        | Calculation   | Mandatory   | MVP      |
| BR-FIN-020 | Rental Charge Generation Uniqueness       | Constraint    | Mandatory   | MVP      |
| BR-FIN-021 | Rental Charge Generation Idempotency      | Operational   | Mandatory   | MVP      |
| BR-FIN-022 | Missed Rental Charge Processing           | Operational   | Mandatory   | MVP      |
| BR-FIN-023 | Posted Rental Charge Protection           | Historical    | Mandatory   | MVP      |
| BR-FIN-024 | Rental Charge Retrieval Authority         | Authorisation | Mandatory   | MVP      |
| BR-FIN-025 | Rental Payment Association                | Structural    | Mandatory   | MVP      |
| BR-FIN-026 | Rental Payment Recording Eligibility      | Operational   | Mandatory   | MVP      |
| BR-FIN-027 | Rental Payment Information Validity       | Constraint    | Mandatory   | MVP      |
| BR-FIN-028 | Rental Payment Duplicate Prevention       | Constraint    | Mandatory   | MVP      |
| BR-FIN-029 | Rental Payment Recording Idempotency      | Operational   | Mandatory   | MVP      |
| BR-FIN-030 | Posted Rental Payment Protection          | Historical    | Mandatory   | MVP      |
| BR-FIN-031 | Explicit Payment Allocation               | Structural    | Mandatory   | MVP      |
| BR-FIN-032 | Payment Allocation Eligibility            | Constraint    | Mandatory   | MVP      |
| BR-FIN-033 | Payment Allocation Amount Validity        | Constraint    | Mandatory   | MVP      |
| BR-FIN-034 | Payment Allocation Capacity               | Calculation   | Mandatory   | MVP      |
| BR-FIN-035 | Rental Charge Allocation Capacity         | Calculation   | Mandatory   | MVP      |
| BR-FIN-036 | Multiple Charge Allocation                | Structural    | Mandatory   | MVP      |
| BR-FIN-037 | Multiple Payment Allocation               | Structural    | Mandatory   | MVP      |
| BR-FIN-038 | Payment Allocation Ordering               | Operational   | Conditional | MVP      |
| BR-FIN-039 | Partial Payment Treatment                 | Operational   | Mandatory   | MVP      |
| BR-FIN-040 | Unallocated Payment Treatment             | Calculation   | Mandatory   | MVP      |
| BR-FIN-041 | Excess Payment Treatment                  | Operational   | Mandatory   | MVP      |
| BR-FIN-042 | Concurrent Payment Allocation Integrity   | Constraint    | Mandatory   | MVP      |
| BR-FIN-043 | Allocation Transaction Atomicity          | Operational   | Mandatory   | MVP      |
| BR-FIN-044 | Rental Charge Outstanding Balance         | Calculation   | Mandatory   | MVP      |
| BR-FIN-045 | Tenancy Outstanding Rental Balance        | Calculation   | Mandatory   | MVP      |
| BR-FIN-046 | Rental Charge Settlement Status           | Derivation    | Mandatory   | MVP      |
| BR-FIN-047 | Overdue Rental Charge Determination       | Derivation    | Mandatory   | MVP      |
| BR-FIN-048 | Financial Status Independence             | Constraint    | Mandatory   | MVP      |
| BR-FIN-049 | Financial Adjustment Authority            | Authorisation | Mandatory   | MVP      |
| BR-FIN-050 | Explicit Financial Adjustment Records     | Historical    | Mandatory   | MVP      |
| BR-FIN-051 | Rental Charge Adjustment Integrity        | Constraint    | Mandatory   | MVP      |
| BR-FIN-052 | Payment Allocation Reversal               | Operational   | Mandatory   | MVP      |
| BR-FIN-053 | Rental Payment Reversal                   | Operational   | Mandatory   | MVP      |
| BR-FIN-054 | Financial Reversal Capacity               | Constraint    | Mandatory   | MVP      |
| BR-FIN-055 | Financial Reversal Idempotency            | Operational   | Mandatory   | MVP      |
| BR-FIN-056 | Financial Adjustment Atomicity            | Operational   | Mandatory   | MVP      |
| BR-FIN-057 | Financial Balance Recalculation           | Derivation    | Mandatory   | MVP      |
| BR-FIN-058 | Tenancy Conclusion Financial Continuity   | Historical    | Mandatory   | MVP      |
| BR-FIN-059 | Financial Transaction History             | Historical    | Mandatory   | MVP      |
| BR-FIN-060 | Financial Transaction Traceability        | Historical    | Mandatory   | MVP      |
| BR-FIN-061 | Financial Resource Access                 | Authorisation | Mandatory   | MVP      |
| BR-FIN-062 | Financial Activity Accountability         | Historical    | Mandatory   | MVP      |
| BR-FIN-063 | Financial Record Disposal Eligibility     | Constraint    | Mandatory   | MVP      |
| BR-FIN-064 | Financial Summary Scope                   | Constraint    | Conditional | MVP      |
| BR-FIN-065 | Financial Summary Calculation             | Calculation   | Conditional | MVP      |
| BR-FIN-066 | Financial Summary Reconciliation          | Calculation   | Conditional | MVP      |
| BR-FIN-067 | Property Income Association               | Structural    | Mandatory   | Post-MVP |
| BR-FIN-068 | Property Income Recognition               | Operational   | Mandatory   | Post-MVP |
| BR-FIN-069 | Duplicate Income Recognition Prevention   | Constraint    | Mandatory   | Post-MVP |
| BR-FIN-070 | Property Expense Association              | Structural    | Mandatory   | Post-MVP |
| BR-FIN-071 | Property Expense Information Validity     | Constraint    | Mandatory   | Post-MVP |
| BR-FIN-072 | Property Expense Recognition              | Operational   | Mandatory   | Post-MVP |
| BR-FIN-073 | Property Income and Expense Adjustments   | Historical    | Mandatory   | Post-MVP |
| BR-FIN-074 | Contractor Invoice Association            | Structural    | Conditional | Post-MVP |
| BR-FIN-075 | Contractor Invoice Information Validity   | Constraint    | Conditional | Post-MVP |
| BR-FIN-076 | Contractor Invoice Uniqueness             | Constraint    | Conditional | Post-MVP |
| BR-FIN-077 | Contractor Invoice Lifecycle              | Lifecycle     | Conditional | Post-MVP |
| BR-FIN-078 | Contractor Invoice Approval Authority     | Authorisation | Conditional | Post-MVP |
| BR-FIN-079 | Contractor Invoice Expense Recognition    | Operational   | Conditional | Post-MVP |
| BR-FIN-080 | Contractor Invoice Settlement Recording   | Operational   | Conditional | Post-MVP |
| BR-FIN-081 | External Payment Verification             | Constraint    | Conditional | Post-MVP |
| BR-FIN-082 | External Payment Event Idempotency        | Operational   | Conditional | Post-MVP |
| BR-FIN-083 | External Payment Reconciliation           | Operational   | Conditional | Post-MVP |
| BR-FIN-084 | External Payment Information Protection   | Authorisation | Conditional | Post-MVP |

## 3. Financial Identity and Monetary Integrity

### BR-FIN-001 - Independent Financial Record Identity

**Rule Statement**

Every financial record must possess a unique and stable identity independent of its monetary amount, transaction status and associated stakeholder.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Payment, Payment Allocation, Financial Adjustment
- **Requirement References:** FR-FIN-001, FR-FIN-003, FR-FIN-004, DR-INT-001
- **User Story References:** US-FIN-001, US-FIN-003, US-FIN-004
- **Related Business Rules:** BR-FIN-002, BR-FIN-060

**Rationale**

Maintain consistent financial identification throughout settlement, adjustment and reversal operations.

**Conditions**

Financial identity must remain stable throughout:

- Payment allocation.
- Partial settlement.
- Full settlement.
- Financial adjustment.
- Reversal.
- Tenancy conclusion.

External transaction references must remain distinguishable from internal financial identifiers.

**Verification Criteria**

- Every financial record possesses a unique identifier.
- Settlement operations preserve financial identity.
- Reversals reference identifiable original records.

### BR-FIN-002 - Financial Record Organisational Ownership

**Rule Statement**

Every agency-scoped financial record must belong to exactly one agency.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Tenancy, Rent Charge, Payment, Payment Allocation
- **Requirement References:** FR-AGY-009, DR-ISO-001, DR-ISO-002
- **User Story References:** US-FIN-001, US-FIN-003, US-FIN-004
- **Related Business Rules:** BR-TEN-003, BR-FIN-003

**Rationale**

Prevent financial information and transactions from crossing organisational boundaries.

**Conditions**

Rental financial ownership must resolve through the associated tenancy.

Payment allocations must preserve the organisational ownership of both the payment and rental charge.

Financial adjustments and reversals must belong to the same agency as their original records.

Ordinary financial operations must not transfer organisational ownership.

**Verification Criteria**

- Every financial record possesses identifiable agency ownership.
- Cross-agency financial associations are rejected.
- Financial reversals preserve organisational scope.

### BR-FIN-003 - Financial Relationship Integrity

**Rule Statement**

Financial records must reference valid and mutually consistent business relationships.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation, Rent Charge, Payment, Payment Allocation
- **Requirement References:** FR-FIN-001, FR-FIN-004, DR-INT-002, DR-INT-005
- **User Story References:** US-FIN-001, US-FIN-004
- **Related Business Rules:** BR-FIN-002, BR-FIN-032

**Rationale**

Prevent contradictory or orphaned financial transactions.

**Conditions**

Financial relationships must preserve:

- Valid referenced entities.
- Consistent organisational ownership.
- Applicable tenancy relationships.
- Applicable currency.
- Valid transaction references.
- Required historical information.

**Verification Criteria**

- Invalid financial references are rejected.
- Unrelated tenancy allocations are rejected.
- Historical financial relationships remain identifiable.

### BR-FIN-004 - Financial Operation Authority

**Rule Statement**

Financial operations may be performed only by eligible actors possessing the applicable operation-specific authority.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency, Financial Record
- **Requirement References:** FR-IAM-007, FR-IAM-009, NFR-SEC-003
- **User Story References:** US-FIN-003, US-FIN-004, US-FIN-007
- **Related Business Rules:** BR-FIN-049, BR-FIN-061

**Rationale**

Protect financial records against unauthorised modification.

**Conditions**

Financial authority must consider:

- Account eligibility.
- Agency eligibility.
- Operation-specific permission.
- Resource access.
- Financial record state.
- Applicable business constraints.

Property ownership and tenant participation must not independently grant financial modification authority.

Automated financial operations must execute under explicitly established system authority.

**Verification Criteria**

- Authorised financial operations succeed.
- Unauthorised financial operations are rejected.
- Administrative authority does not bypass financial constraints.

### BR-FIN-005 - Supported Financial Currency

**Rule Statement**

Every monetary financial record must identify a supported currency.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Obligation, Rent Charge, Payment, Financial Adjustment
- **Requirement References:** DR-STO-003, FR-FIN-001, FR-FIN-003
- **User Story References:** US-FIN-001, US-FIN-003
- **Related Business Rules:** BR-FIN-006, BR-TEN-050

**Rationale**

Prevent ambiguous monetary interpretation and unsupported currency conversion.

**Conditions**

The proposed MVP supports Australian dollars (AUD).

Payments and charges involved in an allocation must use the same currency.

Automatic foreign exchange conversion is excluded from the MVP.

**Verification Criteria**

- AUD financial records are accepted.
- Unsupported currencies are rejected.
- Cross-currency allocations are rejected.

### BR-FIN-006 - Exact Monetary Representation

**Rule Statement**

Financial amounts must use exact monetary representation appropriate to their supported currency.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Financial Record
- **Requirement References:** DR-STO-003, DR-INT-005
- **User Story References:** US-FIN-001, US-FIN-003, US-FIN-004
- **Related Business Rules:** BR-FIN-005, BR-FIN-007

**Rationale**

Prevent floating-point representation errors from compromising financial calculations.

**Conditions**

Posted AUD financial amounts must be representable to two decimal places.

Intermediate calculations may use greater precision.

Financial calculations must not rely on binary floating-point approximations as authoritative monetary values.

**Verification Criteria**

- Monetary values retain exact cent-level representation.
- Repeated financial calculations do not accumulate floating-point discrepancies.
- Unsupported monetary precision is rejected or explicitly rounded according to policy.

### BR-FIN-007 - Monetary Rounding Consistency

**Rule Statement**

Financial calculations must apply a consistent and explicitly defined monetary rounding policy.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Financial Adjustment, Financial Summary
- **Requirement References:** DR-STO-003, DR-INT-005
- **User Story References:** US-FIN-001, US-FIN-005
- **Related Business Rules:** BR-FIN-006, BR-FIN-017, BR-FIN-018

**Rationale**

Ensure equivalent financial calculations produce equivalent monetary outcomes.

**Conditions**

The proposed rounding convention uses:

- Exact decimal arithmetic.
- Sufficient intermediate calculation precision.
- Rounding to the nearest cent.
- Half-up rounding at the final charge calculation boundary.

Intermediate daily rental rates must not be prematurely rounded where doing so changes the final charge.

Where one calculated amount is divided into multiple posted components, the component amounts must reconcile with the authoritative rounded total.

**Verification Criteria**

- Equivalent calculations produce identical rounded results.
- Half-cent boundaries follow the approved policy.
- Posted components reconcile with the authoritative total.
- Intermediate rounding does not introduce unintended discrepancies.

### BR-FIN-008 - Financial Amount Validity

**Rule Statement**

Financial amounts must satisfy the sign, precision and range restrictions applicable to their transaction type.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Payment, Payment Allocation, Financial Adjustment
- **Requirement References:** DR-VAL-003, DR-INT-005
- **User Story References:** US-FIN-001, US-FIN-003, US-FIN-004
- **Related Business Rules:** BR-FIN-006, BR-FIN-050

**Rationale**

Prevent invalid financial amounts from entering operational financial records.

**Conditions**

Ordinary rental charges must possess positive amounts.

Recorded payments must possess positive amounts.

Payment allocations must possess positive amounts.

Adjustments and reversals must explicitly identify their financial direction.

Negative ordinary payments must not be used as substitutes for payment reversals.

Zero-value rental periods may be represented through an approved contractual concession policy without creating meaningless zero-value financial transactions.

Maximum supported monetary amounts shall be established during data design.

**Verification Criteria**

- Invalid negative ordinary transactions are rejected.
- Zero-value payments and allocations are rejected.
- Monetary range restrictions are enforced.
- Financial adjustments remain distinguishable from ordinary transactions.

### BR-FIN-009 - Financial Date Classification

**Rule Statement**

Financial records must distinguish the dates and times relevant to their contractual, financial and administrative purposes.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Payment, Payment Allocation, Financial Adjustment
- **Requirement References:** DR-STO-004, DR-AUD-001
- **User Story References:** US-FIN-001, US-FIN-003, US-FIN-008
- **Related Business Rules:** BR-FIN-012, BR-FIN-016

**Rationale**

Prevent ambiguity between when an obligation applies, when money was received and when information was recorded.

**Conditions**

Financial information may distinguish:

- Billing period commencement.
- Billing period ending boundary.
- Charge due date.
- Financial effective date.
- Payment receipt date.
- Allocation effective date.
- Transaction recording timestamp.
- Adjustment or reversal effective date.

Recording timestamps must not replace financial effective dates.

Date-only financial calculations must use an explicitly established business timezone.

The proposed initial business timezone is Australia/Melbourne.

**Verification Criteria**

- Financial dates remain independently identifiable.
- Historical payment recording preserves the original receipt date.
- Due-date calculations use consistent business dates.
- Recording timestamps remain attributable.

## 4. Rental Charge Generation

### BR-FIN-010 - Rental Charge Contractual Origin

**Rule Statement**

Every ordinary rental charge must originate from an identifiable tenancy and applicable contractual rental obligation.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation, Rent Charge
- **Requirement References:** FR-FIN-001, FR-TEN-009
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-TEN-049, BR-TEN-055

**Rationale**

Ensure rental charges remain attributable to authoritative contractual terms.

**Conditions**

A rental charge must identify:

- Associated tenancy.
- Applicable billing period.
- Applicable rental obligation information.
- Original calculated amount.
- Applicable currency.
- Due date.
- Generation information.

Where a billing period spans multiple rental obligation versions, the charge must retain sufficient calculation information to identify the contributing terms.

**Verification Criteria**

- Every ordinary rental charge possesses an identifiable contractual origin.
- Charges without valid contractual relationships are rejected.
- Historical rental amounts remain interpretable after contractual amendments.

### BR-FIN-011 - Rental Charge Generation Eligibility

**Rule Statement**

Rental charges may be generated only where applicable tenancy and contractual rental obligation eligibility requirements are satisfied.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation, Rent Charge
- **Requirement References:** FR-FIN-001, FR-TEN-009
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-TEN-055, BR-FIN-012

**Rationale**

Prevent financial obligations from being generated against invalid contractual periods.

**Conditions**

Charge generation must evaluate:

- Tenancy commitment.
- Effective contractual period.
- Effective rental obligation.
- Billing period eligibility.
- Charge generation timing.
- Existing generated charges.

Draft tenancies must not generate ordinary posted rental charges.

Cancelled tenancies must not generate new ordinary rental charges.

The proposed MVP generates charges for commenced tenancies.

Advance charge generation for scheduled tenancies requires separate approval.

Concluded tenancies may receive authorised historical charges for previously incurred obligations.

**Verification Criteria**

- Eligible contractual periods generate charges.
- Draft and cancelled tenancies do not generate new ordinary charges.
- Charges remain restricted to applicable contractual periods.
- Historical processing does not extend contractual occupation.

### BR-FIN-012 - Rental Charge Period Validity

**Rule Statement**

Every ordinary rental charge must represent a valid billing period containing eligible contractual rental dates.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation, Rent Charge
- **Requirement References:** FR-FIN-001, DR-STO-004
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-TEN-009, BR-FIN-017

**Rationale**

Prevent rental charges from covering invalid or ambiguous contractual periods.

**Conditions**

Billing periods shall use half-open date intervals.

The nominal billing period must possess a valid commencement and ending boundary.

The chargeable portion must be restricted to the intersection of:

- Nominal billing period.
- Effective tenancy period.
- Applicable rental obligation periods.

A charge must not include dates outside the applicable contractual period.

**Verification Criteria**

- Valid billing periods are accepted.
- Invalid date ordering is rejected.
- Exclusive ending boundaries are respected.
- Partial contractual periods are calculated correctly.

### BR-FIN-013 - Rental Billing Frequency

**Rule Statement**

Rental charge recurrence must follow the supported frequency established by the applicable contractual rental obligation.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Obligation, Rent Charge
- **Requirement References:** FR-FIN-001, FR-TEN-009
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-TEN-051, BR-FIN-014

**Rationale**

Ensure recurring rental charges follow recorded contractual terms.

**Conditions**

The proposed supported frequencies are:

- Weekly.
- Fortnightly.
- Monthly.

Weekly periods contain seven calendar days.

Fortnightly periods contain fourteen calendar days.

Monthly periods follow calendar-month recurrence.

A frequency change must occur through an authorised contractual amendment.

**Verification Criteria**

- Weekly recurrence follows seven-day intervals.
- Fortnightly recurrence follows fourteen-day intervals.
- Monthly recurrence respects calendar boundaries.
- Unsupported frequencies are rejected.

### BR-FIN-014 - Rental Billing Anchor Consistency

**Rule Statement**

Every recurring rental obligation must possess an identifiable billing anchor from which its billing boundaries are determined.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Obligation, Rent Schedule
- **Requirement References:** FR-FIN-001, FR-TEN-009
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-FIN-013, BR-FIN-015

**Rationale**

Prevent recurring billing dates from drifting due to delayed processing.

**Conditions**

Billing boundaries must derive from the authoritative billing anchor.

The proposed default billing anchor is the contractual commencement date.

An explicitly recorded alternative anchor may be supported.

The date on which a charge generation process executes must not independently change the billing anchor.

**Verification Criteria**

- Billing periods remain reproducible.
- Delayed charge generation does not shift subsequent billing dates.
- Anchor amendments remain explicitly attributable.

### BR-FIN-015 - Monthly Billing Boundary Treatment

**Rule Statement**

Monthly billing must use a consistent calendar-month boundary policy that preserves the original billing anchor.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Obligation, Rent Schedule
- **Requirement References:** FR-FIN-001, FR-TEN-009
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-FIN-013, BR-FIN-014

**Rationale**

Prevent inconsistent billing dates in months of different lengths.

**Conditions**

The proposed monthly recurrence policy uses the original anchor day.

Where the anchor day does not exist in a target month, the final calendar day of that month is used.

Subsequent months must continue using the original anchor day rather than the adjusted day.

Leap years must be handled consistently.

**Examples**

For a billing anchor on 31 January 2026:

- 31 January 2026.
- 28 February 2026.
- 31 March 2026.
- 30 April 2026.
- 31 May 2026.

**Verification Criteria**

- Shorter months use valid ending dates.
- Subsequent months return to the original anchor day where possible.
- Leap-year February boundaries are calculated correctly.
- Monthly recurrence does not permanently drift.

### BR-FIN-016 - Rental Charge Due Date Determination

**Rule Statement**

Every posted rental charge must possess an explicit due date determined by the applicable contractual billing policy.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Rental Obligation
- **Requirement References:** FR-FIN-001, FR-FIN-006
- **User Story References:** US-FIN-001, US-FIN-006
- **Related Business Rules:** BR-FIN-009, BR-FIN-047

**Rationale**

Establish an unambiguous boundary for financial settlement and overdue tracking.

**Conditions**

The proposed MVP defaults the due date to the commencement of the applicable chargeable billing period.

Alternative contractual due-date conventions require explicit support.

Delayed generation must not independently replace the original due date.

Due-date amendments must remain attributable.

The system must not infer legal enforcement rights solely from an operational due date.

**Verification Criteria**

- Every posted charge possesses a valid due date.
- Delayed processing preserves the applicable due date.
- Overdue calculations use the recorded due date.

### BR-FIN-017 - Partial-Period Rental Calculation

**Rule Statement**

Rental charges covering only part of a nominal billing period must be calculated proportionally according to the approved proration policy.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation, Rent Charge
- **Requirement References:** FR-FIN-001, FR-TEN-009
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-FIN-007, BR-FIN-012

**Rationale**

Prevent tenants from being charged ordinary rent for dates outside their effective contractual period.

**Conditions**

The proposed calculation is:

    Prorated Amount =
        Contractual Period Amount
        × Eligible Calendar Days
        ÷ Nominal Billing Period Calendar Days

Eligible calendar days must be determined using half-open intervals.

Monthly calculations must use the actual length of the nominal billing period.

The final amount must follow the approved monetary rounding policy.

Contractually specified alternative calculation methods require separate approval.

**Example**

    Weekly Rental Amount: AUD 550.00
    Nominal Billing Period: 7 days
    Eligible Rental Days: 3 days

    Prorated Amount =
        550.00 × 3 ÷ 7

    Posted Charge = AUD 235.71

**Verification Criteria**

- Full-period calculations produce the contractual amount.
- Partial-period calculations include only eligible days.
- Monthly proration respects actual period length.
- Monetary rounding remains consistent.

### BR-FIN-018 - Rental Amendment Boundary Calculation

**Rule Statement**

A billing period containing multiple effective rental obligation amounts must be calculated using the contractual amount applicable to each eligible segment.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Obligation, Rent Charge
- **Requirement References:** FR-FIN-001, FR-TEN-009
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-TEN-054, BR-FIN-017

**Rationale**

Ensure rental amendments take effect at their recorded contractual boundaries.

**Conditions**

Where the billing frequency and anchor remain unchanged:

- Divide the billing period at each applicable amendment boundary.
- Calculate each segment using its effective contractual amount.
- Sum the unrounded segment amounts.
- Round the final charge according to the monetary policy.

Frequency or billing anchor changes must establish an explicit schedule transition without overlapping or omitted chargeable dates.

Existing posted charges must be corrected through financial adjustments rather than overwritten.

**Example**

    Nominal Billing Period: 7 days

    Original Weekly Amount: AUD 500.00
    Original Amount Applicable: 3 days

    Amended Weekly Amount: AUD 550.00
    Amended Amount Applicable: 4 days

    Charge =
        (500.00 × 3 ÷ 7)
        + (550.00 × 4 ÷ 7)

    Posted Charge = AUD 528.57

**Verification Criteria**

- Each segment uses its applicable rental amount.
- Amendment boundaries do not create duplicate chargeable dates.
- Posted historical charges remain protected.
- Segment calculations reconcile with the final charge.

### BR-FIN-019 - Rental Charge Amount Determination

**Rule Statement**

Every ordinary rental charge amount must be reproducible from its authoritative contractual and calculation information.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Obligation, Rent Charge
- **Requirement References:** FR-FIN-001, DR-INT-005
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-FIN-010, BR-FIN-017, BR-FIN-018

**Rationale**

Maintain explainable financial obligations throughout contractual changes.

**Conditions**

Required calculation information must identify:

- Applicable rental amount or amounts.
- Billing frequency.
- Nominal billing period.
- Eligible chargeable dates.
- Applicable proration method.
- Final rounded amount.

Multiple tenants participating in one tenancy must not independently multiply the rental charge.

Approved rent-free periods must remain identifiable without generating invalid financial amounts.

**Verification Criteria**

- Original charge calculations can be reproduced.
- Multiple tenants do not inflate charges.
- Rental obligation amendments do not destroy historical calculation information.

### BR-FIN-020 - Rental Charge Generation Uniqueness

**Rule Statement**

The same ordinary contractual rental obligation must not be charged more than once for the same chargeable dates.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation, Rent Charge
- **Requirement References:** FR-FIN-001, DR-INT-003, NFR-REL-002
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-FIN-021, BR-FIN-023

**Rationale**

Prevent duplicate financial obligations.

**Conditions**

Charge uniqueness must consider:

- Associated tenancy.
- Charge classification.
- Applicable billing period.
- Previously charged contractual dates.
- Existing financial adjustment relationships.

A rental obligation amendment must not independently permit the same dates to be charged again.

Financial adjustments must remain distinguishable from duplicate ordinary charges.

Concurrent generation must preserve charge uniqueness.

**Verification Criteria**

- Duplicate ordinary charges are rejected or safely reused.
- Overlapping ordinary charge coverage is prevented.
- Concurrent generation cannot establish duplicate obligations.
- Valid financial adjustments remain supported.

### BR-FIN-021 - Rental Charge Generation Idempotency

**Rule Statement**

Repeated execution of the same rental charge generation operation must not create additional financial obligations.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Charge Generation Operation
- **Requirement References:** FR-FIN-001, NFR-REL-003
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-FIN-020, BR-FIN-022

**Rationale**

Ensure financial processing remains safe during retries, interruptions and repeated scheduled execution.

**Conditions**

Repeated generation may occur because of:

- Scheduled process retries.
- Network failures.
- Application restarts.
- Manual reprocessing.
- Concurrent background execution.

An already completed equivalent generation operation must not establish another charge.

Reusing an operation identity with materially different input must not silently modify the original result.

**Verification Criteria**

- Repeated generation produces no duplicate charges.
- Interrupted processing may safely resume.
- Concurrent equivalent generation remains idempotent.
- Conflicting operation reuse is rejected.

### BR-FIN-022 - Missed Rental Charge Processing

**Rule Statement**

Missed eligible rental charge generation must remain recoverable without omitting or duplicating contractual obligations.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Obligation, Rent Charge
- **Requirement References:** FR-FIN-001, NFR-REL-006
- **User Story References:** US-FIN-001
- **Related Business Rules:** BR-FIN-014, BR-FIN-021

**Rationale**

Prevent temporary system unavailability from permanently losing financial obligations.

**Conditions**

Recovery processing must identify eligible billing periods that have not been correctly charged.

Recovered charges must use the original contractual billing periods and applicable historical rental terms.

The actual processing timestamp must remain distinguishable from the financial effective date.

Historical periods already charged must not be charged again.

**Verification Criteria**

- Missed eligible periods can be recovered.
- Existing charges remain unduplicated.
- Historical rental terms remain authoritative.
- Recovery preserves original due dates.

### BR-FIN-023 - Posted Rental Charge Protection

**Rule Statement**

Posted rental charges must not be silently overwritten or destructively deleted through ordinary financial operations.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Financial Adjustment
- **Requirement References:** FR-FIN-007, FR-FIN-008, DR-RET-002
- **User Story References:** US-FIN-007, US-FIN-008
- **Related Business Rules:** BR-FIN-050, BR-FIN-051

**Rationale**

Preserve reliable financial transaction history.

**Conditions**

Protected charge information includes:

- Original amount.
- Original contractual calculation information.
- Original billing period.
- Original due date.
- Original recording metadata.

Corrections affecting posted financial amounts must be represented through explicit adjustment records.

Corrections to non-monetary metadata must remain attributable where permitted.

**Verification Criteria**

- Posted charge amounts cannot be silently overwritten.
- Ordinary deletion of posted charges is prevented.
- Adjustments preserve the original transaction.

### BR-FIN-024 - Rental Charge Retrieval Authority

**Rule Statement**

Rental charge information may be retrieved only through an authorised financial resource relationship.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Tenancy, User
- **Requirement References:** FR-FIN-002, FR-IAM-009
- **User Story References:** US-FIN-002
- **Related Business Rules:** BR-FIN-061, BR-TEN-057

**Rationale**

Prevent unauthorised disclosure of rental financial obligations.

**Conditions**

Rental charge retrieval must preserve:

- Organisational isolation.
- Applicable staff permissions.
- Tenancy-derived access restrictions.
- Property ownership access restrictions.
- Historical access restrictions.

**Verification Criteria**

- Authorised actors may retrieve applicable charges.
- Unrelated financial charges remain inaccessible.
- Filtering and pagination do not bypass access restrictions.

## 5. Rental Payment Recording

### BR-FIN-025 - Rental Payment Association

**Rule Statement**

Every ordinary recorded rental payment must reference exactly one identifiable tenancy under the proposed MVP financial model.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Payment
- **Requirement References:** FR-FIN-003, DR-INT-004
- **User Story References:** US-FIN-003
- **Related Business Rules:** BR-FIN-002, BR-FIN-032

**Rationale**

Establish an unambiguous financial context for payment allocation.

**Conditions**

A tenancy may possess multiple recorded payments.

A payment may identify an individual payer where that information is available.

The payer must remain distinguishable from the tenancy receiving the payment.

A payment must not be allocated across unrelated tenancies.

Cross-tenancy payment transfers require a separately approved financial workflow.

**Verification Criteria**

- Every ordinary payment references a valid tenancy.
- Multiple payments may reference the same tenancy.
- Cross-agency payment relationships are rejected.

### BR-FIN-026 - Rental Payment Recording Eligibility

**Rule Statement**

Rental payments may be recorded only through an authorised operation against an eligible financial context.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Payment, User
- **Requirement References:** FR-FIN-003
- **User Story References:** US-FIN-003
- **Related Business Rules:** BR-FIN-004, BR-FIN-027

**Rationale**

Ensure payment records represent identifiable financial events.

**Conditions**

Payment recording requires:

- Applicable recording authority.
- Valid tenancy association.
- Valid payment information.
- Supported currency.
- Positive payment amount.
- Recorded receipt information.

Payments may be recorded against concluded tenancies where outstanding obligations remain.

Recording a payment does not independently execute a transfer of funds.

A payment must not be represented as externally verified unless such verification has occurred.

**Verification Criteria**

- Authorised payment recording succeeds.
- Invalid payment information is rejected.
- Concluded tenancies may receive eligible settlement payments.
- Recording a payment does not claim actual payment processing.

### BR-FIN-027 - Rental Payment Information Validity

**Rule Statement**

Every recorded rental payment must contain sufficient valid information to identify its financial purpose and recorded receipt.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment
- **Requirement References:** FR-FIN-003, DR-VAL-001
- **User Story References:** US-FIN-003
- **Related Business Rules:** BR-FIN-008, BR-FIN-009

**Rationale**

Maintain interpretable and attributable payment information.

**Conditions**

Required payment information includes:

- Associated tenancy.
- Payment amount.
- Currency.
- Receipt date.
- Payment method classification.
- Recording timestamp.
- Responsible actor or system process.

Optional information may include:

- Payer identity.
- External transaction reference.
- Supporting notes.
- Supporting evidence.

The proposed MVP does not permit ordinary payments with future receipt dates.

**Verification Criteria**

- Complete valid payment information is accepted.
- Missing mandatory information is rejected.
- Invalid monetary values are rejected.
- Future ordinary receipt dates are rejected.

### BR-FIN-028 - Rental Payment Duplicate Prevention

**Rule Statement**

The same identifiable external payment event must not be recorded more than once as an ordinary payment.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment
- **Requirement References:** FR-FIN-003, DR-INT-003
- **User Story References:** US-FIN-003
- **Related Business Rules:** BR-FIN-029, BR-FIN-082

**Rationale**

Prevent duplicate recognition of received money.

**Conditions**

Where a reliable external transaction identifier exists, duplicate detection must consider its applicable source and uniqueness scope.

Identical payment amounts and receipt dates do not independently establish that two payments are duplicates.

Potential duplicate records without reliable external identifiers may require authorised review.

**Verification Criteria**

- Duplicate reliable transaction references are prevented.
- Distinct legitimate payments with equal amounts remain supported.
- Concurrent duplicate recording preserves uniqueness.

### BR-FIN-029 - Rental Payment Recording Idempotency

**Rule Statement**

Repeated submission of the same payment recording operation must not create additional payment value.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Payment Recording Operation
- **Requirement References:** FR-FIN-003, NFR-REL-003
- **User Story References:** US-FIN-003
- **Related Business Rules:** BR-FIN-028, BR-FIN-055

**Rationale**

Prevent accidental duplicate payments caused by retries.

**Conditions**

Equivalent retries must return or reference the original successful result.

Reusing the same operation identity with different payment information must produce an identifiable conflict.

Distinct legitimate payment operations must remain independently identifiable.

**Verification Criteria**

- Equivalent retries do not create duplicate payments.
- Conflicting retries are rejected.
- Concurrent equivalent requests create no additional payment value.

### BR-FIN-030 - Posted Rental Payment Protection

**Rule Statement**

Posted rental payments must not be silently overwritten or destructively deleted.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Payment Reversal
- **Requirement References:** FR-FIN-007, FR-FIN-008
- **User Story References:** US-FIN-007, US-FIN-008
- **Related Business Rules:** BR-FIN-050, BR-FIN-053

**Rationale**

Preserve the original record of received or simulated money.

**Conditions**

Protected information includes:

- Original payment amount.
- Original currency.
- Original tenancy association.
- Original receipt information.
- Original recording metadata.

Incorrect monetary payments must be corrected through an authorised reversal and, where necessary, a replacement payment.

**Verification Criteria**

- Posted payment amounts cannot be silently modified.
- Posted payments cannot be ordinarily deleted.
- Reversal preserves the original payment record.

## 6. Payment Allocation

### BR-FIN-031 - Explicit Payment Allocation

**Rule Statement**

The application of payment value to a rental charge must be represented through an explicit financial allocation relationship.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Rent Charge, Payment Allocation
- **Requirement References:** FR-FIN-004, DR-INT-005
- **User Story References:** US-FIN-004
- **Related Business Rules:** BR-FIN-036, BR-FIN-037

**Rationale**

Maintain traceability between recorded receipts and settled financial obligations.

**Conditions**

Every allocation must identify:

- Associated payment.
- Associated rental charge.
- Allocated amount.
- Applicable effective date.
- Recording metadata.

Recording a payment must not independently imply that a particular charge has been settled.

**Verification Criteria**

- Every allocation references a valid payment and charge.
- Allocated amounts remain independently identifiable.
- Settlement can be traced to its contributing payments.

### BR-FIN-032 - Payment Allocation Eligibility

**Rule Statement**

A payment may be allocated only to an eligible rental charge within the same tenancy, agency and currency.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Rent Charge, Payment Allocation
- **Requirement References:** FR-FIN-004, DR-ISO-002
- **User Story References:** US-FIN-004
- **Related Business Rules:** BR-FIN-003, BR-FIN-034, BR-FIN-035

**Rationale**

Prevent payment value from being applied to unrelated financial obligations.

**Conditions**

Allocation requires:

- Valid posted payment.
- Valid posted rental charge.
- Matching tenancy.
- Matching agency.
- Matching currency.
- Available payment value.
- Outstanding charge value.
- Applicable allocation authority.

Fully reversed payments must not provide allocatable value.

Fully cancelled or settled charges must not receive additional allocations.

**Verification Criteria**

- Eligible payment allocations succeed.
- Cross-tenancy allocations are rejected.
- Cross-agency allocations are rejected.
- Ineligible financial records cannot participate in allocations.

### BR-FIN-033 - Payment Allocation Amount Validity

**Rule Statement**

Every ordinary payment allocation must possess a strictly positive monetary amount.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment Allocation
- **Requirement References:** FR-FIN-004, DR-VAL-003
- **User Story References:** US-FIN-004
- **Related Business Rules:** BR-FIN-008, BR-FIN-034

**Rationale**

Prevent invalid allocation values from distorting settlement calculations.

**Conditions**

Allocation amounts must use supported monetary precision.

Negative allocations must not substitute for explicit allocation reversals.

Zero-value allocations are prohibited.

**Verification Criteria**

- Positive eligible allocations are accepted.
- Zero and negative allocations are rejected.
- Allocation precision remains valid.

### BR-FIN-034 - Payment Allocation Capacity

**Rule Statement**

The total effective allocations associated with a payment must not exceed its effective available payment value.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Payment Allocation, Payment Reversal
- **Requirement References:** FR-FIN-004, DR-INT-005
- **User Story References:** US-FIN-004
- **Related Business Rules:** BR-FIN-040, BR-FIN-042

**Rationale**

Prevent the same payment value from being spent more than once.

**Conditions**

    Effective Payment Amount =
        Original Payment Amount
        - Effective Payment Reversals

    Effective Allocated Amount =
        Total Posted Allocations
        - Effective Allocation Reversals

    Available Payment Amount =
        Effective Payment Amount
        - Effective Allocated Amount

A proposed allocation must not exceed the available payment amount.

Available payment value must never become negative.

**Verification Criteria**

- Allocations within available payment capacity succeed.
- Allocations exceeding available capacity are rejected.
- Reversed allocations restore applicable payment capacity.
- Concurrent allocations preserve payment capacity.

### BR-FIN-035 - Rental Charge Allocation Capacity

**Rule Statement**

The total effective payment allocations associated with a rental charge must not exceed its effective charge amount.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Payment Allocation, Financial Adjustment
- **Requirement References:** FR-FIN-004, FR-FIN-005, DR-INT-005
- **User Story References:** US-FIN-004, US-FIN-005
- **Related Business Rules:** BR-FIN-044, BR-FIN-051

**Rationale**

Prevent rental charges from becoming over-settled.

**Conditions**

    Available Charge Capacity =
        Effective Charge Amount
        - Effective Allocated Amount

A proposed allocation must not exceed available charge capacity.

Excess payment value must remain unallocated rather than creating a negative charge balance.

**Verification Criteria**

- Allocations within charge capacity succeed.
- Over-allocation is rejected.
- Fully settled charges cannot receive additional allocations.
- Concurrent allocations preserve charge capacity.

### BR-FIN-036 - Multiple Charge Allocation

**Rule Statement**

A single payment may be allocated across multiple eligible rental charges.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Rent Charge, Payment Allocation
- **Requirement References:** FR-FIN-004
- **User Story References:** US-FIN-004
- **Related Business Rules:** BR-FIN-031, BR-FIN-034

**Rationale**

Support payments covering multiple rental billing periods.

**Conditions**

Each allocation must remain independently identifiable.

All target charges must satisfy allocation eligibility.

The combined effective allocated amount must remain within payment capacity.

**Verification Criteria**

- One payment may settle multiple eligible charges.
- Combined allocations cannot exceed payment value.
- Invalid target charges prevent the applicable allocation operation.

### BR-FIN-037 - Multiple Payment Allocation

**Rule Statement**

A single rental charge may receive allocations from multiple eligible payments.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Payment, Payment Allocation
- **Requirement References:** FR-FIN-004
- **User Story References:** US-FIN-004
- **Related Business Rules:** BR-FIN-031, BR-FIN-035

**Rationale**

Support instalments and partial rental settlement.

**Conditions**

Each contributing payment must remain independently identifiable.

Combined allocations must not exceed effective charge capacity.

**Verification Criteria**

- Multiple payments may contribute to one charge.
- Each contributing allocation remains traceable.
- Combined allocations preserve charge capacity.

### BR-FIN-038 - Payment Allocation Ordering

**Rule Statement**

Where automatic payment allocation is supported, allocation must follow an explicit and deterministic ordering policy.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Payment, Rent Charge, Payment Allocation
- **Requirement References:** FR-FIN-004
- **User Story References:** US-FIN-004
- **Related Business Rules:** BR-FIN-032, BR-FIN-041

**Rationale**

Ensure equivalent automatic allocation operations produce predictable outcomes.

**Conditions**

The proposed automatic allocation order is:

1. Earliest due date.
2. Earliest billing period commencement.
3. Stable charge identifier.

Only eligible outstanding charges may participate.

Manual allocation may explicitly select eligible charges.

Automatic allocation must not override recorded contractual payment directions or applicable regulatory restrictions.

**Verification Criteria**

- Equivalent inputs produce equivalent allocation ordering.
- Settled and cancelled charges are excluded.
- Remaining payment value is preserved.
- Allocation ordering remains explainable.

### BR-FIN-039 - Partial Payment Treatment

**Rule Statement**

A payment smaller than an eligible rental charge may partially settle that charge without changing its original contractual amount.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Payment Allocation
- **Requirement References:** FR-FIN-004, FR-FIN-006
- **User Story References:** US-FIN-004, US-FIN-006
- **Related Business Rules:** BR-FIN-044, BR-FIN-046

**Rationale**

Support incomplete rental settlement while preserving the original obligation.

**Example**

    Original Charge: AUD 550.00
    Allocated Payment: AUD 400.00

    Outstanding Amount: AUD 150.00
    Settlement Status: Partially Paid

**Verification Criteria**

- Partial allocations reduce outstanding balances.
- Original charge amounts remain unchanged.
- Partially settled charges remain eligible for further settlement.

### BR-FIN-040 - Unallocated Payment Treatment

**Rule Statement**

Effective payment value not allocated to rental charges must remain identifiable as unallocated payment value.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Payment Allocation
- **Requirement References:** FR-FIN-004, FR-FIN-005
- **User Story References:** US-FIN-004, US-FIN-005
- **Related Business Rules:** BR-FIN-034, BR-FIN-041

**Rationale**

Prevent recorded payment value from being lost or incorrectly represented as settled rent.

**Conditions**

    Unallocated Payment Amount =
        Effective Payment Amount
        - Effective Allocated Amount

Unallocated payment value must remain non-negative.

Unallocated value must not independently settle a rental charge.

**Verification Criteria**

- Unallocated payment value remains accurately calculable.
- Allocation reduces unallocated value.
- Allocation reversal restores applicable unallocated value.
- Unallocated payment value is not silently discarded.

### BR-FIN-041 - Excess Payment Treatment

**Rule Statement**

Payment value exceeding the available eligible charge capacity must remain unallocated unless handled through an explicitly approved financial operation.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Rent Charge
- **Requirement References:** FR-FIN-004, FR-FIN-005
- **User Story References:** US-FIN-004, US-FIN-005
- **Related Business Rules:** BR-FIN-035, BR-FIN-040

**Rationale**

Prevent overpayments from producing invalid negative charge balances.

**Example**

    Recorded Payment: AUD 700.00
    Eligible Outstanding Charge: AUD 550.00

    Allocated Amount: AUD 550.00
    Unallocated Payment Amount: AUD 150.00
    Outstanding Charge Amount: AUD 0.00

**Conditions**

Remaining payment value may be allocated to future eligible charges through an authorised operation.

Excess payment value must not independently trigger a refund or transfer of funds.

**Verification Criteria**

- Excess payment value remains identifiable.
- Charge balances remain non-negative.
- Future allocation of available value remains supported.

### BR-FIN-042 - Concurrent Payment Allocation Integrity

**Rule Statement**

Concurrent payment allocation operations must not collectively exceed payment capacity or rental charge capacity.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Rent Charge, Payment Allocation
- **Requirement References:** FR-FIN-004, NFR-REL-002
- **User Story References:** US-FIN-004
- **Related Business Rules:** BR-FIN-034, BR-FIN-035

**Rationale**

Prevent financial over-allocation caused by concurrent requests.

**Conditions**

Concurrency protection must apply to:

- Multiple allocations from one payment.
- Multiple payments allocated to one charge.
- Concurrent allocation and allocation reversal.
- Concurrent allocation and payment reversal.
- Concurrent allocation and charge adjustment.

Validation against an earlier financial state must not independently authorise an invalid combined outcome.

**Verification Criteria**

- Concurrent allocations preserve payment capacity.
- Concurrent allocations preserve charge capacity.
- Concurrent reversals preserve financial consistency.
- Failed conflicting operations do not establish partial changes.

### BR-FIN-043 - Allocation Transaction Atomicity

**Rule Statement**

A coordinated payment allocation operation must either establish all intended valid financial changes or establish none of them.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Rent Charge, Payment Allocation
- **Requirement References:** FR-FIN-004, NFR-REL-001
- **User Story References:** US-FIN-004
- **Related Business Rules:** BR-FIN-042, BR-FIN-056

**Rationale**

Prevent partially completed allocation operations from creating misleading financial outcomes.

**Conditions**

Where one operation requests multiple allocations:

- Every requested allocation must be validated.
- Combined payment capacity must remain valid.
- Every affected charge capacity must remain valid.
- Required financial history must remain consistent.

An explicitly requested atomic allocation operation must not silently succeed only in part.

**Verification Criteria**

- Valid coordinated allocations complete consistently.
- Invalid coordinated allocations establish no partial changes.
- Failed operations preserve previously committed financial information.

## 7. Outstanding Balances and Payment Status

### BR-FIN-044 - Rental Charge Outstanding Balance

**Rule Statement**

The outstanding balance of a rental charge must be derived from its effective charge amount and effective payment allocations.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Payment Allocation, Financial Adjustment
- **Requirement References:** FR-FIN-005
- **User Story References:** US-FIN-005
- **Related Business Rules:** BR-FIN-035, BR-FIN-051

**Rationale**

Maintain an authoritative and reproducible measure of unpaid rental obligations.

**Conditions**

    Effective Charge Amount =
        Original Charge Amount
        + Effective Debit Adjustments
        - Effective Credit Adjustments

    Effective Allocated Amount =
        Total Posted Allocations
        - Effective Allocation Reversals

    Outstanding Charge Amount =
        Effective Charge Amount
        - Effective Allocated Amount

The outstanding charge amount must never be negative.

Outstanding balances must not be independently editable financial values.

**Verification Criteria**

- Outstanding balances reconcile with source transactions.
- Partial allocations reduce outstanding balances.
- Allocation reversals restore outstanding balances.
- Financial adjustments affect balances consistently.

### BR-FIN-045 - Tenancy Outstanding Rental Balance

**Rule Statement**

The outstanding rental balance of a tenancy must equal the sum of its applicable outstanding rental charge amounts.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rent Charge
- **Requirement References:** FR-FIN-005
- **User Story References:** US-FIN-005
- **Related Business Rules:** BR-FIN-040, BR-FIN-044

**Rationale**

Provide a consistent measure of unpaid contractual rental charges.

**Conditions**

    Tenancy Outstanding Balance =
        Sum of Outstanding Charge Amounts

Unallocated payment value must remain separately identifiable.

The proposed financial presentation distinguishes:

- Outstanding rental charges.
- Unallocated payment value.
- Net rental position.

    Net Rental Position =
        Outstanding Rental Balance
        - Unallocated Payment Value

A negative net rental position represents excess available payment value rather than a negative outstanding charge balance.

**Verification Criteria**

- Tenancy balances reconcile with constituent charges.
- Unallocated payment value remains separately identifiable.
- Concluded tenancies retain outstanding balances.

### BR-FIN-046 - Rental Charge Settlement Status

**Rule Statement**

Rental charge settlement status must be derived from effective financial amounts rather than independently assigned.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Payment Allocation
- **Requirement References:** FR-FIN-006
- **User Story References:** US-FIN-006
- **Related Business Rules:** BR-FIN-044, BR-FIN-047

**Rationale**

Prevent contradictory financial status and balance information.

**Conditions**

The proposed settlement classifications are:

- Unpaid.
- Partially Paid.
- Paid.
- Cancelled or Fully Credited.

For a positive effective charge amount:

- Unpaid applies when effective allocations equal zero.
- Partially Paid applies when effective allocations are greater than zero but less than the effective charge amount.
- Paid applies when effective allocations equal the effective charge amount.

A fully credited charge must remain distinguishable from a charge settled through payment.

**Verification Criteria**

- Settlement status matches effective financial amounts.
- Reversals may change a previously paid charge to unpaid or partially paid.
- Fully credited charges are not misleadingly classified as paid.

### BR-FIN-047 - Overdue Rental Charge Determination

**Rule Statement**

A rental charge is overdue when its applicable due date has passed and an outstanding charge amount remains.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge
- **Requirement References:** FR-FIN-005, FR-FIN-006
- **User Story References:** US-FIN-005, US-FIN-006
- **Related Business Rules:** BR-FIN-016, BR-FIN-046

**Rationale**

Identify outstanding rental obligations requiring operational attention.

**Conditions**

The proposed date-only convention is:

    Overdue =
        Evaluation Date > Due Date
        AND Outstanding Charge Amount > 0

A charge due on the current business date is not yet overdue.

A partially paid charge may be overdue.

A fully settled or fully credited charge must not be classified as currently overdue.

An overdue classification does not independently authorise late fees, eviction or other legal action.

**Verification Criteria**

- Outstanding charges become overdue after their due date.
- Charges due today are not prematurely overdue.
- Settlement removes the current overdue classification.
- Reversal may restore overdue status.

### BR-FIN-048 - Financial Status Independence

**Rule Statement**

Financial settlement status, overdue status, tenancy lifecycle and payment reversal status must remain independently determinable.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rent Charge, Payment
- **Requirement References:** FR-FIN-006, FR-TEN-008
- **User Story References:** US-FIN-006
- **Related Business Rules:** BR-TEN-032, BR-FIN-046, BR-FIN-047

**Rationale**

Prevent unrelated operational concepts from being combined into an ambiguous financial status.

**Conditions**

A rental charge may simultaneously be partially paid and overdue.

A concluded tenancy may possess outstanding charges.

A payment may be fully allocated while remaining eligible for an authorised reversal.

Payment delinquency must not independently terminate a tenancy.

**Verification Criteria**

- Settlement and overdue status remain independently determinable.
- Tenancy conclusion does not erase financial status.
- Financial status does not independently change tenancy lifecycle.

## 8. Financial Adjustments and Reversals

### BR-FIN-049 - Financial Adjustment Authority

**Rule Statement**

Financial adjustments and reversals may be established only through explicitly authorised financial correction operations.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Financial Adjustment, Payment Reversal
- **Requirement References:** FR-FIN-007, FR-IAM-007
- **User Story References:** US-FIN-007
- **Related Business Rules:** BR-FIN-004, BR-FIN-050

**Rationale**

Protect financial information from unauthorised correction or manipulation.

**Conditions**

Adjustment authority must remain distinguishable from ordinary payment recording authority.

Every adjustment must possess an identifiable reason.

High-value or sensitive adjustments may require additional approval under a future financial policy.

**Verification Criteria**

- Authorised adjustments succeed.
- Unauthorised adjustments are rejected.
- Adjustment reasons remain identifiable.

### BR-FIN-050 - Explicit Financial Adjustment Records

**Rule Statement**

Corrections affecting posted financial amounts must be represented through explicit and attributable financial adjustment records.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Financial Adjustment, Rent Charge, Payment
- **Requirement References:** FR-FIN-007, FR-FIN-008, DR-AUD-003
- **User Story References:** US-FIN-007, US-FIN-008
- **Related Business Rules:** BR-FIN-023, BR-FIN-030

**Rationale**

Preserve original financial transactions and their subsequent corrections.

**Conditions**

Adjustment information must identify:

- Original financial record.
- Adjustment classification.
- Adjustment amount.
- Financial direction.
- Adjustment reason.
- Effective date.
- Recording timestamp.
- Responsible actor.

An adjustment must not silently replace the original transaction.

**Verification Criteria**

- Every adjustment references an identifiable original record.
- Original financial amounts remain preserved.
- Financial correction history remains reproducible.

### BR-FIN-051 - Rental Charge Adjustment Integrity

**Rule Statement**

Rental charge adjustments must preserve valid effective charge amounts and payment allocation relationships.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Charge Adjustment, Payment Allocation
- **Requirement References:** FR-FIN-007, DR-INT-005
- **User Story References:** US-FIN-007
- **Related Business Rules:** BR-FIN-035, BR-FIN-044

**Rationale**

Prevent charge corrections from creating negative obligations or over-settled charges.

**Conditions**

Debit adjustments increase effective charge amounts.

Credit adjustments decrease effective charge amounts.

The effective charge amount must not become negative.

Where a credit adjustment reduces charge capacity below existing effective allocations, sufficient allocation value must be reversed within the same coordinated operation.

The proposed MVP must not silently choose which existing allocations to reverse without an explicit approved policy.

**Verification Criteria**

- Valid debit and credit adjustments are supported.
- Excessive credit adjustments are rejected.
- Charge reductions preserve allocation capacity.
- Coordinated corrections remain atomic.

### BR-FIN-052 - Payment Allocation Reversal

**Rule Statement**

A previously posted payment allocation may be reversed only through an explicit allocation reversal referencing the original allocation.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment Allocation, Allocation Reversal
- **Requirement References:** FR-FIN-007
- **User Story References:** US-FIN-007
- **Related Business Rules:** BR-FIN-034, BR-FIN-054

**Rationale**

Permit correction of incorrectly applied payment value without destroying financial history.

**Conditions**

An allocation reversal must:

- Reference the original allocation.
- Identify a valid reversal amount.
- Preserve the original allocation.
- Reduce effective allocated value.
- Restore applicable payment availability.
- Increase the affected outstanding charge amount.

Partial allocation reversals may be supported.

Reversing an allocation does not independently reverse the underlying payment.

**Verification Criteria**

- Allocation reversals restore applicable payment capacity.
- Affected charge balances increase consistently.
- Original allocations remain historically identifiable.
- Excessive reversals are rejected.

### BR-FIN-053 - Rental Payment Reversal

**Rule Statement**

A posted rental payment may be reversed only through an explicit payment reversal operation preserving financial consistency.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Payment Reversal, Payment Allocation
- **Requirement References:** FR-FIN-007
- **User Story References:** US-FIN-007
- **Related Business Rules:** BR-FIN-052, BR-FIN-054, BR-FIN-056

**Rationale**

Correct invalid, dishonoured or incorrectly recorded payment information.

**Conditions**

Payment reversal must reduce the effective payment amount.

Existing effective allocations must not exceed the resulting effective payment amount.

Where necessary, associated allocations must be reversed within the same coordinated operation.

A full payment reversal requires all remaining effective allocations to be reversed.

A payment reversal represents a financial record correction and does not independently execute an external refund.

**Verification Criteria**

- Valid payment reversals reduce effective payment value.
- Existing allocations remain consistent.
- Full reversal leaves no effective allocation value.
- Original payment information remains preserved.

### BR-FIN-054 - Financial Reversal Capacity

**Rule Statement**

The cumulative effective reversals of a financial transaction must not exceed its original reversible amount.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Payment, Payment Allocation, Financial Reversal
- **Requirement References:** FR-FIN-007, DR-INT-005
- **User Story References:** US-FIN-007
- **Related Business Rules:** BR-FIN-052, BR-FIN-053

**Rationale**

Prevent repeated corrections from creating invalid financial amounts.

**Conditions**

    Remaining Reversible Amount =
        Original Transaction Amount
        - Total Effective Reversal Amount

A proposed reversal must be positive and must not exceed the remaining reversible amount.

Concurrent reversal operations must preserve reversal capacity.

**Verification Criteria**

- Valid partial reversals are accepted.
- Full reversal consumes remaining reversal capacity.
- Excessive reversals are rejected.
- Concurrent reversals cannot exceed the original amount.

### BR-FIN-055 - Financial Reversal Idempotency

**Rule Statement**

Repeated execution of the same financial reversal operation must not reverse additional financial value.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Financial Reversal
- **Requirement References:** FR-FIN-007, NFR-REL-003
- **User Story References:** US-FIN-007
- **Related Business Rules:** BR-FIN-029, BR-FIN-054

**Rationale**

Prevent duplicate corrections caused by repeated requests.

**Conditions**

Equivalent retries must reference the original reversal outcome.

Conflicting reuse of an operation identity must be rejected.

Idempotency must remain distinct from reversal capacity validation.

**Verification Criteria**

- Equivalent retries do not create additional reversals.
- Conflicting operation reuse is rejected.
- Concurrent equivalent requests preserve financial value.

### BR-FIN-056 - Financial Adjustment Atomicity

**Rule Statement**

Coordinated financial adjustments and reversals must preserve all affected financial invariants as one consistent business operation.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Payment, Payment Allocation, Financial Adjustment
- **Requirement References:** FR-FIN-007, NFR-REL-001, NFR-REL-002
- **User Story References:** US-FIN-007
- **Related Business Rules:** BR-FIN-043, BR-FIN-051, BR-FIN-053

**Rationale**

Prevent incomplete corrections from leaving contradictory financial records.

**Conditions**

Coordinated operations must preserve:

- Effective charge amounts.
- Effective payment amounts.
- Payment allocation capacity.
- Charge allocation capacity.
- Reversal capacity.
- Required financial history.
- Required audit information.

Failure of any mandatory component must prevent partial commitment.

**Verification Criteria**

- Coordinated corrections complete consistently.
- Failed corrections preserve previous valid balances.
- Concurrent corrections preserve financial invariants.

### BR-FIN-057 - Financial Balance Recalculation

**Rule Statement**

Successful financial transactions and corrections must produce balances and settlement classifications consistent with authoritative financial records.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Payment, Tenancy
- **Requirement References:** FR-FIN-005, FR-FIN-006, FR-FIN-007
- **User Story References:** US-FIN-005, US-FIN-006, US-FIN-007
- **Related Business Rules:** BR-FIN-044, BR-FIN-046

**Rationale**

Prevent stale or contradictory financial representations.

**Conditions**

Balance determination must reflect committed:

- Rental charges.
- Charge adjustments.
- Payments.
- Payment reversals.
- Payment allocations.
- Allocation reversals.

Any persisted balance or status representation must remain reconcilable with authoritative financial records.

**Verification Criteria**

- Balances reflect successful financial operations.
- Failed operations do not change authoritative balances.
- Settlement status reflects effective financial amounts.

## 9. Financial History and Accountability

### BR-FIN-058 - Tenancy Conclusion Financial Continuity

**Rule Statement**

Tenancy conclusion must not independently erase outstanding rental obligations or recorded financial transactions.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rent Charge, Payment
- **Requirement References:** FR-FIN-005, FR-FIN-008, FR-TEN-007
- **User Story References:** US-FIN-005, US-FIN-008
- **Related Business Rules:** BR-TEN-045, BR-TEN-056

**Rationale**

Preserve financial accountability after contractual occupation concludes.

**Conditions**

Tenancy termination, expiration and cancellation must preserve applicable financial history.

Outstanding obligations may remain eligible for authorised settlement.

Future ordinary rental charge generation must respect the effective contractual ending boundary.

**Verification Criteria**

- Concluded tenancies retain historical charges.
- Outstanding balances remain available.
- Eligible post-conclusion settlement remains supported.

### BR-FIN-059 - Financial Transaction History

**Rule Statement**

Financial transaction history must preserve identifiable original transactions and subsequent financial corrections.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Financial Record
- **Requirement References:** FR-FIN-008, DR-RET-002
- **User Story References:** US-FIN-008
- **Related Business Rules:** BR-FIN-050, BR-FIN-060

**Rationale**

Maintain an interpretable history of financial activity.

**Conditions**

Financial history must include applicable:

- Original charges.
- Recorded payments.
- Payment allocations.
- Charge adjustments.
- Allocation reversals.
- Payment reversals.
- Effective dates.
- Recording timestamps.

Historical information must distinguish original and effective monetary amounts.

**Verification Criteria**

- Original transactions remain identifiable.
- Corrections remain associated with original transactions.
- Financial history remains retrievable by authorised actors.

### BR-FIN-060 - Financial Transaction Traceability

**Rule Statement**

Every financial outcome must remain traceable to the authoritative transactions and contractual information contributing to that outcome.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rent Charge, Payment, Payment Allocation, Financial Adjustment
- **Requirement References:** FR-FIN-008, DR-AUD-003
- **User Story References:** US-FIN-008
- **Related Business Rules:** BR-FIN-010, BR-FIN-031, BR-FIN-059

**Rationale**

Support financial reconciliation and investigation.

**Conditions**

Traceability must permit identification of:

- Contractual origin of rental charges.
- Payments contributing to charge settlement.
- Charges receiving payment value.
- Adjustments affecting original amounts.
- Reversals affecting effective transaction value.

**Verification Criteria**

- Charge amounts can be traced to contractual information.
- Settlement can be traced to contributing payments.
- Adjusted balances can be traced to original transactions and corrections.

### BR-FIN-061 - Financial Resource Access

**Rule Statement**

Financial information must be accessible only through applicable organisational, resource and information-level authorisation.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Financial Record, User
- **Requirement References:** FR-IAM-009, FR-FIN-002, FR-FIN-008
- **User Story References:** US-FIN-002, US-FIN-008
- **Related Business Rules:** BR-FIN-004, BR-TEN-057, BR-TEN-058

**Rationale**

Protect confidential financial and stakeholder information.

**Conditions**

Agency staff access must remain permission-scoped.

Tenant access must remain limited to authorised tenancy financial information.

Property owner access must remain limited to authorised associated property financial information.

Contractors must not receive unrestricted rental financial access.

Historical financial access must follow the approved historical resource access policy.

Aggregated financial information must not expose unauthorised underlying records.

**Verification Criteria**

- Cross-agency financial access is prevented.
- External stakeholders receive only authorised information.
- Historical access remains appropriately restricted.
- Financial aggregation does not bypass authorisation.

### BR-FIN-062 - Financial Activity Accountability

**Rule Statement**

Designated financial operations must produce protected audit information sufficient to identify the responsible actor, affected resource, operation and outcome.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Financial Record, User, Audit Record
- **Requirement References:** NFR-SEC-008, DR-AUD-002, FR-ADM-005
- **User Story References:** US-FIN-001, US-FIN-003, US-FIN-004, US-FIN-007
- **Related Business Rules:** BR-FIN-059, BR-FIN-060

**Rationale**

Support financial accountability and investigation.

**Conditions**

Designated auditable operations include:

- Rental charge generation.
- Rental payment recording.
- Payment allocation.
- Charge adjustment.
- Allocation reversal.
- Payment reversal.
- Significant financial metadata correction.

Required audit information must remain consistent with committed financial outcomes.

Sensitive credentials and unnecessary personal information must not be included.

**Verification Criteria**

- Designated operations produce required audit information.
- Financial changes remain attributable.
- Audit information remains protected against unauthorised modification.

### BR-FIN-063 - Financial Record Disposal Eligibility

**Rule Statement**

Financial records may be permanently disposed of only through explicitly authorised operations satisfying applicable retention and integrity requirements.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Financial Record
- **Requirement References:** DR-RET-003, DR-ARC-003, DR-ARC-004
- **User Story References:** US-FIN-008
- **Related Business Rules:** BR-FIN-059, BR-FIN-060

**Rationale**

Prevent destructive deletion from compromising financial accountability.

**Conditions**

Disposal eligibility must consider:

- Outstanding obligations.
- Dependent financial relationships.
- Required transaction history.
- Audit requirements.
- Applicable retention obligations.
- Privacy requirements.

The proposed MVP excludes general self-service deletion of posted financial transactions.

**Verification Criteria**

- Ordinary financial operations cannot destroy required history.
- Dependent financial records remain protected.
- Approved disposal preserves applicable integrity requirements.

## 10. Financial Summaries

### BR-FIN-064 - Financial Summary Scope

**Rule Statement**

Financial summaries must identify the authorised organisational, resource and temporal scope of their calculations.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Agency, Property, Tenancy, Financial Summary
- **Requirement References:** FR-FIN-012, FR-IAM-009
- **User Story References:** US-FIN-012
- **Related Business Rules:** BR-FIN-061, BR-FIN-065

**Rationale**

Prevent ambiguous or unauthorised financial aggregation.

**Conditions**

Where financial summary functionality is implemented, summaries must identify:

- Applicable agency.
- Applicable property or tenancy scope.
- Reporting period or evaluation date.
- Included financial classifications.
- Applicable currency.
- Relevant authorisation restrictions.

**Verification Criteria**

- Summary scope remains identifiable.
- Unauthorised financial records are excluded.
- Period boundaries remain consistent.

### BR-FIN-065 - Financial Summary Calculation

**Rule Statement**

Financial summaries must derive their monetary values from authoritative financial transactions using explicitly defined calculation policies.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Financial Summary, Rent Charge, Payment
- **Requirement References:** FR-FIN-012
- **User Story References:** US-FIN-012
- **Related Business Rules:** BR-FIN-044, BR-FIN-045

**Rationale**

Provide interpretable operational financial information.

**Conditions**

The proposed MVP summary metrics include:

- Original rental charges.
- Effective rental charges.
- Recorded payments.
- Effective payment receipts.
- Effective allocated payment value.
- Outstanding rental balance.
- Overdue rental balance.
- Unallocated payment value.

Period-based transaction totals must remain distinguishable from balances measured at an evaluation date.

Payment receipts must not be counted again as additional income merely because they have been allocated.

**Verification Criteria**

- Summary values reconcile with authoritative records.
- Financial adjustments and reversals are reflected correctly.
- Payment allocation does not duplicate receipt totals.

### BR-FIN-066 - Financial Summary Reconciliation

**Rule Statement**

Financial summary values must reconcile with their constituent financial records.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Financial Summary
- **Requirement References:** FR-FIN-012, DR-INT-005
- **User Story References:** US-FIN-012
- **Related Business Rules:** BR-FIN-060, BR-FIN-065

**Rationale**

Prevent misleading financial totals.

**Conditions**

For equivalent scope and evaluation boundaries:

    Effective Charges =
        Effective Allocations
        + Outstanding Charges

    Effective Payments =
        Effective Allocations
        + Unallocated Payments

These identities apply where all relevant charges, payments and allocation relationships are included consistently.

Unavailable information must remain distinguishable from zero-value financial information.

**Verification Criteria**

- Summary totals reconcile with constituent records.
- Duplicate relationship traversal does not inflate totals.
- Unavailable information is not misleadingly represented as zero.

## 11. Property Income Management

### BR-FIN-067 - Property Income Association

**Rule Statement**

Every property income record must reference an identifiable property and applicable income source.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Property, Property Income
- **Requirement References:** FR-FIN-009
- **User Story References:** US-FIN-009
- **Related Business Rules:** BR-FIN-002, BR-FIN-068

**Rationale**

Maintain attributable property-level income information.

**Conditions**

Income records must identify their property, agency, amount, currency, classification and applicable recognition date.

Rental-related income must retain an identifiable relationship with its originating financial information.

**Verification Criteria**

- Income records reference valid properties.
- Cross-agency income relationships are rejected.
- Income sources remain identifiable.

### BR-FIN-068 - Property Income Recognition

**Rule Statement**

Property income must be recognised according to an explicitly approved income recognition policy.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Property Income, Payment
- **Requirement References:** FR-FIN-009
- **User Story References:** US-FIN-009
- **Related Business Rules:** BR-FIN-069

**Rationale**

Prevent inconsistent interpretation of received money and incurred rental obligations.

**Conditions**

The proposed operational reporting policy uses a receipt-based approach for rental income.

Only eligible received rental payment value may contribute to receipt-based rental income.

Unpaid rental charges must not be classified as received income.

The treatment of unallocated payments, refundable amounts and non-rental receipts requires approval.

This policy does not establish statutory accounting or taxation treatment.

**Verification Criteria**

- Income follows the approved recognition policy.
- Unpaid charges are not incorrectly recognised as received income.
- Income adjustments remain consistent with originating transactions.

### BR-FIN-069 - Duplicate Income Recognition Prevention

**Rule Statement**

The same underlying financial receipt must not be recognised more than once within the same property income classification.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Payment, Property Income
- **Requirement References:** FR-FIN-009, DR-INT-005
- **User Story References:** US-FIN-009
- **Related Business Rules:** BR-FIN-068

**Rationale**

Prevent inflated property income.

**Conditions**

Recording a payment and allocating that payment must not independently create duplicate income.

Manually recorded income must not duplicate automatically recognised income.

Corrections must remain attributable.

**Verification Criteria**

- Equivalent financial receipts are recognised only once.
- Payment allocation does not duplicate income.
- Concurrent income recognition preserves uniqueness.

## 12. Property Expense Management

### BR-FIN-070 - Property Expense Association

**Rule Statement**

Every property expense must reference an identifiable property and applicable expense source.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Property, Property Expense
- **Requirement References:** FR-FIN-010
- **User Story References:** US-FIN-010
- **Related Business Rules:** BR-FIN-002, BR-FIN-071

**Rationale**

Maintain attributable property operating costs.

**Conditions**

Expenses may reference eligible maintenance requests, work orders or contractor invoices.

The proposed initial model associates each expense with one property.

Shared expense allocation across multiple properties requires a separate policy.

**Verification Criteria**

- Expenses reference valid properties.
- Related operational records preserve organisational consistency.
- Unrelated maintenance associations are rejected.

### BR-FIN-071 - Property Expense Information Validity

**Rule Statement**

Every property expense must contain sufficient valid information to establish its monetary amount, purpose and financial context.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Property Expense
- **Requirement References:** FR-FIN-010, DR-VAL-001
- **User Story References:** US-FIN-010
- **Related Business Rules:** BR-FIN-070, BR-FIN-072

**Rationale**

Prevent incomplete or ambiguous expense information.

**Conditions**

Expense information must identify:

- Associated property.
- Expense classification.
- Expense amount.
- Currency.
- Applicable expense date.
- Description or purpose.
- Recording metadata.

Supporting invoice or receipt information may be associated where available.

**Verification Criteria**

- Complete valid expenses are accepted.
- Invalid monetary amounts are rejected.
- Required expense classifications remain identifiable.

### BR-FIN-072 - Property Expense Recognition

**Rule Statement**

Property expenses must be recognised according to an explicitly approved expense recognition policy.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Property Expense, Contractor Invoice
- **Requirement References:** FR-FIN-010
- **User Story References:** US-FIN-010
- **Related Business Rules:** BR-FIN-079, BR-FIN-080

**Rationale**

Prevent inconsistent interpretation of incurred and settled property costs.

**Conditions**

Incurred expense amounts must remain distinguishable from settled expense amounts.

A contractor invoice and its associated expense must not independently duplicate the same cost.

The recognition basis used for property performance calculations must remain identifiable.

**Verification Criteria**

- Expense recognition follows the approved policy.
- Incurred and settled expenses remain distinguishable.
- Invoice-related expenses are not duplicated.

### BR-FIN-073 - Property Income and Expense Adjustments

**Rule Statement**

Corrections to posted property income and expense information must preserve original financial records and attributable correction history.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Property Income, Property Expense, Financial Adjustment
- **Requirement References:** FR-FIN-009, FR-FIN-010, FR-FIN-007
- **User Story References:** US-FIN-009, US-FIN-010
- **Related Business Rules:** BR-FIN-050, BR-FIN-056

**Rationale**

Maintain consistent financial history across property-level financial operations.

**Verification Criteria**

- Original posted income and expenses remain identifiable.
- Corrections remain attributable.
- Financial summaries reflect effective adjusted amounts.

## 13. Contractor Invoice Management

### BR-FIN-074 - Contractor Invoice Association

**Rule Statement**

Every contractor invoice must reference an identifiable contractor, agency and applicable property-related financial context.

**Attributes**

- **Category:** Structural
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Contractor, Contractor Invoice, Property, Work Order
- **Requirement References:** FR-FIN-011
- **User Story References:** US-FIN-011
- **Related Business Rules:** BR-FIN-070, BR-FIN-075

**Rationale**

Maintain traceability between contractor services and financial obligations.

**Conditions**

The proposed initial invoice model supports one contractor and one property per invoice.

Invoices may reference eligible work orders.

Multi-property invoices require a separate allocation policy.

**Verification Criteria**

- Invoices reference valid contractor relationships.
- Associated work orders preserve organisational consistency.
- Invalid cross-agency associations are rejected.

### BR-FIN-075 - Contractor Invoice Information Validity

**Rule Statement**

Contractor invoices must contain sufficient valid information to establish their origin, monetary value and settlement obligations.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Contractor Invoice
- **Requirement References:** FR-FIN-011
- **User Story References:** US-FIN-011
- **Related Business Rules:** BR-FIN-074, BR-FIN-076

**Rationale**

Prevent incomplete or ambiguous invoice records.

**Conditions**

Invoice information must identify:

- Contractor.
- Invoice reference.
- Issue date.
- Applicable due date.
- Associated property.
- Invoice amount.
- Currency.
- Description of supplied services.
- Applicable supporting documentation.

Tax calculation and statutory invoice validation require separate approved policies.

**Verification Criteria**

- Valid invoice information is accepted.
- Missing mandatory information is rejected.
- Invalid monetary amounts are rejected.

### BR-FIN-076 - Contractor Invoice Uniqueness

**Rule Statement**

The same identifiable contractor invoice must not be recorded more than once within its applicable organisational context.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Contractor Invoice
- **Requirement References:** FR-FIN-011, DR-INT-003
- **User Story References:** US-FIN-011
- **Related Business Rules:** BR-FIN-075, BR-FIN-079

**Rationale**

Prevent duplicate contractor obligations and property expenses.

**Conditions**

The proposed uniqueness scope considers:

- Agency.
- Contractor.
- External invoice reference.

Distinct contractors may use identical invoice references.

Invoice corrections must remain distinguishable from duplicate invoices.

**Verification Criteria**

- Duplicate contractor invoices are prevented.
- Identical references from distinct contractors remain supported.
- Concurrent recording preserves invoice uniqueness.

### BR-FIN-077 - Contractor Invoice Lifecycle

**Rule Statement**

Contractor invoices must follow explicitly supported approval and cancellation transitions.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Contractor Invoice
- **Requirement References:** FR-FIN-011
- **User Story References:** US-FIN-011
- **Related Business Rules:** BR-FIN-078, BR-FIN-080

**Rationale**

Prevent invalid contractor invoice processing.

**Conditions**

The proposed approval states are:

- Draft.
- Submitted.
- Approved.
- Rejected.
- Cancelled.

Settlement status must remain independently derived.

An approved invoice must not be silently modified to change its financial amount.

Cancellation of an invoice with recognised expenses or recorded settlements requires coordinated financial correction.

**Verification Criteria**

- Supported invoice transitions are accepted.
- Undefined transitions are rejected.
- Settlement remains independent of approval status.
- Approved invoice information remains protected.

### BR-FIN-078 - Contractor Invoice Approval Authority

**Rule Statement**

Contractor invoices may be approved or rejected only by actors possessing applicable invoice approval authority.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Contractor Invoice, User
- **Requirement References:** FR-FIN-011, FR-IAM-007
- **User Story References:** US-FIN-011
- **Related Business Rules:** BR-FIN-077

**Rationale**

Prevent unauthorised establishment of contractor financial obligations.

**Conditions**

Contractors must not independently approve their own invoices.

Approval must preserve applicable agency and property access boundaries.

Additional approval thresholds may be introduced through a separately approved policy.

**Verification Criteria**

- Authorised invoice approval succeeds.
- Unauthorised approval is rejected.
- Contractors cannot approve their own invoices.

### BR-FIN-079 - Contractor Invoice Expense Recognition

**Rule Statement**

An eligible contractor invoice must contribute to property expense information no more than once for the same underlying obligation.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Contractor Invoice, Property Expense
- **Requirement References:** FR-FIN-010, FR-FIN-011
- **User Story References:** US-FIN-010, US-FIN-011
- **Related Business Rules:** BR-FIN-072, BR-FIN-076

**Rationale**

Prevent duplicate recognition of contractor costs.

**Conditions**

Expense recognition must follow the approved invoice and expense recognition policy.

Repeated invoice processing must not establish duplicate expenses.

Invoice adjustments must remain consistent with associated expense information.

**Verification Criteria**

- Eligible invoices contribute to applicable expenses.
- Repeated processing does not duplicate expenses.
- Invoice corrections preserve expense consistency.

### BR-FIN-080 - Contractor Invoice Settlement Recording

**Rule Statement**

Contractor invoice settlement must represent an identifiable recorded financial event rather than an unrestricted status modification.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Contractor Invoice, Contractor Settlement
- **Requirement References:** FR-FIN-011
- **User Story References:** US-FIN-011
- **Related Business Rules:** BR-FIN-077, BR-FIN-079

**Rationale**

Maintain interpretable contractor payment information.

**Conditions**

Recorded settlement must identify its amount, date and applicable invoice.

Settlement amounts must not exceed the effective invoice amount.

Partial settlement may be supported.

Recording settlement must not independently execute an external contractor payment.

**Verification Criteria**

- Eligible settlements remain identifiable.
- Excessive settlement is prevented.
- Settlement status derives from recorded financial amounts.

## 14. External Payment Service Integration

The following rules are proposed for future external payment functionality.

Their implementation requires corresponding approved functional requirements and scope review.

### BR-FIN-081 - External Payment Verification

**Rule Statement**

External payment events must be independently verified before they establish authoritative recorded payment value.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** External Payment Event, Payment
- **Requirement References:** TR-EXT-003
- **User Story References:** Pending corresponding functional requirement and user story
- **Related Business Rules:** BR-FIN-026, BR-FIN-082

**Rationale**

Prevent fraudulent or unverified external payment information from settling rental obligations.

**Conditions**

External payment confirmation must originate from an authenticated and authoritative payment service event or verification operation.

Client-side success messages must not independently establish successful payment.

Pending and failed payment events must remain distinguishable from verified successful receipts.

**Verification Criteria**

- Verified eligible payment events may establish recorded payments.
- Unverified events cannot establish payment value.
- Failed and pending events do not settle rental charges.

### BR-FIN-082 - External Payment Event Idempotency

**Rule Statement**

Repeated delivery or processing of an external payment event must not create duplicate financial transactions.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** External Payment Event, Payment
- **Requirement References:** TR-EXT-003, NFR-REL-003
- **User Story References:** Pending corresponding functional requirement and user story
- **Related Business Rules:** BR-FIN-028, BR-FIN-029

**Rationale**

Protect financial integrity against repeated external event delivery.

**Conditions**

External event identity and underlying payment identity must remain independently identifiable.

Distinct events describing the same successful payment must not independently create additional payment value.

Out-of-order events must not incorrectly restore previously reversed financial value.

**Verification Criteria**

- Repeated events do not duplicate payments.
- Multiple events concerning one payment remain consistent.
- Out-of-order events preserve valid financial outcomes.

### BR-FIN-083 - External Payment Reconciliation

**Rule Statement**

Externally processed payment information must remain reconcilable with authoritative payment service records.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** External Payment, Payment, Financial Reversal
- **Requirement References:** TR-EXT-003
- **User Story References:** Pending corresponding functional requirement and user story
- **Related Business Rules:** BR-FIN-060, BR-FIN-081

**Rationale**

Identify discrepancies between external payment processing and internal financial records.

**Conditions**

Reconciliation must consider:

- External payment identity.
- Gross payment amount.
- Currency.
- Payment outcome.
- Refunds and disputes.
- Applicable processing fees.
- Internal financial relationships.

Discrepancies must remain identifiable for authorised investigation.

The proposed initial integration must use a payment service test environment until real-money processing has been separately approved.

**Verification Criteria**

- Internal payments can be matched to external payment records.
- Discrepancies remain identifiable.
- Refund and dispute events preserve financial history.

### BR-FIN-084 - External Payment Information Protection

**Rule Statement**

External payment integration must not expose or unnecessarily retain sensitive payment credentials.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** External Payment, Payment Service Configuration
- **Requirement References:** TR-EXT-003, NFR-SEC-009, NFR-PRV-001
- **User Story References:** Pending corresponding functional requirement and user story
- **Related Business Rules:** BR-FIN-061, BR-FIN-081

**Rationale**

Reduce exposure of sensitive payment information.

**Conditions**

EstateCore must not independently store raw card numbers or card security codes.

Payment service credentials must remain protected.

External payment event authenticity must be verified.

Stored external payment information must be limited to operationally necessary information.

**Verification Criteria**

- Sensitive payment credentials are not exposed.
- External events require applicable verification.
- Stored payment information remains appropriately restricted.

## 15. Conceptual Financial Relationship Model

### 15.1 Financial Relationships

| Source Entity      | Target Entity                     | Cardinality           |
|--------------------|-----------------------------------|-----------------------|
| Tenancy            | Rental Obligation                 | One-to-many over time |
| Tenancy            | Rent Charge                       | One-to-many           |
| Rental Obligation  | Rent Charge Calculation Component | One-to-many           |
| Rent Charge        | Rent Charge Calculation Component | One-to-many           |
| Tenancy            | Payment                           | One-to-many           |
| Payment            | Payment Allocation                | One-to-many           |
| Rent Charge        | Payment Allocation                | One-to-many           |
| Rent Charge        | Charge Adjustment                 | One-to-many           |
| Payment            | Payment Reversal                  | One-to-many           |
| Payment Allocation | Allocation Reversal               | One-to-many           |
| Property           | Property Income                   | One-to-many           |
| Property           | Property Expense                  | One-to-many           |
| Contractor         | Contractor Invoice                | One-to-many           |

The relationships establish conceptual business cardinalities rather than final database table definitions.

### 15.2 Conceptual Relationship Diagram

```mermaid
erDiagram
    TENANCY ||--o{ RENTAL_OBLIGATION : defines

    TENANCY ||--o{ RENT_CHARGE : incurs
    TENANCY ||--o{ PAYMENT : receives

    RENTAL_OBLIGATION ||--o{ CHARGE_COMPONENT : contributes_to
    RENT_CHARGE ||--|{ CHARGE_COMPONENT : contains

    PAYMENT ||--o{ PAYMENT_ALLOCATION : provides
    RENT_CHARGE ||--o{ PAYMENT_ALLOCATION : receives

    RENT_CHARGE ||--o{ CHARGE_ADJUSTMENT : corrected_by

    PAYMENT ||--o{ PAYMENT_REVERSAL : reversed_by

    PAYMENT_ALLOCATION ||--o{ ALLOCATION_REVERSAL : reversed_by
```

The final domain and database design shall determine whether financial adjustments use separate entity types or a shared transaction representation.

### 15.3 Financial Concept Separation

| Concept             | Responsibility                                                      |
|---------------------|---------------------------------------------------------------------|
| Rental Obligation   | Defines applicable contractual rental terms.                        |
| Rent Charge         | Represents an incurred rental obligation.                           |
| Charge Component    | Identifies a contributing contractual calculation segment.          |
| Payment             | Represents recorded receipt of money.                               |
| Payment Allocation  | Applies payment value to a rental charge.                           |
| Charge Adjustment   | Corrects the effective amount of a rental charge.                   |
| Payment Reversal    | Reduces effective recorded payment value.                           |
| Allocation Reversal | Reverses previously allocated payment value.                        |
| Outstanding Balance | Derived measure of unsettled rental charges.                        |
| Audit Record        | Records accountability information concerning financial operations. |

Financial transaction history and administrative audit history must remain distinguishable.

## 16. Financial Calculation Policy

### 16.1 Calculation Definitions

For a rental charge:

    C = Original Charge Amount

    D = Total Effective Debit Adjustments

    K = Total Effective Credit Adjustments

    A = Total Posted Allocations

    R = Total Effective Allocation Reversals

    Effective Charge = C + D - K

    Effective Allocations = A - R

    Outstanding Charge = C + D - K - A + R

For a recorded payment:

    P = Original Payment Amount

    V = Total Effective Payment Reversals

    A = Total Posted Allocations

    R = Total Effective Allocation Reversals

    Effective Payment = P - V

    Effective Allocations = A - R

    Unallocated Payment = P - V - A + R

### 16.2 Financial Invariants

The following invariants must remain satisfied after every committed financial operation.

    Effective Charge Amount >= 0

    Effective Payment Amount >= 0

    Effective Allocation Amount >= 0

    Outstanding Charge Amount >= 0

    Unallocated Payment Amount >= 0

    Effective Charge Allocations <= Effective Charge Amount

    Effective Payment Allocations <= Effective Payment Amount

    Cumulative Reversals <= Original Reversible Amount

Every effective allocation must preserve matching tenancy, agency and currency.

These invariants must remain satisfied under concurrent execution.

### 16.3 Monetary Rounding Examples

| Unrounded Amount | Proposed Rounded Amount |
|-----------------:|------------------------:|
|      AUD 100.001 |              AUD 100.00 |
|      AUD 100.004 |              AUD 100.00 |
|      AUD 100.005 |              AUD 100.01 |
|      AUD 100.009 |              AUD 100.01 |
|   AUD 235.714285 |              AUD 235.71 |

### 16.4 Financial Position Interpretation

| Financial Measure          | Interpretation                                               |
|----------------------------|--------------------------------------------------------------|
| Outstanding Rental Balance | Total unsettled effective rental charges.                    |
| Overdue Rental Balance     | Outstanding charges whose due dates have passed.             |
| Unallocated Payment Value  | Effective received payment value not yet applied to charges. |
| Net Rental Position        | Outstanding rental balance less unallocated payment value.   |

Net rental position must not replace the independent presentation of outstanding charges and available payment value.

## 17. Rental Charge Generation Policy

### 17.1 Charge Generation Eligibility Model

    Charge Generation Eligible =
        Tenancy Eligible
        AND Contractual Period Valid
        AND Rental Obligation Effective
        AND Billing Period Eligible
        AND Generation Timing Eligible
        AND Chargeable Dates Exist
        AND No Duplicate Ordinary Charge
        AND Applicable Financial Conditions Satisfied

### 17.2 Charge Generation Sequence

The conceptual generation process is:

1. Identify eligible tenancies.
2. Determine applicable billing periods.
3. Identify effective contractual rental obligations.
4. Determine eligible chargeable dates.
5. Identify applicable contractual amendment boundaries.
6. Calculate charge components.
7. Calculate and round the final charge amount.
8. Validate charge uniqueness.
9. Establish the financial record.
10. Record required calculation and audit information.
11. Return an identifiable processing outcome.

The final implementation mechanism shall be established during system design.

### 17.3 Charge Generation Decision Table

| Scenario                                                 | Expected Outcome                                 |
|----------------------------------------------------------|--------------------------------------------------|
| Eligible active tenancy reaches a billing boundary.      | Generate applicable charge.                      |
| Draft tenancy possesses proposed rental terms.           | Do not generate a posted charge.                 |
| Billing period already charged.                          | Do not create a duplicate.                       |
| Charge generation process executes twice.                | Preserve one effective generation outcome.       |
| System unavailable during billing boundary.              | Recover missed eligible charge.                  |
| Tenancy concludes during a billing period.               | Apply approved partial-period policy.            |
| Rental amount changes during a billing period.           | Apply effective contractual segment calculation. |
| Contractual amendment affects an existing posted charge. | Apply authorised financial adjustment.           |
| No eligible chargeable dates exist.                      | Do not generate an ordinary charge.              |

### 17.4 Recurring Charge Example

    Tenancy: TEN-001

    Rental Amount: AUD 550.00
    Rental Frequency: Weekly
    Billing Anchor: 2026-01-01

    Charge 1:
        Period: [2026-01-01, 2026-01-08)
        Amount: AUD 550.00

    Charge 2:
        Period: [2026-01-08, 2026-01-15)
        Amount: AUD 550.00

    Charge 3:
        Period: [2026-01-15, 2026-01-22)
        Amount: AUD 550.00

    Total Charges: AUD 1,650.00

Each charge remains independently identifiable.

### 17.5 Monthly Proration Example

    Monthly Rental Amount: AUD 2,400.00

    Nominal Billing Period:
        [2026-04-01, 2026-05-01)

    Nominal Period Length: 30 days

    Effective Tenancy Ending Boundary:
        2026-04-16

    Eligible Rental Days: 15 days

    Prorated Charge =
        2,400.00 × 15 ÷ 30

    Posted Charge = AUD 1,200.00

## 18. Payment Allocation Policy

### 18.1 Allocation Eligibility Model

    Payment Allocation Eligible =
        Actor Eligible
        AND Allocation Permission Granted
        AND Payment Valid
        AND Charge Valid
        AND Tenancy Consistent
        AND Agency Consistent
        AND Currency Consistent
        AND Allocation Amount Positive
        AND Allocation Amount <= Available Payment
        AND Allocation Amount <= Outstanding Charge

### 18.2 Many-to-Many Allocation Model

Payments and rental charges possess a many-to-many financial relationship through explicit payment allocations.

A single payment may settle multiple charges.

A single charge may receive value from multiple payments.

Neither relationship must be represented as an unrestricted direct association without allocation amounts.

### 18.3 Multiple Charge Allocation Example

    Charge A: AUD 550.00
    Charge B: AUD 550.00

    Payment P1: AUD 800.00

    Allocation A1:
        Payment: P1
        Charge: A
        Amount: AUD 550.00

    Allocation A2:
        Payment: P1
        Charge: B
        Amount: AUD 250.00

    Charge A Outstanding: AUD 0.00
    Charge B Outstanding: AUD 300.00

    Payment P1 Unallocated: AUD 0.00

### 18.4 Multiple Payment Allocation Example

    Charge A: AUD 550.00

    Payment P1: AUD 200.00
    Payment P2: AUD 350.00

    Allocation A1:
        Payment: P1
        Charge: A
        Amount: AUD 200.00

    Allocation A2:
        Payment: P2
        Charge: A
        Amount: AUD 350.00

    Charge A Outstanding: AUD 0.00

    Charge A Settlement Status: Paid

### 18.5 Allocation Decision Table

| Scenario                                                    | Expected Outcome              |
|-------------------------------------------------------------|-------------------------------|
| Allocation equals available payment and outstanding charge. | Permit.                       |
| Allocation is smaller than outstanding charge.              | Permit partial settlement.    |
| Allocation exceeds available payment.                       | Reject.                       |
| Allocation exceeds outstanding charge.                      | Reject.                       |
| Payment and charge belong to different tenancies.           | Reject.                       |
| Payment and charge belong to different agencies.            | Reject.                       |
| Payment and charge use different currencies.                | Reject.                       |
| Payment has been fully reversed.                            | Reject.                       |
| Charge has been fully settled.                              | Reject additional allocation. |
| Allocation amount equals zero.                              | Reject.                       |
| Allocation amount is negative.                              | Reject.                       |

### 18.6 Concurrent Allocation Example

    Available Payment: AUD 500.00

    Operation A:
        Allocate AUD 400.00

    Operation B:
        Allocate AUD 300.00

Both operations initially observe an available payment amount of AUD 500.00.

The combined proposed allocation is AUD 700.00.

The system must not commit both operations as requested.

The final effective allocated amount must not exceed AUD 500.00.

The unsuccessful operation must receive an identifiable conflict or insufficient-capacity outcome.

## 19. Financial Adjustment Policy

### 19.1 Adjustment Classifications

| Classification      | Financial Effect                          |
|---------------------|-------------------------------------------|
| Debit Adjustment    | Increases effective charge amount.        |
| Credit Adjustment   | Decreases effective charge amount.        |
| Allocation Reversal | Reduces effective allocation value.       |
| Payment Reversal    | Reduces effective recorded payment value. |

Financial adjustment classifications must remain distinguishable from ordinary charges and payments.

### 19.2 Charge Reduction Example

    Original Charge: AUD 550.00

    Existing Allocation: AUD 400.00

    Credit Adjustment: AUD 50.00

    Effective Charge: AUD 500.00

    Effective Allocation: AUD 400.00

    Outstanding Balance: AUD 100.00

The original charge amount remains AUD 550.00.

### 19.3 Charge Reduction Below Existing Allocation

    Original Charge: AUD 550.00

    Existing Allocation: AUD 550.00

    Proposed Credit Adjustment: AUD 100.00

    Resulting Effective Charge: AUD 450.00

The proposed adjustment would cause the existing allocation to exceed charge capacity.

A valid coordinated correction may establish:

    Credit Adjustment: AUD 100.00

    Allocation Reversal: AUD 100.00

    Effective Charge: AUD 450.00

    Effective Allocation: AUD 450.00

    Outstanding Charge: AUD 0.00

    Restored Unallocated Payment Value: AUD 100.00

Both corrections must succeed consistently or neither may be committed.

### 19.4 Allocation Reversal Example

    Original Charge: AUD 550.00

    Original Payment: AUD 550.00

    Original Allocation: AUD 550.00

    Allocation Reversal: AUD 200.00

    Effective Allocation: AUD 350.00

    Outstanding Charge: AUD 200.00

    Unallocated Payment: AUD 200.00

The original payment remains AUD 550.00.

### 19.5 Full Payment Reversal Example

    Original Charge: AUD 550.00

    Original Payment: AUD 550.00

    Original Allocation: AUD 550.00

    Allocation Reversal: AUD 550.00

    Payment Reversal: AUD 550.00

    Effective Payment: AUD 0.00

    Effective Allocation: AUD 0.00

    Outstanding Charge: AUD 550.00

The original payment and allocation records remain historically identifiable.

### 19.6 Financial Correction Decision Table

| Scenario                                                     | Required Treatment                                        |
|--------------------------------------------------------------|-----------------------------------------------------------|
| Incorrect posted charge amount.                              | Explicit charge adjustment.                               |
| Payment applied to the wrong charge within the same tenancy. | Reverse allocation and establish correct allocation.      |
| Payment recorded with incorrect monetary amount.             | Reverse payment and record replacement where applicable.  |
| Payment dishonoured externally.                              | Record payment reversal and reverse affected allocations. |
| Charge reduced below existing allocated amount.              | Coordinate charge adjustment and allocation reversal.     |
| Duplicate reversal request.                                  | Preserve original reversal outcome.                       |
| Attempt to reverse more than original reversible amount.     | Reject.                                                   |

## 20. Financial Status Definitions

### 20.1 Rental Charge Settlement Status

| Status                      | Effective Charge                      | Effective Allocation                             |
|-----------------------------|---------------------------------------|--------------------------------------------------|
| Unpaid                      | Greater than zero                     | Zero                                             |
| Partially Paid              | Greater than zero                     | Greater than zero and less than effective charge |
| Paid                        | Greater than zero                     | Equal to effective charge                        |
| Cancelled or Fully Credited | Zero following cancellation or credit | Zero                                             |

### 20.2 Rental Charge Due Status

| Status      | Condition                                                           |
|-------------|---------------------------------------------------------------------|
| Not Yet Due | Evaluation date precedes due date.                                  |
| Due Today   | Evaluation date equals due date and an outstanding amount remains.  |
| Overdue     | Evaluation date follows due date and an outstanding amount remains. |
| Settled     | No outstanding amount remains.                                      |

Due status and settlement status must remain independently determinable.

### 20.3 Payment Allocation Status

| Status              | Condition                                                           |
|---------------------|---------------------------------------------------------------------|
| Unallocated         | Effective payment is positive and effective allocations equal zero. |
| Partially Allocated | Effective allocations are positive but less than effective payment. |
| Fully Allocated     | Effective allocations equal positive effective payment.             |
| Reversed            | Effective payment equals zero following full reversal.              |

Partial reversal information must remain independently identifiable.

### 20.4 Rental Charge Settlement Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> Unpaid: Post charge

    Unpaid --> PartiallyPaid: Partial allocation
    Unpaid --> Paid: Full allocation

    PartiallyPaid --> Paid: Remaining allocation
    PartiallyPaid --> Unpaid: Reverse all allocations

    Paid --> PartiallyPaid: Partial allocation reversal
    Paid --> Unpaid: Full allocation reversal

    Unpaid --> FullyCredited: Full credit adjustment
    PartiallyPaid --> FullyCredited: Reverse allocations and fully credit
    Paid --> FullyCredited: Reverse allocations and fully credit
```

These transitions describe derived financial outcomes rather than unrestricted status update operations.

A later authorised correction to a credit adjustment may restore an effective charge under an explicitly approved correction policy.

### 20.5 Contractor Invoice Approval Transitions

| Current State | Operation               | Resulting State |
|---------------|-------------------------|-----------------|
| Draft         | Submit invoice          | Submitted       |
| Draft         | Cancel invoice          | Cancelled       |
| Submitted     | Approve invoice         | Approved        |
| Submitted     | Reject invoice          | Rejected        |
| Submitted     | Cancel invoice          | Cancelled       |
| Rejected      | Revise invoice          | Draft           |
| Approved      | Authorised cancellation | Cancelled       |

Cancellation of an approved invoice requires preservation of all dependent financial relationships.

```mermaid
stateDiagram-v2
    [*] --> Draft

    Draft --> Submitted: Submit
    Draft --> Cancelled: Cancel

    Submitted --> Approved: Approve
    Submitted --> Rejected: Reject
    Submitted --> Cancelled: Cancel

    Rejected --> Draft: Revise

    Approved --> Cancelled: Authorised correction
```

## 21. Financial Reconciliation Policy

### 21.1 Reconciliation Objectives

Financial reconciliation must establish that:

- Every effective allocation references an eligible payment and charge.
- Effective payment allocations do not exceed effective payment value.
- Effective charge allocations do not exceed effective charge value.
- Outstanding balances reconcile with effective charges.
- Unallocated balances reconcile with effective payments.
- Financial corrections remain attributable.
- Financial summaries do not duplicate underlying records.

### 21.2 Example Reconciliation

    Original Charges: AUD 1,650.00

    Charge Credit Adjustments: AUD 100.00

    Effective Charges: AUD 1,550.00

    Original Payments: AUD 1,200.00

    Payment Reversals: AUD 100.00

    Effective Payments: AUD 1,100.00

    Effective Allocations: AUD 1,000.00

    Outstanding Charges:
        1,550.00 - 1,000.00
        = AUD 550.00

    Unallocated Payments:
        1,100.00 - 1,000.00
        = AUD 100.00

    Net Rental Position:
        550.00 - 100.00
        = AUD 450.00

Reconciliation identities:

    1,550.00 = 1,000.00 + 550.00

    1,100.00 = 1,000.00 + 100.00

### 21.3 Reconciliation Discrepancies

Identified discrepancies must remain distinguishable from valid financial outcomes.

The system must not silently create balancing transactions solely to conceal a discrepancy.

Corrections must follow applicable financial adjustment policies.

### 21.4 Historical Financial Evaluation

Where historical financial summaries are supported, evaluation must distinguish:

- Financial effective date.
- Transaction recording timestamp.
- Applicable reporting cutoff.

A historical financial position reconstructed using subsequently recorded corrections may differ from the position originally known at that historical date.

The required historical reporting interpretation must be explicitly established before implementing advanced financial reporting.

## 22. Financial Authorisation Policy

### 22.1 Conceptual Financial Authority

| Operation                   | Agency Administrator | Property Manager     | Property Owner                 | Tenant                      | Contractor            |
|-----------------------------|----------------------|----------------------|--------------------------------|-----------------------------|-----------------------|
| Generate rental charges     | If authorised        | If authorised        | Prohibited                     | Prohibited                  | Prohibited            |
| View rental charges         | Agency-scoped        | Authorised resources | Limited associated information | Authorised tenancy          | Prohibited            |
| Record rental payments      | If authorised        | If authorised        | Prohibited                     | Prohibited                  | Prohibited            |
| Allocate rental payments    | If authorised        | If authorised        | Prohibited                     | Prohibited                  | Prohibited            |
| View outstanding balances   | Agency-scoped        | Authorised resources | Limited associated information | Authorised tenancy          | Prohibited            |
| Adjust rental charges       | If authorised        | If authorised        | Prohibited                     | Prohibited                  | Prohibited            |
| Reverse allocations         | If authorised        | If authorised        | Prohibited                     | Prohibited                  | Prohibited            |
| Reverse payments            | If authorised        | If authorised        | Prohibited                     | Prohibited                  | Prohibited            |
| View financial history      | Agency-scoped        | Authorised resources | Limited associated information | Approved personal history   | Prohibited            |
| View financial summaries    | Agency-scoped        | Authorised resources | Associated properties          | Applicable personal summary | Prohibited            |
| Manage property expenses    | If authorised        | If authorised        | Not granted by default         | Prohibited                  | Prohibited            |
| Submit contractor invoices  | If authorised        | If authorised        | Prohibited                     | Prohibited                  | Own eligible invoices |
| Approve contractor invoices | If authorised        | If authorised        | Not granted by default         | Prohibited                  | Prohibited            |

Property income, expense and contractor invoice operations are Post-MVP capabilities.

All operations remain subject to applicable resource and business eligibility.

Platform administrators must not automatically receive unrestricted agency financial access.

### 22.2 Financial Permission Separation

The final permission model should distinguish:

- Financial record retrieval.
- Rental charge generation.
- Payment recording.
- Payment allocation.
- Charge adjustment.
- Allocation reversal.
- Payment reversal.
- Financial summary retrieval.
- Property expense management.
- Contractor invoice approval.

The existence of one financial permission must not independently imply every other financial permission.

## 23. Shared Operational Conventions

### 23.1 Monetary Conventions

| Concept                     | Proposed Convention                   |
|-----------------------------|---------------------------------------|
| Supported Currency          | AUD                                   |
| Posted Monetary Precision   | Two decimal places                    |
| Intermediate Precision      | Sufficient exact decimal precision    |
| Rounding                    | Half-up at final calculation boundary |
| Ordinary Charges            | Positive amounts                      |
| Ordinary Payments           | Positive amounts                      |
| Ordinary Allocations        | Positive amounts                      |
| Financial Corrections       | Explicit adjustments and reversals    |
| Outstanding Charge Balance  | Non-negative                          |
| Unallocated Payment Balance | Non-negative                          |

### 23.2 Billing Conventions

| Concept                | Proposed Convention            |
|------------------------|--------------------------------|
| Billing Period         | Half-open date interval        |
| Weekly Frequency       | Seven calendar days            |
| Fortnightly Frequency  | Fourteen calendar days         |
| Monthly Frequency      | Calendar-month recurrence      |
| Default Billing Anchor | Contractual commencement       |
| Short Month Treatment  | Final available day            |
| Default Due Date       | Chargeable period commencement |
| Partial Period         | Calendar-day proration         |
| Duplicate Generation   | Prohibited                     |
| Missed Generation      | Recoverable                    |
| Historical Charges     | Preserved                      |

### 23.3 Payment Conventions

| Concept                     | Proposed Convention                       |
|-----------------------------|-------------------------------------------|
| Payment Processing          | Manual recording during MVP               |
| Payment Scope               | One tenancy                               |
| Allocation Model            | Many-to-many through explicit allocations |
| Partial Payments            | Supported                                 |
| Multiple Charge Settlement  | Supported                                 |
| Multiple Payment Settlement | Supported                                 |
| Overpayment                 | Retained as unallocated value             |
| Automatic Allocation        | Optional deterministic ordering           |
| Cross-Tenancy Transfers     | Excluded from ordinary MVP allocation     |
| Payment Reversal            | Explicit attributable transaction         |

## 24. Cross-Domain Business Rule Applicability

| Business Rule Area       | Application to Financial Management                          |
|--------------------------|--------------------------------------------------------------|
| Organisational Ownership | Every financial record belongs to its applicable agency.     |
| Organisational Isolation | Financial relationships cannot cross agency boundaries.      |
| Stable Identity          | Financial records retain independent identities.             |
| Relationship Integrity   | Charges, payments and allocations retain valid references.   |
| Uniqueness               | Duplicate financial transactions are prevented.              |
| Authorisation            | Financial operations require applicable authority.           |
| Resource Access          | Financial information remains relationship-scoped.           |
| Temporal Consistency     | Financial and contractual date boundaries remain explicit.   |
| Monetary Integrity       | Exact monetary representation is maintained.                 |
| Transaction Atomicity    | Coordinated financial changes remain consistent.             |
| Concurrency Integrity    | Concurrent operations preserve financial invariants.         |
| Idempotency              | Repeated operations do not duplicate financial effects.      |
| Historical Preservation  | Original financial transactions remain identifiable.         |
| Record Disposal          | Financial history remains subject to retention restrictions. |
| Audit Accountability     | Significant financial operations remain attributable.        |
| Privacy                  | Confidential financial information remains protected.        |

The exact applicable cross-domain rule identifiers shall be confirmed against the maintained cross-domain business rule catalogue.

## 25. Requirement Traceability

### 25.1 Functional Requirement Coverage

| Requirement | Description                         | Associated Business Rules                                  |
|-------------|-------------------------------------|------------------------------------------------------------|
| FR-FIN-001  | Rental Charge Generation            | BR-FIN-010 through BR-FIN-023                              |
| FR-FIN-002  | Rental Charge Retrieval             | BR-FIN-024, BR-FIN-061                                     |
| FR-FIN-003  | Rental Payment Recording            | BR-FIN-025 through BR-FIN-030                              |
| FR-FIN-004  | Rental Payment Allocation           | BR-FIN-031 through BR-FIN-043                              |
| FR-FIN-005  | Outstanding Rental Balance Tracking | BR-FIN-040, BR-FIN-044, BR-FIN-045, BR-FIN-047, BR-FIN-057 |
| FR-FIN-006  | Rental Payment Status Tracking      | BR-FIN-046 through BR-FIN-048, BR-FIN-057                  |
| FR-FIN-007  | Financial Transaction Adjustments   | BR-FIN-049 through BR-FIN-057                              |
| FR-FIN-008  | Rental Transaction History          | BR-FIN-058 through BR-FIN-063                              |
| FR-FIN-009  | Property Income Management          | BR-FIN-067 through BR-FIN-069, BR-FIN-073                  |
| FR-FIN-010  | Property Expense Management         | BR-FIN-070 through BR-FIN-073, BR-FIN-079                  |
| FR-FIN-011  | Contractor Invoice Management       | BR-FIN-074 through BR-FIN-080                              |
| FR-FIN-012  | Financial Summary Retrieval         | BR-FIN-064 through BR-FIN-066                              |

Shared financial rules BR-FIN-001 through BR-FIN-009 apply across relevant financial capabilities.

### 25.2 Supporting Requirement Coverage

| Requirement Group | Business Rule Coverage                                    |
|-------------------|-----------------------------------------------------------|
| FR-AGY            | Financial organisational ownership and isolation.         |
| FR-IAM            | Financial authority and resource access.                  |
| FR-PRP            | Property-related financial associations.                  |
| FR-TEN            | Contractual rental obligations and financial continuity.  |
| FR-MNT            | Contractor invoice and maintenance expense relationships. |
| FR-RPT            | Financial summary and reporting reconciliation.           |
| FR-ADM            | Financial activity accountability.                        |
| NFR-SEC           | Financial authorisation and information protection.       |
| NFR-REL           | Atomicity, concurrency integrity and idempotency.         |
| NFR-PRV           | Financial information privacy.                            |
| DR-STO            | Monetary and temporal representation.                     |
| DR-INT            | Financial relationship and monetary integrity.            |
| DR-ISO            | Organisational isolation.                                 |
| DR-VAL            | Financial information validity.                           |
| DR-RET            | Historical financial preservation.                        |
| DR-ARC            | Financial disposal restrictions.                          |
| DR-AUD            | Financial traceability and accountability.                |
| TR-EXT-003        | Proposed external payment service integration.            |

### 25.3 User Story Traceability

| User Story | Associated Capability               | Associated Business Rules                 |
|------------|-------------------------------------|-------------------------------------------|
| US-FIN-001 | Rental charge generation            | BR-FIN-010 through BR-FIN-023             |
| US-FIN-002 | Rental charge retrieval             | BR-FIN-024                                |
| US-FIN-003 | Rental payment recording            | BR-FIN-025 through BR-FIN-030             |
| US-FIN-004 | Rental payment allocation           | BR-FIN-031 through BR-FIN-043             |
| US-FIN-005 | Outstanding rental balance tracking | BR-FIN-044, BR-FIN-045, BR-FIN-047        |
| US-FIN-006 | Rental payment status tracking      | BR-FIN-046 through BR-FIN-048             |
| US-FIN-007 | Financial transaction adjustments   | BR-FIN-049 through BR-FIN-057             |
| US-FIN-008 | Rental transaction history          | BR-FIN-058 through BR-FIN-063             |
| US-FIN-009 | Property income management          | BR-FIN-067 through BR-FIN-069, BR-FIN-073 |
| US-FIN-010 | Property expense management         | BR-FIN-070 through BR-FIN-073             |
| US-FIN-011 | Contractor invoice management       | BR-FIN-074 through BR-FIN-080             |
| US-FIN-012 | Financial summary retrieval         | BR-FIN-064 through BR-FIN-066             |

### 25.4 External Payment Requirement Gap

The proposed external payment rules BR-FIN-081 through BR-FIN-084 reference TR-EXT-003.

A corresponding functional requirement and associated user stories must be established before these rules become approved implementation obligations.

## 26. Domain Dependencies

### 26.1 Prerequisite Business Rules

Financial Management depends on:

- [Cross-Domain Business Rules](cross-domain.md).
- [User and Access Management Business Rules](user-access-management.md).
- [Agency Management Business Rules](agency-management.md).
- [Property Management Business Rules](property-management.md).
- [Tenancy Management Business Rules](tenancy-management.md).

Authoritative tenancy and rental obligation information must be available before ordinary rental charge generation can be implemented.

### 26.2 Coordinated Domain Dependencies

| Domain                                | Dependency                                              |
|---------------------------------------|---------------------------------------------------------|
| User and Access Management            | Financial authority and stakeholder resource access.    |
| Agency and Organisation Management    | Financial organisational ownership and isolation.       |
| Property and Portfolio Management     | Property financial context.                             |
| Tenancy Management                    | Contractual periods, rental obligations and amendments. |
| Maintenance and Contractor Management | Contractor invoices and maintenance expenses.           |
| Communication and Notifications       | Supported financial event notifications.                |
| Reporting and Analytics               | Financial aggregation and reconciliation.               |
| Platform Administration               | Protected financial activity audit information.         |

### 26.3 Implementation Sequencing Considerations

The recommended capability sequence is:

1. Exact monetary representation.
2. Financial identity and organisational ownership.
3. Contractual rental obligation integration.
4. Billing period determination.
5. Rental charge calculation.
6. Partial-period calculations.
7. Charge generation uniqueness.
8. Charge generation idempotency.
9. Rental charge retrieval.
10. Manual payment recording.
11. Explicit payment allocation.
12. Payment and charge allocation capacity.
13. Concurrent allocation protection.
14. Outstanding balance derivation.
15. Settlement and overdue classification.
16. Allocation reversals.
17. Payment reversals.
18. Charge adjustments.
19. Coordinated financial correction.
20. Financial transaction history.
21. Financial reconciliation.
22. Optional financial summaries.
23. Post-MVP property income and expenses.
24. Post-MVP contractor invoicing.
25. Separately approved external payment integration.

Authorisation, organisational isolation, auditability and financial integrity must be introduced alongside their corresponding capabilities.

## 27. Unresolved Business Decisions

The following decisions require review before their proposed behaviour is treated as approved.

| Identifier | Decision                              | Related Rules                 | Proposed Direction                                                        | Status     |
|------------|---------------------------------------|-------------------------------|---------------------------------------------------------------------------|------------|
| BD-FIN-001 | Supported currency                    | BR-FIN-005                    | AUD only during MVP.                                                      | Proposed   |
| BD-FIN-002 | Monetary precision                    | BR-FIN-006                    | Exact decimal representation with two-decimal posted amounts.             | Proposed   |
| BD-FIN-003 | Rounding method                       | BR-FIN-007                    | Half-up rounding at final charge boundary.                                | Proposed   |
| BD-FIN-004 | Maximum monetary values               | BR-FIN-008                    | Establish during data design.                                             | Unresolved |
| BD-FIN-005 | Business timezone                     | BR-FIN-009                    | Australia/Melbourne initially.                                            | Proposed   |
| BD-FIN-006 | Advance charge generation             | BR-FIN-011                    | Initially generate charges for commenced tenancies.                       | Proposed   |
| BD-FIN-007 | Supported billing frequencies         | BR-FIN-013                    | Weekly, fortnightly and monthly.                                          | Proposed   |
| BD-FIN-008 | Billing anchor                        | BR-FIN-014                    | Default to contractual commencement.                                      | Proposed   |
| BD-FIN-009 | Monthly recurrence                    | BR-FIN-015                    | Clamp to final day while preserving original anchor.                      | Proposed   |
| BD-FIN-010 | Due-date convention                   | BR-FIN-016                    | Default to chargeable period commencement.                                | Proposed   |
| BD-FIN-011 | Proration method                      | BR-FIN-017                    | Calendar-day proportional calculation.                                    | Proposed   |
| BD-FIN-012 | Rental amendment calculations         | BR-FIN-018                    | Calculate effective contractual segments.                                 | Proposed   |
| BD-FIN-013 | Frequency change transitions          | BR-FIN-018                    | Establish non-overlapping replacement billing schedules.                  | Unresolved |
| BD-FIN-014 | Charge generation identity            | BR-FIN-020, BR-FIN-021        | Establish deterministic generation identity during design.                | Unresolved |
| BD-FIN-015 | Missed charge recovery                | BR-FIN-022                    | Recover eligible uncharged historical periods.                            | Proposed   |
| BD-FIN-016 | Charge generation scheduling          | BR-FIN-021, BR-FIN-022        | Determine manual and automated processing responsibilities.               | Unresolved |
| BD-FIN-017 | Payment tenancy scope                 | BR-FIN-025                    | Exactly one tenancy per ordinary payment.                                 | Proposed   |
| BD-FIN-018 | Supported payment methods             | BR-FIN-027                    | Define supported recorded payment classifications.                        | Unresolved |
| BD-FIN-019 | Historical payment recording          | BR-FIN-027                    | Permit authorised historical receipt recording.                           | Proposed   |
| BD-FIN-020 | External reference uniqueness         | BR-FIN-028                    | Establish source-specific uniqueness boundaries.                          | Unresolved |
| BD-FIN-021 | Automatic allocation                  | BR-FIN-038                    | Manual allocation first; optional oldest-due-first allocation.            | Proposed   |
| BD-FIN-022 | Excess payments                       | BR-FIN-041                    | Retain unallocated value for future eligible allocation.                  | Proposed   |
| BD-FIN-023 | Advance payment allocation            | BR-FIN-041                    | Determine whether future charges may receive allocations automatically.   | Unresolved |
| BD-FIN-024 | Financial position presentation       | BR-FIN-045                    | Separate outstanding balance, unallocated value and net position.         | Proposed   |
| BD-FIN-025 | Settlement classifications            | BR-FIN-046                    | Unpaid, Partially Paid, Paid and Fully Credited.                          | Proposed   |
| BD-FIN-026 | Overdue boundary                      | BR-FIN-047                    | Outstanding charge becomes overdue after due date.                        | Proposed   |
| BD-FIN-027 | Financial adjustment permissions      | BR-FIN-049                    | Separate correction authority from ordinary recording.                    | Proposed   |
| BD-FIN-028 | Adjustment classifications            | BR-FIN-050                    | Debit, credit and explicit reversals.                                     | Proposed   |
| BD-FIN-029 | Charge reduction allocation handling  | BR-FIN-051                    | Explicit coordinated allocation reversals.                                | Proposed   |
| BD-FIN-030 | Partial payment reversal              | BR-FIN-053                    | Support where affected allocations remain consistent.                     | Proposed   |
| BD-FIN-031 | Adjustment reversal policy            | BR-FIN-050, BR-FIN-054        | Establish correction-of-correction rules.                                 | Unresolved |
| BD-FIN-032 | Historical correction effective dates | BR-FIN-009, BR-FIN-050        | Distinguish effective and recording dates.                                | Proposed   |
| BD-FIN-033 | Historical financial access           | BR-FIN-061                    | Preserve explicitly authorised personal financial history.                | Unresolved |
| BD-FIN-034 | Financial retention policy            | BR-FIN-063                    | Exclude ordinary deletion and establish applicable retention obligations. | Unresolved |
| BD-FIN-035 | Financial summary metrics             | BR-FIN-065                    | Provide basic rental ledger summaries.                                    | Proposed   |
| BD-FIN-036 | Income recognition basis              | BR-FIN-068                    | Operational receipt-based reporting.                                      | Proposed   |
| BD-FIN-037 | Unallocated receipt recognition       | BR-FIN-068                    | Determine treatment of unapplied and refundable receipts.                 | Unresolved |
| BD-FIN-038 | Expense recognition basis             | BR-FIN-072                    | Distinguish incurred and settled expenses.                                | Unresolved |
| BD-FIN-039 | Shared property expenses              | BR-FIN-070                    | Initially associate each expense with one property.                       | Proposed   |
| BD-FIN-040 | Contractor invoice cardinality        | BR-FIN-074                    | One contractor and one property per invoice initially.                    | Proposed   |
| BD-FIN-041 | Invoice lifecycle                     | BR-FIN-077                    | Draft, Submitted, Approved, Rejected and Cancelled.                       | Proposed   |
| BD-FIN-042 | Invoice approval thresholds           | BR-FIN-078                    | Establish permission and approval policies.                               | Unresolved |
| BD-FIN-043 | Invoice tax treatment                 | BR-FIN-075                    | Defer statutory calculation and validation.                               | Unresolved |
| BD-FIN-044 | External payment scope                | BR-FIN-081 through BR-FIN-084 | Introduce only after corresponding functional requirements are approved.  | Unresolved |
| BD-FIN-045 | External payment service              | BR-FIN-081 through BR-FIN-084 | Stripe test-environment integration as a future capability.               | Proposed   |
| BD-FIN-046 | External refund and dispute handling  | BR-FIN-083                    | Establish explicit reconciliation and correction policies.                | Unresolved |
| BD-FIN-047 | Regulatory financial requirements     | All applicable rules          | Review jurisdiction-specific obligations before real-money processing.    | Unresolved |

Decisions affecting mandatory MVP functionality must be resolved before the affected functionality is accepted for release.

Proposed capabilities exceeding established requirements must undergo applicable requirement and scope review.

## 28. Verification Summary

### 28.1 Monetary Integrity Verification

Verification shall establish that:

- Monetary values retain exact representation.
- Unsupported currencies are rejected.
- Invalid monetary signs are rejected.
- Rounding follows the approved policy.
- Intermediate calculations do not introduce unintended discrepancies.

### 28.2 Rental Charge Verification

Verification shall establish that:

- Charges originate from valid contractual obligations.
- Billing periods remain consistent.
- Monthly billing boundaries remain valid.
- Partial periods are calculated correctly.
- Rental amendments apply at effective boundaries.
- Duplicate charge generation is prevented.
- Repeated processing remains idempotent.
- Missed eligible charges remain recoverable.
- Posted charges remain historically protected.

### 28.3 Payment Recording Verification

Verification shall establish that:

- Payments reference valid tenancies.
- Payment recording requires applicable authority.
- Invalid payment amounts are rejected.
- Reliable duplicate references are prevented.
- Repeated recording operations remain idempotent.
- Posted payments remain protected.

### 28.4 Payment Allocation Verification

Verification shall establish that:

- Allocations reference eligible payments and charges.
- Cross-tenancy allocations are rejected.
- Cross-agency allocations are rejected.
- Payment capacity remains valid.
- Charge capacity remains valid.
- Partial payments remain supported.
- Multiple payment and charge relationships remain supported.
- Excess payment value remains identifiable.
- Concurrent operations preserve allocation integrity.
- Coordinated operations remain atomic.

### 28.5 Financial Balance Verification

Verification shall establish that:

- Outstanding balances reconcile with effective transactions.
- Unallocated payment value remains accurate.
- Settlement classifications reflect effective amounts.
- Overdue classifications follow due-date boundaries.
- Financial status remains independent of tenancy lifecycle.

### 28.6 Financial Adjustment Verification

Verification shall establish that:

- Corrections require applicable authority.
- Original transactions remain preserved.
- Charge adjustments preserve allocation capacity.
- Allocation reversals restore applicable payment value.
- Payment reversals preserve financial consistency.
- Reversal capacity remains valid.
- Repeated reversals remain idempotent.
- Coordinated corrections remain atomic.
- Concurrent corrections preserve financial invariants.

### 28.7 Financial History and Access Verification

Verification shall establish that:

- Financial transactions remain historically identifiable.
- Financial outcomes remain traceable.
- Unauthorised financial access is prevented.
- Significant financial operations remain attributable.
- Financial record disposal restrictions remain enforceable.

### 28.8 Financial Summary Verification

Where financial summaries are implemented, verification shall establish that:

- Summary scope remains identifiable.
- Financial totals reconcile with authoritative records.
- Unauthorised financial records remain excluded.
- Duplicate aggregation is prevented.
- Period totals remain distinguishable from point-in-time balances.

### 28.9 Post-MVP Financial Verification

Where applicable, verification shall establish that:

- Property income recognition does not duplicate receipts.
- Property expenses remain attributable.
- Contractor invoices remain unique.
- Invoice approval requires applicable authority.
- Invoice settlement remains independently identifiable.
- External payment events remain verified and idempotent.
- External payment reconciliation remains possible.

Detailed test cases shall be established during subsequent testing and implementation activities.

## 29. Release Summary

### 29.1 MVP Business Rules

This specification establishes 66 business rules applicable to the proposed MVP Financial Management functionality.

| Classification | Number of Rules |
|----------------|----------------:|
| Mandatory      |              62 |
| Conditional    |               4 |
| Total          |              66 |

Conditional rules remain mandatory whenever their defined applicability conditions are satisfied.

Financial summary retrieval remains a Should Have MVP requirement.

Automatic payment allocation is a proposed optional supporting capability.

### 29.2 Post-MVP Business Rules

This specification establishes 18 business rules applicable to proposed Post-MVP financial functionality.

| Classification | Number of Rules |
|----------------|----------------:|
| Mandatory      |               7 |
| Conditional    |              11 |
| Total          |              18 |

Mandatory Post-MVP rules do not establish MVP implementation obligations.

External payment integration remains subject to corresponding functional requirement and scope approval.

### 29.3 Overall Business Rule Classification

| Release  | Mandatory | Conditional | Total |
|----------|----------:|------------:|------:|
| MVP      |        62 |           4 |    66 |
| Post-MVP |         7 |          11 |    18 |
| Total    |        69 |          15 |    84 |

### 29.4 Post-MVP Extension Considerations

Future financial capabilities may include:

- External rental payment processing.
- Automated payment reconciliation.
- External refund processing.
- Payment dispute management.
- Property income and expense reporting.
- Contractor invoicing.
- Contractor payment processing.
- Owner financial statements.
- Owner disbursement management.
- Advanced financial approval workflows.
- Individual tenant liability allocation.
- Payment plans.
- Multi-property expense allocation.
- Financial period closing.
- General accounting integration.
- Bank statement import.
- Advanced historical financial reporting.
- Multi-currency financial management.
- Regulated trust accounting integration.

These considerations do not establish approved Post-MVP requirements.

### 29.5 MVP Release Completion Criteria

Financial Management shall be considered eligible for MVP release when:

- Applicable mandatory requirements have been satisfied.
- Applicable business rules have been implemented and verified.
- Monetary representation remains exact.
- Financial organisational isolation has been verified.
- Rental charge calculations remain reproducible.
- Recurring charge generation remains consistent.
- Partial-period calculations remain accurate.
- Duplicate charge generation is prevented.
- Payment recording remains attributable.
- Payment allocations preserve applicable capacity.
- Concurrent financial operations preserve financial invariants.
- Outstanding balances reconcile with authoritative transactions.
- Settlement and overdue classifications remain consistent.
- Financial corrections preserve original transactions.
- Payment and allocation reversals remain consistent.
- Financial transaction history remains available.
- Financial activity remains attributable.
- Unresolved decisions affecting mandatory functionality have been resolved.
- No unresolved critical financial integrity or organisational isolation defects remain.

## 30. Specification Maintenance

Financial Management business rules shall remain consistent with:

- Established project scope.
- Applicable system requirements.
- Cross-domain business rules.
- User and Access Management business rules.
- Agency and Organisation Management business rules.
- Property and Portfolio Management business rules.
- Tenancy Management business rules.
- Maintenance and Contractor Management business rules.
- Reporting and Analytics business rules.
- Domain and data models.
- Security design.
- Application architecture.
- Implementation artefacts.
- Verification evidence.

Changes affecting monetary representation, contractual billing, payment allocation, financial adjustments or financial reconciliation must be assessed for their impact across all applicable functional domains.

Changes shall follow the business rule change management conventions established in the [Business Rules Specification](README.md).
