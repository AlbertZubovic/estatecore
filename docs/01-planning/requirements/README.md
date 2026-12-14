# EstateCore - System Requirements Specification

## Document Navigation

| Section                        | Document                                              |
|--------------------------------|-------------------------------------------------------|
| 1. Introduction                | [Introduction](#1-introduction)                       |
| 2. Requirement Conventions     | [Requirement Conventions](#2-requirement-conventions) |
| 3. Functional Requirements     | [Functional Requirements](functional/README.md)       |
| 4. Non-Functional Requirements | [Non-Functional Requirements](non-functional.md)      |
| 5. Data Requirements           | [Data Requirements](data.md)                          |
| 6. Technical Requirements      | [Technical Requirements](technical.md)                |
| 7. Requirement Verification    | [Requirement Verification](verification.md)           |
| 8. Requirement Traceability    | [Requirement Traceability](traceability.md)           |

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
