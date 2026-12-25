# Cross-Domain Business Rules

[Business Rules Specification](README.md) | [System Requirements](../requirements/README.md) | [Epics, Features and User Stories](../user-stories/README.md)

## 1. Introduction

### 1.1 Purpose

This document defines the cross-domain business rules applicable across EstateCore's functional domains.

Cross-domain business rules establish shared business policies, constraints and invariants that ensure consistent operational behaviour, organisational isolation, data integrity, historical preservation and accountability throughout the system.

These rules provide a common foundation for domain-specific business rules and shall be considered during domain modelling, database design, system design, implementation and verification.

### 1.2 Scope

This specification establishes cross-domain business rules governing:

- Organisational ownership and isolation.
- Business entity identity and integrity.
- Authorisation and resource access.
- Temporal representation and effective periods.
- Monetary representation and calculation.
- Operational consistency.
- Historical record preservation.
- Record archival, retention and deletion.
- Audit accountability.
- Derived business information.

These rules apply to MVP and Post-MVP functionality where relevant.

### 1.3 Applicability

Cross-domain business rules apply to all functional domains within their explicitly defined scope.

Domain-specific business rules may refine these rules where additional business conditions are required.

Domain-specific rules shall not contradict cross-domain business rules unless an explicitly documented and approved exception permits alternative behaviour.

### 1.4 References

| Reference                                                          | Description                                                          |
|--------------------------------------------------------------------|----------------------------------------------------------------------|
| [Project Scope](../scope.md)                                       | Establishes project objectives and functional boundaries.            |
| [Functional Requirements](../requirements/functional/README.md)    | Establishes required functional behaviour.                           |
| [Non-Functional Requirements](../requirements/non-functional.md)   | Establishes security, reliability and operational requirements.      |
| [Data Requirements](../requirements/data.md)                       | Establishes data integrity, isolation and preservation requirements. |
| [User Roles and Personas](../user-stories/personas.md)             | Establishes stakeholder responsibilities and access boundaries.      |
| [Business Rule Conventions](README.md#2-business-rule-conventions) | Establishes business rule documentation conventions.                 |

## 2. Business Rule Catalogue

| Identifier | Business Rule                               | Category      | Enforcement | Release          |
|------------|---------------------------------------------|---------------|-------------|------------------|
| BR-GLB-001 | Organisational Data Ownership               | Structural    | Mandatory   | MVP and Post-MVP |
| BR-GLB-002 | Organisational Data Isolation               | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-GLB-003 | Cross-Organisational Relationship Integrity | Constraint    | Mandatory   | MVP and Post-MVP |
| BR-GLB-004 | Business Data Scope Classification          | Structural    | Mandatory   | MVP and Post-MVP |
| BR-GLB-005 | Business Entity Identity                    | Structural    | Mandatory   | MVP and Post-MVP |
| BR-GLB-006 | Referential Integrity                       | Constraint    | Mandatory   | MVP and Post-MVP |
| BR-GLB-007 | Business Record Uniqueness                  | Constraint    | Mandatory   | MVP and Post-MVP |
| BR-GLB-008 | Business Information Validity               | Constraint    | Mandatory   | MVP and Post-MVP |
| BR-GLB-009 | Authorised Business Operations              | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-GLB-010 | Resource-Level Access Restrictions          | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-GLB-011 | Administrative Privilege Boundaries         | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-GLB-012 | Effective Access Revocation                 | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-GLB-013 | Temporal Information Representation         | Temporal      | Mandatory   | MVP and Post-MVP |
| BR-GLB-014 | Business Date Evaluation                    | Temporal      | Mandatory   | MVP and Post-MVP |
| BR-GLB-015 | Effective Period Boundaries                 | Temporal      | Mandatory   | MVP and Post-MVP |
| BR-GLB-016 | Effective Period Validity                   | Constraint    | Mandatory   | MVP and Post-MVP |
| BR-GLB-017 | Effective-Dated Business Changes            | Temporal      | Conditional | MVP and Post-MVP |
| BR-GLB-018 | Monetary Currency Representation            | Constraint    | Mandatory   | MVP and Post-MVP |
| BR-GLB-019 | Monetary Precision                          | Calculation   | Mandatory   | MVP and Post-MVP |
| BR-GLB-020 | Monetary Rounding                           | Calculation   | Mandatory   | MVP and Post-MVP |
| BR-GLB-021 | Atomic Business Operations                  | Constraint    | Mandatory   | MVP and Post-MVP |
| BR-GLB-022 | Concurrent Business Operation Consistency   | Constraint    | Mandatory   | MVP and Post-MVP |
| BR-GLB-023 | Duplicate Business Operation Prevention     | Constraint    | Conditional | MVP and Post-MVP |
| BR-GLB-024 | Successful Operation Consequences           | Operational   | Mandatory   | MVP and Post-MVP |
| BR-GLB-025 | Valid Lifecycle Transitions                 | Lifecycle     | Mandatory   | MVP and Post-MVP |
| BR-GLB-026 | Historical Business Record Preservation     | Historical    | Mandatory   | MVP and Post-MVP |
| BR-GLB-027 | Historical Relationship Preservation        | Historical    | Conditional | MVP and Post-MVP |
| BR-GLB-028 | Record Lifecycle Metadata                   | Historical    | Mandatory   | MVP and Post-MVP |
| BR-GLB-029 | Operational Record Archival                 | Lifecycle     | Conditional | MVP and Post-MVP |
| BR-GLB-030 | Archived Record Restoration                 | Lifecycle     | Conditional | MVP and Post-MVP |
| BR-GLB-031 | Record Deletion Eligibility                 | Constraint    | Mandatory   | MVP and Post-MVP |
| BR-GLB-032 | Record Retention and Disposal               | Historical    | Mandatory   | MVP and Post-MVP |
| BR-GLB-033 | Business Activity Accountability            | Historical    | Conditional | MVP and Post-MVP |
| BR-GLB-034 | Audit Record Integrity                      | Constraint    | Mandatory   | MVP and Post-MVP |
| BR-GLB-035 | Personal Information Minimisation           | Constraint    | Mandatory   | MVP and Post-MVP |
| BR-GLB-036 | Authoritative Business Information          | Derivation    | Mandatory   | MVP and Post-MVP |
| BR-GLB-037 | Derived Information Consistency             | Derivation    | Mandatory   | MVP and Post-MVP |
| BR-GLB-038 | Unavailable and Undefined Information       | Derivation    | Mandatory   | MVP and Post-MVP |
| BR-GLB-039 | Business Rule Exception Eligibility         | Operational   | Conditional | MVP and Post-MVP |

## 3. Organisational Ownership and Isolation

### BR-GLB-001 - Organisational Data Ownership

**Rule Statement**

Every agency-scoped business record must belong to exactly one agency.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Agency, Agency-Scoped Business Record
- **Requirement References:** FR-AGY-009, DR-ISO-001
- **User Story References:** US-AGY-009
- **Related Business Rules:** BR-GLB-002, BR-GLB-003, BR-GLB-004

**Rationale**

Establish an unambiguous organisational ownership boundary for business information.

**Conditions**

The rule applies to business records classified as agency-scoped.

Organisational ownership may be established directly or through an unambiguous relationship with an authoritative parent business record.

Organisational ownership refers to the agency responsible for the operational record and does not imply legal ownership of the underlying property or asset.

**Exceptions**

Platform-scoped records and global user identities are not required to belong to an agency.

**Violation Handling**

Operations resulting in agency-scoped records without a valid organisational ownership context must be rejected.

**Verification Criteria**

- Agency-scoped records have exactly one identifiable owning agency.
- Records cannot exist within multiple agency ownership contexts simultaneously.
- Records cannot be created without an identifiable agency context.
- Organisational ownership remains unambiguous throughout the record lifecycle.

### BR-GLB-002 - Organisational Data Isolation

**Rule Statement**

Agency-scoped business information must not be accessible or modifiable from an unrelated or unauthorised agency context.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Agency, User, Agency-Scoped Business Record
- **Requirement References:** FR-AGY-009, FR-IAM-009, NFR-SEC-004
- **User Story References:** US-AGY-009, US-IAM-009
- **Related Business Rules:** BR-GLB-001, BR-GLB-009, BR-GLB-010

**Rationale**

Prevent unauthorised disclosure or modification of business information between agencies.

**Conditions**

Organisational isolation applies to:

- Individual record retrieval.
- Record collections.
- Search results.
- Business record creation.
- Record modification.
- Record archival and deletion.
- Documents and attachments.
- Communication records.
- Financial information.
- Reporting and aggregated information.
- Automated business operations.

A user's association with multiple agencies does not combine those agencies into a single organisational ownership context.

**Exceptions**

Explicitly authorised platform-level operations may access the limited information required to fulfil their administrative purpose.

Such access does not establish unrestricted access to agency operational records.

**Violation Handling**

Unauthorised operations must be denied without disclosing confidential information or modifying protected records.

**Verification Criteria**

- Users cannot retrieve records belonging to unauthorised agencies.
- Users cannot modify records belonging to unauthorised agencies.
- Collection and search results exclude unauthorised agency records.
- Reports do not expose information from unauthorised agencies.
- Multi-agency users remain subject to the applicable organisational context.

### BR-GLB-003 - Cross-Organisational Relationship Integrity

**Rule Statement**

Relationships between agency-scoped business records must not connect records belonging to different agencies unless an explicitly approved business relationship permits such an association.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Agency, Agency-Scoped Business Record, Business Relationship
- **Requirement References:** FR-AGY-009, DR-ISO-002, DR-INT-004
- **User Story References:** US-AGY-009
- **Related Business Rules:** BR-GLB-001, BR-GLB-002, BR-GLB-006

**Rationale**

Prevent invalid cross-agency associations that could compromise organisational isolation or operational integrity.

**Conditions**

The rule applies to relationships involving agency-scoped business records.

Examples include:

- Properties and rental units.
- Rental units and tenancies.
- Tenancies and rental charges.
- Payments and payment allocations.
- Maintenance requests and work orders.
- Inspections and inspection findings.
- Compliance obligations and supporting evidence.

**Exceptions**

Associations with global user identities or explicitly permitted shared reference information are allowed where authorised.

Such associations do not establish unrestricted relationships between agency-scoped records.

**Violation Handling**

Operations introducing prohibited cross-organisational relationships must be rejected.

**Verification Criteria**

- Valid relationships within the same agency are permitted.
- Prohibited relationships between different agencies are rejected.
- Updating an existing relationship cannot bypass organisational integrity.
- Global user associations do not compromise agency isolation.

### BR-GLB-004 - Business Data Scope Classification

**Rule Statement**

Every business record type must have an explicitly defined data scope classification.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Record
- **Requirement References:** DR-ISO-003, FR-ADM-003
- **User Story References:** US-ADM-010
- **Related Business Rules:** BR-GLB-001, BR-GLB-002, BR-GLB-011

**Rationale**

Ensure consistent interpretation of organisational ownership and access boundaries.

**Conditions**

Business record types shall be classified as one of the following:

| Classification   | Description                                                                 |
|------------------|-----------------------------------------------------------------------------|
| Agency-Scoped    | Information belonging to a specific agency.                                 |
| User-Scoped      | Information associated with a global user identity or personal account.     |
| Platform-Scoped  | Information governing platform-level administration or operation.           |
| Shared Reference | Explicitly designated information available across organisational contexts. |

Data scope classification does not independently grant access to a business record.

All applicable authorisation requirements remain enforceable.

**Verification Criteria**

- Every business record type has a documented scope classification.
- Agency-scoped records have identifiable organisational ownership.
- User-scoped records remain subject to account and resource access restrictions.
- Platform-scoped records remain subject to platform permissions.
- Shared reference information does not contain unauthorised agency operational data.

## 4. Business Entity Identity and Integrity

### BR-GLB-005 - Business Entity Identity

**Rule Statement**

Every independently identifiable business entity must possess a unique and stable identity throughout its lifecycle.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Independently Identifiable Business Entity
- **Requirement References:** DR-INT-001, DR-INT-003
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-006, BR-GLB-007

**Rationale**

Maintain unambiguous identification and reliable relationships between business entities.

**Conditions**

Business entity identity must remain stable when ordinary descriptive attributes change.

Examples of mutable descriptive attributes include:

- User names.
- Agency names.
- Property addresses.
- Rental unit labels.
- Maintenance request descriptions.

The technical representation of business entity identity shall be determined during data design.

**Violation Handling**

Operations introducing conflicting or ambiguous entity identities must be rejected.

**Verification Criteria**

- Independently identifiable entities possess unique identities.
- Updating descriptive information does not change entity identity.
- Existing relationships remain associated with the correct entity.
- Retired identities are not reassigned to unrelated entities.

### BR-GLB-006 - Referential Integrity

**Rule Statement**

A business relationship must reference valid and existing business entities whenever that relationship is required.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Entity, Business Relationship
- **Requirement References:** DR-INT-002, DR-INT-004
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-003, BR-GLB-005, BR-GLB-031

**Rationale**

Prevent orphaned records and invalid business relationships.

**Conditions**

Required relationships must reference existing entities.

Optional relationships may be absent where permitted by the applicable domain-specific business rules.

The existence of a referenced entity does not automatically establish its eligibility for a particular relationship.

Applicable lifecycle, organisational and authorisation conditions must also be satisfied.

**Violation Handling**

Operations introducing invalid references or removing required referenced entities must be rejected or handled through an explicitly approved lifecycle operation.

**Verification Criteria**

- Required relationships reference existing entities.
- References to nonexistent entities are rejected.
- Removing an entity does not leave prohibited orphaned records.
- Optional relationships may remain absent where permitted.

### BR-GLB-007 - Business Record Uniqueness

**Rule Statement**

Business records subject to a defined uniqueness constraint must not contain duplicate values or relationships within the applicable uniqueness scope.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Record
- **Requirement References:** DR-INT-003, NFR-REL-002
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-005, BR-GLB-022

**Rationale**

Prevent ambiguous or conflicting business information.

**Conditions**

Domain-specific uniqueness rules must identify:

- The applicable attributes or relationships.
- The uniqueness scope.
- Applicable lifecycle conditions.
- Applicable normalisation conventions.
- Whether historical or archived records participate in uniqueness evaluation.

Uniqueness scopes may include:

- Platform-wide uniqueness.
- User-level uniqueness.
- Agency-level uniqueness.
- Property-level uniqueness.
- Relationship-level uniqueness.
- Effective-period uniqueness.

**Violation Handling**

Operations violating an applicable uniqueness constraint must be rejected.

**Verification Criteria**

- Duplicate values within a prohibited uniqueness scope are rejected.
- Identical values across independent permitted scopes are accepted.
- Updating existing records cannot introduce prohibited duplicates.
- Concurrent operations cannot bypass uniqueness constraints.

### BR-GLB-008 - Business Information Validity

**Rule Statement**

Business records must satisfy all applicable mandatory attribute, format, value, relationship and cross-attribute constraints.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Record
- **Requirement References:** DR-VAL-001, DR-VAL-002, DR-VAL-003, DR-VAL-004
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-006, BR-GLB-007

**Rationale**

Ensure business information remains sufficiently complete and valid for its intended operational purpose.

**Conditions**

Validation requirements may depend on the applicable business lifecycle state.

For example, a draft business record may permit incomplete information where the corresponding domain-specific rules explicitly allow it.

A record must satisfy all applicable operational requirements before entering a state that requires complete information.

**Violation Handling**

Operations introducing invalid business information must be rejected with appropriate feedback.

**Verification Criteria**

- Missing mandatory information is rejected where required.
- Invalid attribute values are rejected.
- Invalid attribute combinations are rejected.
- Draft records permit incomplete information only where explicitly authorised.
- Lifecycle transitions enforce the information requirements of the resulting state.

## 5. Authorisation and Resource Access

### BR-GLB-009 - Authorised Business Operations

**Rule Statement**

A business operation may be performed only by an authenticated and authorised actor, except where the operation is explicitly designated as publicly accessible.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** User, Automated Actor, Business Operation
- **Requirement References:** FR-IAM-007, FR-IAM-009, NFR-SEC-003
- **User Story References:** US-IAM-007, US-IAM-009
- **Related Business Rules:** BR-GLB-002, BR-GLB-010, BR-GLB-011

**Rationale**

Prevent unauthorised execution of business operations.

**Conditions**

Operation eligibility must consider applicable:

- Actor identity.
- Account status.
- Organisational context.
- Membership status.
- Role permissions.
- Resource relationships.
- Business lifecycle conditions.

Automated operations must execute within an explicitly authorised operational context.

**Exceptions**

Publicly accessible operations, including permitted registration, authentication and account recovery initiation, may operate without an existing authenticated user session.

Such operations remain subject to their applicable validation and security requirements.

**Violation Handling**

Unauthorised operations must be denied without modifying protected business information.

**Verification Criteria**

- Unauthenticated actors cannot perform protected operations.
- Authenticated actors without applicable permissions are denied.
- Authorised actors may perform operations when all business conditions are satisfied.
- Automated operations remain subject to their authorised scope.

### BR-GLB-010 - Resource-Level Access Restrictions

**Rule Statement**

Permission to perform a category of business operation does not independently grant access to every resource associated with that operation.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** User, Role, Permission, Business Resource
- **Requirement References:** FR-IAM-008, FR-IAM-009, NFR-SEC-003
- **User Story References:** US-IAM-008, US-IAM-009
- **Related Business Rules:** BR-GLB-002, BR-GLB-009

**Rationale**

Ensure resource access reflects applicable stakeholder relationships and operational responsibilities.

**Conditions**

Resource access may depend on:

- Agency membership.
- Property management assignments.
- Property ownership associations.
- Tenancy participation.
- Contractor assignments.
- Communication participation.
- Explicit administrative permissions.
- Other approved business relationships.

Resource access must also respect applicable information-level restrictions.

Access to a business record does not automatically grant access to every related record, attachment or confidential attribute.

**Violation Handling**

Operations targeting resources outside the actor's authorised scope must be denied.

**Verification Criteria**

- Role permissions alone do not bypass resource restrictions.
- Stakeholders cannot access unrelated business resources.
- Related resources are evaluated according to their own access conditions.
- Collection results exclude resources outside the actor's authorised scope.

### BR-GLB-011 - Administrative Privilege Boundaries

**Rule Statement**

Administrative privileges must remain limited to their explicitly authorised organisational or platform scope.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Platform Administrator, Agency Administrator, Administrative Permission
- **Requirement References:** FR-IAM-007, FR-ADM-003, NFR-SEC-003
- **User Story References:** US-IAM-007, US-ADM-010
- **Related Business Rules:** BR-GLB-002, BR-GLB-009, BR-GLB-039

**Rationale**

Prevent administrative permissions from introducing unrestricted access or implicit business rule exceptions.

**Conditions**

Platform-level and agency-level administrative permissions must remain independently evaluated.

Administrative permissions do not automatically permit:

- Access to unrelated agency operational records.
- Violation of financial integrity constraints.
- Invalid lifecycle transitions.
- Unauthorised modification of historical records.
- Bypassing organisational isolation.
- Circumvention of applicable retention obligations.

**Verification Criteria**

- Agency administrators remain restricted to their authorised agencies.
- Platform administrators receive only explicitly authorised platform access.
- Administrative privileges do not bypass business invariants.
- Platform and agency permissions remain independently evaluated.

### BR-GLB-012 - Effective Access Revocation

**Rule Statement**

An actor must not retain access to a protected resource after the conditions authorising that access cease to be satisfied.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** User, Membership, Permission, Stakeholder Association, Business Resource
- **Requirement References:** FR-AGY-008, FR-IAM-009, NFR-SEC-003, NFR-SEC-007
- **User Story References:** US-AGY-008, US-IAM-009
- **Related Business Rules:** BR-GLB-009, BR-GLB-010

**Rationale**

Prevent continued access following changes to account eligibility, permissions or business relationships.

**Conditions**

Access eligibility must be reassessed following applicable:

- Account suspension.
- Agency suspension.
- Membership removal.
- Permission revocation.
- Role modification.
- Property manager reassignment.
- Stakeholder relationship termination.
- Contractor reassignment.

Subsequent protected operations must reflect the current authorisation conditions after the revocation becomes effective.

**Exceptions**

Explicitly authorised historical access may remain available where established by domain-specific business rules.

Historical access must not restore active operational permissions.

**Verification Criteria**

- Revoked permissions cannot authorise subsequent protected operations.
- Existing authenticated sessions do not bypass effective access revocation.
- Revocation within one agency does not automatically revoke unrelated valid agency access.
- Historical access is permitted only where explicitly authorised.

## 6. Temporal Representation and Effective Periods

### BR-GLB-013 - Temporal Information Representation

**Rule Statement**

Temporal business information must distinguish calendar dates from precise event timestamps.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Temporal Business Information
- **Requirement References:** DR-STO-004
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-014, BR-GLB-015

**Rationale**

Prevent inconsistent interpretation of contractual dates, operational deadlines and recorded events.

**Conditions**

Calendar dates shall represent business conditions that do not require a precise time of day.

Examples include:

- Rental agreement commencement dates.
- Rental charge due dates.
- Compliance document expiry dates.

Event timestamps shall represent precise occurrences.

Examples include:

- Record creation.
- Payment recording.
- Administrative activities.
- Maintenance status changes.
- Communication delivery events.

Precise event timestamps shall use a consistent UTC representation.

Calendar dates shall not be shifted through time zone conversion.

**Verification Criteria**

- Calendar dates retain their intended business date.
- Event timestamps represent unambiguous instants.
- Time zone conversion does not alter date-only business information.
- Historical event ordering remains consistent.

### BR-GLB-014 - Business Date Evaluation

**Rule Statement**

Date-dependent business conditions must be evaluated using the applicable business time zone rather than an arbitrary user device or server-local time zone.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Agency, Property, Business Date, Operational Deadline
- **Requirement References:** DR-STO-004
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-013, BR-GLB-015

**Rationale**

Ensure consistent evaluation of business dates, deadlines and effective periods.

**Conditions**

Date-dependent business conditions include:

- Tenancy commencement.
- Rental charge due dates.
- Overdue financial obligations.
- Inspection dates.
- Compliance deadlines.
- Effective-dated business changes.
- Date-based reporting periods.

The applicable business time zone must be explicitly established.

For the proposed Victorian MVP operating context, Australia/Melbourne is the candidate default business time zone.

The final time zone ownership policy shall be resolved before implementing date-dependent operations.

**Verification Criteria**

- Date-dependent operations use the applicable business time zone.
- Users in different device time zones receive consistent business outcomes.
- Daylight saving transitions do not introduce incorrect business date evaluations.
- Date boundaries are evaluated consistently.

### BR-GLB-015 - Effective Period Boundaries

**Rule Statement**

Effective periods must have explicitly defined start and end boundary semantics.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Effective-Dated Business Record, Business Relationship
- **Requirement References:** DR-STO-004, DR-VAL-004, FR-TEN-001
- **User Story References:** US-TEN-001
- **Related Business Rules:** BR-GLB-013, BR-GLB-016

**Rationale**

Prevent ambiguity when evaluating period overlap, adjacency and effective-date eligibility.

**Conditions**

The proposed canonical convention for internal effective periods is:

- The start boundary is inclusive.
- The end boundary is exclusive.
- A period is represented as `[start, end)`.
- An explicitly permitted open-ended period has no finite end boundary.

A business condition applies at an evaluation date when:

    start <= evaluation_date < end

For an open-ended period:

    start <= evaluation_date

Two finite periods overlap when:

    start_a < end_b AND start_b < end_a

Adjacent periods do not overlap under this convention.

Domain-specific rules must define how contractual inclusive end dates are translated into the canonical effective-period representation.

**Exceptions**

A domain may use alternative boundary semantics where explicitly required by the underlying business concept.

Such alternatives must be documented and must not introduce ambiguous cross-domain interpretation.

**Examples**

| Period A                 | Period B                 | Relationship |
|--------------------------|--------------------------|--------------|
| [2027-01-01, 2027-02-01) | [2027-02-01, 2027-03-01) | Adjacent     |
| [2027-01-01, 2027-02-01) | [2027-01-15, 2027-03-01) | Overlapping  |
| [2027-01-01, 2027-02-01) | [2027-03-01, 2027-04-01) | Separate     |

**Verification Criteria**

- The start boundary is included.
- The end boundary is excluded under the canonical convention.
- Adjacent periods are not classified as overlapping.
- Overlapping periods are correctly identified.
- Open-ended periods are evaluated consistently.
- Contractual date interpretation remains consistent with applicable domain rules.

### BR-GLB-016 - Effective Period Validity

**Rule Statement**

A finite effective period must have an end boundary later than its start boundary.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Effective-Dated Business Record, Business Relationship
- **Requirement References:** DR-VAL-003, DR-VAL-004
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-015

**Rationale**

Prevent invalid or empty effective periods.

**Conditions**

For canonical half-open periods:

    end > start

An absent end boundary is permitted only where the applicable domain-specific business rules support open-ended periods.

Instantaneous events and date-only observations are not represented as empty effective periods.

**Violation Handling**

Operations establishing invalid effective periods must be rejected.

**Verification Criteria**

- Periods with an end boundary later than the start are accepted.
- Periods with an end boundary earlier than the start are rejected.
- Empty effective periods are rejected.
- Open-ended periods are permitted only where explicitly supported.

### BR-GLB-017 - Effective-Dated Business Changes

**Rule Statement**

A future-effective business change must not alter current operational behaviour before its applicable effective date.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Conditional
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Effective-Dated Business Record, Business Relationship
- **Requirement References:** FR-TEN-004, FR-TEN-009, DR-RET-002
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-014, BR-GLB-015, BR-GLB-026

**Rationale**

Preserve accurate current and historical business conditions when future changes are established.

**Conditions**

The rule applies where a business capability supports effective-dated changes.

Examples include:

- Rental obligation changes.
- Rental agreement amendments.
- Ownership association changes.
- Management responsibility changes.

Current operational behaviour must reflect the business information effective at the applicable evaluation date.

Future-effective information may be displayed separately for authorised planning purposes.

Retrospective changes require explicitly defined domain-specific correction behaviour.

**Verification Criteria**

- Future-effective changes do not alter current operational conditions prematurely.
- Changes become applicable at their defined effective boundary.
- Historical evaluation uses the information applicable to the evaluated period.
- Retrospective changes are permitted only under explicitly defined correction rules.

## 7. Monetary Representation and Calculation

### BR-GLB-018 - Monetary Currency Representation

**Rule Statement**

Every monetary business value must have an unambiguous applicable currency.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Monetary Business Value, Financial Record
- **Requirement References:** DR-STO-003, DR-INT-005
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-019, BR-GLB-020

**Rationale**

Prevent ambiguous monetary interpretation and invalid financial aggregation.

**Conditions**

EstateCore's initial supported currency shall be Australian dollars (AUD).

Monetary values must not be combined across different currencies without explicitly supported conversion behaviour.

Multi-currency financial operations and currency conversion are not part of the established MVP.

**Verification Criteria**

- Monetary values have an unambiguous currency.
- MVP financial operations use AUD.
- Unsupported currency operations are rejected.
- Financial summaries do not combine incompatible currencies.

### BR-GLB-019 - Monetary Precision

**Rule Statement**

Final AUD monetary business values must be represented using exact monetary precision to two decimal places.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Monetary Business Value, Financial Record
- **Requirement References:** DR-STO-003, DR-INT-005
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-018, BR-GLB-020

**Rationale**

Prevent financial discrepancies caused by inconsistent monetary precision.

**Conditions**

Final monetary amounts shall be expressed in dollars and cents.

Intermediate calculation values may retain additional precision where necessary to produce accurate final monetary results.

The permitted numerical range shall be established during data design.

Whether a monetary value may be zero or negative shall be determined by its applicable domain-specific business rules.

**Verification Criteria**

- Final AUD monetary amounts retain exact cent-level precision.
- Monetary calculations do not introduce unintended representation discrepancies.
- Intermediate precision is retained where required.
- Unsupported monetary values are rejected according to applicable domain constraints.

### BR-GLB-020 - Monetary Rounding

**Rule Statement**

Monetary calculations must use an explicitly defined and consistently applied rounding convention.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Monetary Calculation, Financial Record
- **Requirement References:** DR-STO-003, DR-INT-005
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-018, BR-GLB-019

**Rationale**

Ensure reproducible monetary calculations and prevent inconsistent financial totals.

**Conditions**

The proposed default rounding convention for EstateCore is round-half-up to two decimal places.

Rounding shall occur at explicitly defined monetary calculation boundaries.

Intermediate values shall not be rounded prematurely where doing so would introduce unintended discrepancies.

Domain-specific calculation rules must identify:

- The applicable rounding boundary.
- Whether intermediate precision is retained.
- How residual rounding differences are handled.
- Whether contractual or regulatory obligations require alternative behaviour.

Financial reporting totals shall reconcile with authoritative recorded monetary amounts.

**Examples**

| Unrounded Amount | Rounded Amount |
|-----------------:|---------------:|
|          100.124 |         100.12 |
|          100.125 |         100.13 |
|          100.126 |         100.13 |
|         -100.125 |        -100.13 |

**Exceptions**

Alternative rounding behaviour may be used where explicitly established by an applicable contractual, regulatory or approved domain-specific rule.

**Verification Criteria**

- Equivalent calculations produce equivalent rounded results.
- Half-cent boundaries follow the applicable rounding convention.
- Intermediate calculations retain appropriate precision.
- Financial totals reconcile with authoritative monetary records.
- Alternative rounding conventions are used only where explicitly defined.

## 8. Operational Consistency

### BR-GLB-021 - Atomic Business Operations

**Rule Statement**

Business changes that collectively establish a single valid operational outcome must succeed or fail as a consistent unit.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Operation, Business Record
- **Requirement References:** NFR-REL-001, NFR-REL-004, DR-INT-004
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-022, BR-GLB-024

**Rationale**

Prevent partially completed operations from introducing inconsistent business states.

**Conditions**

The rule applies where multiple related business changes are required to preserve an applicable business invariant.

Examples include:

- Establishing an agency and its initial administrator membership.
- Recording related financial allocations.
- Applying financial reversals.
- Completing lifecycle transitions with required historical records.
- Applying administrative changes requiring audit accountability.

Independent external side effects may occur separately where their failure does not invalidate the committed business operation.

**Violation Handling**

Failed operations must preserve or restore a valid business state.

**Verification Criteria**

- Successful operations establish all required business changes.
- Failed operations do not leave partially completed mandatory changes.
- Related business invariants remain satisfied.
- External side-effect failures do not misrepresent the underlying operation outcome.

### BR-GLB-022 - Concurrent Business Operation Consistency

**Rule Statement**

Concurrent business operations must not violate applicable business invariants.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Operation, Business Record
- **Requirement References:** NFR-REL-002, DR-INT-004, DR-INT-005
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-007, BR-GLB-021, BR-GLB-023

**Rationale**

Ensure valid business outcomes when multiple actors or automated processes operate simultaneously.

**Conditions**

Concurrent operation consistency applies to all business invariants, including:

- Business record uniqueness.
- Minimum administrator requirements.
- Tenancy period exclusivity.
- Payment allocation limits.
- Financial reversal eligibility.
- Lifecycle transition eligibility.
- Duplicate financial charge prevention.
- Archival eligibility.

Where concurrent operations cannot all succeed without violating a business invariant, the conflicting operations must be rejected or otherwise resolved according to explicitly defined business behaviour.

**Verification Criteria**

- Concurrent operations cannot introduce prohibited duplicate records.
- Concurrent financial operations cannot exceed permitted allocation limits.
- Concurrent tenancy operations cannot establish prohibited overlapping periods.
- Concurrent lifecycle operations preserve valid resulting states.
- Rejected concurrent operations do not leave partial business changes.

### BR-GLB-023 - Duplicate Business Operation Prevention

**Rule Statement**

Repeated execution of the same identifiable business operation must not introduce unintended duplicate business consequences.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Operation, Business Event
- **Requirement References:** NFR-REL-003, NFR-REL-005
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-007, BR-GLB-022, BR-GLB-024

**Rationale**

Prevent unintended duplicate records and consequences caused by retries or repeated operation execution.

**Conditions**

The rule applies to operations designated as requiring duplicate execution protection.

Examples include:

- Scheduled rental charge generation.
- Financial transaction recording with an established operation identity.
- Payment integration event processing.
- Financial reversal processing.
- Automated notification generation.

The applicable domain-specific rules must establish how equivalent operation executions are identified.

Separate legitimate business operations must not be treated as duplicates solely because their descriptive information or monetary amounts are identical.

**Verification Criteria**

- Repeated execution of the same protected operation does not duplicate its business consequences.
- Distinct legitimate operations remain independently executable.
- Concurrent duplicate execution attempts preserve business consistency.
- Operation retries do not duplicate completed financial or operational effects.

### BR-GLB-024 - Successful Operation Consequences

**Rule Statement**

Business consequences representing successful completion of an operation must not become effective unless the corresponding operation has successfully completed.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Operation, Business Event, Notification
- **Requirement References:** NFR-REL-004, NFR-REL-005
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-021, BR-GLB-023, BR-GLB-033

**Rationale**

Prevent misleading notifications, historical information or derived operational outcomes.

**Conditions**

Successful operation consequences may include:

- Confirmation notifications.
- Derived balance changes.
- Occupancy changes.
- Lifecycle completion events.
- Successful administrative activity records.
- Operational reporting changes.

Failed operation attempts may be recorded separately where required for security, operational monitoring or audit purposes.

**Verification Criteria**

- Failed operations do not generate successful completion consequences.
- Successful operations establish their required business consequences.
- Failed operation attempts remain distinguishable from successful operations.
- Repeated processing does not introduce duplicate success consequences.

### BR-GLB-025 - Valid Lifecycle Transitions

**Rule Statement**

A business entity may transition between lifecycle states only where the transition is explicitly permitted and all applicable transition conditions are satisfied.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Lifecycle-Managed Business Entity
- **Requirement References:** DR-VAL-004, NFR-REL-001, NFR-REL-002
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-008, BR-GLB-009, BR-GLB-021

**Rationale**

Prevent invalid operational states and inconsistent lifecycle behaviour.

**Conditions**

Domain-specific lifecycle definitions must establish:

- Permitted lifecycle states.
- Initial states.
- Terminal states.
- Permitted transitions.
- Transition preconditions.
- Applicable authorisation.
- Transition consequences.
- Permitted reopening or restoration behaviour.

Direct modification of lifecycle information must not bypass applicable transition conditions.

**Violation Handling**

Invalid lifecycle transitions must be rejected without modifying the existing valid state.

**Verification Criteria**

- Explicitly permitted transitions succeed when all conditions are satisfied.
- Undefined transitions are rejected.
- Unauthorised transitions are rejected.
- Failed transitions preserve the previous valid state.
- Terminal states cannot be reopened unless explicitly permitted.

## 9. Historical Record Preservation

### BR-GLB-026 - Historical Business Record Preservation

**Rule Statement**

Business changes must not destroy historical information required to establish previous business conditions, obligations, transactions or operational outcomes.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Historical Business Record
- **Requirement References:** DR-RET-002, DR-AUD-002
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-017, BR-GLB-027, BR-GLB-032

**Rationale**

Maintain historical accountability and support accurate reconstruction of previous business conditions.

**Conditions**

Historical preservation applies where previous information is required for:

- Contractual history.
- Financial reconciliation.
- Ownership history.
- Management responsibility history.
- Tenancy history.
- Maintenance history.
- Compliance evidence.
- Administrative accountability.

The required preservation mechanism shall be determined during domain and data design.

Not every mutable descriptive attribute requires complete version history unless established by an applicable business rule or requirement.

**Verification Criteria**

- Required historical information remains available after business changes.
- Historical financial and contractual information is not silently overwritten.
- Historical records remain distinguishable from current operational information.
- Historical information remains subject to applicable access and retention restrictions.

### BR-GLB-027 - Historical Relationship Preservation

**Rule Statement**

Ending a business relationship must preserve its historical existence where that relationship is required for operational history, accountability or contractual interpretation.

**Attributes**

- **Category:** Historical
- **Enforcement:** Conditional
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Relationship, Stakeholder Association
- **Requirement References:** DR-RET-002, DR-AUD-002
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-012, BR-GLB-015, BR-GLB-026

**Rationale**

Preserve historical participation and responsibility without retaining inappropriate active access.

**Conditions**

The rule applies to relationships requiring historical preservation.

Examples include:

- Agency memberships.
- Property ownership associations.
- Property manager assignments.
- Tenancy participation.
- Contractor assignments.

Historical relationships must remain distinguishable from current active relationships.

Preserving a historical relationship does not independently preserve active operational permissions.

**Verification Criteria**

- Required relationship history remains available after termination.
- Historical relationships do not appear as active relationships.
- Terminated relationships do not independently authorise active operations.
- Historical relationship evaluation remains consistent with applicable effective periods.

### BR-GLB-028 - Record Lifecycle Metadata

**Rule Statement**

Business records must retain the lifecycle metadata necessary to establish their creation, applicable modification and relevant lifecycle events.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Record
- **Requirement References:** DR-AUD-001
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-013, BR-GLB-026, BR-GLB-033

**Rationale**

Support business record accountability and historical interpretation.

**Conditions**

Applicable lifecycle metadata may include:

- Creation timestamp.
- Last modification timestamp.
- Creating actor.
- Modifying actor.
- Archival timestamp.
- Lifecycle transition timestamp.
- Effective date.
- Relevant operation identity.

The required metadata shall be established according to the nature and significance of each business record type.

Creation metadata must not be replaced by ordinary record modification.

**Verification Criteria**

- Required creation metadata is established when records are created.
- Applicable modification metadata reflects subsequent changes.
- Creation metadata remains preserved during ordinary modifications.
- Relevant lifecycle events retain their applicable temporal information.

## 10. Record Archival, Retention and Deletion

### BR-GLB-029 - Operational Record Archival

**Rule Statement**

A business record may be archived only where archival is supported and all applicable archival eligibility conditions are satisfied.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Archivable Business Record
- **Requirement References:** DR-ARC-001, FR-PRP-003
- **User Story References:** US-PRP-003
- **Related Business Rules:** BR-GLB-025, BR-GLB-026, BR-GLB-031

**Rationale**

Remove records from active operational use without unnecessarily destroying required historical information.

**Conditions**

Archival eligibility must consider applicable:

- Lifecycle state.
- Active business relationships.
- Outstanding operational obligations.
- Financial dependencies.
- Contractual dependencies.
- Historical preservation requirements.
- Authorisation requirements.

Archived records must remain distinguishable from active operational records.

Archival must not implicitly terminate contractual obligations, cancel financial obligations or remove required historical relationships.

**Violation Handling**

Archival operations failing applicable eligibility conditions must be rejected.

**Verification Criteria**

- Eligible records may be archived by authorised actors.
- Records with prohibited active dependencies cannot be archived.
- Archived records remain available for authorised historical purposes.
- Archival does not implicitly remove outstanding business obligations.

### BR-GLB-030 - Archived Record Restoration

**Rule Statement**

An archived business record may be restored only where restoration is supported and the resulting operational state satisfies all applicable business rules.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Archivable Business Record
- **Requirement References:** DR-ARC-002, DR-INT-003, DR-INT-004
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-007, BR-GLB-025, BR-GLB-029

**Rationale**

Prevent restoration from introducing conflicting identities, invalid relationships or inappropriate operational access.

**Conditions**

Restoration must consider:

- Current uniqueness constraints.
- Current organisational ownership.
- Current relationship eligibility.
- Current lifecycle conditions.
- Current authorisation requirements.
- Existing active business records.

Restoration does not automatically reactivate previously terminated relationships, permissions or obligations.

The rule applies only where the associated restoration capability has been implemented.

**Verification Criteria**

- Eligible archived records may be restored.
- Restoration violating current business constraints is rejected.
- Restoration preserves required historical information.
- Previously revoked permissions are not automatically restored.

### BR-GLB-031 - Record Deletion Eligibility

**Rule Statement**

A business record may be permanently deleted only where deletion is explicitly permitted and does not violate applicable integrity, historical preservation or retention obligations.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Record
- **Requirement References:** DR-ARC-003, DR-INT-002, DR-RET-003
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-006, BR-GLB-026, BR-GLB-029, BR-GLB-032

**Rationale**

Prevent inappropriate destruction of operational, contractual, financial or historical information.

**Conditions**

Deletion eligibility must consider:

- Required business relationships.
- Active business obligations.
- Financial transaction history.
- Historical preservation requirements.
- Applicable retention periods.
- Applicable privacy obligations.
- Authorisation requirements.

Permanent deletion is not the default mechanism for ending a business relationship or removing a record from active operational use.

Draft or erroneous records may be eligible for deletion where explicitly permitted by the applicable domain rules.

**Violation Handling**

Deletion operations violating applicable conditions must be rejected.

**Verification Criteria**

- Records subject to mandatory preservation cannot be deleted prematurely.
- Deletion cannot leave prohibited orphaned records.
- Eligible records may be deleted only through authorised operations.
- Archival and permanent deletion remain distinct business operations.

### BR-GLB-032 - Record Retention and Disposal

**Rule Statement**

Business information must be retained and disposed of in accordance with its applicable approved retention policy and verified legal or contractual obligations.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Record, Historical Record, Personal Information
- **Requirement References:** DR-RET-001, DR-RET-003, DR-ARC-004, NFR-PRV-005
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-026, BR-GLB-031, BR-GLB-035

**Rationale**

Balance historical preservation, operational accountability and appropriate information disposal.

**Conditions**

Retention policies must identify where applicable:

- Information classification.
- Retention purpose.
- Retention commencement conditions.
- Applicable retention duration.
- Applicable preservation obligations.
- Disposal eligibility.
- Permitted disposal behaviour.
- Relevant authorisation requirements.

Information subject to an applicable preservation obligation must not be disposed of prematurely.

Information no longer required must be assessed for authorised disposal or de-identification according to the applicable policy.

Specific legal retention periods must be established through verified jurisdiction-specific sources.

**Verification Criteria**

- Applicable retention policies are identifiable.
- Information subject to mandatory retention is preserved.
- Premature disposal is prevented.
- Eligible information is disposed of according to approved policies.
- Disposal does not violate applicable business integrity requirements.

## 11. Audit Accountability and Information Protection

### BR-GLB-033 - Business Activity Accountability

**Rule Statement**

Business activities designated as requiring accountability must retain sufficient audit information to establish the responsible actor, affected resource, activity and outcome.

**Attributes**

- **Category:** Historical
- **Enforcement:** Conditional
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Activity, Actor, Audit Record
- **Requirement References:** NFR-SEC-008, DR-AUD-002, FR-ADM-005
- **User Story References:** US-ADM-013, US-ADM-014
- **Related Business Rules:** BR-GLB-024, BR-GLB-028, BR-GLB-034

**Rationale**

Support accountability for significant operational, financial, security and administrative activities.

**Conditions**

Activities requiring audit accountability may include:

- Administrative permission changes.
- Agency and user suspension.
- Membership removal.
- Financial adjustments.
- Significant contractual changes.
- Security-related activities.
- Other explicitly designated business operations.

Applicable audit information may include:

- Responsible user or automated actor.
- Activity type.
- Activity timestamp.
- Organisational context.
- Affected resource identity.
- Activity outcome.
- Relevant change information.
- Applicable reason or justification.

Audit information must not unnecessarily expose confidential information, authentication credentials or secrets.

**Verification Criteria**

- Designated activities produce the required audit information.
- Responsible actors and affected resources are identifiable.
- Successful and failed activities remain distinguishable.
- Automated activities retain an identifiable operational context.
- Audit information excludes prohibited sensitive values.

### BR-GLB-034 - Audit Record Integrity

**Rule Statement**

Audit records must be protected against unauthorised modification and deletion.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Audit Record
- **Requirement References:** NFR-SEC-008, DR-AUD-002, FR-ADM-005
- **User Story References:** US-ADM-016
- **Related Business Rules:** BR-GLB-026, BR-GLB-032, BR-GLB-033

**Rationale**

Preserve the reliability of historical accountability information.

**Conditions**

Ordinary business operations must not permit existing audit records to be silently modified or deleted.

Where an audit record requires correction or clarification, the original information must remain preserved and the correction must be separately identifiable.

Authorised retention and disposal processes may remove audit information where permitted by applicable retention policies.

Administrative privileges do not independently authorise modification of existing audit information.

**Verification Criteria**

- Ordinary users cannot modify existing audit records.
- Administrative privileges do not bypass audit integrity restrictions.
- Corrections remain distinguishable from original audit information.
- Audit record access remains appropriately restricted.
- Authorised disposal follows applicable retention policies.

### BR-GLB-035 - Personal Information Minimisation

**Rule Statement**

Personal information must be collected, retained and disclosed only to the extent necessary for an explicitly supported business purpose.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** User, Stakeholder, Personal Information
- **Requirement References:** NFR-PRV-001, NFR-PRV-002, NFR-PRV-005
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-010, BR-GLB-032, BR-GLB-033

**Rationale**

Reduce unnecessary exposure and retention of personal information.

**Conditions**

Personal information handling must consider:

- The applicable business purpose.
- Stakeholder responsibilities.
- Resource access eligibility.
- Information sensitivity.
- Applicable retention requirements.
- Applicable privacy obligations.

Access to operational records does not automatically authorise disclosure of all associated personal information.

Reports, communications, audit records and operational notifications must not disclose unnecessary personal information.

**Verification Criteria**

- Collected personal information has an identifiable business purpose.
- Unauthorised personal information disclosure is prevented.
- Operational records expose only appropriately authorised information.
- Personal information retention follows applicable policies.
- Audit and reporting information excludes unnecessary personal details.

## 12. Authoritative and Derived Business Information

### BR-GLB-036 - Authoritative Business Information

**Rule Statement**

Each business fact used to establish operational behaviour must have an explicitly identifiable authoritative source.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Record, Business Fact, Derived Information
- **Requirement References:** DR-INT-004, DR-INT-005
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-037, BR-GLB-038

**Rationale**

Prevent conflicting interpretations of operational and financial information.

**Conditions**

Authoritative source information must be established for business facts including:

- Property occupancy.
- Tenancy participation.
- Rental obligations.
- Outstanding rental balances.
- Payment settlement status.
- Maintenance completion.
- Compliance obligation status.
- Reporting totals.

Derived summaries and cached representations must not independently override their authoritative source information.

**Verification Criteria**

- Significant business facts have identifiable authoritative sources.
- Conflicting derived information does not override authoritative records.
- Operational calculations use their designated source information.
- Corrections are applied through authorised operations affecting the appropriate source.

### BR-GLB-037 - Derived Information Consistency

**Rule Statement**

Derived business information must remain consistent with its authoritative source information and applicable derivation rules.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Derived Information, Authoritative Business Record
- **Requirement References:** DR-INT-004, DR-INT-005, NFR-REL-005
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-020, BR-GLB-036, BR-GLB-038

**Rationale**

Ensure operational summaries and calculated business values accurately reflect underlying business records.

**Conditions**

Each derivation rule must identify:

- Authoritative source records.
- Applicable eligibility conditions.
- Calculation or evaluation method.
- Applicable evaluation date or period.
- Applicable rounding behaviour.
- Relevant exceptional conditions.
- Required consistency or freshness conditions.

Derived values must not be independently modified in a manner that contradicts their authoritative source records.

Historical reports or snapshots may represent earlier source information where their evaluation context is explicitly identified.

**Verification Criteria**

- Derived information matches its applicable source records.
- Source changes are reflected according to the applicable consistency conditions.
- Derived information cannot independently introduce contradictory business facts.
- Historical snapshots identify their applicable evaluation context.
- Financial summaries reconcile with authoritative financial records.

### BR-GLB-038 - Unavailable and Undefined Information

**Rule Statement**

Unavailable, unknown, undefined and inapplicable business information must remain distinguishable from valid zero values.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Derived Information, Report, Operational Summary
- **Requirement References:** DR-VAL-004, FR-RPT-006
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-036, BR-GLB-037

**Rationale**

Prevent misleading interpretation of incomplete or undefined business information.

**Conditions**

Business information may have the following distinct conditions:

| Condition      | Meaning                                                                 |
|----------------|-------------------------------------------------------------------------|
| Zero           | A valid evaluated numerical result equal to zero.                       |
| Unknown        | The underlying business value has not been established.                 |
| Unavailable    | Required source information cannot currently be retrieved or evaluated. |
| Undefined      | The applicable calculation does not produce a valid result.             |
| Not Applicable | The business value does not apply to the evaluated context.             |

Examples include:

- A valid outstanding rental balance of zero.
- An unknown property condition.
- An unavailable financial summary.
- An undefined occupancy rate where no eligible rental units exist.
- A reporting metric that does not apply to the selected business context.

**Verification Criteria**

- Valid zero values remain distinguishable from missing information.
- Undefined calculations do not produce misleading numerical results.
- Unavailable information is appropriately identified.
- Empty datasets are interpreted according to applicable domain-specific calculation rules.

## 13. Business Rule Exceptions

### BR-GLB-039 - Business Rule Exception Eligibility

**Rule Statement**

An exception to an applicable business rule may be exercised only where the exception is explicitly defined and all associated eligibility conditions are satisfied.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Business Rule, Business Operation, Authorised Actor
- **Requirement References:** NFR-SEC-003, DR-VAL-004
- **User Story References:** Cross-domain applicability
- **Related Business Rules:** BR-GLB-009, BR-GLB-011, BR-GLB-033

**Rationale**

Prevent undocumented exceptions from undermining business integrity or authorisation boundaries.

**Conditions**

An approved exception must establish:

- The applicable business rule.
- The permitted exception circumstances.
- Required authorisation.
- Permitted alternative behaviour.
- Applicable limitations.
- Required justification.
- Applicable audit information.

Exceptions must not violate non-waivable business invariants, applicable legal obligations or security requirements.

Administrative status does not independently establish exception eligibility.

**Violation Handling**

Operations attempting undocumented or unauthorised exceptions must be rejected.

**Verification Criteria**

- Explicitly permitted exceptions succeed only when their conditions are satisfied.
- Undocumented exceptions are rejected.
- Administrative privileges do not create implicit exceptions.
- Required exception justifications and audit information are preserved.

## 14. Shared Business Conventions

### 14.1 Organisational Context

Business operations involving agency-scoped information must establish an unambiguous organisational context.

A global user identity may participate in multiple organisational contexts through separately authorised relationships.

Each agency context remains independently evaluated.

Organisational context must not be inferred solely from a user's global identity.

### 14.2 Temporal Conventions

The proposed shared temporal conventions are summarised below.

| Temporal Concept         | Convention                                            |
|--------------------------|-------------------------------------------------------|
| Calendar Date            | Date-only business information.                       |
| Event Timestamp          | Unambiguous instant represented in UTC.               |
| Business Time Zone       | Explicitly established applicable business time zone. |
| MVP Default Time Zone    | Australia/Melbourne, subject to confirmation.         |
| Effective Start Boundary | Inclusive.                                            |
| Effective End Boundary   | Exclusive under the canonical period convention.      |
| Open-Ended Period        | Permitted only where explicitly supported.            |
| Period Adjacency         | Adjacent periods do not overlap.                      |
| Future-Effective Change  | Applies from its established effective boundary.      |

Contractual and regulatory date interpretation must remain consistent with applicable verified obligations.

### 14.3 Monetary Conventions

The proposed shared monetary conventions are summarised below.

| Monetary Concept         | Convention                                        |
|--------------------------|---------------------------------------------------|
| Supported Currency       | AUD.                                              |
| Final Monetary Precision | Two decimal places.                               |
| Intermediate Precision   | Sufficient precision to avoid premature rounding. |
| Default Rounding         | Round-half-up, subject to confirmation.           |
| Rounding Boundary        | Defined by the applicable calculation rule.       |
| Negative Values          | Permitted only where explicitly supported.        |
| Zero Values              | Permitted according to applicable domain rules.   |
| Currency Conversion      | Outside the established MVP scope.                |
| Financial Reconciliation | Based on authoritative recorded monetary values.  |

### 14.4 Operational Conventions

The following conventions apply across functional domains:

- Protected business operations require applicable authorisation.
- Business invariants remain enforceable during concurrent operations.
- Related mandatory business changes succeed or fail consistently.
- Invalid operations preserve existing valid business information.
- Successful operation consequences reflect completed business operations.
- Duplicate operation protection applies where explicitly required.
- Administrative privileges do not bypass business invariants.
- Historical information remains subject to applicable access restrictions.

## 15. Domain Applicability

Cross-domain business rules apply according to their defined conditions rather than uniformly to every business entity.

| Rule Group                                      | Primary Applicability                                                                             |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Organisational Ownership and Isolation          | All agency-scoped functional domains.                                                             |
| Business Entity Identity and Integrity          | All persistent business domains.                                                                  |
| Authorisation and Resource Access               | All protected business operations.                                                                |
| Temporal Representation and Effective Periods   | All domains containing dates, timestamps or effective-dated relationships.                        |
| Monetary Representation and Calculation         | Tenancy Management, Financial Management, Reporting and Analytics, and other monetary operations. |
| Operational Consistency                         | All business-changing operations.                                                                 |
| Historical Record Preservation                  | All domains requiring operational or historical accountability.                                   |
| Record Archival, Retention and Deletion         | All applicable persistent business records.                                                       |
| Audit Accountability and Information Protection | All designated accountable activities and protected information.                                  |
| Authoritative and Derived Business Information  | All applicable operational calculations and reporting capabilities.                               |
| Business Rule Exceptions                        | All explicitly supported business rule exceptions.                                                |

Domain-specific business rule documents shall identify relevant cross-domain rules.

## 16. Requirement Traceability

| Business Rule | Requirement References                           |
|---------------|--------------------------------------------------|
| BR-GLB-001    | FR-AGY-009, DR-ISO-001                           |
| BR-GLB-002    | FR-AGY-009, FR-IAM-009, NFR-SEC-004              |
| BR-GLB-003    | FR-AGY-009, DR-ISO-002, DR-INT-004               |
| BR-GLB-004    | DR-ISO-003, FR-ADM-003                           |
| BR-GLB-005    | DR-INT-001, DR-INT-003                           |
| BR-GLB-006    | DR-INT-002, DR-INT-004                           |
| BR-GLB-007    | DR-INT-003, NFR-REL-002                          |
| BR-GLB-008    | DR-VAL-001, DR-VAL-002, DR-VAL-003, DR-VAL-004   |
| BR-GLB-009    | FR-IAM-007, FR-IAM-009, NFR-SEC-003              |
| BR-GLB-010    | FR-IAM-008, FR-IAM-009, NFR-SEC-003              |
| BR-GLB-011    | FR-IAM-007, FR-ADM-003, NFR-SEC-003              |
| BR-GLB-012    | FR-AGY-008, FR-IAM-009, NFR-SEC-003, NFR-SEC-007 |
| BR-GLB-013    | DR-STO-004                                       |
| BR-GLB-014    | DR-STO-004                                       |
| BR-GLB-015    | DR-STO-004, DR-VAL-004, FR-TEN-001               |
| BR-GLB-016    | DR-VAL-003, DR-VAL-004                           |
| BR-GLB-017    | FR-TEN-004, FR-TEN-009, DR-RET-002               |
| BR-GLB-018    | DR-STO-003, DR-INT-005                           |
| BR-GLB-019    | DR-STO-003, DR-INT-005                           |
| BR-GLB-020    | DR-STO-003, DR-INT-005                           |
| BR-GLB-021    | NFR-REL-001, NFR-REL-004, DR-INT-004             |
| BR-GLB-022    | NFR-REL-002, DR-INT-004, DR-INT-005              |
| BR-GLB-023    | NFR-REL-003, NFR-REL-005                         |
| BR-GLB-024    | NFR-REL-004, NFR-REL-005                         |
| BR-GLB-025    | DR-VAL-004, NFR-REL-001, NFR-REL-002             |
| BR-GLB-026    | DR-RET-002, DR-AUD-002                           |
| BR-GLB-027    | DR-RET-002, DR-AUD-002                           |
| BR-GLB-028    | DR-AUD-001                                       |
| BR-GLB-029    | DR-ARC-001, FR-PRP-003                           |
| BR-GLB-030    | DR-ARC-002, DR-INT-003, DR-INT-004               |
| BR-GLB-031    | DR-ARC-003, DR-INT-002, DR-RET-003               |
| BR-GLB-032    | DR-RET-001, DR-RET-003, DR-ARC-004, NFR-PRV-005  |
| BR-GLB-033    | NFR-SEC-008, DR-AUD-002, FR-ADM-005              |
| BR-GLB-034    | NFR-SEC-008, DR-AUD-002, FR-ADM-005              |
| BR-GLB-035    | NFR-PRV-001, NFR-PRV-002, NFR-PRV-005            |
| BR-GLB-036    | DR-INT-004, DR-INT-005                           |
| BR-GLB-037    | DR-INT-004, DR-INT-005, NFR-REL-005              |
| BR-GLB-038    | DR-VAL-004, FR-RPT-006                           |
| BR-GLB-039    | NFR-SEC-003, DR-VAL-004                          |

Detailed user story relationships shall be established progressively through the applicable domain-specific business rule documents.

Cross-domain applicability does not imply that every rule applies to every user story.

## 17. Unresolved Business Decisions

The following decisions require confirmation before the associated business behaviour is treated as approved.

| Identifier | Decision                                     | Related Business Rules             | Proposed Direction                                                                                                                          | Status     |
|------------|----------------------------------------------|------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|------------|
| BD-GLB-001 | Business time zone ownership                 | BR-GLB-014                         | Use Australia/Melbourne for the initial Victorian operating context and evaluate whether future support requires property-level time zones. | Proposed   |
| BD-GLB-002 | Canonical effective-period representation    | BR-GLB-015, BR-GLB-016             | Use inclusive start and exclusive end boundaries for internal effective periods.                                                            | Proposed   |
| BD-GLB-003 | Monetary rounding convention                 | BR-GLB-019, BR-GLB-020             | Use round-half-up to two decimal places unless an applicable domain rule requires otherwise.                                                | Proposed   |
| BD-GLB-004 | Record retention schedules                   | BR-GLB-026, BR-GLB-031, BR-GLB-032 | Establish retention policies by record classification using verified applicable obligations.                                                | Unresolved |
| BD-GLB-005 | Historical access eligibility                | BR-GLB-012, BR-GLB-027             | Define historical stakeholder access independently from active operational permissions.                                                     | Unresolved |
| BD-GLB-006 | Business activity audit coverage             | BR-GLB-033, BR-GLB-034             | Establish domain-specific auditable activity catalogues and required audit information.                                                     | Unresolved |
| BD-GLB-007 | Retrospective business changes               | BR-GLB-017, BR-GLB-026             | Permit retrospective corrections only through explicitly defined and accountable domain operations.                                         | Unresolved |
| BD-GLB-008 | Derived information consistency requirements | BR-GLB-036, BR-GLB-037             | Establish required freshness and consistency conditions for each derived business value.                                                    | Unresolved |

Proposed decisions must be reviewed before approval.

Unresolved decisions shall be refined through subsequent domain-specific business rule documentation, domain modelling and applicable regulatory review.

Decisions affecting mandatory MVP functionality must be resolved before the affected functionality is accepted for release.

## 18. Verification Summary

Cross-domain business rule verification shall establish that:

- Organisational ownership remains unambiguous.
- Agency data isolation is consistently enforced.
- Invalid cross-organisational relationships are prevented.
- Business identities and relationships remain valid.
- Applicable uniqueness constraints are enforced.
- Business operations remain subject to authorisation.
- Resource-level access restrictions remain enforceable.
- Access revocation is effective.
- Temporal information is consistently interpreted.
- Effective periods remain valid.
- Monetary values retain appropriate precision.
- Financial calculations apply consistent rounding.
- Concurrent operations preserve business invariants.
- Failed operations do not introduce inconsistent states.
- Duplicate operations do not introduce unintended consequences.
- Lifecycle transitions remain valid.
- Required historical information is preserved.
- Archival and deletion respect applicable eligibility conditions.
- Retention and disposal obligations are enforced.
- Designated business activities remain accountable.
- Audit records remain protected.
- Personal information is appropriately restricted.
- Derived information remains consistent with authoritative records.
- Undefined and unavailable values remain distinguishable from valid zero values.
- Business rule exceptions remain explicitly controlled.

Detailed verification activities shall be established during subsequent testing and implementation activities.

## 19. Specification Maintenance

Cross-domain business rules shall be maintained consistently with:

- Established project scope.
- System requirements.
- Domain-specific business rules.
- Epics, features and user stories.
- Domain and data models.
- System architecture.
- Security design.
- Implementation artefacts.
- Verification evidence.

Changes to cross-domain business rules shall be assessed for their impact across all applicable functional domains.

Domain-specific rules shall reference the applicable cross-domain rule identifiers rather than unnecessarily duplicate shared business behaviour.

Changes shall follow the business rule change management conventions established in the [Business Rules Specification](README.md).
