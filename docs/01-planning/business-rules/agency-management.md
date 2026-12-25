# Agency and Organisation Management Business Rules

[Business Rules Specification](README.md) | [Cross-Domain Business Rules](cross-domain.md) | [Functional Requirements](../requirements/functional/agency-management.md) | [Epics, Features and User Stories](../user-stories/agency-management.md)

## 1. Introduction

### 1.1 Purpose

This document establishes the business rules governing agency registration, organisational identity, agency administration, configuration management, staff invitations, membership management, role assignment and organisational data isolation within EstateCore.

The purpose of these rules is to ensure that each agency operates within an independent organisational boundary, maintains appropriate administrative control and manages access to its operational resources through explicitly authorised relationships.

These rules establish the organisational foundations upon which EstateCore's property, tenancy, financial, maintenance and other operational capabilities depend.

### 1.2 Scope

This specification establishes business rules governing:

- Agency identity and registration.
- Initial agency administrator assignment.
- Agency lifecycle management.
- Agency profile management.
- Agency configuration management.
- Staff invitation creation and delivery.
- Invitation eligibility and validity.
- Invitation acceptance, expiration and revocation.
- Agency membership establishment.
- Agency membership retrieval.
- Agency staff role assignment.
- Administrative authority and delegation.
- Minimum administrator requirements.
- Agency membership removal.
- Membership re-establishment.
- Organisational data ownership.
- Multi-tenant data isolation.
- Organisational access revocation.
- Agency history preservation.
- Organisational activity accountability.

These rules primarily support Minimum Viable Product (MVP) functionality and shall remain applicable to subsequent functionality where relevant.

### 1.3 Associated Epic

- **Epic Identifier:** EP-AGY
- **Epic Name:** Agency and Organisation Management
- **Epic Specification:** [Agency and Organisation Management](../user-stories/agency-management.md)

### 1.4 Associated Personas

| Persona Identifier | Persona                | Relationship                                                                                |
|--------------------|------------------------|---------------------------------------------------------------------------------------------|
| PER-PLA            | Platform Administrator | Administers agency account eligibility and platform-level organisational restrictions.      |
| PER-AGY            | Agency Administrator   | Registers and administers agencies, manages staff memberships and assigns authorised roles. |
| PER-MGR            | Property Manager       | Participates in authorised agency operations through an eligible staff membership.          |
| PER-OWN            | Property Owner         | Accesses authorised resources through property ownership relationships.                     |
| PER-TEN            | Tenant                 | Accesses authorised resources through tenancy participation.                                |
| PER-CON            | Contractor             | Accesses authorised resources through contractor relationships and maintenance assignments. |

### 1.5 References

| Reference                                                                                       | Description                                                                                 |
|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| [Project Scope](../scope.md)                                                                    | Establishes organisational management objectives and functional boundaries.                 |
| [Agency Management Requirements](../requirements/functional/agency-management.md)               | Establishes applicable functional requirements.                                             |
| [User and Access Management Requirements](../requirements/functional/user-access-management.md) | Establishes identity, authentication and authorisation requirements.                        |
| [Platform Administration Requirements](../requirements/functional/platform-administration.md)   | Establishes platform-level agency administration requirements.                              |
| [Non-Functional Requirements](../requirements/non-functional.md)                                | Establishes applicable security, reliability and privacy requirements.                      |
| [Data Requirements](../requirements/data.md)                                                    | Establishes organisational ownership, relationship integrity and preservation requirements. |
| [Agency Management Epic](../user-stories/agency-management.md)                                  | Establishes associated features, user stories and acceptance criteria.                      |
| [User Roles and Personas](../user-stories/personas.md)                                          | Establishes stakeholder responsibilities and access boundaries.                             |
| [Cross-Domain Business Rules](cross-domain.md)                                                  | Establishes shared business invariants.                                                     |
| [User and Access Management Business Rules](user-access-management.md)                          | Establishes identity, authentication and access management policies.                        |
| [Business Rule Conventions](README.md#2-business-rule-conventions)                              | Establishes business rule documentation conventions.                                        |

## 2. Business Rule Catalogue

| Identifier | Business Rule                                 | Category      | Enforcement | Release |
|------------|-----------------------------------------------|---------------|-------------|---------|
| BR-AGY-001 | Independent Agency Identity                   | Structural    | Mandatory   | MVP     |
| BR-AGY-002 | Agency Registration Eligibility               | Operational   | Mandatory   | MVP     |
| BR-AGY-003 | Initial Agency Administrator Assignment       | Structural    | Mandatory   | MVP     |
| BR-AGY-004 | Atomic Agency Registration                    | Operational   | Mandatory   | MVP     |
| BR-AGY-005 | Agency Registration Uniqueness                | Constraint    | Mandatory   | MVP     |
| BR-AGY-006 | Agency Lifecycle Eligibility                  | Lifecycle     | Mandatory   | MVP     |
| BR-AGY-007 | Agency Suspension Boundaries                  | Authorisation | Mandatory   | MVP     |
| BR-AGY-008 | Agency Reactivation Eligibility               | Lifecycle     | Mandatory   | MVP     |
| BR-AGY-009 | Agency Profile Management Authority           | Authorisation | Mandatory   | MVP     |
| BR-AGY-010 | Agency Profile Information Validity           | Constraint    | Mandatory   | MVP     |
| BR-AGY-011 | Protected Agency Attributes                   | Authorisation | Mandatory   | MVP     |
| BR-AGY-012 | Agency Configuration Ownership                | Structural    | Conditional | MVP     |
| BR-AGY-013 | Agency Configuration Validity                 | Constraint    | Conditional | MVP     |
| BR-AGY-014 | Agency Configuration Precedence               | Operational   | Conditional | MVP     |
| BR-AGY-015 | Staff Invitation Authority                    | Authorisation | Mandatory   | MVP     |
| BR-AGY-016 | Staff Invitation Recipient Eligibility        | Constraint    | Mandatory   | MVP     |
| BR-AGY-017 | Pending Invitation Uniqueness                 | Constraint    | Mandatory   | MVP     |
| BR-AGY-018 | Staff Invitation Role Eligibility             | Authorisation | Mandatory   | MVP     |
| BR-AGY-019 | Staff Invitation Validity                     | Temporal      | Mandatory   | MVP     |
| BR-AGY-020 | Staff Invitation Confidentiality              | Constraint    | Mandatory   | MVP     |
| BR-AGY-021 | Staff Invitation Lifecycle                    | Lifecycle     | Mandatory   | MVP     |
| BR-AGY-022 | Staff Invitation Revocation                   | Operational   | Mandatory   | MVP     |
| BR-AGY-023 | Staff Invitation Reissuance                   | Operational   | Conditional | MVP     |
| BR-AGY-024 | Staff Invitation Acceptance Eligibility       | Operational   | Mandatory   | MVP     |
| BR-AGY-025 | Invitation Recipient Identity Verification    | Authorisation | Mandatory   | MVP     |
| BR-AGY-026 | Single-Use Invitation Acceptance              | Constraint    | Mandatory   | MVP     |
| BR-AGY-027 | Atomic Invitation Acceptance                  | Operational   | Mandatory   | MVP     |
| BR-AGY-028 | Agency Membership Establishment               | Structural    | Mandatory   | MVP     |
| BR-AGY-029 | Active Agency Membership Uniqueness           | Constraint    | Mandatory   | MVP     |
| BR-AGY-030 | Agency Membership Lifecycle                   | Lifecycle     | Mandatory   | MVP     |
| BR-AGY-031 | Agency Membership Retrieval                   | Authorisation | Mandatory   | MVP     |
| BR-AGY-032 | Agency Staff Role Assignment                  | Authorisation | Mandatory   | MVP     |
| BR-AGY-033 | Agency Staff Role Modification                | Operational   | Mandatory   | MVP     |
| BR-AGY-034 | Minimum Agency Administrator Requirement      | Constraint    | Mandatory   | MVP     |
| BR-AGY-035 | Concurrent Administrator Preservation         | Constraint    | Mandatory   | MVP     |
| BR-AGY-036 | Agency Membership Removal Authority           | Authorisation | Mandatory   | MVP     |
| BR-AGY-037 | Agency Membership Removal Consequences        | Operational   | Mandatory   | MVP     |
| BR-AGY-038 | Agency Membership Re-establishment            | Lifecycle     | Conditional | MVP     |
| BR-AGY-039 | Agency Operational Responsibility Continuity  | Operational   | Mandatory   | MVP     |
| BR-AGY-040 | Organisational Data Ownership                 | Structural    | Mandatory   | MVP     |
| BR-AGY-041 | Cross-Agency Relationship Restrictions        | Constraint    | Mandatory   | MVP     |
| BR-AGY-042 | Organisational Resource Isolation             | Authorisation | Mandatory   | MVP     |
| BR-AGY-043 | Independent Agency Access Revocation          | Authorisation | Mandatory   | MVP     |
| BR-AGY-044 | Agency History Preservation                   | Historical    | Mandatory   | MVP     |
| BR-AGY-045 | Agency Administrative Activity Accountability | Historical    | Mandatory   | MVP     |
| BR-AGY-046 | Agency Record Disposal Eligibility            | Constraint    | Mandatory   | MVP     |

## 3. Agency Identity and Registration

### BR-AGY-001 - Independent Agency Identity

**Rule Statement**

Every registered agency must possess a unique organisational identity that remains independent of its display name, staff memberships and operational resources.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Membership
- **Requirement References:** FR-AGY-001, FR-AGY-009, DR-INT-001
- **User Story References:** US-AGY-001
- **Related Business Rules:** BR-GLB-001, BR-GLB-005, BR-IAM-001

**Rationale**

Establish a stable organisational boundary for agency-owned information and operational relationships.

**Conditions**

An agency identity must remain stable throughout:

- Agency profile modifications.
- Agency configuration modifications.
- Staff membership changes.
- Administrative responsibility changes.
- Agency suspension and reactivation.

An agency display name must not independently establish organisational identity.

An agency must not be identified solely through the identity of its founding administrator.

**Verification Criteria**

- Every agency possesses a unique organisational identifier.
- Agency profile modifications preserve organisational identity.
- Staff membership changes do not alter agency identity.
- Distinct agencies remain independently identifiable.

### BR-AGY-002 - Agency Registration Eligibility

**Rule Statement**

An agency may be registered only when the registering actor and submitted organisational information satisfy all applicable registration requirements.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, User, Registration Information
- **Requirement References:** FR-AGY-001, DR-VAL-001, DR-VAL-002
- **User Story References:** US-AGY-001
- **Related Business Rules:** BR-IAM-007, BR-IAM-009, BR-AGY-003

**Rationale**

Prevent invalid organisational records and agency registration by ineligible accounts.

**Conditions**

Agency registration must require:

- An eligible authenticated user account.
- Valid mandatory agency information.
- Satisfaction of applicable organisational uniqueness requirements.
- Eligibility to establish the initial agency administrator membership.

The registering actor must not be required to possess an existing agency membership solely to establish a new agency.

The proposed MVP permits eligible users to register an agency without prior platform administrator approval.

Agency registration within EstateCore does not constitute verification of a real estate licence, legal business registration or regulatory authorisation.

**Violation Handling**

Failed registration must not establish an operational agency or unintended administrative permissions.

**Verification Criteria**

- Eligible authenticated users may register agencies.
- Suspended accounts cannot register agencies.
- Invalid or incomplete agency information is rejected.
- Failed registration does not establish partial organisational records.

### BR-AGY-003 - Initial Agency Administrator Assignment

**Rule Statement**

Every successfully registered agency must be established with an eligible initial agency administrator.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, User, Agency Membership, Role
- **Requirement References:** FR-AGY-001, FR-AGY-007
- **User Story References:** US-AGY-001, US-AGY-007
- **Related Business Rules:** BR-IAM-005, BR-IAM-026, BR-AGY-034

**Rationale**

Ensure newly registered agencies possess an authorised actor capable of administering organisational operations.

**Conditions**

The proposed MVP registration workflow assigns the registering user as the initial agency administrator.

The initial administrator assignment must:

- Reference the newly established agency.
- Reference the registering user's global identity.
- Establish an eligible agency membership.
- Grant only the applicable agency administrator permissions.

The initial administrator must not receive platform-level administrative permissions through agency registration.

Founding administrator status must not establish permanent privileges beyond the applicable membership and role assignment.

**Verification Criteria**

- Successful agency registration establishes an initial administrator.
- Initial administrator permissions apply only within the registered agency.
- Agency registration does not establish platform-level privileges.
- The founding administrator remains subject to ordinary membership and role management rules.

### BR-AGY-004 - Atomic Agency Registration

**Rule Statement**

Agency creation, initial membership establishment and initial administrator assignment must constitute a consistent and indivisible business operation.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Membership, Role Assignment
- **Requirement References:** FR-AGY-001, NFR-REL-001
- **User Story References:** US-AGY-001
- **Related Business Rules:** BR-GLB-021, BR-AGY-003, BR-AGY-034

**Rationale**

Prevent creation of agencies without valid administrative control.

**Conditions**

Successful registration must establish all required organisational records.

If any mandatory registration operation fails:

- Agency creation must not remain partially committed.
- Initial membership establishment must not remain partially committed.
- Initial administrator permissions must not remain partially committed.

Successful registration must not be reported before all mandatory organisational changes have been committed.

External notification delivery must not independently determine whether an otherwise successful registration has been committed.

**Verification Criteria**

- Successful registration establishes all required organisational records.
- Initial membership failure prevents incomplete agency creation.
- Administrator assignment failure prevents incomplete registration.
- Failed registration does not leave orphaned organisational relationships.

### BR-AGY-005 - Agency Registration Uniqueness

**Rule Statement**

Agency registration must preserve all explicitly established organisational identity and uniqueness constraints.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Organisational Identifier
- **Requirement References:** FR-AGY-001, DR-INT-003
- **User Story References:** US-AGY-001
- **Related Business Rules:** BR-GLB-007, BR-AGY-001

**Rationale**

Prevent ambiguous organisational identification and prohibited duplicate agency records.

**Conditions**

Every agency must possess a unique internal identifier.

The proposed MVP permits distinct agencies to possess identical display names.

Where an additional organisational identifier is supported, its applicable uniqueness scope must be explicitly established.

Repeated submission of the same registration operation must remain subject to applicable duplicate operation prevention requirements.

A shared display name must not be treated as evidence that two agencies represent the same legal organisation.

**Verification Criteria**

- Duplicate internal agency identifiers are prevented.
- Distinct agencies with identical display names remain distinguishable.
- Concurrent registration preserves organisational identity constraints.
- Repeated registration requests do not produce unintended duplicate consequences.

## 4. Agency Lifecycle Management

### BR-AGY-006 - Agency Lifecycle Eligibility

**Rule Statement**

Every agency must possess a valid organisational lifecycle state and may transition between states only through explicitly authorised lifecycle operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency
- **Requirement References:** FR-AGY-001, FR-ADM-001
- **User Story References:** US-AGY-001, US-ADM-002, US-ADM-003
- **Related Business Rules:** BR-GLB-025, BR-AGY-007, BR-AGY-008

**Rationale**

Establish consistent organisational eligibility throughout agency registration, suspension and reactivation.

**Conditions**

The proposed MVP agency lifecycle contains:

- Active.
- Suspended.

An active agency may exercise supported operational functionality subject to applicable authorisation and business rules.

A suspended agency must remain subject to organisational access restrictions.

Agency lifecycle state must remain distinct from:

- Individual user account state.
- Agency membership state.
- Property lifecycle state.
- Tenancy lifecycle state.
- Financial transaction state.
- Maintenance request state.

**Verification Criteria**

- Successfully registered agencies enter an eligible initial state.
- Authorised suspension establishes the applicable restrictions.
- Authorised reactivation restores eligible agency operations.
- Undefined lifecycle transitions are rejected.

### BR-AGY-007 - Agency Suspension Boundaries

**Rule Statement**

Suspension of an agency must restrict protected operational access within that agency without independently affecting unrelated organisational contexts.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Membership, Stakeholder Association
- **Requirement References:** FR-AGY-009, FR-ADM-001, NFR-SEC-004
- **User Story References:** US-AGY-009, US-ADM-002
- **Related Business Rules:** BR-IAM-008, BR-IAM-031, BR-AGY-043

**Rationale**

Ensure agency-level restrictions remain effective without unnecessarily restricting users' unrelated business relationships.

**Conditions**

Agency suspension must prevent ordinary protected operational access within the affected agency.

Suspension must not independently:

- Suspend associated global user accounts.
- Remove agency memberships.
- Terminate tenancies.
- Remove property ownership relationships.
- Cancel maintenance assignments.
- Cancel financial obligations.
- Delete operational records.
- Restrict unrelated agencies.

Explicitly authorised administrative, recovery or legally required information access may remain available under separately established policies.

The treatment of scheduled background operations during agency suspension must be established for each applicable domain.

**Verification Criteria**

- Suspended agencies cannot exercise ordinary protected operations.
- Existing sessions cannot bypass agency suspension.
- Unrelated agency contexts remain available to eligible users.
- Historical records and existing business obligations remain preserved.

### BR-AGY-008 - Agency Reactivation Eligibility

**Rule Statement**

A suspended agency may return to active operational status only through an explicitly authorised reactivation operation that satisfies applicable organisational eligibility requirements.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Membership
- **Requirement References:** FR-ADM-001, FR-AGY-009
- **User Story References:** US-ADM-003, US-AGY-009
- **Related Business Rules:** BR-AGY-006, BR-AGY-007, BR-AGY-034

**Rationale**

Prevent unauthorised restoration of restricted organisational functionality.

**Conditions**

Reactivation must require:

- An authorised platform administrative actor.
- An eligible suspended agency.
- Satisfaction of applicable minimum administrator requirements.
- Satisfaction of any other established reactivation conditions.

Reactivation must not independently:

- Restore removed memberships.
- Restore revoked permissions.
- Reactivate suspended global user accounts.
- Restore revoked authentication sessions.
- Reverse unrelated historical business operations.

**Verification Criteria**

- Eligible suspended agencies may be reactivated.
- Unauthorised reactivation is rejected.
- Reactivation preserves existing valid organisational relationships.
- Previously revoked permissions remain revoked.
- An agency cannot resume active operation without eligible administrative control.

## 5. Agency Profile Management

### BR-AGY-009 - Agency Profile Management Authority

**Rule Statement**

Agency profile information may be modified only by an actor possessing the applicable agency profile management permission.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Profile, User
- **Requirement References:** FR-AGY-002, FR-IAM-007
- **User Story References:** US-AGY-002
- **Related Business Rules:** BR-IAM-027, BR-IAM-030

**Rationale**

Prevent unauthorised modification of organisational information.

**Conditions**

Agency profile modification must occur within the applicable organisational context.

Ordinary agency membership must not independently grant profile modification authority.

Property owners, tenants and contractors must not receive profile management authority solely through stakeholder associations.

Platform administrative authority must not automatically grant unrestricted agency profile modification.

**Verification Criteria**

- Authorised administrators may modify eligible agency profile information.
- Unauthorised actors cannot modify agency profiles.
- Administrators cannot modify unrelated agency profiles.
- Stakeholder relationships do not independently grant profile management authority.

### BR-AGY-010 - Agency Profile Information Validity

**Rule Statement**

Agency profile information must satisfy applicable mandatory attribute, format and business validation requirements.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Profile
- **Requirement References:** FR-AGY-002, DR-VAL-001, DR-VAL-002, DR-VAL-003
- **User Story References:** US-AGY-002
- **Related Business Rules:** BR-GLB-008, BR-AGY-005

**Rationale**

Maintain consistent and reliable organisational information.

**Conditions**

Supported agency profile information may include:

- Agency display name.
- Business contact information.
- Business address.
- Supported organisational identifiers.
- Other explicitly approved organisational information.

Mandatory profile information must remain valid following modification.

An agency contact email address must remain distinct from individual user authentication identities.

The exact mandatory profile attributes shall be established during domain and data design.

**Verification Criteria**

- Valid agency profile modifications are accepted.
- Missing mandatory information is rejected.
- Invalid attribute formats are rejected.
- Failed modifications preserve previously valid information.

### BR-AGY-011 - Protected Agency Attributes

**Rule Statement**

Ordinary agency profile modification must not permit changes to protected organisational attributes or administrative relationships.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Profile
- **Requirement References:** FR-AGY-002, FR-ADM-001, DR-VAL-004
- **User Story References:** US-AGY-002
- **Related Business Rules:** BR-AGY-001, BR-AGY-006, BR-IAM-029

**Rationale**

Prevent circumvention of dedicated organisational lifecycle and authorisation operations.

**Conditions**

Ordinary profile modification must not directly modify:

- Internal agency identity.
- Administrative lifecycle state.
- Agency membership assignments.
- Agency staff roles.
- Platform-level permissions.
- Organisational ownership of existing records.
- Protected audit information.

Protected attributes must be modified only through their applicable authorised business operations.

**Verification Criteria**

- Protected agency attributes cannot be modified through profile operations.
- Profile modification cannot reactivate a suspended agency.
- Profile modification cannot establish administrative permissions.
- Agency identity and ownership boundaries remain unchanged.

## 6. Agency Configuration Management

### BR-AGY-012 - Agency Configuration Ownership

**Rule Statement**

Agency-specific configuration must belong to exactly one identifiable agency and may be managed only by appropriately authorised actors.

**Attributes**

- **Category:** Structural
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Configuration
- **Requirement References:** FR-AGY-003, DR-ISO-001
- **User Story References:** US-AGY-003
- **Related Business Rules:** BR-GLB-001, BR-IAM-030

**Rationale**

Allow agencies to maintain independent operational preferences without affecting unrelated organisations.

**Conditions**

Where agency configuration functionality is implemented:

- Configuration must have identifiable organisational ownership.
- Configuration retrieval must remain agency-scoped.
- Configuration modification must require applicable authority.
- Changes must not modify unrelated agency configuration.

Platform-wide configuration must remain distinguishable from agency-specific configuration.

**Verification Criteria**

- Agency configuration has identifiable organisational ownership.
- Authorised actors may modify supported settings.
- Unauthorised configuration changes are rejected.
- Configuration changes do not affect unrelated agencies.

### BR-AGY-013 - Agency Configuration Validity

**Rule Statement**

Agency configuration values must satisfy their explicitly established eligibility, format and operational constraints.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Agency Configuration, Configuration Setting
- **Requirement References:** FR-AGY-003, DR-VAL-003, DR-VAL-004
- **User Story References:** US-AGY-003
- **Related Business Rules:** BR-AGY-012, BR-AGY-014

**Rationale**

Prevent unsupported configuration values from introducing inconsistent operational behaviour.

**Conditions**

Every supported configuration setting must define:

- Its business purpose.
- Its permitted values.
- Its default behaviour.
- Its applicable modification authority.
- Its operational consequences.

Agency configuration must not disable mandatory security controls, organisational isolation or business invariants.

Configuration changes must not retroactively modify existing contractual or financial records unless an explicitly authorised business operation permits the modification.

**Verification Criteria**

- Supported configuration values are accepted.
- Unsupported configuration values are rejected.
- Mandatory business invariants remain enforceable.
- Configuration changes do not silently rewrite historical information.

### BR-AGY-014 - Agency Configuration Precedence

**Rule Statement**

Agency-specific configuration may override platform defaults only where the applicable setting explicitly permits organisational customisation.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Agency Configuration, Platform Configuration
- **Requirement References:** FR-AGY-003, FR-ADM-004
- **User Story References:** US-AGY-003
- **Related Business Rules:** BR-AGY-012, BR-AGY-013

**Rationale**

Establish predictable configuration behaviour while preserving mandatory platform restrictions.

**Conditions**

The proposed configuration precedence is:

1. Mandatory platform restrictions.
2. Explicitly permitted agency-specific configuration.
3. Applicable platform defaults.

Absence of an agency-specific value must result in the applicable default behaviour.

Agency configuration must not override mandatory platform restrictions.

MVP agency configuration must not depend on implementation of the Post-MVP platform configuration management interface.

**Verification Criteria**

- Mandatory platform restrictions retain precedence.
- Permitted agency settings override applicable defaults.
- Missing agency settings resolve to valid default behaviour.
- Agency configuration remains usable independently of deferred administrative interfaces.

## 7. Staff Invitation Management

### BR-AGY-015 - Staff Invitation Authority

**Rule Statement**

An agency staff invitation may be created only by an actor possessing the applicable invitation and role delegation authority within the intended agency.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Invitation, User
- **Requirement References:** FR-AGY-004, FR-IAM-007
- **User Story References:** US-AGY-004
- **Related Business Rules:** BR-IAM-029, BR-IAM-030, BR-AGY-018

**Rationale**

Prevent unauthorised establishment of agency staff access.

**Conditions**

Invitation creation requires:

- An eligible authenticated actor.
- An eligible agency context.
- Applicable invitation creation permission.
- Authority to delegate the intended staff role.
- Valid invitation recipient information.

An invitation must not grant operational access before successful acceptance.

**Verification Criteria**

- Authorised actors may create eligible invitations.
- Unauthorised invitation creation is rejected.
- Invitations cannot be created for unrelated agencies.
- Invitation creation does not independently establish staff membership.

### BR-AGY-016 - Staff Invitation Recipient Eligibility

**Rule Statement**

A staff invitation must identify an eligible intended recipient through a valid and consistently interpreted email address.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Invitation, User, Email Address
- **Requirement References:** FR-AGY-004, FR-AGY-005, DR-VAL-002
- **User Story References:** US-AGY-004, US-AGY-005
- **Related Business Rules:** BR-IAM-002, BR-IAM-003, BR-AGY-025

**Rationale**

Ensure invitations are associated with identifiable intended recipients.

**Conditions**

An invitation may target:

- An existing registered user.
- An individual who has not yet registered an account.

Recipient email addresses must follow the established email normalisation policy.

An individual with an existing active membership within the intended agency must not receive another invitation for an equivalent staff membership.

Existing stakeholder relationships must not independently prevent staff invitation eligibility.

Invitation creation must not unnecessarily disclose whether the recipient possesses an existing global account.

**Verification Criteria**

- Valid recipients may receive invitations.
- Invalid email addresses are rejected.
- Existing active staff memberships prevent duplicate membership invitations.
- Existing stakeholder relationships remain independent of invitation eligibility.

### BR-AGY-017 - Pending Invitation Uniqueness

**Rule Statement**

An agency must not possess multiple simultaneously eligible pending staff invitations for the same normalised recipient email address.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Invitation
- **Requirement References:** FR-AGY-004, DR-INT-003, NFR-REL-002
- **User Story References:** US-AGY-004
- **Related Business Rules:** BR-IAM-003, BR-AGY-019, BR-AGY-023

**Rationale**

Prevent conflicting invitations and ambiguous staff onboarding operations.

**Conditions**

The proposed uniqueness scope consists of:

- Intended agency.
- Normalised recipient email address.
- Effective pending invitation eligibility.

Invitations issued by different agencies to the same recipient remain independent.

Accepted, expired and revoked invitations do not independently prevent creation of a subsequent eligible invitation.

An invitation that has exceeded its expiration boundary must not remain eligible solely because its stored state has not been updated.

**Verification Criteria**

- Duplicate eligible pending invitations are prevented.
- Separate agencies may invite the same recipient.
- Expired and revoked invitations do not block valid subsequent invitations.
- Concurrent invitation creation preserves pending invitation uniqueness.

### BR-AGY-018 - Staff Invitation Role Eligibility

**Rule Statement**

Every staff invitation must specify an eligible agency staff role that the inviting actor is authorised to delegate.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Invitation, Role, User
- **Requirement References:** FR-AGY-004, FR-AGY-007
- **User Story References:** US-AGY-004, US-AGY-007
- **Related Business Rules:** BR-IAM-026, BR-IAM-029, BR-AGY-032

**Rationale**

Prevent privilege escalation through invitation-based onboarding.

**Conditions**

Invitation role assignment must:

- Reference a supported agency staff role.
- Remain within the intended agency context.
- Satisfy the inviting actor's delegation authority.
- Remain subject to applicable role eligibility restrictions.

Invitations must not establish platform-level administrative permissions.

The recipient must not be permitted to substitute an unauthorised role during invitation acceptance.

**Verification Criteria**

- Invitations may specify eligible staff roles.
- Unsupported role assignments are rejected.
- Invitations cannot grant platform-level privileges.
- Recipients cannot modify their assigned invitation role.

### BR-AGY-019 - Staff Invitation Validity

**Rule Statement**

A staff invitation may authorise membership establishment only while it satisfies all applicable temporal, lifecycle and organisational eligibility conditions.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Invitation, Agency
- **Requirement References:** FR-AGY-005, NFR-SEC-007
- **User Story References:** US-AGY-005
- **Related Business Rules:** BR-AGY-021, BR-AGY-024

**Rationale**

Prevent indefinite or inappropriate use of previously issued staff invitations.

**Conditions**

Every invitation must possess:

- An identifiable creation time.
- A finite expiration boundary.
- An intended recipient.
- An intended agency.
- An intended staff role.
- A valid invitation lifecycle state.

An invitation is temporally eligible only when the evaluation time precedes its expiration boundary.

The proposed MVP invitation validity period is seven calendar days from issuance, represented as a fixed expiration timestamp.

The final duration requires approval.

Agency suspension must prevent invitation acceptance while the agency remains suspended.

**Verification Criteria**

- Eligible unexpired invitations may be accepted.
- Expired invitations are rejected.
- Invitations are invalid at their expiration boundary.
- Suspended agencies cannot establish memberships through invitation acceptance.

### BR-AGY-020 - Staff Invitation Confidentiality

**Rule Statement**

Invitation credentials must remain confidential and may be used only for their explicitly intended staff onboarding operation.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Invitation, Invitation Credential
- **Requirement References:** FR-AGY-005, NFR-SEC-007, NFR-SEC-009
- **User Story References:** US-AGY-005
- **Related Business Rules:** BR-IAM-020, BR-IAM-023, BR-AGY-025

**Rationale**

Prevent unauthorised membership establishment through compromised invitation credentials.

**Conditions**

Invitation credentials must:

- Be associated with the intended invitation.
- Be restricted to their intended purpose.
- Remain subject to expiration and revocation.
- Be protected against unauthorised disclosure.

Raw invitation credentials must not be exposed through ordinary administrative retrieval, application logs or audit records.

Possession of an invitation credential alone must not bypass recipient identity verification.

**Verification Criteria**

- Invitation credentials cannot authorise unrelated operations.
- Administrative retrieval does not disclose raw invitation credentials.
- Invitation credentials are excluded from logs and audit records.
- Possession of an invitation credential does not bypass recipient verification.

### BR-AGY-021 - Staff Invitation Lifecycle

**Rule Statement**

Every staff invitation must possess a valid lifecycle state and may transition only through explicitly supported invitation operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Invitation
- **Requirement References:** FR-AGY-004, FR-AGY-005
- **User Story References:** US-AGY-004, US-AGY-005
- **Related Business Rules:** BR-GLB-025, BR-AGY-019, BR-AGY-022

**Rationale**

Establish predictable invitation behaviour throughout staff onboarding.

**Conditions**

The proposed invitation lifecycle includes:

- Pending.
- Accepted.
- Expired.
- Revoked.

Accepted, expired and revoked invitations are terminal.

An expired invitation must not return to a pending state.

A replacement invitation must establish a separately identifiable invitation record.

Expiration may be derived from temporal information rather than maintained exclusively as a stored lifecycle state.

**Verification Criteria**

- Newly issued invitations enter the pending state.
- Successful acceptance establishes the accepted state.
- Expired invitations cannot be accepted.
- Revoked invitations cannot be accepted.
- Terminal invitations cannot return to a pending state.

### BR-AGY-022 - Staff Invitation Revocation

**Rule Statement**

An eligible pending invitation may be revoked only by an actor possessing the applicable invitation management authority.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Invitation, User
- **Requirement References:** FR-AGY-004, FR-AGY-005
- **User Story References:** US-AGY-004, US-AGY-005
- **Related Business Rules:** BR-AGY-015, BR-AGY-021

**Rationale**

Allow agencies to withdraw previously established onboarding authorisation.

**Conditions**

Successful revocation must:

- Invalidate the invitation's acceptance eligibility.
- Preserve required invitation history.
- Record the applicable administrative activity.

Revocation must not remove a membership established through an already accepted invitation.

Removal of an existing membership requires a separate membership management operation.

**Verification Criteria**

- Authorised actors may revoke eligible pending invitations.
- Revoked invitations cannot establish memberships.
- Unauthorised revocation is rejected.
- Revocation does not remove existing staff memberships.

### BR-AGY-023 - Staff Invitation Reissuance

**Rule Statement**

Reissuance of a staff invitation must preserve invitation history and must not establish multiple simultaneously eligible invitation credentials for the same onboarding relationship.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Agency Invitation, Invitation Credential
- **Requirement References:** FR-AGY-004, FR-AGY-005, NFR-REL-001
- **User Story References:** US-AGY-004
- **Related Business Rules:** BR-AGY-017, BR-AGY-019, BR-AGY-022

**Rationale**

Allow invitation delivery or validity issues to be resolved without introducing conflicting onboarding credentials.

**Conditions**

Where invitation reissuance is supported:

- The actor must possess invitation creation authority.
- Recipient and role eligibility must be reassessed.
- Existing eligible invitation credentials must be invalidated when replaced.
- A replacement invitation must possess its own identity and expiration boundary.
- Previous invitation history must remain preserved.

Retrying delivery of an existing invitation is distinct from issuing a replacement invitation.

Delivery failure must not independently establish a second eligible invitation.

**Verification Criteria**

- Replacement invitations satisfy current eligibility conditions.
- Superseded credentials cannot be accepted.
- Previous invitation history remains available.
- Reissuance preserves pending invitation uniqueness.

## 8. Staff Invitation Acceptance

### BR-AGY-024 - Staff Invitation Acceptance Eligibility

**Rule Statement**

A staff invitation may be accepted only when the invitation, recipient, intended role and agency satisfy all applicable onboarding conditions.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Invitation, User, Agency, Role
- **Requirement References:** FR-AGY-005, FR-IAM-001
- **User Story References:** US-AGY-005
- **Related Business Rules:** BR-AGY-018, BR-AGY-019, BR-AGY-025

**Rationale**

Ensure membership establishment originates from valid and current onboarding authorisation.

**Conditions**

Invitation acceptance requires:

- An eligible authenticated user.
- Verified recipient identity.
- An eligible pending invitation.
- A valid invitation credential.
- An eligible agency lifecycle state.
- A supported intended staff role.
- Absence of a prohibited duplicate active membership.

The proposed policy requires the original invitation authorisation to remain valid at acceptance.

Where the inviting actor has lost the relevant delegation authority, the invitation must be reassessed or revoked according to the approved policy.

**Verification Criteria**

- Eligible recipients may accept valid invitations.
- Invalid or expired invitations are rejected.
- Suspended accounts cannot accept invitations.
- Unsupported role assignments cannot establish memberships.
- Existing active memberships prevent duplicate membership establishment.

### BR-AGY-025 - Invitation Recipient Identity Verification

**Rule Statement**

A staff invitation may be accepted only by the global user identity associated with its intended verified recipient email address.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Invitation, User, Verified Email Address
- **Requirement References:** FR-AGY-005, FR-IAM-001, NFR-SEC-001
- **User Story References:** US-AGY-005
- **Related Business Rules:** BR-IAM-003, BR-IAM-006, BR-AGY-020

**Rationale**

Prevent forwarded, intercepted or otherwise misapplied invitation credentials from establishing unauthorised memberships.

**Conditions**

Recipient identity evaluation must use the established email normalisation policy.

An existing registered recipient must authenticate using the intended account.

An unregistered recipient must establish an eligible account before membership establishment.

An invitation must not automatically transfer to another user account following an email address change.

The verified recipient email address must match the intended invitation recipient when acceptance occurs.

**Verification Criteria**

- The intended verified recipient may accept an eligible invitation.
- An unrelated account cannot accept the invitation.
- Unverified email ownership cannot bypass recipient restrictions.
- Equivalent supported email representations are evaluated consistently.

### BR-AGY-026 - Single-Use Invitation Acceptance

**Rule Statement**

A staff invitation must not authorise more than one successful agency membership establishment operation.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Invitation, Agency Membership
- **Requirement References:** FR-AGY-005, NFR-REL-002, NFR-REL-003
- **User Story References:** US-AGY-005
- **Related Business Rules:** BR-GLB-022, BR-AGY-021, BR-AGY-027

**Rationale**

Prevent repeated or concurrent invitation acceptance from establishing duplicate memberships.

**Conditions**

Successful acceptance must consume the invitation's onboarding authorisation.

Concurrent acceptance attempts must not establish multiple memberships.

Previously accepted invitations must not restore memberships that have subsequently been removed.

Repeated delivery of an invitation message must not establish additional acceptance eligibility.

**Verification Criteria**

- An invitation may be successfully accepted only once.
- Concurrent acceptance attempts cannot establish duplicate memberships.
- Accepted invitations cannot be reused.
- Removed memberships cannot be restored using previously accepted invitations.

### BR-AGY-027 - Atomic Invitation Acceptance

**Rule Statement**

Invitation consumption, agency membership establishment and initial staff role assignment must constitute a consistent and indivisible business operation.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Invitation, Agency Membership, Role Assignment
- **Requirement References:** FR-AGY-005, NFR-REL-001, NFR-REL-002
- **User Story References:** US-AGY-005
- **Related Business Rules:** BR-GLB-021, BR-AGY-026, BR-AGY-028

**Rationale**

Prevent partially completed onboarding operations.

**Conditions**

Successful acceptance must:

- Establish the eligible agency membership.
- Establish the intended staff role assignment.
- Mark the invitation as accepted.
- Establish required administrative accountability.

If a mandatory acceptance operation fails, its associated changes must not remain partially committed.

A failed acceptance must not consume an otherwise eligible invitation solely because an internal operation failed.

**Verification Criteria**

- Successful acceptance establishes all required membership information.
- Membership creation failure prevents invitation consumption.
- Role assignment failure prevents incomplete membership establishment.
- Concurrent acceptance preserves invitation and membership integrity.

## 9. Agency Membership Management

### BR-AGY-028 - Agency Membership Establishment

**Rule Statement**

Every agency staff membership must establish an explicit relationship between one global user identity and one agency.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, User, Agency Membership
- **Requirement References:** FR-AGY-001, FR-AGY-005, DR-INT-004
- **User Story References:** US-AGY-001, US-AGY-005
- **Related Business Rules:** BR-IAM-001, BR-IAM-026, BR-AGY-029

**Rationale**

Separate global identity from organisational staff participation.

**Conditions**

A membership must reference:

- An identifiable agency.
- An identifiable global user.
- Applicable membership lifecycle information.
- Applicable staff role information.
- Required membership establishment metadata.

Membership establishment must originate from an explicitly supported operation, including:

- Initial agency registration.
- Successful staff invitation acceptance.
- Other subsequently approved membership establishment operations.

Property ownership, tenancy participation and contractor relationships must not automatically establish agency staff membership.

**Verification Criteria**

- Every membership references a valid agency and user.
- Membership establishment requires an approved operation.
- Stakeholder relationships do not automatically establish staff membership.
- Memberships remain independent across agencies.

### BR-AGY-029 - Active Agency Membership Uniqueness

**Rule Statement**

A user must not possess multiple simultaneously active staff memberships representing participation within the same agency.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, User, Agency Membership
- **Requirement References:** FR-AGY-005, DR-INT-003, NFR-REL-002
- **User Story References:** US-AGY-005
- **Related Business Rules:** BR-AGY-028, BR-AGY-030

**Rationale**

Prevent ambiguous organisational participation and conflicting membership records.

**Conditions**

The active membership uniqueness scope consists of:

- Global user identity.
- Agency identity.
- Active membership eligibility.

A user may possess active memberships within multiple distinct agencies.

Historical membership periods must remain distinguishable from current active participation.

Multiple supported role assignments, where permitted, must not require duplicate active memberships.

**Verification Criteria**

- Duplicate active memberships within one agency are prevented.
- Users may participate in multiple agencies.
- Historical membership periods remain distinguishable.
- Concurrent membership establishment preserves uniqueness.

### BR-AGY-030 - Agency Membership Lifecycle

**Rule Statement**

Every agency membership must possess a valid lifecycle state and may transition only through explicitly supported membership operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Membership
- **Requirement References:** FR-AGY-005, FR-AGY-008
- **User Story References:** US-AGY-005, US-AGY-008
- **Related Business Rules:** BR-GLB-025, BR-AGY-037, BR-AGY-038

**Rationale**

Establish consistent staff participation and removal behaviour.

**Conditions**

The proposed MVP membership lifecycle contains:

- Active.
- Removed.

A pending invitation does not constitute an active membership.

An active membership remains subject to account, agency and role eligibility requirements.

Global account suspension and agency suspension must not automatically transition active memberships into the removed state.

The proposed re-establishment policy creates a new identifiable participation period rather than silently reopening historical membership access.

**Verification Criteria**

- Successful onboarding establishes an active membership.
- Authorised removal ends active participation.
- Pending invitations do not establish membership access.
- Account and agency suspension remain distinct from membership removal.

### BR-AGY-031 - Agency Membership Retrieval

**Rule Statement**

Agency membership information may be retrieved only within an explicitly authorised organisational and information access scope.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Membership, User, Agency
- **Requirement References:** FR-AGY-006, FR-IAM-009, NFR-PRV-002
- **User Story References:** US-AGY-006
- **Related Business Rules:** BR-IAM-036, BR-IAM-037, BR-IAM-038

**Rationale**

Prevent unnecessary disclosure of agency staff information.

**Conditions**

Membership retrieval must consider:

- The requesting actor's organisational context.
- Applicable membership retrieval permissions.
- Permitted personal information disclosure.
- Historical membership access eligibility.

Membership collections must exclude unrelated agency records.

Membership retrieval must not disclose authentication credentials or unrelated global user relationships.

**Verification Criteria**

- Authorised actors may retrieve eligible agency memberships.
- Unrelated agency memberships remain inaccessible.
- Confidential account information is excluded.
- Collection counts and filters respect organisational boundaries.

## 10. Agency Staff Roles and Administrative Control

### BR-AGY-032 - Agency Staff Role Assignment

**Rule Statement**

An agency staff role may be assigned only to an eligible membership by an actor possessing the applicable role delegation authority.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Membership, Role, User
- **Requirement References:** FR-AGY-007, FR-IAM-007
- **User Story References:** US-AGY-007
- **Related Business Rules:** BR-IAM-026, BR-IAM-029, BR-AGY-034

**Rationale**

Ensure agency staff permissions originate from explicitly authorised organisational assignments.

**Conditions**

The proposed MVP staff roles include:

- Agency Administrator.
- Property Manager.

Role assignments must remain associated with their applicable agency membership.

Platform administrative roles must not be assigned through agency role management.

External stakeholder personas must not automatically be represented as agency staff roles.

The permitted number of simultaneous staff roles per membership shall be established during security and domain design.

**Verification Criteria**

- Eligible memberships may receive supported staff roles.
- Unsupported role assignments are rejected.
- Agency roles cannot grant platform-level permissions.
- Role assignments remain independently scoped to their agency.

### BR-AGY-033 - Agency Staff Role Modification

**Rule Statement**

Modification of an agency staff role must preserve organisational authorisation boundaries and applicable administrative continuity requirements.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Membership, Role Assignment
- **Requirement References:** FR-AGY-007, FR-IAM-007, NFR-SEC-003
- **User Story References:** US-AGY-007
- **Related Business Rules:** BR-IAM-029, BR-IAM-040, BR-AGY-034

**Rationale**

Allow organisational responsibilities to change without introducing unauthorised access or administrative lockout.

**Conditions**

Role modification must require:

- An eligible administrative actor.
- An eligible target membership.
- Authority to modify the intended role assignment.
- Satisfaction of minimum administrator requirements.

Successful role modification must revoke permissions no longer granted by the resulting assignment.

Historical role information must remain available where required for accountability.

Role modification must not independently modify unrelated agency memberships.

**Verification Criteria**

- Authorised role modifications succeed.
- Unauthorised privilege escalation is rejected.
- Removed permissions cease to authorise subsequent operations.
- Role modifications preserve administrative continuity.
- Unrelated agency roles remain unchanged.

### BR-AGY-034 - Minimum Agency Administrator Requirement

**Rule Statement**

Every active agency must retain at least one eligible agency administrator capable of exercising the required organisational administrative responsibilities.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Membership, User, Role
- **Requirement References:** FR-AGY-001, FR-AGY-007, FR-AGY-008
- **User Story References:** US-AGY-001, US-AGY-007, US-AGY-008
- **Related Business Rules:** BR-AGY-003, BR-AGY-035, BR-AGY-036

**Rationale**

Prevent active agencies from losing all eligible administrative control.

**Conditions**

An eligible agency administrator must possess:

- An eligible global user account.
- An active agency membership.
- The required agency administrator permissions.
- Applicable organisational access eligibility.

The following operations must evaluate their impact on administrative continuity:

- Administrator role removal.
- Administrator membership removal.
- Global administrator account suspension.
- Agency reactivation.
- Other operations affecting administrator eligibility.

Ordinary agency-level operations must not remove the final eligible administrator.

Platform-level security suspension must remain possible where necessary.

Where mandatory platform security action would leave an active agency without an eligible administrator, the affected agency must enter an explicitly controlled recovery condition.

The proposed recovery policy suspends the affected agency until eligible administrative control is restored.

**Verification Criteria**

- Every newly registered agency possesses an eligible administrator.
- Removing the final eligible administrator through ordinary agency operations is rejected.
- Administrator demotion preserves minimum administrator requirements.
- Platform security restrictions cannot be bypassed through administrator preservation rules.
- Agency reactivation requires restored eligible administrative control.

### BR-AGY-035 - Concurrent Administrator Preservation

**Rule Statement**

Concurrent administrative operations must not collectively violate the minimum agency administrator requirement.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Membership, Role Assignment
- **Requirement References:** FR-AGY-007, FR-AGY-008, NFR-REL-002
- **User Story References:** US-AGY-007, US-AGY-008
- **Related Business Rules:** BR-GLB-022, BR-AGY-034

**Rationale**

Prevent race conditions from removing all eligible administrative control.

**Conditions**

Administrator preservation must be evaluated against the effective committed organisational state.

Independent validation of concurrent operations must not permit an invalid combined outcome.

For example, where an agency possesses exactly two eligible administrators, concurrent ordinary operations attempting to remove both administrators must not both succeed.

Cross-agency effects of global account suspension must also preserve the applicable administrative recovery policy.

**Verification Criteria**

- Concurrent administrator removal cannot leave an active agency without eligible administrative control.
- Concurrent role demotion and membership removal preserve the invariant.
- Failed concurrent operations do not establish partial role changes.
- Global account restrictions are coordinated with affected agency lifecycle requirements.

## 11. Agency Membership Removal

### BR-AGY-036 - Agency Membership Removal Authority

**Rule Statement**

An agency membership may be removed only through an explicitly authorised membership removal operation.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Membership, Agency, User
- **Requirement References:** FR-AGY-008, FR-IAM-007
- **User Story References:** US-AGY-008
- **Related Business Rules:** BR-IAM-029, BR-AGY-034, BR-AGY-039

**Rationale**

Prevent unauthorised termination of organisational participation.

**Conditions**

Membership removal must require:

- An eligible requesting actor.
- Applicable membership removal authority.
- An eligible target membership.
- Satisfaction of administrative continuity requirements.
- Satisfaction of applicable operational responsibility policies.

Self-removal must be permitted only where an explicitly supported policy authorises it.

Removing a membership from one agency must not remove memberships from unrelated agencies.

**Verification Criteria**

- Authorised actors may remove eligible memberships.
- Unauthorised removal is rejected.
- Removing the final eligible administrator is prevented.
- Unrelated agency memberships remain unaffected.

### BR-AGY-037 - Agency Membership Removal Consequences

**Rule Statement**

Successful membership removal must terminate active staff participation and revoke all operational permissions derived exclusively from the removed membership.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Membership, User, Role Assignment
- **Requirement References:** FR-AGY-008, FR-IAM-009, DR-RET-002
- **User Story References:** US-AGY-008
- **Related Business Rules:** BR-IAM-035, BR-IAM-040, BR-AGY-043

**Rationale**

Ensure former staff members cannot continue exercising revoked organisational authority.

**Conditions**

Successful removal must:

- End active membership eligibility.
- Revoke membership-derived permissions.
- Apply applicable operational responsibility policies.
- Preserve required membership history.
- Record applicable administrative activity.

Membership removal must not independently:

- Delete the global user account.
- Suspend the global user account.
- Remove unrelated agency memberships.
- Terminate independent property ownership relationships.
- Terminate independent tenancy participation.
- Delete historical business records.

Previously established sessions must not preserve revoked membership permissions.

**Verification Criteria**

- Removed memberships cannot authorise protected staff operations.
- Existing sessions cannot bypass membership removal.
- Independent stakeholder access remains subject to its own policies.
- Unrelated agency memberships remain valid.
- Required historical participation remains preserved.

### BR-AGY-038 - Agency Membership Re-establishment

**Rule Statement**

A previously removed staff member may regain agency participation only through a new explicitly authorised membership establishment operation.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Agency Membership, Agency Invitation, User
- **Requirement References:** FR-AGY-005, FR-AGY-008, DR-RET-002
- **User Story References:** US-AGY-005, US-AGY-008
- **Related Business Rules:** BR-AGY-026, BR-AGY-029, BR-AGY-030

**Rationale**

Allow legitimate staff rejoining without restoring obsolete permissions or obscuring historical participation.

**Conditions**

The proposed MVP re-establishment workflow requires a new eligible staff invitation.

Re-establishment must reassess:

- User account eligibility.
- Agency lifecycle eligibility.
- Staff role eligibility.
- Applicable invitation conditions.
- Active membership uniqueness.

Previous role assignments must not automatically become effective.

Previous membership history must remain distinguishable from the newly established participation period.

**Verification Criteria**

- Eligible former staff may rejoin through approved onboarding.
- Previously consumed invitations cannot restore membership.
- Previous permissions are not automatically restored.
- Historical participation remains distinguishable.

### BR-AGY-039 - Agency Operational Responsibility Continuity

**Rule Statement**

Agency membership removal or role modification must not leave operational responsibilities in an invalid or unaccountable state.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency Membership, Manager Assignment, Business Resource
- **Requirement References:** FR-AGY-008, FR-PRP-007, DR-INT-004
- **User Story References:** US-AGY-008
- **Related Business Rules:** BR-IAM-035, BR-AGY-034, BR-AGY-037

**Rationale**

Preserve organisational accountability when staff participation changes.

**Conditions**

Affected operational responsibilities may include:

- Property management assignments.
- Outstanding maintenance coordination responsibilities.
- Internal administrative responsibilities.
- Other explicitly assigned operational tasks.

Where an operational resource requires an eligible assigned staff member, membership removal must either:

- Establish an eligible replacement assignment.
- Transition the responsibility into an explicitly permitted unassigned state.
- Reject the removal until the applicable continuity requirements are satisfied.

The applicable domain must establish which outcomes are permitted.

Emergency security revocation must not be delayed solely because operational responsibilities remain assigned.

In such cases, affected responsibilities must enter an explicitly controlled reassignment or recovery condition.

Historical responsibility attribution must remain preserved.

**Verification Criteria**

- Membership removal does not leave prohibited active assignments.
- Required reassignment conditions remain enforceable.
- Security revocation cannot be bypassed through outstanding assignments.
- Historical staff responsibility remains attributable.

## 12. Organisational Ownership and Data Isolation

### BR-AGY-040 - Organisational Data Ownership

**Rule Statement**

Every agency-scoped operational record must belong to exactly one identifiable agency.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency-Owned Business Record
- **Requirement References:** FR-AGY-009, DR-ISO-001, DR-ISO-003
- **User Story References:** US-AGY-009
- **Related Business Rules:** BR-GLB-001, BR-GLB-004

**Rationale**

Establish unambiguous organisational ownership throughout EstateCore.

**Conditions**

Agency-scoped information may include:

- Agency memberships.
- Staff invitations.
- Properties and rental units.
- Property ownership associations.
- Property management assignments.
- Tenancies and rental agreements.
- Rental charges and payment records.
- Maintenance requests and work orders.
- Agency-scoped communications.
- Inspection and compliance records.
- Organisational reports and administrative activity.

Organisational ownership may be established directly or through an unambiguous relationship to an agency-owned parent record.

Global user identities remain distinct from agency-owned operational records.

Organisational ownership must not be changed through ordinary resource modification.

**Verification Criteria**

- Every agency-scoped record has identifiable organisational ownership.
- Global user identities remain independently scoped.
- Child resources resolve to the correct organisational context.
- Ordinary modifications cannot transfer records between agencies.

### BR-AGY-041 - Cross-Agency Relationship Restrictions

**Rule Statement**

Relationships between agency-scoped operational records must not connect resources belonging to different agencies unless an explicitly approved cross-organisational business operation permits the relationship.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency-Owned Business Record
- **Requirement References:** FR-AGY-009, DR-ISO-002, DR-INT-004
- **User Story References:** US-AGY-009
- **Related Business Rules:** BR-GLB-003, BR-AGY-040

**Rationale**

Prevent invalid organisational relationships and indirect cross-agency information exposure.

**Conditions**

Agency-scoped relationships must preserve consistent organisational ownership.

Prohibited relationships include:

- A tenancy referencing a rental unit owned by another agency.
- A payment allocation referencing an unrelated agency's rental charge.
- A maintenance work order referencing another agency's maintenance request.
- A property manager assignment referencing an unrelated agency membership.
- An agency-scoped communication referencing an unauthorised external agency resource.

Relationships to shared global identities are permitted only through explicitly supported association types.

No general cross-agency operational resource transfer is established by the MVP.

**Verification Criteria**

- Valid same-agency relationships are accepted.
- Prohibited cross-agency relationships are rejected.
- Shared global identities do not bypass organisational restrictions.
- Concurrent operations preserve organisational relationship integrity.

### BR-AGY-042 - Organisational Resource Isolation

**Rule Statement**

Agency-scoped operational information must remain inaccessible outside its explicitly authorised organisational context.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, User, Agency-Owned Business Record
- **Requirement References:** FR-AGY-009, FR-IAM-009, NFR-SEC-004
- **User Story References:** US-AGY-009
- **Related Business Rules:** BR-GLB-002, BR-IAM-030, BR-IAM-038

**Rationale**

Preserve confidentiality and operational independence between agencies.

**Conditions**

Organisational isolation must apply to:

- Resource creation.
- Resource retrieval.
- Resource modification.
- Resource archival and deletion.
- Search and filtering.
- Collection retrieval.
- Document and attachment access.
- Reports and exports.
- Aggregated information.
- Background operations.
- Cached operational information.

An agency identifier supplied by a requesting actor must not independently establish access.

Platform administrative access must remain restricted to explicitly authorised administrative operations.

**Verification Criteria**

- Users cannot retrieve unrelated agency resources.
- Users cannot modify unrelated agency resources.
- Search and collection operations preserve agency isolation.
- Reports and aggregated information exclude unauthorised agency data.
- Background and cached operations preserve organisational boundaries.

### BR-AGY-043 - Independent Agency Access Revocation

**Rule Statement**

Revocation of access within one agency must affect only the permissions and relationships subject to that revocation.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Membership, User, Permission
- **Requirement References:** FR-AGY-008, FR-AGY-009, FR-IAM-009
- **User Story References:** US-AGY-008, US-AGY-009
- **Related Business Rules:** BR-IAM-031, BR-IAM-040, BR-AGY-037

**Rationale**

Ensure organisational restrictions remain effective without introducing unintended global access consequences.

**Conditions**

Agency-specific revocation may result from:

- Agency suspension.
- Membership removal.
- Staff role modification.
- Termination of an agency-scoped stakeholder relationship.

Affected permissions must cease to authorise subsequent protected operations.

Independent permissions must remain valid where their own eligibility conditions continue to be satisfied.

Agency-specific revocation must not independently establish global account suspension.

**Verification Criteria**

- Revoked agency permissions cannot authorise subsequent operations.
- Unrelated agency permissions remain valid.
- Independent stakeholder relationships remain separately evaluated.
- Existing authentication sessions do not bypass effective revocation.

## 13. Agency History and Accountability

### BR-AGY-044 - Agency History Preservation

**Rule Statement**

Agency lifecycle, membership and administrative changes must preserve historical information required for organisational accountability and business relationship integrity.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency Membership, Agency Invitation
- **Requirement References:** DR-RET-002, DR-AUD-002, FR-AGY-008
- **User Story References:** US-AGY-007, US-AGY-008
- **Related Business Rules:** BR-IAM-042, BR-AGY-037

**Rationale**

Maintain reliable historical attribution of organisational operations.

**Conditions**

Required historical information may include:

- Agency establishment information.
- Previous agency lifecycle states.
- Invitation issuance and acceptance history.
- Membership participation periods.
- Historical staff role assignments.
- Historical property management responsibilities.
- Administrative activity attribution.

Membership removal and agency suspension must not independently destroy historical information.

Historical preservation must remain subject to applicable privacy and retention policies.

**Verification Criteria**

- Removed memberships remain historically identifiable.
- Historical role assignments remain attributable.
- Agency suspension preserves operational history.
- Historical information remains protected by applicable access restrictions.

### BR-AGY-045 - Agency Administrative Activity Accountability

**Rule Statement**

Security-significant agency administrative operations must retain sufficient protected audit information to establish the responsible actor, affected organisation, operation and outcome.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, User, Administrative Activity, Audit Record
- **Requirement References:** NFR-SEC-008, DR-AUD-002, FR-ADM-005
- **User Story References:** US-AGY-001, US-AGY-004, US-AGY-005, US-AGY-007, US-AGY-008
- **Related Business Rules:** BR-IAM-041, BR-AGY-044

**Rationale**

Support organisational accountability and investigation of administrative changes.

**Conditions**

Designated administrative activities include:

- Agency registration.
- Significant agency profile modifications.
- Agency configuration modifications.
- Invitation creation.
- Invitation revocation.
- Invitation acceptance.
- Membership establishment.
- Staff role modification.
- Membership removal.
- Agency suspension.
- Agency reactivation.

Successful state-changing operations must establish their required audit information consistently with the committed business operation.

Failed security-significant attempts may be recorded separately according to applicable security policies.

Audit information must not contain raw invitation credentials, authentication secrets or unnecessary confidential personal information.

**Verification Criteria**

- Designated administrative operations produce appropriate audit information.
- Administrative activities remain attributable to responsible actors.
- Successful and unsuccessful operations remain distinguishable.
- Audit records exclude confidential credentials.
- Audit records remain protected against unauthorised modification.

### BR-AGY-046 - Agency Record Disposal Eligibility

**Rule Statement**

Permanent disposal of agency information must occur only through an explicitly authorised operation that satisfies applicable retention, privacy and relationship integrity requirements.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Agency-Owned Business Record
- **Requirement References:** DR-ARC-003, DR-ARC-004, DR-RET-003
- **User Story References:** US-AGY-008
- **Related Business Rules:** BR-AGY-040, BR-AGY-044, BR-IAM-042

**Rationale**

Prevent destructive organisational deletion from compromising historical records or outstanding business obligations.

**Conditions**

Agency suspension must not be interpreted as permanent agency deletion.

Membership removal must not independently authorise disposal of associated historical records.

Permanent agency disposal must consider:

- Applicable retention obligations.
- Existing contractual relationships.
- Outstanding financial obligations.
- Historical operational records.
- Required audit information.
- Personal information disposal requirements.
- Referential integrity.

The MVP does not establish a general self-service permanent agency deletion workflow.

Where disposal is required, an explicitly approved administrative and data retention policy must govern the operation.

**Verification Criteria**

- Ordinary agency operations cannot permanently delete required organisational history.
- Agency suspension preserves existing records.
- Membership removal does not trigger destructive organisational deletion.
- Disposal restrictions preserve applicable retention and relationship integrity requirements.

## 14. Lifecycle Definitions

### 14.1 Agency Lifecycle

| State     | Description                                                          | Operational Access                                                |
|-----------|----------------------------------------------------------------------|-------------------------------------------------------------------|
| Active    | Agency satisfies applicable organisational eligibility requirements. | Permitted according to applicable permissions and business rules. |
| Suspended | Agency is subject to an effective administrative restriction.        | Ordinary protected operational access prohibited.                 |

Agency suspension must remain distinguishable from permanent deletion.

### 14.2 Agency State Transitions

| Current State | Operation or Event          | Resulting State | Preconditions                                                    | Business Rule References           |
|---------------|-----------------------------|-----------------|------------------------------------------------------------------|------------------------------------|
| None          | Register agency             | Active          | Valid registration and eligible initial administrator.           | BR-AGY-002, BR-AGY-003, BR-AGY-004 |
| Active        | Suspend agency              | Suspended       | Authorised platform administrative operation.                    | BR-AGY-006, BR-AGY-007             |
| Active        | Administrative control lost | Suspended       | Approved administrative recovery policy applies.                 | BR-AGY-034                         |
| Suspended     | Reactivate agency           | Active          | Authorised reactivation and restored administrative eligibility. | BR-AGY-008, BR-AGY-034             |

Undefined lifecycle transitions are prohibited unless established through an approved business rule change.

### 14.3 Agency State Diagram

    stateDiagram-v2
        [*] --> Active: Register agency

        Active --> Suspended: Suspend agency
        Active --> Suspended: Administrative recovery restriction

        Suspended --> Active: Authorised reactivation

### 14.4 Staff Invitation Lifecycle

| State    | Description                                                      | Acceptance Eligibility                                      |
|----------|------------------------------------------------------------------|-------------------------------------------------------------|
| Pending  | Invitation has been issued and has not reached a terminal state. | Eligible only when all acceptance conditions are satisfied. |
| Accepted | Invitation has successfully established its intended membership. | Prohibited.                                                 |
| Expired  | Invitation has exceeded its permitted validity period.           | Prohibited.                                                 |
| Revoked  | Invitation authorisation has been withdrawn.                     | Prohibited.                                                 |

Invitation lifecycle state and notification delivery status must remain distinguishable.

A pending invitation does not necessarily indicate that its associated email was successfully delivered.

### 14.5 Staff Invitation State Transitions

| Current State | Operation or Event        | Resulting State | Preconditions                                               | Business Rule References           |
|---------------|---------------------------|-----------------|-------------------------------------------------------------|------------------------------------|
| None          | Issue invitation          | Pending         | Valid recipient, role and invitation authority.             | BR-AGY-015, BR-AGY-016, BR-AGY-018 |
| Pending       | Accept invitation         | Accepted        | All acceptance conditions satisfied.                        | BR-AGY-024 through BR-AGY-027      |
| Pending       | Reach expiration boundary | Expired         | Invitation validity period has ended.                       | BR-AGY-019                         |
| Pending       | Revoke invitation         | Revoked         | Authorised revocation operation.                            | BR-AGY-022                         |
| Pending       | Replace invitation        | Revoked         | Authorised reissuance establishes a replacement invitation. | BR-AGY-023                         |

Accepted, expired and revoked invitations are terminal.

### 14.6 Staff Invitation State Diagram

    stateDiagram-v2
        [*] --> Pending: Issue invitation

        Pending --> Accepted: Accept invitation
        Pending --> Expired: Expiration boundary
        Pending --> Revoked: Revoke or replace

        Accepted --> [*]
        Expired --> [*]
        Revoked --> [*]

### 14.7 Agency Membership Lifecycle

| State   | Description                                            | Staff Access                                               |
|---------|--------------------------------------------------------|------------------------------------------------------------|
| Active  | User possesses an established agency staff membership. | Subject to account, agency, role and resource eligibility. |
| Removed | Active organisational participation has ended.         | Membership-derived access prohibited.                      |

Account suspension and agency suspension are external eligibility restrictions rather than membership lifecycle transitions.

### 14.8 Agency Membership State Transitions

| Current State | Operation or Event | Resulting State | Preconditions                                            | Business Rule References |
|---------------|--------------------|-----------------|----------------------------------------------------------|--------------------------|
| None          | Register agency    | Active          | Eligible initial administrator assignment.               | BR-AGY-003               |
| None          | Accept invitation  | Active          | Successful eligible invitation acceptance.               | BR-AGY-027, BR-AGY-028   |
| Active        | Remove membership  | Removed         | Authorised removal and applicable continuity conditions. | BR-AGY-036, BR-AGY-037   |

Re-establishment of previously removed participation must follow BR-AGY-038.

### 14.9 Agency Membership State Diagram

    stateDiagram-v2
        [*] --> Active: Establish membership

        Active --> Removed: Remove membership

        Removed --> [*]

A subsequent membership establishment represents a new participation period.

The technical representation of participation periods shall be established during domain and data design.

## 15. Organisational Authorisation Policy

### 15.1 Agency Access Eligibility

Agency staff access must require satisfaction of all applicable conditions.

The conceptual eligibility model is:

    Agency Staff Access Eligible =
        Authentication Valid
        AND Global Account Eligible
        AND Agency Active
        AND Membership Active
        AND Required Staff Permission Granted
        AND Resource Access Eligible
        AND Business Conditions Satisfied

An active membership alone does not establish unrestricted access to agency resources.

Stakeholder access must be evaluated through its applicable domain-specific relationship rather than requiring an agency staff membership.

### 15.2 Conceptual Administrative Authority

The following table establishes high-level administrative boundaries.

It does not represent the final operation-level permission matrix.

| Operation                    | Platform Administrator                 | Agency Administrator                   | Property Manager                       |
|------------------------------|----------------------------------------|----------------------------------------|----------------------------------------|
| Register agency              | Through eligible ordinary registration | Through eligible ordinary registration | Through eligible ordinary registration |
| Modify agency profile        | Not automatically permitted            | Permitted within authorised agency     | Only if explicitly granted             |
| Modify agency configuration  | Not automatically permitted            | Permitted within authorised agency     | Only if explicitly granted             |
| Create staff invitations     | Not automatically permitted            | Permitted within delegation scope      | Not granted by default                 |
| Retrieve agency memberships  | Limited administrative purpose         | Permitted within authorised agency     | Only if explicitly granted             |
| Modify staff roles           | Not automatically permitted            | Permitted within delegation scope      | Not granted by default                 |
| Remove staff memberships     | Not automatically permitted            | Permitted subject to continuity rules  | Not granted by default                 |
| Suspend agency               | Explicit platform permission required  | Prohibited                             | Prohibited                             |
| Reactivate agency            | Explicit platform permission required  | Prohibited                             | Prohibited                             |
| Access operational resources | Explicitly authorised purpose only     | Subject to resource permissions        | Subject to assigned responsibilities   |

Platform administrative authority and agency administrative authority remain independent.

### 15.3 Administrator Preservation Model

For an active agency:

    Eligible Administrator Count >= 1

An eligible administrator is a user who possesses:

- An eligible global account.
- An active membership within the agency.
- The required administrative permissions.

Ordinary administrative operations must preserve the invariant.

Mandatory platform security operations must remain enforceable and must trigger the approved organisational recovery policy where necessary.

### 15.4 Administrative Continuity Examples

| Scenario                                                                                   | Expected Outcome                                                                        |
|--------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| Agency has one eligible administrator who attempts to remove their own administrator role. | Operation rejected.                                                                     |
| Agency has two eligible administrators and one is demoted.                                 | Permitted if all other conditions are satisfied.                                        |
| Two concurrent operations attempt to remove both remaining administrators.                 | The combined outcome must not leave an active agency without an eligible administrator. |
| Final administrator is suspended through a mandatory platform security operation.          | Account suspension proceeds and the agency enters the approved recovery condition.      |
| Suspended agency has no eligible administrator and reactivation is requested.              | Reactivation rejected until administrative eligibility is restored.                     |

## 16. Invitation Eligibility Policy

### 16.1 Invitation Acceptance Decision Model

A staff invitation may establish a membership only when all applicable conditions are satisfied.

    Invitation Acceptance Eligible =
        Recipient Account Eligible
        AND Recipient Identity Verified
        AND Recipient Email Matches
        AND Invitation Pending
        AND Invitation Credential Valid
        AND Invitation Not Expired
        AND Agency Active
        AND Intended Role Eligible
        AND Invitation Authorisation Valid
        AND No Prohibited Active Membership

Failure of any applicable condition must prevent membership establishment.

### 16.2 Invitation Acceptance Decision Table

| Invitation State  | Recipient Eligible | Agency Eligible | Existing Active Membership | Outcome                                       |
|-------------------|--------------------|-----------------|----------------------------|-----------------------------------------------|
| Pending and valid | Yes                | Yes             | No                         | Accept if all other conditions are satisfied. |
| Pending and valid | No                 | Yes             | No                         | Reject.                                       |
| Pending and valid | Yes                | No              | No                         | Reject.                                       |
| Pending and valid | Yes                | Yes             | Yes                        | Reject duplicate membership establishment.    |
| Accepted          | Yes                | Yes             | No                         | Reject.                                       |
| Expired           | Yes                | Yes             | No                         | Reject.                                       |
| Revoked           | Yes                | Yes             | No                         | Reject.                                       |

### 16.3 Invitation Temporal Boundaries

The proposed invitation validity policy uses a fixed expiration timestamp.

An invitation is temporally eligible when:

    Issued At <= Evaluation Time < Expires At

At the expiration boundary, the invitation is no longer eligible.

Invitation acceptance must evaluate effective validity rather than relying exclusively on a stored pending state.

### 16.4 Invitation Delivery and Acceptance

Invitation delivery and invitation acceptance represent separate business concerns.

Successful delivery does not establish membership.

Delivery failure does not independently invalidate an otherwise eligible invitation.

Retrying delivery must not establish duplicate invitations or duplicate memberships.

Invitation credentials must remain confidential throughout delivery and acceptance operations.

## 17. Organisational Data Scope

### 17.1 Data Scope Classification

| Information Type                      | Scope                                          |
|---------------------------------------|------------------------------------------------|
| Global user identity                  | Global                                         |
| Authentication credentials            | Global user account                            |
| Platform administrative permissions   | Platform                                       |
| Agency identity and profile           | Agency                                         |
| Agency configuration                  | Agency                                         |
| Agency staff membership               | Agency                                         |
| Staff invitation                      | Agency                                         |
| Property and rental unit              | Agency                                         |
| Property ownership association        | Agency-scoped relationship to global identity  |
| Tenancy participation                 | Agency-scoped relationship to global identity  |
| Contractor association                | Agency-scoped relationship to global identity  |
| Financial operational records         | Agency                                         |
| Maintenance operational records       | Agency                                         |
| Contextual communications             | Agency and participant scope                   |
| Agency administrative audit records   | Agency with restricted administrative access   |
| Platform administrative audit records | Platform with restricted administrative access |

The technical ownership representation shall be established during domain and data design.

### 17.2 Cross-Agency Relationship Examples

| Source Resource              | Target Resource             | Relationship Eligibility                          |
|------------------------------|-----------------------------|---------------------------------------------------|
| Agency A membership          | Agency A property           | Permitted where authorised.                       |
| Agency A membership          | Agency B property           | Prohibited.                                       |
| Agency A tenancy             | Agency A rental unit        | Permitted where valid.                            |
| Agency A tenancy             | Agency B rental unit        | Prohibited.                                       |
| Agency A invitation          | Global user identity        | Permitted through valid acceptance.               |
| Agency B invitation          | Same global user identity   | Independently permitted through valid acceptance. |
| Agency A rental charge       | Agency B payment allocation | Prohibited.                                       |
| Agency A maintenance request | Agency B work order         | Prohibited.                                       |

### 17.3 Independent Organisational Participation

A user may simultaneously possess:

- An administrator membership within Agency A.
- A property manager membership within Agency B.
- A property ownership association within Agency C.
- A tenancy participation relationship within Agency D.

Each relationship must be independently evaluated.

Access granted through one relationship must not establish access through another relationship.

## 18. Shared Operational Conventions

### 18.1 Agency Registration Conventions

| Concept                  | Convention                                                     |
|--------------------------|----------------------------------------------------------------|
| Agency Identity          | Unique and stable organisational identity.                     |
| Agency Display Name      | Descriptive information rather than primary identity.          |
| Initial Administrator    | Established during successful agency registration.             |
| Registration Consistency | Agency, membership and role assignment established atomically. |
| Initial Lifecycle State  | Active under the proposed self-service registration policy.    |

### 18.2 Invitation Conventions

| Concept                | Convention                                                    |
|------------------------|---------------------------------------------------------------|
| Intended Recipient     | Normalised email address.                                     |
| Invitation Scope       | One agency and intended staff role.                           |
| Pending Uniqueness     | One eligible pending invitation per agency and recipient.     |
| Validity Period        | Finite expiration period.                                     |
| Proposed Duration      | Seven days from issuance, subject to approval.                |
| Acceptance             | Requires eligible verified recipient identity.                |
| Credential Consumption | Single-use.                                                   |
| Terminal States        | Accepted, Expired and Revoked.                                |
| Replacement            | New invitation with previous eligible credential invalidated. |

### 18.3 Membership Conventions

| Concept                      | Convention                                               |
|------------------------------|----------------------------------------------------------|
| Membership Identity          | Explicit user-to-agency relationship.                    |
| Active Membership Uniqueness | One active membership per user and agency.               |
| Staff Permissions            | Scoped to applicable membership and role assignment.     |
| Membership Removal           | Ends active participation and membership-derived access. |
| Historical Preservation      | Required participation and role history retained.        |
| Re-establishment             | New authorised participation period.                     |

## 19. Cross-Domain Business Rule Applicability

| Cross-Domain Rule | Application to Agency Management                                                 |
|-------------------|----------------------------------------------------------------------------------|
| BR-GLB-001        | Agency-owned operational records possess identifiable organisational ownership.  |
| BR-GLB-002        | Agency operational information remains isolated.                                 |
| BR-GLB-003        | Relationships between agency-scoped records preserve organisational consistency. |
| BR-GLB-004        | Global identities and agency-owned records remain distinguishable.               |
| BR-GLB-005        | Agency and membership identities remain stable.                                  |
| BR-GLB-006        | Memberships and invitations reference valid entities.                            |
| BR-GLB-007        | Agency, membership and invitation uniqueness constraints remain enforceable.     |
| BR-GLB-008        | Agency information satisfies applicable validation requirements.                 |
| BR-GLB-009        | Protected administrative operations require authorisation.                       |
| BR-GLB-010        | Resource-level access restrictions remain enforceable.                           |
| BR-GLB-011        | Administrative authority remains limited to its applicable scope.                |
| BR-GLB-012        | Effective membership and role revocation remains enforceable.                    |
| BR-GLB-013        | Invitation and administrative timestamps remain unambiguous.                     |
| BR-GLB-021        | Agency registration and invitation acceptance remain atomic.                     |
| BR-GLB-022        | Concurrent administrative operations preserve business invariants.               |
| BR-GLB-023        | Repeated operations do not establish duplicate consequences.                     |
| BR-GLB-024        | Notifications reflect actual committed operation outcomes.                       |
| BR-GLB-025        | Agency, invitation and membership lifecycle transitions remain valid.            |
| BR-GLB-026        | Required historical organisational information remains preserved.                |
| BR-GLB-027        | Historical membership and responsibility relationships remain identifiable.      |
| BR-GLB-028        | Required lifecycle metadata remains available.                                   |
| BR-GLB-031        | Permanent disposal remains subject to eligibility constraints.                   |
| BR-GLB-032        | Organisational information follows applicable retention policies.                |
| BR-GLB-033        | Administrative activities remain accountable.                                    |
| BR-GLB-034        | Administrative audit information remains protected.                              |
| BR-GLB-035        | Personal information remains appropriately minimised.                            |
| BR-GLB-039        | Authorisation exceptions require explicit eligibility.                           |

## 20. Requirement Traceability

### 20.1 Functional Requirement Coverage

| Requirement | Description                     | Associated Business Rules                                         |
|-------------|---------------------------------|-------------------------------------------------------------------|
| FR-AGY-001  | Agency Registration             | BR-AGY-001 through BR-AGY-006, BR-AGY-028, BR-AGY-034             |
| FR-AGY-002  | Agency Profile Management       | BR-AGY-009, BR-AGY-010, BR-AGY-011                                |
| FR-AGY-003  | Agency Configuration Management | BR-AGY-012, BR-AGY-013, BR-AGY-014                                |
| FR-AGY-004  | Agency Staff Invitation         | BR-AGY-015 through BR-AGY-023                                     |
| FR-AGY-005  | Agency Invitation Acceptance    | BR-AGY-019 through BR-AGY-030, BR-AGY-038                         |
| FR-AGY-006  | Agency Membership Retrieval     | BR-AGY-031                                                        |
| FR-AGY-007  | Agency Staff Role Management    | BR-AGY-018, BR-AGY-032, BR-AGY-033, BR-AGY-034, BR-AGY-035        |
| FR-AGY-008  | Agency Membership Removal       | BR-AGY-034 through BR-AGY-039, BR-AGY-043, BR-AGY-044, BR-AGY-046 |
| FR-AGY-009  | Agency Data Isolation           | BR-AGY-001, BR-AGY-007, BR-AGY-008, BR-AGY-040 through BR-AGY-043 |

### 20.2 Supporting Requirement Coverage

| Requirement Group | Business Rule Coverage                                                                        |
|-------------------|-----------------------------------------------------------------------------------------------|
| FR-IAM            | Global identity, authentication, role assignment, organisational context and resource access. |
| FR-ADM            | Agency suspension, reactivation and administrative accountability.                            |
| FR-PRP            | Property management assignment continuity.                                                    |
| NFR-SEC           | Administrative authorisation, invitation protection and organisational isolation.             |
| NFR-PRV           | Restricted staff and organisational information disclosure.                                   |
| NFR-REL           | Atomic registration, invitation acceptance and concurrent invariant preservation.             |
| DR-INT            | Agency identity, membership uniqueness and relationship integrity.                            |
| DR-ISO            | Organisational ownership and cross-agency relationship restrictions.                          |
| DR-VAL            | Agency, configuration and invitation information validity.                                    |
| DR-RET            | Historical organisational information preservation.                                           |
| DR-ARC            | Organisational disposal eligibility.                                                          |
| DR-AUD            | Agency administrative activity accountability.                                                |

### 20.3 User Story Traceability

| User Story | Associated Capability           | Associated Business Rules                                    |
|------------|---------------------------------|--------------------------------------------------------------|
| US-AGY-001 | Agency registration             | BR-AGY-001 through BR-AGY-006, BR-AGY-028, BR-AGY-034        |
| US-AGY-002 | Agency profile management       | BR-AGY-009 through BR-AGY-011                                |
| US-AGY-003 | Agency configuration management | BR-AGY-012 through BR-AGY-014                                |
| US-AGY-004 | Staff invitation                | BR-AGY-015 through BR-AGY-023                                |
| US-AGY-005 | Invitation acceptance           | BR-AGY-019 through BR-AGY-030, BR-AGY-038                    |
| US-AGY-006 | Membership retrieval            | BR-AGY-031                                                   |
| US-AGY-007 | Staff role management           | BR-AGY-032 through BR-AGY-035, BR-AGY-039, BR-AGY-045        |
| US-AGY-008 | Membership removal              | BR-AGY-034 through BR-AGY-039, BR-AGY-043 through BR-AGY-046 |
| US-AGY-009 | Agency data isolation           | BR-AGY-001, BR-AGY-007, BR-AGY-040 through BR-AGY-043        |

Cross-domain and identity management business rules additionally apply according to their defined conditions.

## 21. Domain Dependencies

### 21.1 Prerequisite Business Rules

Agency and Organisation Management depends on:

- [Cross-Domain Business Rules](cross-domain.md).
- [User and Access Management Business Rules](user-access-management.md).

Core global identity and account eligibility functionality must be available before ordinary agency registration and staff invitation acceptance can be completed.

### 21.2 Coordinated Domain Dependencies

| Domain                            | Dependency                                                                                       |
|-----------------------------------|--------------------------------------------------------------------------------------------------|
| User and Access Management        | Global user identity, authentication, email verification, role evaluation and access revocation. |
| Platform Administration           | Agency suspension, reactivation, administrative recovery and activity monitoring.                |
| Property and Portfolio Management | Property management assignments and operational responsibility continuity.                       |
| Communication and Notifications   | Staff invitation delivery and supported administrative notifications.                            |

Staff invitation email delivery must not depend on implementation of the complete Communication and Notifications epic.

### 21.3 Downstream Domain Dependencies

Agency and Organisation Management establishes the organisational foundation for:

- Property and portfolio management.
- Tenancy management.
- Financial management.
- Maintenance and contractor management.
- Communication and notifications.
- Inspection management.
- Compliance management.
- Reporting and analytics.
- Platform administration.

Every downstream agency-scoped domain must preserve the applicable organisational ownership and isolation rules.

### 21.4 Implementation Sequencing Considerations

The recommended capability sequence is:

1. Agency identity and organisational ownership.
2. Agency registration.
3. Initial administrator membership establishment.
4. Organisational context evaluation.
5. Agency profile management.
6. Agency membership retrieval.
7. Staff invitation creation and delivery.
8. Staff invitation acceptance.
9. Staff role management.
10. Minimum administrator preservation.
11. Membership removal and access revocation.
12. Optional agency configuration management.
13. Coordinated agency suspension and reactivation.
14. Administrative accountability and verification.

Organisational isolation must be introduced alongside agency-scoped functionality rather than deferred until subsequent implementation milestones.

## 22. Unresolved Business Decisions

The following decisions require review before their proposed behaviour is treated as approved.

| Identifier | Decision                                              | Related Business Rules        | Proposed Direction                                                                                                                | Status     |
|------------|-------------------------------------------------------|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|------------|
| BD-AGY-001 | Agency registration approval                          | BR-AGY-002, BR-AGY-006        | Permit self-service agency registration by eligible authenticated users.                                                          | Proposed   |
| BD-AGY-002 | Mandatory agency profile attributes                   | BR-AGY-002, BR-AGY-010        | Establish required organisational information during domain and data design.                                                      | Unresolved |
| BD-AGY-003 | External organisational identifiers                   | BR-AGY-005                    | Determine whether ABN, licence identifiers or other business identifiers are supported and how uniqueness applies.                | Unresolved |
| BD-AGY-004 | Agency display name uniqueness                        | BR-AGY-005                    | Permit identical display names across independently identified agencies.                                                          | Proposed   |
| BD-AGY-005 | Founding administrator privileges                     | BR-AGY-003                    | Treat the founding administrator as an ordinary eligible agency administrator without permanent special privileges.               | Proposed   |
| BD-AGY-006 | Supported agency configuration                        | BR-AGY-012 through BR-AGY-014 | Establish the supported configuration catalogue, defaults and permitted overrides.                                                | Unresolved |
| BD-AGY-007 | Invitation validity duration                          | BR-AGY-019                    | Use a fixed seven-day validity period.                                                                                            | Proposed   |
| BD-AGY-008 | Invitation reissuance                                 | BR-AGY-023                    | Invalidate the previous eligible invitation and establish a replacement record.                                                   | Proposed   |
| BD-AGY-009 | Invitation issuer authority changes                   | BR-AGY-024                    | Reassess invitation authorisation when the original issuer loses delegation authority.                                            | Proposed   |
| BD-AGY-010 | Outstanding invitations during agency suspension      | BR-AGY-007, BR-AGY-019        | Prevent acceptance during suspension and determine whether pending invitations are revoked or remain eligible after reactivation. | Unresolved |
| BD-AGY-011 | Staff role assignment cardinality                     | BR-AGY-032                    | Coordinate with BD-IAM-012 to determine single-role or multiple-role membership behaviour.                                        | Unresolved |
| BD-AGY-012 | Administrator self-removal                            | BR-AGY-034, BR-AGY-036        | Permit self-removal only if another eligible administrator remains and continuity requirements are satisfied.                     | Proposed   |
| BD-AGY-013 | Loss of final administrator through global suspension | BR-AGY-034                    | Suspend the affected agency and require an explicitly authorised administrative recovery operation.                               | Proposed   |
| BD-AGY-014 | Administrative recovery mechanism                     | BR-AGY-008, BR-AGY-034        | Establish a restricted and audited mechanism for restoring eligible administrative control.                                       | Unresolved |
| BD-AGY-015 | Membership re-establishment                           | BR-AGY-038                    | Require a new invitation and preserve a separate participation period.                                                            | Proposed   |
| BD-AGY-016 | Operational responsibility reassignment               | BR-AGY-039                    | Establish domain-specific reassignment, unassigned-state and emergency recovery policies.                                         | Unresolved |
| BD-AGY-017 | Background operations during agency suspension        | BR-AGY-007                    | Distinguish access restrictions from continuing contractual, financial and maintenance obligations.                               | Unresolved |
| BD-AGY-018 | Agency disposal and retention                         | BR-AGY-046                    | Exclude general self-service agency deletion and establish an approved retention and disposal policy.                             | Proposed   |

Decisions affecting mandatory MVP functionality must be resolved before the affected functionality is accepted for release.

Where a proposed business rule introduces functionality beyond the established requirements, the corresponding requirement and user story documentation must be reviewed and updated before approval.

## 23. Verification Summary

### 23.1 Agency Registration Verification

Verification shall establish that:

- Agency identities remain unique and stable.
- Eligible users may register agencies.
- Invalid registration information is rejected.
- Initial administrator membership is established correctly.
- Registration remains atomic.
- Concurrent registration preserves applicable uniqueness constraints.
- Agency registration does not grant platform-level privileges.

### 23.2 Agency Lifecycle Verification

Verification shall establish that:

- Agency lifecycle transitions remain valid.
- Suspended agencies cannot exercise ordinary protected operations.
- Existing sessions cannot bypass agency suspension.
- Unrelated agencies remain unaffected.
- Reactivation requires appropriate administrative authority.
- Reactivation does not restore revoked permissions.
- Administrative recovery preserves organisational eligibility.

### 23.3 Agency Profile and Configuration Verification

Verification shall establish that:

- Agency profile modification requires applicable authority.
- Invalid organisational information is rejected.
- Protected agency attributes cannot be modified through ordinary profile operations.
- Configuration remains independently agency-scoped.
- Unsupported configuration values are rejected.
- Mandatory platform restrictions retain precedence.
- Configuration changes do not silently modify historical records.

### 23.4 Invitation Verification

Verification shall establish that:

- Invitation creation requires applicable authority.
- Invalid recipients and roles are rejected.
- Duplicate eligible pending invitations are prevented.
- Invitation credentials remain confidential.
- Expired and revoked invitations cannot be accepted.
- Invitation recipient identity is verified.
- Invitation acceptance remains single-use.
- Concurrent acceptance preserves membership uniqueness.
- Invitation consumption and membership establishment remain atomic.

### 23.5 Membership and Role Verification

Verification shall establish that:

- Memberships reference valid agencies and global identities.
- Duplicate active memberships are prevented.
- Membership retrieval remains appropriately restricted.
- Staff roles remain independently agency-scoped.
- Unauthorised role modifications are rejected.
- Minimum administrator requirements remain enforceable.
- Concurrent operations preserve administrative continuity.
- Membership removal revokes applicable permissions.
- Re-established participation does not restore obsolete permissions.
- Operational responsibility changes preserve applicable domain invariants.

### 23.6 Organisational Isolation Verification

Verification shall establish that:

- Every agency-scoped resource has identifiable organisational ownership.
- Prohibited cross-agency relationships are rejected.
- Unauthorised agency resource retrieval is prevented.
- Unauthorised agency resource modification is prevented.
- Collections and search results preserve agency isolation.
- Reports and aggregates exclude unauthorised organisational information.
- Documents and attachments remain appropriately protected.
- Background and cached operations preserve organisational boundaries.
- Agency-specific revocation does not affect unrelated valid access.

### 23.7 Accountability Verification

Verification shall establish that:

- Designated administrative operations produce appropriate audit information.
- Membership and role changes remain historically attributable.
- Invitation credentials are excluded from audit information.
- Agency suspension preserves required operational history.
- Membership removal preserves required participation history.
- Permanent disposal respects applicable retention requirements.

Detailed test cases shall be established during subsequent testing and implementation activities.

## 24. Release Summary

### 24.1 MVP Business Rules

This specification establishes 46 business rules applicable to MVP Agency and Organisation Management functionality.

| Classification | Number of Rules |
|----------------|----------------:|
| Mandatory      |              41 |
| Conditional    |               5 |
| Total          |              46 |

Conditional rules remain mandatory whenever their defined applicability conditions are satisfied.

Agency configuration management remains a Should Have MVP requirement.

The associated conditional business rules do not independently promote optional functionality into mandatory MVP scope.

### 24.2 Post-MVP Considerations

Future organisational management extensions may include:

- Agency registration approval workflows.
- Verified business registration information.
- Real estate licence verification.
- Multiple agency branches.
- Organisational departments and teams.
- Custom agency staff roles.
- Advanced delegated administration.
- Bulk staff onboarding.
- Agency subscription and billing management.
- Controlled inter-agency resource transfer.
- Advanced organisational configuration.
- Self-service agency closure workflows.

These considerations do not establish approved Post-MVP requirements.

Any future capability must be assessed against the established project scope and introduced through the applicable requirement and business rule change management processes.

### 24.3 Release Completion Criteria

Agency and Organisation Management functionality shall be considered eligible for release when:

- Applicable mandatory requirements have been satisfied.
- Applicable business rules have been implemented and verified.
- Agency registration preserves organisational and administrative integrity.
- Staff invitations remain appropriately restricted.
- Invitation acceptance remains atomic and single-use.
- Membership and role management preserve administrative continuity.
- Effective access revocation has been verified.
- Organisational data ownership has been established.
- Multi-tenant isolation has been verified.
- Critical concurrency conditions have been verified.
- Required administrative accountability has been established.
- Unresolved decisions affecting mandatory functionality have been resolved.
- No unresolved critical organisational management or isolation defects remain.

## 25. Specification Maintenance

Agency and Organisation Management business rules shall remain consistent with:

- Established project scope.
- Applicable system requirements.
- Cross-domain business rules.
- User and Access Management business rules.
- Platform Administration business rules.
- Domain-specific organisational ownership policies.
- Domain and data models.
- Security design.
- Application architecture.
- Implementation artefacts.
- Verification evidence.

Changes affecting agency identity, membership, administrative authority or organisational isolation shall be assessed for their impact across all applicable functional domains.

Changes shall follow the business rule change management conventions established in the [Business Rules Specification](README.md).
