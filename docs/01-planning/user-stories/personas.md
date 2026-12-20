# EstateCore - User Roles and Personas

[User Stories](README.md) | [System Requirements](../requirements/README.md) | [Project Scope](../scope.md)

## 1. Purpose

This document defines the primary user roles and personas associated with
EstateCore.

User personas represent the stakeholders who interact with the system and establish
their operational responsibilities, objectives, needs and challenges.

These personas provide a foundation for defining epics, features, user stories, access
control requirements and user interface design decisions.

## 2. Persona Conventions

### 2.1 Persona Identifiers

Each persona shall be assigned a unique identifier using the following format:

`PER-<ROLE>`

Persona identifiers shall remain consistent throughout project documentation and
shall be used when establishing relationships between personas, user stories and
system requirements.

### 2.2 Persona Classification

Personas are classified according to their operational relationship with EstateCore.

| Classification | Description                                                                           |
|----------------|---------------------------------------------------------------------------------------|
| Platform       | Users responsible for administering the EstateCore platform.                          |
| Internal       | Users responsible for agency administration and property management operations.       |
| External       | Stakeholders interacting with an agency through authorised operational relationships. |

### 2.3 Persona Format

Each persona shall document the following information:

- Persona identifier.
- Role and classification.
- Role description.
- Operational responsibilities.
- Goals and objectives.
- Needs and expectations.
- Pain points.
- Typical system interactions.
- Access boundaries.

## 3. User Role Catalogue

| Identifier | User Role              | Classification |
|------------|------------------------|----------------|
| PER-PLA    | Platform Administrator | Platform       |
| PER-AGY    | Agency Administrator   | Internal       |
| PER-MGR    | Property Manager       | Internal       |
| PER-OWN    | Property Owner         | External       |
| PER-TEN    | Tenant                 | External       |
| PER-CON    | Contractor             | External       |

## 4. User Personas

### 4.1 PER-PLA - Platform Administrator

#### Role Description

The Platform Administrator is responsible for the administration, security and
operational oversight of the EstateCore platform.

This persona operates at the platform level rather than within an individual agency.

#### Responsibilities

- Administer registered agency accounts.
- Manage platform-level user accounts and permissions.
- Monitor platform availability and operational health.
- Investigate significant operational and security incidents.
- Manage platform-level configuration.
- Support the resolution of administrative issues.

#### Goals and Objectives

- Maintain a secure and reliable platform.
- Ensure registered agencies can operate independently.
- Prevent unauthorised platform usage.
- Identify and resolve operational issues efficiently.
- Maintain accountability for privileged administrative activities.

#### Needs and Expectations

- Centralised platform administration functionality.
- Visibility into agency and user account status.
- Operational monitoring and diagnostic information.
- Secure administrative access controls.
- Traceable administrative and security events.

#### Pain Points

- Limited visibility into operational failures.
- Difficulty investigating security incidents.
- Inconsistent agency account administration.
- Uncontrolled administrative privileges.
- Insufficient historical records of administrative activities.

#### Typical System Interactions

- View registered agencies.
- Suspend or reactivate agency accounts.
- Administer user accounts.
- Review platform activity and security events.
- Monitor application health.
- Investigate administrative issues.

#### Access Boundaries

Platform Administrators shall operate using explicitly authorised platform-level
permissions.

Platform administration privileges shall not automatically grant unrestricted access
to agency-specific operational information.

### 4.2 PER-AGY - Agency Administrator

#### Role Description

The Agency Administrator is responsible for administering an agency's
organisational environment within EstateCore.

This persona manages agency configuration, staff memberships, permissions and
organisational operations.

#### Responsibilities

- Establish and maintain agency information.
- Manage agency staff memberships.
- Invite and onboard agency staff.
- Assign and manage agency-level roles.
- Revoke access when staff leave the organisation.
- Oversee agency operational activities.
- Review agency-level reports and summaries.

#### Goals and Objectives

- Maintain an organised and efficient agency environment.
- Ensure staff have appropriate access to operational resources.
- Protect agency information from unauthorised access.
- Reduce administrative overhead.
- Maintain visibility into agency performance.

#### Needs and Expectations

- Centralised agency administration functionality.
- Efficient staff invitation and onboarding workflows.
- Flexible role and permission management.
- Accurate organisational information.
- Reliable agency-level reporting.
- Secure organisational data isolation.

#### Pain Points

- Manual staff onboarding and access management.
- Inconsistent assignment of staff responsibilities.
- Difficulty identifying outdated user permissions.
- Fragmented organisational information.
- Limited visibility into agency operations.

#### Typical System Interactions

- Register and configure an agency.
- Update agency information.
- Invite new staff members.
- Assign agency roles.
- Remove agency memberships.
- Review agency operational summaries.

#### Access Boundaries

Agency Administrators shall access organisational resources belonging to agencies
in which they hold appropriate administrative permissions.

Agency-level administrative permissions shall not grant platform-level
administrative privileges or access to unrelated agencies.

### 4.3 PER-MGR - Property Manager

#### Role Description

The Property Manager is responsible for managing residential rental properties and
coordinating day-to-day tenancy, financial and maintenance operations on behalf of
an agency.

#### Responsibilities

- Maintain property and rental unit information.
- Manage property ownership and stakeholder associations.
- Establish and administer tenancies.
- Monitor rental obligations and outstanding balances.
- Record rental payments and allocations.
- Assess and coordinate maintenance requests.
- Communicate with tenants, property owners and contractors.
- Coordinate inspections and compliance activities where supported.

#### Goals and Objectives

- Manage rental portfolios efficiently.
- Maintain accurate property and tenancy records.
- Ensure rental obligations are correctly tracked.
- Resolve maintenance issues promptly.
- Maintain effective stakeholder communication.
- Reduce repetitive administrative work.

#### Needs and Expectations

- Centralised property and tenancy information.
- Clear visibility into rental obligations and payment history.
- Efficient tenancy lifecycle management.
- Structured maintenance workflows.
- Contextual stakeholder communication.
- Accurate operational summaries and notifications.

#### Pain Points

- Fragmented property and tenancy records.
- Manual rental payment reconciliation.
- Difficulty tracking outstanding rental obligations.
- Inconsistent maintenance coordination.
- Repetitive administrative tasks.
- Difficulty retrieving historical operational information.

#### Typical System Interactions

- Register and update properties and rental units.
- Create, commence, renew and terminate tenancies.
- Associate tenants and property owners with relevant records.
- Record and allocate rental payments.
- Review outstanding rental balances.
- Assess maintenance requests.
- Create work orders and assign contractors.
- Communicate with authorised stakeholders.

#### Access Boundaries

Property Managers shall access agency-specific operational resources according to
their assigned roles, permissions and property management responsibilities.

Access to unrelated agencies and unauthorised operational resources shall be
prevented.

### 4.4 PER-OWN - Property Owner

#### Role Description

The Property Owner is an external stakeholder who owns one or more properties
managed by a real estate agency using EstateCore.

This persona requires visibility into the management, occupancy, financial activities
and maintenance of their properties.

#### Responsibilities

- Monitor the management of owned properties.
- Review relevant tenancy and occupancy information.
- Review property-related financial information.
- Monitor maintenance activities.
- Communicate with authorised agency representatives.

#### Goals and Objectives

- Maintain visibility into property performance.
- Understand rental income and outstanding obligations.
- Protect the condition and value of owned properties.
- Remain informed about significant property activities.
- Maintain effective communication with property managers.

#### Needs and Expectations

- Accessible property information.
- Accurate property-related financial summaries.
- Visibility into occupancy and tenancy status.
- Timely maintenance updates.
- Relevant historical records.
- Secure access to ownership-associated information.

#### Pain Points

- Limited visibility into property management activities.
- Delayed communication regarding maintenance issues.
- Difficulty obtaining accurate financial information.
- Inconsistent reporting.
- Dependence on manual communication with agency staff.

#### Typical System Interactions

- View associated properties.
- Review property and occupancy information.
- Review authorised financial summaries.
- Monitor property maintenance activities.
- Communicate with property managers.

#### Access Boundaries

Property Owners shall access only information associated with their authorised
property ownership relationships.

Access to unrelated properties, confidential tenant information and internal agency
administration functionality shall be restricted.

### 4.5 PER-TEN - Tenant

#### Role Description

The Tenant is an external stakeholder associated with a residential tenancy managed
by an agency using EstateCore.

This persona interacts with the system to access tenancy information, monitor rental
obligations and communicate property-related concerns.

#### Responsibilities

- Review applicable tenancy information.
- Monitor rental obligations and payment history.
- Maintain relevant personal information.
- Submit maintenance requests.
- Provide information regarding property-related issues.
- Communicate with authorised agency representatives.

#### Goals and Objectives

- Understand current tenancy obligations.
- Maintain visibility into rental balances.
- Report property maintenance issues efficiently.
- Receive timely updates regarding submitted requests.
- Access relevant tenancy information conveniently.
- Maintain effective communication with the managing agency.

#### Needs and Expectations

- Accessible tenancy information.
- Accurate rental balances and transaction history.
- Simple maintenance request submission.
- Visibility into maintenance request progress.
- Relevant operational notifications.
- Secure handling of personal information.

#### Pain Points

- Uncertainty regarding outstanding rental balances.
- Difficulty accessing tenancy information.
- Delayed responses to maintenance requests.
- Limited visibility into maintenance progress.
- Fragmented communication with agency staff.

#### Typical System Interactions

- View associated tenancy information.
- Review rental obligations.
- Review recorded rental payments.
- Submit maintenance requests.
- Monitor maintenance request status.
- Communicate with property managers.
- Update permitted personal information.

#### Access Boundaries

Tenants shall access only information associated with their authorised tenancy
relationships and personal user accounts.

Access to unrelated tenancies, confidential stakeholder information and internal
agency operations shall be restricted.

### 4.6 PER-CON - Contractor

#### Role Description

The Contractor is an external stakeholder responsible for performing maintenance
and repair work associated with properties managed through EstateCore.

This persona interacts with the system to review assigned maintenance work,
coordinate activities and communicate work progress.

#### Responsibilities

- Review assigned maintenance work orders.
- Assess maintenance requirements.
- Coordinate assigned maintenance activities.
- Perform authorised maintenance and repair work.
- Provide progress updates.
- Record work completion information.
- Submit supporting documentation where applicable.

#### Goals and Objectives

- Receive clear and accurate work instructions.
- Manage assigned maintenance activities efficiently.
- Minimise communication delays.
- Maintain visibility into work order status.
- Provide accurate records of completed work.

#### Needs and Expectations

- Centralised access to assigned work orders.
- Sufficient property and maintenance information.
- Clear maintenance priorities and instructions.
- Efficient progress and completion reporting.
- Access to relevant supporting documentation.
- Effective communication with authorised agency representatives.

#### Pain Points

- Incomplete or unclear maintenance instructions.
- Fragmented communication with property managers.
- Difficulty tracking assigned maintenance work.
- Inconsistent scheduling information.
- Repetitive progress reporting.

#### Typical System Interactions

- View assigned work orders.
- Review maintenance descriptions and supporting information.
- Update work order progress.
- Record work completion details.
- Submit supporting documentation.
- Communicate with authorised property managers.

#### Access Boundaries

Contractors shall access only maintenance-related resources associated with their
authorised work assignments.

Access to unrelated properties, tenancy records, financial information and internal
agency administration functionality shall be restricted.

## 5. Persona Relationships

EstateCore supports operational relationships between platform administrators,
agency staff and external stakeholders.

| Source Persona         | Related Persona      | Relationship                                                     |
|------------------------|----------------------|------------------------------------------------------------------|
| Platform Administrator | Agency Administrator | Platform administration and agency account oversight.            |
| Agency Administrator   | Property Manager     | Staff administration, role assignment and operational oversight. |
| Property Manager       | Property Owner       | Property management and ownership-related communication.         |
| Property Manager       | Tenant               | Tenancy administration and rental-related communication.         |
| Property Manager       | Contractor           | Maintenance coordination and work assignment.                    |
| Tenant                 | Contractor           | Maintenance-related interactions where explicitly authorised.    |

Persona relationships shall not independently grant access permissions. Access shall
be determined through applicable roles, organisational memberships, resource
associations and documented authorisation rules.

## 6. Persona Traceability

User personas shall be referenced throughout subsequent business analysis, system
design and verification activities.

Persona identifiers shall support traceability between:

- Project scope and stakeholder needs.
- Epics and features.
- User stories and acceptance criteria.
- Functional requirements.
- Use cases and use case diagrams.
- Role-based access control definitions.
- User interface design.
- User acceptance testing.

Each user story shall identify the persona or personas benefiting from the described
functionality.

## 7. Persona Maintenance

User personas shall be reviewed and updated when changes to the project scope,
stakeholder responsibilities or system requirements affect existing user roles.

New personas may be introduced where additional stakeholder groups or distinct
operational responsibilities are identified.

Changes to personas shall be evaluated for their impact on existing user stories,
functional requirements, access control definitions and system design
documentation.
