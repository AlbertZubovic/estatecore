# EstateCore - System Requirements

## 1. Introduction

### 1.1 Purpose

The purpose of this document is to define the functional,
non-functional, data and technical requirements of EstateCore.

This document establishes a structured and verifiable set of
system requirements derived from the approved project scope,
providing a common understanding of the expected system
behaviour, capabilities, quality attributes and constraints.

The requirements defined within this document will serve as
a foundation for subsequent business analysis, domain modelling,
database design, system architecture, implementation and
testing activities.

This document is intended to support the product owner,
developers and other relevant stakeholders in maintaining
alignment between the project's objectives, system design
and delivered functionality.

Furthermore, this document establishes a baseline against
which system completeness, correctness and compliance with
the defined requirements can be evaluated throughout the
development lifecycle.

### 1.2 Scope

This document covers the functional, non-functional, data and
technical requirements of EstateCore as established within the
approved project scope.

The requirements encompass the organisational, administrative
and property management capabilities of the platform, including
its multi-tenant operating model and associated stakeholder
interactions.

Requirements are classified according to their priority and
intended release, distinguishing between MVP and post-MVP
functionality.

Functionality explicitly excluded from the project scope is
not addressed within this document.

### 1.3 Definitions and Terminology

The following definitions and abbreviations establish a
consistent understanding of the terminology used throughout
this document.

#### 1.3.1 Domain Terminology

| Term                | Definition                                                                                                                                |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Agency              | A real estate organisation that manages residential rental portfolios through EstateCore.                                                 |
| Organisation        | An independent agency environment within the platform.                                                                                    |
| Multi-tenancy       | An architectural model in which multiple organisations share a platform while maintaining logical isolation of their data and operations. |
| Property            | A residential real estate asset managed by an agency.                                                                                     |
| Rental Unit         | An independently rentable residential space associated with a property.                                                                   |
| Property Owner      | An individual or entity holding an ownership interest in a property.                                                                      |
| Tenant              | An individual associated with a lease as a rental occupant.                                                                               |
| Lease               | An agreement governing the rental of a rental unit for a specified period and defined conditions.                                         |
| Rent Charge         | A financial obligation representing rent payable under a lease.                                                                           |
| Payment Allocation  | The association of a received payment with one or more outstanding financial obligations.                                                 |
| Maintenance Request | A reported issue requiring assessment or maintenance action.                                                                              |
| Work Order          | An authorised instruction to undertake specified maintenance work.                                                                        |
| Contractor          | An external service provider responsible for undertaking maintenance work.                                                                |
| Stakeholder         | An individual or organisation with an interest in or interaction with the platform.                                                       |

#### 1.3.2 Abbreviations and Acronyms

| Abbreviation | Meaning                              |
|--------------|--------------------------------------|
| SRS          | Software Requirements Specification  |
| MVP          | Minimum Viable Product               |
| FR           | Functional Requirement               |
| NFR          | Non-Functional Requirement           |
| DR           | Data Requirement                     |
| TR           | Technical Requirement                |
| API          | Application Programming Interface    |
| REST         | Representational State Transfer      |
| RBAC         | Role-Based Access Control            |
| UI           | User Interface                       |
| UX           | User Experience                      |
| WCAG         | Web Content Accessibility Guidelines |
| AUD          | Australian Dollar                    |

### 1.4 References

The following documents, standards, guidelines and
technical resources provide the foundation for the
requirements defined within this document.

#### 1.4.1 Internal Project Documents

| Reference ID | Document                  | Description                                                                                                            |
|--------------|---------------------------|------------------------------------------------------------------------------------------------------------------------|
| REF-001      | [Project Scope](scope.md) | Defines the project objectives, stakeholders, functional scope, exclusions, assumptions and constraints of EstateCore. |

#### 1.4.2 Standards and Guidelines

| Reference ID | Document                                                                                                                      | Description                                                                             |
|--------------|-------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| REF-002      | [OWASP Top 10](https://owasp.org/www-project-top-ten/)                                                                        | Provides guidance on common web application security risks.                             |
| REF-003      | [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)                                                      | Provides guidance on security risks associated with application programming interfaces. |
| REF-004      | [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) | Provides guidance for defining and verifying application security controls.             |
| REF-005      | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)                                                           | Provides guidance on authentication, password security and authenticator management.    |
| REF-006      | [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/)                                              | Establishes web accessibility criteria for accessible user interfaces.                  |
| REF-007      | [Australian Privacy Principles](https://www.oaic.gov.au/privacy/australian-privacy-principles)                                | Provides principles governing the handling and protection of personal information.      |
| REF-008      | [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)                                                           | Defines HTTP methods, status codes and communication semantics.                         |
| REF-009      | [RFC 8259 - JSON](https://www.rfc-editor.org/rfc/rfc8259)                                                                     | Defines the JSON data interchange format.                                               |
| REF-010      | [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)                                                            | Defines a standard for describing HTTP application programming interfaces.              |

#### 1.4.3 Technical Documentation

| Reference ID | Document                                                                      | Description                                                                                                  |
|--------------|-------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| REF-011      | [Python Documentation](https://docs.python.org/3/)                            | Provides technical guidance for backend programming language requirements.                                   |
| REF-012      | [Django Documentation](https://docs.djangoproject.com/)                       | Provides technical guidance for backend application development, authentication and data persistence.        |
| REF-013      | [Django REST Framework Documentation](https://www.django-rest-framework.org/) | Provides technical guidance for REST API development and associated interface capabilities.                  |
| REF-014      | [PostgreSQL Documentation](https://www.postgresql.org/docs/)                  | Provides technical guidance for relational data storage, integrity constraints and transactional operations. |
| REF-015      | [React Documentation](https://react.dev/)                                     | Provides technical guidance for component-based frontend application development.                            |
| REF-016      | [TypeScript Documentation](https://www.typescriptlang.org/docs/)              | Provides technical guidance for typed frontend application development.                                      |
| REF-017      | [Docker Documentation](https://docs.docker.com/)                              | Provides technical guidance for application containerisation and runtime environments.                       |
| REF-018      | [GitHub Actions Documentation](https://docs.github.com/en/actions)            | Provides technical guidance for continuous integration and deployment automation.                            |
| REF-019      | [Stripe Documentation](https://docs.stripe.com/)                              | Provides technical guidance for electronic payment processing and payment service integration.               |

## 2. Requirement Conventions

### 2.1 Requirement Identifiers

Each requirement defined within this document shall be assigned
a unique identifier to support requirement identification,
traceability, implementation, verification and change management.

Requirement identifiers follow the convention:

`<TYPE>-<CATEGORY>-<NUMBER>`

Where:

- **TYPE:** Identifies the classification of the requirement.
- **CATEGORY:** Identifies the functional domain or requirement category.
- **NUMBER:** A three-digit sequential number beginning at 001
within each requirement type and category.

#### 2.1.1 Requirement Types

| Prefix | Requirement Type           |
|--------|----------------------------|
| FR     | Functional Requirement     |
| NFR    | Non-Functional Requirement |
| DR     | Data Requirement           |
| TR     | Technical Requirement      |

#### 2.1.2 Identifier Examples

| Identifier  | Description                                    |
|-------------|------------------------------------------------|
| FR-AGY-001  | Agency and organisation management requirement |
| FR-TEN-001  | Tenancy management requirement                 |
| NFR-SEC-001 | Security requirement                           |
| NFR-PER-001 | Performance requirement                        |
| DR-INT-001  | Data integrity requirement                     |
| TR-APP-001  | Application technical requirement              |

#### 2.1.3 Identifier Management

The following conventions apply to requirement identifiers:

- Each requirement must have a unique identifier.
- Identifiers must remain consistent throughout the project lifecycle.
- Identifiers must not be reused following requirement removal.
- Sequential numbering is maintained independently within each
  requirement type and category.
- Changes to requirement descriptions must not alter their identifiers
  unless the requirement is replaced by a fundamentally different
  requirement.
- Requirement identifiers must be used when referencing requirements
  in related documentation, implementation tasks and test cases.

### 2.2 Requirement Priorities

Each requirement shall be assigned a priority to establish
its relative importance within the intended release of
EstateCore.

Requirements are prioritised using the MoSCoW prioritisation
method to support release planning, development scheduling,
resource allocation and scope management.

#### 2.2.1 Priority Classifications

| Priority    | Description                                                                                                             |
|-------------|-------------------------------------------------------------------------------------------------------------------------|
| Must Have   | An essential requirement that must be satisfied for the intended release to be considered complete and acceptable.      |
| Should Have | An important requirement that provides significant value but is not essential to the intended release.                  |
| Could Have  | A desirable requirement that may be implemented if sufficient time and resources are available.                         |
| Won't Have  | A requirement that has been explicitly excluded from the intended release but may be reconsidered for a future release. |

#### 2.2.2 Prioritisation Criteria

Requirement priorities are determined based on the following
considerations:

- Alignment with project objectives and approved scope.
- Business and stakeholder value.
- Importance to core system functionality.
- Security, privacy and data integrity considerations.
- Dependencies between requirements.
- Operational risks associated with omission.
- Implementation effort and available resources.

#### 2.2.3 Priority Management

The following conventions apply to requirement prioritisation:

- Each requirement must be assigned a priority.
- Priorities are assessed relative to the intended release.
- Requirement priorities may be revised as the project evolves.
- Changes to priorities must remain consistent with the
  approved project scope.
- All Must Have requirements must be satisfied before the
  intended release is considered complete.

### 2.3 Requirement Release Classification

Each requirement shall be assigned a release classification
to identify the intended stage of delivery within the
EstateCore development lifecycle.

Release classifications support incremental development,
release planning and scope management while maintaining
alignment with the approved project scope.

#### 2.3.1 Release Classifications

| Classification | Description                                                                                                                                                   |
|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MVP            | Requirements intended for delivery within the initial Minimum Viable Product, establishing the core functionality and operational capabilities of EstateCore. |
| Post-MVP       | Requirements intended for delivery in subsequent releases, extending or enhancing the functionality and capabilities established within the MVP.              |

#### 2.3.2 Release Classification Criteria

Release classifications are determined based on the following
considerations:

- Alignment with the approved project scope.
- Contribution to core system functionality.
- Business and stakeholder value.
- Dependencies between requirements.
- Technical complexity and implementation effort.
- Available development time and resources.

#### 2.3.3 Release Classification Management

The following conventions apply to release classifications:

- Each requirement must be assigned a release classification.
- Release classifications must align with the approved project scope.
- Requirement priorities are assessed relative to their assigned release.
- Release classifications may be revised as the project evolves,
  subject to appropriate scope review.
- All Must Have requirements classified as MVP must be satisfied
  before the MVP is considered complete.
- Post-MVP requirements shall not prevent the completion of the MVP.

### 2.4 Requirement Format

All requirements defined within this document shall follow
a consistent format to ensure clarity, consistency,
traceability and verifiability.

Each requirement shall contain the following attributes.

#### 2.4.1 Requirement Attributes

| Attribute             | Description                                                                                                            |
|-----------------------|------------------------------------------------------------------------------------------------------------------------|
| Identifier            | A unique identifier assigned in accordance with the requirement identifier conventions defined in Section 2.1.         |
| Title                 | A concise and descriptive name representing the requirement.                                                           |
| Description           | A clear and unambiguous statement defining the expected system behaviour, capability, quality attribute or constraint. |
| Priority              | The importance of the requirement within its intended release, as defined in Section 2.2.                              |
| Release               | The intended release classification of the requirement, as defined in Section 2.3.                                     |
| Source                | A reference to the originating document, stakeholder need or external standard from which the requirement is derived.  |
| Verification Criteria | Specific and testable conditions that must be satisfied to demonstrate that the requirement has been fulfilled.        |

#### 2.4.2 Requirement Template

Each requirement shall be documented using the following
template to ensure consistent representation of its
attributes and verification criteria.

```markdown
#### [Requirement Identifier] - [Requirement Title]

The system shall ...

- **Priority:** [Priority Classification]
- **Release:** [Release Classification]
- **Source:** [Source Reference]
- **Verification Criteria:**
  - [Verification Criterion 1]
  - [Verification Criterion 2]
  - [Verification Criterion N]
```

The requirement description shall define the expected system
behaviour, capability, quality attribute or constraint.

Verification criteria shall identify the specific and
testable conditions necessary to demonstrate that the
requirement has been satisfied.

#### 2.4.3 Requirement Quality Criteria

All requirements shall satisfy the following quality criteria:

- **Necessary:** The requirement contributes to an identified
  business objective, stakeholder need or system constraint.
- **Unambiguous:** The requirement has a single, clearly
  interpretable meaning.
- **Atomic:** The requirement represents a single capability,
  behaviour, quality attribute or constraint.
- **Consistent:** The requirement does not conflict with other
  requirements or the approved project scope.
- **Feasible:** The requirement can reasonably be satisfied
  within the project's technical and operational constraints.
- **Verifiable:** The requirement can be objectively evaluated
  through testing, inspection, demonstration or analysis.
- **Traceable:** The requirement can be traced to its originating
  source and subsequent implementation and verification activities.
- **Implementation-independent:** The requirement describes
  what must be achieved without unnecessarily prescribing
  implementation details, except where explicit technical
  constraints apply.

## 3. Functional Requirements

This section defines the functional requirements of EstateCore,
specifying the system capabilities and behaviours necessary
to satisfy the identified business objectives and stakeholder
needs.

Requirements are grouped by functional domain in accordance
with the approved project scope and documented using the
requirement conventions established in Section 2.

### 3.1 Agency and Organisation Management

#### FR-AGY-001 - Agency Registration

The system shall allow registered users to establish a new
real estate agency within EstateCore.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Valid registration creates an agency.
  - Invalid registration is rejected.
  - The registering user becomes an agency administrator.

#### FR-AGY-002 - Agency Profile Management

The system shall allow authorised agency administrators
to view and update their agency's profile information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Valid profile changes are persisted.
  - Invalid profile changes are rejected.
  - Unauthorised users cannot modify agency profiles.
  - Existing agency profile information can be retrieved.

#### FR-AGY-003 - Agency Configuration Management

The system shall allow authorised agency administrators
to manage their agency's operational settings.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.1
- **Verification Criteria:**
  - Valid configuration changes are persisted.
  - Invalid configuration changes are rejected.
  - Configuration changes only affect the associated agency.

#### FR-AGY-004 - Agency Staff Invitation

The system shall allow authorised agency administrators
to invite individuals to join their agency.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Valid invitations are created and issued.
  - Duplicate pending invitations are prevented.
  - Unauthorised users cannot issue invitations.

#### FR-AGY-005 - Agency Invitation Acceptance

The system shall allow invited individuals to accept
valid invitations and establish agency memberships.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Accepting a valid invitation creates an agency membership.
  - Expired, revoked or previously accepted invitations are rejected.
  - Invitations cannot be accepted by unintended recipients.

#### FR-AGY-006 - Agency Membership Retrieval

The system shall allow authorised agency administrators
to view their agency's memberships and associated roles.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Existing agency memberships can be retrieved.
  - Membership information includes associated roles and statuses.
  - Memberships belonging to unauthorised agencies are not disclosed.

#### FR-AGY-007 - Agency Staff Role Management

The system shall allow authorised agency administrators
to assign and modify organisational roles for agency staff.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Valid role assignments are persisted.
  - Role changes update the affected member's permissions.
  - Unauthorised role assignments are rejected.
  - An agency cannot be left without an administrator.

#### FR-AGY-008 - Agency Membership Removal

The system shall allow authorised agency administrators
to remove agency memberships and revoke associated access.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Authorised membership removal is successful.
  - Removed members lose access granted by that membership.
  - Removal does not affect memberships in other agencies.
  - Removal of the final agency administrator is prevented.

#### FR-AGY-009 - Agency Data Isolation

The system shall maintain logical isolation between
independent agency environments and prevent unauthorised
cross-agency access.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Agency-specific operations are restricted to authorised
    organisational environments.
  - Unauthorised cross-agency data retrieval is prevented.
  - Unauthorised cross-agency data modification is prevented.
  
### 3.2 User and Access Management

#### FR-IAM-001 - User Registration

The system shall allow individuals to register a user
account within EstateCore.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Valid registration creates a user account.
  - Invalid registration is rejected.
  - Duplicate accounts using the same email address are prevented.

#### FR-IAM-002 - User Authentication

The system shall allow registered users to authenticate
using valid account credentials.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Valid credentials establish an authenticated session.
  - Invalid credentials are rejected.
  - Disabled accounts cannot authenticate.

#### FR-IAM-003 - User Logout

The system shall allow authenticated users to terminate
their current authenticated session.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Authenticated users can successfully log out.
  - Terminated sessions cannot be reused to access
    protected resources.

#### FR-IAM-004 - User Profile Management

The system shall allow authenticated users to view and
update their personal profile information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Existing profile information can be retrieved.
  - Valid profile changes are persisted.
  - Invalid profile changes are rejected.
  - Users cannot modify another user's profile without
    appropriate administrative permissions.

#### FR-IAM-005 - Password Management

The system shall allow authenticated users to change
their account passwords.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Password changes require verification of the current
    password.
  - New passwords must satisfy defined password requirements.
  - Previous passwords cannot be used to authenticate
    following a successful password change.

#### FR-IAM-006 - Account Recovery

The system shall allow registered users to recover access
to their accounts through a secure password reset process.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Registered users can initiate password recovery.
  - Password resets require verification of account ownership.
  - Expired or previously used recovery requests are rejected.
  - Successful password resets allow authentication using
    the new password.

#### FR-IAM-007 - Role-Based Access Control

The system shall restrict access to functionality according
to the roles and permissions assigned to each user within
the applicable access context.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Users can perform operations permitted by their roles.
  - Operations outside assigned permissions are rejected.
  - Changes to assigned roles are reflected in subsequent
    authorisation decisions.

#### FR-IAM-008 - Stakeholder Association Management

The system shall allow authorised users to establish,
view, modify and remove associations between stakeholders
and relevant organisational or property resources.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Valid stakeholder associations can be established.
  - Existing stakeholder associations can be retrieved.
  - Authorised association changes and removals are persisted.
  - Invalid or unauthorised associations are rejected.

#### FR-IAM-009 - Resource-Level Access Control

The system shall restrict access to individual resources
according to user permissions, agency memberships and
relevant stakeholder associations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Users can access resources within their authorised scope.
  - Users cannot access resources outside their authorised scope.
  - Removed associations no longer grant access to resources.
  - Resource access restrictions apply to both retrieval
    and modification operations.

### 3.3 Property and Portfolio Management

#### FR-PRP-001 - Property Registration

The system shall allow authorised agency staff to register
residential properties within their agency's portfolio.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Valid property registration creates a property record.
  - Invalid property registration is rejected.
  - Registered properties are associated with the relevant agency.
  - Unauthorised users cannot register properties.

#### FR-PRP-002 - Property Information Management

The system shall allow authorised agency staff to view and
update property information within their authorised portfolio.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Existing property information can be retrieved.
  - Valid property information changes are persisted.
  - Invalid property information changes are rejected.
  - Unauthorised property modifications are prevented.

#### FR-PRP-003 - Property Archival

The system shall allow authorised agency staff to archive
properties that are no longer under active agency management.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.3
- **Verification Criteria:**
  - Eligible properties can be archived.
  - Properties with active tenancies cannot be archived.
  - Archived properties are excluded from active portfolios.
  - Historical property records remain accessible to
    authorised users.

#### FR-PRP-004 - Rental Unit Management

The system shall allow authorised agency staff to create,
view and update individual rental units associated with
residential properties.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Valid rental units can be created.
  - Each rental unit is associated with a property.
  - A property can contain multiple rental units.
  - Authorised rental unit information changes are persisted.

#### FR-PRP-005 - Property Portfolio Management

The system shall allow authorised agency staff to view,
search and filter properties within their authorised
property portfolio.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Authorised properties are displayed within the portfolio.
  - Properties can be searched using relevant property information.
  - Properties can be filtered using supported criteria.
  - Unauthorised properties are excluded from portfolio results.

#### FR-PRP-006 - Property Ownership Management

The system shall allow authorised agency staff to establish
and manage ownership associations between property owners
and residential properties.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Valid property ownership associations can be established.
  - A property can be associated with multiple owners.
  - An owner can be associated with multiple properties.
  - Historical ownership associations are retained.

#### FR-PRP-007 - Property Manager Assignment

The system shall allow authorised agency administrators
to assign and reassign property managers to properties
within their agency's portfolio.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Eligible property managers can be assigned to properties.
  - Existing property manager assignments can be modified.
  - Property managers belonging to unauthorised agencies
    cannot be assigned.
  - Assignment changes are reflected in applicable
    resource-level access permissions.

#### FR-PRP-008 - Property Documentation Management

The system shall allow authorised users to upload, retrieve
and manage documents associated with residential properties.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.3
- **Verification Criteria:**
  - Supported documents can be uploaded.
  - Uploaded documents are associated with the relevant property.
  - Authorised users can retrieve and remove documents.
  - Unsupported or invalid document uploads are rejected.

#### FR-PRP-009 - Property Condition Tracking

The system shall allow authorised agency staff to record
and review the condition of managed properties and their
associated rental units.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.3
- **Verification Criteria:**
  - Property and rental unit condition information can be recorded.
  - Existing condition information can be retrieved.
  - Authorised condition updates are persisted.
  - Historical condition records are retained.

#### FR-PRP-010 - Property Occupancy Tracking

The system shall allow authorised users to determine the
current occupancy status of managed rental units and
their associated properties.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Rental unit occupancy status can be retrieved.
  - Occupancy status reflects applicable tenancy records.
  - Occupancy changes are reflected following relevant
    tenancy lifecycle events.
  - Property-level occupancy reflects the occupancy of
    its associated rental units.

### 3.4 Tenancy Management

#### FR-TEN-001 - Tenancy Creation

The system shall allow authorised agency staff to establish
tenancies for rental units within their authorised property
portfolio.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Valid tenancy creation establishes a tenancy record.
  - Each tenancy is associated with a rental unit.
  - Invalid tenancy creation is rejected.
  - Conflicting tenancy periods for the same rental unit
    are prevented.

#### FR-TEN-002 - Tenancy Information Management

The system shall allow authorised users to view tenancy
information and authorised agency staff to update permitted
tenancy information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Existing tenancy information can be retrieved.
  - Valid tenancy information changes are persisted.
  - Invalid or unauthorised modifications are rejected.
  - Changes comply with applicable tenancy lifecycle rules.

#### FR-TEN-003 - Tenant Association Management

The system shall allow authorised agency staff to manage
associations between tenants and rental agreements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Valid tenant associations can be established.
  - Multiple tenants can be associated with a single tenancy.
  - Duplicate tenant associations are prevented.
  - Historical tenant associations are retained.

#### FR-TEN-004 - Rental Agreement Management

The system shall allow authorised agency staff to establish
and manage the terms and conditions of rental agreements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Rental agreement terms can be recorded and retrieved.
  - Rental agreements define applicable tenancy periods,
    rental amounts and payment frequencies.
  - Invalid or inconsistent agreement terms are rejected.
  - Historical agreement terms are retained when amended.

#### FR-TEN-005 - Tenancy Commencement

The system shall support the commencement of tenancies
in accordance with their established rental agreements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Eligible tenancies can commence.
  - Tenancies that do not satisfy commencement
    requirements cannot commence.
  - Commencement is reflected in tenancy status.
  - Commencement is reflected in rental unit occupancy.

#### FR-TEN-006 - Tenancy Renewal

The system shall allow authorised agency staff to renew
eligible tenancies under updated or extended rental
agreement terms.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Eligible tenancies can be renewed.
  - Updated rental agreement terms can be established.
  - Renewals cannot introduce conflicting tenancy periods.
  - Previous rental agreement records remain accessible.

#### FR-TEN-007 - Tenancy Termination

The system shall allow authorised agency staff to terminate
tenancies in accordance with applicable tenancy lifecycle
rules.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Eligible tenancies can be terminated.
  - Termination dates and reasons can be recorded.
  - Termination is reflected in tenancy and occupancy status
    when it takes effect.
  - Historical tenancy and financial records are retained.

#### FR-TEN-008 - Tenancy Status Tracking

The system shall maintain and provide access to the
current lifecycle status of each tenancy.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Current tenancy statuses can be retrieved.
  - Statuses reflect applicable tenancy lifecycle events.
  - Invalid lifecycle transitions are prevented.
  - Historical status changes are retained.

#### FR-TEN-009 - Rental Obligation Management

The system shall allow authorised agency staff to establish
and manage rental obligations associated with tenancy
agreements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Rental obligations can be established from agreement terms.
  - Changes to rental obligations have defined effective dates.
  - Invalid rental obligation changes are rejected.
  - Historical rental obligations remain accessible.

#### FR-TEN-010 - Tenancy Documentation Management

The system shall allow authorised users to upload, retrieve
and manage documents associated with tenancies and rental
agreements.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.4
- **Verification Criteria:**
  - Supported tenancy documents can be uploaded.
  - Documents are associated with the relevant tenancy.
  - Authorised users can retrieve tenancy documents.
  - Unauthorised document access is prevented.

#### FR-TEN-011 - Tenancy History

The system shall allow authorised users to retrieve
historical tenancy records associated with rental units
within their authorised scope.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.4
- **Verification Criteria:**
  - Historical tenancies can be retrieved.
  - Historical tenancies remain associated with their
    respective rental units.
  - Historical tenancy information remains accessible
    following renewal or termination.
  - Unauthorised historical records are not disclosed.

### 3.5 Financial Management

#### FR-FIN-001 - Rental Charge Generation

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

#### FR-FIN-002 - Rental Charge Retrieval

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

#### FR-FIN-003 - Rental Payment Recording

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

#### FR-FIN-004 - Rental Payment Allocation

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

#### FR-FIN-005 - Outstanding Rental Balance Tracking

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

#### FR-FIN-006 - Rental Payment Status Tracking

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

#### FR-FIN-007 - Financial Transaction Adjustments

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

#### FR-FIN-008 - Rental Transaction History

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

#### FR-FIN-009 - Property Income Management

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

#### FR-FIN-010 - Property Expense Management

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

#### FR-FIN-011 - Contractor Invoice Management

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

#### FR-FIN-012 - Financial Summary Retrieval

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
  
### 3.6 Maintenance and Contractor Management

#### FR-MNT-001 - Maintenance Request Submission

The system shall allow authorised users to submit
maintenance requests for properties and rental units
within their authorised scope.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Valid maintenance requests can be submitted.
  - Requests are associated with the relevant property
    or rental unit.
  - Requests include a description of the reported issue.
  - Invalid or unauthorised submissions are rejected.

#### FR-MNT-002 - Maintenance Request Management

The system shall allow authorised users to retrieve
maintenance requests and authorised agency staff to
update permitted request information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Existing maintenance requests can be retrieved.
  - Valid request information changes are persisted.
  - Requests can be filtered by supported criteria.
  - Unauthorised access and modifications are prevented.

#### FR-MNT-003 - Maintenance Assessment and Prioritisation

The system shall allow authorised agency staff to assess
maintenance requests and determine their priority and
required maintenance action.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Maintenance assessment outcomes can be recorded.
  - Maintenance requests can be assigned priority levels.
  - Requests can be approved or rejected for further action.
  - Assessment decisions and associated reasons are retained.

#### FR-MNT-004 - Contractor Management

The system shall allow authorised agency staff to
establish and manage associations with contractors
available to undertake maintenance work.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.6
- **Verification Criteria:**
  - Valid contractor associations can be established.
  - Contractor information can be retrieved and updated.
  - Inactive contractor associations cannot be used
    for new maintenance assignments.
  - Historical contractor associations are retained.

#### FR-MNT-005 - Work Order Management

The system shall allow authorised agency staff to create
and manage work orders associated with approved
maintenance requests.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Valid work orders can be created.
  - Work orders are associated with maintenance requests.
  - Work orders define the required maintenance work.
  - Work orders cannot be created for rejected requests.

#### FR-MNT-006 - Contractor Assignment

The system shall allow authorised agency staff to assign
eligible contractors to maintenance work orders.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Eligible contractors can be assigned to work orders.
  - Existing contractor assignments can be modified.
  - Assigned contractors can access relevant work information.
  - Unauthorised contractor assignments are rejected.

#### FR-MNT-007 - Maintenance Scheduling

The system shall allow authorised agency staff and
assigned contractors to coordinate scheduled
maintenance activities.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.6
- **Verification Criteria:**
  - Scheduled maintenance dates can be recorded.
  - Existing maintenance schedules can be updated.
  - Assigned contractors can retrieve relevant schedules.
  - Invalid scheduling information is rejected.

#### FR-MNT-008 - Maintenance Progress and Completion Tracking

The system shall allow authorised agency staff and
assigned contractors to record and track the progress
and completion of maintenance work.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Maintenance progress updates can be recorded.
  - Current maintenance and work order statuses
    can be retrieved.
  - Invalid lifecycle transitions are prevented.
  - Authorised agency staff can confirm work completion.
  - Completion dates and outcomes are retained.

#### FR-MNT-009 - Maintenance History

The system shall allow authorised users to retrieve
historical maintenance requests, work orders and
associated maintenance activities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.6
- **Verification Criteria:**
  - Historical maintenance records can be retrieved.
  - Records remain associated with their relevant properties
    or rental units.
  - Completed and cancelled maintenance records are retained.
  - Unauthorised maintenance records are not disclosed.
  
### 3.7 Communication and Notifications

#### FR-COM-001 - Internal Agency Communication

The system shall allow authorised agency staff to
communicate with other staff members within their
agency regarding operational activities.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.7 and 8.2
- **Verification Criteria:**
  - Agency staff can submit and retrieve internal messages.
  - Messages can be associated with relevant operational
    records.
  - Internal communications are restricted to authorised
    agency staff.

#### FR-COM-002 - Stakeholder Communication

The system shall allow authorised users to exchange
messages with relevant stakeholders within their
authorised organisational and property associations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.7 and 8.2
- **Verification Criteria:**
  - Messages can be exchanged between authorised stakeholders.
  - Messages identify their sender and intended recipients.
  - Unauthorised stakeholder communication is prevented.

#### FR-COM-003 - Contextual Communication

The system shall allow authorised users to associate
communications with relevant properties, tenancies,
maintenance requests and work orders.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.7 and 8.2
- **Verification Criteria:**
  - Communications can be associated with supported records.
  - Associated communications can be retrieved from
    their relevant records.
  - Communication access respects applicable resource-level
    permissions.

#### FR-COM-004 - Operational Notifications

The system shall notify relevant users of significant
operational events within their authorised scope.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.7
- **Verification Criteria:**
  - Supported operational events generate notifications.
  - Notifications are delivered to relevant authorised users.
  - Users can retrieve their notifications.
  - Users can distinguish read and unread notifications.

#### FR-COM-005 - Deadline Reminders

The system shall notify relevant users of upcoming
operational deadlines and outstanding obligations.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.7
- **Verification Criteria:**
  - Reminders are generated for supported deadlines.
  - Reminders are delivered to relevant authorised users.
  - Reminders reflect changes to applicable deadlines.
  - Completed or cancelled obligations do not generate
    further reminders.

#### FR-COM-006 - Communication History

The system shall maintain and provide access to
historical communications within each user's
authorised scope.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.7
- **Verification Criteria:**
  - Historical communications can be retrieved.
  - Communication records retain sender information
    and timestamps.
  - Communications remain associated with their
    relevant operational records.
  - Unauthorised communication history is not disclosed.
  
### 3.8 Inspection Management

#### FR-INS-001 - Inspection Scheduling

The system shall allow authorised agency staff to
schedule property and rental unit inspections.

- **Priority:** Must Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.8
- **Verification Criteria:**
  - Inspections can be scheduled for properties and rental units.
  - Scheduled inspections identify the inspection type,
    date and responsible staff member.
  - Existing inspections can be rescheduled or cancelled.
  - Invalid or unauthorised scheduling is rejected.

#### FR-INS-002 - Inspection Record Management

The system shall allow authorised agency staff to
create, retrieve and manage property inspection records.

- **Priority:** Must Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.8
- **Verification Criteria:**
  - Valid inspection records can be established.
  - Inspection records are associated with the relevant
    property or rental unit.
  - Inspection completion dates and outcomes are recorded.
  - Historical inspection records remain accessible.

#### FR-INS-003 - Inspection Condition Documentation

The system shall allow authorised agency staff to
document property and rental unit conditions observed
during inspections.

- **Priority:** Must Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.8
- **Verification Criteria:**
  - Condition observations can be recorded during inspections.
  - Supporting photographs and documents can be associated
    with inspection records.
  - Historical condition observations remain accessible.
  - Unauthorised condition documentation is prevented.

#### FR-INS-004 - Inspection Findings Management

The system shall allow authorised agency staff to
record and manage findings identified during property
inspections.

- **Priority:** Must Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.8
- **Verification Criteria:**
  - Inspection findings can be recorded and retrieved.
  - Findings are associated with their originating inspection.
  - Findings can be categorised and prioritised.
  - Findings requiring maintenance can be associated with
    maintenance requests.

#### FR-INS-005 - Inspection Action Tracking

The system shall allow authorised agency staff to
establish and track actions arising from inspection
findings.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.8
- **Verification Criteria:**
  - Follow-up actions can be associated with inspection findings.
  - Actions can be assigned responsible individuals and due dates.
  - Outstanding and completed actions can be distinguished.
  - Action completion dates and outcomes are retained.
  
### 3.9 Compliance Management

#### FR-CMP-001 - Compliance Documentation Management

The system shall allow authorised agency staff to
upload, retrieve and manage compliance documentation
associated with managed properties and tenancies.

- **Priority:** Must Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.9
- **Verification Criteria:**
  - Supported compliance documents can be uploaded.
  - Documents are associated with relevant operational records.
  - Document issue and expiry dates can be recorded where applicable.
  - Unauthorised document access and modifications are prevented.

#### FR-CMP-002 - Regulatory Obligation Tracking

The system shall allow authorised agency staff to
record and track regulatory obligations applicable
to managed properties and tenancies.

- **Priority:** Must Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.9
- **Verification Criteria:**
  - Regulatory obligations can be recorded and retrieved.
  - Obligations are associated with relevant properties
    or tenancies.
  - Outstanding, completed and overdue obligations
    can be distinguished.
  - Supporting compliance evidence can be associated
    with recorded obligations.

#### FR-CMP-003 - Compliance Deadlines and Reminders

The system shall allow authorised agency staff to
manage compliance deadlines and receive reminders
for upcoming regulatory obligations.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.9
- **Verification Criteria:**
  - Compliance deadlines can be recorded and updated.
  - Reminders are generated for supported upcoming deadlines.
  - Overdue compliance obligations can be identified.
  - Completed or cancelled obligations do not generate
    further reminders.

#### FR-CMP-004 - Compliance History

The system shall maintain and provide access to
historical compliance records and associated
supporting documentation.

- **Priority:** Must Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.9
- **Verification Criteria:**
  - Historical compliance records can be retrieved.
  - Previous obligation statuses and completion dates
    are retained.
  - Historical supporting documentation remains accessible
    subject to applicable data retention requirements.
  - Unauthorised compliance records are not disclosed.
  
### 3.10 Reporting and Analytics

#### FR-RPT-001 - Financial Reporting

The system shall allow authorised users to generate
financial reports for properties and agencies within
their authorised scope.

- **Priority:** Must Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.10
- **Verification Criteria:**
  - Financial reports can be generated for selected date ranges.
  - Reports include applicable income, expenses and
    outstanding rental balances.
  - Reported financial values reconcile with underlying
    financial records.
  - Unauthorised financial information is not disclosed.

#### FR-RPT-002 - Portfolio Performance Reporting

The system shall allow authorised users to generate
performance reports for managed property portfolios.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.10
- **Verification Criteria:**
  - Portfolio performance reports can be generated.
  - Reports include supported property performance indicators.
  - Reports can be filtered by supported criteria.
  - Reported information reflects underlying property records.

#### FR-RPT-003 - Occupancy Reporting

The system shall allow authorised users to retrieve
occupancy reports for properties and rental units
within their authorised portfolio.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.10
- **Verification Criteria:**
  - Reports identify occupied and vacant rental units.
  - Occupancy rates can be calculated for authorised portfolios.
  - Reported occupancy reflects applicable tenancy records.
  - Unauthorised property information is not disclosed.

#### FR-RPT-004 - Maintenance Reporting

The system shall allow authorised users to retrieve
reports summarising maintenance activities within
their authorised scope.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.10
- **Verification Criteria:**
  - Reports summarise maintenance requests and work orders.
  - Outstanding and completed maintenance activities
    can be distinguished.
  - Maintenance activities can be grouped by status
    and priority.
  - Reported values reflect underlying maintenance records.

#### FR-RPT-005 - Agency Operational Reporting

The system shall allow authorised agency administrators
to generate reports summarising operational activities
within their agency.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.10
- **Verification Criteria:**
  - Agency-level operational reports can be generated.
  - Reports include supported operational performance indicators.
  - Reports can be generated for selected reporting periods.
  - Reports exclude unauthorised organisational information.

#### FR-RPT-006 - Operational Dashboards

The system shall provide authorised users with
operational dashboards summarising relevant information
within their assigned roles and access permissions.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.10
- **Verification Criteria:**
  - Users can retrieve relevant operational summaries.
  - Dashboards display applicable property, tenancy,
    financial and maintenance indicators.
  - Dashboard values reflect underlying system records.
  - Dashboard information respects applicable access permissions.

### 3.11 Platform Administration

#### FR-ADM-001 - Agency Account Administration

The system shall allow authorised platform administrators
to oversee and administer agency accounts across
EstateCore's organisational environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.11 and 8.2
- **Verification Criteria:**
  - Registered agency accounts can be retrieved.
  - Agency account statuses can be reviewed.
  - Agency accounts can be suspended and reactivated.
  - Agency suspension prevents access to the affected
    organisational environment.
  - Historical agency records are retained.

#### FR-ADM-002 - User Account Administration

The system shall allow authorised platform administrators
to oversee and administer registered user accounts.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.11 and 8.2
- **Verification Criteria:**
  - Registered user accounts can be retrieved.
  - User account statuses can be reviewed.
  - User accounts can be suspended and reactivated.
  - Suspended accounts cannot access the platform.
  - Historical user records and associations are retained.

#### FR-ADM-003 - Platform-Level Access Management

The system shall allow appropriately authorised platform
administrators to manage platform-level roles and
access permissions.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.11 and 8.2
- **Verification Criteria:**
  - Platform-level administrative permissions can be
    granted and revoked by authorised administrators.
  - Platform-level permissions are managed independently
    of agency-level permissions.
  - Agency administrators cannot grant platform-level
    administrative permissions.
  - Unauthorised privilege escalation is prevented.
  - Administrative permission changes are recorded.

#### FR-ADM-004 - Platform Configuration Management

The system shall allow authorised platform administrators
to retrieve and manage supported platform-wide
configuration settings.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.11
- **Verification Criteria:**
  - Supported platform configuration settings can be retrieved.
  - Valid configuration changes are persisted.
  - Invalid configuration changes are rejected.
  - Unauthorised configuration modifications are prevented.
  - Configuration changes are recorded.

#### FR-ADM-005 - Platform Activity Monitoring

The system shall allow authorised platform administrators
to monitor significant administrative and security-related
activities across EstateCore.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.11 and 8.2
- **Verification Criteria:**
  - Significant administrative activities are recorded.
  - Activity records identify the responsible user,
    action, affected resource and timestamp.
  - Authorised platform administrators can retrieve
    recorded activities.
  - Activity records can be filtered by supported criteria.
  - Unauthorised access and modification of activity
    records are prevented.

#### FR-ADM-006 - Administrative Issue Management

The system shall allow authorised platform administrators
to record, manage and resolve platform-level
administrative issues.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.11
- **Verification Criteria:**
  - Administrative issues can be recorded and retrieved.
  - Issues can be categorised and prioritised.
  - Issues can be assigned to responsible administrators.
  - Issue resolution statuses and outcomes can be recorded.
  - Historical administrative issue records are retained.

## 4. Non-Functional Requirements

Non-functional requirements define the quality attributes,
operational characteristics and constraints that EstateCore
must satisfy to support its intended functionality.

These requirements establish expectations regarding system
performance, security, privacy, accessibility, usability,
reliability, availability, scalability, maintainability,
testability, compatibility, observability and recovery.

All non-functional requirements shall be documented in
accordance with the requirement conventions established
in Section 2 and shall define measurable and verifiable
conditions wherever applicable.

### 4.1 Performance

#### NFR-PER-001 - Read Operation Response Time

The system shall complete at least 95% of standard
read operations within 500 milliseconds under the
defined baseline workload.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Performance Objectives
- **Verification Criteria:**
  - At least 95% of standard read requests complete
    within 500 milliseconds.
  - Measurements are conducted under the defined
    baseline workload.
  - Measurements exclude client-side rendering and
    external network latency.

#### NFR-PER-002 - Write Operation Response Time

The system shall complete at least 95% of standard
write operations within 1000 milliseconds under the
defined baseline workload.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Performance Objectives
- **Verification Criteria:**
  - At least 95% of standard write requests complete
    within 1000 milliseconds.
  - Measurements include applicable validation,
    authorisation and database operations.
  - Measurements are conducted under the defined
    baseline workload.

#### NFR-PER-003 - Concurrent User Performance

The system shall support at least 50 concurrently
active users distributed across multiple agencies
while maintaining acceptable response times.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Performance Objectives
- **Verification Criteria:**
  - Load testing demonstrates support for at least
    50 concurrently active users.
  - The workload includes representative read and
    write operations across multiple agencies.
  - Response times satisfy NFR-PER-001 and NFR-PER-002.
  - Unexpected request failures remain below 1%.

#### NFR-PER-004 - Large Dataset Retrieval

The system shall support efficient retrieval of large
collections of operational records without requiring
the complete collection to be retrieved in a single
request.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Performance Objectives
- **Verification Criteria:**
  - Large collections support paginated retrieval.
  - Individual requests return a bounded number of records.
  - Authorised users can navigate the complete collection.
  - Retrieval of a page containing 50 records satisfies
    NFR-PER-001 under the defined baseline workload.

#### NFR-PER-005 - Report Generation Performance

The system shall generate standard operational and
financial summaries within an acceptable response
time under the defined baseline workload.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Performance Objectives
- **Verification Criteria:**
  - At least 95% of standard summary requests complete
    within 3000 milliseconds.
  - Measurements use representative operational datasets.
  - Summary generation is included in the representative
    concurrent workload.
  - Standard read and write operations continue to satisfy
    their respective performance requirements.

#### Performance Verification Baseline

Performance requirements shall be evaluated using a
documented and reproducible testing environment containing
representative operational data.

The initial performance testing baseline shall include:

- At least 10 registered agencies.
- At least 500 registered user accounts.
- At least 1000 managed properties.
- At least 2000 rental units.
- At least 2000 current and historical tenancy records.
- At least 100000 financial transaction records.
- At least 10000 maintenance records.
- At least 50 concurrently active users.
- A representative mixture of read and write operations.

Performance testing shall document the hardware resources,
software configuration, dataset characteristics, workload
distribution and measurement methodology used to evaluate
system performance.

Detailed performance testing procedures shall be established
in the system test plan.
  
### 4.2 Security

#### NFR-SEC-001 - Authentication Security

The system shall enforce secure authentication mechanisms
to verify user identities and prevent unauthorised access
to protected functionality.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Protected resources require valid authentication.
  - Invalid, expired and revoked authentication credentials
    are rejected.
  - Authentication failures do not disclose sensitive
    account information.
  - Repeated authentication failures are subject to
    rate limiting.

#### NFR-SEC-002 - Password Security

The system shall protect user passwords against
unauthorised disclosure and compromise.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Passwords are stored using a secure, salted,
    adaptive password hashing algorithm.
  - Passwords are never stored in plaintext.
  - Passwords contain at least 15 characters.
  - Passwords identified as commonly used or compromised
    are rejected.
  - Passwords are not disclosed through application
    responses, logs or error messages.

#### NFR-SEC-003 - Authorisation Enforcement

The system shall enforce applicable access permissions
for all protected resources and operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1, 6.2 and 6.11
- **Verification Criteria:**
  - Authorisation is enforced on the server.
  - Access is denied unless explicitly permitted.
  - Resource-level permissions are evaluated for
    protected operations.
  - Unauthorised privilege escalation is prevented.
  - Client-side permission modifications cannot bypass
    server-side authorisation.

#### NFR-SEC-004 - Multi-Tenant Security

The system shall enforce organisational security
boundaries to prevent unauthorised access to data
and functionality across agencies.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Users cannot retrieve unauthorised agency records.
  - Users cannot create, modify or delete records within
    unauthorised organisational environments.
  - Manipulation of resource identifiers cannot bypass
    organisational access restrictions.
  - Search results, reports and aggregated information
    respect organisational security boundaries.
  - Automated security tests verify cross-agency
    access restrictions.

#### NFR-SEC-005 - Secure Data Transmission

The system shall protect sensitive information
transmitted between clients, application services
and external services across untrusted networks.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Production client-server communication uses HTTPS.
  - Unencrypted requests cannot access protected resources.
  - TLS 1.2 or later is used for encrypted communication.
  - Invalid or untrusted certificates are rejected
    when establishing external service connections.

#### NFR-SEC-006 - Input Validation and Attack Prevention

The system shall validate externally supplied input
and implement appropriate protections against common
application security vulnerabilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Invalid or malformed input is rejected.
  - Database operations are protected against SQL injection.
  - User-generated content is handled securely to prevent
    cross-site scripting.
  - Applicable state-changing requests are protected
    against cross-site request forgery.
  - Uploaded files are subject to type and size validation.
  - Security testing verifies applicable attack protections.

#### NFR-SEC-007 - Session and Credential Management

The system shall securely manage authentication sessions
and credentials throughout their operational lifecycle.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Authentication sessions and credentials have
    defined expiration policies.
  - Logout invalidates the applicable session credentials.
  - Revoked credentials cannot authorise protected requests.
  - Password recovery credentials are time-limited
    and single-use.
  - Account suspension prevents subsequent authenticated
    access to protected resources.

#### NFR-SEC-008 - Security Event Auditing

The system shall maintain audit records of significant
security-related and privileged administrative activities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.11
- **Verification Criteria:**
  - Authentication failures and significant security
    events are recorded.
  - Permission changes and privileged administrative
    operations are recorded.
  - Audit records identify the event, responsible user
    where identifiable, affected resource and timestamp.
  - Unauthorised modification or deletion of audit
    records is prevented.
  - Audit records do not contain passwords or
    authentication credentials.

#### NFR-SEC-009 - Secure Configuration and Secret Management

The system shall protect application configuration
and sensitive operational credentials against
unauthorised disclosure.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Sensitive credentials are not committed to
    version-controlled source code.
  - Production debugging functionality is disabled.
  - Application error responses do not disclose
    sensitive internal implementation information.
  - Application services operate using the minimum
    permissions necessary for their responsibilities.
  - Development and production credentials are separated.

#### NFR-SEC-010 - Vulnerability Management

The system shall undergo security verification to
identify and address known vulnerabilities within
application code and software dependencies.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Application dependencies are checked for known
    security vulnerabilities.
  - Security-focused automated tests are executed
    before production releases.
  - No unresolved critical or high-severity security
    vulnerabilities remain in production releases.
  - Identified vulnerabilities and remediation
    activities are documented.

#### Security Verification Baseline

Security requirements shall be evaluated using a
combination of automated testing, manual verification,
configuration inspection and vulnerability assessment.

Security verification shall include, where applicable:

- Authentication and account recovery testing.
- Authorisation and access control testing.
- Cross-agency data isolation testing.
- Resource-level permission testing.
- Privilege escalation testing.
- Session and credential lifecycle testing.
- Input validation and injection testing.
- File upload security testing.
- Software dependency vulnerability scanning.
- Production configuration inspection.
- Security audit record verification.

Security testing shall be conducted within controlled
and authorised testing environments using representative
non-production data.

Detailed security verification procedures shall be
established in the system test plan, while security
mechanisms and architectural decisions shall be
documented in the system security design.

### 4.3 Privacy

#### NFR-PRV-001 - Personal Information Minimisation

The system shall limit the collection and storage of
personal information to information reasonably necessary
to support its intended functionality and operational
responsibilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Privacy Objectives
- **Verification Criteria:**
  - Personal information collection is limited to
    documented operational purposes.
  - Mandatory personal information fields are justified
    by functional or regulatory requirements.
  - Unnecessary sensitive personal information is not
    collected.
  - Personal information collection requirements are
    documented in the data dictionary.

#### NFR-PRV-002 - Personal Information Usage and Disclosure

The system shall restrict the use and disclosure of
personal information to authorised purposes consistent
with its intended functionality.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Privacy Objectives
- **Verification Criteria:**
  - Personal information is accessible only where
    required for authorised operational responsibilities.
  - Application responses exclude unnecessary personal
    information.
  - Reports and exported records respect applicable
    privacy and access restrictions.
  - Application logs do not contain unnecessary
    personal information.

#### NFR-PRV-003 - Privacy Transparency

The system shall provide users with accessible
information regarding the collection, use, disclosure
and management of their personal information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Privacy Objectives
- **Verification Criteria:**
  - A privacy policy is accessible to users.
  - Users are informed of relevant personal information
    collection purposes.
  - The privacy policy describes applicable information
    handling and retention practices.
  - Privacy-related information is available before
    or at the point of personal information collection.

#### NFR-PRV-004 - Personal Information Access and Correction

The system shall support authorised access to and
correction of personal information held about users.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Privacy Objectives
- **Verification Criteria:**
  - Users can retrieve their own personal profile information.
  - Users can correct permitted personal information.
  - Requests concerning information that cannot be directly
    modified can be submitted through a documented process.
  - Identity and authority are verified before restricted
    personal information is disclosed or corrected.
  - Corrections preserve applicable historical and
    regulatory recordkeeping requirements.

#### NFR-PRV-005 - Personal Information Retention and Disposal

The system shall retain and dispose of personal
information in accordance with documented operational,
privacy and applicable regulatory requirements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Privacy Objectives
- **Verification Criteria:**
  - Personal information categories have documented
    retention requirements.
  - Personal information is not retained beyond its
    justified retention period unless otherwise required.
  - Eligible personal information can be securely
    deleted or de-identified.
  - Disposal respects applicable legal, financial
    and operational recordkeeping obligations.
  - Unauthorised disposal of personal information
    is prevented.

### 4.4 Accessibility

#### NFR-ACC-001 - Accessibility Standards Conformance

The system shall provide web-based user interfaces
that conform to the Web Content Accessibility Guidelines
(WCAG) 2.2 Level AA.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - WCAG 2.2 Level AA
- **Verification Criteria:**
  - User interfaces satisfy applicable WCAG 2.2
    Level A and Level AA success criteria.
  - Automated and manual accessibility assessments
    are conducted.
  - Identified accessibility failures are documented
    and resolved before release.

#### NFR-ACC-002 - Keyboard Accessibility

The system shall allow users to navigate and operate
interactive user interface functionality using a
keyboard without requiring a pointing device.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - WCAG 2.2 Level AA
- **Verification Criteria:**
  - Interactive functionality is accessible through
    keyboard navigation.
  - Keyboard navigation follows a logical focus order.
  - Keyboard focus indicators are clearly visible.
  - Keyboard focus is not obscured by other interface
    elements.
  - Users are not prevented from navigating away
    from interactive components.

#### NFR-ACC-003 - Assistive Technology Compatibility

The system shall provide user interfaces compatible
with commonly used assistive technologies, including
screen readers.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - WCAG 2.2 Level AA
- **Verification Criteria:**
  - Interactive elements have accessible names,
    roles and states.
  - Form inputs have associated accessible labels.
  - Informative non-text content has appropriate
    text alternatives.
  - Dynamic status messages are communicated to
    assistive technologies.
  - Core user workflows can be completed using
    a supported screen reader.

#### NFR-ACC-004 - Visual Accessibility

The system shall present visual information in a
manner that supports users with visual impairments
and varying visual accessibility requirements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - WCAG 2.2 Level AA
- **Verification Criteria:**
  - Normal text maintains a minimum contrast ratio
    of 4.5:1.
  - Large text maintains a minimum contrast ratio
    of 3:1.
  - Applicable interactive components and meaningful
    graphical elements maintain a minimum contrast
    ratio of 3:1.
  - Colour is not the sole means of communicating
    meaningful information.
  - Text can be resized to 200% without loss of
    content or functionality.

#### NFR-ACC-005 - Accessible Forms and Error Feedback

The system shall provide accessible forms, validation
feedback and error messages that enable users to
identify and correct input errors.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - WCAG 2.2 Level AA
- **Verification Criteria:**
  - Required form inputs are clearly identified.
  - Input requirements and instructions are accessible.
  - Validation errors identify the affected inputs
    and describe the detected problems.
  - Correction suggestions are provided where applicable.
  - Error messages are accessible to assistive
    technologies.
  - Validation feedback does not rely solely on colour.

### 4.5 Usability

#### NFR-USA-001 - User Interface Consistency

The system shall provide a consistent user interface
across its supported functionality and organisational
environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Usability Objectives
- **Verification Criteria:**
  - Common interface components maintain consistent
    appearance and behaviour.
  - Terminology is consistent across application interfaces.
  - Similar operations follow consistent interaction patterns.
  - Interface components adhere to the documented
    UI/UX design guidelines.

#### NFR-USA-002 - Navigation and Discoverability

The system shall provide intuitive navigation that
enables users to locate and access functionality
relevant to their operational responsibilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Usability Objectives
- **Verification Criteria:**
  - Navigation elements are clearly labelled.
  - Primary functionality is accessible through
    consistent navigation structures.
  - Navigation reflects the user's authorised roles
    and operational responsibilities.
  - Users can identify their current location within
    the application.
  - Users belonging to multiple agencies can identify
    their currently selected organisational environment.

#### NFR-USA-003 - User Feedback and System Status

The system shall provide clear and timely feedback
regarding user actions, operation outcomes and
relevant system states.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Usability Objectives
- **Verification Criteria:**
  - Successful operations provide appropriate confirmation.
  - Failed operations provide understandable error messages.
  - Operations requiring additional processing time
    display an appropriate progress or loading indicator.
  - Empty application states provide meaningful
    information or guidance.
  - Error messages provide corrective guidance
    where applicable.

#### NFR-USA-004 - Error Prevention and Recovery

The system shall minimise unintended user errors
and provide appropriate mechanisms for recovering
from unsuccessful or unintended operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Usability Objectives
- **Verification Criteria:**
  - Destructive and irreversible operations require
    explicit user confirmation.
  - Invalid input is identified before an operation
    is successfully completed.
  - Recoverable validation failures preserve valid
    non-sensitive user input.
  - Users can cancel incomplete operations without
    unintentionally modifying persisted records.
  - Consequences of significant operational actions
    are communicated before confirmation.

#### NFR-USA-005 - User Task Completion and Learnability

The system shall enable representative users to learn
and complete core operational workflows with minimal
external assistance.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Usability Objectives
- **Verification Criteria:**
  - Usability testing includes at least five
    representative participants.
  - At least 80% of attempted core workflow tasks
    are completed successfully without assistance.
  - Participants provide an average System Usability
    Scale (SUS) score of at least 70.
  - Identified usability issues are documented
    and prioritised for resolution.

### 4.6 Reliability

#### NFR-REL-001 - Transaction Atomicity

The system shall ensure that operations involving
multiple dependent data modifications are completed
atomically to prevent partially applied changes.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Successful transactions persist all required changes.
  - Failed transactions revert all associated changes.
  - Interrupted transactions do not leave partially
    persisted operational records.
  - Financial and tenancy operations preserve data
    consistency following transaction failures.

#### NFR-REL-002 - Concurrent Operation Consistency

The system shall maintain consistent operational
and financial records when multiple users or
processes perform concurrent operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Concurrent operations do not result in lost updates.
  - Concurrent tenancy creation cannot produce
    conflicting tenancy periods.
  - Concurrent payment allocations cannot exceed
    available payment amounts or outstanding charges.
  - Conflicting operations are handled predictably.
  - Concurrent operations preserve applicable
    business rules and data integrity constraints.

#### NFR-REL-003 - Duplicate Operation Prevention

The system shall prevent unintended duplicate
processing of operations resulting from repeated
requests, retries or interrupted communications.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Repeated submissions of the same financial
    operation do not create duplicate transactions.
  - Repeated rental charge generation does not
    create duplicate charges for the same obligation.
  - Retried operations do not produce unintended
    duplicate side effects.
  - Duplicate operation prevention remains effective
    during concurrent request processing.

#### NFR-REL-004 - Graceful Failure Handling

The system shall handle unexpected operational
failures without compromising data integrity,
security or unrelated system functionality.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Unexpected failures produce controlled error responses.
  - Failed operations do not corrupt persisted records.
  - Failures affecting individual requests do not
    unnecessarily interrupt unrelated requests.
  - External service failures are handled without
    compromising core operational functionality.
  - Significant operational failures are recorded
    for subsequent investigation.

#### NFR-REL-005 - Operation Outcome Consistency

The system shall accurately represent the outcomes
of operational requests and ensure that reported
outcomes correspond to persisted system states.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Operations are reported as successful only after
    required persistent changes have been completed.
  - Failed operations are not reported as successful.
  - Retrieved records accurately reflect committed
    operational changes.
  - Interrupted communications do not prevent users
    from subsequently determining the outcome of
    completed operations.

#### NFR-REL-006 - System Restart Resilience

The system shall preserve committed operational
records and maintain consistent system states
following application service interruptions
and restarts.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Committed operational records remain available
    following application service restarts.
  - Incomplete transactions do not leave inconsistent
    persistent records.
  - Application services can resume normal operation
    following a controlled restart.
  - Interrupted operations can be safely retried
    where applicable.
  - Application restarts do not cause unintended
    duplicate processing of completed operations.

#### Reliability Verification Baseline

Reliability requirements shall be evaluated through
representative operational testing, concurrent
operation testing and controlled failure simulation.

Reliability verification shall include:

- Transaction failure and rollback testing.
- Concurrent data modification testing.
- Concurrent financial allocation testing.
- Conflicting tenancy creation testing.
- Duplicate request and operation retry testing.
- External service failure simulation.
- Interrupted communication testing.
- Application service restart testing.
- Post-failure data consistency verification.

Reliability testing shall verify that applicable
business rules and data integrity constraints remain
satisfied throughout normal operation, concurrent
processing and controlled failure conditions.

Detailed reliability testing procedures shall be
established in the system test plan.

### 4.7 Availability

#### NFR-AVL-001 - System Availability

The system shall maintain a minimum monthly service
availability of 99.5%, excluding approved and
communicated planned maintenance periods.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Availability Objectives
- **Verification Criteria:**
  - Production service availability is monitored.
  - Monthly service availability is at least 99.5%,
    excluding approved planned maintenance periods.
  - Unplanned service interruptions are recorded.
  - Availability measurements are retained for
    operational review.

#### NFR-AVL-002 - Planned Maintenance Management

The system shall support planned maintenance activities
while minimising disruption to users and operational
responsibilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Availability Objectives
- **Verification Criteria:**
  - Planned maintenance periods are documented.
  - Users are notified at least 24 hours before
    scheduled service interruptions.
  - Maintenance activities preserve committed
    operational records.
  - Normal system functionality is verified following
    maintenance completion.

#### NFR-AVL-003 - Service Disruption Handling

The system shall detect and appropriately communicate
service disruptions to minimise uncertainty and
support operational recovery.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Availability Objectives
- **Verification Criteria:**
  - Core application service availability is monitored.
  - Service interruptions generate operational alerts.
  - Unavailable functionality provides an appropriate
    service disruption message where technically feasible.
  - Service interruption and restoration timestamps
    are recorded.
  - Normal service operation is verified following
    restoration.

#### Availability Measurement Baseline

System availability shall be measured over monthly
reporting periods using production service monitoring.

Availability shall be calculated using the following
formula:

Availability (%) = ((Eligible Service Time - Unplanned
Downtime) / Eligible Service Time) × 100

Eligible service time shall represent the total duration
of the reporting period excluding approved and
communicated planned maintenance periods.

Unplanned downtime shall represent periods during which
core application functionality is unavailable to
authorised users.

Availability monitoring shall evaluate representative
application functionality and shall not rely solely on
network connectivity or application process availability.

Availability measurements, service interruptions and
planned maintenance periods shall be documented for
operational review.

Detailed availability monitoring procedures shall be
established in the system architecture and operational
documentation.

### 4.8 Scalability

#### NFR-SCA-001 - Organisational Scalability

The system shall support growth in the number of
registered agencies and associated users without
requiring agency-specific application deployments
or fundamental architectural changes.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Scalability Objectives
- **Verification Criteria:**
  - Multiple agencies operate within a shared
    application environment.
  - Additional agencies can be registered without
    modifying application source code.
  - Organisational data isolation remains effective
    as the number of agencies increases.
  - Additional agency registration does not require
    interruption of existing agency operations.

#### NFR-SCA-002 - Data Volume Scalability

The system shall accommodate increasing volumes of
operational and historical data while maintaining
applicable performance and data integrity requirements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Scalability Objectives
- **Verification Criteria:**
  - Increasing volumes of property, tenancy, financial
    and maintenance records are supported.
  - Data retrieval remains bounded through appropriate
    retrieval mechanisms.
  - Performance requirements remain satisfied under
    the defined baseline workload.
  - Increased data volumes do not compromise
    organisational isolation or data integrity.
  - Performance degradation under increased data
    volumes is measured and documented.

#### NFR-SCA-003 - Application Resource Scalability

The system shall support increases in application
processing capacity through the allocation of additional
computational resources without requiring fundamental
changes to application functionality.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Scalability Objectives
- **Verification Criteria:**
  - Application services support increased allocation
    of computational resources.
  - Application architecture supports deployment
    across multiple application instances.
  - Multiple application instances preserve consistent
    authentication and operational behaviour.
  - Increased processing capacity does not compromise
    data integrity or organisational isolation.

#### NFR-SCA-004 - Workload Scalability

The system shall accommodate increasing concurrent
workloads through appropriate resource scaling while
maintaining applicable performance and reliability
requirements.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** Derived - System Scalability Objectives
- **Verification Criteria:**
  - Scalability testing evaluates workloads of at
    least twice the initial performance baseline.
  - Increased workloads include representative
    operations across multiple agencies.
  - Performance requirements can be maintained
    through appropriate resource scaling.
  - Concurrent operations preserve applicable
    reliability and data integrity requirements.
  - Resource utilisation and scalability limitations
    are measured and documented.

#### Scalability Verification Baseline

Scalability requirements shall be evaluated using
incrementally increasing workloads and operational
datasets derived from the Performance Verification
Baseline established in Section 4.1.

Scalability testing shall evaluate the effects of
increasing:

- Registered agencies.
- Registered user accounts.
- Concurrently active users.
- Managed properties and rental units.
- Current and historical tenancy records.
- Financial transaction records.
- Maintenance records.
- Application processing demands.

Initial scalability testing shall evaluate workloads
at one and two times the defined performance baseline.

Testing shall document application response times,
request throughput, resource utilisation, request
failure rates and identified scalability limitations.

Detailed scalability testing procedures shall be
established in the system test plan.

### 4.9 Maintainability

#### NFR-MNT-001 - Architectural Modularity

The system shall maintain a modular application
architecture that separates distinct business domains
and technical responsibilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Maintainability Objectives
- **Verification Criteria:**
  - Application components have clearly defined
    responsibilities.
  - Business logic is separated from presentation
    and infrastructure concerns.
  - Dependencies between application components
    are explicitly defined.
  - Circular dependencies between application
    modules are prevented.
  - Application structure conforms to the documented
    system architecture.

#### NFR-MNT-002 - Source Code Quality

The system shall maintain a consistent, readable
and maintainable source codebase in accordance
with documented development standards.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Maintainability Objectives
- **Verification Criteria:**
  - Source code conforms to documented coding standards.
  - Consistent naming and formatting conventions
    are applied.
  - Automated formatting and static analysis
    checks are performed.
  - No unresolved violations of mandatory code
    quality rules remain before release.
  - Non-obvious business logic and implementation
    decisions are appropriately documented.

#### NFR-MNT-003 - Technical Documentation

The system shall maintain accurate technical
documentation sufficient to support development,
deployment, operation and future maintenance.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Maintainability Objectives
- **Verification Criteria:**
  - System architecture and major design decisions
    are documented.
  - Database structures and relationships are documented.
  - Application interfaces are documented.
  - Development environment setup and deployment
    procedures are documented.
  - Documentation is updated when corresponding
    system functionality or architecture changes.

#### NFR-MNT-004 - Dependency Maintainability

The system shall manage external software dependencies
in a controlled and reproducible manner to support
ongoing maintenance and compatibility.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Maintainability Objectives
- **Verification Criteria:**
  - External software dependencies are explicitly declared.
  - Dependency versions are recorded and reproducible.
  - Dependency changes are recorded through
    version control.
  - Dependency updates are evaluated for compatibility
    before production deployment.
  - Unused dependencies are removed.

#### NFR-MNT-005 - System Extensibility

The system shall support the introduction of additional
business functionality and modifications to existing
functionality without requiring unnecessary changes
to unrelated application components.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Maintainability Objectives
- **Verification Criteria:**
  - Business rules are maintained within their
    designated application components.
  - Shared functionality is reusable across
    applicable application components.
  - Representative functionality extensions can be
    implemented without modifying unrelated
    business domains.
  - Changes preserve existing documented application
    interfaces or follow documented compatibility
    and migration procedures.
  - Existing regression tests remain successful
    following representative functionality extensions.

### 4.10 Testability

#### NFR-TST-001 - Automated Testing

The system shall support automated testing of
application functionality, business rules and
interactions between application components.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Testability Objectives
- **Verification Criteria:**
  - Unit tests verify individual application components
    and business rules.
  - Integration tests verify interactions between
    application components and persistent data storage.
  - API tests verify application interface behaviour.
  - End-to-end tests verify representative core
    user workflows.
  - Automated tests can be executed without
    manual intervention.

#### NFR-TST-002 - Test Coverage

The system shall maintain sufficient automated test
coverage to verify critical application functionality
and minimise the risk of undetected regressions.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Testability Objectives
- **Verification Criteria:**
  - Application source code achieves at least 80%
    automated statement coverage.
  - Critical business rules have corresponding
    automated test cases.
  - Financial calculations and transaction processing
    are tested against valid, invalid and boundary cases.
  - Authentication, authorisation and organisational
    isolation are comprehensively tested.
  - Test coverage measurements are generated and
    reviewed before production releases.

#### NFR-TST-003 - Test Environment Reproducibility

The system shall support isolated and reproducible
testing environments that enable consistent
verification of application behaviour.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Testability Objectives
- **Verification Criteria:**
  - Testing environments can be established using
    documented procedures.
  - Automated tests utilise isolated non-production
    data and resources.
  - Representative test datasets can be generated
    reproducibly.
  - Test cases do not depend on execution order
    unless explicitly required and documented.
  - External service dependencies can be controlled
    or simulated where appropriate.

#### NFR-TST-004 - Automated Regression Verification

The system shall support automated regression
verification throughout the development and
release lifecycle.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Testability Objectives
- **Verification Criteria:**
  - Applicable automated tests are executed when
    changes are proposed for integration.
  - Failed mandatory tests prevent affected changes
    from being integrated into the main branch.
  - Identified defects receive corresponding
    regression tests where applicable.
  - All mandatory automated tests pass before
    production releases.
  - Test execution results are recorded and
    accessible for review.

#### NFR-TST-005 - Requirement Verification Traceability

The system shall maintain traceability between
documented system requirements and their
corresponding verification activities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Testability Objectives
- **Verification Criteria:**
  - Each system requirement has an identified
    verification method.
  - Test cases reference applicable requirement
    identifiers.
  - Verification activities cover all Must Have
    requirements assigned to the intended release.
  - Verification outcomes are documented.
  - Unverified or failed requirements are identifiable
    before release approval.

### 4.11 Compatibility

#### NFR-COM-001 - Web Browser Compatibility

The system shall operate consistently across
supported modern web browsers without requiring
browser-specific extensions or additional software.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Compatibility Objectives
- **Verification Criteria:**
  - The system supports Google Chrome, Mozilla Firefox,
    Microsoft Edge and Apple Safari.
  - The current and previous major stable versions
    of supported browsers are supported at release.
  - Core user workflows operate correctly across
    supported browsers.
  - Browser-specific differences do not prevent
    access to core functionality.
  - Supported browser requirements are documented.

#### NFR-COM-002 - Device and Display Compatibility

The system shall provide responsive web-based user
interfaces that accommodate supported device types,
screen sizes and display resolutions.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Compatibility Objectives
- **Verification Criteria:**
  - User interfaces support desktop, laptop, tablet
    and mobile devices.
  - User interfaces accommodate viewport widths
    ranging from 320 to 1920 CSS pixels.
  - Core functionality remains accessible across
    supported viewport sizes.
  - Interface elements adapt appropriately to
    available display dimensions.
  - Touch-based and pointer-based interactions
    are supported where applicable.

#### NFR-COM-003 - Application Interface Compatibility

The system shall maintain consistent and documented
application interfaces to support communication
between application components and authorised clients.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Compatibility Objectives
- **Verification Criteria:**
  - Application interfaces conform to their
    documented specifications.
  - Supported request and response formats are
    consistently implemented.
  - Interface changes preserve compatibility with
    supported clients or follow documented versioning
    and migration procedures.
  - Breaking interface changes are identified
    and documented before release.
  - Automated interface tests verify conformance
    with documented interface contracts.

#### NFR-COM-004 - Operating Environment Compatibility

The system shall operate consistently within its
documented and supported development, testing
and production environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Compatibility Objectives
- **Verification Criteria:**
  - Supported runtime environments and software
    dependencies are documented.
  - Application functionality operates correctly
    within supported environments.
  - Environment-specific configuration does not
    require modifications to application source code.
  - Environment and dependency incompatibilities
    are identified before production deployment.
  - Automated verification is performed within
    a representative production-like environment.

### 4.12 Observability

#### NFR-OBS-001 - Structured Application Logging

The system shall generate structured application logs
that provide sufficient information to investigate
operational behaviour, failures and significant
application events.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Observability Objectives
- **Verification Criteria:**
  - Application logs follow a consistent structured format.
  - Log records include timestamps, severity levels
    and relevant application context.
  - Significant operational events and failures
    are recorded.
  - Logging supports configurable severity levels.
  - Sensitive information is excluded or appropriately
    redacted from application logs.

#### NFR-OBS-002 - Request Correlation

The system shall support correlation of application
requests and associated operational events to facilitate
investigation of system behaviour and failures.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Observability Objectives
- **Verification Criteria:**
  - Incoming application requests are associated with
    unique request identifiers.
  - Related application log records contain the
    corresponding request identifier.
  - Request identifiers are propagated across applicable
    application components.
  - Individual request processing can be reconstructed
    from associated operational records.
  - Request correlation does not expose sensitive
    information.

#### NFR-OBS-003 - Operational Metrics

The system shall collect operational metrics sufficient
to evaluate application performance, resource utilisation
and workload characteristics.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Observability Objectives
- **Verification Criteria:**
  - Application request throughput is measurable.
  - Application response time distributions are measurable.
  - Request failure rates are measurable.
  - Application resource utilisation is measurable.
  - Operational metrics are accessible to authorised
    operational personnel.
  - Metrics do not expose sensitive personal or
    organisational information.

#### NFR-OBS-004 - Error Monitoring and Alerting

The system shall support detection, recording and
notification of significant application errors
and operational failures.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Observability Objectives
- **Verification Criteria:**
  - Unhandled application exceptions are recorded.
  - Error records contain sufficient diagnostic context
    to support investigation.
  - Critical operational failures generate alerts.
  - Alert conditions and severity levels are documented.
  - Error monitoring information is restricted to
    authorised operational personnel.
  - Sensitive diagnostic information is not exposed
    to unauthorised users.

#### NFR-OBS-005 - System Health Monitoring

The system shall expose appropriate health information
to support monitoring of application services and
critical operational dependencies.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Observability Objectives
- **Verification Criteria:**
  - Application service health can be determined.
  - Critical dependency availability can be evaluated.
  - Health monitoring distinguishes between operational
    and degraded service states.
  - Simulated critical dependency failures produce
    appropriate health status changes.
  - Health information does not disclose sensitive
    configuration or implementation details.

### 4.13 Backup and Recovery

#### NFR-BKR-001 - Automated Data Backups

The system shall perform automated backups of
persistent operational data and other information
necessary for system recovery.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Backup and Recovery Objectives
- **Verification Criteria:**
  - Automated backups are performed at least once
    every 24 hours.
  - Backups include persistent database records,
    uploaded documents and other required recovery data.
  - Backup execution outcomes are recorded.
  - Failed backup operations generate operational alerts.
  - Backup completeness and integrity are verified.

#### NFR-BKR-002 - Backup Storage and Protection

The system shall store and protect backup data against
unauthorised access, modification, deletion and
infrastructure failures.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Backup and Recovery Objectives
- **Verification Criteria:**
  - Backups are encrypted during transmission
    and storage.
  - Backup access is restricted to authorised
    operational personnel.
  - Backup copies are maintained independently
    of primary production storage.
  - Daily backups are retained for at least 30 days,
    subject to applicable data retention obligations.
  - Expired backups are securely disposed of in
    accordance with documented retention policies.

#### NFR-BKR-003 - Recovery Point Objective

The system shall support recovery of persistent
operational data with a maximum acceptable data
loss period of 24 hours following a recoverable
data loss incident.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Backup and Recovery Objectives
- **Verification Criteria:**
  - Recoverable backup data is no more than
    24 hours old during normal operation.
  - Recovery testing verifies that the defined
    Recovery Point Objective is achievable.
  - Backup failures that threaten the Recovery
    Point Objective generate operational alerts.
  - Actual data loss during recovery testing
    is measured and documented.

#### NFR-BKR-004 - Recovery Time Objective

The system shall support restoration of core
application functionality within four hours
following a recoverable service or data loss incident.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Backup and Recovery Objectives
- **Verification Criteria:**
  - System recovery procedures are documented.
  - Required application services and persistent
    operational data can be restored.
  - Recovery testing demonstrates restoration of
    core functionality within four hours.
  - Recovery duration is measured from incident
    occurrence to verified service restoration.
  - Restored functionality satisfies applicable
    security and data integrity requirements.

#### NFR-BKR-005 - Backup Restoration Verification

The system shall support periodic verification
of backup restoration procedures to ensure
that backed-up information remains recoverable
and operationally consistent.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Backup and Recovery Objectives
- **Verification Criteria:**
  - Backup restoration is tested before the initial
    production release.
  - Backup restoration testing is performed at least
    once every three months during production operation.
  - Restoration testing is conducted within an
    isolated and controlled environment.
  - Restored records satisfy applicable data
    integrity constraints.
  - Restored financial records and balances
    reconcile with the recovered transaction history.
  - Organisational data isolation and access
    permissions remain effective following restoration.
  - Restoration outcomes and identified deficiencies
    are documented.

#### Backup and Recovery Verification Baseline

Backup and recovery requirements shall be evaluated
through automated backup verification, controlled
restoration testing and simulated recovery scenarios.

Recovery verification shall include:

- Automated backup execution testing.
- Backup completeness and integrity verification.
- Backup access control verification.
- Backup retention and disposal verification.
- Database restoration testing.
- Uploaded document restoration testing.
- Application service restoration testing.
- Recovery Point Objective measurement.
- Recovery Time Objective measurement.
- Post-restoration data integrity verification.
- Post-restoration financial reconciliation.
- Post-restoration organisational isolation testing.

Recovery testing shall utilise representative
operational datasets and documented infrastructure
configurations.

Recovery activities shall be conducted within
isolated environments where appropriate to prevent
unintended disruption to production operations.

Detailed backup, restoration and disaster recovery
procedures shall be established in the system
test plan and operational documentation.

## 5. Data Requirements

This section defines the data requirements governing
the storage, integrity, isolation, validation, retention,
archival and auditability of information managed
within EstateCore.

Data requirements establish the constraints and
expectations necessary to ensure that operational,
financial and administrative information remains
accurate, consistent, secure and appropriately
managed throughout its lifecycle.

These requirements apply to all relevant information
managed by the system, including organisational,
user, property, tenancy, financial, maintenance
and administrative records.

Data requirements are documented in accordance with
the requirement conventions established in Section 2
and shall support the functional and non-functional
requirements established in Sections 3 and 4.

### 5.1 Data Storage

#### DR-STO-001 - Persistent Data Storage

The system shall persist structured operational,
financial and administrative information within
a persistent data storage environment.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Storage Objectives
- **Verification Criteria:**
  - Operational records are persistently stored.
  - Stored records remain retrievable across
    application sessions and service restarts.
  - Each persistent record has a unique identifier
    within its applicable entity type.
  - Relationships between stored records can be
    represented and retrieved.
  - Persistent storage supports applicable data
    integrity and organisational isolation requirements.

#### DR-STO-002 - Document and File Storage

The system shall support persistent storage of
uploaded documents and files associated with
operational records.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Data Storage Objectives
- **Verification Criteria:**
  - Supported documents and files are persistently stored.
  - Stored files are associated with their corresponding
    operational records.
  - File metadata includes the original filename,
    content type, file size and upload timestamp.
  - Stored files remain retrievable by authorised users.
  - File storage complies with applicable security,
    organisational isolation and retention requirements.
  - Stored files are included in applicable backup
    and recovery procedures.

#### DR-STO-003 - Monetary Data Representation

The system shall store monetary values using exact
decimal representations to preserve financial accuracy
and prevent unintended precision loss.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Storage Objectives
- **Verification Criteria:**
  - Monetary values are represented using exact
    decimal precision.
  - Monetary amounts denominated in Australian dollars
    support precision to two decimal places.
  - Monetary values are stored without unintended
    rounding or precision loss.
  - Intermediate financial calculations preserve
    sufficient precision before rounding.
  - Financial rounding follows documented business rules.
  - Stored monetary values remain consistent across
    storage, retrieval and financial calculations.

#### DR-STO-004 - Temporal Data Representation

The system shall store and represent dates, times
and temporal periods consistently to support accurate
operational processing and historical records.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Storage Objectives
- **Verification Criteria:**
  - Event timestamps are stored using a consistent
    Coordinated Universal Time (UTC) representation.
  - Date-only values are preserved independently
    of time zone conversions.
  - Temporal periods support applicable commencement
    and termination dates.
  - Stored timestamps can be represented in the
    applicable operational time zone.
  - Time zone conversions preserve the original
    chronological meaning of recorded events.
  - Temporal data remains consistent across storage,
    retrieval and application processing.
  
### 5.2 Data Integrity

#### DR-INT-001 - Entity Integrity

The system shall maintain the integrity and
unambiguous identification of persistent entities
throughout their lifecycle.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Integrity Objectives
- **Verification Criteria:**
  - Each persistent entity has a non-null identifier.
  - Entity identifiers are unique within their
    applicable entity type.
  - Entity identifiers remain stable throughout
    the entity lifecycle.
  - Previously assigned identifiers are not reused
    for unrelated entities.
  - Operations that violate entity integrity
    constraints are rejected.

#### DR-INT-002 - Referential Integrity

The system shall maintain valid references between
related entities to prevent invalid relationships
and unintended orphaned records.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Integrity Objectives
- **Verification Criteria:**
  - Entity references identify valid related entities.
  - Mandatory entity relationships cannot be absent.
  - References to nonexistent entities are rejected.
  - Entity modification and deletion operations
    preserve applicable referential integrity constraints.
  - Historical relationships remain valid where
    historical record preservation is required.

#### DR-INT-003 - Data Uniqueness

The system shall enforce applicable uniqueness
constraints to prevent unintended duplication
of operational and administrative information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Integrity Objectives
- **Verification Criteria:**
  - Attributes requiring unique values are subject
    to documented uniqueness constraints.
  - User email addresses are unique according to
    documented normalisation rules.
  - Duplicate agency membership associations
    are prevented.
  - Duplicate stakeholder associations are prevented
    where prohibited by applicable business rules.
  - Uniqueness constraints remain effective during
    concurrent data modification operations.
  - Uniqueness is enforced within the appropriate
    global or organisational scope.

#### DR-INT-004 - Domain Relationship Consistency

The system shall maintain consistent relationships
between operational entities in accordance with
documented domain constraints and business rules.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Integrity Objectives
- **Verification Criteria:**
  - Each rental unit is associated with a valid property.
  - Each tenancy is associated with a valid rental unit.
  - Tenant associations satisfy applicable tenancy
    relationship constraints.
  - Conflicting tenancy periods are prevented in
    accordance with documented business rules.
  - Property ownership and management associations
    reference valid and eligible entities.
  - Maintenance requests and work orders maintain
    valid operational relationships.
  - Entity relationships satisfy applicable
    organisational boundaries and cardinality constraints.

#### DR-INT-005 - Financial Data Integrity

The system shall maintain accurate and internally
consistent financial records in accordance with
documented financial business rules.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Integrity Objectives
- **Verification Criteria:**
  - Rental charges reference valid rental obligations.
  - Duplicate rental charges are prevented.
  - Payment allocations reference valid payments
    and rental charges.
  - Payment allocations do not exceed available
    payment amounts or outstanding charge balances.
  - Outstanding rental balances reconcile with
    applicable charges, allocations and adjustments.
  - Financial adjustments maintain traceability
    to their original transactions.
  - Financial data integrity constraints remain
    effective during concurrent operations and
    transaction failures.

### 5.3 Data Isolation

#### DR-ISO-001 - Organisational Data Ownership

The system shall maintain explicit organisational
ownership of agency-specific operational data to
establish unambiguous data isolation boundaries.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Isolation Objectives
- **Verification Criteria:**
  - Agency-specific operational records are associated
    with exactly one owning agency, either directly
    or through an unambiguous entity relationship.
  - Organisational ownership can be determined for
    every agency-specific operational record.
  - Agency-specific records cannot exist without
    a valid organisational ownership association.
  - Unauthorised changes to organisational ownership
    are prevented.
  - Historical records retain their applicable
    organisational ownership associations.

#### DR-ISO-002 - Cross-Organisational Relationship Integrity

The system shall prevent relationships between
agency-specific entities belonging to different
organisational environments where such relationships
violate organisational data boundaries.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Isolation Objectives
- **Verification Criteria:**
  - Related agency-specific entities belong to
    the same organisational environment.
  - Cross-agency relationships between isolated
    operational records are rejected.
  - Property, tenancy, financial and maintenance
    relationships preserve organisational boundaries.
  - Shared platform-level entities may participate
    in multiple organisational environments through
    valid and authorised associations.
  - Concurrent data modification operations preserve
    organisational relationship integrity.

#### DR-ISO-003 - Data Scope Classification

The system shall distinguish between platform-level,
agency-specific and user-specific information to
ensure that stored data is managed within its
appropriate isolation boundary.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Isolation Objectives
- **Verification Criteria:**
  - Persistent entity types have a documented
    data scope classification.
  - Agency-specific information remains associated
    with its owning organisational environment.
  - Platform-level information is distinguishable
    from agency-specific operational information.
  - User-specific information is associated with
    its corresponding user account.
  - Users associated with multiple agencies do not
    cause operational data from separate agencies
    to become combined or incorrectly associated.
  - Data scope classifications are documented
    within the system data dictionary.
  
### 5.4 Data Validation

#### DR-VAL-001 - Mandatory Attribute Validation

The system shall validate the presence of mandatory
data attributes before accepting operational,
financial and administrative records.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Validation Objectives
- **Verification Criteria:**
  - Mandatory attributes are documented for each
    applicable entity type.
  - Records containing missing mandatory attributes
    are rejected.
  - Null, empty and whitespace-only values are rejected
    where meaningful values are required.
  - Conditionally mandatory attributes are validated
    according to applicable business rules.
  - Optional attributes may be omitted where permitted.

#### DR-VAL-002 - Data Type and Format Validation

The system shall validate submitted information
against documented data types and supported
attribute formats.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Validation Objectives
- **Verification Criteria:**
  - Submitted values conform to their expected
    data types.
  - Email addresses conform to supported formats.
  - Date and time values conform to supported
    temporal representations.
  - Monetary values conform to applicable precision
    and representation requirements.
  - Attribute normalisation follows documented rules.
  - Unsupported data types and invalid formats
    are rejected.

#### DR-VAL-003 - Attribute Constraint Validation

The system shall validate attribute values against
documented value constraints, permitted ranges
and supported classifications.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Validation Objectives
- **Verification Criteria:**
  - Text attributes satisfy applicable length constraints.
  - Numeric attributes satisfy applicable minimum
    and maximum value constraints.
  - Enumerated attributes contain supported values.
  - Monetary amounts satisfy applicable financial
    business rules.
  - Uploaded files satisfy supported file type
    and size constraints.
  - Values outside documented constraints are rejected.

#### DR-VAL-004 - Cross-Attribute and Business Rule Validation

The system shall validate relationships and
dependencies between submitted attributes and
existing operational records in accordance with
documented business rules.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Validation Objectives
- **Verification Criteria:**
  - Temporal periods satisfy applicable commencement
    and termination date constraints.
  - Dependent attributes satisfy documented
    conditional requirements.
  - Submitted entity relationships satisfy applicable
    domain and organisational constraints.
  - Proposed financial operations satisfy applicable
    financial business rules.
  - Validation is enforced server-side regardless
    of the originating application interface.
  - Failed validation prevents invalid data from
    being committed to persistent storage.
  - Validation failures identify the applicable
    attributes or violated constraints without
    disclosing sensitive information.

### 5.5 Data Retention

#### DR-RET-001 - Data Retention Policies

The system shall support documented data retention
policies governing the preservation of information
throughout its lifecycle.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Retention Objectives
- **Verification Criteria:**
  - Retention requirements are documented for each
    applicable data category.
  - Retention periods are established according to
    operational, legal and regulatory requirements.
  - Retention commencement conditions are documented
    for applicable data categories.
  - Records are not retained beyond their justified
    retention periods unless a valid exception applies.
  - Data retention policies are consistent with
    applicable privacy requirements.

#### DR-RET-002 - Historical Record Preservation

The system shall preserve historical operational,
financial and administrative records necessary
to support accountability, reporting and
continuity of business operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Retention Objectives
- **Verification Criteria:**
  - Historical property and tenancy records are
    preserved throughout applicable retention periods.
  - Historical financial transactions and associated
    adjustments remain retrievable.
  - Completed and cancelled maintenance records
    remain available where retention is required.
  - Historical relationships remain identifiable
    following changes to associated active records.
  - Historical records remain accessible to
    appropriately authorised users.
  - Record archival does not prematurely terminate
    applicable retention obligations.

#### DR-RET-003 - Retention Obligation Enforcement

The system shall enforce applicable data retention
obligations and prevent premature disposal of
information subject to mandatory preservation
requirements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Retention Objectives
- **Verification Criteria:**
  - Records subject to mandatory retention periods
    cannot be permanently deleted before those
    periods expire.
  - Records subject to applicable legal holds or
    preservation obligations remain protected
    from permanent deletion.
  - Agency membership removal, account closure
    and operational record archival do not override
    applicable retention obligations.
  - Retention exceptions are documented and
    subject to appropriate authorisation.
  - Records become eligible for disposal when
    applicable retention obligations have expired
    and no preservation exceptions remain.

### 5.6 Data Archival and Deletion

#### DR-ARC-001 - Operational Record Archival

The system shall support archival of eligible
operational records that are no longer required
for active business operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Archival Objectives
- **Verification Criteria:**
  - Eligible operational records can be archived
    by authorised users.
  - Archived records are excluded from active
    operational views by default.
  - Archived records remain retrievable by
    appropriately authorised users.
  - Archival preserves applicable historical
    relationships and associated information.
  - Archival does not override applicable
    data retention obligations.
  - Archival operations are recorded for
    accountability purposes.

#### DR-ARC-002 - Archived Record Restoration

The system shall support restoration of eligible
archived records to active operational use where
permitted by applicable business rules.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Data Archival Objectives
- **Verification Criteria:**
  - Eligible archived records can be restored
    by authorised users.
  - Restoration is subject to applicable data
    integrity and business rule constraints.
  - Restored records become available within
    applicable active operational views.
  - Restoration preserves historical information
    and organisational ownership associations.
  - Records that no longer satisfy restoration
    eligibility conditions cannot be restored.
  - Restoration operations are recorded for
    accountability purposes.

#### DR-ARC-003 - Record Deletion Eligibility

The system shall restrict permanent record deletion
according to applicable business rules, data integrity
constraints and retention obligations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Deletion Objectives
- **Verification Criteria:**
  - Permanent deletion is restricted to
    appropriately authorised operations.
  - Records subject to mandatory retention
    obligations cannot be prematurely deleted.
  - Records subject to applicable preservation
    exceptions remain protected from deletion.
  - Deletion operations do not create invalid
    relationships or unintended orphaned records.
  - Financial records are protected against
    deletion that would compromise transaction
    history or financial reconciliation.
  - Deletion eligibility is evaluated before
    permanent disposal occurs.

#### DR-ARC-004 - Secure Data Disposal

The system shall support secure disposal of
information that is no longer required and
has satisfied applicable retention obligations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Deletion Objectives
- **Verification Criteria:**
  - Eligible information can be permanently
    deleted or appropriately de-identified.
  - Permanently deleted information is no longer
    retrievable through application interfaces
    or active data storage.
  - Associated files and derived data are disposed
    of where required by applicable policies.
  - Backup copies are managed in accordance with
    documented backup retention policies.
  - Recovery procedures prevent disposed information
    from being unintentionally returned to active use.
  - Disposal operations are recorded without
    unnecessarily retaining the disposed information.
  - Disposal preserves the integrity of remaining
    operational and historical records.

### 5.7 Data Auditability

#### DR-AUD-001 - Record Lifecycle Metadata

The system shall maintain appropriate lifecycle
metadata for persistent records to support
historical traceability and operational accountability.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Auditability Objectives
- **Verification Criteria:**
  - Applicable persistent records contain creation
    timestamps.
  - Modifiable records contain their most recent
    modification timestamps.
  - Applicable records identify the user or system
    process responsible for their creation and
    modification.
  - Lifecycle metadata accurately reflects
    corresponding operational events.
  - Lifecycle metadata is protected against
    unauthorised modification.
  - Lifecycle metadata follows applicable temporal
    data representation requirements.

#### DR-AUD-002 - Historical Change Tracking

The system shall maintain historical records of
significant changes to operational, financial
and administrative information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Auditability Objectives
- **Verification Criteria:**
  - Significant auditable operations are documented.
  - Historical change records identify the affected
    entity, operation, responsible actor and timestamp.
  - Previous and resulting attribute values are
    preserved where required for historical traceability.
  - Historical change records retain applicable
    organisational ownership associations.
  - Historical change records are protected against
    unauthorised modification and deletion.
  - Historical change records remain retrievable
    throughout applicable retention periods.
  - Sensitive information is excluded or appropriately
    redacted from historical change records.

#### DR-AUD-003 - Financial Transaction Traceability

The system shall maintain traceable financial
transaction records sufficient to reconstruct
financial activities and verify historical
financial balances.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Auditability Objectives
- **Verification Criteria:**
  - Financial transactions have unique identifiers.
  - Financial transactions identify their applicable
    organisational and operational associations.
  - Financial transactions record their effective
    dates, recording timestamps and responsible actors.
  - Payment allocations remain traceable to their
    originating payments and associated rental charges.
  - Financial adjustments and reversals reference
    their corresponding original transactions.
  - Original financial transaction information
    remains preserved following adjustments.
  - Historical financial balances can be reconstructed
    from applicable transaction records.
  - Financial transaction history is protected
    against unauthorised modification and deletion.

## 6. Technical Requirements

This section defines the technical requirements
and technological constraints governing the
implementation, deployment, integration and
operation of EstateCore.

Technical requirements establish the application
technologies, database capabilities, interface
standards, infrastructure requirements and
deployment environments necessary to support
the system.

These requirements shall support the functional,
non-functional and data requirements established
in Sections 3, 4 and 5.

Technical requirements establish mandatory
technological constraints without prescribing
detailed implementation decisions that are
addressed within subsequent system architecture,
database design and security design documentation.

Technical requirements are documented in accordance
with the requirement conventions established
in Section 2.

### 6.1 Application Requirements

#### TR-APP-001 - Backend Programming Language

The system shall use Python as the primary programming
language for backend application development.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - Backend application logic is implemented in Python.
  - A supported Python version is used.
  - Python runtime requirements are explicitly documented.
  - Backend application dependencies are compatible
    with the selected Python version.
  - The application executes successfully within
    the documented Python runtime environment.

#### TR-APP-002 - Backend Application Framework

The system shall use Django as the primary backend
application framework to support application logic,
data persistence, authentication and administrative
capabilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - The backend application is implemented using Django.
  - A supported Django version is used.
  - Persistent domain entities are managed through
    Django's object-relational mapping capabilities
    where appropriate.
  - Application functionality is organised into
    clearly defined Django applications and modules.
  - Django configuration supports the applicable
    security and operational requirements.
  - The backend application executes successfully
    within the documented runtime environment.

#### TR-APP-003 - REST API Framework

The system shall use Django REST Framework to
implement REST-based application interfaces
for authorised client applications.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - REST API functionality is implemented using
    Django REST Framework.
  - A supported Django REST Framework version is used.
  - API request and response representations are
    managed through appropriate serialisation
    mechanisms.
  - API authentication and authorisation integrate
    with the system's access control mechanisms.
  - API request validation supports applicable
    data validation and business rule requirements.
  - API functionality satisfies the interface
    requirements established in Section 6.3.

#### TR-APP-004 - Frontend Application Technologies

The system shall provide a web-based frontend
application implemented using React and TypeScript
to support interaction with EstateCore's
application functionality.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - The frontend application is implemented using React.
  - Frontend application logic is implemented
    primarily using TypeScript.
  - User interfaces are implemented using reusable
    components where appropriate.
  - The frontend communicates with the backend
    through documented application interfaces.
  - Authoritative business rules and access control
    remain enforced by the backend application.
  - The frontend satisfies applicable accessibility,
    usability and compatibility requirements.
  - Frontend runtime and dependency requirements
    are explicitly documented.
  
### 6.2 Database Requirements

#### TR-DBS-001 - Relational Database Management System

The system shall use PostgreSQL as its primary
relational database management system for the
persistent storage of structured operational,
financial and administrative information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - Structured application data is persistently
    stored within PostgreSQL.
  - A supported PostgreSQL version is used.
  - PostgreSQL is compatible with the selected
    Django version and database dependencies.
  - The database supports applicable relational
    data modelling requirements.
  - The database supports applicable monetary
    and temporal data representation requirements.
  - Database configuration supports applicable
    security, performance and reliability requirements.
  - Database runtime and connection requirements
    are explicitly documented.

#### TR-DBS-002 - Database Constraints and Transaction Support

The system shall utilise PostgreSQL's constraint
enforcement and transactional capabilities to
preserve data integrity and consistency.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - Primary key constraints enforce entity integrity.
  - Foreign key constraints enforce applicable
    referential integrity requirements.
  - Unique constraints enforce applicable
    data uniqueness requirements.
  - Check constraints enforce applicable
    attribute and domain constraints where feasible.
  - Database transactions support atomic execution
    of related data modification operations.
  - Database concurrency control mechanisms
    support applicable consistency requirements.
  - Critical data integrity constraints are enforced
    at the database level where technically feasible.
  - Failed transactions do not leave partially
    committed or inconsistent data.

#### TR-DBS-003 - Database Schema Migration Management

The system shall use Django's database migration
mechanisms to manage database schema creation,
modification and evolution in a controlled and
reproducible manner.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - Database schema changes are represented
    through version-controlled migration files.
  - A new database can be initialised by applying
    the required migration sequence.
  - Existing databases can be migrated to
    supported subsequent schema versions.
  - Migration operations preserve existing data
    unless explicitly authorised changes require
    data modification or removal.
  - Schema and data migrations are verified
    within a non-production environment before
    production deployment.
  - Migration failures are identifiable and
    recoverable through documented procedures.
  - Destructive or irreversible migrations have
    documented recovery procedures.
  - The deployed database schema remains consistent
    with the applicable application version.
  
### 6.3 Interface Requirements

#### TR-IFC-001 - REST API Interface

The system shall expose a REST-based application
programming interface to support communication
between the backend and authorised client applications.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Interface Objectives
- **Verification Criteria:**
  - API resources are exposed through documented
    resource-oriented endpoints.
  - HTTP methods are used according to their
    defined semantics.
  - HTTP status codes accurately represent
    operation outcomes.
  - API requests contain the information necessary
    for their independent processing.
  - Protected endpoints enforce applicable
    authentication and authorisation requirements.
  - Collection endpoints support pagination,
    filtering and ordering where applicable.
  - API conventions are consistently applied
    across functional domains.

#### TR-IFC-002 - Request and Response Representation

The system shall use standardised request and
response representations to ensure consistent
communication between application components.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Interface Objectives
- **Verification Criteria:**
  - Structured API requests and responses use JSON
    as their primary data representation format.
  - Request and response content types accurately
    identify their corresponding representations.
  - File uploads and downloads use appropriate
    HTTP content types and transfer mechanisms.
  - Date, time and monetary values follow documented
    representation conventions.
  - API error responses follow a consistent
    documented structure.
  - Unsupported or malformed request
    representations are rejected.
  - Response representations do not disclose
    unauthorised or unnecessary information.

#### TR-IFC-003 - API Documentation

The system shall maintain a machine-readable
API specification using the OpenAPI standard
to document supported application interfaces.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Interface Objectives
- **Verification Criteria:**
  - A valid OpenAPI specification is maintained
    for the supported REST API.
  - Supported endpoints and HTTP methods are
    documented.
  - Request parameters, request bodies and
    response schemas are documented.
  - Authentication and security requirements
    are documented for applicable endpoints.
  - Supported response status codes and error
    representations are documented.
  - API documentation remains consistent with
    implemented application interfaces.
  - API documentation is accessible to
    authorised developers.

#### TR-IFC-004 - API Version Management

The system shall support controlled versioning
and evolution of application interfaces to
maintain predictable integration behaviour.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Interface Objectives
- **Verification Criteria:**
  - The API versioning strategy is explicitly
    documented.
  - Supported API versions are identifiable
    by client applications.
  - Breaking interface changes are introduced
    through a controlled versioning process.
  - Backward-compatible changes preserve
    existing documented interface behaviour.
  - Deprecated interfaces are identified
    within applicable API documentation.
  - Unsupported API versions produce
    documented error responses.
  - Interface compatibility is verified
    through applicable automated tests.

### 6.4 Infrastructure Requirements

#### TR-INF-001 - Application Containerisation

The system shall support containerised execution
using Docker to provide consistent and reproducible
application runtime environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Infrastructure Objectives
- **Verification Criteria:**
  - Application container images can be built
    using documented container definitions.
  - Application runtime dependencies are included
    within their applicable container environments.
  - Container definitions are maintained within
    version control.
  - Application containers can be initialised
    using documented procedures.
  - Required application services can communicate
    within the containerised environment.
  - Containerised execution satisfies applicable
    security and operational requirements.
  - Application containers can be recreated without
    unintended loss of persistent information.

#### TR-INF-002 - Environment Configuration Management

The system shall support externalised and
environment-specific configuration to enable
consistent application execution across development,
testing and production environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Infrastructure Objectives
- **Verification Criteria:**
  - Environment-specific configuration is separated
    from application source code.
  - Application behaviour can be configured without
    modifying application source code.
  - Required configuration parameters are documented.
  - Missing or invalid mandatory configuration
    values are detected during application
    initialisation or before their required use.
  - Sensitive configuration values are managed
    according to applicable security requirements.
  - Development, testing and production environments
    support independent configuration.
  - Production configuration prevents unintended
    exposure of development-specific functionality.

#### TR-INF-003 - Persistent Infrastructure Resources

The system shall utilise persistent infrastructure
resources to preserve application data independently
of application runtime instances.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Infrastructure Objectives
- **Verification Criteria:**
  - Database information is stored independently
    of ephemeral application runtime instances.
  - Uploaded documents and files, where supported,
    are stored using persistent storage resources.
  - Application restarts and container replacement
    do not cause unintended persistent data loss.
  - Persistent infrastructure resources are
    accessible only to authorised application
    components and administrative operations.
  - Persistent storage resources support applicable
    backup and recovery requirements.
  - Infrastructure storage requirements and
    dependencies are explicitly documented.
  - Persistent resource failures can be identified
    through applicable monitoring mechanisms.

### 6.5 Deployment Requirements

#### TR-DEP-001 - Continuous Integration

The system shall utilise GitHub Actions to support
continuous integration and automated verification
of application source code changes.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Deployment Objectives
- **Verification Criteria:**
  - Continuous integration workflows are maintained
    within version control.
  - Automated verification workflows execute
    following applicable repository events.
  - Workflows execute applicable automated tests,
    code quality checks and build verification.
  - Failed mandatory verification checks prevent
    changes from being merged into protected branches.
  - Workflow execution results are available
    for developer review.
  - Sensitive workflow configuration is managed
    according to applicable security requirements.

#### TR-DEP-002 - Automated Deployment

The system shall support automated and reproducible
deployment of verified application versions
to designated application environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Deployment Objectives
- **Verification Criteria:**
  - Deployment workflows and scripts are maintained
    within version control.
  - Application deployment artefacts are associated
    with identifiable source code versions.
  - Deployment operations utilise verified
    application artefacts.
  - Required database migrations are applied
    through controlled deployment procedures.
  - Deployment operations utilise the applicable
    environment-specific configuration.
  - Deployment outcomes are recorded and available
    for authorised review.
  - Failed deployment operations are identifiable
    and subject to documented recovery procedures.

#### TR-DEP-003 - Deployment Environment Separation

The system shall maintain separate development,
testing and production environments to support
controlled application development, verification
and release operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Deployment Objectives
- **Verification Criteria:**
  - Development, testing and production environments
    are logically separated.
  - Application environments utilise independent
    configuration and credentials.
  - Non-production operations do not unintentionally
    modify production information.
  - Production information is not utilised within
    non-production environments unless appropriately
    authorised and protected.
  - Application versions are verified within
    a non-production environment before release.
  - Production deployment operations are restricted
    to appropriately authorised processes and users.

#### TR-DEP-004 - Deployment Verification and Recovery

The system shall support post-deployment verification
and controlled recovery from unsuccessful application
releases.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Deployment Objectives
- **Verification Criteria:**
  - Deployed application versions are identifiable.
  - Post-deployment verification confirms application
    health and availability of critical functionality.
  - Unsuccessful deployments are detected and recorded.
  - Previously verified application artefacts
    remain available for applicable recovery operations.
  - Documented procedures support application
    rollback or corrective deployment.
  - Recovery procedures account for database schema
    compatibility and migration-related constraints.
  - Deployment recovery preserves applicable
    data integrity and security requirements.
  - Successful recovery is confirmed through
    applicable post-recovery verification.

### 6.6 External Service Requirements

#### TR-EXT-001 - Email Delivery Service

The system shall support integration with an
email delivery service to facilitate essential
account-related and operational communications.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System External Service Objectives
- **Verification Criteria:**
  - The system supports email delivery for
    applicable account recovery operations.
  - The system supports email delivery for
    applicable agency staff invitation operations.
  - Email delivery configuration is managed
    independently of application source code.
  - Email service credentials are protected
    according to applicable security requirements.
  - Email delivery failures are identifiable
    through applicable monitoring mechanisms.
  - Email delivery can be simulated within
    non-production environments.
  - Email communications do not unnecessarily
    disclose sensitive information.

#### TR-EXT-002 - External Service Integration Management

The system shall manage external service integrations
through documented and appropriately isolated
application interfaces to maintain security,
reliability and maintainability.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System External Service Objectives
- **Verification Criteria:**
  - External service dependencies and their
    operational purposes are documented.
  - External service integration logic is separated
    from unrelated domain functionality.
  - External service credentials and configuration
    are managed securely.
  - Communication with external services satisfies
    applicable secure transmission requirements.
  - External service requests use documented
    timeout and failure handling mechanisms.
  - Retry operations do not cause unintended
    duplicate business operations.
  - External service failures do not compromise
    persistent data integrity.
  - External service interactions can be simulated
    or substituted within automated test environments.
  - Information disclosed to external services
    is limited to authorised operational purposes.

#### TR-EXT-003 - Stripe Payment Service Integration

The system shall support integration with Stripe
to facilitate electronic rental payment processing
and associated financial transaction management.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** Derived - System External Service Objectives
- **Verification Criteria:**
  - Electronic rental payments can be initiated
    through Stripe.
  - Payment amounts and currencies are determined
    and validated by the backend application.
  - Stripe payment transactions are associated
    with their corresponding internal financial
    records and organisational environments.
  - Payment outcomes are verified through trusted
    server-side communication mechanisms.
  - Incoming Stripe webhook signatures are verified
    before payment events are processed.
  - Payment initiation and webhook processing
    support applicable idempotency requirements.
  - Duplicate payment notifications do not result
    in duplicate financial transactions.
  - Successful, failed, pending and cancelled
    payment outcomes are handled appropriately.
  - Stripe API credentials and webhook secrets
    are managed securely.
  - Sensitive payment card information is not
    directly stored by EstateCore.
  - Stripe payment transactions can be reconciled
    against corresponding internal financial records.
  - Payment integration supports Stripe's testing
    environment without processing real funds.

## 7. Requirement Verification

Requirement verification establishes the processes
and criteria used to determine whether EstateCore
satisfies its documented system requirements.

All functional, non-functional, data and technical
requirements shall be subject to appropriate
verification activities throughout the system
development lifecycle.

Verification activities shall provide objective
evidence that implemented system functionality,
quality attributes, data characteristics and
technical capabilities satisfy their corresponding
requirements.

The detailed verification procedures, test cases,
testing environments and supporting tools shall
be established within the system test plan.

### 7.1 Verification Methods

Each requirement shall be verified using one or
more appropriate verification methods according
to its nature, complexity and associated risk.

#### 7.1.1 Verification Method Classification

The following verification methods shall be used
to evaluate system requirements.

| Method        | Description                                                                                                                                                       |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Inspection    | Examination of source code, documentation, configuration, system artefacts or other relevant information to determine compliance with specified requirements.     |
| Analysis      | Evaluation of system characteristics, measurements, calculations or collected information to determine whether specified requirements have been satisfied.        |
| Demonstration | Execution of system functionality under defined conditions to demonstrate that expected capabilities and behaviours are available.                                |
| Testing       | Controlled execution of system operations using defined inputs, conditions and expected outcomes to determine whether specified requirements have been satisfied. |

#### 7.1.2 Verification Method Selection

Verification methods shall be selected according
to the following considerations:

- Requirement type and characteristics.
- Defined requirement verification criteria.
- Business importance and requirement priority.
- Associated operational and technical risks.
- Security, privacy and data integrity implications.
- Availability of appropriate verification tools
  and environments.
- Reproducibility of verification outcomes.
- Required verification evidence.

Multiple verification methods may be applied to
an individual requirement where necessary to
provide sufficient evidence of compliance.

#### 7.1.3 Automated and Manual Verification

Verification activities may be performed using
automated or manual procedures.

Automated verification shall be utilised where
practical to support consistent, repeatable and
efficient evaluation of system requirements.

Manual verification shall be utilised where
human judgement, observation or evaluation is
necessary to determine requirement satisfaction.

Requirements associated with critical business
rules, financial integrity, access control and
organisational data isolation shall be supported
by appropriate automated verification wherever
technically feasible.

#### 7.1.4 Verification Evidence

Verification activities shall produce appropriate
evidence to support their recorded outcomes.

Verification evidence may include:

- Automated test execution results.
- Manual verification records.
- Source code and configuration inspection records.
- Performance and scalability measurement results.
- Security assessment results.
- Accessibility and usability evaluation results.
- Database integrity verification results.
- Deployment and recovery verification records.
- Supporting documentation and system artefacts.

Verification evidence shall be identifiable,
reviewable and traceable to its corresponding
requirement identifiers.

### 7.2 Verification Criteria

Each requirement shall define specific verification
criteria that establish the conditions necessary
to demonstrate that the requirement has been
satisfied.

Verification criteria shall provide an objective
basis for evaluating requirement implementation
and determining requirement verification outcomes.

#### 7.2.1 Verification Criteria Characteristics

Verification criteria shall be:

- Specific - clearly identify the condition or
  behaviour being evaluated.
- Measurable - support objective assessment
  wherever applicable.
- Unambiguous - permit consistent interpretation
  of expected outcomes.
- Relevant - directly relate to the corresponding
  requirement.
- Reproducible - support consistent evaluation
  under equivalent verification conditions.
- Achievable - permit verification using appropriate
  tools, environments and procedures.
- Traceable - maintain an identifiable relationship
  with the corresponding requirement.

#### 7.2.2 Verification Coverage

Verification activities shall address applicable
requirement verification criteria, including:

- Expected system behaviour under valid conditions.
- System behaviour under invalid conditions.
- Boundary values and constraint violations.
- Authentication and authorisation conditions.
- Organisational data isolation conditions.
- Concurrent operation conditions.
- Failure and recovery conditions.
- Applicable performance and operational thresholds.
- Applicable security and data integrity constraints.

The extent of verification coverage shall be
determined according to the characteristics and
associated risks of each requirement.

#### 7.2.3 Verification Status Classification

Each requirement shall be assigned a verification
status reflecting its current verification outcome.

| Status         | Description                                                                                                                |
|----------------|----------------------------------------------------------------------------------------------------------------------------|
| Not Verified   | Required verification activities have not yet been completed.                                                              |
| Passed         | All applicable verification criteria have been satisfied and supported by sufficient evidence.                             |
| Failed         | One or more applicable verification criteria have not been satisfied.                                                      |
| Blocked        | Verification cannot be completed due to an unresolved dependency, environmental limitation or other identified impediment. |
| Not Applicable | Verification is not applicable to the evaluated release or configuration, with documented justification.                   |

Verification statuses shall be updated following
applicable verification activities.

Failed and blocked verification outcomes shall
be documented and associated with appropriate
corrective actions or unresolved dependencies.

Requirements classified as Not Applicable shall
include documented justification and shall not
be considered successfully verified.

#### 7.2.4 Requirement Satisfaction

A requirement shall be considered satisfied when:

- All applicable verification criteria have
  been successfully evaluated.
- Appropriate verification methods have
  been completed.
- Sufficient verification evidence is available.
- Verification outcomes are documented.
- No unresolved verification failures remain
  against the requirement.

A requirement shall not be considered satisfied
solely because its associated implementation
activities have been completed.

#### 7.2.5 Release Verification Criteria

An application release shall be evaluated against
the requirements assigned to its corresponding
release classification.

The following conditions shall be satisfied
before a release is considered complete:

- All applicable Must Have requirements assigned
  to the release have achieved a Passed
  verification status.
- Implemented Should Have and Could Have
  requirements have been appropriately verified.
- Deferred or unimplemented requirements are
  explicitly documented.
- No unresolved critical security, financial
  integrity or organisational data isolation
  failures remain.
- Applicable regression verification activities
  have been successfully completed.
- Applicable deployment and recovery verification
  activities have been completed.
- Requirement verification outcomes and supporting
  evidence are documented and reviewable.

Requirements assigned to subsequent releases
shall not prevent completion of an earlier
release unless they represent an unresolved
dependency of that release.

#### 7.2.6 Requirement Reverification

Previously verified requirements shall be subject
to reverification where changes may affect their
continued satisfaction.

Reverification may be required following:

- Requirement modifications.
- Business rule modifications.
- Application functionality changes.
- Database schema changes.
- Application interface changes.
- Security configuration changes.
- Infrastructure or deployment changes.
- External service integration changes.
- Defect resolution.

Reverification activities shall evaluate affected
requirements and applicable dependent requirements
to ensure that previously established system
behaviour remains consistent with the documented
requirements.

Detailed reverification and regression testing
procedures shall be established within the
system test plan.

## 8. Requirement Traceability

Requirement traceability establishes and maintains
identifiable relationships between system requirements
and their associated project sources, business rules,
design artefacts, implementation activities and
verification evidence.

Traceability shall support consistent alignment
between the approved project scope, documented
system requirements and implemented system
functionality throughout the development lifecycle.

Each requirement shall be identifiable and traceable
through its unique requirement identifier established
in Section 2.1.

### 8.1 Traceability Objectives

Requirement traceability shall support the following
objectives:

- Ensure system requirements remain aligned with
  approved project objectives and scope.
- Establish identifiable relationships between
  requirements and their originating sources.
- Support identification of requirement dependencies.
- Maintain alignment between requirements and
  applicable business rules.
- Establish relationships between requirements
  and system design artefacts.
- Support planning and tracking of implementation
  activities.
- Ensure requirements are supported by appropriate
  verification activities and evidence.
- Support evaluation of requirement coverage.
- Facilitate requirement change impact analysis.
- Support identification of missing, duplicated
  or unsupported functionality.
- Maintain accountability throughout the system
  development lifecycle.

### 8.2 Traceability Relationships

Requirement traceability shall support identifiable
relationships between requirements and applicable
project artefacts.

#### 8.2.1 Traceability Artefacts

The following project artefacts may participate
in requirement traceability relationships.

| Artefact              | Traceability Purpose                                                                                      |
|-----------------------|-----------------------------------------------------------------------------------------------------------|
| Project Scope         | Establishes the originating project objectives, functional boundaries and constraints.                    |
| System Requirements   | Defines expected system capabilities, quality attributes, data characteristics and technical constraints. |
| Business Rules        | Defines applicable domain policies, operational constraints and business logic.                           |
| Epics                 | Groups related requirements and development activities into major business capabilities.                  |
| Features              | Represents identifiable system capabilities associated with one or more requirements.                     |
| User Stories          | Represents stakeholder needs and expected outcomes associated with system functionality.                  |
| Domain Model          | Represents domain entities, relationships and conceptual business structures.                             |
| Database Schema       | Represents persistent data structures, relationships and integrity constraints.                           |
| System Architecture   | Represents application components, responsibilities and technical design decisions.                       |
| API Design            | Represents application interfaces and communication contracts.                                            |
| Security Design       | Represents security mechanisms, access control and protective measures.                                   |
| UI/UX Design          | Represents user interfaces, interactions and user experience considerations.                              |
| Implementation Tasks  | Represents development activities necessary to implement system requirements.                             |
| Pull Requests         | Represents identifiable changes associated with implementation activities.                                |
| Test Cases            | Defines procedures and expected outcomes used to verify system requirements.                              |
| Verification Evidence | Provides evidence of requirement verification outcomes.                                                   |

#### 8.2.2 Backward Traceability

Backward traceability shall establish relationships
between system requirements and their originating
sources.

Backward traceability shall support identification of:

- Associated project objectives and scope provisions.
- Applicable stakeholder needs.
- Applicable business rules.
- Referenced standards and external constraints.
- Derived system quality and technical objectives.
- Supporting design decisions where applicable.

Each requirement shall identify its originating
source through the Source attribute established
in Section 2.4.

Derived requirements shall identify their originating
objective, constraint or rationale where applicable.

#### 8.2.3 Forward Traceability

Forward traceability shall establish relationships
between system requirements and the artefacts
associated with their design, implementation
and verification.

Forward traceability shall support identification of:

- Associated epics, features and user stories.
- Applicable system design artefacts.
- Associated implementation tasks.
- Associated source code changes and pull requests.
- Applicable verification methods and test cases.
- Recorded verification outcomes and evidence.

Forward traceability relationships shall be
established progressively as corresponding
project artefacts are developed.

#### 8.2.4 Bidirectional Traceability

Traceability relationships shall support navigation
from requirements to their associated project
artefacts and from project artefacts to their
corresponding requirements.

Traceability relationships may represent
one-to-one, one-to-many or many-to-many
associations according to the characteristics
of the related artefacts.

A requirement may be associated with multiple
design artefacts, implementation activities
and verification procedures.

Similarly, an individual project artefact may
support multiple system requirements.

### 8.3 Requirement Traceability Matrix

A Requirement Traceability Matrix (RTM) shall
be maintained to record and manage identifiable
relationships between system requirements and
their associated project artefacts.

The Requirement Traceability Matrix shall support
evaluation of requirement coverage, implementation
progress and verification status.

#### 8.3.1 Traceability Matrix Attributes

The Requirement Traceability Matrix shall support
the following attributes where applicable.

| Attribute                 | Description                                                             |
|---------------------------|-------------------------------------------------------------------------|
| Requirement Identifier    | Unique identifier of the corresponding system requirement.              |
| Requirement Title         | Descriptive title of the corresponding requirement.                     |
| Source Reference          | Originating project scope provision, objective, standard or constraint. |
| Priority                  | Assigned requirement priority classification.                           |
| Release                   | Assigned requirement release classification.                            |
| Business Rule References  | Identifiers of associated business rules.                               |
| Epic References           | Identifiers of associated epics.                                        |
| Feature References        | Identifiers of associated features.                                     |
| User Story References     | Identifiers of associated user stories.                                 |
| Design References         | References to applicable system design artefacts.                       |
| Implementation References | References to associated implementation activities.                     |
| Verification Method       | Method or methods used to verify the requirement.                       |
| Test Case References      | Identifiers of associated test cases where applicable.                  |
| Verification Status       | Current requirement verification outcome.                               |
| Evidence References       | References to supporting verification evidence.                         |

Traceability attributes shall be populated
progressively as corresponding project artefacts
become available.

Attributes that are not applicable shall be
identified accordingly where necessary.

#### 8.3.2 Traceability Matrix Management

The Requirement Traceability Matrix shall be
maintained as a separate project artefact.

Traceability information may be maintained
through structured documentation, project
management records or other appropriate
traceability mechanisms.

References to project artefacts shall utilise
stable identifiers or identifiable references
where available.

Traceability information shall remain consistent
with the current approved system requirements
and associated project artefacts.

### 8.4 Traceability Maintenance

Requirement traceability shall be maintained
throughout the system development lifecycle.

Traceability relationships shall be established
or reviewed following applicable project
activities, including:

- Creation or modification of system requirements.
- Definition or modification of business rules.
- Creation or modification of epics, features
  and user stories.
- Development or modification of system design
  artefacts.
- Creation or completion of implementation
  activities.
- Development or modification of test cases.
- Execution of requirement verification activities.
- Resolution of identified defects.
- Modification of project scope or release
  classifications.

Requirement identifiers shall remain consistent
throughout associated project artefacts.

Traceability relationships shall be reviewed
periodically to identify:

- Requirements without identifiable sources.
- Requirements without applicable design references.
- Requirements without associated implementation
  activities where required.
- Requirements without appropriate verification
  coverage.
- Project artefacts without identifiable
  requirement associations where required.
- Obsolete or inconsistent traceability references.
- Requirements affected by unresolved dependencies.

Traceability reviews shall consider the current
development stage and release classification
of each requirement.

Incomplete traceability relationships shall not
automatically indicate a defect where the
corresponding project artefacts have not yet
been developed.

### 8.5 Requirement Change Impact Analysis

Proposed requirement modifications shall be
evaluated to determine their potential impact
on associated system requirements and project
artefacts.

Requirement change impact analysis shall consider
applicable impacts on:

- Project objectives and scope.
- Stakeholder needs and operational processes.
- Requirement priorities and release classifications.
- Related and dependent requirements.
- Business rules and domain relationships.
- Database structures and data integrity.
- Application architecture and interfaces.
- Security and privacy controls.
- User interfaces and interactions.
- Implementation activities and project milestones.
- Verification criteria and test cases.
- Previously recorded verification outcomes.
- Infrastructure and deployment requirements.
- External service integrations.

Identified impacts shall be reviewed before
proposed requirement changes are approved
and incorporated into the system requirements
specification.

Affected project artefacts and traceability
relationships shall be updated following
approved requirement changes.

Previously verified requirements shall be
subject to applicable reverification in
accordance with Section 7.2.6.

Requirement changes shall preserve historical
traceability and identifier consistency in
accordance with Section 2.1.
