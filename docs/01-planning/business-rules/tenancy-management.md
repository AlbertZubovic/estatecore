# Tenancy Management Business Rules

[Business Rules Specification](README.md) | [Cross-Domain Business Rules](cross-domain.md) | [Functional Requirements](../requirements/functional/tenancy-management.md) | [Epics, Features and User Stories](../user-stories/tenancy-management.md)

## 1. Introduction

### 1.1 Purpose

This document establishes the business rules governing tenancy creation, tenancy information management, tenant associations, rental agreements, tenancy commencement, renewal, termination, rental obligations, tenancy documentation and historical tenancy information within EstateCore.

The purpose of these rules is to maintain consistent contractual relationships between managed rental units and participating tenants throughout their operational lifecycles.

Tenancy Management establishes the contractual foundation upon which rental charge generation, payment allocation, occupancy tracking, stakeholder access and property-related operational activities depend.

### 1.2 Scope

This specification establishes business rules governing:

- Tenancy identity and organisational ownership.
- Tenancy creation authority and eligibility.
- Tenancy period validity.
- Fixed-term and periodic tenancy representation.
- Overlapping tenancy prevention.
- Concurrent tenancy operations.
- Tenancy information management.
- Tenant association management.
- Multiple tenant participation.
- Tenant association effective periods.
- Rental agreement management.
- Contractual amendment management.
- Tenancy lifecycle states and transitions.
- Tenancy commencement.
- Tenancy renewal.
- Tenancy expiration.
- Tenancy termination and cancellation.
- Rental obligation management.
- Rental obligation effective periods.
- Financial obligation continuity.
- Tenancy-derived resource access.
- Tenancy documentation management.
- Historical tenancy preservation.
- Tenancy management activity accountability.

These rules primarily support Minimum Viable Product (MVP) functionality.

### 1.3 Associated Epic

- **Epic Identifier:** EP-TEN
- **Epic Name:** Tenancy Management
- **Epic Specification:** [Tenancy Management](../user-stories/tenancy-management.md)

### 1.4 Associated Personas

| Persona Identifier | Persona                | Relationship                                                                                                                   |
|--------------------|------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| PER-AGY            | Agency Administrator   | Oversees tenancy management and contractual administration.                                                                    |
| PER-MGR            | Property Manager       | Establishes and manages tenancies for authorised properties.                                                                   |
| PER-TEN            | Tenant                 | Participates in rental agreements and associated rental obligations.                                                           |
| PER-OWN            | Property Owner         | Accesses authorised tenancy information concerning associated properties.                                                      |
| PER-CON            | Contractor             | Accesses limited tenancy-related information where necessary for authorised maintenance activities.                            |
| PER-PLA            | Platform Administrator | Performs explicitly authorised platform administrative operations without automatically receiving unrestricted tenancy access. |

### 1.5 References

| Reference                                                                               | Description                                                            |
|-----------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| [Project Scope](../scope.md)                                                            | Establishes tenancy management boundaries.                             |
| [Tenancy Management Requirements](../requirements/functional/tenancy-management.md)     | Establishes applicable functional requirements.                        |
| [Property Management Requirements](../requirements/functional/property-management.md)   | Establishes property and rental unit relationships.                    |
| [Financial Management Requirements](../requirements/functional/financial-management.md) | Establishes rental charge and payment management requirements.         |
| [Non-Functional Requirements](../requirements/non-functional.md)                        | Establishes security, reliability and privacy requirements.            |
| [Data Requirements](../requirements/data.md)                                            | Establishes data integrity and historical preservation requirements.   |
| [Tenancy Management Epic](../user-stories/tenancy-management.md)                        | Establishes associated features, user stories and acceptance criteria. |
| [User Roles and Personas](../user-stories/personas.md)                                  | Establishes stakeholder responsibilities and access boundaries.        |
| [Cross-Domain Business Rules](cross-domain.md)                                          | Establishes shared business invariants.                                |
| [User and Access Management Business Rules](user-access-management.md)                  | Establishes identity and authorisation policies.                       |
| [Agency Management Business Rules](agency-management.md)                                | Establishes organisational ownership and membership policies.          |
| [Property Management Business Rules](property-management.md)                            | Establishes rental unit eligibility and occupancy policies.            |
| [Business Rule Conventions](README.md#2-business-rule-conventions)                      | Establishes business rule documentation conventions.                   |

### 1.6 Regulatory Considerations

EstateCore represents recorded tenancy relationships and operational rental management activities.

The system must not independently determine the legal validity of a rental agreement, termination notice, rent increase or other regulated tenancy activity.

Applicable jurisdiction-specific requirements must be reviewed before introducing automated regulatory enforcement.

Internal lifecycle states and operational eligibility rules must not be interpreted as independent legal determinations.

## 2. Business Rule Catalogue

| Identifier | Business Rule                                | Category      | Enforcement | Release |
|------------|----------------------------------------------|---------------|-------------|---------|
| BR-TEN-001 | Independent Tenancy Identity                 | Structural    | Mandatory   | MVP     |
| BR-TEN-002 | Tenancy Rental Unit Relationship             | Structural    | Mandatory   | MVP     |
| BR-TEN-003 | Tenancy Organisational Ownership             | Structural    | Mandatory   | MVP     |
| BR-TEN-004 | Tenancy Creation Authority                   | Authorisation | Mandatory   | MVP     |
| BR-TEN-005 | Tenancy Creation Eligibility                 | Constraint    | Mandatory   | MVP     |
| BR-TEN-006 | Tenancy Information Validity                 | Constraint    | Mandatory   | MVP     |
| BR-TEN-007 | Tenancy Type Classification                  | Structural    | Mandatory   | MVP     |
| BR-TEN-008 | Tenancy Period Validity                      | Temporal      | Mandatory   | MVP     |
| BR-TEN-009 | Tenancy Period Boundary Convention           | Temporal      | Mandatory   | MVP     |
| BR-TEN-010 | Committed Tenancy Period Exclusivity         | Constraint    | Mandatory   | MVP     |
| BR-TEN-011 | Draft Tenancy Period Treatment               | Operational   | Mandatory   | MVP     |
| BR-TEN-012 | Open-Ended Tenancy Period Treatment          | Temporal      | Mandatory   | MVP     |
| BR-TEN-013 | Concurrent Tenancy Period Integrity          | Constraint    | Mandatory   | MVP     |
| BR-TEN-014 | Tenancy Information Management Authority     | Authorisation | Mandatory   | MVP     |
| BR-TEN-015 | Protected Tenancy Attributes                 | Authorisation | Mandatory   | MVP     |
| BR-TEN-016 | Tenancy Modification Consistency             | Constraint    | Mandatory   | MVP     |
| BR-TEN-017 | Explicit Tenant Association                  | Structural    | Mandatory   | MVP     |
| BR-TEN-018 | Tenant Association Eligibility               | Constraint    | Mandatory   | MVP     |
| BR-TEN-019 | Tenant Association Management Authority      | Authorisation | Mandatory   | MVP     |
| BR-TEN-020 | Multiple Tenant Participation                | Structural    | Mandatory   | MVP     |
| BR-TEN-021 | Minimum Tenant Participation                 | Constraint    | Mandatory   | MVP     |
| BR-TEN-022 | Tenant Association Effective Periods         | Temporal      | Mandatory   | MVP     |
| BR-TEN-023 | Tenant Association Uniqueness                | Constraint    | Mandatory   | MVP     |
| BR-TEN-024 | Tenant Association Change Consistency        | Operational   | Mandatory   | MVP     |
| BR-TEN-025 | Historical Tenant Association Preservation   | Historical    | Mandatory   | MVP     |
| BR-TEN-026 | Rental Agreement Association                 | Structural    | Mandatory   | MVP     |
| BR-TEN-027 | Rental Agreement Information Validity        | Constraint    | Mandatory   | MVP     |
| BR-TEN-028 | Rental Agreement Version Integrity           | Historical    | Mandatory   | MVP     |
| BR-TEN-029 | Rental Agreement Amendment Authority         | Authorisation | Mandatory   | MVP     |
| BR-TEN-030 | Rental Agreement Amendment Effective Periods | Temporal      | Mandatory   | MVP     |
| BR-TEN-031 | Contractual Amendment Consistency            | Operational   | Mandatory   | MVP     |
| BR-TEN-032 | Tenancy Lifecycle State Validity             | Lifecycle     | Mandatory   | MVP     |
| BR-TEN-033 | Tenancy Lifecycle Transition Authority       | Authorisation | Mandatory   | MVP     |
| BR-TEN-034 | Tenancy Commitment Eligibility               | Lifecycle     | Mandatory   | MVP     |
| BR-TEN-035 | Tenancy Commencement Eligibility             | Lifecycle     | Mandatory   | MVP     |
| BR-TEN-036 | Tenancy Commencement Consequences            | Operational   | Mandatory   | MVP     |
| BR-TEN-037 | Tenancy Renewal Eligibility                  | Lifecycle     | Mandatory   | MVP     |
| BR-TEN-038 | Tenancy Renewal Period Consistency           | Temporal      | Mandatory   | MVP     |
| BR-TEN-039 | Tenancy Renewal Consequences                 | Operational   | Mandatory   | MVP     |
| BR-TEN-040 | Periodic Tenancy Continuation                | Lifecycle     | Mandatory   | MVP     |
| BR-TEN-041 | Tenancy Expiration Eligibility               | Lifecycle     | Mandatory   | MVP     |
| BR-TEN-042 | Tenancy Termination Authority                | Authorisation | Mandatory   | MVP     |
| BR-TEN-043 | Tenancy Termination Eligibility              | Lifecycle     | Mandatory   | MVP     |
| BR-TEN-044 | Tenancy Termination Effective Boundary       | Temporal      | Mandatory   | MVP     |
| BR-TEN-045 | Tenancy Termination Consequences             | Operational   | Mandatory   | MVP     |
| BR-TEN-046 | Tenancy Cancellation Eligibility             | Lifecycle     | Mandatory   | MVP     |
| BR-TEN-047 | Terminal Tenancy State Protection            | Lifecycle     | Mandatory   | MVP     |
| BR-TEN-048 | Tenancy Status Determination                 | Operational   | Mandatory   | MVP     |
| BR-TEN-049 | Rental Obligation Association                | Structural    | Mandatory   | MVP     |
| BR-TEN-050 | Rental Obligation Information Validity       | Constraint    | Mandatory   | MVP     |
| BR-TEN-051 | Rental Obligation Frequency Validity         | Constraint    | Mandatory   | MVP     |
| BR-TEN-052 | Rental Obligation Effective Periods          | Temporal      | Mandatory   | MVP     |
| BR-TEN-053 | Rental Obligation Period Exclusivity         | Constraint    | Mandatory   | MVP     |
| BR-TEN-054 | Rental Obligation Amendment Consistency      | Operational   | Mandatory   | MVP     |
| BR-TEN-055 | Rental Charge Generation Eligibility         | Operational   | Mandatory   | MVP     |
| BR-TEN-056 | Financial Obligation Continuity              | Historical    | Mandatory   | MVP     |
| BR-TEN-057 | Tenancy-Derived Resource Access              | Authorisation | Mandatory   | MVP     |
| BR-TEN-058 | Tenancy Access Revocation                    | Authorisation | Mandatory   | MVP     |
| BR-TEN-059 | Tenancy Document Association                 | Structural    | Conditional | MVP     |
| BR-TEN-060 | Tenancy Document Access Restrictions         | Authorisation | Conditional | MVP     |
| BR-TEN-061 | Tenancy Document Historical Preservation     | Historical    | Conditional | MVP     |
| BR-TEN-062 | Historical Tenancy Record Preservation       | Historical    | Mandatory   | MVP     |
| BR-TEN-063 | Tenancy Management Activity Accountability   | Historical    | Mandatory   | MVP     |
| BR-TEN-064 | Tenancy Record Disposal Eligibility          | Constraint    | Mandatory   | MVP     |

## 3. Tenancy Identity and Creation

### BR-TEN-001 - Independent Tenancy Identity

**Rule Statement**

Every tenancy must possess a unique and stable operational identity independent of its participating tenants, rental agreement terms, rental amount and lifecycle state.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy
- **Requirement References:** FR-TEN-001, DR-INT-001
- **User Story References:** US-TEN-001
- **Related Business Rules:** BR-TEN-002, BR-TEN-003

**Rationale**

Maintain consistent tenancy identification throughout contractual and operational changes.

**Conditions**

Tenancy identity must remain stable throughout:

- Tenant association changes.
- Rental agreement amendments.
- Rental obligation changes.
- Tenancy commencement.
- Tenancy renewal represented as an extension.
- Tenancy termination.
- Tenancy expiration.

A successor tenancy established through a renewal operation must possess its own identity and an identifiable relationship with its predecessor.

**Verification Criteria**

- Every tenancy possesses a unique identifier.
- Tenant association changes preserve tenancy identity.
- Rental obligation changes preserve tenancy identity.
- Lifecycle transitions preserve tenancy identity.
- Successor tenancies remain independently identifiable.

### BR-TEN-002 - Tenancy Rental Unit Relationship

**Rule Statement**

Every tenancy must reference exactly one identifiable rental unit.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Tenancy
- **Requirement References:** FR-TEN-001, FR-PRP-004, DR-INT-004
- **User Story References:** US-TEN-001
- **Related Business Rules:** BR-PRP-016, BR-TEN-003

**Rationale**

Establish an unambiguous relationship between contractual occupation and an independently rentable space.

**Conditions**

A rental unit may possess multiple tenancies over time.

A tenancy must not reference multiple rental units under the proposed MVP model.

A tenancy must not exist without a valid rental unit relationship.

Ordinary tenancy modification must not transfer a committed tenancy to another rental unit.

Relocation to another rental unit requires an explicitly supported contractual operation or establishment of a separate tenancy.

**Verification Criteria**

- Every tenancy references exactly one rental unit.
- Rental units may possess multiple non-overlapping tenancies.
- Invalid rental unit relationships are rejected.
- Committed tenancies cannot be transferred through ordinary modification.

### BR-TEN-003 - Tenancy Organisational Ownership

**Rule Statement**

Every tenancy must belong to the same agency as its associated rental unit and parent property.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Property, Rental Unit, Tenancy
- **Requirement References:** FR-TEN-001, FR-AGY-009, DR-ISO-001, DR-ISO-002
- **User Story References:** US-TEN-001
- **Related Business Rules:** BR-PRP-002, BR-PRP-016

**Rationale**

Preserve organisational isolation throughout tenancy-related operational relationships.

**Conditions**

Tenancy organisational ownership must resolve through its associated rental unit and property.

Associated tenant relationships, rental agreements, rental obligations and tenancy documents must preserve consistent organisational scope.

Ordinary tenancy operations must not transfer organisational ownership.

A tenant participating in tenancies managed by different agencies must not cause those agencies' operational records to become accessible to one another.

**Verification Criteria**

- Every tenancy possesses identifiable organisational ownership.
- Cross-agency tenancy relationships are rejected.
- Dependent tenancy records preserve organisational consistency.
- Shared tenant identities do not compromise agency isolation.

### BR-TEN-004 - Tenancy Creation Authority

**Rule Statement**

A tenancy may be established only by an actor possessing applicable tenancy creation authority within an eligible agency.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Rental Unit, Tenancy, User
- **Requirement References:** FR-TEN-001, FR-IAM-007, FR-IAM-009
- **User Story References:** US-TEN-001
- **Related Business Rules:** BR-TEN-003, BR-TEN-005

**Rationale**

Prevent unauthorised establishment of contractual and operational tenancy relationships.

**Conditions**

Tenancy creation requires:

- An eligible authenticated actor.
- An eligible agency context.
- Applicable tenancy creation permission.
- Authorised access to the target rental unit.
- Valid tenancy information.

Property ownership must not independently grant tenancy creation authority.

Tenant registration must not independently establish a tenancy.

**Verification Criteria**

- Authorised staff may establish tenancies.
- Unauthorised creation is rejected.
- Cross-agency creation is rejected.
- External stakeholder associations do not independently grant tenancy creation authority.

### BR-TEN-005 - Tenancy Creation Eligibility

**Rule Statement**

A tenancy may be established only where its associated rental unit satisfies applicable property, organisational and contractual eligibility requirements.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Property, Rental Unit, Tenancy
- **Requirement References:** FR-TEN-001, FR-PRP-004, DR-INT-004
- **User Story References:** US-TEN-001
- **Related Business Rules:** BR-PRP-022, BR-TEN-010

**Rationale**

Prevent establishment of tenancies against ineligible operational resources.

**Conditions**

Tenancy creation requires:

- An eligible agency.
- An active parent property.
- An active rental unit.
- Valid mandatory tenancy information.
- Satisfaction of applicable lifecycle-specific prerequisites.

Draft tenancy creation may precede completion of all contractual prerequisites.

Commitment must satisfy all applicable tenant participation, rental agreement, rental obligation and period exclusivity requirements.

An occupied rental unit may receive a future non-overlapping tenancy where applicable business rules permit it.

**Verification Criteria**

- Eligible rental units may receive tenancies.
- Archived properties and rental units cannot receive ordinary new tenancies.
- Draft creation does not bypass commitment restrictions.
- Future tenancy eligibility is evaluated against the requested period.

### BR-TEN-006 - Tenancy Information Validity

**Rule Statement**

Every tenancy must contain valid information appropriate to its current lifecycle state.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy
- **Requirement References:** FR-TEN-001, FR-TEN-002, DR-VAL-001, DR-VAL-004
- **User Story References:** US-TEN-001, US-TEN-002
- **Related Business Rules:** BR-TEN-007, BR-TEN-008, BR-TEN-034

**Rationale**

Prevent incomplete or contradictory tenancy records from participating in committed operational activity.

**Conditions**

Tenancy information may include:

- Associated rental unit.
- Tenancy type.
- Proposed or effective commencement date.
- Applicable ending date.
- Participating tenants.
- Rental agreement information.
- Rental obligation information.
- Lifecycle state.
- Required operational metadata.

Draft tenancies may contain incomplete contractual information.

Committed tenancies must satisfy all mandatory contractual information requirements.

The exact mandatory attributes shall be established during domain and data design.

**Verification Criteria**

- Valid tenancy information is accepted.
- Invalid attribute values are rejected.
- Incomplete drafts remain distinguishable from committed tenancies.
- Incomplete contractual information prevents commitment.

## 4. Tenancy Period Management

### BR-TEN-007 - Tenancy Type Classification

**Rule Statement**

Every committed tenancy must possess an explicitly supported tenancy type that determines its applicable period and continuation rules.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement
- **Requirement References:** FR-TEN-001, FR-TEN-004
- **User Story References:** US-TEN-001, US-TEN-004
- **Related Business Rules:** BR-TEN-008, BR-TEN-012

**Rationale**

Distinguish tenancies with predetermined contractual periods from tenancies with open-ended continuation.

**Conditions**

The proposed tenancy types are:

- Fixed-Term.
- Periodic.

A fixed-term tenancy possesses an agreed contractual commencement and ending boundary.

A periodic tenancy may possess an open-ended contractual period.

Tenancy type must remain independent of lifecycle state.

Changing tenancy type requires an authorised contractual operation.

The exact MVP support for periodic tenancy continuation requires approval.

**Verification Criteria**

- Supported tenancy types are accepted.
- Unsupported tenancy types are rejected.
- Fixed-term and periodic period requirements remain distinguishable.
- Tenancy type changes cannot bypass contractual amendment rules.

### BR-TEN-008 - Tenancy Period Validity

**Rule Statement**

Every committed tenancy must possess a valid contractual period consistent with its tenancy type and applicable contractual information.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy
- **Requirement References:** FR-TEN-001, DR-STO-004, DR-VAL-004
- **User Story References:** US-TEN-001
- **Related Business Rules:** BR-TEN-007, BR-TEN-009

**Rationale**

Prevent invalid contractual periods and ambiguous occupancy determination.

**Conditions**

Every committed tenancy must possess a commencement date.

A fixed-term tenancy must possess a contractual ending boundary.

Where an ending boundary exists, it must follow the commencement boundary.

A periodic tenancy may possess an absent ending boundary.

The proposed internal date representation uses date-only contractual boundaries.

Historical tenancy entry must follow an explicitly authorised historical recording policy.

**Verification Criteria**

- Valid fixed-term periods are accepted.
- Invalid date ordering is rejected.
- Fixed-term tenancies cannot omit their required ending boundary.
- Open-ended periods are supported where applicable.
- Historical entry remains subject to approved restrictions.

### BR-TEN-009 - Tenancy Period Boundary Convention

**Rule Statement**

Tenancy periods must use a consistent boundary convention for overlap prevention, occupancy determination and rental obligation calculations.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation
- **Requirement References:** FR-TEN-001, FR-TEN-009, DR-STO-004
- **User Story References:** US-TEN-001, US-TEN-009
- **Related Business Rules:** BR-TEN-008, BR-TEN-010

**Rationale**

Eliminate ambiguity when one tenancy ends and another begins.

**Conditions**

The proposed internal tenancy period convention uses half-open intervals:

    [Commencement Date, Ending Boundary)

The commencement date is inclusive.

The ending boundary is exclusive.

A tenancy is temporally effective on a date when:

    Commencement Date <= Evaluation Date
    AND
    (
        Ending Boundary is absent
        OR Evaluation Date < Ending Boundary
    )

Where a rental agreement specifies an inclusive final occupation date, that date must be translated consistently into the internal exclusive ending boundary.

Original contractual dates must remain accurately representable.

**Verification Criteria**

- Commencement dates are included in effective periods.
- Exclusive ending boundaries are excluded.
- Adjacent non-overlapping periods remain distinguishable.
- Contractual date presentation remains accurate.
- Occupancy and financial calculations use consistent boundaries.

### BR-TEN-010 - Committed Tenancy Period Exclusivity

**Rule Statement**

Two committed tenancies must not possess overlapping effective or reserved contractual periods for the same rental unit.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Unit, Tenancy
- **Requirement References:** FR-TEN-001, FR-TEN-006, DR-INT-004
- **User Story References:** US-TEN-001, US-TEN-006
- **Related Business Rules:** BR-TEN-009, BR-TEN-012, BR-TEN-013

**Rationale**

Prevent conflicting contractual occupation of an independently rentable space.

**Conditions**

Overlap prevention must apply to:

- Newly committed tenancies.
- Scheduled tenancies.
- Active tenancies.
- Tenancy period amendments.
- Tenancy renewals.
- Historical tenancy corrections.
- Other operations modifying reserved or effective tenancy periods.

Completed tenancies must retain their actual historical effective periods.

Cancelled tenancies that never commenced must not continue reserving occupation periods.

Different rental units may possess simultaneous tenancies.

Multiple tenants within one tenancy do not constitute overlapping tenancies.

Adjacent half-open tenancy periods are permitted.

**Violation Handling**

A conflicting operation must be rejected without establishing an invalid contractual period.

Previously committed valid tenancy information must remain unchanged.

**Verification Criteria**

- Overlapping committed tenancies for one unit are rejected.
- Adjacent non-overlapping tenancies are permitted.
- Simultaneous tenancies for different units are permitted.
- Renewal cannot create a conflicting period.
- Historical corrections cannot establish contradictory occupancy history.

### BR-TEN-011 - Draft Tenancy Period Treatment

**Rule Statement**

Draft tenancies must not independently establish committed occupation rights, reserve contractual periods or generate rental obligations.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Unit
- **Requirement References:** FR-TEN-001, FR-TEN-005, FR-TEN-008
- **User Story References:** US-TEN-001, US-TEN-005, US-TEN-008
- **Related Business Rules:** BR-TEN-010, BR-TEN-034

**Rationale**

Allow tenancy preparation without prematurely establishing operational commitments.

**Conditions**

Draft tenancies may contain proposed periods.

Multiple drafts may reference overlapping proposed periods.

Draft periods may be evaluated for potential conflicts without independently reserving the rental unit.

Commitment must perform authoritative overlap validation.

Draft tenancies must not:

- Establish contractual occupancy.
- Grant tenancy-derived stakeholder access.
- Generate committed rental charges.
- Prevent another otherwise eligible tenancy from being committed.

**Verification Criteria**

- Overlapping draft periods may be recorded.
- Draft tenancies do not establish occupancy.
- Draft tenancies do not generate rental charges.
- Conflicting drafts cannot both become committed.

### BR-TEN-012 - Open-Ended Tenancy Period Treatment

**Rule Statement**

An open-ended committed tenancy must reserve its rental unit from its commencement boundary until an effective ending boundary is established.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Unit, Tenancy
- **Requirement References:** FR-TEN-001, FR-TEN-007
- **User Story References:** US-TEN-001, US-TEN-007
- **Related Business Rules:** BR-TEN-007, BR-TEN-010

**Rationale**

Prevent future tenancy commitments from conflicting with continuing contractual occupation.

**Conditions**

An absent ending boundary represents an unbounded contractual period for overlap evaluation.

A proposed future tenancy must not be committed against an overlapping open-ended tenancy.

An authorised ending operation may establish an effective ending boundary.

A successor tenancy may then be committed where its period does not overlap the predecessor.

A proposed termination date must not release the rental unit until the applicable ending operation has established a sufficiently authoritative boundary.

**Verification Criteria**

- Open-ended tenancies prevent overlapping future commitments.
- Establishing a valid ending boundary permits subsequent non-overlapping commitments.
- Proposed but unconfirmed ending dates do not release reserved periods.

### BR-TEN-013 - Concurrent Tenancy Period Integrity

**Rule Statement**

Concurrent tenancy operations must not collectively establish overlapping committed tenancy periods or otherwise invalidate rental unit eligibility.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Tenancy
- **Requirement References:** FR-TEN-001, NFR-REL-001, NFR-REL-002
- **User Story References:** US-TEN-001, US-TEN-006
- **Related Business Rules:** BR-TEN-010, BR-PRP-014

**Rationale**

Prevent race conditions between independent tenancy creation, renewal and property lifecycle operations.

**Conditions**

Concurrency protection must apply to:

- Simultaneous tenancy commitments.
- Concurrent tenancy period amendments.
- Concurrent tenancy renewals.
- Concurrent termination and successor tenancy creation.
- Concurrent rental unit archival and tenancy commitment.
- Concurrent property archival and tenancy commencement.

Validation against an earlier uncommitted state must not independently authorise an invalid combined outcome.

**Verification Criteria**

- Concurrent overlapping commitments cannot both succeed.
- Concurrent renewals preserve period exclusivity.
- Concurrent archival and tenancy operations preserve eligibility.
- Failed operations do not establish partial contractual changes.

## 5. Tenancy Information Management

### BR-TEN-014 - Tenancy Information Management Authority

**Rule Statement**

Tenancy information may be modified only by an actor possessing applicable tenancy management permission and resource access eligibility.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, User
- **Requirement References:** FR-TEN-002, FR-IAM-009
- **User Story References:** US-TEN-002
- **Related Business Rules:** BR-TEN-015, BR-TEN-016

**Rationale**

Ensure tenancy information remains under authorised contractual administration.

**Conditions**

Modification authority must consider:

- Agency context.
- Applicable staff permissions.
- Property management responsibilities.
- Tenancy lifecycle state.
- Attribute-level restrictions.

Tenant participation must not independently grant authority to modify contractual terms.

Property ownership must not independently grant unrestricted tenancy modification authority.

**Verification Criteria**

- Authorised tenancy modifications succeed.
- Unauthorised modifications are rejected.
- Cross-agency modifications are rejected.
- External stakeholder relationships do not bypass contractual controls.

### BR-TEN-015 - Protected Tenancy Attributes

**Rule Statement**

Ordinary tenancy information modification must not bypass dedicated business operations governing protected tenancy attributes.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement, Rental Obligation
- **Requirement References:** FR-TEN-002, DR-VAL-004
- **User Story References:** US-TEN-002
- **Related Business Rules:** BR-TEN-001, BR-TEN-002, BR-TEN-032

**Rationale**

Prevent unrestricted record updates from bypassing contractual and lifecycle invariants.

**Conditions**

Protected tenancy information includes:

- Internal tenancy identity.
- Organisational ownership.
- Committed rental unit relationship.
- Lifecycle state.
- Committed contractual period.
- Tenant associations.
- Effective rental agreement terms.
- Effective rental obligations.
- Historical metadata.

Protected information must be modified only through applicable authorised business operations.

**Verification Criteria**

- Ordinary updates cannot bypass lifecycle transitions.
- Committed periods cannot be changed without applicable validation.
- Rental obligations cannot be overwritten through general updates.
- Organisational ownership remains protected.

### BR-TEN-016 - Tenancy Modification Consistency

**Rule Statement**

Every successful tenancy modification must preserve applicable contractual, temporal, relational and historical integrity requirements.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenancy Tenant, Rental Agreement
- **Requirement References:** FR-TEN-002, DR-VAL-004, NFR-REL-001
- **User Story References:** US-TEN-002
- **Related Business Rules:** BR-TEN-010, BR-TEN-015

**Rationale**

Prevent tenancy changes from invalidating dependent operational records.

**Conditions**

Tenancy modifications must preserve:

- Valid organisational relationships.
- Valid contractual periods.
- Applicable tenant participation requirements.
- Rental agreement consistency.
- Rental obligation consistency.
- Required historical information.

Changes must not silently rewrite historical rental charges or payments.

Coordinated modifications must constitute a consistent business operation.

**Verification Criteria**

- Valid tenancy modifications succeed.
- Invalid modifications are rejected.
- Failed operations preserve previously committed information.
- Historical financial records remain protected.

## 6. Tenant Association Management

### BR-TEN-017 - Explicit Tenant Association

**Rule Statement**

Tenant participation must be represented through an explicit association between an identifiable tenancy and an eligible tenant identity or stakeholder record.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenant, Tenancy Tenant
- **Requirement References:** FR-TEN-003, FR-IAM-008, DR-INT-004
- **User Story References:** US-TEN-003
- **Related Business Rules:** BR-TEN-018, BR-TEN-020

**Rationale**

Represent tenant participation independently of tenancy identity.

**Conditions**

Every tenant association must identify:

- Associated tenancy.
- Associated tenant.
- Applicable participation period.
- Required relationship metadata.

Tenant participation must not independently establish agency staff membership.

A tenancy must not rely on a single tenant attribute where multiple tenant participation is supported.

**Verification Criteria**

- Tenant associations reference valid tenancies and tenants.
- Tenant associations remain independently identifiable.
- Tenant participation does not establish staff permissions.

### BR-TEN-018 - Tenant Association Eligibility

**Rule Statement**

A tenancy may reference only eligible tenant identities or stakeholder records supported by the approved tenant model.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenant, User, Tenancy Tenant
- **Requirement References:** FR-TEN-003, FR-IAM-008
- **User Story References:** US-TEN-003
- **Related Business Rules:** BR-TEN-017, BR-TEN-057

**Rationale**

Maintain identifiable and appropriately managed contractual participants.

**Conditions**

The proposed MVP supports individual tenants.

The domain model must establish whether tenant records may exist before user account registration.

Contractual participation and authentication eligibility must remain distinct.

Suspension of a tenant's user account must not independently terminate contractual participation.

Where a tenant record is linked to a user account, that association must follow applicable identity management rules.

**Verification Criteria**

- Valid tenant records may participate in tenancies.
- Invalid tenant associations are rejected.
- Account suspension does not erase contractual participation.
- Portal access requires applicable account eligibility.

### BR-TEN-019 - Tenant Association Management Authority

**Rule Statement**

Tenant associations may be established, modified or ended only through explicitly authorised tenancy management operations.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenancy Tenant, User
- **Requirement References:** FR-TEN-003, FR-IAM-007
- **User Story References:** US-TEN-003
- **Related Business Rules:** BR-TEN-024, BR-TEN-025

**Rationale**

Prevent unauthorised changes to contractual participation.

**Conditions**

Tenant association management requires:

- An eligible requesting actor.
- Applicable tenant management permission.
- Authorised access to the affected tenancy.
- Valid tenant association information.
- Satisfaction of contractual participation requirements.

An existing tenant must not independently add or remove contractual participants unless an explicitly authorised workflow permits it.

**Verification Criteria**

- Authorised actors may manage tenant associations.
- Unauthorised association changes are rejected.
- Cross-agency changes are rejected.
- Tenant participation does not independently grant association administration authority.

### BR-TEN-020 - Multiple Tenant Participation

**Rule Statement**

A tenancy may possess multiple simultaneous tenant associations representing distinct eligible contractual participants.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenant, Tenancy Tenant
- **Requirement References:** FR-TEN-003
- **User Story References:** US-TEN-003
- **Related Business Rules:** BR-TEN-021, BR-TEN-023

**Rationale**

Support residential rental agreements involving multiple tenants.

**Conditions**

A tenancy may contain multiple participating tenants.

A tenant may participate in multiple tenancies where applicable contractual rules permit it.

Each association must remain independently identifiable.

Multiple tenants participating in one tenancy must not establish multiple independently occupied rental units.

The existence of multiple tenants must not independently multiply the tenancy's rental amount.

Individual financial liability allocation requires an explicitly approved policy.

**Verification Criteria**

- Multiple distinct tenants may participate in one tenancy.
- Tenant associations remain independently manageable.
- Multiple tenants do not inflate occupancy.
- Multiple tenants do not independently multiply rental obligations.

### BR-TEN-021 - Minimum Tenant Participation

**Rule Statement**

Every committed tenancy must possess at least one eligible contractual tenant throughout its committed contractual period.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenancy Tenant
- **Requirement References:** FR-TEN-003, FR-TEN-005, DR-INT-004
- **User Story References:** US-TEN-003, US-TEN-005
- **Related Business Rules:** BR-TEN-020, BR-TEN-024

**Rationale**

Prevent committed tenancies from existing without identifiable contractual participants.

**Conditions**

Draft tenancies may temporarily possess no associated tenants.

Commitment requires at least one eligible tenant association effective at commencement.

Changes to committed tenant associations must preserve required participation coverage.

Ending the final effective tenant association must require a coordinated contractual operation that preserves tenancy validity.

User account suspension must not be interpreted as removal of a contractual tenant.

**Verification Criteria**

- Draft tenancies may exist without tenants.
- Commitment without eligible tenant participation is rejected.
- Removal of the final participant cannot leave an invalid committed tenancy.
- Coordinated participant replacement preserves participation coverage.

### BR-TEN-022 - Tenant Association Effective Periods

**Rule Statement**

Tenant associations must possess valid effective periods consistent with their associated tenancy's contractual period.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenancy Tenant
- **Requirement References:** FR-TEN-003, DR-STO-004, DR-RET-002
- **User Story References:** US-TEN-003
- **Related Business Rules:** BR-TEN-009, BR-TEN-023

**Rationale**

Distinguish current, future and historical contractual participation.

**Conditions**

Every tenant association must possess an effective commencement boundary.

An association may possess an effective ending boundary.

Where an ending boundary exists, it must follow the commencement boundary.

Effective tenant participation must remain within the associated tenancy's effective contractual period.

Open-ended associations may inherit the effective ending restriction of their tenancy.

The proposed convention uses half-open date intervals.

Future associations must not establish premature current tenancy access.

**Verification Criteria**

- Valid association periods are accepted.
- Invalid date ordering is rejected.
- Participation outside the contractual period is prevented.
- Future and historical participation remain distinguishable.

### BR-TEN-023 - Tenant Association Uniqueness

**Rule Statement**

The same tenant must not possess duplicate overlapping participation associations within the same tenancy.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenant, Tenancy Tenant
- **Requirement References:** FR-TEN-003, DR-INT-003, NFR-REL-002
- **User Story References:** US-TEN-003
- **Related Business Rules:** BR-TEN-020, BR-TEN-022

**Rationale**

Prevent ambiguous contractual participation and duplicate stakeholder access relationships.

**Conditions**

Association uniqueness must consider:

- Tenancy identity.
- Tenant identity.
- Effective participation period.

Overlapping participation periods belonging to different tenants are permitted.

Duplicate overlapping periods belonging to the same tenant and tenancy are prohibited.

Non-overlapping historical participation periods may be supported.

Concurrent association creation must preserve applicable uniqueness constraints.

**Verification Criteria**

- Duplicate overlapping associations are rejected.
- Multiple distinct tenants may participate simultaneously.
- Historical participation periods remain supported.
- Concurrent operations preserve association integrity.

### BR-TEN-024 - Tenant Association Change Consistency

**Rule Statement**

Changes to committed tenant associations must preserve contractual validity, participation coverage and required historical information.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenancy Tenant, Rental Agreement
- **Requirement References:** FR-TEN-003, FR-TEN-004, NFR-REL-001
- **User Story References:** US-TEN-003, US-TEN-004
- **Related Business Rules:** BR-TEN-021, BR-TEN-031

**Rationale**

Prevent tenant changes from creating contradictory contractual or financial relationships.

**Conditions**

Tenant association changes may include:

- Establishing an additional participant.
- Ending an existing participation period.
- Replacing a contractual participant.
- Correcting erroneous participation information.

Where a change modifies contractual parties, the corresponding rental agreement information must remain consistent.

Coordinated participant changes must constitute a consistent business operation.

Ending a tenant association must not automatically remove historical financial obligations.

The legal release of an individual tenant from contractual liability must not be inferred solely from an operational association change.

**Verification Criteria**

- Participant changes preserve minimum participation.
- Rental agreement information remains consistent.
- Coordinated replacement remains atomic.
- Historical financial records remain preserved.

### BR-TEN-025 - Historical Tenant Association Preservation

**Rule Statement**

Tenant association changes must preserve historical contractual participation information required for operational accountability.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenant, Tenancy Tenant
- **Requirement References:** FR-TEN-003, FR-TEN-011, DR-RET-002
- **User Story References:** US-TEN-003, US-TEN-011
- **Related Business Rules:** BR-TEN-022, BR-TEN-024

**Rationale**

Maintain reliable records of previous contractual participants.

**Conditions**

Required historical information may include:

- Tenancy identity.
- Tenant identity.
- Effective participation period.
- Relationship establishment metadata.
- Relationship ending metadata.
- Applicable contractual amendment references.

Ending participation must not independently delete historical association records.

Historical preservation remains subject to applicable privacy and retention policies.

**Verification Criteria**

- Previous participants remain historically identifiable.
- Effective participation periods remain preserved.
- Association termination does not erase historical contractual information.

## 7. Rental Agreement Management

### BR-TEN-026 - Rental Agreement Association

**Rule Statement**

Every committed tenancy must possess identifiable rental agreement information establishing its recorded contractual terms.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement
- **Requirement References:** FR-TEN-004, DR-INT-004
- **User Story References:** US-TEN-004
- **Related Business Rules:** BR-TEN-027, BR-TEN-028

**Rationale**

Establish an authoritative representation of recorded contractual terms.

**Conditions**

Rental agreement information must reference its associated tenancy.

Rental agreement information must preserve consistent organisational ownership.

A tenancy may possess multiple historical agreement versions.

Structured rental agreement information must remain distinguishable from uploaded agreement documents.

Mandatory rental agreement management must not depend on optional tenancy document upload functionality.

**Verification Criteria**

- Committed tenancies possess identifiable agreement information.
- Agreement information references valid tenancies.
- Historical agreement versions remain distinguishable.
- Structured agreement management remains independently usable.

### BR-TEN-027 - Rental Agreement Information Validity

**Rule Statement**

Rental agreement information must remain consistent with the tenancy's recorded contractual parties, rental unit, contractual period and rental obligations.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Agreement, Tenancy, Rental Obligation
- **Requirement References:** FR-TEN-004, DR-VAL-004
- **User Story References:** US-TEN-004
- **Related Business Rules:** BR-TEN-006, BR-TEN-031

**Rationale**

Prevent contradictory representations of contractual terms.

**Conditions**

Required agreement information may include:

- Associated tenancy.
- Contractual parties.
- Associated rental unit.
- Tenancy type.
- Contractual commencement.
- Contractual ending information.
- Agreed rental terms.
- Agreement effective information.

The exact agreement attributes shall be established during domain and data design.

EstateCore must not represent data validation as independent legal validation of the rental agreement.

**Verification Criteria**

- Valid agreement information is accepted.
- Contradictory contractual information is rejected.
- Required agreement attributes remain available.
- Agreement information remains consistent with effective tenancy relationships.

### BR-TEN-028 - Rental Agreement Version Integrity

**Rule Statement**

Changes to committed rental agreement terms must preserve the previously effective contractual information.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Agreement, Agreement Version, Tenancy
- **Requirement References:** FR-TEN-004, FR-TEN-011, DR-RET-002
- **User Story References:** US-TEN-004, US-TEN-011
- **Related Business Rules:** BR-TEN-029, BR-TEN-030

**Rationale**

Maintain an interpretable history of contractual terms throughout a tenancy.

**Conditions**

Draft agreement information may be modified before commitment.

Committed contractual terms must not be silently overwritten.

The proposed model represents contractual changes through agreement versions or explicit amendments.

Historical agreement information must identify its effective period.

Superseded agreement information must remain distinguishable from currently effective information.

**Verification Criteria**

- Committed agreement changes preserve previous terms.
- Current and historical agreement information remain distinguishable.
- Effective contractual terms can be determined for a historical date.

### BR-TEN-029 - Rental Agreement Amendment Authority

**Rule Statement**

Committed rental agreement terms may be amended only through explicitly authorised contractual amendment operations.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Agreement, Agreement Amendment, User
- **Requirement References:** FR-TEN-004, FR-IAM-007
- **User Story References:** US-TEN-004
- **Related Business Rules:** BR-TEN-028, BR-TEN-031

**Rationale**

Prevent unauthorised changes to contractual terms.

**Conditions**

Amendment operations require:

- An eligible requesting actor.
- Applicable amendment authority.
- An eligible tenancy.
- Valid amendment information.
- Satisfaction of applicable contractual prerequisites.

Where external consent or approval is required, EstateCore must record the applicable confirmation rather than independently infer that consent exists.

**Verification Criteria**

- Authorised amendments may be recorded.
- Unauthorised amendments are rejected.
- Required amendment information remains attributable.
- Amendment authority does not bypass contractual validation.

### BR-TEN-030 - Rental Agreement Amendment Effective Periods

**Rule Statement**

Rental agreement amendments must possess explicit effective boundaries that establish when amended contractual terms apply.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Agreement, Agreement Amendment
- **Requirement References:** FR-TEN-004, DR-STO-004
- **User Story References:** US-TEN-004
- **Related Business Rules:** BR-TEN-028, BR-TEN-054

**Rationale**

Distinguish current, future and historical contractual terms.

**Conditions**

An amendment must identify its effective commencement boundary.

Future amendments must not prematurely replace currently effective terms.

Historical amendments must follow an explicitly authorised correction or historical recording policy.

Where an amendment replaces an existing contractual version, the resulting effective periods must remain unambiguous.

**Verification Criteria**

- Amendments possess valid effective boundaries.
- Future amendments do not prematurely modify effective terms.
- Historical corrections remain explicitly controlled.
- Effective contractual information remains determinable.

### BR-TEN-031 - Contractual Amendment Consistency

**Rule Statement**

Contractual amendments must preserve consistency between rental agreement terms and affected tenancy, tenant participation and rental obligation information.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement, Tenancy Tenant, Rental Obligation
- **Requirement References:** FR-TEN-004, FR-TEN-009, NFR-REL-001
- **User Story References:** US-TEN-004, US-TEN-009
- **Related Business Rules:** BR-TEN-024, BR-TEN-054

**Rationale**

Prevent partial contractual changes from establishing contradictory operational information.

**Conditions**

Amendments may affect:

- Contractual parties.
- Contractual ending boundaries.
- Rental amounts.
- Rental frequencies.
- Other supported contractual terms.

Affected business relationships must remain consistent.

Changes to committed tenancy periods must preserve overlap prevention.

Changes affecting previously generated financial transactions must follow applicable financial adjustment rules.

Coordinated contractual amendments must constitute a consistent business operation.

**Verification Criteria**

- Contractual amendments preserve dependent relationships.
- Period amendments preserve tenancy exclusivity.
- Financial changes do not silently rewrite historical transactions.
- Failed amendments do not establish partial contractual changes.

## 8. Tenancy Lifecycle Management

### BR-TEN-032 - Tenancy Lifecycle State Validity

**Rule Statement**

Every tenancy must possess a valid lifecycle state and may transition only through explicitly supported tenancy lifecycle operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy
- **Requirement References:** FR-TEN-005, FR-TEN-006, FR-TEN-007, FR-TEN-008
- **User Story References:** US-TEN-005, US-TEN-006, US-TEN-007, US-TEN-008
- **Related Business Rules:** BR-TEN-034, BR-TEN-047

**Rationale**

Maintain consistent representations of contractual preparation, commitment, occupation and conclusion.

**Conditions**

The proposed lifecycle states are:

- Draft.
- Scheduled.
- Active.
- Expired.
- Terminated.
- Cancelled.

Lifecycle state must remain independent of:

- Tenancy type.
- Rental payment status.
- Outstanding rental balance.
- Maintenance request status.
- Tenant account status.

Renewal represents a contractual operation rather than an independently required lifecycle state.

A scheduled termination may be represented through separate effective ending information.

**Verification Criteria**

- Every tenancy possesses a supported lifecycle state.
- Undefined transitions are rejected.
- Payment status does not independently change tenancy lifecycle.
- Account suspension does not independently terminate a tenancy.

### BR-TEN-033 - Tenancy Lifecycle Transition Authority

**Rule Statement**

Tenancy lifecycle transitions must occur only through authorised operations or explicitly approved automated business processes.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, User
- **Requirement References:** FR-TEN-005, FR-TEN-006, FR-TEN-007, FR-IAM-007
- **User Story References:** US-TEN-005, US-TEN-006, US-TEN-007
- **Related Business Rules:** BR-TEN-032, BR-TEN-048

**Rationale**

Prevent unauthorised establishment or conclusion of contractual relationships.

**Conditions**

Manual transitions require applicable operation-specific authority.

Automated transitions must:

- Follow explicitly established business policies.
- Evaluate authoritative contractual information.
- Preserve applicable lifecycle prerequisites.
- Remain attributable to an identifiable system process.

Automated processing must not independently infer legal termination from an unverified contractual date.

**Verification Criteria**

- Authorised lifecycle operations succeed.
- Unauthorised transitions are rejected.
- Automated transitions preserve applicable prerequisites.
- Lifecycle changes remain attributable.

### BR-TEN-034 - Tenancy Commitment Eligibility

**Rule Statement**

A draft tenancy may become committed only when all applicable contractual and operational prerequisites have been satisfied.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Unit, Tenancy Tenant, Rental Agreement, Rental Obligation
- **Requirement References:** FR-TEN-001, FR-TEN-003, FR-TEN-004, FR-TEN-005
- **User Story References:** US-TEN-001, US-TEN-005
- **Related Business Rules:** BR-TEN-005, BR-TEN-010, BR-TEN-021

**Rationale**

Prevent incomplete or conflicting tenancies from becoming operational commitments.

**Conditions**

Commitment requires:

- Applicable actor authority.
- Eligible agency, property and rental unit.
- Valid tenancy information.
- Valid contractual period.
- No conflicting committed tenancy.
- Required tenant participation.
- Required rental agreement information.
- Required rental obligation information.
- Applicable contractual confirmation.

The proposed lifecycle represents commitment through transition from Draft to Scheduled.

Commitment and immediate commencement may be coordinated where the commencement date has been reached and all prerequisites are satisfied.

**Verification Criteria**

- Complete eligible drafts may become committed.
- Incomplete drafts cannot become committed.
- Conflicting contractual periods prevent commitment.
- Successful commitment reserves the applicable contractual period.

### BR-TEN-035 - Tenancy Commencement Eligibility

**Rule Statement**

A committed tenancy may commence only when its applicable commencement boundary and contractual prerequisites have been satisfied.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Unit
- **Requirement References:** FR-TEN-005, FR-TEN-008
- **User Story References:** US-TEN-005, US-TEN-008
- **Related Business Rules:** BR-TEN-034, BR-TEN-036

**Rationale**

Prevent premature or invalid establishment of active contractual occupation.

**Conditions**

Commencement requires:

- A committed tenancy.
- An applicable commencement boundary that has been reached.
- Valid tenant participation.
- Valid contractual information.
- Satisfaction of applicable commencement restrictions.

A future tenancy must not become active before its commencement boundary.

A delayed commencement operation must not silently change the recorded contractual commencement date.

Any discrepancy between recorded contractual commencement and operational processing must remain identifiable.

**Verification Criteria**

- Eligible scheduled tenancies may commence.
- Premature commencement is rejected.
- Ineligible contractual relationships prevent commencement.
- Delayed processing does not silently rewrite contractual dates.

### BR-TEN-036 - Tenancy Commencement Consequences

**Rule Statement**

Successful tenancy commencement must establish the tenancy's active operational participation without duplicating dependent business consequences.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Unit, Rental Obligation
- **Requirement References:** FR-TEN-005, FR-PRP-010, FR-FIN-001
- **User Story References:** US-TEN-005
- **Related Business Rules:** BR-TEN-035, BR-TEN-055, BR-PRP-047

**Rationale**

Coordinate tenancy commencement with occupancy, stakeholder access and rental obligation processing.

**Conditions**

Successful commencement must:

- Establish the active lifecycle state.
- Establish applicable contractual occupancy.
- Enable eligible tenancy-derived resource access.
- Establish eligibility for applicable rental charge processing.
- Record required lifecycle history.

Commencement must not independently generate duplicate rental charges.

Notifications may be generated where supported.

Repeated commencement processing must not establish duplicate business consequences.

**Verification Criteria**

- Successful commencement establishes active status.
- Occupancy reflects effective contractual participation.
- Eligible stakeholder access becomes available.
- Repeated commencement does not duplicate financial consequences.

## 9. Tenancy Renewal and Continuation

### BR-TEN-037 - Tenancy Renewal Eligibility

**Rule Statement**

A tenancy may be renewed only through an authorised contractual operation satisfying applicable renewal prerequisites.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement
- **Requirement References:** FR-TEN-006
- **User Story References:** US-TEN-006
- **Related Business Rules:** BR-TEN-038, BR-TEN-039

**Rationale**

Prevent invalid contractual continuation and conflicting rental unit commitments.

**Conditions**

Renewal requires:

- Applicable renewal authority.
- An eligible existing tenancy.
- Valid renewed contractual terms.
- Valid renewed contractual period.
- Required tenant participation.
- Required rental obligation information.
- Applicable contractual confirmation.

The proposed MVP permits renewal of eligible scheduled or active tenancies.

Expired, terminated or cancelled tenancies must not be directly reactivated through ordinary renewal.

A new tenancy may reference a previous tenancy where an approved successor relationship applies.

**Verification Criteria**

- Eligible tenancies may be renewed.
- Unauthorised renewal is rejected.
- Invalid renewed terms prevent renewal.
- Terminal tenancies cannot be improperly reactivated.

### BR-TEN-038 - Tenancy Renewal Period Consistency

**Rule Statement**

Tenancy renewal must preserve valid contractual periods and must not establish overlapping committed tenancies.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Unit
- **Requirement References:** FR-TEN-006, FR-TEN-001
- **User Story References:** US-TEN-006
- **Related Business Rules:** BR-TEN-010, BR-TEN-037

**Rationale**

Prevent renewal from conflicting with existing contractual commitments.

**Conditions**

A renewal represented as an extension must establish a valid revised contractual ending boundary.

A renewal represented as a successor tenancy must establish a valid successor period.

Where contractual continuity is intended, the successor commencement boundary must align with the predecessor's effective ending boundary.

A contractual gap must not be silently represented as continuous occupation.

Renewal must preserve period exclusivity against all other committed tenancies for the rental unit.

**Verification Criteria**

- Valid extensions are accepted.
- Valid adjacent successor periods are accepted.
- Conflicting renewals are rejected.
- Contractual gaps remain distinguishable.
- Failed renewals preserve existing committed periods.

### BR-TEN-039 - Tenancy Renewal Consequences

**Rule Statement**

Successful tenancy renewal must preserve historical contractual information and establish the renewed terms consistently.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement, Rental Obligation
- **Requirement References:** FR-TEN-006, FR-TEN-009, FR-TEN-011
- **User Story References:** US-TEN-006, US-TEN-009
- **Related Business Rules:** BR-TEN-028, BR-TEN-038

**Rationale**

Maintain contractual continuity without destroying historical rental information.

**Conditions**

The proposed renewal model supports:

- Extension of an existing tenancy through an agreement amendment.
- Establishment of a successor tenancy where a separate agreement is required.

The final MVP renewal representation requires approval.

Successful renewal must preserve:

- Previous contractual terms.
- Historical rental obligations.
- Historical financial transactions.
- Applicable tenant participation history.
- Identifiable renewal relationships.

Renewal must not independently erase outstanding balances.

Coordinated renewal changes must remain atomic.

**Verification Criteria**

- Renewed contractual terms remain identifiable.
- Historical contractual information remains preserved.
- Existing financial records remain intact.
- Failed renewal does not establish partial contractual changes.

### BR-TEN-040 - Periodic Tenancy Continuation

**Rule Statement**

Continuation of a tenancy beyond a fixed contractual term must be represented through explicitly established contractual continuation information.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement, Rental Obligation
- **Requirement References:** FR-TEN-006, FR-TEN-008
- **User Story References:** US-TEN-006, US-TEN-008
- **Related Business Rules:** BR-TEN-007, BR-TEN-012, BR-TEN-041

**Rationale**

Prevent fixed-term expiration from being incorrectly interpreted as automatic conclusion of contractual occupation.

**Conditions**

Where a tenancy continues periodically:

- The continuation must remain identifiable.
- Applicable contractual terms must remain available.
- Rental obligation continuity must remain consistent.
- The resulting period must preserve overlap prevention.
- Historical fixed-term information must remain preserved.

The proposed model permits an active tenancy to continue with amended tenancy type and period information.

Automatic periodic continuation requires a separately approved jurisdiction-aware policy.

The system must not automatically conclude that occupation has ended merely because a fixed-term contractual date has passed.

**Verification Criteria**

- Recorded periodic continuation preserves tenancy history.
- Continued occupation remains distinguishable from concluded occupation.
- Rental obligation continuity remains consistent.
- Unverified continuation or conclusion is not silently inferred.

## 10. Tenancy Conclusion and Cancellation

### BR-TEN-041 - Tenancy Expiration Eligibility

**Rule Statement**

A tenancy may enter the expired state only when its applicable contractual ending boundary has been reached and conclusion has been established under the approved operational policy.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement
- **Requirement References:** FR-TEN-008, FR-TEN-011
- **User Story References:** US-TEN-008, US-TEN-011
- **Related Business Rules:** BR-TEN-040, BR-TEN-047

**Rationale**

Distinguish confirmed contractual conclusion from the passage of a scheduled fixed-term date.

**Conditions**

Expiration requires:

- An eligible committed tenancy.
- An applicable contractual ending boundary that has been reached.
- Established conclusion information.
- No applicable continuing contractual arrangement.

The passage of a fixed-term date must not independently establish legal termination.

Where conclusion remains unresolved, the tenancy must remain identifiable for authorised operational review.

A confirmed expiration must preserve historical occupancy and financial information.

**Verification Criteria**

- Eligible concluded tenancies may expire.
- Future ending boundaries do not establish premature expiration.
- Continuing tenancies are not improperly expired.
- Historical contractual information remains preserved.

### BR-TEN-042 - Tenancy Termination Authority

**Rule Statement**

Tenancy termination may be recorded only through an explicitly authorised contractual termination operation.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, User
- **Requirement References:** FR-TEN-007, FR-IAM-007
- **User Story References:** US-TEN-007
- **Related Business Rules:** BR-TEN-043, BR-TEN-044

**Rationale**

Prevent unauthorised conclusion of contractual tenancy relationships.

**Conditions**

Termination recording requires:

- An eligible requesting actor.
- Applicable termination authority.
- Authorised access to the affected tenancy.
- Required termination information.
- Applicable contractual confirmation.

Tenant requests to end a tenancy must remain distinguishable from confirmed termination.

Property ownership must not independently grant unrestricted termination authority.

EstateCore records termination outcomes rather than independently authorising legal eviction or termination.

**Verification Criteria**

- Authorised termination recording succeeds.
- Unauthorised termination is rejected.
- Requests remain distinguishable from confirmed termination.
- Termination information remains attributable.

### BR-TEN-043 - Tenancy Termination Eligibility

**Rule Statement**

A tenancy may be terminated only where its lifecycle state and recorded contractual circumstances satisfy applicable termination requirements.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement
- **Requirement References:** FR-TEN-007
- **User Story References:** US-TEN-007
- **Related Business Rules:** BR-TEN-042, BR-TEN-044

**Rationale**

Prevent invalid or contradictory tenancy conclusion operations.

**Conditions**

Termination requires:

- An eligible tenancy.
- A valid effective termination boundary.
- Required termination reason or classification.
- Applicable contractual confirmation.
- Satisfaction of approved operational prerequisites.

The proposed lifecycle uses termination for tenancies that have commenced.

Cancellation represents withdrawal of an eligible tenancy before commencement.

Outstanding rental balances must not independently prevent recording a valid contractual termination.

Account suspension, agency suspension and property archival must not independently terminate a tenancy.

**Verification Criteria**

- Eligible active tenancies may be terminated.
- Invalid termination information is rejected.
- Terminal tenancies cannot undergo duplicate termination.
- Outstanding balances remain distinguishable from termination eligibility.

### BR-TEN-044 - Tenancy Termination Effective Boundary

**Rule Statement**

Tenancy termination must establish an explicit effective ending boundary consistent with the recorded contractual outcome.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation
- **Requirement References:** FR-TEN-007, FR-TEN-009, DR-STO-004
- **User Story References:** US-TEN-007, US-TEN-009
- **Related Business Rules:** BR-TEN-009, BR-TEN-045

**Rationale**

Establish an unambiguous boundary for occupancy and future rental obligation processing.

**Conditions**

Termination information must distinguish:

- Recording date or time.
- Effective contractual ending boundary.
- Applicable termination reason.
- Responsible actor.

A future termination boundary must not establish premature conclusion.

The proposed model retains active status until the confirmed termination boundary becomes effective.

Historical termination corrections must follow an authorised correction policy.

Termination must preserve applicable period exclusivity and financial consistency.

**Verification Criteria**

- Termination possesses an explicit effective boundary.
- Recording time remains distinguishable from effective time.
- Future termination does not prematurely end occupancy.
- Historical corrections remain appropriately controlled.

### BR-TEN-045 - Tenancy Termination Consequences

**Rule Statement**

Effective tenancy termination must conclude ordinary contractual participation while preserving historical records and outstanding obligations.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenancy Tenant, Rental Obligation, Rent Charge
- **Requirement References:** FR-TEN-007, FR-TEN-011, FR-FIN-005
- **User Story References:** US-TEN-007, US-TEN-011
- **Related Business Rules:** BR-TEN-044, BR-TEN-056, BR-TEN-058

**Rationale**

Coordinate contractual conclusion with occupancy, access and financial processing.

**Conditions**

Effective termination must:

- Establish the terminated lifecycle state.
- Conclude effective contractual occupancy.
- Restrict future ordinary rental charge generation.
- Conclude or restrict effective tenant participation.
- Revoke ordinary current tenancy-derived access.
- Preserve required historical information.
- Preserve outstanding financial obligations.

Termination must not independently:

- Delete historical rental charges.
- Delete recorded payments.
- Reverse payment allocations.
- Cancel outstanding debt.
- Delete maintenance history.
- Archive the rental unit.

Financial adjustments resulting from termination must follow applicable Financial Management business rules.

**Verification Criteria**

- Effective termination concludes contractual occupancy.
- Future ordinary charge generation respects the ending boundary.
- Outstanding balances remain preserved.
- Historical information remains available to authorised actors.
- Termination does not independently archive the rental unit.

### BR-TEN-046 - Tenancy Cancellation Eligibility

**Rule Statement**

A tenancy that has not commenced may be cancelled only through an authorised operation satisfying applicable contractual and operational prerequisites.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Unit
- **Requirement References:** FR-TEN-002, FR-TEN-007, FR-TEN-008
- **User Story References:** US-TEN-002, US-TEN-007, US-TEN-008
- **Related Business Rules:** BR-TEN-011, BR-TEN-047

**Rationale**

Distinguish withdrawal of a proposed or future tenancy from conclusion of commenced occupation.

**Conditions**

The proposed lifecycle permits cancellation of:

- Draft tenancies.
- Scheduled tenancies that have not commenced.

Cancellation of a committed tenancy requires applicable contractual confirmation.

Successful cancellation must release its reserved contractual period where applicable.

Cancellation must not erase required agreement or administrative history.

Existing financial transactions must be preserved and handled through applicable financial adjustment policies.

Cancellation is a proposed supporting lifecycle operation and requires requirement coverage review.

**Verification Criteria**

- Eligible drafts may be cancelled.
- Eligible uncommenced commitments may be cancelled.
- Commenced tenancies cannot use ordinary cancellation.
- Cancelled commitments no longer reserve future occupation periods.
- Existing financial information remains preserved.

### BR-TEN-047 - Terminal Tenancy State Protection

**Rule Statement**

Expired, terminated and cancelled tenancies must not return to ordinary active participation through unrestricted lifecycle modification.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy
- **Requirement References:** FR-TEN-007, FR-TEN-008, FR-TEN-011
- **User Story References:** US-TEN-007, US-TEN-008, US-TEN-011
- **Related Business Rules:** BR-TEN-032, BR-TEN-062

**Rationale**

Protect concluded contractual relationships from accidental or unauthorised reactivation.

**Conditions**

Terminal tenancy states include:

- Expired.
- Terminated.
- Cancelled.

Ordinary tenancy modification must not reactivate terminal tenancies.

Correction of an erroneous terminal state requires an explicitly approved administrative correction policy.

Any permitted correction must preserve:

- Period exclusivity.
- Historical accountability.
- Financial consistency.
- Resource access consistency.
- Property and rental unit eligibility.

The proposed MVP does not establish a general terminal tenancy reactivation operation.

**Verification Criteria**

- Ordinary reactivation of terminal tenancies is rejected.
- Historical records remain protected.
- Approved corrections cannot bypass applicable integrity requirements.

### BR-TEN-048 - Tenancy Status Determination

**Rule Statement**

Tenancy status must consistently represent recorded contractual lifecycle information and applicable effective dates.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement
- **Requirement References:** FR-TEN-008, FR-PRP-010
- **User Story References:** US-TEN-008
- **Related Business Rules:** BR-TEN-032, BR-TEN-041, BR-PRP-047

**Rationale**

Prevent contradictory representations of tenancy lifecycle and effective contractual occupation.

**Conditions**

Tenancy status determination must consider:

- Recorded lifecycle state.
- Contractual commencement boundary.
- Effective ending information.
- Recorded continuation information.
- Applicable termination information.

Payment delinquency must not independently establish termination.

A fixed-term tenancy approaching its ending date may possess a derived operational indicator without introducing an independent lifecycle state.

A tenancy requiring confirmation of continuation or conclusion must remain identifiable for operational review.

Delayed background processing must not cause occupancy, access or financial calculations to ignore authoritative effective information.

**Verification Criteria**

- Future tenancies remain distinguishable from current tenancies.
- Effective termination is reflected consistently.
- Payment status does not independently modify lifecycle state.
- Unresolved contractual conclusion remains identifiable.
- Delayed processing does not invalidate effective-date evaluation.

## 11. Rental Obligation Management

### BR-TEN-049 - Rental Obligation Association

**Rule Statement**

Every rental obligation must reference exactly one identifiable tenancy and its applicable contractual rental terms.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation
- **Requirement References:** FR-TEN-009, FR-FIN-001, DR-INT-004
- **User Story References:** US-TEN-009
- **Related Business Rules:** BR-TEN-050, BR-TEN-052

**Rationale**

Establish an authoritative contractual source for rental charge generation.

**Conditions**

A tenancy may possess multiple historical or future rental obligation periods.

Every rental obligation must preserve consistent organisational ownership.

Rental obligations represent contractual rental terms rather than individual generated financial transactions.

Multiple tenant participants must not independently multiply the tenancy's rental obligation.

**Verification Criteria**

- Every rental obligation references a valid tenancy.
- Cross-agency obligation relationships are rejected.
- Multiple historical obligation periods are supported.
- Contractual obligations remain distinguishable from generated charges.

### BR-TEN-050 - Rental Obligation Information Validity

**Rule Statement**

Every effective rental obligation must contain valid monetary, frequency and effective-period information.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Obligation
- **Requirement References:** FR-TEN-009, DR-STO-003, DR-VAL-003
- **User Story References:** US-TEN-009
- **Related Business Rules:** BR-TEN-051, BR-TEN-052

**Rationale**

Prevent invalid contractual rental terms from producing incorrect financial transactions.

**Conditions**

Rental obligation information must identify:

- Associated tenancy.
- Agreed rental amount.
- Applicable currency.
- Rental frequency.
- Effective commencement boundary.
- Applicable ending boundary.
- Applicable billing anchor or due-date convention.

The proposed MVP uses Australian dollars.

Monetary amounts must use exact decimal representation.

Negative rental amounts are prohibited.

Zero-value rental periods require an explicitly approved rent-free or concession policy.

**Verification Criteria**

- Valid rental obligation information is accepted.
- Negative rental amounts are rejected.
- Unsupported currencies are rejected.
- Invalid frequency and period information is rejected.
- Zero-value obligations follow the approved policy.

### BR-TEN-051 - Rental Obligation Frequency Validity

**Rule Statement**

Rental obligations must use explicitly supported rental frequencies and unambiguous billing conventions.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Obligation, Rent Schedule
- **Requirement References:** FR-TEN-009, FR-FIN-001
- **User Story References:** US-TEN-009
- **Related Business Rules:** BR-TEN-050, BR-TEN-055

**Rationale**

Ensure predictable and consistent rental charge scheduling.

**Conditions**

The proposed supported rental frequencies are:

- Weekly.
- Fortnightly.
- Monthly.

Every rental frequency must possess an explicitly defined scheduling convention.

Weekly and fortnightly schedules use seven-day and fourteen-day intervals respectively.

Monthly schedules must follow an approved calendar-month policy rather than an assumed thirty-day interval.

The applicable billing anchor must remain identifiable.

Charge generation, due-date calculation, partial-period treatment and monetary rounding shall be governed by Financial Management business rules.

**Verification Criteria**

- Supported frequencies are accepted.
- Unsupported frequencies are rejected.
- Billing anchors remain identifiable.
- Monthly scheduling does not incorrectly assume uniform month lengths.

### BR-TEN-052 - Rental Obligation Effective Periods

**Rule Statement**

Rental obligations must possess valid effective periods consistent with their associated tenancy's contractual period.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation
- **Requirement References:** FR-TEN-009, DR-STO-004
- **User Story References:** US-TEN-009
- **Related Business Rules:** BR-TEN-009, BR-TEN-053

**Rationale**

Establish when specific contractual rental terms apply.

**Conditions**

Every rental obligation must possess an effective commencement boundary.

An obligation may possess an effective ending boundary.

Where an ending boundary exists, it must follow the commencement boundary.

Effective ordinary rental obligations must remain within the associated tenancy's contractual period.

An open-ended obligation may inherit the effective ending restriction of its tenancy.

Future obligations must not prematurely replace currently effective rental terms.

The proposed convention uses half-open effective intervals.

**Verification Criteria**

- Valid effective periods are accepted.
- Invalid date ordering is rejected.
- Obligations outside the contractual period are prevented.
- Future and historical rental terms remain distinguishable.

### BR-TEN-053 - Rental Obligation Period Exclusivity

**Rule Statement**

A tenancy must not possess multiple conflicting base rental obligations effective for the same contractual date.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation
- **Requirement References:** FR-TEN-009, DR-INT-004, NFR-REL-002
- **User Story References:** US-TEN-009
- **Related Business Rules:** BR-TEN-052, BR-TEN-054

**Rationale**

Prevent duplicate or ambiguous contractual rental charge generation.

**Conditions**

The proposed MVP permits exactly one effective base rental obligation for each date requiring ordinary rent.

Successive base rental obligation periods must not overlap.

Required rental obligation coverage must not contain unintended gaps.

Approved rent-free periods must remain explicitly identifiable.

Other financial obligations must remain distinguishable from base rental obligations.

Concurrent obligation modifications must preserve period exclusivity and required coverage.

**Verification Criteria**

- Overlapping base rental obligations are rejected.
- Adjacent obligation periods are permitted.
- Unintended gaps are prevented.
- Approved concessions remain distinguishable.
- Concurrent changes preserve obligation consistency.

### BR-TEN-054 - Rental Obligation Amendment Consistency

**Rule Statement**

Changes to committed rental obligations must preserve historical rental terms and applicable financial transaction integrity.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Obligation, Rental Agreement, Rent Charge
- **Requirement References:** FR-TEN-009, FR-TEN-004, FR-FIN-007
- **User Story References:** US-TEN-009, US-TEN-004
- **Related Business Rules:** BR-TEN-030, BR-TEN-053

**Rationale**

Prevent rent changes from silently rewriting historical contractual or financial information.

**Conditions**

Rental obligation amendments may modify:

- Rental amount.
- Rental frequency.
- Billing anchor.
- Effective period.
- Other approved rental terms.

Amendments must establish explicit effective boundaries.

Previous rental obligation information must remain preserved.

Future amendments must not alter earlier effective rental terms.

Changes affecting already generated charges must follow applicable financial adjustment rules.

The system must not independently determine that a rent increase satisfies statutory notice or frequency restrictions without an approved regulatory policy.

**Verification Criteria**

- Valid rental amendments preserve previous terms.
- Future amendments do not prematurely affect current obligations.
- Existing financial transactions remain protected.
- Conflicting obligation periods are rejected.
- Coordinated amendments remain atomic.

### BR-TEN-055 - Rental Charge Generation Eligibility

**Rule Statement**

Ordinary rental charges may be generated only from eligible contractual rental obligations and applicable tenancy periods.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation, Rent Charge
- **Requirement References:** FR-TEN-009, FR-FIN-001
- **User Story References:** US-TEN-009
- **Related Business Rules:** BR-TEN-036, BR-TEN-052, BR-TEN-053

**Rationale**

Ensure generated financial obligations originate from authoritative contractual information.

**Conditions**

Rental charge eligibility must consider:

- Tenancy commitment and lifecycle information.
- Applicable contractual period.
- Effective rental obligation.
- Applicable billing period.
- Applicable charge generation policy.
- Existing generated charges.

Draft tenancies must not generate committed rental charges.

Cancelled tenancies must not generate new ordinary rental charges.

Concluded tenancies may remain eligible for authorised processing of previously incurred obligations.

Advance rental charges for scheduled tenancies require an explicitly approved financial policy.

Charge generation must not independently extend a tenancy's contractual period.

**Verification Criteria**

- Eligible rental obligations may generate charges.
- Draft tenancies cannot generate committed charges.
- Charges do not extend beyond applicable contractual boundaries.
- Historical obligation processing remains distinguishable.
- Repeated processing does not create duplicate charges.

### BR-TEN-056 - Financial Obligation Continuity

**Rule Statement**

Tenancy lifecycle and contractual participation changes must not independently erase valid financial obligations or historical financial transactions.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Obligation, Rent Charge, Payment, Payment Allocation
- **Requirement References:** FR-TEN-007, FR-TEN-009, FR-FIN-005, FR-FIN-008
- **User Story References:** US-TEN-007, US-TEN-009, US-TEN-011
- **Related Business Rules:** BR-TEN-045, BR-TEN-054

**Rationale**

Preserve financial accountability independently of contractual lifecycle changes.

**Conditions**

The following operations must not independently erase financial obligations:

- Tenant association termination.
- Rental agreement amendment.
- Tenancy renewal.
- Tenancy expiration.
- Tenancy termination.
- Tenancy cancellation.
- Property archival.
- Account suspension.

Outstanding balances must remain available for authorised financial management.

Any adjustment, waiver, credit or reversal must follow applicable Financial Management business rules.

Historical financial records must retain identifiable tenancy relationships.

**Verification Criteria**

- Terminated tenancies retain outstanding balances.
- Renewal preserves historical transactions.
- Tenant association changes do not independently erase debt.
- Financial adjustments remain explicitly attributable.

## 12. Tenancy Resource Access

### BR-TEN-057 - Tenancy-Derived Resource Access

**Rule Statement**

Tenancy-derived resource access must be restricted to authorised information associated with an actor's applicable contractual or operational relationship.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenancy Tenant, Property Ownership, Manager Assignment, User
- **Requirement References:** FR-IAM-009, FR-TEN-003, FR-TEN-008
- **User Story References:** US-TEN-003, US-TEN-008
- **Related Business Rules:** BR-PRP-033, BR-PRP-040

**Rationale**

Provide appropriate tenancy information without exposing unrelated or unnecessarily confidential stakeholder information.

**Conditions**

Tenant-derived access must consider:

- User account eligibility.
- Agency eligibility.
- Applicable tenant association.
- Effective participation information.
- Resource-specific permission.

A tenant must not automatically receive access to:

- Unrelated tenancies.
- Unrelated property information.
- Other tenants' confidential personal information.
- Internal agency communications.
- Unauthorised owner information.
- Unrelated financial transactions.

Property owner access must remain limited to authorised tenancy information concerning associated properties.

Contractor access must remain limited to information necessary for authorised maintenance responsibilities.

Pre-commencement access to agreement information requires an explicitly approved permission policy.

**Verification Criteria**

- Eligible tenants may access authorised tenancy information.
- Unrelated tenancy information remains inaccessible.
- Co-tenant confidential information remains protected.
- Property owner and contractor access remains appropriately restricted.

### BR-TEN-058 - Tenancy Access Revocation

**Rule Statement**

Ending or invalidating a tenancy-related access relationship must revoke permissions derived exclusively from that relationship.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenancy Tenant, User
- **Requirement References:** FR-IAM-009, FR-TEN-007
- **User Story References:** US-TEN-007, US-TEN-008
- **Related Business Rules:** BR-TEN-045, BR-TEN-057

**Rationale**

Prevent former tenants from retaining obsolete operational access.

**Conditions**

Ordinary current tenancy-derived access must cease when:

- Effective tenant participation ends.
- Effective tenancy termination occurs.
- Confirmed tenancy expiration occurs.
- The applicable access relationship becomes ineligible.
- The user account becomes ineligible.

Independent valid access relationships must remain separately evaluated.

Historical access to personal rental agreements, payment records and outstanding obligations must follow an explicitly approved historical access policy.

Existing authentication sessions must not bypass effective resource access revocation.

**Verification Criteria**

- Ended associations no longer grant ordinary current access.
- Concluded tenancies revoke applicable operational access.
- Existing sessions cannot bypass revocation.
- Independent valid access relationships remain unaffected.
- Historical access follows the approved policy.

## 13. Tenancy Documentation Management

### BR-TEN-059 - Tenancy Document Association

**Rule Statement**

Every tenancy document must possess an identifiable association with its authorised tenancy-related contractual context.

**Attributes**

- **Category:** Structural
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement, Tenancy Document
- **Requirement References:** FR-TEN-010, DR-STO-002
- **User Story References:** US-TEN-010
- **Related Business Rules:** BR-TEN-026, BR-TEN-060

**Rationale**

Ensure tenancy documentation remains correctly attributable and organisationally scoped.

**Conditions**

Where tenancy documentation functionality is implemented:

- Every document must possess an identifiable tenancy context.
- Associated agreement information must be valid.
- Document ownership must resolve to the applicable agency.
- Document metadata must identify its purpose.
- Files must satisfy supported format and size restrictions.

Documents must not be associated with unrelated agency resources.

**Verification Criteria**

- Documents reference valid tenancy contexts.
- Cross-agency associations are rejected.
- Unsupported file information is rejected.
- Failed uploads do not establish misleading available document records.

### BR-TEN-060 - Tenancy Document Access Restrictions

**Rule Statement**

Tenancy document access must be independently evaluated according to applicable document permissions and information sensitivity.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Tenancy Document, User
- **Requirement References:** FR-TEN-010, FR-IAM-009, NFR-PRV-002
- **User Story References:** US-TEN-010
- **Related Business Rules:** BR-TEN-057, BR-TEN-058

**Rationale**

Prevent disclosure of confidential contractual and personal documentation.

**Conditions**

Access to a tenancy must not automatically grant access to every associated document.

Document access must consider:

- Organisational ownership.
- Document classification.
- Applicable stakeholder relationship.
- Resource access permission.
- Information sensitivity.
- Applicable disclosure restrictions.

Direct file retrieval must remain subject to effective authorisation.

**Verification Criteria**

- Authorised actors may retrieve eligible documents.
- Unauthorised retrieval is prevented.
- Tenancy access does not bypass document-specific restrictions.
- Direct file access preserves organisational isolation.

### BR-TEN-061 - Tenancy Document Historical Preservation

**Rule Statement**

Tenancy document replacement, archival and disposal must preserve applicable contractual history and retention requirements.

**Attributes**

- **Category:** Historical
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Tenancy Document, Rental Agreement
- **Requirement References:** FR-TEN-010, FR-TEN-011, DR-RET-002
- **User Story References:** US-TEN-010, US-TEN-011
- **Related Business Rules:** BR-TEN-028, BR-TEN-062

**Rationale**

Prevent required contractual evidence from being silently overwritten or improperly destroyed.

**Conditions**

Required historical agreement documents must remain identifiable.

Superseded documents must remain distinguishable from current documents.

Tenancy conclusion must not independently destroy associated documents.

Permanent disposal must satisfy applicable retention and privacy requirements.

**Verification Criteria**

- Required historical documents remain identifiable.
- Superseded documents remain distinguishable.
- Tenancy termination preserves required documentation.
- Unauthorised disposal is rejected.

## 14. Tenancy History and Accountability

### BR-TEN-062 - Historical Tenancy Record Preservation

**Rule Statement**

Tenancy operations must preserve historical contractual and operational information required for accountability and dependent business relationships.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Tenancy Tenant, Rental Agreement, Rental Obligation
- **Requirement References:** FR-TEN-011, DR-RET-002, DR-AUD-002
- **User Story References:** US-TEN-011
- **Related Business Rules:** BR-TEN-025, BR-TEN-028, BR-TEN-056

**Rationale**

Maintain an interpretable history of tenancy participation and contractual terms.

**Conditions**

Required historical information may include:

- Tenancy identity.
- Associated rental unit.
- Organisational ownership.
- Contractual commencement and ending information.
- Historical tenant participation.
- Historical rental agreement terms.
- Historical rental obligations.
- Renewal information.
- Termination and cancellation information.
- Lifecycle transition history.
- Required financial relationships.

Historical information must remain retrievable by appropriately authorised actors.

Historical preservation must remain subject to applicable retention and privacy policies.

**Verification Criteria**

- Historical tenancy periods remain identifiable.
- Previous contractual participants remain identifiable.
- Previous rental terms remain preserved.
- Tenancy conclusion does not erase historical relationships.

### BR-TEN-063 - Tenancy Management Activity Accountability

**Rule Statement**

Designated tenancy management operations must retain sufficient protected audit information to establish the responsible actor, affected resource, operation and outcome.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, User, Audit Record
- **Requirement References:** NFR-SEC-008, DR-AUD-002, FR-ADM-005
- **User Story References:** US-TEN-001, US-TEN-004, US-TEN-006, US-TEN-007, US-TEN-011
- **Related Business Rules:** BR-TEN-062

**Rationale**

Support investigation and accountability for significant contractual changes.

**Conditions**

Designated auditable activities include:

- Tenancy creation.
- Tenancy commitment.
- Tenant association changes.
- Rental agreement amendments.
- Tenancy commencement.
- Tenancy renewal.
- Periodic continuation.
- Tenancy expiration.
- Tenancy termination.
- Tenancy cancellation.
- Rental obligation amendments.
- Significant historical corrections.

Required audit information must remain consistent with committed business outcomes.

Audit information must not contain unnecessary confidential personal information or authentication credentials.

**Verification Criteria**

- Designated operations produce required audit information.
- Significant changes remain attributable.
- Successful and unsuccessful outcomes remain distinguishable.
- Audit records remain protected against unauthorised modification.

### BR-TEN-064 - Tenancy Record Disposal Eligibility

**Rule Statement**

Permanent disposal of tenancy-related information must occur only through explicitly authorised operations satisfying applicable retention, privacy and relationship integrity requirements.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Tenancy, Rental Agreement, Tenancy-Owned Business Record
- **Requirement References:** FR-TEN-011, DR-ARC-003, DR-ARC-004, DR-RET-003
- **User Story References:** US-TEN-011
- **Related Business Rules:** BR-TEN-056, BR-TEN-062

**Rationale**

Prevent destructive deletion from compromising contractual and financial accountability.

**Conditions**

Permanent disposal must consider:

- Historical contractual relationships.
- Outstanding rental obligations.
- Historical financial transactions.
- Tenant participation history.
- Required rental agreement information.
- Maintenance and communication history.
- Applicable audit information.
- Retention obligations.
- Referential integrity.

The proposed MVP does not establish a general self-service permanent tenancy deletion workflow.

Disposal of uncommitted drafts may be supported through a separately approved policy.

**Verification Criteria**

- Ordinary tenancy operations cannot destroy required contractual history.
- Concluded tenancies retain dependent financial information.
- Prohibited destructive deletion is rejected.
- Approved disposal preserves applicable integrity requirements.

## 15. Lifecycle Definitions

### 15.1 Tenancy Lifecycle States

| State      | Description                                                                             | Period Reservation               | Current Occupancy               |
|------------|-----------------------------------------------------------------------------------------|----------------------------------|---------------------------------|
| Draft      | Tenancy is being prepared and has not been committed.                                   | No                               | No                              |
| Scheduled  | Tenancy has been committed but has not commenced.                                       | Yes                              | No before commencement          |
| Active     | Tenancy has commenced and remains contractually effective.                              | Yes                              | Yes during effective occupation |
| Expired    | Tenancy has reached its applicable ending boundary and conclusion has been established. | Historical period only           | No after conclusion             |
| Terminated | Tenancy has concluded through a recorded termination operation.                         | Historical effective period only | No after termination            |
| Cancelled  | Tenancy has been withdrawn before commencement.                                         | No                               | No                              |

Current occupancy must additionally consider authoritative effective dates and confirmed contractual information.

### 15.2 Tenancy State Transitions

| Current State | Operation                   | Resulting State | Preconditions                                                 | Business Rule References      |
|---------------|-----------------------------|-----------------|---------------------------------------------------------------|-------------------------------|
| None          | Create tenancy              | Draft           | Valid creation information and applicable authority.          | BR-TEN-001 through BR-TEN-006 |
| Draft         | Commit tenancy              | Scheduled       | All commitment prerequisites satisfied.                       | BR-TEN-034                    |
| Draft         | Cancel tenancy              | Cancelled       | Authorised cancellation.                                      | BR-TEN-046                    |
| Scheduled     | Commence tenancy            | Active          | Applicable commencement boundary and prerequisites satisfied. | BR-TEN-035, BR-TEN-036        |
| Scheduled     | Amend or renew tenancy      | Scheduled       | Valid contractual amendment or renewal.                       | BR-TEN-031, BR-TEN-037        |
| Scheduled     | Cancel tenancy              | Cancelled       | Applicable cancellation prerequisites satisfied.              | BR-TEN-046                    |
| Active        | Amend tenancy               | Active          | Valid contractual amendment.                                  | BR-TEN-029 through BR-TEN-031 |
| Active        | Renew by extension          | Active          | Applicable renewal prerequisites satisfied.                   | BR-TEN-037 through BR-TEN-039 |
| Active        | Continue periodically       | Active          | Confirmed continuation information.                           | BR-TEN-040                    |
| Active        | Record future termination   | Active          | Valid confirmed future ending boundary.                       | BR-TEN-042 through BR-TEN-044 |
| Active        | Apply effective termination | Terminated      | Effective termination boundary reached.                       | BR-TEN-044, BR-TEN-045        |
| Active        | Confirm expiration          | Expired         | Ending boundary reached and conclusion established.           | BR-TEN-041                    |

Undefined transitions are prohibited unless established through an approved business rule change.

### 15.3 Tenancy State Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft: Create tenancy

    Draft --> Scheduled: Commit tenancy
    Draft --> Cancelled: Cancel draft

    Scheduled --> Active: Commence tenancy
    Scheduled --> Cancelled: Cancel commitment
    Scheduled --> Scheduled: Amend or renew

    Active --> Active: Amend agreement
    Active --> Active: Renew by extension
    Active --> Active: Continue periodically
    Active --> Active: Record future termination

    Active --> Expired: Confirm expiration
    Active --> Terminated: Effective termination

    Expired --> [*]
    Terminated --> [*]
    Cancelled --> [*]
```

A successor tenancy created through renewal possesses its own lifecycle.

### 15.4 Independent Tenancy Concepts

| Concept            | Example Values                       | Meaning                                            |
|--------------------|--------------------------------------|----------------------------------------------------|
| Lifecycle State    | Draft, Scheduled, Active, Terminated | Operational contractual lifecycle.                 |
| Tenancy Type       | Fixed-Term, Periodic                 | Contractual period structure.                      |
| Payment Status     | Paid, Partially Paid, Outstanding    | Financial settlement information.                  |
| Occupancy          | Occupied, Vacant                     | Effective contractual occupation of a rental unit. |
| Ending Information | Scheduled, Confirmed, Unresolved     | Information concerning contractual conclusion.     |

These concepts must not be combined into one independently editable status attribute.

## 16. Conceptual Relationship Model

### 16.1 Tenancy Relationships

| Source Entity | Target Entity            | Cardinality                                     |
|---------------|--------------------------|-------------------------------------------------|
| Rental Unit   | Tenancy                  | One-to-many over time                           |
| Tenancy       | Tenancy Tenant           | One-to-many                                     |
| Tenant        | Tenancy Tenant           | One-to-many                                     |
| Tenancy       | Rental Agreement Version | One-to-many                                     |
| Tenancy       | Rental Obligation        | One-to-many over time                           |
| Tenancy       | Tenancy Document         | One-to-many, where supported                    |
| Tenancy       | Rent Charge              | One-to-many                                     |
| Tenancy       | Payment                  | One-to-many                                     |
| Tenancy       | Lifecycle History        | One-to-many                                     |
| Tenancy       | Successor Tenancy        | Zero-to-one under proposed linear renewal model |

These relationships establish conceptual business cardinalities rather than final database table definitions.

### 16.2 Conceptual Relationship Diagram

```mermaid
erDiagram
    AGENCY ||--o{ PROPERTY : manages

    PROPERTY ||--o{ RENTAL_UNIT : contains

    RENTAL_UNIT ||--o{ TENANCY : accommodates

    TENANCY ||--o{ TENANCY_TENANT : includes
    TENANT ||--o{ TENANCY_TENANT : participates_in

    TENANCY ||--o{ RENTAL_AGREEMENT_VERSION : establishes
    TENANCY ||--o{ RENTAL_OBLIGATION : defines

    TENANCY ||--o{ TENANCY_DOCUMENT : contains
    TENANCY ||--o{ TENANCY_STATUS_HISTORY : records

    TENANCY ||--o{ RENT_CHARGE : incurs
    TENANCY ||--o{ PAYMENT : receives

    RENTAL_OBLIGATION ||--o{ RENT_CHARGE : generates
```

The final domain model and database schema shall establish the technical representation of these relationships.

### 16.3 Multiple Tenant Example

    Property: 15 Example Street

        Rental Unit: Main Dwelling

            Tenancy: TEN-001

                Tenant Association: Tenant A
                Tenant Association: Tenant B

                Rental Agreement: Version 1

                Rental Obligation:
                    Amount: AUD 550.00
                    Frequency: Weekly

The tenancy establishes one contractual rental obligation of AUD 550.00 per week.

The existence of two tenants does not establish two independent weekly obligations of AUD 550.00.

## 17. Tenancy Period and Overlap Policy

### 17.1 Effective Period Convention

The proposed internal convention represents tenancy periods as:

    [Start, End)

Where:

- Start is inclusive.
- End is exclusive.
- An absent End represents an unbounded period.

For example, a contractual period commencing on 1 January and including 30 June as the final occupation date is represented internally as:

    [2026-01-01, 2026-07-01)

The original contractual date information must remain accurately presentable.

### 17.2 Period Overlap Determination

Two bounded periods overlap when:

    Period A Start < Period B End
    AND
    Period B Start < Period A End

For overlap evaluation, an absent ending boundary is treated as unbounded.

The rule applies only to periods that reserve or represent effective contractual occupation of the same rental unit.

### 17.3 Overlap Decision Table

| Existing Period    | Proposed Period    | Overlap | Outcome                       |
|--------------------|--------------------|---------|-------------------------------|
| [1 Jan, 1 Jul)     | [1 Jul, 1 Dec)     | No      | Permit if otherwise eligible. |
| [1 Jan, 1 Jul)     | [1 Jun, 1 Dec)     | Yes     | Reject commitment.            |
| [1 Jan, 1 Jul)     | [1 Feb, 1 Mar)     | Yes     | Reject commitment.            |
| [1 Jan, 1 Jul)     | [1 Jan, 1 Jul)     | Yes     | Reject commitment.            |
| [1 Jan, Unbounded) | [1 Jul, 1 Dec)     | Yes     | Reject commitment.            |
| [1 Jan, 1 Jul)     | [1 Aug, Unbounded) | No      | Permit if otherwise eligible. |

All examples assume the same rental unit and an existing committed or historically effective tenancy.

### 17.4 Draft and Committed Period Treatment

| Existing Tenancy              | Proposed Operation     | Conflicting Period                    | Outcome                                                       |
|-------------------------------|------------------------|---------------------------------------|---------------------------------------------------------------|
| Draft                         | Create draft           | Yes                                   | Permit draft preparation.                                     |
| Draft                         | Commit another tenancy | Yes                                   | Permit if otherwise eligible.                                 |
| Scheduled                     | Create draft           | Yes                                   | Permit preparation with conflict information where supported. |
| Scheduled                     | Commit another tenancy | Yes                                   | Reject.                                                       |
| Active                        | Commit another tenancy | Yes                                   | Reject.                                                       |
| Cancelled before commencement | Commit another tenancy | Yes                                   | Permit if otherwise eligible.                                 |
| Terminated                    | Commit another tenancy | Overlaps actual historical occupation | Reject.                                                       |

### 17.5 Concurrent Commitment Example

Two authorised property managers attempt to commit different tenancies for the same rental unit and overlapping periods.

Both operations initially observe that no conflicting committed tenancy exists.

The final committed system state must contain no more than one of the conflicting commitments.

The unsuccessful operation must:

- Receive an identifiable conflict outcome.
- Preserve previously committed valid information.
- Avoid establishing partial contractual relationships.
- Avoid generating duplicate dependent business consequences.

### 17.6 Unresolved Fixed-Term Conclusion

Where a fixed contractual ending date has passed but continuation or conclusion has not been established:

- The tenancy must be identified for operational review.
- The rental unit must not be treated as conclusively available solely because the fixed term has ended.
- New conflicting commitments must remain restricted until authoritative continuation or conclusion information is established.
- Historical contractual information must remain preserved.

The final reservation policy for unresolved continuation requires approval.

## 18. Tenant Participation Policy

### 18.1 Participation Eligibility Model

    Tenant Participation Eligible =
        Tenant Record Valid
        AND Tenancy Eligible
        AND Organisational Context Consistent
        AND Participation Period Valid
        AND Association Unique
        AND Applicable Contractual Conditions Satisfied

Association management additionally requires an authorised requesting actor.

### 18.2 Minimum Participation Coverage

For every effective date within a committed tenancy's contractual period:

    Effective Contractual Tenant Count >= 1

Authentication eligibility must not independently determine contractual participant count.

A suspended user account may remain associated with a valid contractual tenant.

### 18.3 Participation Change Examples

| Scenario                                                                            | Expected Outcome                                                                                |
|-------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| Add a second distinct tenant to an eligible tenancy.                                | Permit through an authorised contractual operation.                                             |
| Add the same tenant twice for overlapping periods.                                  | Reject.                                                                                         |
| End one association while another remains effective.                                | Permit if contractual prerequisites are satisfied.                                              |
| End the final association without concluding or replacing the tenancy relationship. | Reject.                                                                                         |
| Replace one tenant with another at the same effective boundary.                     | Permit if coordinated consistently.                                                             |
| Suspend a tenant's user account.                                                    | Revoke applicable authentication access without independently ending contractual participation. |

### 18.4 Participation and Financial Liability

Tenant participation must remain distinguishable from financial liability allocation.

The proposed MVP manages rental obligations at tenancy level.

The system must not independently infer:

- Equal liability among tenants.
- Individual liability percentages.
- Release from historical liability.
- Joint or several liability outcomes.

Individual liability management requires an explicitly approved contractual and financial policy.

## 19. Tenancy Commitment and Commencement Policy

### 19.1 Commitment Eligibility Model

    Tenancy Commitment Eligible =
        Actor Eligible
        AND Commitment Permission Granted
        AND Agency Eligible
        AND Property Eligible
        AND Rental Unit Eligible
        AND Tenancy Information Valid
        AND Contractual Period Valid
        AND No Conflicting Commitment
        AND Tenant Participation Valid
        AND Rental Agreement Valid
        AND Rental Obligation Valid
        AND Applicable Confirmation Recorded

Failure of any mandatory condition must prevent commitment.

### 19.2 Commencement Eligibility Model

    Tenancy Commencement Eligible =
        Tenancy Committed
        AND Commencement Boundary Reached
        AND Required Contractual Information Valid
        AND Applicable Participation Valid
        AND Applicable Commencement Restrictions Satisfied

Manual commencement additionally requires applicable actor authority.

### 19.3 Commitment and Commencement Distinction

Commitment establishes a recorded contractual reservation.

Commencement establishes effective operational participation.

A tenancy may be committed before its contractual commencement date.

A committed future tenancy must prevent overlapping future commitments without establishing current occupancy prematurely.

### 19.4 Commencement Processing Policy

The proposed implementation may support authorised manual commencement and automated date-based commencement.

Where automated commencement is implemented:

- Processing must use authoritative contractual information.
- Repeated execution must not duplicate consequences.
- Delayed processing must remain identifiable.
- Processing must preserve applicable lifecycle prerequisites.

The final automation policy shall be established during system design.

## 20. Renewal and Continuation Policy

### 20.1 Renewal Representation

Two conceptual renewal models are recognised.

#### Extension Model

An existing tenancy remains independently identifiable.

A contractual amendment establishes the revised period and applicable renewed terms.

#### Successor Model

A new tenancy is established with an identifiable relationship to the preceding tenancy.

The predecessor's contractual history remains preserved.

The proposed MVP should adopt a consistent primary renewal representation before implementation.

### 20.2 Extension Example

    Original Tenancy: TEN-001

    Original Contractual Period:
        [2026-01-01, 2026-07-01)

    Renewed Contractual Period:
        [2026-01-01, 2027-01-01)

    Original Agreement:
        Version 1

    Renewal Agreement:
        Version 2

The tenancy retains its identity.

Previous contractual terms remain historically identifiable.

The revised period must be evaluated against all other committed tenancies for the rental unit.

### 20.3 Successor Example

    Predecessor Tenancy: TEN-001
        Period: [2026-01-01, 2026-07-01)

    Successor Tenancy: TEN-002
        Period: [2026-07-01, 2027-01-01)

The periods remain adjacent without overlapping.

Historical financial transactions remain associated with their originating tenancy.

Outstanding balances must not be silently transferred or erased.

### 20.4 Renewal Conflict Example

    Existing Tenancy:
        [2026-01-01, 2026-07-01)

    Another Committed Tenancy:
        [2026-07-01, 2027-01-01)

    Proposed Renewal:
        Extend existing tenancy until 2027-01-01

The proposed renewal conflicts with another committed tenancy.

The renewal must be rejected unless the conflicting contractual relationship has been validly resolved through an authorised operation.

### 20.5 Periodic Continuation Example

    Original Tenancy Type:
        Fixed-Term

    Original Contractual Period:
        [2026-01-01, 2026-07-01)

    Confirmed Continuation:
        Periodic from 2026-07-01

    Resulting Effective Occupation:
        Continuing without a predetermined ending boundary

The original fixed-term information must remain preserved.

The continuation must not establish duplicate contractual occupation records.

## 21. Termination and Conclusion Policy

### 21.1 Termination Eligibility Model

    Tenancy Termination Eligible =
        Actor Eligible
        AND Termination Permission Granted
        AND Tenancy Lifecycle Eligible
        AND Effective Ending Boundary Valid
        AND Required Termination Information Present
        AND Applicable Contractual Confirmation Recorded

Outstanding financial balance is not independently a termination eligibility condition.

### 21.2 Future Termination Example

    Tenancy Commencement:
        2026-01-01

    Original Contractual Ending Boundary:
        2027-01-01

    Termination Recorded:
        2026-08-15

    Confirmed Effective Ending Boundary:
        2026-09-01

Before 1 September:

- The tenancy remains contractually effective.
- Applicable rental obligations continue.
- Ordinary current tenant access remains subject to eligibility.

From 1 September:

- Contractual occupation has concluded.
- Ordinary current tenancy-derived access is revoked.
- Future ordinary rental obligations cease.
- Historical and outstanding financial information remains preserved.

### 21.3 Conclusion Decision Table

| Scenario                                                                | Outcome                              |
|-------------------------------------------------------------------------|--------------------------------------|
| Draft withdrawn before commitment.                                      | Cancelled.                           |
| Committed tenancy validly withdrawn before commencement.                | Cancelled.                           |
| Active tenancy reaches confirmed natural conclusion.                    | Expired.                             |
| Active tenancy concludes through recorded termination.                  | Terminated.                          |
| Fixed-term date passes but contractual continuation remains unresolved. | Operational review required.         |
| Fixed-term tenancy continues periodically.                              | Active with recorded continuation.   |
| Tenant user account suspended.                                          | No independent lifecycle transition. |
| Rental balance remains outstanding.                                     | No independent lifecycle transition. |

### 21.4 Termination and Financial Obligations

Tenancy termination concludes applicable future ordinary contractual rental obligations.

It does not independently settle previously incurred financial obligations.

For example:

    Outstanding Rental Charges:
        AUD 800.00

    Allocated Payments:
        AUD 500.00

    Outstanding Balance:
        AUD 300.00

Following valid tenancy termination:

    Outstanding Balance:
        AUD 300.00

Any subsequent payment, adjustment or reversal must follow applicable Financial Management business rules.

## 22. Rental Obligation Policy

### 22.1 Contractual Obligation and Financial Transaction Distinction

| Concept             | Meaning                                                                     |
|---------------------|-----------------------------------------------------------------------------|
| Rental Agreement    | Recorded contractual terms governing the tenancy.                           |
| Rental Obligation   | Effective rental amount, frequency and billing terms.                       |
| Rent Charge         | Individual financial obligation generated for an applicable billing period. |
| Payment             | Recorded receipt of money.                                                  |
| Payment Allocation  | Application of recorded payment value to an eligible charge.                |
| Outstanding Balance | Financial amount remaining unpaid under applicable accounting rules.        |

These concepts must remain independently identifiable.

### 22.2 Effective Rental Obligation Determination

A rental obligation is effective when:

    Obligation Start <= Evaluation Date
    AND
    (
        Obligation End is absent
        OR Evaluation Date < Obligation End
    )

The evaluation date must additionally fall within the applicable tenancy contractual period.

### 22.3 Rental Obligation Amendment Example

| Obligation | Weekly Amount | Effective From | Effective Until |
|------------|--------------:|----------------|-----------------|
| Original   |    AUD 500.00 | 2026-01-01     | 2026-07-01      |
| Amended    |    AUD 550.00 | 2026-07-01     | None            |

For an eligible contractual date before 1 July, the original rental amount applies.

For an eligible contractual date on or after 1 July, the amended rental amount applies.

Historical rental charges must not be recalculated solely because the current rental amount has changed.

Where a billing period crosses an amendment boundary, the applicable financial proration policy must determine the resulting charge.

### 22.4 Rental Frequency Conventions

| Frequency   | Proposed Interval                                           |
|-------------|-------------------------------------------------------------|
| Weekly      | Seven calendar days.                                        |
| Fortnightly | Fourteen calendar days.                                     |
| Monthly     | Calendar-month recurrence using an approved billing anchor. |

A monthly recurrence must not be implemented as a fixed thirty-day interval.

The treatment of month-end anchors, partial periods and rounding shall be established in the Financial Management Business Rules.

### 22.5 Rental Obligation Decision Table

| Scenario                                               | Outcome                                              |
|--------------------------------------------------------|------------------------------------------------------|
| Valid positive rental amount and supported frequency.  | Accept if otherwise eligible.                        |
| Negative rental amount.                                | Reject.                                              |
| Unsupported rental frequency.                          | Reject.                                              |
| Overlapping base rental obligation periods.            | Reject.                                              |
| Adjacent base rental obligation periods.               | Permit if otherwise eligible.                        |
| Unintended gap in required rental obligation coverage. | Reject.                                              |
| Explicitly approved rent-free period.                  | Permit under approved concession policy.             |
| Future rental amendment.                               | Preserve current terms until the effective boundary. |
| Amendment affecting existing charges.                  | Apply approved financial adjustment policy.          |

## 23. Tenancy Authorisation Policy

### 23.1 Conceptual Tenancy Management Authority

The following table establishes high-level access boundaries rather than the final operation-level permission matrix.

| Operation                  | Agency Administrator       | Property Manager           | Property Owner                 | Tenant                    | Contractor                     |
|----------------------------|----------------------------|----------------------------|--------------------------------|---------------------------|--------------------------------|
| Create tenancy             | Permitted                  | If authorised              | Prohibited                     | Prohibited                | Prohibited                     |
| View tenancy information   | Agency-scoped              | Authorised resources       | Limited associated information | Own authorised tenancy    | Necessary job information only |
| Modify tenancy information | Permitted                  | If authorised              | Not granted by default         | Prohibited                | Prohibited                     |
| Manage tenant associations | Permitted                  | If authorised              | Prohibited                     | Prohibited                | Prohibited                     |
| Manage rental agreements   | Permitted                  | If authorised              | Not granted by default         | Prohibited                | Prohibited                     |
| Commit tenancy             | Permitted                  | If authorised              | Prohibited                     | Prohibited                | Prohibited                     |
| Commence tenancy           | Permitted                  | If authorised              | Prohibited                     | Prohibited                | Prohibited                     |
| Renew tenancy              | Permitted                  | If authorised              | Prohibited                     | Prohibited                | Prohibited                     |
| Record termination         | Permitted                  | If authorised              | Prohibited                     | Prohibited                | Prohibited                     |
| Manage rental obligations  | Permitted                  | If authorised              | Not granted by default         | Prohibited                | Prohibited                     |
| View tenancy documents     | Subject to document access | Subject to document access | Authorised documents           | Authorised documents      | Necessary authorised documents |
| View tenancy history       | Subject to permissions     | Authorised resources       | Limited associated history     | Approved personal history | Not granted by default         |

All operations remain subject to account, agency, resource and business eligibility.

Platform administrative authority does not automatically establish unrestricted tenancy access.

### 23.2 Independent Access Relationships

A user may possess multiple independent relationships concerning a tenancy.

For example, a user may be:

- A contractual tenant.
- An agency staff member.
- An associated property owner.

Each relationship must be evaluated independently.

Revoking one relationship must not independently revoke another valid relationship.

### 23.3 Historical Access Considerations

Former tenants may require access to:

- Their previous rental agreement information.
- Their historical payment records.
- Outstanding financial obligations.
- Other authorised personal tenancy information.

Historical access must not independently grant continued access to:

- Current property occupants.
- New tenancy information.
- Current maintenance communications.
- Unrelated agency operational records.

The final historical access policy requires approval.

## 24. Shared Operational Conventions

### 24.1 Tenancy Conventions

| Concept                  | Convention                                                        |
|--------------------------|-------------------------------------------------------------------|
| Tenancy Identity         | Unique and stable internal identity.                              |
| Rental Unit Relationship | Exactly one rental unit.                                          |
| Organisational Ownership | Inherited from associated property context.                       |
| Initial Lifecycle State  | Draft.                                                            |
| Committed Period         | Exclusive against conflicting tenancies for the same rental unit. |
| Period Boundary          | Half-open date interval.                                          |
| Open-Ended Period        | Supported where applicable.                                       |
| Historical Information   | Preserved.                                                        |

### 24.2 Tenant Association Conventions

| Concept                  | Convention                                                                 |
|--------------------------|----------------------------------------------------------------------------|
| Participation Model      | Explicit tenancy-to-tenant association.                                    |
| Multiple Tenants         | Supported.                                                                 |
| Minimum Participation    | At least one effective contractual tenant throughout committed occupation. |
| Effective Period         | Half-open date interval.                                                   |
| Duplicate Participation  | Overlapping duplicate associations prohibited.                             |
| Financial Liability      | Not independently inferred from association count.                         |
| Historical Participation | Preserved.                                                                 |

### 24.3 Rental Agreement Conventions

| Concept                      | Convention                                  |
|------------------------------|---------------------------------------------|
| Agreement Representation     | Structured contractual information.         |
| Historical Terms             | Preserved through versions or amendments.   |
| Amendment Effective Boundary | Explicitly established.                     |
| Uploaded Agreement Documents | Optional supporting documentation.          |
| Legal Validity               | Not independently determined by EstateCore. |

### 24.4 Rental Obligation Conventions

| Concept                 | Convention                                              |
|-------------------------|---------------------------------------------------------|
| Currency                | AUD under proposed MVP policy.                          |
| Monetary Representation | Exact decimal values.                                   |
| Base Rental Obligation  | One effective obligation per required contractual date. |
| Rental Frequencies      | Weekly, fortnightly and monthly under proposed policy.  |
| Effective Period        | Half-open date interval.                                |
| Historical Terms        | Preserved.                                              |
| Financial Transactions  | Independently identifiable.                             |

## 25. Cross-Domain Business Rule Applicability

| Business Rule Area       | Application to Tenancy Management                                         |
|--------------------------|---------------------------------------------------------------------------|
| Organisational Ownership | Tenancy ownership resolves to the associated rental unit and property.    |
| Organisational Isolation | Tenancy resources remain inaccessible outside authorised contexts.        |
| Relationship Integrity   | Tenant, agreement and obligation relationships remain valid.              |
| Stable Identity          | Tenancy identity remains stable throughout contractual changes.           |
| Uniqueness               | Duplicate overlapping participation and obligation periods are prevented. |
| Validation               | Contractual information satisfies applicable validity constraints.        |
| Authorisation            | Tenancy operations require applicable authority.                          |
| Resource Access          | Tenant and owner access remains relationship-scoped.                      |
| Access Revocation        | Ended relationships revoke applicable operational access.                 |
| Temporal Consistency     | Contractual and obligation periods remain unambiguous.                    |
| Monetary Integrity       | Rental amounts use exact monetary representation.                         |
| Transaction Atomicity    | Coordinated contractual changes remain consistent.                        |
| Concurrency Integrity    | Concurrent commitments preserve tenancy exclusivity.                      |
| Lifecycle Integrity      | Tenancy transitions remain valid.                                         |
| Historical Preservation  | Contractual and financial history remains available.                      |
| Record Disposal          | Permanent disposal satisfies retention and integrity requirements.        |
| Audit Accountability     | Significant contractual operations remain attributable.                   |
| Privacy                  | Confidential tenant and agreement information remains protected.          |

The exact applicable cross-domain rule identifiers shall be confirmed against the maintained cross-domain business rule catalogue.

## 26. Requirement Traceability

### 26.1 Functional Requirement Coverage

| Requirement | Description                      | Associated Business Rules                                                     |
|-------------|----------------------------------|-------------------------------------------------------------------------------|
| FR-TEN-001  | Tenancy Creation                 | BR-TEN-001 through BR-TEN-013, BR-TEN-034                                     |
| FR-TEN-002  | Tenancy Information Management   | BR-TEN-006, BR-TEN-014 through BR-TEN-016, BR-TEN-046                         |
| FR-TEN-003  | Tenant Association Management    | BR-TEN-017 through BR-TEN-025, BR-TEN-057                                     |
| FR-TEN-004  | Rental Agreement Management      | BR-TEN-026 through BR-TEN-031                                                 |
| FR-TEN-005  | Tenancy Commencement             | BR-TEN-032 through BR-TEN-036                                                 |
| FR-TEN-006  | Tenancy Renewal                  | BR-TEN-037 through BR-TEN-040                                                 |
| FR-TEN-007  | Tenancy Termination              | BR-TEN-042 through BR-TEN-047, BR-TEN-056, BR-TEN-058                         |
| FR-TEN-008  | Tenancy Status Tracking          | BR-TEN-032, BR-TEN-040, BR-TEN-041, BR-TEN-047, BR-TEN-048                    |
| FR-TEN-009  | Rental Obligation Management     | BR-TEN-049 through BR-TEN-056                                                 |
| FR-TEN-010  | Tenancy Documentation Management | BR-TEN-059 through BR-TEN-061                                                 |
| FR-TEN-011  | Tenancy History                  | BR-TEN-025, BR-TEN-028, BR-TEN-039, BR-TEN-056, BR-TEN-062 through BR-TEN-064 |

Conditional rules apply only where their associated functionality has been approved and implemented.

### 26.2 Supporting Requirement Coverage

| Requirement Group | Business Rule Coverage                                                      |
|-------------------|-----------------------------------------------------------------------------|
| FR-AGY            | Organisational ownership and isolation.                                     |
| FR-IAM            | Tenant identity, contractual stakeholder associations and resource access.  |
| FR-PRP            | Rental unit eligibility, archival restrictions and occupancy determination. |
| FR-FIN            | Rental charge eligibility and financial obligation continuity.              |
| FR-MNT            | Historical maintenance relationships and restricted contractor access.      |
| FR-COM            | Contextual tenancy communications and supported notifications.              |
| FR-ADM            | Significant tenancy management activity accountability.                     |
| NFR-SEC           | Authorisation, isolation and audit protection.                              |
| NFR-PRV           | Confidential tenant and agreement information protection.                   |
| NFR-REL           | Atomic contractual operations and concurrency integrity.                    |
| DR-INT            | Tenancy identity and relationship integrity.                                |
| DR-ISO            | Organisational ownership and cross-agency restrictions.                     |
| DR-STO            | Monetary and temporal representation.                                       |
| DR-VAL            | Contractual information and effective-period validity.                      |
| DR-RET            | Historical contractual preservation.                                        |
| DR-ARC            | Record disposal eligibility.                                                |
| DR-AUD            | Tenancy management activity accountability.                                 |

### 26.3 User Story Traceability

| User Story | Associated Capability            | Associated Business Rules                 |
|------------|----------------------------------|-------------------------------------------|
| US-TEN-001 | Tenancy creation                 | BR-TEN-001 through BR-TEN-013, BR-TEN-034 |
| US-TEN-002 | Tenancy information management   | BR-TEN-014 through BR-TEN-016             |
| US-TEN-003 | Tenant association management    | BR-TEN-017 through BR-TEN-025             |
| US-TEN-004 | Rental agreement management      | BR-TEN-026 through BR-TEN-031             |
| US-TEN-005 | Tenancy commencement             | BR-TEN-034 through BR-TEN-036             |
| US-TEN-006 | Tenancy renewal                  | BR-TEN-037 through BR-TEN-040             |
| US-TEN-007 | Tenancy termination              | BR-TEN-042 through BR-TEN-047, BR-TEN-056 |
| US-TEN-008 | Tenancy status tracking          | BR-TEN-032, BR-TEN-041, BR-TEN-048        |
| US-TEN-009 | Rental obligation management     | BR-TEN-049 through BR-TEN-056             |
| US-TEN-010 | Tenancy documentation management | BR-TEN-059 through BR-TEN-061             |
| US-TEN-011 | Tenancy history                  | BR-TEN-062 through BR-TEN-064             |

## 27. Domain Dependencies

### 27.1 Prerequisite Business Rules

Tenancy Management depends on:

- [Cross-Domain Business Rules](cross-domain.md).
- [User and Access Management Business Rules](user-access-management.md).
- [Agency Management Business Rules](agency-management.md).
- [Property Management Business Rules](property-management.md).

Agency identity, rental unit identity, organisational ownership and applicable resource access functionality must be available before ordinary tenancy operations can be completed.

### 27.2 Coordinated Domain Dependencies

| Domain                                | Dependency                                                                   |
|---------------------------------------|------------------------------------------------------------------------------|
| User and Access Management            | Tenant identities, account associations and stakeholder access.              |
| Agency and Organisation Management    | Organisational ownership and staff authority.                                |
| Property and Portfolio Management     | Rental unit eligibility, archival restrictions and occupancy derivation.     |
| Financial Management                  | Rental obligations, charge generation, adjustments and outstanding balances. |
| Maintenance and Contractor Management | Tenancy-related maintenance requests and historical responsibilities.        |
| Communication and Notifications       | Contextual tenancy communication and supported notifications.                |
| Platform Administration               | Administrative activity monitoring and protected audit information.          |

Tenancy creation and contractual management must not depend on completion of payment processing functionality.

Rental obligation information must be available before ordinary rental charge generation can be completed.

### 27.3 Downstream Domain Dependencies

Tenancy Management establishes contractual information required by:

- Financial Management.
- Maintenance and Contractor Management.
- Communication and Notifications.
- Inspection Management.
- Compliance Management.
- Reporting and Analytics.

Downstream domains must preserve applicable tenancy identity, organisational ownership, contractual periods and historical integrity.

### 27.4 Implementation Sequencing Considerations

The recommended capability sequence is:

1. Tenancy identity and rental unit relationships.
2. Tenancy draft creation.
3. Tenancy period validation.
4. Tenant identity associations.
5. Multiple tenant participation.
6. Rental agreement information.
7. Rental obligation information.
8. Tenancy commitment.
9. Committed tenancy overlap prevention.
10. Concurrent commitment protection.
11. Tenancy commencement.
12. Coordinated occupancy derivation.
13. Rental agreement amendments.
14. Rental obligation amendments.
15. Tenancy renewal and continuation.
16. Tenancy expiration and termination.
17. Tenancy cancellation.
18. Tenancy-derived resource access.
19. Optional tenancy documentation.
20. Historical preservation and administrative accountability.

Organisational isolation, authorisation and applicable historical preservation must be introduced alongside the corresponding capabilities.

## 28. Unresolved Business Decisions

The following decisions require review before their proposed behaviour is treated as approved.

| Identifier | Decision                                   | Related Business Rules                    | Proposed Direction                                                                          | Status     |
|------------|--------------------------------------------|-------------------------------------------|---------------------------------------------------------------------------------------------|------------|
| BD-TEN-001 | Mandatory tenancy attributes               | BR-TEN-006                                | Establish required attributes for draft and committed tenancies.                            | Unresolved |
| BD-TEN-002 | Tenancy type support                       | BR-TEN-007                                | Support fixed-term and periodic tenancy representation.                                     | Proposed   |
| BD-TEN-003 | Contractual date boundaries                | BR-TEN-008, BR-TEN-009                    | Use half-open internal date intervals while preserving original contractual dates.          | Proposed   |
| BD-TEN-004 | Historical tenancy entry                   | BR-TEN-008                                | Permit only through explicitly authorised historical recording operations.                  | Unresolved |
| BD-TEN-005 | Draft period reservation                   | BR-TEN-011                                | Drafts do not reserve rental units.                                                         | Proposed   |
| BD-TEN-006 | Open-ended period treatment                | BR-TEN-012                                | Treat absent ending boundaries as unbounded for overlap prevention.                         | Proposed   |
| BD-TEN-007 | Tenant identity representation             | BR-TEN-018                                | Determine whether tenant records may exist before user registration.                        | Unresolved |
| BD-TEN-008 | Multiple simultaneous tenancies per tenant | BR-TEN-020                                | Permit unless an explicit contractual restriction applies.                                  | Proposed   |
| BD-TEN-009 | Minimum tenant participation               | BR-TEN-021                                | Require at least one effective contractual participant throughout committed occupation.     | Proposed   |
| BD-TEN-010 | Tenant association boundaries              | BR-TEN-022                                | Use half-open date intervals.                                                               | Proposed   |
| BD-TEN-011 | Individual tenant liability                | BR-TEN-020, BR-TEN-024                    | Manage ordinary rental obligations at tenancy level; defer individual liability allocation. | Proposed   |
| BD-TEN-012 | Rental agreement representation            | BR-TEN-026, BR-TEN-028                    | Preserve structured agreement versions or explicit amendments.                              | Unresolved |
| BD-TEN-013 | Contractual confirmation requirements      | BR-TEN-029, BR-TEN-034                    | Establish required evidence or recorded confirmations for commitment and amendments.        | Unresolved |
| BD-TEN-014 | Historical contractual corrections         | BR-TEN-030, BR-TEN-047                    | Require explicitly authorised and auditable correction operations.                          | Unresolved |
| BD-TEN-015 | Tenancy lifecycle states                   | BR-TEN-032                                | Use Draft, Scheduled, Active, Expired, Terminated and Cancelled.                            | Proposed   |
| BD-TEN-016 | Commitment operation                       | BR-TEN-034                                | Introduce an explicit commitment transition before commencement.                            | Proposed   |
| BD-TEN-017 | Commencement automation                    | BR-TEN-035, BR-TEN-036                    | Determine whether commencement is manual, automated or both.                                | Unresolved |
| BD-TEN-018 | Renewal representation                     | BR-TEN-037 through BR-TEN-039             | Select extension or successor tenancy as the primary MVP renewal model.                     | Unresolved |
| BD-TEN-019 | Periodic continuation                      | BR-TEN-040                                | Record confirmed continuation without destroying fixed-term history.                        | Proposed   |
| BD-TEN-020 | Unresolved fixed-term conclusion           | BR-TEN-041, BR-TEN-048                    | Flag for review and prevent conflicting commitments until resolved.                         | Proposed   |
| BD-TEN-021 | Expiration processing                      | BR-TEN-041                                | Require established conclusion rather than automatic legal termination inference.           | Proposed   |
| BD-TEN-022 | Termination information                    | BR-TEN-042 through BR-TEN-044             | Establish required reason, effective boundary and contractual confirmation information.     | Unresolved |
| BD-TEN-023 | Future termination representation          | BR-TEN-044                                | Retain active status until the confirmed effective ending boundary.                         | Proposed   |
| BD-TEN-024 | Cancellation scope                         | BR-TEN-046                                | Permit authorised cancellation before commencement and review requirement coverage.         | Proposed   |
| BD-TEN-025 | Terminal tenancy corrections               | BR-TEN-047                                | Exclude ordinary reactivation and define controlled corrections separately.                 | Proposed   |
| BD-TEN-026 | Supported rental frequencies               | BR-TEN-051                                | Support weekly, fortnightly and monthly frequencies.                                        | Proposed   |
| BD-TEN-027 | Rental-free periods                        | BR-TEN-050, BR-TEN-053                    | Determine whether zero-value obligations and concessions are supported.                     | Unresolved |
| BD-TEN-028 | Billing anchor policy                      | BR-TEN-051                                | Establish calendar recurrence and month-end handling in Financial Management.               | Unresolved |
| BD-TEN-029 | Rental obligation amendment policy         | BR-TEN-054                                | Preserve previous terms and establish explicit future effective periods.                    | Proposed   |
| BD-TEN-030 | Advance rental charges                     | BR-TEN-055                                | Determine whether scheduled tenancies may incur charges before commencement.                | Unresolved |
| BD-TEN-031 | Pre-commencement tenant access             | BR-TEN-057                                | Define limited access to authorised agreement information where required.                   | Unresolved |
| BD-TEN-032 | Historical tenant access                   | BR-TEN-058                                | Preserve explicitly authorised personal history and financial access.                       | Unresolved |
| BD-TEN-033 | Tenancy document policy                    | BR-TEN-059 through BR-TEN-061             | Establish document classifications, formats, limits and versioning requirements.            | Unresolved |
| BD-TEN-034 | Tenancy disposal policy                    | BR-TEN-064                                | Exclude general self-service permanent deletion from MVP.                                   | Proposed   |
| BD-TEN-035 | Jurisdiction-specific tenancy policies     | BR-TEN-040 through BR-TEN-044, BR-TEN-054 | Review applicable legal requirements before introducing automated regulatory enforcement.   | Unresolved |

Decisions affecting mandatory MVP functionality must be resolved before the affected functionality is accepted for release.

Where proposed behaviour introduces functionality beyond established requirements, the corresponding requirement and user story documentation must be reviewed before approval.

## 29. Verification Summary

### 29.1 Tenancy Creation Verification

Verification shall establish that:

- Tenancy identities remain unique and stable.
- Every tenancy references exactly one rental unit.
- Organisational ownership remains consistent.
- Creation requires applicable authority.
- Ineligible rental units cannot receive ordinary new tenancies.
- Draft and committed information requirements remain distinguishable.

### 29.2 Tenancy Period Verification

Verification shall establish that:

- Contractual periods remain valid.
- Half-open date boundaries remain consistent.
- Overlapping committed tenancies are rejected.
- Adjacent periods are permitted.
- Draft periods do not reserve rental units.
- Open-ended tenancies prevent conflicting commitments.
- Concurrent operations preserve tenancy exclusivity.
- Historical effective periods remain preserved.

### 29.3 Tenant Association Verification

Verification shall establish that:

- Tenant associations reference valid participants.
- Multiple distinct tenants may participate simultaneously.
- Required minimum participation remains satisfied.
- Duplicate overlapping associations are prevented.
- Participation periods remain consistent with tenancy periods.
- Participant changes preserve contractual validity.
- Historical participation remains available.
- Multiple tenants do not inflate rental obligations or occupancy counts.

### 29.4 Rental Agreement Verification

Verification shall establish that:

- Committed tenancies possess required agreement information.
- Agreement information remains consistent with contractual relationships.
- Committed contractual changes preserve historical terms.
- Amendments possess explicit effective boundaries.
- Future amendments do not prematurely replace current terms.
- Coordinated amendments remain atomic.
- Financial transaction integrity remains protected.

### 29.5 Lifecycle Verification

Verification shall establish that:

- Tenancy lifecycle states remain valid.
- Undefined transitions are rejected.
- Commitment requires all mandatory prerequisites.
- Future tenancies cannot commence prematurely.
- Commencement does not duplicate dependent consequences.
- Renewal preserves contractual period integrity.
- Periodic continuation preserves historical terms.
- Unconfirmed conclusion is not inferred solely from fixed-term dates.
- Terminal tenancies cannot be improperly reactivated.

### 29.6 Termination Verification

Verification shall establish that:

- Termination requires applicable authority.
- Termination possesses a valid effective boundary.
- Future termination does not prematurely end contractual occupation.
- Effective termination concludes ordinary occupancy.
- Cancellation remains restricted to eligible uncommenced tenancies.
- Outstanding financial obligations remain preserved.
- Historical contractual information remains available.

### 29.7 Rental Obligation Verification

Verification shall establish that:

- Rental obligations reference valid tenancies.
- Monetary values use exact representation.
- Supported rental frequencies remain valid.
- Rental obligation periods remain consistent.
- Conflicting base rental obligation periods are rejected.
- Required rental obligation coverage remains valid.
- Rental amendments preserve previous terms.
- Charge generation respects effective contractual information.
- Tenancy conclusion does not independently erase financial obligations.

### 29.8 Resource Access Verification

Verification shall establish that:

- Tenant access remains relationship-scoped.
- Unrelated tenancy information remains inaccessible.
- Confidential co-tenant information remains protected.
- Future associations do not grant premature ordinary access.
- Ended relationships revoke applicable access.
- Existing authentication sessions cannot bypass revocation.
- Historical access follows the approved policy.

### 29.9 Documentation and Accountability Verification

Where applicable, verification shall establish that:

- Tenancy documents reference valid contractual contexts.
- Document access remains independently authorised.
- Historical agreement documents remain preserved.
- Significant contractual operations produce required audit information.
- Historical tenancy records remain attributable.
- Permanent disposal respects applicable retention and integrity requirements.

Detailed test cases shall be established during subsequent testing and implementation activities.

## 30. Release Summary

### 30.1 MVP Business Rules

This specification establishes 64 business rules applicable to the proposed MVP Tenancy Management functionality.

| Classification | Number of Rules |
|----------------|----------------:|
| Mandatory      |              61 |
| Conditional    |               3 |
| Total          |              64 |

Conditional rules remain mandatory whenever their defined applicability conditions are satisfied.

Tenancy documentation management remains a Should Have MVP requirement.

Proposed supporting operations and policies must be reviewed against established requirements before their implementation becomes mandatory.

### 30.2 Post-MVP Considerations

Future tenancy management extensions may include:

- Rental application management.
- Applicant screening.
- Digital rental agreement signing.
- Automated agreement generation.
- Advanced contractual approval workflows.
- Tenant self-service renewal requests.
- Tenant self-service termination requests.
- Individual tenant liability allocation.
- Bond and security deposit management.
- Advanced rental concession management.
- Automated jurisdiction-specific tenancy validation.
- Regulatory notice generation.
- Advanced periodic tenancy workflows.
- Historical tenancy import tools.
- External property listing integration.
- Advanced contractual dispute management.

These considerations do not establish approved Post-MVP requirements.

Future capabilities must be assessed against established project scope and introduced through applicable requirement and business rule change management processes.

### 30.3 Release Completion Criteria

Tenancy Management functionality shall be considered eligible for release when:

- Applicable mandatory requirements have been satisfied.
- Applicable business rules have been implemented and verified.
- Tenancy identities and rental unit relationships remain valid.
- Organisational isolation has been verified.
- Committed tenancy periods remain exclusive.
- Concurrent commitment protection has been verified.
- Multiple tenant participation is supported.
- Required contractual participation remains valid.
- Historical rental agreement information remains preserved.
- Tenancy lifecycle transitions remain enforceable.
- Tenancy renewal preserves contractual integrity.
- Tenancy termination preserves outstanding obligations.
- Rental obligation effective periods remain consistent.
- Occupancy remains consistent with authoritative tenancy information.
- Effective resource access revocation has been verified.
- Historical contractual information remains available.
- Significant contractual operations remain accountable.
- Unresolved decisions affecting mandatory functionality have been resolved.
- No unresolved critical contractual integrity or organisational isolation defects remain.

## 31. Specification Maintenance

Tenancy Management business rules shall remain consistent with:

- Established project scope.
- Applicable system requirements.
- Cross-domain business rules.
- User and Access Management business rules.
- Agency and Organisation Management business rules.
- Property and Portfolio Management business rules.
- Financial Management business rules.
- Maintenance and Contractor Management business rules.
- Domain and data models.
- Security design.
- Application architecture.
- Implementation artefacts.
- Verification evidence.

Changes affecting contractual periods, tenant participation, rental agreement terms, tenancy lifecycle or rental obligations shall be assessed for their impact across all applicable functional domains.

Changes shall follow the business rule change management conventions established in the [Business Rules Specification](README.md).
