# Property and Portfolio Management Business Rules

[Business Rules Specification](README.md) | [Cross-Domain Business Rules](cross-domain.md) | [Functional Requirements](../requirements/functional/property-management.md) | [Epics, Features and User Stories](../user-stories/property-management.md)

## 1. Introduction

### 1.1 Purpose

This document establishes the business rules governing property registration, property information management, rental unit management, portfolio management, property ownership, property manager assignments, property documentation, property condition tracking and occupancy tracking within EstateCore.

The purpose of these rules is to maintain consistent representations of residential rental properties and their associated operational relationships throughout their lifecycles.

Property and Portfolio Management establishes the asset management foundation upon which tenancy, financial, maintenance, inspection, compliance and reporting functionality depends.

### 1.2 Scope

This specification establishes business rules governing:

- Property identity and organisational ownership.
- Property registration and information validity.
- Property lifecycle management.
- Property archival and restoration eligibility.
- Rental unit identity and parent relationships.
- Rental unit registration and management.
- Rental unit availability and archival.
- Portfolio retrieval and organisational isolation.
- Property ownership associations.
- Multiple property owners.
- Ownership effective periods.
- Historical ownership preservation.
- Property manager assignment eligibility.
- Management responsibility continuity.
- Property documentation management.
- Property condition tracking.
- Rental unit occupancy determination.
- Property occupancy determination.
- Historical property information preservation.
- Property management activity accountability.

These rules primarily support Minimum Viable Product (MVP) functionality and shall remain applicable to subsequent functionality where relevant.

### 1.3 Associated Epic

- **Epic Identifier:** EP-PRP
- **Epic Name:** Property and Portfolio Management
- **Epic Specification:** [Property and Portfolio Management](../user-stories/property-management.md)

### 1.4 Associated Personas

| Persona Identifier | Persona                | Relationship                                                                                                                    |
|--------------------|------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| PER-AGY            | Agency Administrator   | Oversees agency properties, ownership relationships and management responsibilities.                                            |
| PER-MGR            | Property Manager       | Manages assigned properties, rental units and associated operational information.                                               |
| PER-OWN            | Property Owner         | Accesses authorised information concerning associated properties.                                                               |
| PER-TEN            | Tenant                 | Accesses permitted property and rental unit information through tenancy participation.                                          |
| PER-CON            | Contractor             | Accesses necessary property information through authorised maintenance assignments.                                             |
| PER-PLA            | Platform Administrator | Performs explicitly authorised platform administrative operations without automatically receiving unrestricted property access. |

### 1.5 References

| Reference                                                                             | Description                                                                     |
|---------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| [Project Scope](../scope.md)                                                          | Establishes property and portfolio management boundaries.                       |
| [Property Management Requirements](../requirements/functional/property-management.md) | Establishes applicable functional requirements.                                 |
| [Tenancy Management Requirements](../requirements/functional/tenancy-management.md)   | Establishes tenancy relationships and occupancy dependencies.                   |
| [Non-Functional Requirements](../requirements/non-functional.md)                      | Establishes security, reliability and privacy requirements.                     |
| [Data Requirements](../requirements/data.md)                                          | Establishes data integrity, ownership and historical preservation requirements. |
| [Property Management Epic](../user-stories/property-management.md)                    | Establishes associated features, user stories and acceptance criteria.          |
| [User Roles and Personas](../user-stories/personas.md)                                | Establishes stakeholder responsibilities and access boundaries.                 |
| [Cross-Domain Business Rules](cross-domain.md)                                        | Establishes shared business invariants.                                         |
| [User and Access Management Business Rules](user-access-management.md)                | Establishes identity and authorisation policies.                                |
| [Agency Management Business Rules](agency-management.md)                              | Establishes organisational ownership and membership policies.                   |
| [Business Rule Conventions](README.md#2-business-rule-conventions)                    | Establishes business rule documentation conventions.                            |

## 2. Business Rule Catalogue

| Identifier | Business Rule                                    | Category      | Enforcement | Release |
|------------|--------------------------------------------------|---------------|-------------|---------|
| BR-PRP-001 | Independent Property Identity                    | Structural    | Mandatory   | MVP     |
| BR-PRP-002 | Property Organisational Ownership                | Structural    | Mandatory   | MVP     |
| BR-PRP-003 | Property Registration Authority                  | Authorisation | Mandatory   | MVP     |
| BR-PRP-004 | Property Registration Validity                   | Constraint    | Mandatory   | MVP     |
| BR-PRP-005 | Property Identification and Duplicate Prevention | Constraint    | Mandatory   | MVP     |
| BR-PRP-006 | Property Information Management Authority        | Authorisation | Mandatory   | MVP     |
| BR-PRP-007 | Property Information Validity                    | Constraint    | Mandatory   | MVP     |
| BR-PRP-008 | Protected Property Attributes                    | Authorisation | Mandatory   | MVP     |
| BR-PRP-009 | Property Lifecycle Eligibility                   | Lifecycle     | Mandatory   | MVP     |
| BR-PRP-010 | Property Archival Authority                      | Authorisation | Mandatory   | MVP     |
| BR-PRP-011 | Property Archival Eligibility                    | Constraint    | Mandatory   | MVP     |
| BR-PRP-012 | Property Archival Consequences                   | Operational   | Mandatory   | MVP     |
| BR-PRP-013 | Property Restoration Eligibility                 | Lifecycle     | Conditional | MVP     |
| BR-PRP-014 | Concurrent Property Lifecycle Integrity          | Constraint    | Mandatory   | MVP     |
| BR-PRP-015 | Independent Rental Unit Identity                 | Structural    | Mandatory   | MVP     |
| BR-PRP-016 | Rental Unit Parent Relationship                  | Structural    | Mandatory   | MVP     |
| BR-PRP-017 | Rental Unit Registration Eligibility             | Operational   | Mandatory   | MVP     |
| BR-PRP-018 | Rental Unit Identification Uniqueness            | Constraint    | Mandatory   | MVP     |
| BR-PRP-019 | Rental Unit Information Management               | Operational   | Mandatory   | MVP     |
| BR-PRP-020 | Rental Unit Lifecycle Eligibility                | Lifecycle     | Mandatory   | MVP     |
| BR-PRP-021 | Rental Unit Archival Restrictions                | Constraint    | Mandatory   | MVP     |
| BR-PRP-022 | Rental Unit Operational Availability             | Operational   | Mandatory   | MVP     |
| BR-PRP-023 | Property Portfolio Access                        | Authorisation | Mandatory   | MVP     |
| BR-PRP-024 | Portfolio Retrieval Consistency                  | Operational   | Mandatory   | MVP     |
| BR-PRP-025 | Property Ownership Association                   | Structural    | Mandatory   | MVP     |
| BR-PRP-026 | Property Owner Eligibility                       | Constraint    | Mandatory   | MVP     |
| BR-PRP-027 | Property Ownership Management Authority          | Authorisation | Mandatory   | MVP     |
| BR-PRP-028 | Multiple Property Owners                         | Structural    | Mandatory   | MVP     |
| BR-PRP-029 | Ownership Effective Periods                      | Temporal      | Mandatory   | MVP     |
| BR-PRP-030 | Ownership Association Uniqueness                 | Constraint    | Mandatory   | MVP     |
| BR-PRP-031 | Ownership Interest Validity                      | Constraint    | Conditional | MVP     |
| BR-PRP-032 | Ownership Change Consistency                     | Operational   | Mandatory   | MVP     |
| BR-PRP-033 | Ownership-Derived Access Eligibility             | Authorisation | Mandatory   | MVP     |
| BR-PRP-034 | Historical Ownership Preservation                | Historical    | Mandatory   | MVP     |
| BR-PRP-035 | Property Manager Assignment Eligibility          | Constraint    | Mandatory   | MVP     |
| BR-PRP-036 | Property Manager Assignment Authority            | Authorisation | Mandatory   | MVP     |
| BR-PRP-037 | Management Assignment Cardinality                | Constraint    | Mandatory   | MVP     |
| BR-PRP-038 | Management Assignment Effective Periods          | Temporal      | Mandatory   | MVP     |
| BR-PRP-039 | Management Responsibility Continuity             | Operational   | Mandatory   | MVP     |
| BR-PRP-040 | Management Assignment Access Revocation          | Authorisation | Mandatory   | MVP     |
| BR-PRP-041 | Historical Management Assignment Preservation    | Historical    | Mandatory   | MVP     |
| BR-PRP-042 | Property Document Association                    | Structural    | Conditional | MVP     |
| BR-PRP-043 | Property Document Access Restrictions            | Authorisation | Conditional | MVP     |
| BR-PRP-044 | Property Document Lifecycle and Preservation     | Historical    | Conditional | MVP     |
| BR-PRP-045 | Property Condition Classification                | Constraint    | Conditional | MVP     |
| BR-PRP-046 | Property Condition Change Accountability         | Historical    | Conditional | MVP     |
| BR-PRP-047 | Rental Unit Occupancy Derivation                 | Operational   | Mandatory   | MVP     |
| BR-PRP-048 | Property Occupancy Derivation                    | Operational   | Mandatory   | MVP     |
| BR-PRP-049 | Occupancy and Availability Independence          | Structural    | Mandatory   | MVP     |
| BR-PRP-050 | Occupancy Calculation Consistency                | Constraint    | Mandatory   | MVP     |
| BR-PRP-051 | Historical Occupancy Determination               | Temporal      | Mandatory   | MVP     |
| BR-PRP-052 | Property Historical Record Preservation          | Historical    | Mandatory   | MVP     |
| BR-PRP-053 | Property Management Activity Accountability      | Historical    | Mandatory   | MVP     |
| BR-PRP-054 | Property Record Disposal Eligibility             | Constraint    | Mandatory   | MVP     |

## 3. Property Identity and Registration

### BR-PRP-001 - Independent Property Identity

**Rule Statement**

Every registered property must possess a unique and stable operational identity independent of its address, owners, rental units and assigned property managers.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property
- **Requirement References:** FR-PRP-001, DR-INT-001
- **User Story References:** US-PRP-001
- **Related Business Rules:** BR-AGY-040, BR-PRP-002, BR-PRP-005

**Rationale**

Ensure properties remain consistently identifiable throughout changes to their descriptive information and operational relationships.

**Conditions**

Property identity must remain stable throughout:

- Address corrections.
- Property information modifications.
- Ownership changes.
- Property manager reassignment.
- Rental unit modifications.
- Property archival.
- Authorised restoration.

A property address must not independently constitute its internal identity.

**Verification Criteria**

- Every property possesses a unique identifier.
- Address modifications preserve property identity.
- Ownership changes preserve property identity.
- Manager reassignment preserves property identity.
- Archival preserves property identity.

### BR-PRP-002 - Property Organisational Ownership

**Rule Statement**

Every registered property must belong to exactly one agency's operational portfolio.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Property
- **Requirement References:** FR-PRP-001, FR-AGY-009, DR-ISO-001
- **User Story References:** US-PRP-001
- **Related Business Rules:** BR-AGY-040, BR-AGY-041

**Rationale**

Establish an unambiguous organisational boundary for property-related operational information.

**Conditions**

Every property must reference an identifiable agency.

Organisational ownership represents responsibility for the EstateCore operational record rather than legal ownership of the physical property.

Property ownership associations must remain distinct from organisational data ownership.

Ordinary property modification must not transfer a property record between agencies.

Separate agencies may maintain independent operational records concerning the same physical address.

The MVP does not establish a general inter-agency property transfer workflow.

**Verification Criteria**

- Every property belongs to exactly one agency.
- Properties cannot exist without identifiable organisational ownership.
- Legal ownership changes do not alter organisational ownership.
- Ordinary property modification cannot transfer records between agencies.
- Independent agency records remain isolated.

### BR-PRP-003 - Property Registration Authority

**Rule Statement**

A property may be registered only by an actor possessing the applicable property registration authority within an eligible agency.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Property, User
- **Requirement References:** FR-PRP-001, FR-IAM-007
- **User Story References:** US-PRP-001
- **Related Business Rules:** BR-AGY-042, BR-PRP-002

**Rationale**

Prevent unauthorised creation of agency-owned operational assets.

**Conditions**

Property registration requires:

- An eligible authenticated actor.
- An eligible agency context.
- Applicable property creation permission.
- Valid property information.

External stakeholder relationships must not independently grant property registration authority.

Platform administrative authority must not automatically grant property registration authority within an agency.

**Verification Criteria**

- Authorised staff may register properties.
- Unauthorised registration is rejected.
- Properties cannot be registered within unrelated agencies.
- Suspended agencies cannot exercise ordinary property registration operations.

### BR-PRP-004 - Property Registration Validity

**Rule Statement**

Property registration must establish a valid operational property record containing all mandatory property information.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Property Address
- **Requirement References:** FR-PRP-001, DR-VAL-001, DR-VAL-002
- **User Story References:** US-PRP-001
- **Related Business Rules:** BR-PRP-005, BR-PRP-007

**Rationale**

Prevent incomplete or invalid property records from entering an agency's operational portfolio.

**Conditions**

Property registration must establish:

- Identifiable organisational ownership.
- Valid mandatory property information.
- A valid initial lifecycle state.
- Required creation metadata.

Supported property information may include:

- Property address.
- Property display name or reference.
- Property classification.
- Property description.
- Other approved descriptive information.

The exact mandatory attributes shall be established during domain and data design.

The proposed MVP permits property registration before rental units, owners and property managers have been associated.

Such properties must not become eligible for tenancy creation until the applicable tenancy prerequisites are satisfied.

Registration within EstateCore does not independently establish legal title or regulatory approval.

**Verification Criteria**

- Valid property information permits registration.
- Missing mandatory information is rejected.
- Invalid property information is rejected.
- Newly registered properties possess a valid lifecycle state.
- Failed registration does not establish partial property records.

### BR-PRP-005 - Property Identification and Duplicate Prevention

**Rule Statement**

Property registration must preserve established property identity constraints and prevent unintended duplicate registration consequences.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Property Address, Property Reference
- **Requirement References:** FR-PRP-001, DR-INT-003, NFR-REL-003
- **User Story References:** US-PRP-001
- **Related Business Rules:** BR-PRP-001, BR-PRP-002

**Rationale**

Prevent ambiguous property identification and unintended duplication within an agency portfolio.

**Conditions**

Every property must possess a unique internal identifier.

Where agency-specific property reference identifiers are supported, their uniqueness scope must be explicitly established.

The proposed policy requires agency-specific property references to be unique within their owning agency.

Property addresses must not be assumed to be globally unique.

Multiple independently managed assets may share an address or address components.

Potential duplicate detection based on address information may be introduced where explicitly approved.

Repeated submission of the same registration operation must not establish unintended duplicate properties.

**Verification Criteria**

- Duplicate internal identifiers are prevented.
- Supported agency-specific references preserve their uniqueness scope.
- Identical addresses across independent agencies do not violate isolation.
- Repeated registration requests do not create unintended duplicates.

## 4. Property Information Management

### BR-PRP-006 - Property Information Management Authority

**Rule Statement**

Property information may be modified only by an actor possessing the applicable property management permission and resource access eligibility.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, User, Agency Membership
- **Requirement References:** FR-PRP-002, FR-IAM-009
- **User Story References:** US-PRP-002
- **Related Business Rules:** BR-AGY-042, BR-PRP-035

**Rationale**

Ensure property information remains under authorised operational control.

**Conditions**

Modification authority must consider:

- Agency context.
- Applicable staff permissions.
- Property management responsibilities.
- Property lifecycle eligibility.
- Applicable attribute-level restrictions.

Property owners must not automatically receive unrestricted property modification authority.

Tenants and contractors must not receive property modification authority solely through their stakeholder relationships.

**Verification Criteria**

- Authorised actors may modify eligible property information.
- Unauthorised modifications are rejected.
- Unrelated agency properties cannot be modified.
- Stakeholder associations do not independently grant staff management authority.

### BR-PRP-007 - Property Information Validity

**Rule Statement**

Property information must remain valid following every successful modification.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Property Address
- **Requirement References:** FR-PRP-002, DR-VAL-001, DR-VAL-003, DR-VAL-004
- **User Story References:** US-PRP-002
- **Related Business Rules:** BR-PRP-004, BR-PRP-008

**Rationale**

Maintain reliable property information for dependent operational processes.

**Conditions**

Property modifications must preserve:

- Mandatory attributes.
- Supported attribute formats.
- Valid property classifications.
- Applicable uniqueness constraints.
- Valid relationships with dependent resources.

Changes to descriptive property information must not silently rewrite historical contractual or financial information.

Invalid modifications must preserve previously committed valid information.

**Verification Criteria**

- Valid property modifications succeed.
- Invalid attribute values are rejected.
- Mandatory information cannot be removed improperly.
- Failed modifications preserve existing valid information.
- Historical contractual records remain unaffected.

### BR-PRP-008 - Protected Property Attributes

**Rule Statement**

Ordinary property information modification must not bypass dedicated business operations governing protected property attributes and relationships.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property
- **Requirement References:** FR-PRP-002, DR-VAL-004
- **User Story References:** US-PRP-002
- **Related Business Rules:** BR-PRP-001, BR-PRP-002, BR-PRP-009

**Rationale**

Prevent unrestricted property updates from bypassing domain-specific invariants.

**Conditions**

Protected property information includes:

- Internal property identity.
- Organisational ownership.
- Lifecycle state.
- Ownership associations.
- Property manager assignments.
- Derived occupancy information.
- Protected historical metadata.

Protected information must be modified only through applicable authorised business operations.

Derived occupancy must not be directly modified through ordinary property updates.

**Verification Criteria**

- Protected property attributes cannot be modified through ordinary updates.
- Property updates cannot transfer organisational ownership.
- Property updates cannot bypass archival restrictions.
- Derived occupancy cannot be manually overwritten.

## 5. Property Lifecycle Management

### BR-PRP-009 - Property Lifecycle Eligibility

**Rule Statement**

Every property must possess a valid lifecycle state and may transition only through explicitly supported property lifecycle operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property
- **Requirement References:** FR-PRP-001, FR-PRP-003
- **User Story References:** US-PRP-001, US-PRP-003
- **Related Business Rules:** BR-PRP-010, BR-PRP-011, BR-PRP-013

**Rationale**

Distinguish operational properties from properties no longer participating in ordinary agency operations.

**Conditions**

The proposed MVP property lifecycle contains:

- Active.
- Archived.

An active property may participate in supported operations subject to additional eligibility conditions.

An archived property must remain excluded from ordinary new operational activity.

Property lifecycle state must remain independent of:

- Occupancy.
- Physical condition.
- Ownership status.
- Management assignment status.
- Agency lifecycle state.

Agency suspension must not automatically archive associated properties.

**Verification Criteria**

- Newly registered properties enter a valid initial state.
- Eligible archival establishes the archived state.
- Undefined lifecycle transitions are rejected.
- Agency suspension does not independently archive properties.

### BR-PRP-010 - Property Archival Authority

**Rule Statement**

A property may be archived only by an actor possessing the applicable property archival authority.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, User
- **Requirement References:** FR-PRP-003, FR-IAM-007
- **User Story References:** US-PRP-003
- **Related Business Rules:** BR-PRP-006, BR-PRP-011

**Rationale**

Prevent unauthorised withdrawal of properties from an agency's operational portfolio.

**Conditions**

Property archival must require:

- An eligible actor.
- Applicable archival permission.
- An eligible agency context.
- An eligible target property.
- Satisfaction of applicable archival restrictions.

Property ownership must not independently grant archival authority.

**Verification Criteria**

- Authorised actors may archive eligible properties.
- Unauthorised archival is rejected.
- Unrelated agency properties cannot be archived.
- Archival authority does not bypass dependency restrictions.

### BR-PRP-011 - Property Archival Eligibility

**Rule Statement**

A property must not be archived while dependent operational relationships prohibit its withdrawal from active property management.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Tenancy, Maintenance Request
- **Requirement References:** FR-PRP-003, DR-INT-004
- **User Story References:** US-PRP-003
- **Related Business Rules:** BR-PRP-014, BR-PRP-021

**Rationale**

Prevent archival from invalidating active contractual and operational responsibilities.

**Conditions**

Property archival must be rejected where any associated rental unit possesses an active tenancy.

The proposed policy additionally prohibits archival where:

- A committed future tenancy exists.
- An unresolved maintenance responsibility requires the property to remain operational.
- Another explicitly established domain restriction applies.

Historical tenancies must not independently prohibit archival.

Outstanding financial balances must not be erased through archival.

The treatment of outstanding financial obligations and unresolved maintenance responsibilities requires coordination with their respective domain specifications.

Archival must not implicitly terminate dependent business relationships.

**Verification Criteria**

- Properties containing active tenancies cannot be archived.
- Historical completed tenancies do not independently prohibit archival.
- Applicable committed future tenancy restrictions are enforced.
- Failed archival preserves existing operational relationships.
- Archival does not erase outstanding financial obligations.

### BR-PRP-012 - Property Archival Consequences

**Rule Statement**

Successful property archival must withdraw the property from ordinary operational activity while preserving required historical information and valid outstanding obligations.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Property Ownership, Manager Assignment
- **Requirement References:** FR-PRP-003, FR-PRP-005, DR-RET-002
- **User Story References:** US-PRP-003
- **Related Business Rules:** BR-PRP-009, BR-PRP-011, BR-PRP-052

**Rationale**

Distinguish operational withdrawal from destructive record deletion.

**Conditions**

Successful archival must:

- Establish the archived property state.
- Exclude the property from ordinary active portfolio retrieval.
- Prevent ordinary creation of new operational relationships.
- Make associated rental units effectively unavailable for new tenancy creation.
- Preserve required historical information.
- Record applicable administrative activity.

Archival must not independently:

- Delete rental units.
- Delete ownership associations.
- Delete tenancy records.
- Delete financial transactions.
- Delete maintenance history.
- Rewrite historical occupancy information.

The proposed policy preserves each rental unit's independent lifecycle state while applying effective restrictions inherited from the archived parent property.

**Verification Criteria**

- Archived properties are excluded from active portfolio results.
- Archived properties cannot establish new ordinary tenancy relationships.
- Associated rental units become effectively unavailable.
- Historical records remain retrievable by authorised actors.
- Outstanding obligations remain preserved.

### BR-PRP-013 - Property Restoration Eligibility

**Rule Statement**

An archived property may return to active operational status only through an explicitly supported and authorised restoration operation.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit
- **Requirement References:** DR-ARC-002
- **User Story References:** US-PRP-003
- **Related Business Rules:** BR-PRP-009, BR-PRP-012

**Rationale**

Allow eligible properties to resume operational participation without restoring invalid historical relationships.

**Conditions**

Where property restoration is implemented, restoration must require:

- An eligible administrative actor.
- An eligible agency.
- An archived target property.
- Valid mandatory property information.
- Satisfaction of current business constraints.

Restoration must not automatically:

- Reactivate independently archived rental units.
- Restore terminated ownership associations.
- Restore ended manager assignments.
- Reactivate historical tenancies.
- Restore revoked permissions.

Dependent resource eligibility must be reassessed using current information.

**Verification Criteria**

- Eligible archived properties may be restored.
- Unauthorised restoration is rejected.
- Invalid property information prevents restoration.
- Historical relationships are not automatically reactivated.
- Independently archived rental units remain archived.

### BR-PRP-014 - Concurrent Property Lifecycle Integrity

**Rule Statement**

Concurrent property lifecycle and dependent resource operations must not collectively establish an invalid operational state.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Tenancy
- **Requirement References:** FR-PRP-003, FR-TEN-001, NFR-REL-002
- **User Story References:** US-PRP-003
- **Related Business Rules:** BR-PRP-011, BR-PRP-021

**Rationale**

Prevent race conditions between property archival and dependent operational activities.

**Conditions**

Property archival eligibility must be evaluated against the effective committed state.

Concurrent operations must not permit:

- Property archival and incompatible tenancy creation.
- Property archival and incompatible tenancy commencement.
- Rental unit archival and incompatible tenancy activation.
- Other combinations that violate established lifecycle restrictions.

Independent validation of concurrent operations must not permit an invalid combined outcome.

**Verification Criteria**

- Concurrent archival and tenancy creation preserve lifecycle integrity.
- Concurrent archival and tenancy commencement preserve lifecycle integrity.
- Failed operations do not establish partial lifecycle changes.
- No active tenancy becomes associated with an improperly archived property.

## 6. Rental Unit Management

### BR-PRP-015 - Independent Rental Unit Identity

**Rule Statement**

Every rental unit must possess a unique and stable operational identity independent of its descriptive label, occupancy and associated tenancies.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Unit
- **Requirement References:** FR-PRP-004, DR-INT-001
- **User Story References:** US-PRP-004
- **Related Business Rules:** BR-PRP-016, BR-PRP-018

**Rationale**

Ensure individual rentable spaces remain consistently identifiable throughout their operational lifecycles.

**Conditions**

Rental unit identity must remain stable throughout:

- Unit label modifications.
- Descriptive information modifications.
- Occupancy changes.
- Tenancy commencement and termination.
- Unit archival.
- Authorised restoration.

A rental unit label must not independently constitute its internal identity.

**Verification Criteria**

- Every rental unit possesses a unique identifier.
- Unit label modifications preserve identity.
- Tenancy changes preserve unit identity.
- Archival preserves unit identity.

### BR-PRP-016 - Rental Unit Parent Relationship

**Rule Statement**

Every rental unit must belong to exactly one identifiable property.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit
- **Requirement References:** FR-PRP-004, DR-INT-002, DR-INT-004
- **User Story References:** US-PRP-004
- **Related Business Rules:** BR-PRP-002, BR-AGY-041

**Rationale**

Establish consistent hierarchical relationships between managed properties and rentable spaces.

**Conditions**

A property may contain zero or more rental units.

A rental unit must reference exactly one parent property.

A rental unit must inherit its organisational ownership from its parent property.

The proposed domain model represents a standalone rental dwelling using a property containing one rental unit.

A multi-unit property may contain multiple independently rentable units.

A tenancy must reference a rental unit rather than an ambiguous property-level rentable space.

Ordinary rental unit modification must not transfer a rental unit to another property.

**Verification Criteria**

- Rental units cannot exist without a valid parent property.
- Properties may contain multiple rental units.
- Rental units preserve their parent's organisational ownership.
- Cross-agency parent relationships are rejected.
- Ordinary unit modifications cannot change parent property identity.

### BR-PRP-017 - Rental Unit Registration Eligibility

**Rule Statement**

A rental unit may be established only within an eligible property by an actor possessing applicable rental unit management authority.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, User
- **Requirement References:** FR-PRP-004, FR-IAM-009
- **User Story References:** US-PRP-004
- **Related Business Rules:** BR-PRP-016, BR-PRP-018

**Rationale**

Prevent unauthorised or structurally invalid rentable space creation.

**Conditions**

Rental unit registration requires:

- An eligible authenticated actor.
- Applicable rental unit creation permission.
- An eligible parent property.
- Consistent organisational ownership.
- Valid mandatory unit information.
- Satisfaction of applicable uniqueness requirements.

New rental units must not be established through ordinary operations within archived properties.

**Verification Criteria**

- Authorised actors may register valid rental units.
- Invalid parent relationships are rejected.
- Unauthorised unit registration is rejected.
- Archived properties cannot receive ordinary new rental units.
- Failed registration does not establish partial unit records.

### BR-PRP-018 - Rental Unit Identification Uniqueness

**Rule Statement**

Rental unit identification must remain unambiguous within its parent property.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Unit Reference
- **Requirement References:** FR-PRP-004, DR-INT-003
- **User Story References:** US-PRP-004
- **Related Business Rules:** BR-PRP-015, BR-PRP-016

**Rationale**

Prevent ambiguous identification of independently rentable spaces.

**Conditions**

Every rental unit must possess a unique internal identifier.

The proposed MVP requires a normalised unit reference to be unique within its parent property.

Identical unit references may exist within different properties.

The proposed policy reserves historical unit references within the same property unless an explicitly approved reuse policy applies.

Concurrent rental unit registration must preserve applicable uniqueness constraints.

**Verification Criteria**

- Duplicate unit references within the same property are prevented.
- Identical unit references within different properties are permitted.
- Concurrent unit registration preserves uniqueness.
- Historical unit identification remains unambiguous.

### BR-PRP-019 - Rental Unit Information Management

**Rule Statement**

Rental unit information may be modified only through authorised operations that preserve applicable property, tenancy and historical integrity constraints.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Unit, Property
- **Requirement References:** FR-PRP-004, DR-VAL-004
- **User Story References:** US-PRP-004
- **Related Business Rules:** BR-PRP-015, BR-PRP-016, BR-PRP-018

**Rationale**

Allow operational information to remain current without invalidating dependent relationships.

**Conditions**

Rental unit modification must preserve:

- Internal rental unit identity.
- Parent property relationship.
- Organisational ownership.
- Mandatory unit information.
- Applicable uniqueness constraints.
- Existing contractual relationships.

Changes to descriptive attributes must not silently alter historical rental agreements.

Derived occupancy must not be directly editable.

**Verification Criteria**

- Authorised valid unit modifications succeed.
- Invalid unit information is rejected.
- Parent property relationships remain unchanged.
- Existing tenancy relationships remain valid.
- Derived occupancy cannot be manually overwritten.

### BR-PRP-020 - Rental Unit Lifecycle Eligibility

**Rule Statement**

Every rental unit must possess a valid lifecycle state and may transition only through explicitly supported rental unit lifecycle operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Unit
- **Requirement References:** FR-PRP-004
- **User Story References:** US-PRP-004
- **Related Business Rules:** BR-PRP-021, BR-PRP-022

**Rationale**

Distinguish rentable spaces participating in ordinary operations from historically retained spaces.

**Conditions**

The proposed MVP rental unit lifecycle contains:

- Active.
- Archived.

Rental unit lifecycle state must remain independent of:

- Occupancy.
- Physical condition.
- Future tenancy commitments.
- Parent property lifecycle state.

An active rental unit is not necessarily available for a new tenancy.

An archived rental unit must not participate in ordinary new tenancy creation.

**Verification Criteria**

- Newly established rental units possess a valid initial state.
- Eligible archival establishes the archived state.
- Undefined lifecycle transitions are rejected.
- Occupancy changes do not independently modify lifecycle state.

### BR-PRP-021 - Rental Unit Archival Restrictions

**Rule Statement**

A rental unit must not be archived while dependent contractual or operational relationships prohibit its withdrawal from active rental management.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Unit, Tenancy
- **Requirement References:** FR-PRP-004, DR-INT-004
- **User Story References:** US-PRP-004
- **Related Business Rules:** BR-PRP-011, BR-PRP-014, BR-PRP-020

**Rationale**

Prevent rental unit archival from invalidating active tenancy relationships.

**Conditions**

Rental unit archival must be rejected where an active tenancy exists.

The proposed policy additionally prohibits archival where a committed future tenancy exists.

Applicable maintenance and other operational restrictions must also be evaluated.

Historical tenancy records must remain preserved following archival.

Archival must not implicitly terminate tenancies or cancel financial obligations.

**Verification Criteria**

- Rental units with active tenancies cannot be archived.
- Applicable future tenancy restrictions are enforced.
- Eligible vacant units may be archived.
- Historical tenancies remain preserved.
- Concurrent archival and tenancy operations preserve integrity.

### BR-PRP-022 - Rental Unit Operational Availability

**Rule Statement**

Rental unit eligibility for new tenancy establishment must be determined from applicable lifecycle, contractual and operational conditions.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Tenancy
- **Requirement References:** FR-PRP-004, FR-PRP-010, FR-TEN-001
- **User Story References:** US-PRP-004, US-PRP-010
- **Related Business Rules:** BR-PRP-009, BR-PRP-020, BR-PRP-049

**Rationale**

Prevent invalid tenancy establishment based solely on a unit's current occupancy.

**Conditions**

New tenancy eligibility must consider:

- Parent property lifecycle eligibility.
- Rental unit lifecycle eligibility.
- Agency operational eligibility.
- Requested tenancy period.
- Existing committed tenancy periods.
- Applicable tenancy prerequisites.
- Explicit operational restrictions.

A vacant unit must not automatically be considered available for every requested tenancy period.

An occupied unit may be eligible for a future non-overlapping tenancy where applicable business rules permit it.

Physical condition information must not independently establish availability restrictions unless an approved rule explicitly defines that relationship.

**Verification Criteria**

- Archived units cannot establish ordinary new tenancies.
- Units within archived properties cannot establish ordinary new tenancies.
- Conflicting tenancy periods prevent establishment.
- Future non-overlapping tenancy periods are evaluated independently.
- Occupancy and availability remain distinguishable.

## 7. Portfolio Management

### BR-PRP-023 - Property Portfolio Access

**Rule Statement**

Property portfolio information must be retrieved only within the requesting actor's authorised organisational and resource access scope.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Property, Rental Unit, User
- **Requirement References:** FR-PRP-005, FR-IAM-009, FR-AGY-009
- **User Story References:** US-PRP-005
- **Related Business Rules:** BR-AGY-042, BR-PRP-033

**Rationale**

Prevent unauthorised disclosure of property portfolio information.

**Conditions**

Portfolio access must consider:

- Agency context.
- Applicable role permissions.
- Property management assignments.
- Property ownership associations.
- Other explicitly authorised resource relationships.

Property owners must not automatically receive access to the complete agency portfolio.

Property managers must receive only the portfolio access permitted by their applicable responsibilities and permissions.

Tenant and contractor access must remain limited to explicitly authorised property information.

**Verification Criteria**

- Authorised actors may retrieve eligible portfolio information.
- Unrelated agency properties remain inaccessible.
- Property owners cannot retrieve unrelated properties.
- Property managers remain subject to resource access restrictions.
- Collection metadata does not disclose unauthorised information.

### BR-PRP-024 - Portfolio Retrieval Consistency

**Rule Statement**

Portfolio retrieval must consistently represent eligible properties and rental units according to applicable filters, lifecycle states and access restrictions.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Portfolio
- **Requirement References:** FR-PRP-005, NFR-PER-004
- **User Story References:** US-PRP-005
- **Related Business Rules:** BR-PRP-012, BR-PRP-023

**Rationale**

Maintain reliable and consistent operational portfolio information.

**Conditions**

Portfolio retrieval must:

- Apply organisational and resource access restrictions.
- Apply supported lifecycle filters.
- Apply supported search and filtering criteria.
- Avoid duplicate property records caused by related entities.
- Preserve consistent collection counts.
- Distinguish active and archived records.

The proposed default portfolio view includes active properties only.

Archived property retrieval requires an explicitly supported filter or historical retrieval operation.

**Verification Criteria**

- Portfolio filters return consistent eligible records.
- Archived properties are excluded from default active retrieval.
- Multiple ownership relationships do not duplicate property results.
- Collection counts correspond to authorised results.
- Pagination preserves applicable access restrictions.

## 8. Property Ownership Management

### BR-PRP-025 - Property Ownership Association

**Rule Statement**

Property ownership participation must be represented through an explicit association between an identifiable property and an eligible property owner.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Property Owner, Property Ownership
- **Requirement References:** FR-PRP-006, DR-INT-004
- **User Story References:** US-PRP-006
- **Related Business Rules:** BR-PRP-026, BR-PRP-028

**Rationale**

Represent property ownership independently of property identity and organisational ownership.

**Conditions**

Every ownership association must reference:

- An identifiable property.
- An identifiable owner.
- Applicable ownership effective information.
- Required relationship establishment metadata.

Property ownership must not automatically establish agency staff membership.

Ownership of a physical property must remain distinct from organisational ownership of its EstateCore record.

EstateCore ownership associations represent recorded operational relationships rather than independently verified legal title.

**Verification Criteria**

- Ownership associations reference valid properties and owners.
- Ownership associations remain independently identifiable.
- Property ownership does not automatically grant staff membership.
- Ownership changes preserve property identity.

### BR-PRP-026 - Property Owner Eligibility

**Rule Statement**

A property ownership association may reference only an eligible owner identity or stakeholder record supported by the approved ownership model.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property Owner, User, Property Ownership
- **Requirement References:** FR-PRP-006, FR-IAM-008
- **User Story References:** US-PRP-006
- **Related Business Rules:** BR-PRP-025, BR-PRP-033

**Rationale**

Ensure ownership relationships reference identifiable and appropriately managed stakeholders.

**Conditions**

The proposed MVP supports individual property owners.

The domain model must establish whether owners can be recorded before registering an EstateCore user account.

Ownership participation and authentication eligibility must remain distinct.

A suspended owner account must not automatically terminate its recorded property ownership relationships.

Where an owner is associated with a global user identity, that association must follow the applicable identity management rules.

Corporate ownership, trusts and other complex ownership structures require separate scope approval.

**Verification Criteria**

- Ownership associations reference eligible owner records.
- Invalid owner relationships are rejected.
- Account suspension does not erase ownership history.
- Owner portal access requires applicable account eligibility.

### BR-PRP-027 - Property Ownership Management Authority

**Rule Statement**

Property ownership associations may be established, modified or ended only through explicitly authorised ownership management operations.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Property Ownership, User
- **Requirement References:** FR-PRP-006, FR-IAM-007
- **User Story References:** US-PRP-006
- **Related Business Rules:** BR-PRP-006, BR-PRP-032

**Rationale**

Prevent unauthorised changes to recorded property ownership relationships.

**Conditions**

Ownership management requires:

- An eligible actor.
- Applicable ownership management permission.
- Authorised access to the affected property.
- Valid ownership relationship information.
- Satisfaction of applicable temporal constraints.

An existing property owner must not independently establish additional owners or remove other owners unless explicitly authorised.

Ownership management must remain restricted to the applicable agency context.

**Verification Criteria**

- Authorised actors may manage ownership associations.
- Unauthorised ownership modifications are rejected.
- Cross-agency ownership management is rejected.
- Existing ownership does not independently grant ownership administration authority.

### BR-PRP-028 - Multiple Property Owners

**Rule Statement**

A property may possess multiple simultaneous ownership associations representing distinct eligible owners.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Property Owner, Property Ownership
- **Requirement References:** FR-PRP-006
- **User Story References:** US-PRP-006
- **Related Business Rules:** BR-PRP-025, BR-PRP-030, BR-PRP-031

**Rationale**

Support jointly owned residential rental properties.

**Conditions**

A property may be associated with multiple owners.

An owner may be associated with multiple properties.

Each ownership association must remain independently identifiable.

The existence of one ownership association must not prevent establishment of another eligible ownership association.

The proposed MVP associates ownership at property level rather than independently at rental unit level.

Separately titled dwellings may require separate property records under this model.

**Verification Criteria**

- Multiple distinct owners may be associated with one property.
- One owner may be associated with multiple properties.
- Ownership associations remain independently manageable.
- Ending one ownership association does not independently end other associations.

### BR-PRP-029 - Ownership Effective Periods

**Rule Statement**

Property ownership associations must possess valid effective periods that establish when the recorded ownership relationship applies.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property Ownership
- **Requirement References:** FR-PRP-006, DR-STO-004, DR-RET-002
- **User Story References:** US-PRP-006
- **Related Business Rules:** BR-PRP-030, BR-PRP-034

**Rationale**

Support current, future and historical ownership determination.

**Conditions**

Every ownership association must possess an effective commencement date.

An ownership association may possess an effective ending date.

Where an ending date exists, it must follow the commencement date.

The proposed ownership period convention uses half-open date intervals:

    [Effective From, Effective Until)

An absent ending date represents an open-ended recorded ownership period.

Future-dated ownership associations must not establish current ownership-derived access before their effective commencement date.

**Verification Criteria**

- Valid ownership periods are accepted.
- Invalid date ordering is rejected.
- Open-ended ownership periods are supported.
- Future ownership is distinguishable from current ownership.
- Historical ownership remains determinable.

### BR-PRP-030 - Ownership Association Uniqueness

**Rule Statement**

The same owner must not possess duplicate overlapping ownership associations representing the same property ownership relationship.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Property Owner, Property Ownership
- **Requirement References:** FR-PRP-006, DR-INT-003, NFR-REL-002
- **User Story References:** US-PRP-006
- **Related Business Rules:** BR-PRP-028, BR-PRP-029

**Rationale**

Prevent ambiguous ownership participation and duplicate access relationships.

**Conditions**

Ownership uniqueness must consider:

- Property identity.
- Owner identity.
- Effective ownership period.

Overlapping ownership periods belonging to different owners are permitted.

Overlapping duplicate ownership periods belonging to the same owner and property are prohibited under the proposed MVP ownership model.

Adjacent non-overlapping ownership periods may be permitted.

Concurrent ownership establishment must preserve applicable uniqueness constraints.

**Verification Criteria**

- Duplicate overlapping ownership associations are prevented.
- Multiple distinct owners may possess overlapping ownership periods.
- Non-overlapping historical participation periods remain supported.
- Concurrent ownership operations preserve relationship integrity.

### BR-PRP-031 - Ownership Interest Validity

**Rule Statement**

Where fractional ownership interests are recorded, ownership interest information must satisfy explicitly established precision, range and aggregate consistency requirements.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Property Ownership, Ownership Interest
- **Requirement References:** FR-PRP-006, DR-VAL-003
- **User Story References:** US-PRP-006
- **Related Business Rules:** BR-PRP-028, BR-PRP-032

**Rationale**

Prevent invalid ownership percentage information from producing misleading ownership or financial representations.

**Conditions**

Where percentage ownership is implemented:

- Individual ownership percentages must be greater than zero.
- Individual ownership percentages must not exceed 100%.
- Recorded ownership percentages must use consistent precision.
- Simultaneously effective recorded ownership interests must not collectively exceed 100%.

Where a complete ownership allocation is explicitly represented, its aggregate percentage must equal 100%.

Incomplete ownership information must not be presented as a complete ownership allocation.

Unknown ownership percentages must remain distinguishable from zero ownership.

Ownership percentages must not automatically determine financial distribution without an explicitly approved financial policy.

Fractional ownership is a proposed extension of ownership management and requires scope approval before implementation.

**Verification Criteria**

- Invalid ownership percentages are rejected.
- Aggregate effective ownership cannot exceed 100%.
- Complete ownership allocations equal 100%.
- Unknown ownership interests remain distinguishable.
- Concurrent modifications preserve aggregate ownership constraints.

### BR-PRP-032 - Ownership Change Consistency

**Rule Statement**

Changes to property ownership relationships must preserve effective ownership consistency and required historical information.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Property Ownership
- **Requirement References:** FR-PRP-006, DR-RET-002, NFR-REL-001
- **User Story References:** US-PRP-006
- **Related Business Rules:** BR-PRP-029, BR-PRP-030, BR-PRP-034

**Rationale**

Prevent ownership changes from creating contradictory current and historical relationships.

**Conditions**

Ownership changes may include:

- Establishing an additional ownership association.
- Ending an existing ownership association.
- Establishing a successor ownership period.
- Correcting erroneous ownership information through an authorised correction operation.

Ownership changes must not silently rewrite historical ownership participation.

Where an ownership change requires multiple coordinated modifications, those modifications must constitute a consistent business operation.

Ownership changes must not independently terminate tenancies, delete rental charges or transfer organisational ownership.

**Verification Criteria**

- Ownership changes preserve valid effective periods.
- Coordinated ownership changes remain atomic.
- Historical ownership remains identifiable.
- Existing tenancy and financial records remain preserved.
- Failed ownership changes do not establish partial relationships.

### BR-PRP-033 - Ownership-Derived Access Eligibility

**Rule Statement**

Property ownership-derived access must be restricted to authorised resources associated with the owner's applicable ownership relationship.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property Ownership, Property, User
- **Requirement References:** FR-PRP-006, FR-IAM-009
- **User Story References:** US-PRP-006
- **Related Business Rules:** BR-AGY-043, BR-PRP-029

**Rationale**

Provide property owners with appropriate information without exposing unrelated or unnecessarily confidential operational records.

**Conditions**

Current ownership-derived access requires:

- An eligible user account.
- An authorised owner identity association.
- An eligible agency context.
- An effective ownership relationship.
- Applicable resource access permission.

Ownership of a property must not independently grant access to:

- Unrelated agency properties.
- Other owners' confidential personal information.
- Tenant authentication information.
- Unauthorised tenant personal information.
- Internal agency communications.
- Unrelated financial records.

Ending an ownership relationship must revoke ordinary current ownership-derived access.

Historical owner access must follow a separately established access policy.

**Verification Criteria**

- Eligible owners may access authorised associated property information.
- Future ownership does not grant premature access.
- Ended ownership does not grant ordinary current access.
- Unrelated property information remains inaccessible.
- Confidential stakeholder information remains protected.

### BR-PRP-034 - Historical Ownership Preservation

**Rule Statement**

Property ownership changes must preserve historical ownership information required for operational accountability and dependent business relationships.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Property Ownership
- **Requirement References:** FR-PRP-006, DR-RET-002, DR-AUD-002
- **User Story References:** US-PRP-006
- **Related Business Rules:** BR-PRP-029, BR-PRP-032

**Rationale**

Maintain reliable representations of previous ownership participation.

**Conditions**

Required historical ownership information may include:

- Property identity.
- Owner identity.
- Effective commencement date.
- Effective ending date.
- Historical ownership interest where supported.
- Relationship establishment and modification metadata.

Ending an ownership relationship must not independently delete historical ownership records.

Historical ownership preservation must remain subject to applicable privacy and retention policies.

**Verification Criteria**

- Previous ownership associations remain historically identifiable.
- Ownership changes preserve effective period information.
- Historical ownership remains retrievable by authorised actors.
- Required historical information cannot be removed through ordinary ownership termination.

## 9. Property Manager Assignment

### BR-PRP-035 - Property Manager Assignment Eligibility

**Rule Statement**

A property manager assignment must reference an eligible staff membership within the same agency as the assigned property.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Agency Membership, Manager Assignment
- **Requirement References:** FR-PRP-007, DR-ISO-002
- **User Story References:** US-PRP-007
- **Related Business Rules:** BR-AGY-028, BR-AGY-032, BR-AGY-041

**Rationale**

Ensure operational management responsibilities are assigned to eligible organisational staff.

**Conditions**

A manager assignment requires:

- An identifiable property.
- An eligible agency membership.
- Consistent organisational ownership.
- Applicable property management role eligibility.
- Valid assignment effective information.

A global user identity alone must not establish assignment eligibility.

A staff membership within another agency must not be used for the assignment.

An eligible agency administrator may perform property management responsibilities where the approved permission model permits it.

**Verification Criteria**

- Eligible same-agency staff may receive assignments.
- Cross-agency assignments are rejected.
- Removed memberships cannot receive active assignments.
- Ineligible staff roles cannot receive management responsibilities.

### BR-PRP-036 - Property Manager Assignment Authority

**Rule Statement**

Property management responsibilities may be assigned, reassigned or ended only by an actor possessing applicable management assignment authority.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Manager Assignment, User
- **Requirement References:** FR-PRP-007, FR-IAM-007
- **User Story References:** US-PRP-007
- **Related Business Rules:** BR-PRP-035, BR-PRP-039

**Rationale**

Prevent unauthorised delegation of property management responsibilities.

**Conditions**

Assignment management requires:

- An eligible requesting actor.
- Applicable assignment management permission.
- Authorised access to the property.
- An eligible target staff membership.
- Satisfaction of applicable assignment constraints.

Property managers must not independently assign themselves to unrelated properties unless explicitly authorised.

Assignment management must not grant platform-level or unrelated agency permissions.

**Verification Criteria**

- Authorised actors may manage property manager assignments.
- Unauthorised assignments are rejected.
- Unauthorised self-assignment is prevented.
- Assignments remain independently agency-scoped.

### BR-PRP-037 - Management Assignment Cardinality

**Rule Statement**

Property manager assignments must satisfy explicitly established cardinality and effective-period constraints.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Manager Assignment
- **Requirement References:** FR-PRP-007, DR-INT-004
- **User Story References:** US-PRP-007
- **Related Business Rules:** BR-PRP-035, BR-PRP-038

**Rationale**

Prevent ambiguous operational responsibility and conflicting manager assignments.

**Conditions**

The proposed MVP permits:

- Zero or one effective primary property manager per property.
- One eligible property manager to manage multiple properties.
- Multiple historical manager assignments for a property.

Simultaneously effective primary manager assignments for the same property are prohibited under the proposed model.

Properties without an assigned manager must remain explicitly identifiable as unassigned.

Additional supporting managers or management teams require separate approval.

**Verification Criteria**

- One manager may be assigned to multiple properties.
- Conflicting primary manager assignments are prevented.
- Unassigned properties remain distinguishable.
- Historical assignments remain supported.
- Concurrent assignment operations preserve cardinality constraints.

### BR-PRP-038 - Management Assignment Effective Periods

**Rule Statement**

Property manager assignments must possess valid effective periods that establish when operational management responsibilities apply.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Manager Assignment
- **Requirement References:** FR-PRP-007, DR-STO-004, DR-RET-002
- **User Story References:** US-PRP-007
- **Related Business Rules:** BR-PRP-037, BR-PRP-041

**Rationale**

Distinguish current management responsibilities from historical and future assignments.

**Conditions**

Every manager assignment must possess an effective commencement boundary.

An assignment may possess an effective ending boundary.

Where an ending boundary exists, it must follow the commencement boundary.

The proposed assignment convention uses half-open effective intervals.

Future assignments must not grant current assignment-derived permissions prematurely.

Ended assignments must not continue granting ordinary current management authority.

**Verification Criteria**

- Valid assignment periods are accepted.
- Invalid effective periods are rejected.
- Future assignments do not grant premature access.
- Ended assignments do not grant current assignment-derived access.
- Historical management responsibilities remain determinable.

### BR-PRP-039 - Management Responsibility Continuity

**Rule Statement**

Changes to property management responsibilities must preserve operational accountability and applicable staff eligibility requirements.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Manager Assignment, Agency Membership
- **Requirement References:** FR-PRP-007, FR-AGY-008, NFR-REL-001
- **User Story References:** US-PRP-007
- **Related Business Rules:** BR-AGY-039, BR-PRP-035, BR-PRP-037

**Rationale**

Prevent properties from retaining invalid operational management responsibilities following staff changes.

**Conditions**

Management responsibility must be reassessed when:

- A manager is reassigned.
- A manager's membership is removed.
- A manager loses required role eligibility.
- A manager's global account is suspended.
- An assignment reaches its effective ending boundary.

Where reassignment requires ending one assignment and establishing another, the coordinated changes must remain consistent.

The proposed MVP permits an explicitly unassigned property state.

Unassigned properties remain subject to authorised agency administrative oversight.

Mandatory security revocation must not be delayed solely because a manager has outstanding property responsibilities.

**Verification Criteria**

- Reassignment preserves valid management responsibility.
- Ineligible staff cannot continue exercising assignment-derived authority.
- Unassigned properties remain identifiable.
- Coordinated reassignment remains atomic.
- Historical responsibility remains attributable.

### BR-PRP-040 - Management Assignment Access Revocation

**Rule Statement**

Ending or invalidating a property manager assignment must revoke permissions derived exclusively from that assignment.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Manager Assignment, Agency Membership, User
- **Requirement References:** FR-PRP-007, FR-IAM-009
- **User Story References:** US-PRP-007
- **Related Business Rules:** BR-AGY-043, BR-PRP-038, BR-PRP-039

**Rationale**

Prevent former property managers from retaining obsolete resource access.

**Conditions**

Assignment-derived access must cease when:

- The assignment ends.
- The assignment is revoked.
- The associated membership becomes ineligible.
- The associated user loses applicable access eligibility.

Independent access granted through another valid permission or relationship must remain separately evaluated.

Existing authentication sessions must not bypass effective assignment revocation.

**Verification Criteria**

- Ended assignments no longer grant ordinary management access.
- Ineligible memberships cannot exercise assignment-derived permissions.
- Existing sessions do not preserve revoked access.
- Unrelated valid property assignments remain unaffected.

### BR-PRP-041 - Historical Management Assignment Preservation

**Rule Statement**

Property manager assignment changes must preserve historical responsibility information required for operational accountability.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Manager Assignment, Agency Membership
- **Requirement References:** FR-PRP-007, DR-RET-002, DR-AUD-002
- **User Story References:** US-PRP-007
- **Related Business Rules:** BR-PRP-038, BR-PRP-039

**Rationale**

Maintain reliable attribution of historical property management responsibilities.

**Conditions**

Required historical assignment information may include:

- Assigned property.
- Assigned staff membership.
- Effective commencement boundary.
- Effective ending boundary.
- Assignment establishment metadata.
- Assignment termination metadata.

Reassignment must not silently overwrite historical responsibility information.

Membership removal must not independently delete historical manager assignments.

**Verification Criteria**

- Previous property managers remain historically identifiable.
- Assignment changes preserve effective period information.
- Membership removal preserves required assignment history.
- Historical assignment information remains appropriately protected.

## 10. Property Documentation Management

### BR-PRP-042 - Property Document Association

**Rule Statement**

Every property document must possess an identifiable association with its authorised property-related operational context.

**Attributes**

- **Category:** Structural
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Property Document
- **Requirement References:** FR-PRP-008, DR-STO-002
- **User Story References:** US-PRP-008
- **Related Business Rules:** BR-AGY-040, BR-AGY-041

**Rationale**

Ensure uploaded property documentation remains correctly attributable and organisationally scoped.

**Conditions**

Where property documentation functionality is implemented:

- Every document must possess an identifiable operational context.
- Document ownership must resolve to the applicable agency.
- Associated properties or rental units must be valid.
- Document metadata must identify its applicable purpose.
- File information must satisfy supported format and size restrictions.

Documents must not be associated with unrelated agency resources.

The approved document model must establish whether documents may be associated with multiple resources.

**Verification Criteria**

- Documents reference valid property-related contexts.
- Cross-agency document associations are rejected.
- Unsupported document formats are rejected.
- Failed uploads do not establish misleading available document records.

### BR-PRP-043 - Property Document Access Restrictions

**Rule Statement**

Property document access must be evaluated independently according to applicable document permissions and information sensitivity.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Property Document, User
- **Requirement References:** FR-PRP-008, FR-IAM-009, NFR-PRV-002
- **User Story References:** US-PRP-008
- **Related Business Rules:** BR-PRP-023, BR-PRP-033

**Rationale**

Prevent disclosure of confidential documentation through broad property access permissions.

**Conditions**

Access to a property must not automatically grant access to every associated document.

Document access must consider:

- Organisational ownership.
- Applicable resource access.
- Document classification.
- Stakeholder relationship.
- Applicable disclosure restrictions.

Direct file retrieval must remain subject to effective authorisation.

Previously established file access mechanisms must not indefinitely bypass subsequent permission revocation.

**Verification Criteria**

- Authorised actors may retrieve eligible documents.
- Unauthorised document retrieval is prevented.
- Property access does not bypass document-specific restrictions.
- Direct file access preserves organisational isolation.

### BR-PRP-044 - Property Document Lifecycle and Preservation

**Rule Statement**

Property document modification, replacement, archival and disposal must preserve applicable document integrity and historical retention requirements.

**Attributes**

- **Category:** Historical
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Property Document
- **Requirement References:** FR-PRP-008, DR-RET-002, DR-ARC-003
- **User Story References:** US-PRP-008
- **Related Business Rules:** BR-PRP-042, BR-PRP-052

**Rationale**

Prevent required property documentation from being silently overwritten or improperly destroyed.

**Conditions**

Where document replacement is supported, required historical document information must remain identifiable.

Superseded documents must remain distinguishable from current documents.

Property archival must not independently destroy associated documents.

Permanent disposal must satisfy applicable retention and access requirements.

The proposed policy requires historical versions to be preserved where documents support contractual, financial, compliance or other significant operational records.

**Verification Criteria**

- Required document history remains identifiable.
- Superseded documents remain distinguishable.
- Property archival preserves required documentation.
- Unauthorised document disposal is rejected.

## 11. Property Condition Tracking

### BR-PRP-045 - Property Condition Classification

**Rule Statement**

Property and rental unit condition information must use explicitly established condition classifications and valid supporting information.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Condition Record
- **Requirement References:** FR-PRP-009, DR-VAL-003
- **User Story References:** US-PRP-009
- **Related Business Rules:** BR-PRP-046, BR-PRP-049

**Rationale**

Maintain consistent representations of observed property condition.

**Conditions**

Where condition tracking is implemented, the proposed condition classifications are:

- Unknown.
- Excellent.
- Good.
- Fair.
- Poor.

The final classification vocabulary requires approval.

Condition information must remain distinct from:

- Property lifecycle state.
- Rental unit lifecycle state.
- Occupancy.
- Maintenance request status.
- Legal compliance status.

An unknown condition must not be interpreted as satisfactory condition.

A condition classification must not independently constitute certification that a property satisfies legal or safety requirements.

**Verification Criteria**

- Supported condition classifications are accepted.
- Unsupported classifications are rejected.
- Unknown condition remains distinguishable.
- Condition modifications do not independently alter occupancy.
- Condition classifications do not automatically establish compliance.

### BR-PRP-046 - Property Condition Change Accountability

**Rule Statement**

Property condition observations and significant condition changes must remain attributable to their applicable source, observation time and responsible actor.

**Attributes**

- **Category:** Historical
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Condition Record
- **Requirement References:** FR-PRP-009, DR-AUD-002
- **User Story References:** US-PRP-009
- **Related Business Rules:** BR-PRP-045, BR-PRP-052

**Rationale**

Preserve reliable condition information for maintenance and future inspection activities.

**Conditions**

Supported condition information should identify:

- Affected property or rental unit.
- Observed condition.
- Observation date or time.
- Recording actor.
- Supporting description or evidence where available.

The time of observation must remain distinguishable from the time of record creation.

Historical condition observations must not be silently rewritten by subsequent observations.

Maintenance completion must not automatically establish improved property condition unless an explicitly approved rule permits that conclusion.

MVP condition tracking must not depend on implementation of the Post-MVP Inspection Management epic.

**Verification Criteria**

- Condition observations remain attributable.
- Observation and recording times remain distinguishable.
- Historical condition information remains preserved.
- Maintenance completion does not automatically certify property condition.
- Condition tracking remains independently usable within MVP scope.

## 12. Property and Rental Unit Occupancy

### BR-PRP-047 - Rental Unit Occupancy Derivation

**Rule Statement**

Rental unit occupancy must be derived from authoritative tenancy relationships applicable to the evaluated business date.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Rental Unit, Tenancy
- **Requirement References:** FR-PRP-010, FR-TEN-008
- **User Story References:** US-PRP-010
- **Related Business Rules:** BR-PRP-049, BR-PRP-050

**Rationale**

Prevent inconsistent occupancy information caused by independent manual status management.

**Conditions**

A rental unit is considered contractually occupied when an eligible tenancy establishes effective occupation for the evaluated date.

A rental unit is considered contractually vacant when no such tenancy exists.

Occupancy determination must consider:

- Rental unit identity.
- Applicable tenancy lifecycle state.
- Effective tenancy commencement.
- Effective tenancy ending boundary.
- Applicable termination information.

Future tenancies must not establish current occupancy before their effective commencement.

Draft or cancelled tenancies must not establish occupancy.

Multiple tenants participating in one tenancy must not increase the occupied unit count.

Contractual occupancy must remain distinguishable from verified physical presence.

**Verification Criteria**

- Effective eligible tenancies establish occupied status.
- Units without effective eligible tenancies are vacant.
- Future tenancies do not establish premature occupancy.
- Draft and cancelled tenancies do not establish occupancy.
- Multiple tenants within one tenancy count as one occupied unit.
- Occupancy cannot be manually overwritten.

### BR-PRP-048 - Property Occupancy Derivation

**Rule Statement**

Property occupancy must be derived from the occupancy of its eligible associated rental units.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Tenancy
- **Requirement References:** FR-PRP-010
- **User Story References:** US-PRP-010
- **Related Business Rules:** BR-PRP-047, BR-PRP-050

**Rationale**

Provide consistent occupancy information for both single-unit and multi-unit properties.

**Conditions**

Property occupancy must consider the number of eligible rental units and the number of those units that are contractually occupied.

The proposed property occupancy classifications are:

- Not Applicable.
- Vacant.
- Partially Occupied.
- Fully Occupied.

A property containing no eligible rental units must not be classified as fully occupied.

Archived rental units must be excluded from ordinary current occupancy denominators.

An archived property must not participate in ordinary active portfolio occupancy calculations.

**Verification Criteria**

- Properties containing only vacant eligible units are classified as vacant.
- Properties containing occupied and vacant eligible units are partially occupied.
- Properties containing only occupied eligible units are fully occupied.
- Properties containing no eligible units return not applicable.
- Archived units are excluded from ordinary current occupancy calculations.

### BR-PRP-049 - Occupancy and Availability Independence

**Rule Statement**

Occupancy, operational availability, lifecycle state and physical condition must remain independently identifiable business concepts.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Tenancy
- **Requirement References:** FR-PRP-004, FR-PRP-010, FR-TEN-001
- **User Story References:** US-PRP-004, US-PRP-010
- **Related Business Rules:** BR-PRP-020, BR-PRP-022, BR-PRP-047

**Rationale**

Prevent incorrect operational decisions caused by treating different property states as interchangeable.

**Conditions**

Occupancy represents effective contractual occupation.

Availability represents eligibility for a specified operational purpose or requested tenancy period.

Lifecycle state represents participation in ordinary operational management.

Condition represents observed physical characteristics.

A vacant unit may be unavailable because of:

- A committed future tenancy.
- An archived lifecycle state.
- An archived parent property.
- An explicitly established operational restriction.

An occupied unit may be available for a future non-overlapping tenancy period.

**Verification Criteria**

- Vacant status does not automatically establish availability.
- Occupied status does not independently prohibit every future tenancy.
- Archival remains distinguishable from vacancy.
- Physical condition remains distinguishable from occupancy.
- Availability is evaluated for the applicable requested period.

### BR-PRP-050 - Occupancy Calculation Consistency

**Rule Statement**

Occupancy calculations must count each eligible rental unit no more than once and must remain consistent with authoritative tenancy information.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Tenancy, Portfolio
- **Requirement References:** FR-PRP-010, FR-RPT-003, DR-INT-004
- **User Story References:** US-PRP-010
- **Related Business Rules:** BR-PRP-047, BR-PRP-048

**Rationale**

Prevent misleading occupancy figures caused by duplicate relationships or inconsistent aggregation.

**Conditions**

Occupancy calculations must:

- Count distinct eligible rental units.
- Count each occupied rental unit once.
- Exclude ineligible rental units.
- Use a consistent evaluation date.
- Apply applicable organisational and resource access restrictions.

Where an occupancy percentage is calculated:

    Occupancy Percentage =
        Occupied Eligible Units / Total Eligible Units * 100

Where the denominator is zero, occupancy percentage must be represented as not applicable.

Portfolio occupancy must be calculated from eligible unit totals rather than an unweighted average of individual property percentages.

**Verification Criteria**

- Multiple tenant associations do not inflate occupied unit counts.
- Multiple property owners do not inflate property or unit counts.
- Occupied unit counts do not exceed eligible unit counts.
- Zero eligible units do not produce division errors.
- Portfolio occupancy reflects the correct unit-weighted calculation.

### BR-PRP-051 - Historical Occupancy Determination

**Rule Statement**

Historical occupancy determination must use the tenancy and rental unit information applicable to the evaluated historical date.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Tenancy
- **Requirement References:** FR-PRP-010, FR-TEN-011, DR-RET-002
- **User Story References:** US-PRP-010
- **Related Business Rules:** BR-PRP-047, BR-PRP-052

**Rationale**

Preserve reliable historical information for future reporting and operational analysis.

**Conditions**

Historical occupancy must not be determined solely from current tenancy status.

Subsequent tenancy termination must not erase previously effective occupancy.

Subsequent property or rental unit archival must not erase historical participation.

Where historical occupancy reporting is implemented, the calculation must evaluate:

- Historical rental unit eligibility.
- Effective tenancy periods.
- Historical tenancy lifecycle information.
- Applicable historical property eligibility.

Historical occupancy represents contractual occupation rather than proof of physical presence.

This rule requires preservation of the necessary historical information but does not independently introduce a mandatory historical reporting interface.

**Verification Criteria**

- Historical tenancy periods remain available.
- Subsequent termination does not erase previous occupancy information.
- Subsequent archival does not erase historical rental unit participation.
- Historical occupancy can be determined from preserved authoritative records.

## 13. Property History and Accountability

### BR-PRP-052 - Property Historical Record Preservation

**Rule Statement**

Property lifecycle and operational relationship changes must preserve historical information required for dependent business records and operational accountability.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Property Ownership, Manager Assignment
- **Requirement References:** DR-RET-002, DR-AUD-002
- **User Story References:** US-PRP-003, US-PRP-006, US-PRP-007
- **Related Business Rules:** BR-PRP-012, BR-PRP-034, BR-PRP-041

**Rationale**

Maintain reliable property history throughout operational changes.

**Conditions**

Required historical information may include:

- Property establishment information.
- Property lifecycle changes.
- Rental unit lifecycle changes.
- Ownership participation periods.
- Management assignment periods.
- Historical tenancy relationships.
- Significant property information changes.
- Property condition history where supported.

Historical preservation must remain subject to applicable retention and privacy policies.

Ordinary property modification must not silently rewrite information required to interpret historical contractual or financial records.

**Verification Criteria**

- Property archival preserves required historical records.
- Ownership changes preserve previous participation information.
- Manager reassignment preserves previous responsibility information.
- Historical records remain appropriately protected.

### BR-PRP-053 - Property Management Activity Accountability

**Rule Statement**

Designated property management operations must retain sufficient protected audit information to establish the responsible actor, affected resource, operation and outcome.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, User, Audit Record
- **Requirement References:** NFR-SEC-008, DR-AUD-002, FR-ADM-005
- **User Story References:** US-PRP-001, US-PRP-003, US-PRP-006, US-PRP-007
- **Related Business Rules:** BR-AGY-045, BR-PRP-052

**Rationale**

Support investigation and accountability for significant property management changes.

**Conditions**

Designated auditable activities include:

- Property registration.
- Significant property information modification.
- Property archival.
- Property restoration where supported.
- Rental unit registration and archival.
- Ownership association establishment and termination.
- Property manager assignment and reassignment.
- Significant document and condition operations where supported.

Required audit information must remain consistent with committed business outcomes.

Audit information must not contain unnecessary confidential personal information or authentication credentials.

**Verification Criteria**

- Designated operations produce appropriate audit information.
- Administrative activities remain attributable.
- Successful and unsuccessful outcomes remain distinguishable.
- Audit records remain protected against unauthorised modification.

### BR-PRP-054 - Property Record Disposal Eligibility

**Rule Statement**

Permanent disposal of property-related information must occur only through explicitly authorised operations satisfying applicable retention, privacy and relationship integrity requirements.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Property, Rental Unit, Property-Owned Business Record
- **Requirement References:** DR-ARC-003, DR-ARC-004, DR-RET-003
- **User Story References:** US-PRP-003
- **Related Business Rules:** BR-AGY-046, BR-PRP-012, BR-PRP-052

**Rationale**

Prevent destructive deletion from compromising historical operational and contractual information.

**Conditions**

Property archival must remain distinct from permanent deletion.

Permanent disposal must consider:

- Historical tenancy relationships.
- Outstanding financial obligations.
- Required financial records.
- Historical ownership information.
- Historical management assignments.
- Maintenance history.
- Required documentation.
- Applicable audit information.
- Retention obligations.
- Referential integrity.

The proposed MVP does not establish a general self-service permanent property deletion workflow.

Disposal of personal information must follow applicable privacy and retention policies.

**Verification Criteria**

- Ordinary property operations cannot destroy required historical records.
- Property archival preserves dependent business information.
- Prohibited destructive deletion is rejected.
- Approved disposal operations preserve applicable integrity requirements.

## 14. Lifecycle Definitions

### 14.1 Property Lifecycle

| State    | Description                                                       | Operational Eligibility                                 |
|----------|-------------------------------------------------------------------|---------------------------------------------------------|
| Active   | Property participates in ordinary agency operations.              | Subject to applicable business and access restrictions. |
| Archived | Property has been withdrawn from ordinary operational management. | New ordinary operational relationships prohibited.      |

Property lifecycle state must remain independent of occupancy and condition.

### 14.2 Property State Transitions

| Current State | Operation         | Resulting State | Preconditions                                               | Business Rule References      |
|---------------|-------------------|-----------------|-------------------------------------------------------------|-------------------------------|
| None          | Register property | Active          | Valid registration and organisational ownership.            | BR-PRP-002 through BR-PRP-005 |
| Active        | Archive property  | Archived        | Authorised operation and satisfied dependency restrictions. | BR-PRP-010 through BR-PRP-012 |
| Archived      | Restore property  | Active          | Restoration supported and current eligibility satisfied.    | BR-PRP-013                    |

Undefined transitions are prohibited unless established through an approved business rule change.

### 14.3 Property State Diagram

```mermaid
stateDiagram-v2
    [*] --> Active: Register property

    Active --> Archived: Authorised archival
    Archived --> Active: Authorised restoration
```

Restoration is conditional upon implementation of the corresponding approved functionality.

### 14.4 Rental Unit Lifecycle

| State    | Description                                                     | Operational Eligibility                             |
|----------|-----------------------------------------------------------------|-----------------------------------------------------|
| Active   | Rental unit participates in ordinary rental management.         | Subject to parent property and tenancy eligibility. |
| Archived | Rental unit has been withdrawn from ordinary rental management. | New ordinary tenancy relationships prohibited.      |

### 14.5 Rental Unit State Transitions

| Current State | Operation            | Resulting State | Preconditions                                              | Business Rule References      |
|---------------|----------------------|-----------------|------------------------------------------------------------|-------------------------------|
| None          | Register rental unit | Active          | Valid parent property and unit information.                | BR-PRP-016 through BR-PRP-018 |
| Active        | Archive rental unit  | Archived        | Applicable tenancy and operational restrictions satisfied. | BR-PRP-020, BR-PRP-021        |

Independent rental unit restoration requires an explicitly approved restoration policy.

### 14.6 Rental Unit State Diagram

```mermaid
stateDiagram-v2
    [*] --> Active: Register rental unit

    Active --> Archived: Authorised archival
```

Parent property archival restricts effective rental unit operations without independently modifying the unit's stored lifecycle state.

### 14.7 Ownership Relationship Classification

| Classification | Description                                             |
|----------------|---------------------------------------------------------|
| Future         | Ownership commencement date has not been reached.       |
| Current        | Ownership is effective for the evaluated business date. |
| Historical     | Ownership effective ending boundary has been reached.   |

These classifications may be derived from effective period information rather than represented as independently editable lifecycle states.

### 14.8 Management Assignment Classification

| Classification | Description                                            |
|----------------|--------------------------------------------------------|
| Future         | Assignment commencement boundary has not been reached. |
| Current        | Assignment is temporally effective.                    |
| Historical     | Assignment ending boundary has been reached.           |

A temporally current assignment must additionally satisfy staff membership, role and account eligibility requirements before granting operational authority.

## 15. Conceptual Relationship Model

### 15.1 Property and Rental Unit Relationships

The proposed conceptual relationships are:

| Source Entity     | Target Entity      | Cardinality                                  |
|-------------------|--------------------|----------------------------------------------|
| Agency            | Property           | One-to-many                                  |
| Property          | Rental Unit        | One-to-many                                  |
| Property          | Property Ownership | One-to-many                                  |
| Property Owner    | Property Ownership | One-to-many                                  |
| Property          | Manager Assignment | One-to-many                                  |
| Agency Membership | Manager Assignment | One-to-many                                  |
| Rental Unit       | Tenancy            | One-to-many over time                        |
| Property          | Property Document  | One-to-many, subject to final document model |
| Property          | Condition Record   | One-to-many, where supported                 |
| Rental Unit       | Condition Record   | One-to-many, where supported                 |

These relationships establish conceptual business cardinalities rather than final database table definitions.

### 15.2 Conceptual Relationship Diagram

```mermaid
erDiagram
    AGENCY ||--o{ PROPERTY : manages

    PROPERTY ||--o{ RENTAL_UNIT : contains

    PROPERTY ||--o{ PROPERTY_OWNERSHIP : has
    PROPERTY_OWNER ||--o{ PROPERTY_OWNERSHIP : participates_in

    PROPERTY ||--o{ MANAGER_ASSIGNMENT : has
    AGENCY_MEMBERSHIP ||--o{ MANAGER_ASSIGNMENT : receives

    RENTAL_UNIT ||--o{ TENANCY : accommodates

    PROPERTY ||--o{ PROPERTY_DOCUMENT : contains
```

The final domain model and database schema shall establish the technical representation of these relationships.

### 15.3 Standalone Residential Property

A standalone rental dwelling may be represented as:

    Property: 15 Example Street
        Rental Unit: Main Dwelling

The rental unit represents the independently rentable space associated with tenancy relationships.

### 15.4 Multi-Unit Residential Property

A multi-unit residential property may be represented as:

    Property: 20 Example Avenue
        Rental Unit: Unit 1
        Rental Unit: Unit 2
        Rental Unit: Unit 3

Each rental unit may possess independent tenancy relationships and occupancy information.

Property-level ownership and management relationships apply to the property as a whole under the proposed MVP model.

## 16. Property Archival Policy

### 16.1 Archival Eligibility Model

Property archival must require satisfaction of all applicable conditions.

    Property Archival Eligible =
        Actor Eligible
        AND Archival Permission Granted
        AND Agency Eligible
        AND Property Active
        AND No Active Tenancy
        AND No Prohibited Future Tenancy
        AND No Prohibited Operational Dependency
        AND Applicable Business Conditions Satisfied

Failure of any applicable condition must prevent archival.

Future tenancy and additional operational dependency restrictions remain subject to the approved domain policies.

### 16.2 Property Archival Decision Table

| Property State | Active Tenancy | Committed Future Tenancy | Prohibited Dependency | Outcome                                     |
|----------------|----------------|--------------------------|-----------------------|---------------------------------------------|
| Active         | No             | No                       | No                    | Permit if authorised.                       |
| Active         | Yes            | No                       | No                    | Reject.                                     |
| Active         | No             | Yes                      | No                    | Reject under proposed policy.               |
| Active         | No             | No                       | Yes                   | Reject.                                     |
| Archived       | No             | No                       | No                    | No additional archival transition required. |

### 16.3 Parent and Child Lifecycle Behaviour

| Property State | Rental Unit State | Effective Unit Operational Eligibility |
|----------------|-------------------|----------------------------------------|
| Active         | Active            | Eligible subject to other conditions.  |
| Active         | Archived          | Ineligible.                            |
| Archived       | Active            | Ineligible due to parent restriction.  |
| Archived       | Archived          | Ineligible.                            |

Property restoration must not independently restore rental units that were separately archived.

### 16.4 Archival and Historical Information

Archival must not be interpreted as:

- Physical property destruction.
- Legal ownership termination.
- Tenancy termination.
- Financial debt cancellation.
- Historical record deletion.
- Permanent removal from the system.

Archival represents withdrawal from ordinary operational management.

## 17. Ownership Policy

### 17.1 Ownership Effective Period Evaluation

An ownership relationship is temporally effective when:

    Effective From <= Evaluation Date
    AND
    (
        Effective Until is absent
        OR Evaluation Date < Effective Until
    )

The ending boundary is exclusive under the proposed date convention.

### 17.2 Ownership Period Examples

| Owner   | Effective From | Effective Until | Interpretation                             |
|---------|----------------|-----------------|--------------------------------------------|
| Owner A | 2026-01-01     | 2026-07-01      | Historical ownership ending before 1 July. |
| Owner B | 2026-07-01     | None            | Open-ended ownership commencing on 1 July. |
| Owner C | 2026-07-01     | None            | Concurrent ownership with Owner B.         |

On 30 June 2026, Owner A is temporally effective.

On 1 July 2026, Owners B and C are temporally effective.

Actual resource access remains subject to applicable authorisation requirements.

### 17.3 Multiple Ownership Examples

| Property   | Owner   | Ownership Interest |
|------------|---------|--------------------|
| Property A | Owner A | 60%                |
| Property A | Owner B | 40%                |
| Property B | Owner A | 100%               |

This example illustrates fractional ownership only where the proposed ownership interest functionality is approved.

Ownership interest must not independently determine:

- Rental income distribution.
- Expense responsibility.
- Financial payout eligibility.
- Legal title verification.

Such consequences require explicitly established business policies.

### 17.4 Ownership Interest Decision Table

| Recorded Interests | Complete Allocation Declared | Outcome                                                          |
|--------------------|------------------------------|------------------------------------------------------------------|
| 60% and 40%        | Yes                          | Valid.                                                           |
| 50% and 50%        | Yes                          | Valid.                                                           |
| 70% and 40%        | Either                       | Invalid aggregate.                                               |
| 60% and 20%        | Yes                          | Invalid incomplete allocation.                                   |
| 60% and 20%        | No                           | Permitted only where partial ownership information is supported. |
| Unknown and 40%    | No                           | Subject to the approved incomplete-information policy.           |

This decision table applies only if ownership interest functionality is approved.

## 18. Property Manager Assignment Policy

### 18.1 Assignment Eligibility Model

    Management Assignment Eligible =
        Property Eligible
        AND Agency Eligible
        AND Membership Active
        AND User Account Eligible
        AND Management Role Eligible
        AND Same Agency
        AND Effective Period Valid
        AND Cardinality Constraints Satisfied

Assignment establishment must additionally require an authorised requesting actor.

### 18.2 Assignment-Derived Access Model

    Assignment Access Eligible =
        Authentication Valid
        AND Account Eligible
        AND Agency Active
        AND Membership Active
        AND Required Permission Granted
        AND Assignment Effective
        AND Resource Access Eligible

Assignment existence alone does not establish unrestricted property access.

### 18.3 Management Assignment Examples

| Scenario                                                       | Expected Outcome                                                 |
|----------------------------------------------------------------|------------------------------------------------------------------|
| Eligible manager from Agency A assigned to Agency A property.  | Permitted if authorised.                                         |
| Manager from Agency B assigned to Agency A property.           | Rejected.                                                        |
| Removed staff membership assigned to a property.               | Rejected.                                                        |
| Second overlapping primary manager assignment established.     | Rejected under proposed cardinality policy.                      |
| Existing manager assignment ended and replacement established. | Permitted if coordinated consistently.                           |
| Assigned manager loses required role eligibility.              | Assignment-derived access revoked and responsibility reassessed. |
| Property has no assigned manager.                              | Explicitly unassigned under authorised agency oversight.         |

## 19. Occupancy Policy

### 19.1 Rental Unit Occupancy Classification

| Classification | Definition                                                                               |
|----------------|------------------------------------------------------------------------------------------|
| Occupied       | An eligible tenancy establishes effective contractual occupation for the evaluated date. |
| Vacant         | No eligible tenancy establishes effective contractual occupation for the evaluated date. |

Ordinary active portfolio calculations additionally require the rental unit to satisfy applicable lifecycle eligibility conditions.

### 19.2 Property Occupancy Classification

| Eligible Rental Units | Occupied Eligible Units | Classification     |
|----------------------:|------------------------:|--------------------|
|                     0 |                       0 | Not Applicable     |
|                     1 |                       0 | Vacant             |
|                     1 |                       1 | Fully Occupied     |
|                     4 |                       0 | Vacant             |
|                     4 |                       2 | Partially Occupied |
|                     4 |                       4 | Fully Occupied     |

### 19.3 Occupancy Percentage Calculation

Where the total number of eligible rental units is greater than zero:

    Occupancy Percentage =
        Occupied Eligible Rental Units
        / Total Eligible Rental Units
        * 100

Where no eligible rental units exist:

    Occupancy Percentage = Not Applicable

### 19.4 Property Occupancy Example

A property contains five rental units:

- Three active occupied units.
- One active vacant unit.
- One archived unit.

The archived unit is excluded from the ordinary current occupancy denominator.

    Eligible Units = 4

    Occupied Eligible Units = 3

    Occupancy Percentage = 3 / 4 * 100

    Occupancy Percentage = 75%

    Property Occupancy = Partially Occupied

### 19.5 Portfolio Occupancy Example

| Property   | Eligible Units | Occupied Units | Occupancy |
|------------|---------------:|---------------:|----------:|
| Property A |              2 |              2 |      100% |
| Property B |              8 |              4 |       50% |
| Portfolio  |             10 |              6 |       60% |

Portfolio occupancy must be calculated from combined eligible unit totals.

The unweighted average of 100% and 50%, which equals 75%, does not represent the portfolio's actual unit occupancy percentage.

### 19.6 Occupancy and Future Tenancy Commitments

| Current Occupancy | Requested Period              | Conflicting Committed Tenancy | Availability Outcome              |
|-------------------|-------------------------------|-------------------------------|-----------------------------------|
| Vacant            | Current or future             | No                            | Potentially available.            |
| Vacant            | Future                        | Yes                           | Unavailable for requested period. |
| Occupied          | Overlapping current period    | Yes                           | Unavailable for requested period. |
| Occupied          | Non-overlapping future period | No                            | Potentially available.            |

Availability additionally depends on applicable lifecycle and operational restrictions.

### 19.7 Occupancy Data Authority

Tenancy information constitutes the authoritative source for contractual occupancy.

Any stored, cached or precomputed occupancy representation must remain consistent with authoritative tenancy information.

A cached occupancy value must not independently authorise tenancy creation or bypass overlap prevention.

## 20. Property Authorisation Policy

### 20.1 Conceptual Property Management Authority

The following table establishes high-level access boundaries rather than the final operation-level permission matrix.

| Operation                     | Agency Administrator       | Property Manager           | Property Owner         | Tenant                         | Contractor                         |
|-------------------------------|----------------------------|----------------------------|------------------------|--------------------------------|------------------------------------|
| Register property             | Permitted                  | If granted                 | Prohibited             | Prohibited                     | Prohibited                         |
| View property portfolio       | Agency-scoped              | Authorised resources       | Associated properties  | Limited associated information | Limited assigned-job information   |
| Modify property information   | Permitted                  | If authorised              | Not granted by default | Prohibited                     | Prohibited                         |
| Archive property              | Permitted subject to rules | If granted                 | Prohibited             | Prohibited                     | Prohibited                         |
| Manage rental units           | Permitted                  | If authorised              | Prohibited             | Prohibited                     | Prohibited                         |
| Manage ownership associations | Permitted                  | If granted                 | Not granted by default | Prohibited                     | Prohibited                         |
| Assign property managers      | Permitted                  | If granted                 | Prohibited             | Prohibited                     | Prohibited                         |
| View property documents       | Subject to document access | Subject to document access | Authorised documents   | Authorised documents           | Necessary authorised documents     |
| Record property condition     | Permitted                  | If authorised              | Not granted by default | Not granted by default         | Not granted by default             |
| View occupancy                | Authorised portfolio       | Authorised properties      | Associated properties  | Own tenancy context            | Only where operationally necessary |

All operations remain subject to account, agency, resource and business eligibility.

Platform administrative permissions do not automatically establish unrestricted property access.

### 20.2 Independent Access Relationships

A user may possess multiple relationships concerning the same property.

For example, a user may simultaneously be:

- An agency staff member.
- An assigned property manager.
- A recorded property owner.

Each access relationship must be evaluated independently.

Revoking one relationship must not independently revoke another valid relationship.

## 21. Shared Operational Conventions

### 21.1 Property Conventions

| Concept                  | Convention                                             |
|--------------------------|--------------------------------------------------------|
| Property Identity        | Unique and stable internal identity.                   |
| Organisational Ownership | Exactly one agency per property.                       |
| Property Address         | Descriptive information rather than internal identity. |
| Initial Lifecycle State  | Active.                                                |
| Archival                 | Withdrawal from ordinary operational management.       |
| Permanent Deletion       | Restricted by retention and integrity policies.        |

### 21.2 Rental Unit Conventions

| Concept                  | Convention                                           |
|--------------------------|------------------------------------------------------|
| Rental Unit Identity     | Unique and stable internal identity.                 |
| Parent Property          | Exactly one property.                                |
| Organisational Ownership | Inherited from parent property.                      |
| Unit Reference           | Unique within parent property under proposed policy. |
| Initial Lifecycle State  | Active.                                              |
| Occupancy                | Derived from effective tenancy information.          |
| Availability             | Evaluated independently for the requested period.    |

### 21.3 Ownership Conventions

| Concept                | Convention                               |
|------------------------|------------------------------------------|
| Ownership Relationship | Explicit property-to-owner association.  |
| Multiple Owners        | Supported.                               |
| Ownership Scope        | Property level under proposed MVP model. |
| Effective Period       | Half-open date interval.                 |
| Open-Ended Ownership   | Supported.                               |
| Historical Ownership   | Preserved.                               |
| Ownership Interest     | Conditional upon approval.               |

### 21.4 Management Assignment Conventions

| Concept                     | Convention                                                   |
|-----------------------------|--------------------------------------------------------------|
| Assigned Manager            | Eligible same-agency staff membership.                       |
| Primary Manager Cardinality | Zero or one effective primary manager under proposed policy. |
| Multiple Managed Properties | Supported.                                                   |
| Effective Period            | Half-open interval.                                          |
| Historical Assignments      | Preserved.                                                   |
| Unassigned Property         | Explicitly permitted under proposed policy.                  |

## 22. Cross-Domain Business Rule Applicability

| Business Rule Area       | Application to Property Management                                                               |
|--------------------------|--------------------------------------------------------------------------------------------------|
| Organisational Ownership | Properties and rental units possess identifiable agency ownership.                               |
| Organisational Isolation | Property resources remain inaccessible outside authorised contexts.                              |
| Relationship Integrity   | Property-related relationships reference valid and consistently scoped entities.                 |
| Stable Identity          | Property and rental unit identities remain stable.                                               |
| Uniqueness               | Property references, unit references and effective associations preserve applicable constraints. |
| Validation               | Property, unit and relationship information remains valid.                                       |
| Authorisation            | Property management operations require applicable authority.                                     |
| Resource Access          | Owner and manager access remains relationship-scoped.                                            |
| Access Revocation        | Ended ownership and management relationships revoke applicable access.                           |
| Temporal Consistency     | Ownership and assignment periods remain unambiguous.                                             |
| Transaction Atomicity    | Coordinated ownership and assignment changes remain consistent.                                  |
| Concurrency Integrity    | Concurrent archival, tenancy and relationship operations preserve invariants.                    |
| Lifecycle Integrity      | Property and rental unit transitions remain valid.                                               |
| Historical Preservation  | Required ownership, management and property history remains available.                           |
| Record Disposal          | Permanent disposal satisfies retention and integrity requirements.                               |
| Audit Accountability     | Significant property management operations remain attributable.                                  |
| Privacy                  | Stakeholder and document information remains appropriately restricted.                           |

The exact applicable cross-domain rule identifiers shall be confirmed against the maintained cross-domain business rule catalogue.

## 23. Requirement Traceability

### 23.1 Functional Requirement Coverage

| Requirement | Description                       | Associated Business Rules                             |
|-------------|-----------------------------------|-------------------------------------------------------|
| FR-PRP-001  | Property Registration             | BR-PRP-001 through BR-PRP-005, BR-PRP-009             |
| FR-PRP-002  | Property Information Management   | BR-PRP-006, BR-PRP-007, BR-PRP-008                    |
| FR-PRP-003  | Property Archival                 | BR-PRP-009 through BR-PRP-014, BR-PRP-052, BR-PRP-054 |
| FR-PRP-004  | Rental Unit Management            | BR-PRP-015 through BR-PRP-022                         |
| FR-PRP-005  | Property Portfolio Management     | BR-PRP-023, BR-PRP-024                                |
| FR-PRP-006  | Property Ownership Management     | BR-PRP-025 through BR-PRP-034                         |
| FR-PRP-007  | Property Manager Assignment       | BR-PRP-035 through BR-PRP-041                         |
| FR-PRP-008  | Property Documentation Management | BR-PRP-042 through BR-PRP-044                         |
| FR-PRP-009  | Property Condition Tracking       | BR-PRP-045, BR-PRP-046                                |
| FR-PRP-010  | Property Occupancy Tracking       | BR-PRP-047 through BR-PRP-051                         |

Conditional rules apply only where their associated functionality has been approved and implemented.

### 23.2 Supporting Requirement Coverage

| Requirement Group | Business Rule Coverage                                                  |
|-------------------|-------------------------------------------------------------------------|
| FR-AGY            | Organisational ownership, membership eligibility and isolation.         |
| FR-IAM            | Property access, stakeholder associations and permission enforcement.   |
| FR-TEN            | Tenancy eligibility, archival restrictions and occupancy determination. |
| FR-MNT            | Maintenance dependencies and operational continuity.                    |
| FR-RPT            | Consistent property and portfolio occupancy calculations.               |
| FR-ADM            | Significant property management activity accountability.                |
| NFR-SEC           | Authorisation, organisational isolation and audit protection.           |
| NFR-PRV           | Restricted stakeholder and document information disclosure.             |
| NFR-REL           | Atomic operations, concurrency integrity and duplicate prevention.      |
| DR-INT            | Property identity, relationship integrity and uniqueness.               |
| DR-ISO            | Organisational ownership and cross-agency restrictions.                 |
| DR-VAL            | Property information and relationship validity.                         |
| DR-RET            | Historical property and relationship preservation.                      |
| DR-ARC            | Archival, restoration and disposal eligibility.                         |
| DR-AUD            | Property management activity accountability.                            |

### 23.3 User Story Traceability

| User Story | Associated Capability             | Associated Business Rules                             |
|------------|-----------------------------------|-------------------------------------------------------|
| US-PRP-001 | Property registration             | BR-PRP-001 through BR-PRP-005, BR-PRP-009             |
| US-PRP-002 | Property information management   | BR-PRP-006 through BR-PRP-008                         |
| US-PRP-003 | Property archival                 | BR-PRP-009 through BR-PRP-014, BR-PRP-052, BR-PRP-054 |
| US-PRP-004 | Rental unit management            | BR-PRP-015 through BR-PRP-022                         |
| US-PRP-005 | Portfolio management              | BR-PRP-023, BR-PRP-024                                |
| US-PRP-006 | Property ownership management     | BR-PRP-025 through BR-PRP-034                         |
| US-PRP-007 | Property manager assignment       | BR-PRP-035 through BR-PRP-041                         |
| US-PRP-008 | Property documentation management | BR-PRP-042 through BR-PRP-044                         |
| US-PRP-009 | Property condition tracking       | BR-PRP-045, BR-PRP-046                                |
| US-PRP-010 | Property occupancy tracking       | BR-PRP-047 through BR-PRP-051                         |

## 24. Domain Dependencies

### 24.1 Prerequisite Business Rules

Property and Portfolio Management depends on:

- [Cross-Domain Business Rules](cross-domain.md).
- [User and Access Management Business Rules](user-access-management.md).
- [Agency Management Business Rules](agency-management.md).

Agency identity, organisational ownership, staff membership and applicable authorisation functionality must be available before ordinary property management operations can be completed.

### 24.2 Coordinated Domain Dependencies

| Domain                                | Dependency                                                                  |
|---------------------------------------|-----------------------------------------------------------------------------|
| User and Access Management            | Owner identity associations, staff permissions and resource access.         |
| Agency and Organisation Management    | Organisational ownership, membership eligibility and management continuity. |
| Tenancy Management                    | Rental unit eligibility, occupancy derivation and archival restrictions.    |
| Financial Management                  | Property-related financial history and outstanding obligations.             |
| Maintenance and Contractor Management | Property-related maintenance responsibilities and archival restrictions.    |
| Communication and Notifications       | Contextual property communications and supported notifications.             |
| Platform Administration               | Administrative activity monitoring and protected audit information.         |

Property registration and basic portfolio management must not depend on completion of downstream operational domains.

Occupancy tracking requires coordinated implementation with Tenancy Management.

### 24.3 Downstream Domain Dependencies

Property and Portfolio Management establishes the asset foundation for:

- Tenancy Management.
- Financial Management.
- Maintenance and Contractor Management.
- Communication and Notifications.
- Inspection Management.
- Compliance Management.
- Reporting and Analytics.

Downstream domains must preserve applicable property identity, organisational ownership, lifecycle and historical integrity rules.

### 24.4 Implementation Sequencing Considerations

The recommended capability sequence is:

1. Property identity and organisational ownership.
2. Property registration.
3. Property information management.
4. Rental unit identity and parent relationships.
5. Rental unit management.
6. Property portfolio retrieval.
7. Property ownership associations.
8. Ownership effective period management.
9. Property manager assignments.
10. Assignment-derived resource access.
11. Property and rental unit archival.
12. Coordinated tenancy eligibility enforcement.
13. Occupancy derivation.
14. Optional property documentation management.
15. Optional property condition tracking.
16. Historical preservation and administrative accountability.

Organisational isolation and resource access restrictions must be introduced alongside property management functionality.

## 25. Unresolved Business Decisions

The following decisions require review before their proposed behaviour is treated as approved.

| Identifier | Decision                                | Related Business Rules        | Proposed Direction                                                                                        | Status     |
|------------|-----------------------------------------|-------------------------------|-----------------------------------------------------------------------------------------------------------|------------|
| BD-PRP-001 | Mandatory property attributes           | BR-PRP-004, BR-PRP-007        | Establish mandatory address and descriptive attributes during domain and data design.                     | Unresolved |
| BD-PRP-002 | Property classification vocabulary      | BR-PRP-004                    | Establish supported residential property classifications.                                                 | Unresolved |
| BD-PRP-003 | Property reference uniqueness           | BR-PRP-005                    | Use unique agency-scoped references where supported.                                                      | Proposed   |
| BD-PRP-004 | Address-based duplicate detection       | BR-PRP-005                    | Avoid global address uniqueness and consider advisory duplicate detection.                                | Proposed   |
| BD-PRP-005 | Property and rental unit representation | BR-PRP-016                    | Represent every independently rentable space as a rental unit, including standalone dwellings.            | Proposed   |
| BD-PRP-006 | Property registration prerequisites     | BR-PRP-004                    | Permit property registration before units, owners and managers are associated.                            | Proposed   |
| BD-PRP-007 | Future tenancy archival restrictions    | BR-PRP-011, BR-PRP-021        | Prevent archival while committed future tenancies exist.                                                  | Proposed   |
| BD-PRP-008 | Maintenance archival restrictions       | BR-PRP-011, BR-PRP-021        | Prevent archival where unresolved responsibilities require operational participation.                     | Unresolved |
| BD-PRP-009 | Financial archival restrictions         | BR-PRP-011, BR-PRP-012        | Preserve outstanding obligations and determine whether particular financial conditions prohibit archival. | Unresolved |
| BD-PRP-010 | Parent property archival behaviour      | BR-PRP-012                    | Preserve independent unit lifecycle states while restricting effective operations.                        | Proposed   |
| BD-PRP-011 | Property and unit restoration           | BR-PRP-013, BR-PRP-020        | Support authorised restoration only where explicitly approved.                                            | Unresolved |
| BD-PRP-012 | Historical rental unit reference reuse  | BR-PRP-018                    | Reserve historical unit references within their parent property.                                          | Proposed   |
| BD-PRP-013 | Owner identity representation           | BR-PRP-026                    | Determine whether owners may be recorded before establishing user accounts.                               | Unresolved |
| BD-PRP-014 | Supported owner types                   | BR-PRP-026                    | Support individual owners initially; defer complex ownership structures.                                  | Proposed   |
| BD-PRP-015 | Ownership granularity                   | BR-PRP-028                    | Establish ownership at property level rather than rental unit level.                                      | Proposed   |
| BD-PRP-016 | Ownership effective periods             | BR-PRP-029, BR-PRP-030        | Use half-open date intervals and support open-ended ownership.                                            | Proposed   |
| BD-PRP-017 | Fractional ownership interests          | BR-PRP-031                    | Determine whether ownership percentages are necessary within MVP scope.                                   | Unresolved |
| BD-PRP-018 | Historical owner access                 | BR-PRP-033                    | Revoke ordinary current access when ownership ends and define separately authorised historical access.    | Unresolved |
| BD-PRP-019 | Manager assignment cardinality          | BR-PRP-037                    | Permit zero or one effective primary manager per property.                                                | Proposed   |
| BD-PRP-020 | Management assignment granularity       | BR-PRP-038                    | Determine whether assignment effective boundaries use dates or timestamps.                                | Unresolved |
| BD-PRP-021 | Unassigned property management          | BR-PRP-039                    | Permit explicitly unassigned properties under agency administrative oversight.                            | Proposed   |
| BD-PRP-022 | Property document policy                | BR-PRP-042 through BR-PRP-044 | Establish supported document categories, formats, limits, associations and versioning rules.              | Unresolved |
| BD-PRP-023 | Property condition classification       | BR-PRP-045                    | Use Unknown, Excellent, Good, Fair and Poor as initial proposed classifications.                          | Proposed   |
| BD-PRP-024 | Operational availability restrictions   | BR-PRP-022, BR-PRP-049        | Determine whether temporary operational restrictions require a dedicated availability model.              | Unresolved |
| BD-PRP-025 | Occupancy calculation eligibility       | BR-PRP-047 through BR-PRP-051 | Derive contractual occupancy from effective tenancies and eligible rental units.                          | Proposed   |
| BD-PRP-026 | Property disposal and retention         | BR-PRP-054                    | Exclude general self-service permanent deletion from MVP.                                                 | Proposed   |

Decisions affecting mandatory MVP functionality must be resolved before the affected functionality is accepted for release.

Where proposed behaviour introduces functionality beyond established requirements, the corresponding requirement and user story documentation must be reviewed before approval.

## 26. Verification Summary

### 26.1 Property Registration Verification

Verification shall establish that:

- Property identities remain unique and stable.
- Every property possesses identifiable organisational ownership.
- Registration requires applicable authority.
- Invalid property information is rejected.
- Applicable uniqueness constraints remain enforceable.
- Repeated registration does not establish unintended duplicate consequences.

### 26.2 Property Lifecycle Verification

Verification shall establish that:

- Property lifecycle transitions remain valid.
- Active tenancies prevent property archival.
- Applicable future tenancy restrictions remain enforceable.
- Archived properties cannot establish prohibited operational relationships.
- Archival preserves required historical information.
- Conditional restoration does not reactivate invalid relationships.
- Concurrent archival and tenancy operations preserve integrity.

### 26.3 Rental Unit Verification

Verification shall establish that:

- Rental units reference valid parent properties.
- Organisational ownership remains consistent.
- Applicable unit reference uniqueness is preserved.
- Archived properties cannot receive ordinary new rental units.
- Active tenancies prevent rental unit archival.
- Rental unit lifecycle state remains distinct from occupancy.
- Availability is evaluated against applicable tenancy periods.

### 26.4 Portfolio Verification

Verification shall establish that:

- Portfolio retrieval remains agency-scoped.
- Resource access restrictions remain enforceable.
- Archived properties are excluded from default active retrieval.
- Related ownership records do not duplicate portfolio results.
- Collection counts reflect authorised information.
- Search, filtering and pagination preserve access restrictions.

### 26.5 Ownership Verification

Verification shall establish that:

- Ownership associations reference valid properties and owners.
- Multiple distinct owners may participate concurrently.
- Ownership effective periods remain valid.
- Duplicate overlapping ownership associations are prevented.
- Conditional ownership percentages preserve aggregate constraints.
- Ownership changes preserve historical information.
- Future ownership does not grant premature access.
- Ended ownership revokes applicable current access.

### 26.6 Management Assignment Verification

Verification shall establish that:

- Assignments reference eligible same-agency staff memberships.
- Cross-agency assignments are rejected.
- Applicable assignment cardinality is preserved.
- Effective assignment periods remain valid.
- Reassignment remains consistent.
- Staff eligibility changes revoke applicable management authority.
- Historical assignments remain attributable.
- Unassigned properties remain identifiable.

### 26.7 Documentation and Condition Verification

Where applicable, verification shall establish that:

- Documents possess valid property-related associations.
- Document access remains independently authorised.
- Cross-agency document access is prevented.
- Required document history remains preserved.
- Supported condition classifications remain valid.
- Condition observations remain attributable.
- Condition information remains independent of occupancy and compliance status.

### 26.8 Occupancy Verification

Verification shall establish that:

- Occupancy is derived from authoritative tenancy information.
- Future and draft tenancies do not establish premature occupancy.
- Multiple tenants do not inflate occupied unit counts.
- Archived units are excluded from ordinary current occupancy calculations.
- Zero eligible units produce a not-applicable result.
- Multi-unit property occupancy remains consistent.
- Portfolio occupancy uses unit-weighted aggregation.
- Historical occupancy information remains determinable.
- Occupancy and operational availability remain distinct.

### 26.9 Accountability Verification

Verification shall establish that:

- Significant property management operations produce required audit information.
- Historical ownership remains attributable.
- Historical management responsibility remains attributable.
- Property archival preserves dependent records.
- Permanent disposal respects applicable retention and integrity requirements.

Detailed test cases shall be established during subsequent testing and implementation activities.

## 27. Release Summary

### 27.1 MVP Business Rules

This specification establishes 54 business rules applicable to MVP Property and Portfolio Management functionality.

| Classification | Number of Rules |
|----------------|----------------:|
| Mandatory      |              47 |
| Conditional    |               7 |
| Total          |              54 |

Conditional rules remain mandatory whenever their defined applicability conditions are satisfied.

Property documentation management and property condition tracking remain Should Have MVP requirements.

Property restoration and fractional ownership interests must not independently expand mandatory MVP scope.

### 27.2 Post-MVP Considerations

Future property management extensions may include:

- Advanced property classification.
- Address validation service integration.
- Geospatial property information.
- Corporate and trust ownership structures.
- Advanced ownership interest management.
- Owner financial distribution.
- Multiple simultaneous property managers.
- Property management teams.
- Temporary rental availability restrictions.
- Advanced property document versioning.
- Comprehensive property inspection records.
- Property condition assessment workflows.
- Controlled inter-agency property transfer.
- Advanced historical portfolio reporting.
- Property management agreement tracking.

These considerations do not establish approved Post-MVP requirements.

Future capabilities must be assessed against established project scope and introduced through the applicable requirement and business rule change management processes.

### 27.3 Release Completion Criteria

Property and Portfolio Management functionality shall be considered eligible for release when:

- Applicable mandatory requirements have been satisfied.
- Applicable business rules have been implemented and verified.
- Property and rental unit identities remain stable.
- Organisational ownership and isolation have been verified.
- Property registration and modification preserve data integrity.
- Property and rental unit archival restrictions remain enforceable.
- Multiple property ownership relationships are supported.
- Ownership effective periods preserve relationship integrity.
- Property manager assignments remain appropriately restricted.
- Effective resource access revocation has been verified.
- Occupancy remains consistent with authoritative tenancy information.
- Required historical information remains preserved.
- Significant property management operations remain accountable.
- Unresolved decisions affecting mandatory functionality have been resolved.
- No unresolved critical property management or organisational isolation defects remain.

## 28. Specification Maintenance

Property and Portfolio Management business rules shall remain consistent with:

- Established project scope.
- Applicable system requirements.
- Cross-domain business rules.
- User and Access Management business rules.
- Agency and Organisation Management business rules.
- Tenancy Management business rules.
- Financial Management business rules.
- Maintenance and Contractor Management business rules.
- Domain and data models.
- Security design.
- Application architecture.
- Implementation artefacts.
- Verification evidence.

Changes affecting property identity, rental unit relationships, ownership participation, management responsibilities or occupancy determination shall be assessed for their impact across all applicable functional domains.

Changes shall follow the business rule change management conventions established in the [Business Rules Specification](README.md).
