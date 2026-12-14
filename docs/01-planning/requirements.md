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
| Agency              | A real estate organisation that manages residential rental protfolios through EstateCore.                                                 |
| Organisation        | An independent agency environment within the platform.                                                                                    |
| Multi-tenancy       | An architectural model in which multiple organisations share a platform while maintaining logical isolation of their data and operations. |
| Property            | A residential real estate asset managed by an agency.                                                                                     |
| Rental Unit         | An independently rentable residential space associated with a property.                                                                   |
| Property Owner      | An individual or entity holding an ownership interest in a property.                                                                      |
| Tenant              | An individual associated with a lease as a rental occupant.                                                                               |
| Lease               | An agreement governing the rental of a rental unti for a specified period and defined conditions.                                         |
| Rent Charge         | A financial obligation representing rent payable under a lease.                                                                           |
| Payment Allocation  | The association of a received payment with one or more outstanding financial obligation.                                                  |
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
