# EP-MNT - Maintenance and Contractor Management

[User Stories](README.md) | [User Roles and Personas](personas.md) | [Functional Requirements](../requirements/functional/maintenance-management.md)

## 1. Epic Overview

### 1.1 Description

The Maintenance and Contractor Management epic establishes
the capabilities required for real estate agencies to
manage maintenance activities associated with residential
properties and rental units.

This epic encompasses maintenance request submission,
request management, assessment, prioritisation, contractor
management, work order management, contractor assignment,
maintenance scheduling, progress tracking, completion
confirmation and historical maintenance retrieval.

The associated capabilities support coordination between
agency staff, tenants, property owners and contractors
throughout the maintenance lifecycle.

### 1.2 Business Objectives

- Centralise property maintenance information.
- Enable authorised stakeholders to report maintenance
  issues.
- Support consistent maintenance assessment and
  prioritisation.
- Maintain accurate contractor information and agency
  associations.
- Establish traceable maintenance work orders.
- Enable appropriate contractor assignment and
  reassignment.
- Support maintenance scheduling and coordination.
- Provide visibility into maintenance progress.
- Establish accountable maintenance completion processes.
- Preserve historical maintenance information.
- Improve coordination between relevant stakeholders.
- Prevent unauthorised maintenance access and modification.
- Establish a foundation for maintenance reporting and
  contractor invoice management.

### 1.3 Associated Personas

| Persona Identifier | Persona              | Relationship                                                                                     |
|--------------------|----------------------|--------------------------------------------------------------------------------------------------|
| PER-AGY            | Agency Administrator | Oversees agency maintenance operations and contractor associations.                              |
| PER-MGR            | Property Manager     | Assesses maintenance requests, creates work orders, assigns contractors and confirms completion. |
| PER-OWN            | Property Owner       | Requires visibility into maintenance activities associated with owned properties.                |
| PER-TEN            | Tenant               | Reports maintenance issues and monitors relevant maintenance progress.                           |
| PER-CON            | Contractor           | Receives work assignments, coordinates maintenance activities and records work progress.         |

### 1.4 Business Value

This epic enables real estate agencies to coordinate
maintenance activities through a centralised and
traceable operational workflow.

The associated capabilities reduce fragmented maintenance
communication, improve visibility into outstanding
maintenance issues and establish accountability for
maintenance decisions and outcomes.

Historical maintenance records additionally support
property management decisions, operational reporting
and subsequent contractor invoice management.

### 1.5 Scope

The scope of this epic includes:

- Maintenance request submission.
- Maintenance request retrieval and management.
- Maintenance assessment and prioritisation.
- Maintenance approval and rejection.
- Contractor association management.
- Contractor information management.
- Work order creation and management.
- Contractor assignment and reassignment.
- Basic maintenance scheduling.
- Maintenance progress tracking.
- Maintenance completion confirmation.
- Historical maintenance retrieval.

Advanced contractor procurement, automated quotation
comparison, workforce optimisation, route planning and
advanced maintenance scheduling are outside the MVP
scope.

Contractor invoice management is addressed separately
within EP-FIN - Financial Management.

Contextual maintenance communication and operational
notifications are addressed within EP-COM -
Communication and Notifications.

### 1.6 Requirement References

- FR-MNT-001 - Maintenance Request Submission.
- FR-MNT-002 - Maintenance Request Management.
- FR-MNT-003 - Maintenance Assessment and Prioritisation.
- FR-MNT-004 - Contractor Management.
- FR-MNT-005 - Work Order Management.
- FR-MNT-006 - Contractor Assignment.
- FR-MNT-007 - Maintenance Scheduling.
- FR-MNT-008 - Maintenance Progress and Completion Tracking.
- FR-MNT-009 - Maintenance History.

### 1.7 Dependencies

- EP-AGY - Agency and Organisation Management.
- EP-IAM - User and Access Management.
- EP-PRP - Property and Portfolio Management.
- EP-TEN - Tenancy Management.

Maintenance management depends on established agency
environments, authorised user accounts, managed
properties, rental units and relevant stakeholder
associations.

Tenant maintenance access additionally depends on
applicable tenancy associations.

### 1.8 Release Coverage

- **Priority:** Must Have
- **Release:** MVP

Basic maintenance scheduling is classified as Should
Have functionality within the MVP.

## 2. Feature Catalogue

| Feature Identifier | Feature                                   | Priority  | Release |
|--------------------|-------------------------------------------|-----------|---------|
| FT-MNT-001         | Maintenance Request Management            | Must Have | MVP     |
| FT-MNT-002         | Maintenance Assessment and Prioritisation | Must Have | MVP     |
| FT-MNT-003         | Contractor Management                     | Must Have | MVP     |
| FT-MNT-004         | Work Order Management and Scheduling      | Must Have | MVP     |
| FT-MNT-005         | Maintenance Progress and History          | Must Have | MVP     |

## 3. Features and User Stories

### 3.1 FT-MNT-001 - Maintenance Request Management

#### Feature Description

Enables authorised stakeholders to submit maintenance
requests associated with residential properties and
rental units.

This feature additionally enables authorised users
to retrieve maintenance requests and authorised agency
staff to manage permitted request information.

#### Feature Attributes

- **Parent Epic:** EP-MNT
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-001
  - FR-MNT-002
  - FR-IAM-009
  - FR-AGY-009
  - DR-VAL-001
  - DR-ISO-002
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP
  - EP-TEN

#### Business Value

Provides a centralised mechanism for reporting and
managing maintenance issues, reducing the likelihood
of maintenance requests being overlooked or lost
through fragmented communication channels.

#### Associated User Stories

| Identifier | User Story                             | Priority  | Release |
|------------|----------------------------------------|-----------|---------|
| US-MNT-001 | Submit a Maintenance Request           | Must Have | MVP     |
| US-MNT-002 | View Maintenance Requests              | Must Have | MVP     |
| US-MNT-003 | Update Maintenance Request Information | Must Have | MVP     |

#### US-MNT-001 - Submit a Maintenance Request

**User Story**

As a tenant,
I want to submit maintenance requests associated with
my rental property,
so that maintenance issues can be reported to the
responsible property management agency.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-001
- **Persona:** PER-TEN
- **Additional Beneficiaries:** PER-MGR, PER-AGY, PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-001
  - FR-IAM-009
  - FR-AGY-009
  - DR-VAL-001
  - DR-ISO-002
  - DR-AUD-001
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP
  - EP-TEN

**Acceptance Criteria**

**Scenario 1: Successful maintenance request submission**

- **Given** a tenant with an authorised rental unit
  association.
- **When** the tenant submits valid maintenance request
  information.
- **Then** the maintenance request is successfully
  created.
- **And** the request is associated with the relevant
  rental unit and property.

**Scenario 2: Agency staff maintenance request submission**

- **Given** an authorised agency staff member managing
  a residential property.
- **When** the staff member submits a valid maintenance
  request for that property.
- **Then** the maintenance request is successfully
  established.

**Scenario 3: Property-level maintenance request**

- **Given** an authorised user reporting a maintenance
  issue affecting a managed property.
- **When** the user submits a valid property-level
  maintenance request.
- **Then** the request is associated with the relevant
  property.
- **And** a rental unit association is not required
  where the issue is legitimately property-level.

**Scenario 4: Rental unit maintenance request**

- **Given** an authorised user reporting an issue
  affecting a particular rental unit.
- **When** the user submits a valid maintenance request.
- **Then** the request is associated with the relevant
  rental unit.
- **And** the rental unit belongs to the applicable
  property.

**Scenario 5: Required maintenance description**

- **Given** an authorised user submitting a maintenance
  request.
- **When** the request is submitted without a required
  description of the reported issue.
- **Then** the submission is rejected.
- **And** appropriate validation feedback is provided.

**Scenario 6: Maintenance request submission information**

- **Given** a successfully submitted maintenance request.
- **When** an authorised user retrieves its information.
- **Then** the request identifies the reported issue,
  associated property or rental unit, submitting user
  and submission timestamp.

**Scenario 7: Invalid property and rental unit association**

- **Given** a rental unit belonging to a particular
  property.
- **When** a maintenance request is submitted using an
  incompatible property and rental unit association.
- **Then** the submission is rejected.
- **And** no inconsistent maintenance record is created.

**Scenario 8: Invalid maintenance request information**

- **Given** an authorised user.
- **When** incomplete or invalid maintenance request
  information is submitted.
- **Then** the submission is rejected.
- **And** no invalid maintenance request is established.

**Scenario 9: Unauthorised maintenance request submission**

- **Given** a user without an applicable property or
  rental unit association.
- **When** the user attempts to submit a maintenance
  request for that resource.
- **Then** the submission is rejected.
- **And** no unauthorised maintenance record is created.

**Scenario 10: Cross-agency maintenance request submission**

- **Given** a user operating within an authorised
  agency environment.
- **When** the user attempts to establish a maintenance
  request against an unauthorised property belonging
  to another agency.
- **Then** the operation is rejected.
- **And** no cross-agency maintenance relationship is
  established.

#### US-MNT-002 - View Maintenance Requests

**User Story**

As a property manager,
I want to retrieve and filter maintenance requests
associated with my managed properties,
so that I can identify maintenance issues requiring
attention.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-001
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-TEN, PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-002
  - FR-IAM-009
  - FR-AGY-009
  - NFR-PER-004
- **Dependencies:**
  - US-MNT-001
  - EP-IAM

**Acceptance Criteria**

**Scenario 1: Retrieve maintenance requests**

- **Given** an agency containing existing maintenance
  requests.
- **When** an authorised agency staff member retrieves
  maintenance requests.
- **Then** requests within the user's authorised scope
  are returned.

**Scenario 2: Retrieve maintenance request details**

- **Given** an existing maintenance request.
- **When** an authorised user retrieves its details.
- **Then** the permitted maintenance request information
  is available.
- **And** its relevant property or rental unit
  association can be identified.

**Scenario 3: Filter maintenance requests by property**

- **Given** maintenance requests associated with
  multiple properties.
- **When** an authorised user applies a supported
  property filter.
- **Then** only authorised maintenance requests matching
  the selected property are returned.

**Scenario 4: Filter maintenance requests by status**

- **Given** maintenance requests in different lifecycle
  states.
- **When** an authorised user applies a supported
  status filter.
- **Then** only authorised maintenance requests matching
  the selected status are returned.

**Scenario 5: Filter maintenance requests by priority**

- **Given** maintenance requests with different
  assigned priority levels.
- **When** an authorised user applies a supported
  priority filter.
- **Then** only authorised maintenance requests matching
  the selected priority are returned.

**Scenario 6: Tenant maintenance request access**

- **Given** a tenant with an applicable tenancy
  association.
- **When** the tenant retrieves maintenance requests.
- **Then** only maintenance requests permitted by
  the tenant's authorised scope are returned.

**Scenario 7: Property owner maintenance request access**

- **Given** a property owner with an applicable
  ownership association.
- **When** the owner retrieves maintenance information.
- **Then** only maintenance information permitted by
  the owner's authorised scope is disclosed.

**Scenario 8: Empty maintenance request results**

- **Given** an authorised user with no matching
  maintenance requests.
- **When** maintenance requests are retrieved.
- **Then** an empty result is returned.
- **And** the operation completes without an unexpected
  error.

**Scenario 9: Paginated maintenance request retrieval**

- **Given** a maintenance request collection exceeding
  the supported page size.
- **When** an authorised user retrieves the collection.
- **Then** the results are returned according to
  applicable pagination requirements.

**Scenario 10: Unauthorised maintenance request retrieval**

- **Given** a user without access to a particular
  maintenance request.
- **When** the user attempts to retrieve the request.
- **Then** access is denied.
- **And** protected maintenance information is not
  disclosed.

#### US-MNT-003 - Update Maintenance Request Information

**User Story**

As a property manager,
I want to update permitted maintenance request
information,
so that maintenance records remain accurate and
reflect relevant operational information.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-002
  - FR-IAM-009
  - DR-VAL-004
  - DR-AUD-002
- **Dependencies:**
  - US-MNT-001
  - US-MNT-002

**Acceptance Criteria**

**Scenario 1: Successful maintenance request update**

- **Given** an existing maintenance request and an
  authorised agency staff member.
- **When** the staff member submits valid changes to
  permitted request information.
- **Then** the changes are successfully persisted.

**Scenario 2: Retrieve updated maintenance information**

- **Given** a successfully updated maintenance request.
- **When** an authorised user retrieves the request.
- **Then** the updated maintenance information is
  returned.

**Scenario 3: Invalid maintenance request update**

- **Given** an existing maintenance request.
- **When** an authorised staff member submits invalid
  changes.
- **Then** the operation is rejected.
- **And** the existing maintenance information remains
  unchanged.

**Scenario 4: Protected maintenance attributes**

- **Given** an existing maintenance request containing
  protected attributes.
- **When** an operation attempts to modify those
  attributes outside an authorised workflow.
- **Then** the prohibited modification is prevented.

**Scenario 5: Lifecycle-restricted maintenance updates**

- **Given** a maintenance request in a lifecycle state
  that restricts particular modifications.
- **When** a prohibited modification is attempted.
- **Then** the operation is rejected.
- **And** the existing maintenance state remains
  unchanged.

**Scenario 6: Maintenance modification traceability**

- **Given** an existing maintenance request.
- **When** an authorised modification is completed.
- **Then** applicable modification metadata is retained.
- **And** significant historical changes remain
  traceable.

**Scenario 7: Unauthorised maintenance request modification**

- **Given** a user without the required maintenance
  management permissions.
- **When** the user attempts to modify a maintenance
  request.
- **Then** the operation is rejected.
- **And** existing maintenance information remains
  unchanged.

### 3.2 FT-MNT-002 - Maintenance Assessment and Prioritisation

#### Feature Description

Enables authorised agency staff to assess reported
maintenance issues, determine their operational priority
and establish whether further maintenance action is
required.

Assessment decisions and their associated reasons are
retained to support operational accountability.

#### Feature Attributes

- **Parent Epic:** EP-MNT
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-TEN
  - PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-003
  - DR-AUD-002
  - DR-VAL-004
  - NFR-REL-002
- **Dependencies:**
  - FT-MNT-001

#### Business Value

Supports consistent maintenance decision-making and
enables agencies to distinguish urgent maintenance
issues from lower-priority operational activities.

#### Associated User Stories

| Identifier | User Story                                  | Priority  | Release |
|------------|---------------------------------------------|-----------|---------|
| US-MNT-004 | Assess and Prioritise a Maintenance Request | Must Have | MVP     |
| US-MNT-005 | Approve or Reject a Maintenance Request     | Must Have | MVP     |

#### US-MNT-004 - Assess and Prioritise a Maintenance Request

**User Story**

As a property manager,
I want to assess maintenance requests and assign
appropriate priority levels,
so that maintenance issues can be evaluated and
addressed according to their operational importance.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-003
  - DR-VAL-004
  - DR-AUD-002
- **Dependencies:**
  - US-MNT-001
  - US-MNT-002

**Acceptance Criteria**

**Scenario 1: Successful maintenance assessment**

- **Given** an existing maintenance request eligible
  for assessment.
- **When** an authorised agency staff member records
  a valid assessment.
- **Then** the assessment outcome is successfully
  retained.
- **And** the assessment is associated with the
  relevant maintenance request.

**Scenario 2: Assign maintenance priority**

- **Given** a maintenance request requiring
  prioritisation.
- **When** an authorised staff member assigns a
  supported priority level.
- **Then** the selected priority is successfully
  recorded.

**Scenario 3: Modify maintenance priority**

- **Given** a maintenance request with an existing
  priority level.
- **When** an authorised staff member completes a
  permitted priority change.
- **Then** the updated priority is reflected in
  the maintenance request.
- **And** applicable historical changes are retained.

**Scenario 4: Record required maintenance action**

- **Given** a maintenance request undergoing assessment.
- **When** an authorised staff member records the
  required maintenance action.
- **Then** the assessment information identifies the
  determined maintenance action.

**Scenario 5: Invalid maintenance priority**

- **Given** an existing maintenance request.
- **When** an unsupported priority level is submitted.
- **Then** the operation is rejected.
- **And** the existing priority remains unchanged.

**Scenario 6: Assessment traceability**

- **Given** a completed maintenance assessment.
- **When** an authorised user retrieves its information.
- **Then** the assessment outcome, responsible user
  and applicable assessment timestamp are available.

**Scenario 7: Invalid assessment lifecycle state**

- **Given** a maintenance request that is not eligible
  for the attempted assessment operation.
- **When** the assessment operation is attempted.
- **Then** the operation is rejected.
- **And** the existing maintenance state remains
  unchanged.

**Scenario 8: Unauthorised maintenance assessment**

- **Given** a user without the required assessment
  permissions.
- **When** the user attempts to assess or prioritise
  a maintenance request.
- **Then** the operation is rejected.
- **And** existing assessment information remains
  unchanged.

#### US-MNT-005 - Approve or Reject a Maintenance Request

**User Story**

As a property manager,
I want to approve or reject assessed maintenance
requests,
so that appropriate maintenance actions can proceed
and rejected requests have traceable outcomes.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-003
  - FR-MNT-005
  - DR-AUD-002
  - NFR-REL-002
- **Dependencies:**
  - US-MNT-004

**Acceptance Criteria**

**Scenario 1: Approve a maintenance request**

- **Given** an assessed maintenance request eligible
  for approval.
- **When** an authorised agency staff member approves
  the request.
- **Then** the approval decision is recorded.
- **And** the request becomes eligible for applicable
  maintenance work order creation.

**Scenario 2: Reject a maintenance request**

- **Given** an assessed maintenance request eligible
  for rejection.
- **When** an authorised agency staff member rejects
  the request with a valid reason.
- **Then** the rejection decision is recorded.
- **And** the request is not eligible for ordinary
  work order creation.

**Scenario 3: Record assessment decision reason**

- **Given** an eligible maintenance request.
- **When** an authorised approval or rejection decision
  is completed.
- **Then** the associated decision reason is retained.

**Scenario 4: Missing decision reason**

- **Given** a maintenance decision requiring a reason.
- **When** the decision is submitted without its
  required reason.
- **Then** the operation is rejected.
- **And** the existing maintenance state remains
  unchanged.

**Scenario 5: Retrieve maintenance decision**

- **Given** a maintenance request containing a recorded
  approval or rejection decision.
- **When** an authorised user retrieves the decision.
- **Then** the permitted decision information is
  available.

**Scenario 6: Invalid maintenance decision transition**

- **Given** a maintenance request in a lifecycle state
  that does not permit the attempted decision.
- **When** an approval or rejection operation is
  attempted.
- **Then** the operation is rejected.
- **And** the existing maintenance state remains
  unchanged.

**Scenario 7: Concurrent maintenance decisions**

- **Given** a maintenance request eligible for a
  maintenance decision.
- **When** incompatible approval and rejection
  operations are attempted concurrently.
- **Then** the resulting maintenance state remains
  consistent.
- **And** incompatible decisions cannot both become
  effective.

**Scenario 8: Unauthorised maintenance decision**

- **Given** a user without the required maintenance
  decision permissions.
- **When** the user attempts to approve or reject
  a maintenance request.
- **Then** the operation is rejected.
- **And** the existing maintenance decision remains
  unchanged.

### 3.3 FT-MNT-003 - Contractor Management

#### Feature Description

Enables authorised agency staff to establish and
manage associations with contractors available to
undertake property maintenance work.

Contractor associations determine contractor
eligibility within individual agency environments.

#### Feature Attributes

- **Parent Epic:** EP-MNT
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-004
  - FR-IAM-008
  - FR-IAM-009
  - DR-ISO-002
  - DR-RET-002
- **Dependencies:**
  - EP-AGY
  - EP-IAM

#### Business Value

Provides agencies with an organised representation
of available maintenance contractors while ensuring
that contractor eligibility and historical
associations remain traceable.

#### Associated User Stories

| Identifier | User Story                             | Priority  | Release |
|------------|----------------------------------------|-----------|---------|
| US-MNT-006 | Establish a Contractor Association     | Must Have | MVP     |
| US-MNT-007 | View and Update Contractor Information | Must Have | MVP     |
| US-MNT-008 | Manage Contractor Association Status   | Must Have | MVP     |

#### US-MNT-006 - Establish a Contractor Association

**User Story**

As an agency administrator,
I want to establish associations with maintenance
contractors,
so that eligible contractors can undertake maintenance
work for my agency.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-003
- **Persona:** PER-AGY
- **Additional Beneficiaries:** PER-MGR, PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-004
  - FR-IAM-008
  - FR-AGY-009
  - DR-ISO-002
  - DR-INT-003
- **Dependencies:**
  - EP-AGY
  - EP-IAM

**Acceptance Criteria**

**Scenario 1: Establish a contractor association**

- **Given** an authorised agency administrator and
  an eligible contractor.
- **When** a valid contractor association is established.
- **Then** the association is successfully recorded.
- **And** the contractor becomes eligible for applicable
  agency maintenance assignments.

**Scenario 2: Contractor agency association**

- **Given** a successfully established contractor
  association.
- **When** an authorised agency staff member retrieves
  the association.
- **Then** the associated contractor and agency can
  be identified.

**Scenario 3: Contractor associated with multiple agencies**

- **Given** a contractor with an existing association
  to one agency.
- **When** another authorised agency establishes a
  valid independent association with that contractor.
- **Then** the new association can be established.
- **And** the existing agency association remains
  unaffected.
- **And** agency-specific maintenance information
  remains isolated.

**Scenario 4: Duplicate contractor association**

- **Given** an existing active association between
  an agency and a contractor.
- **When** another equivalent active association is
  attempted.
- **Then** the duplicate association is prevented.

**Scenario 5: Invalid contractor association**

- **Given** an authorised agency administrator.
- **When** invalid contractor association information
  is submitted.
- **Then** the operation is rejected.
- **And** no invalid contractor association is created.

**Scenario 6: Unauthorised contractor association**

- **Given** a user without the required contractor
  management permissions.
- **When** the user attempts to establish a contractor
  association.
- **Then** the operation is rejected.

#### US-MNT-007 - View and Update Contractor Information

**User Story**

As a property manager,
I want to retrieve and update permitted contractor
information,
so that accurate contractor information is available
when coordinating maintenance work.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-003
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-004
  - FR-IAM-009
  - DR-VAL-004
  - DR-AUD-002
- **Dependencies:**
  - US-MNT-006

**Acceptance Criteria**

**Scenario 1: Retrieve associated contractors**

- **Given** an agency containing established contractor
  associations.
- **When** an authorised staff member retrieves its
  contractors.
- **Then** contractors within the user's authorised
  agency scope are returned.

**Scenario 2: Retrieve contractor details**

- **Given** an existing contractor association.
- **When** an authorised staff member retrieves its
  details.
- **Then** permitted contractor information and
  association status are available.

**Scenario 3: Update contractor information**

- **Given** an existing contractor association.
- **When** an authorised staff member submits valid
  changes to permitted contractor information.
- **Then** the changes are successfully persisted.

**Scenario 4: Agency-specific contractor information**

- **Given** a contractor associated with multiple
  agencies.
- **When** an authorised staff member modifies
  agency-specific contractor information.
- **Then** only the permitted agency-specific
  information is modified.
- **And** unrelated agency information remains
  unchanged.

**Scenario 5: Invalid contractor information update**

- **Given** an existing contractor association.
- **When** invalid contractor information is submitted.
- **Then** the operation is rejected.
- **And** existing contractor information remains
  unchanged.

**Scenario 6: Unauthorised contractor information access**

- **Given** a user without access to particular
  contractor information.
- **When** the user attempts to retrieve or modify
  that information.
- **Then** the operation is rejected.
- **And** protected contractor information is not
  disclosed or modified.

#### US-MNT-008 - Manage Contractor Association Status

**User Story**

As an agency administrator,
I want to manage the active status of contractor
associations,
so that only eligible contractors can receive new
maintenance assignments.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-003
- **Persona:** PER-AGY
- **Additional Beneficiaries:** PER-MGR
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-004
  - FR-MNT-006
  - DR-RET-002
  - DR-AUD-002
- **Dependencies:**
  - US-MNT-006
  - US-MNT-007

**Acceptance Criteria**

**Scenario 1: Deactivate a contractor association**

- **Given** an active contractor association eligible
  for deactivation.
- **When** an authorised agency administrator deactivates
  the association.
- **Then** the association becomes inactive.

**Scenario 2: Prevent new assignments to inactive contractors**

- **Given** an inactive contractor association.
- **When** a new maintenance assignment is attempted
  using that association.
- **Then** the assignment is rejected.

**Scenario 3: Historical contractor association preservation**

- **Given** a contractor association containing
  historical maintenance activity.
- **When** the association is deactivated.
- **Then** historical contractor and maintenance
  relationships remain retained.

**Scenario 4: Existing work order handling**

- **Given** a contractor association containing
  outstanding work order assignments.
- **When** deactivation is attempted.
- **Then** the operation follows the applicable
  contractor deactivation rules.
- **And** outstanding work orders are not silently
  deleted or left in an inconsistent state.

**Scenario 5: Reactivate a contractor association**

- **Given** an inactive contractor association eligible
  for reactivation.
- **When** an authorised agency administrator completes
  a valid reactivation.
- **Then** the association becomes active.
- **And** the contractor becomes eligible for new
  assignments subject to applicable constraints.

**Scenario 6: Independent agency association status**

- **Given** a contractor associated with multiple
  agencies.
- **When** one agency deactivates its contractor
  association.
- **Then** unrelated agency associations remain
  unaffected.

**Scenario 7: Unauthorised contractor status modification**

- **Given** a user without the required contractor
  management permissions.
- **When** the user attempts to modify a contractor
  association's status.
- **Then** the operation is rejected.
- **And** the existing association status remains
  unchanged.

### 3.4 FT-MNT-004 - Work Order Management and Scheduling

#### Feature Description

Enables authorised agency staff to create and manage
work orders associated with approved maintenance
requests.

This feature additionally supports contractor assignment,
reassignment and basic maintenance scheduling.

A maintenance request represents a reported maintenance
issue, while a work order represents the defined work
required to address an approved maintenance issue.

#### Feature Attributes

- **Parent Epic:** EP-MNT
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-CON
  - PER-TEN
  - PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-005
  - FR-MNT-006
  - FR-MNT-007
  - DR-ISO-002
  - DR-INT-004
  - NFR-REL-001
- **Dependencies:**
  - FT-MNT-001
  - FT-MNT-002
  - FT-MNT-003

#### Business Value

Transforms approved maintenance requests into
actionable work assignments and provides a consistent
mechanism for coordinating maintenance activities
with eligible contractors.

#### Associated User Stories

| Identifier | User Story                       | Priority    | Release |
|------------|----------------------------------|-------------|---------|
| US-MNT-009 | Create and Manage a Work Order   | Must Have   | MVP     |
| US-MNT-010 | Assign and Reassign a Contractor | Must Have   | MVP     |
| US-MNT-011 | View Assigned Work Orders        | Must Have   | MVP     |
| US-MNT-012 | Schedule Maintenance Work        | Should Have | MVP     |

#### US-MNT-009 - Create and Manage a Work Order

**User Story**

As a property manager,
I want to create and manage work orders associated
with approved maintenance requests,
so that the maintenance work required to resolve
reported issues can be clearly defined.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-004
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-005
  - FR-MNT-003
  - DR-INT-004
  - DR-ISO-002
  - DR-AUD-001
  - NFR-REL-001
- **Dependencies:**
  - US-MNT-005

**Acceptance Criteria**

**Scenario 1: Successful work order creation**

- **Given** an approved maintenance request eligible
  for work order creation.
- **When** an authorised agency staff member submits
  valid work order information.
- **Then** the work order is successfully created.
- **And** the work order is associated with the
  originating maintenance request.

**Scenario 2: Required maintenance work information**

- **Given** an authorised staff member creating a
  work order.
- **When** valid work order information is submitted.
- **Then** the work order contains a description of
  the required maintenance work.

**Scenario 3: Work order property context**

- **Given** an approved maintenance request associated
  with a property or rental unit.
- **When** a work order is created for the request.
- **Then** the work order retains a consistent
  relationship to the relevant property or rental unit.

**Scenario 4: Work order creation for a rejected request**

- **Given** a rejected maintenance request.
- **When** work order creation is attempted for that
  request.
- **Then** the operation is rejected.
- **And** no invalid work order is created.

**Scenario 5: Work order creation for an unapproved request**

- **Given** a maintenance request that has not received
  the required approval.
- **When** ordinary work order creation is attempted.
- **Then** the operation is rejected.
- **And** no unauthorised work order is established.

**Scenario 6: Retrieve work order information**

- **Given** an existing work order.
- **When** an authorised user retrieves its information.
- **Then** the permitted work order details and
  originating maintenance request association are
  available.

**Scenario 7: Update work order information**

- **Given** an existing work order eligible for
  modification.
- **When** an authorised staff member submits valid
  changes to permitted work order information.
- **Then** the changes are successfully persisted.

**Scenario 8: Invalid work order modification**

- **Given** an existing work order.
- **When** an invalid or lifecycle-prohibited
  modification is attempted.
- **Then** the operation is rejected.
- **And** existing work order information remains
  unchanged.

**Scenario 9: Work order cancellation**

- **Given** a work order eligible for cancellation.
- **When** an authorised staff member completes a
  valid cancellation.
- **Then** the work order is recorded as cancelled.
- **And** the cancellation outcome remains traceable.
- **And** the historical work order is retained.

**Scenario 10: Cross-agency work order creation**

- **Given** a maintenance request belonging to an
  unauthorised agency.
- **When** a user attempts to establish a work order
  against that request.
- **Then** the operation is rejected.
- **And** no cross-agency work order relationship
  is established.

**Scenario 11: Unauthorised work order management**

- **Given** a user without the required work order
  management permissions.
- **When** the user attempts to create, modify or
  cancel a work order.
- **Then** the operation is rejected.
- **And** existing maintenance records remain unchanged.

#### US-MNT-010 - Assign and Reassign a Contractor

**User Story**

As a property manager,
I want to assign and reassign eligible contractors
to maintenance work orders,
so that maintenance work can be undertaken by
appropriate contractors.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-004
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-006
  - FR-MNT-004
  - FR-IAM-009
  - DR-ISO-002
  - DR-AUD-002
  - NFR-REL-001
  - NFR-REL-002
- **Dependencies:**
  - US-MNT-006
  - US-MNT-008
  - US-MNT-009

**Acceptance Criteria**

**Scenario 1: Successful contractor assignment**

- **Given** an existing work order and an eligible
  contractor associated with the relevant agency.
- **When** an authorised staff member assigns the
  contractor to the work order.
- **Then** the contractor assignment is successfully
  established.

**Scenario 2: Contractor access following assignment**

- **Given** a successfully established contractor
  assignment.
- **When** the assigned contractor retrieves the
  relevant work order.
- **Then** permitted work order information is
  available.

**Scenario 3: Contractor reassignment**

- **Given** a work order containing an existing
  contractor assignment eligible for reassignment.
- **When** an authorised staff member assigns an
  eligible replacement contractor.
- **Then** the effective contractor assignment is
  updated.
- **And** the replacement contractor receives
  applicable work order access.

**Scenario 4: Previous contractor access following reassignment**

- **Given** a contractor whose active work order
  assignment has been replaced.
- **When** the previous contractor attempts to
  perform an operation requiring an active assignment.
- **Then** the operation is rejected.
- **And** any retained historical access is restricted
  according to applicable access rules.

**Scenario 5: Contractor assignment history**

- **Given** a work order containing previous contractor
  assignments.
- **When** an authorised user retrieves its assignment
  history.
- **Then** retained historical assignments remain
  traceable.

**Scenario 6: Inactive contractor assignment**

- **Given** a contractor with an inactive association
  to the relevant agency.
- **When** a new work order assignment is attempted.
- **Then** the assignment is rejected.

**Scenario 7: Contractor without an agency association**

- **Given** a contractor without an eligible
  association to the work order's agency.
- **When** an assignment is attempted.
- **Then** the assignment is rejected.
- **And** no unauthorised contractor relationship
  is established.

**Scenario 8: Assignment to an ineligible work order**

- **Given** a work order in a lifecycle state that
  prohibits new contractor assignments.
- **When** a contractor assignment is attempted.
- **Then** the operation is rejected.
- **And** the existing work order state remains
  unchanged.

**Scenario 9: Duplicate contractor assignment**

- **Given** an existing effective contractor assignment.
- **When** an equivalent assignment is attempted.
- **Then** no invalid duplicate assignment is created.

**Scenario 10: Concurrent contractor assignment changes**

- **Given** an existing work order.
- **When** incompatible contractor assignment changes
  are attempted concurrently.
- **Then** the resulting contractor assignments
  satisfy applicable assignment constraints.
- **And** inconsistent assignment states are prevented.

**Scenario 11: Contractor assignment transaction failure**

- **Given** a contractor assignment operation affecting
  multiple related records.
- **When** a failure occurs before the transaction
  completes.
- **Then** incomplete assignment changes are not
  persisted.
- **And** applicable access permissions remain
  consistent with the effective assignment.

**Scenario 12: Unauthorised contractor assignment**

- **Given** a user without the required contractor
  assignment permissions.
- **When** the user attempts to assign or reassign
  a contractor.
- **Then** the operation is rejected.
- **And** existing contractor assignments remain
  unchanged.

#### US-MNT-011 - View Assigned Work Orders

**User Story**

As a contractor,
I want to retrieve work orders assigned to me,
so that I can understand the maintenance work
I am responsible for undertaking.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-004
- **Persona:** PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-006
  - FR-MNT-005
  - FR-IAM-009
  - FR-AGY-009
- **Dependencies:**
  - US-MNT-009
  - US-MNT-010

**Acceptance Criteria**

**Scenario 1: Retrieve assigned work orders**

- **Given** a contractor with active work order
  assignments.
- **When** the contractor retrieves assigned work
  orders.
- **Then** work orders within the contractor's
  authorised scope are returned.

**Scenario 2: Retrieve assigned work order details**

- **Given** a contractor assigned to a particular
  work order.
- **When** the contractor retrieves its details.
- **Then** the permitted maintenance work description,
  relevant property context and applicable work
  information are available.

**Scenario 3: Contractor access boundaries**

- **Given** a contractor assigned to a maintenance
  work order.
- **When** the contractor retrieves its associated
  property information.
- **Then** only information necessary and authorised
  for the maintenance assignment is disclosed.
- **And** unrelated tenancy, financial and internal
  agency information is not disclosed.

**Scenario 4: Contractor assignments across agencies**

- **Given** a contractor with authorised work order
  assignments across multiple agencies.
- **When** the contractor retrieves assigned work
  orders.
- **Then** only work orders covered by applicable
  contractor assignments are returned.
- **And** unrelated agency records remain isolated.

**Scenario 5: Contractor without work order assignments**

- **Given** a contractor without accessible work
  order assignments.
- **When** the contractor retrieves assigned work
  orders.
- **Then** an empty result is returned.

**Scenario 6: Unassigned work order retrieval**

- **Given** a contractor without an authorised
  association to a particular work order.
- **When** the contractor attempts to retrieve the
  work order.
- **Then** access is denied.
- **And** protected maintenance information is not
  disclosed.

#### US-MNT-012 - Schedule Maintenance Work

**User Story**

As a property manager,
I want to coordinate scheduled maintenance activities
with assigned contractors,
so that maintenance work can be organised and
undertaken at appropriate times.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-004
- **Persona:** PER-MGR
- **Additional Beneficiaries:** PER-AGY, PER-CON, PER-TEN
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-007
  - FR-MNT-006
  - DR-STO-004
  - DR-VAL-004
  - DR-AUD-002
- **Dependencies:**
  - US-MNT-009
  - US-MNT-010
  - US-MNT-011

**Acceptance Criteria**

**Scenario 1: Establish a maintenance schedule**

- **Given** an existing work order eligible for
  maintenance scheduling.
- **When** an authorised user submits valid scheduling
  information.
- **Then** the maintenance schedule is successfully
  recorded.
- **And** the schedule is associated with the relevant
  work order.

**Scenario 2: Retrieve maintenance schedule**

- **Given** a work order containing scheduled
  maintenance information.
- **When** an authorised user retrieves its schedule.
- **Then** the applicable scheduled maintenance
  information is available.

**Scenario 3: Contractor maintenance schedule access**

- **Given** a contractor assigned to a scheduled
  work order.
- **When** the contractor retrieves its schedule.
- **Then** the applicable maintenance scheduling
  information is available.

**Scenario 4: Update maintenance schedule**

- **Given** an existing maintenance schedule eligible
  for modification.
- **When** an authorised user submits valid scheduling
  changes.
- **Then** the updated schedule is successfully
  persisted.

**Scenario 5: Contractor scheduling coordination**

- **Given** an assigned contractor with applicable
  scheduling permissions.
- **When** the contractor completes a permitted
  scheduling operation.
- **Then** the scheduling information is recorded
  according to the applicable coordination rules.

**Scenario 6: Invalid maintenance scheduling information**

- **Given** an existing maintenance work order.
- **When** invalid scheduling information is submitted.
- **Then** the operation is rejected.
- **And** existing scheduling information remains
  unchanged.

**Scenario 7: Invalid scheduling lifecycle state**

- **Given** a work order in a lifecycle state that
  prohibits maintenance scheduling.
- **When** a scheduling operation is attempted.
- **Then** the operation is rejected.

**Scenario 8: Maintenance scheduling history**

- **Given** an existing maintenance schedule.
- **When** a permitted scheduling change is completed.
- **Then** applicable historical scheduling changes
  remain traceable.

**Scenario 9: Unauthorised maintenance scheduling**

- **Given** a user without applicable scheduling
  permissions or work order access.
- **When** the user attempts to establish or modify
  a maintenance schedule.
- **Then** the operation is rejected.
- **And** existing scheduling information remains
  unchanged.

### 3.5 FT-MNT-005 - Maintenance Progress and History

#### Feature Description

Enables authorised agency staff and assigned contractors
to record maintenance progress and track maintenance
request and work order lifecycle states.

This feature additionally supports maintenance
completion confirmation and historical maintenance
record retrieval.

#### Feature Attributes

- **Parent Epic:** EP-MNT
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-CON
  - PER-TEN
  - PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-008
  - FR-MNT-009
  - DR-RET-002
  - DR-AUD-002
  - NFR-REL-001
  - NFR-REL-002
- **Dependencies:**
  - FT-MNT-001
  - FT-MNT-002
  - FT-MNT-004

#### Business Value

Provides stakeholders with visibility into maintenance
progress and outcomes while preserving historical
maintenance activity for operational accountability
and subsequent reporting.

#### Associated User Stories

| Identifier | User Story                     | Priority  | Release |
|------------|--------------------------------|-----------|---------|
| US-MNT-013 | Record Maintenance Progress    | Must Have | MVP     |
| US-MNT-014 | View Maintenance Status        | Must Have | MVP     |
| US-MNT-015 | Confirm Maintenance Completion | Must Have | MVP     |
| US-MNT-016 | View Maintenance History       | Must Have | MVP     |

#### US-MNT-013 - Record Maintenance Progress

**User Story**

As a contractor,
I want to record progress updates for maintenance
work assigned to me,
so that the responsible agency can monitor the
progress of maintenance activities.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-005
- **Persona:** PER-CON
- **Additional Beneficiaries:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-008
  - FR-MNT-006
  - DR-AUD-002
  - DR-VAL-004
  - NFR-REL-002
- **Dependencies:**
  - US-MNT-009
  - US-MNT-010
  - US-MNT-011

**Acceptance Criteria**

**Scenario 1: Record maintenance progress**

- **Given** a contractor assigned to an eligible
  maintenance work order.
- **When** the contractor submits a valid maintenance
  progress update.
- **Then** the progress update is successfully recorded.
- **And** the update is associated with the relevant
  work order.

**Scenario 2: Agency staff progress update**

- **Given** an authorised agency staff member and
  an eligible work order.
- **When** the staff member submits a valid maintenance
  progress update.
- **Then** the progress update is successfully recorded.

**Scenario 3: Record a valid work order status transition**

- **Given** a work order in a lifecycle state that
  permits a particular progress transition.
- **When** an authorised user performs that transition.
- **Then** the work order's effective status is updated.

**Scenario 4: Progress update traceability**

- **Given** a successfully recorded maintenance
  progress update.
- **When** an authorised user retrieves its information.
- **Then** the update identifies its author, applicable
  timestamp and associated work order.

**Scenario 5: Report maintenance work completion**

- **Given** an assigned contractor who has completed
  the required maintenance work.
- **When** the contractor submits a valid completion
  report.
- **Then** the reported completion information is
  retained.
- **And** the work order becomes eligible for applicable
  agency completion confirmation.

**Scenario 6: Invalid lifecycle transition**

- **Given** a work order in a particular lifecycle
  state.
- **When** a prohibited progress transition is attempted.
- **Then** the operation is rejected.
- **And** the existing work order status remains
  unchanged.

**Scenario 7: Progress update for a concluded work order**

- **Given** a completed or cancelled work order.
- **When** an ordinary progress operation prohibited
  by its lifecycle state is attempted.
- **Then** the operation is rejected.
- **And** historical maintenance information remains
  unchanged.

**Scenario 8: Concurrent maintenance progress updates**

- **Given** an existing maintenance work order.
- **When** incompatible lifecycle updates are attempted
  concurrently.
- **Then** the resulting work order state remains
  consistent.
- **And** invalid lifecycle transitions are prevented.

**Scenario 9: Progress update following contractor reassignment**

- **Given** a contractor whose active assignment to
  a work order has ended.
- **When** the contractor attempts to record a progress
  update requiring an active assignment.
- **Then** the operation is rejected.

**Scenario 10: Unauthorised maintenance progress update**

- **Given** a user without the required progress
  management permissions.
- **When** the user attempts to record maintenance
  progress.
- **Then** the operation is rejected.
- **And** existing maintenance information remains
  unchanged.

#### US-MNT-014 - View Maintenance Status

**User Story**

As a tenant,
I want to view the current status of maintenance
requests associated with my tenancy,
so that I can understand how reported maintenance
issues are progressing.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-005
- **Persona:** PER-TEN
- **Additional Beneficiaries:** PER-MGR, PER-AGY,
  PER-OWN, PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-008
  - FR-MNT-002
  - FR-IAM-009
- **Dependencies:**
  - US-MNT-002
  - US-MNT-005
  - US-MNT-009
  - US-MNT-013

**Acceptance Criteria**

**Scenario 1: Retrieve maintenance request status**

- **Given** an existing maintenance request.
- **When** an authorised user retrieves its current
  status.
- **Then** the effective maintenance request status
  is available.

**Scenario 2: Retrieve work order status**

- **Given** an existing maintenance work order.
- **When** an authorised user retrieves its current
  status.
- **Then** the effective work order status is available.

**Scenario 3: Status following maintenance assessment**

- **Given** a maintenance request containing a completed
  assessment decision.
- **When** an authorised user retrieves its current
  status.
- **Then** the status reflects the applicable
  assessment outcome.

**Scenario 4: Status following maintenance progress**

- **Given** a work order containing a successfully
  completed lifecycle transition.
- **When** an authorised user retrieves its current
  status.
- **Then** the status reflects the effective lifecycle
  transition.

**Scenario 5: Maintenance request and work order consistency**

- **Given** a maintenance request containing associated
  work orders.
- **When** the maintenance request's effective status
  is evaluated.
- **Then** its status remains consistent with the
  applicable request and work order lifecycle rules.

**Scenario 6: Tenant maintenance progress visibility**

- **Given** a tenant with an authorised maintenance
  request association.
- **When** the tenant retrieves maintenance progress.
- **Then** permitted maintenance status information
  is available.
- **And** restricted internal assessment or contractor
  information is not disclosed.

**Scenario 7: Property owner maintenance progress visibility**

- **Given** a property owner with an applicable
  ownership association.
- **When** the owner retrieves maintenance statuses.
- **Then** only maintenance status information permitted
  by the owner's authorised scope is returned.

**Scenario 8: Unauthorised maintenance status retrieval**

- **Given** a user without access to a particular
  maintenance request or work order.
- **When** the user attempts to retrieve its status.
- **Then** access is denied.
- **And** protected maintenance information is not
  disclosed.

#### US-MNT-015 - Confirm Maintenance Completion

**User Story**

As a property manager,
I want to confirm the completion of maintenance work,
so that maintenance activities can be formally
concluded and their outcomes accurately retained.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-005
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-TEN, PER-OWN, PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-008
  - DR-AUD-002
  - DR-RET-002
  - NFR-REL-001
  - NFR-REL-002
  - NFR-REL-003
- **Dependencies:**
  - US-MNT-009
  - US-MNT-013

**Acceptance Criteria**

**Scenario 1: Confirm work order completion**

- **Given** a maintenance work order eligible for
  completion confirmation.
- **When** an authorised agency staff member confirms
  its completion.
- **Then** the work order is recorded as completed.
- **And** the completion outcome is retained.

**Scenario 2: Record maintenance completion information**

- **Given** an eligible maintenance work order.
- **When** an authorised completion confirmation is
  successfully completed.
- **Then** the completion date, completion outcome
  and confirming user are retained.

**Scenario 3: Maintenance request completion**

- **Given** a maintenance request whose applicable
  completion conditions have been satisfied.
- **When** its lifecycle state is evaluated following
  work completion.
- **Then** the request can be concluded according to
  the applicable maintenance completion rules.

**Scenario 4: Outstanding maintenance work**

- **Given** a maintenance request containing outstanding
  work required for its resolution.
- **When** maintenance request completion is attempted.
- **Then** the request is not incorrectly recorded
  as completed.
- **And** outstanding maintenance work remains
  represented.

**Scenario 5: Maintenance work requiring further action**

- **Given** a contractor completion report that does
  not satisfy the applicable completion conditions.
- **When** an authorised staff member reviews the
  reported outcome.
- **Then** the work order remains eligible for
  appropriate further maintenance action.
- **And** the assessment outcome is retained.

**Scenario 6: Invalid completion transition**

- **Given** a work order in a lifecycle state that
  prohibits completion.
- **When** completion confirmation is attempted.
- **Then** the operation is rejected.
- **And** the existing maintenance state remains
  unchanged.

**Scenario 7: Repeated completion confirmation**

- **Given** a work order that has already been
  successfully completed.
- **When** the same logical completion operation is
  retried.
- **Then** no duplicate effective completion event
  is established.
- **And** the original completion information remains
  consistent.

**Scenario 8: Completion transaction failure**

- **Given** a maintenance completion operation affecting
  multiple related maintenance records.
- **When** a failure occurs before the transaction
  completes.
- **Then** incomplete completion changes are not
  persisted.
- **And** related maintenance states remain consistent.

**Scenario 9: Contractor completion confirmation restriction**

- **Given** an assigned contractor without agency
  completion confirmation permissions.
- **When** the contractor attempts to perform final
  agency completion confirmation.
- **Then** the operation is rejected.
- **And** the contractor may only perform permitted
  progress and completion reporting operations.

**Scenario 10: Unauthorised maintenance completion**

- **Given** a user without the required maintenance
  completion permissions.
- **When** the user attempts to confirm maintenance
  completion.
- **Then** the operation is rejected.
- **And** existing maintenance information remains
  unchanged.

#### US-MNT-016 - View Maintenance History

**User Story**

As a property manager,
I want to retrieve historical maintenance requests,
work orders and associated maintenance activities,
so that previous maintenance issues, decisions and
outcomes can be reviewed.

**Attributes**

- **Parent Epic:** EP-MNT
- **Parent Feature:** FT-MNT-005
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-OWN, PER-TEN, PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-MNT-009
  - FR-MNT-008
  - DR-RET-002
  - DR-AUD-002
  - FR-IAM-009
- **Dependencies:**
  - US-MNT-001
  - US-MNT-005
  - US-MNT-009
  - US-MNT-010
  - US-MNT-013
  - US-MNT-015

**Acceptance Criteria**

**Scenario 1: Retrieve property maintenance history**

- **Given** a property containing historical maintenance
  records.
- **When** an authorised user retrieves its maintenance
  history.
- **Then** applicable historical maintenance records
  are returned.

**Scenario 2: Retrieve rental unit maintenance history**

- **Given** a rental unit containing historical
  maintenance records.
- **When** an authorised user retrieves its maintenance
  history.
- **Then** applicable records associated with the
  rental unit are returned.

**Scenario 3: Retrieve historical work orders**

- **Given** a maintenance request containing historical
  work orders.
- **When** an authorised user retrieves its maintenance
  history.
- **Then** applicable historical work orders remain
  accessible.

**Scenario 4: Completed maintenance record preservation**

- **Given** a successfully completed maintenance
  request or work order.
- **When** an authorised user retrieves historical
  maintenance information.
- **Then** the completed maintenance record remains
  available.
- **And** its applicable completion information is
  retained.

**Scenario 5: Cancelled maintenance record preservation**

- **Given** a cancelled maintenance request or
  work order.
- **When** an authorised user retrieves maintenance
  history.
- **Then** the cancelled record remains available.
- **And** its applicable cancellation outcome is
  retained.

**Scenario 6: Historical maintenance assessment retrieval**

- **Given** a maintenance request containing previous
  assessment decisions.
- **When** an authorised user retrieves its assessment
  history.
- **Then** retained assessment decisions and associated
  reasons remain traceable.

**Scenario 7: Historical contractor assignment retrieval**

- **Given** a work order containing previous contractor
  assignments.
- **When** an authorised user retrieves its maintenance
  history.
- **Then** retained contractor assignment information
  remains traceable.

**Scenario 8: Maintenance history following tenancy termination**

- **Given** a rental unit containing maintenance
  records associated with a concluded tenancy.
- **When** an authorised agency staff member retrieves
  its maintenance history.
- **Then** retained maintenance records remain
  accessible.
- **And** tenancy termination does not automatically
  remove historical maintenance information.

**Scenario 9: Maintenance history following property archival**

- **Given** an archived property containing retained
  maintenance records.
- **When** an authorised user retrieves its historical
  maintenance information.
- **Then** retained maintenance records remain
  accessible according to applicable archival rules.

**Scenario 10: Empty maintenance history**

- **Given** a property or rental unit without
  historical maintenance records.
- **When** an authorised user retrieves its maintenance
  history.
- **Then** an empty result is returned.
- **And** the operation completes without an unexpected
  error.

**Scenario 11: Unauthorised maintenance history retrieval**

- **Given** a user without access to particular
  historical maintenance information.
- **When** the user attempts to retrieve that
  information.
- **Then** access is denied.
- **And** protected maintenance information is not
  disclosed.

## 4. Requirement Traceability

The following table establishes traceability between
maintenance management functional requirements,
features and user stories.

| Requirement | Feature    | User Stories                       | Priority    | Release |
|-------------|------------|------------------------------------|-------------|---------|
| FR-MNT-001  | FT-MNT-001 | US-MNT-001                         | Must Have   | MVP     |
| FR-MNT-002  | FT-MNT-001 | US-MNT-002, US-MNT-003             | Must Have   | MVP     |
| FR-MNT-003  | FT-MNT-002 | US-MNT-004, US-MNT-005             | Must Have   | MVP     |
| FR-MNT-004  | FT-MNT-003 | US-MNT-006, US-MNT-007, US-MNT-008 | Must Have   | MVP     |
| FR-MNT-005  | FT-MNT-004 | US-MNT-009                         | Must Have   | MVP     |
| FR-MNT-006  | FT-MNT-004 | US-MNT-010, US-MNT-011             | Must Have   | MVP     |
| FR-MNT-007  | FT-MNT-004 | US-MNT-012                         | Should Have | MVP     |
| FR-MNT-008  | FT-MNT-005 | US-MNT-013, US-MNT-014, US-MNT-015 | Must Have   | MVP     |
| FR-MNT-009  | FT-MNT-005 | US-MNT-016                         | Must Have   | MVP     |

Additional non-functional, data and technical requirements
shall be addressed through applicable acceptance criteria,
implementation tasks, architectural decisions and
verification activities.

## 5. Implementation Dependencies

Maintenance management depends on foundational agency,
identity, property and tenancy management capabilities.

Maintenance lifecycle operations shall maintain consistent
relationships between maintenance requests, work orders,
contractor assignments, progress updates and historical
maintenance records.

### 5.1 Proposed Implementation Sequence

| Sequence | Capability                                        | Backlog Reference | Release |
|----------|---------------------------------------------------|-------------------|---------|
| 1        | Foundational identity and access management       | EP-IAM            | MVP     |
| 2        | Foundational agency management and data isolation | EP-AGY            | MVP     |
| 3        | Property and rental unit management               | EP-PRP            | MVP     |
| 4        | Relevant tenancy and stakeholder associations     | EP-TEN            | MVP     |
| 5        | Maintenance request submission                    | US-MNT-001        | MVP     |
| 6        | Maintenance request retrieval                     | US-MNT-002        | MVP     |
| 7        | Maintenance request modification                  | US-MNT-003        | MVP     |
| 8        | Maintenance assessment and prioritisation         | US-MNT-004        | MVP     |
| 9        | Maintenance approval and rejection                | US-MNT-005        | MVP     |
| 10       | Contractor association establishment              | US-MNT-006        | MVP     |
| 11       | Contractor information management                 | US-MNT-007        | MVP     |
| 12       | Contractor association status management          | US-MNT-008        | MVP     |
| 13       | Work order management                             | US-MNT-009        | MVP     |
| 14       | Contractor assignment and reassignment            | US-MNT-010        | MVP     |
| 15       | Assigned work order retrieval                     | US-MNT-011        | MVP     |
| 16       | Maintenance progress recording                    | US-MNT-013        | MVP     |
| 17       | Maintenance status retrieval                      | US-MNT-014        | MVP     |
| 18       | Maintenance completion confirmation               | US-MNT-015        | MVP     |
| 19       | Historical maintenance retrieval                  | US-MNT-016        | MVP     |
| 20       | Basic maintenance scheduling                      | US-MNT-012        | MVP     |

This sequence represents an initial implementation
proposal and may be refined during system design and
development planning.

Contractor management may be developed independently
of maintenance request management once its foundational
agency and identity dependencies have been satisfied.

Basic maintenance scheduling shall not be treated as
a mandatory prerequisite for core maintenance
progress and completion functionality.

### 5.2 Cross-Epic Dependencies

| Epic   | Relationship                                                                                                  |
|--------|---------------------------------------------------------------------------------------------------------------|
| EP-AGY | Provides agency context, staff memberships and organisational data isolation.                                 |
| EP-IAM | Provides authentication, maintenance permissions, stakeholder associations and resource-level access control. |
| EP-PRP | Provides managed properties, rental units, property ownership and property manager associations.              |
| EP-TEN | Provides tenancy associations required for authorised tenant maintenance access.                              |
| EP-FIN | Consumes maintenance work information for Post-MVP contractor invoice and expense management.                 |
| EP-COM | Provides contextual maintenance communication and applicable operational notifications.                       |
| EP-INS | May establish maintenance requests arising from Post-MVP inspection findings.                                 |
| EP-RPT | Consumes maintenance records and lifecycle information for maintenance reporting.                             |

### 5.3 Cross-Cutting Constraints

The following constraints shall be addressed throughout
maintenance management functionality:

- Organisational data isolation.
- Resource-level authorisation.
- Valid property and rental unit associations.
- Contractor eligibility.
- Contractor assignment integrity.
- Maintenance request lifecycle consistency.
- Work order lifecycle consistency.
- Maintenance assessment traceability.
- Maintenance decision traceability.
- Historical contractor association preservation.
- Concurrent operation consistency.
- Transaction atomicity.
- Maintenance completion accountability.
- Historical maintenance record preservation.
- Protection of confidential stakeholder information.
- Auditability of significant maintenance operations.

Detailed maintenance lifecycle transitions, priority
classifications, contractor eligibility rules and
completion conditions shall be established within
the Business Rules specification.

### 5.4 Maintenance Domain Considerations

Maintenance management shall distinguish between:

- Maintenance requests.
- Maintenance assessments.
- Maintenance priority classifications.
- Maintenance approval and rejection decisions.
- Contractor profiles.
- Agency contractor associations.
- Maintenance work orders.
- Contractor assignments.
- Maintenance schedules.
- Maintenance progress updates.
- Maintenance completion outcomes.
- Historical maintenance records.

These concepts represent different operational
responsibilities and shall not be treated as
interchangeable records.

A maintenance request represents a reported issue,
while a work order represents the defined maintenance
work required to address an approved issue.

A contractor association represents a contractor's
relationship with an agency, while a contractor
assignment represents the contractor's responsibility
for particular maintenance work.

The detailed domain representation of these concepts
shall be established during domain modelling and
database design.

### 5.5 Maintenance Lifecycle Considerations

Maintenance requests and work orders represent
related but distinct operational lifecycles.

The maintenance request lifecycle shall represent
the progression of a reported maintenance issue
through assessment, decision-making, resolution
and conclusion.

The work order lifecycle shall represent the
progression of defined maintenance work through
assignment, execution, completion reporting and
completion confirmation.

The following lifecycle considerations shall be
addressed during business rule definition:

- Initial maintenance request states.
- Permitted assessment operations.
- Maintenance approval and rejection transitions.
- Work order creation eligibility.
- Contractor assignment eligibility.
- Maintenance scheduling eligibility.
- Maintenance progress transitions.
- Contractor completion reporting.
- Agency completion confirmation.
- Maintenance cancellation conditions.
- Maintenance reopening conditions, where supported.
- Relationships between request and work order states.
- Historical lifecycle transition preservation.

Specific lifecycle states and transition rules shall
be established within the Business Rules specification.

## 6. Release Summary

### 6.1 MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Epics        |         1 |           0 |     1 |
| Features     |         5 |           0 |     5 |
| User Stories |        15 |           1 |    16 |

The MVP establishes the foundational capabilities
required to manage maintenance requests, assessments,
contractors, work orders, contractor assignments,
maintenance progress, completion and historical
maintenance records.

Basic maintenance scheduling is included as Should
Have functionality.

### 6.2 Post-MVP Coverage

No standalone Post-MVP user stories are currently
defined within this epic.

Future maintenance management enhancements may include:

- Advanced maintenance scheduling.
- Contractor quotation management.
- Contractor procurement workflows.
- Automated contractor selection.
- Recurring preventative maintenance.
- Maintenance service-level tracking.
- Advanced maintenance cost estimation.
- External contractor management integrations.

These enhancements represent potential future
capabilities and are not approved backlog commitments.

Additional requirements and user stories shall be
established through subsequent scope refinement
before these capabilities are implemented.

Contractor invoice management is addressed as
Post-MVP functionality within EP-FIN.

### 6.3 MVP Epic Completion Criteria

The MVP portion of this epic shall be considered
complete when:

- All MVP Must Have user stories have been implemented.
- All applicable acceptance criteria have been
  satisfied.
- All mandatory MVP maintenance management requirements
  have been verified.
- Authorised stakeholders can submit maintenance
  requests.
- Maintenance requests are associated with valid
  properties or rental units.
- Invalid maintenance request submissions are rejected.
- Authorised users can retrieve maintenance requests.
- Authorised agency staff can update permitted
  maintenance request information.
- Maintenance requests can be assessed and prioritised.
- Maintenance approval and rejection decisions are
  retained.
- Contractor associations can be established and
  managed.
- Inactive contractor associations cannot receive
  new maintenance assignments.
- Work orders can be created for approved maintenance
  requests.
- Work orders cannot be created for rejected
  maintenance requests.
- Eligible contractors can be assigned and reassigned
  to work orders.
- Assigned contractors can retrieve authorised
  work order information.
- Maintenance progress updates can be recorded.
- Maintenance request and work order statuses can
  be retrieved.
- Invalid maintenance lifecycle transitions are
  prevented.
- Authorised agency staff can confirm maintenance
  completion.
- Maintenance completion dates and outcomes are
  retained.
- Completed and cancelled maintenance records remain
  historically accessible.
- Contractor assignment history remains traceable.
- Concurrent maintenance operations maintain
  consistent operational records.
- Unauthorised maintenance access and modification
  are prevented.
- Cross-agency maintenance relationships are prevented.
- Applicable security and data integrity requirements
  have been satisfied.
- Relevant documentation and verification artefacts
  have been updated.
- No unresolved defects prevent release acceptance.
- Any deferred Should Have functionality has been
  documented.
