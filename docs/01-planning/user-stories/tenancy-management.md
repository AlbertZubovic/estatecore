# EP-TEN - Tenancy Management

[User Stories](README.md) | [User Roles and Personas](personas.md) | [Functional Requirements](../requirements/functional/tenancy-management.md)

## 1. Epic Overview

### 1.1 Description

The Tenancy Management epic establishes the capabilities
required for real estate agencies to manage residential
tenancies throughout their operational lifecycle.

This epic encompasses tenancy creation, tenant associations,
rental agreement management, tenancy commencement, renewal,
termination, lifecycle status tracking, rental obligations,
tenancy documentation and historical tenancy records.

### 1.2 Business Objectives

- Centralise residential tenancy information.
- Enable effective management of tenancy lifecycle events.
- Support multiple tenants within a single tenancy.
- Prevent conflicting tenancy periods for rental units.
- Maintain accurate rental agreement terms.
- Establish and maintain rental obligations.
- Preserve historical tenancy and rental agreement information.
- Maintain consistency between tenancy and occupancy status.
- Establish the contractual foundation for rental charge
  generation and financial management.
- Provide authorised stakeholders with access to relevant
  tenancy information.

### 1.3 Associated Personas

| Persona Identifier | Persona              | Relationship                                                                               |
|--------------------|----------------------|--------------------------------------------------------------------------------------------|
| PER-AGY            | Agency Administrator | Oversees tenancy management operations within the agency.                                  |
| PER-MGR            | Property Manager     | Primary operational persona responsible for establishing and managing tenancies.           |
| PER-OWN            | Property Owner       | Requires visibility into authorised tenancy information associated with owned properties.  |
| PER-TEN            | Tenant               | Requires access to associated tenancy information, agreement terms and rental obligations. |

### 1.4 Business Value

This epic enables real estate agencies to manage residential
tenancies through a consistent and structured operational
process.

The associated capabilities reduce administrative overhead,
prevent conflicting rental arrangements, improve tenancy
information accuracy and preserve historical contractual
records.

Tenancy information establishes the foundation for rental
obligations, financial management, occupancy tracking,
stakeholder communication and maintenance coordination.

### 1.5 Scope

The scope of this epic includes:

- Tenancy creation.
- Tenancy information retrieval and modification.
- Tenant association management.
- Rental agreement establishment and amendment.
- Tenancy commencement.
- Tenancy renewal.
- Tenancy termination.
- Tenancy lifecycle status tracking.
- Rental obligation management.
- Tenancy documentation management.
- Historical tenancy retrieval.

### 1.6 Requirement References

- FR-TEN-001 - Tenancy Creation.
- FR-TEN-002 - Tenancy Information Management.
- FR-TEN-003 - Tenant Association Management.
- FR-TEN-004 - Rental Agreement Management.
- FR-TEN-005 - Tenancy Commencement.
- FR-TEN-006 - Tenancy Renewal.
- FR-TEN-007 - Tenancy Termination.
- FR-TEN-008 - Tenancy Status Tracking.
- FR-TEN-009 - Rental Obligation Management.
- FR-TEN-010 - Tenancy Documentation Management.
- FR-TEN-011 - Tenancy History.

### 1.7 Dependencies

- US-AGY-001 - Register an Agency.
- US-AGY-009 - Maintain Independent Agency Data.
- US-IAM-001 - Register a User Account.
- US-IAM-007 - Access Role-Authorised Functionality.
- US-IAM-008 - Manage Stakeholder Associations.
- US-IAM-009 - Access Authorised Resources.
- US-PRP-001 - Register a Property.
- US-PRP-004 - Manage Rental Units.
- US-PRP-007 - Assign Property Managers.

Tenancy lifecycle management shall be developed in
coordination with property archival and occupancy tracking.

Rental obligation management shall establish the foundation
for rental charge generation within the Financial
Management epic.

### 1.8 Release Coverage

- **Priority:** Must Have
- **Release:** MVP

## 2. Feature Catalogue

| Feature Identifier | Feature                           | Priority  | Release |
|--------------------|-----------------------------------|-----------|---------|
| FT-TEN-001         | Tenancy Lifecycle Management      | Must Have | MVP     |
| FT-TEN-002         | Tenant Association Management     | Must Have | MVP     |
| FT-TEN-003         | Rental Agreement Management       | Must Have | MVP     |
| FT-TEN-004         | Rental Obligation Management      | Must Have | MVP     |
| FT-TEN-005         | Tenancy Documentation and History | Must Have | MVP     |

## 3. Features and User Stories

### 3.1 FT-TEN-001 - Tenancy Lifecycle Management

#### Feature Description

Enables authorised agency staff to establish, maintain,
commence, renew and terminate residential tenancies while
maintaining accurate lifecycle statuses and preventing
invalid tenancy arrangements.

#### Feature Attributes

- **Parent Epic:** EP-TEN
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-001
  - FR-TEN-002
  - FR-TEN-005
  - FR-TEN-006
  - FR-TEN-007
  - FR-TEN-008
  - FR-PRP-010
  - NFR-REL-001
  - NFR-REL-002
- **Dependencies:**
  - US-PRP-001
  - US-PRP-004
  - US-IAM-007
  - US-IAM-009
  - FT-TEN-002
  - FT-TEN-003

Tenant association and rental agreement capabilities are
required for applicable lifecycle operations but shall not
prevent the initial implementation of tenancy records.

#### Business Value

Provides agencies with a consistent tenancy management
process, reduces conflicting rental arrangements and
maintains accurate operational information throughout
the tenancy lifecycle.

#### Associated User Stories

| Identifier | User Story                 | Priority  | Release |
|------------|----------------------------|-----------|---------|
| US-TEN-001 | Create a Tenancy           | Must Have | MVP     |
| US-TEN-002 | Manage Tenancy Information | Must Have | MVP     |
| US-TEN-005 | Commence a Tenancy         | Must Have | MVP     |
| US-TEN-006 | Renew a Tenancy            | Must Have | MVP     |
| US-TEN-007 | Terminate a Tenancy        | Must Have | MVP     |
| US-TEN-008 | View Tenancy Status        | Must Have | MVP     |

#### US-TEN-001 - Create a Tenancy

**User Story**

As a property manager,
I want to establish a tenancy for a rental unit within
my authorised property portfolio,
so that a residential rental arrangement can be managed
through EstateCore.

**Attributes**

- **Parent Epic:** EP-TEN
- **Parent Feature:** FT-TEN-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-001
  - FR-IAM-009
  - FR-AGY-009
  - DR-INT-004
  - NFR-REL-002
- **Dependencies:**
  - US-PRP-001
  - US-PRP-004
  - US-IAM-009
  - US-AGY-009

**Acceptance Criteria**

**Scenario 1: Successful tenancy creation**

- **Given** an authorised agency staff member and an eligible
  rental unit.
- **When** the staff member submits valid tenancy information
  for a permitted tenancy period.
- **Then** a new tenancy record is created.
- **And** the tenancy is associated with the relevant
  rental unit.
- **And** the tenancy is associated with the applicable
  agency context.

**Scenario 2: Invalid tenancy information**

- **Given** an authorised agency staff member.
- **When** the staff member submits incomplete or invalid
  tenancy information.
- **Then** the tenancy creation is rejected.
- **And** appropriate validation feedback is provided.
- **And** no invalid tenancy record is created.

**Scenario 3: Invalid tenancy period**

- **Given** an authorised agency staff member.
- **When** the staff member submits a tenancy period that
  violates applicable date constraints.
- **Then** the operation is rejected.
- **And** no invalid tenancy period is established.

**Scenario 4: Conflicting tenancy period**

- **Given** a rental unit with an existing tenancy that
  reserves an applicable rental period.
- **When** an authorised staff member attempts to establish
  another tenancy that conflicts with that period.
- **Then** the operation is rejected.
- **And** the existing tenancy remains unchanged.

**Scenario 5: Non-conflicting tenancy periods**

- **Given** a rental unit with an existing tenancy.
- **When** an authorised staff member establishes another
  eligible tenancy for a non-conflicting period.
- **Then** the new tenancy is successfully created.

**Scenario 6: Tenancies for separate rental units**

- **Given** a property containing multiple rental units.
- **When** valid tenancies are established for different
  rental units during the same period.
- **Then** each tenancy can be established independently.
- **And** tenancy conflict validation is evaluated against
  the relevant rental unit.

**Scenario 7: Concurrent conflicting tenancy creation**

- **Given** two concurrent tenancy creation requests for
  conflicting periods within the same rental unit.
- **When** both requests are processed.
- **Then** no more than one conflicting tenancy is
  successfully established.
- **And** the resulting tenancy records remain consistent.

**Scenario 8: Archived property tenancy creation**

- **Given** a rental unit associated with an archived
  property.
- **When** a user attempts to establish a new tenancy
  for that rental unit.
- **Then** the operation is rejected.
- **And** no new tenancy is established.

**Scenario 9: Unauthorised tenancy creation**

- **Given** a user without the required tenancy creation
  permissions or rental unit access.
- **When** the user attempts to establish a tenancy.
- **Then** the operation is rejected.
- **And** no unauthorised tenancy record is created.

#### US-TEN-002 - Manage Tenancy Information

**User Story**

As a property manager,
I want to view and update permitted tenancy information,
so that tenancy records remain accurate throughout their
operational lifecycle.

**Attributes**

- **Parent Epic:** EP-TEN
- **Parent Feature:** FT-TEN-001
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-OWN, PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-002
  - FR-IAM-009
  - DR-VAL-004
- **Dependencies:**
  - US-TEN-001
  - US-IAM-009

**Acceptance Criteria**

**Scenario 1: Retrieve tenancy information**

- **Given** an existing tenancy within a user's authorised
  access scope.
- **When** the user retrieves the tenancy information.
- **Then** the tenancy information permitted by the user's
  access scope is displayed.

**Scenario 2: Update tenancy information**

- **Given** an authorised agency staff member and an
  existing tenancy.
- **When** the staff member submits valid changes to
  permitted tenancy attributes.
- **Then** the changes are persisted.
- **And** subsequent retrieval reflects the updated
  information.

**Scenario 3: Invalid tenancy modification**

- **Given** an authorised agency staff member.
- **When** the staff member submits invalid tenancy
  information.
- **Then** the modification is rejected.
- **And** the existing tenancy information remains unchanged.

**Scenario 4: Modification violating lifecycle rules**

- **Given** an existing tenancy in a particular lifecycle
  state.
- **When** an authorised staff member attempts to modify
  information that cannot be changed in that state.
- **Then** the modification is rejected.
- **And** the existing tenancy information remains unchanged.

**Scenario 5: Modification introducing a tenancy conflict**

- **Given** an existing tenancy associated with a rental unit.
- **When** a proposed modification introduces a prohibited
  conflict with another tenancy period.
- **Then** the modification is rejected.
- **And** the original tenancy period remains unchanged.

**Scenario 6: Tenant access to associated tenancy**

- **Given** a tenant with a valid association to a tenancy.
- **When** the tenant retrieves the tenancy information.
- **Then** the information permitted by the tenant's
  access scope is displayed.

**Scenario 7: Unauthorised tenancy access**

- **Given** a user without access to a particular tenancy.
- **When** the user attempts to retrieve or modify that
  tenancy.
- **Then** the operation is rejected.
- **And** protected tenancy information is not disclosed
  or modified.

#### US-TEN-005 - Commence a Tenancy

**User Story**

As a property manager,
I want to commence an eligible tenancy in accordance
with its established rental agreement,
so that the tenancy becomes operational and rental unit
occupancy is accurately represented.

**Attributes**

- **Parent Epic:** EP-TEN
- **Parent Feature:** FT-TEN-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-005
  - FR-TEN-008
  - FR-PRP-010
  - NFR-REL-001
- **Dependencies:**
  - US-TEN-001
  - US-TEN-003
  - US-TEN-004
  - US-TEN-008

**Acceptance Criteria**

**Scenario 1: Successful tenancy commencement**

- **Given** an existing tenancy satisfying all applicable
  commencement requirements.
- **When** the tenancy commences.
- **Then** the tenancy transitions to the applicable
  commenced lifecycle state.
- **And** the commencement is recorded.

**Scenario 2: Incomplete commencement requirements**

- **Given** a tenancy that does not satisfy the applicable
  commencement requirements.
- **When** commencement is attempted.
- **Then** the operation is rejected.
- **And** the tenancy remains in its existing lifecycle state.

**Scenario 3: Commencement outside the permitted period**

- **Given** an existing tenancy.
- **When** commencement is attempted at a time that violates
  applicable commencement rules.
- **Then** the operation is rejected.
- **And** no invalid lifecycle transition occurs.

**Scenario 4: Conflicting tenancy commencement**

- **Given** a rental unit with an existing tenancy that
  conflicts with the proposed commencement.
- **When** commencement is attempted.
- **Then** the operation is rejected.
- **And** no conflicting active tenancy is established.

**Scenario 5: Occupancy following commencement**

- **Given** a tenancy that has successfully commenced
  and satisfies the applicable occupancy conditions.
- **When** the associated rental unit's occupancy is
  retrieved.
- **Then** the occupancy information reflects the
  commenced tenancy.

**Scenario 6: Repeated commencement attempt**

- **Given** a tenancy that has already commenced.
- **When** another commencement operation is attempted.
- **Then** no duplicate commencement event is established.
- **And** the tenancy remains in a valid lifecycle state.

**Scenario 7: Unauthorised commencement**

- **Given** a user without the required commencement
  permissions.
- **When** the user attempts to commence a tenancy.
- **Then** the operation is rejected.
- **And** the tenancy's lifecycle state remains unchanged.

#### US-TEN-006 - Renew a Tenancy

**User Story**

As a property manager,
I want to renew an eligible tenancy under updated or
extended rental agreement terms,
so that an existing rental arrangement can continue
without losing its historical information.

**Attributes**

- **Parent Epic:** EP-TEN
- **Parent Feature:** FT-TEN-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-006
  - FR-TEN-004
  - FR-TEN-009
  - FR-TEN-011
  - NFR-REL-001
  - NFR-REL-002
- **Dependencies:**
  - US-TEN-001
  - US-TEN-004
  - US-TEN-008
  - US-TEN-009

**Acceptance Criteria**

**Scenario 1: Successful tenancy renewal**

- **Given** an existing tenancy eligible for renewal.
- **When** an authorised agency staff member submits valid
  renewal information.
- **Then** the tenancy is successfully renewed.
- **And** the applicable renewal period is established.
- **And** the renewed rental agreement terms are recorded.

**Scenario 2: Renewal with updated rental terms**

- **Given** an eligible tenancy.
- **When** an authorised staff member renews the tenancy
  using valid updated rental agreement terms.
- **Then** the updated agreement terms are recorded.
- **And** applicable rental obligations reflect those terms
  from their defined effective dates.

**Scenario 3: Invalid renewal information**

- **Given** an existing tenancy.
- **When** an authorised staff member submits invalid
  renewal information.
- **Then** the renewal is rejected.
- **And** the existing tenancy and agreement information
  remain unchanged.

**Scenario 4: Conflicting renewal period**

- **Given** an eligible tenancy and another tenancy that
  reserves a conflicting period for the same rental unit.
- **When** an authorised staff member attempts to renew
  the tenancy into that conflicting period.
- **Then** the renewal is rejected.
- **And** no conflicting tenancy period is established.

**Scenario 5: Ineligible tenancy renewal**

- **Given** a tenancy that does not satisfy applicable
  renewal requirements.
- **When** renewal is attempted.
- **Then** the operation is rejected.
- **And** the existing tenancy remains unchanged.

**Scenario 6: Historical agreement preservation**

- **Given** a tenancy that has been successfully renewed.
- **When** an authorised user retrieves its historical
  rental agreement information.
- **Then** the previous agreement terms remain accessible.
- **And** the renewed terms can be distinguished from
  previous agreement terms.

**Scenario 7: Renewal and occupancy continuity**

- **Given** an occupied rental unit with a tenancy eligible
  for uninterrupted renewal.
- **When** the tenancy is successfully renewed without
  an interruption to occupancy.
- **Then** the rental unit continues to reflect its
  occupied status.

**Scenario 8: Financial history preservation**

- **Given** a tenancy containing existing rental charges
  and payment records.
- **When** the tenancy is renewed.
- **Then** existing financial records remain accessible.
- **And** historical financial records are not implicitly
  rewritten by the renewal.

**Scenario 9: Unauthorised tenancy renewal**

- **Given** a user without the required renewal permissions.
- **When** the user attempts to renew a tenancy.
- **Then** the operation is rejected.
- **And** existing tenancy information remains unchanged.

#### US-TEN-007 - Terminate a Tenancy

**User Story**

As a property manager,
I want to terminate an eligible tenancy in accordance
with applicable tenancy lifecycle rules,
so that concluded rental arrangements are accurately
represented while historical records are preserved.

**Attributes**

- **Parent Epic:** EP-TEN
- **Parent Feature:** FT-TEN-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-007
  - FR-TEN-008
  - FR-TEN-011
  - FR-PRP-010
  - DR-RET-002
  - NFR-REL-001
- **Dependencies:**
  - US-TEN-001
  - US-TEN-004
  - US-TEN-008

**Acceptance Criteria**

**Scenario 1: Successful tenancy termination**

- **Given** an existing tenancy eligible for termination.
- **When** an authorised agency staff member submits valid
  termination information.
- **Then** the termination is recorded.
- **And** the tenancy transitions to the applicable
  lifecycle state when termination takes effect.

**Scenario 2: Termination information recording**

- **Given** an eligible tenancy.
- **When** an authorised staff member terminates the
  tenancy.
- **Then** the applicable termination date and reason
  are recorded.
- **And** the termination information remains available
  to authorised users.

**Scenario 3: Invalid termination information**

- **Given** an existing tenancy.
- **When** an authorised staff member submits termination
  information that violates applicable validation rules.
- **Then** the operation is rejected.
- **And** the existing tenancy remains unchanged.

**Scenario 4: Ineligible tenancy termination**

- **Given** a tenancy that does not satisfy the applicable
  termination requirements.
- **When** termination is attempted.
- **Then** the operation is rejected.
- **And** no invalid lifecycle transition occurs.

**Scenario 5: Occupancy following termination**

- **Given** an occupied rental unit with an existing tenancy.
- **When** the tenancy termination takes effect and no
  other tenancy satisfies the occupancy conditions.
- **Then** the rental unit's occupancy reflects its
  vacancy.

**Scenario 6: Historical tenancy preservation**

- **Given** a tenancy that has been terminated.
- **When** an authorised user retrieves historical tenancy
  information.
- **Then** the terminated tenancy remains accessible.
- **And** its historical agreement and association
  information is retained.

**Scenario 7: Financial record preservation**

- **Given** a tenancy containing existing rental charges,
  payments and outstanding obligations.
- **When** the tenancy is terminated.
- **Then** historical financial records are retained.
- **And** outstanding financial obligations are not
  automatically removed by termination.

**Scenario 8: Future rental obligations**

- **Given** a tenancy with a recorded effective termination
  date.
- **When** rental obligations and charge generation are
  evaluated.
- **Then** ordinary recurring rent does not accrue beyond
  the applicable termination boundary.
- **And** existing obligations and authorised adjustments
  remain subject to applicable financial business rules.

**Scenario 9: Repeated termination attempt**

- **Given** a tenancy that has already been terminated.
- **When** another termination operation is attempted.
- **Then** no duplicate termination event is established.
- **And** the tenancy remains in a valid lifecycle state.

**Scenario 10: Unauthorised tenancy termination**

- **Given** a user without the required termination
  permissions.
- **When** the user attempts to terminate a tenancy.
- **Then** the operation is rejected.
- **And** the existing tenancy remains unchanged.

#### US-TEN-008 - View Tenancy Status

**User Story**

As a property manager,
I want to determine the current lifecycle status of
a tenancy and review its historical status changes,
so that I can understand its operational state and
perform appropriate management activities.

**Attributes**

- **Parent Epic:** EP-TEN
- **Parent Feature:** FT-TEN-001
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-OWN, PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-008
  - DR-AUD-002
  - DR-RET-002
- **Dependencies:**
  - US-TEN-001
  - US-IAM-009

**Acceptance Criteria**

**Scenario 1: Retrieve current tenancy status**

- **Given** an existing tenancy.
- **When** an authorised user retrieves the tenancy status.
- **Then** the current lifecycle status is displayed.

**Scenario 2: Status following a valid lifecycle event**

- **Given** a tenancy eligible for a particular lifecycle
  transition.
- **When** the corresponding lifecycle event occurs.
- **Then** the tenancy status reflects the resulting
  lifecycle state.

**Scenario 3: Invalid lifecycle transition**

- **Given** a tenancy in a particular lifecycle state.
- **When** an operation attempts a prohibited lifecycle
  transition.
- **Then** the operation is rejected.
- **And** the existing tenancy status remains unchanged.

**Scenario 4: Historical status changes**

- **Given** a tenancy that has undergone multiple lifecycle
  transitions.
- **When** an authorised user retrieves its status history.
- **Then** the historical status changes remain accessible.
- **And** the chronological sequence of lifecycle events
  can be determined.

**Scenario 5: Concurrent lifecycle operations**

- **Given** concurrent lifecycle operations affecting
  the same tenancy.
- **When** the operations are processed.
- **Then** the resulting tenancy state satisfies all
  applicable lifecycle constraints.
- **And** incompatible transitions are prevented.

**Scenario 6: Unauthorised status retrieval**

- **Given** a user without access to a particular tenancy.
- **When** the user attempts to retrieve its status or
  status history.
- **Then** access is denied.
- **And** protected tenancy information is not disclosed.

### 3.2 FT-TEN-002 - Tenant Association Management

#### Feature Description

Enables authorised agency staff to establish and maintain
associations between tenants and rental agreements,
including tenancies involving multiple tenants.

#### Feature Attributes

- **Parent Epic:** EP-TEN
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-003
  - FR-IAM-008
  - FR-IAM-009
  - DR-INT-003
  - DR-RET-002
- **Dependencies:**
  - US-TEN-001
  - US-IAM-001
  - US-IAM-008
  - US-IAM-009

#### Business Value

Accurately represents the individuals participating in
residential rental arrangements while supporting
multi-tenant agreements, stakeholder access and historical
tenancy information.

#### Associated User Stories

| Identifier | User Story                 | Priority  | Release |
|------------|----------------------------|-----------|---------|
| US-TEN-003 | Manage Tenant Associations | Must Have | MVP     |

#### US-TEN-003 - Manage Tenant Associations

**User Story**

As a property manager,
I want to establish and maintain associations between
tenants and rental agreements,
so that the individuals participating in each tenancy
are accurately represented.

**Attributes**

- **Parent Epic:** EP-TEN
- **Parent Feature:** FT-TEN-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-003
  - FR-IAM-008
  - FR-IAM-009
  - DR-INT-003
  - DR-RET-002
- **Dependencies:**
  - US-TEN-001
  - US-IAM-001
  - US-IAM-008

**Acceptance Criteria**

**Scenario 1: Establish a tenant association**

- **Given** an authorised agency staff member, an existing
  tenancy and an eligible tenant.
- **When** the staff member establishes a valid tenant
  association.
- **Then** the tenant association is created.
- **And** the tenant becomes associated with the relevant
  tenancy and applicable rental agreement.

**Scenario 2: Multiple tenants within a tenancy**

- **Given** a tenancy with an existing tenant association.
- **When** an authorised staff member establishes another
  valid tenant association.
- **Then** the additional association is created.
- **And** multiple tenants can be associated with the
  same tenancy.

**Scenario 3: Duplicate tenant association**

- **Given** an existing tenant association within a tenancy.
- **When** an authorised staff member attempts to establish
  a prohibited duplicate association.
- **Then** the duplicate operation is rejected.
- **And** no duplicate tenant association is established.

**Scenario 4: Retrieve tenant associations**

- **Given** a tenancy containing existing tenant associations.
- **When** an authorised user retrieves the associated
  tenant information.
- **Then** the applicable tenant associations are displayed
  according to the user's access permissions.

**Scenario 5: Modify a tenant association**

- **Given** an existing tenant association.
- **When** an authorised staff member submits a valid
  association modification.
- **Then** the changes are persisted.
- **And** applicable tenancy and agreement rules remain
  satisfied.

**Scenario 6: End a tenant association**

- **Given** an existing tenant association eligible for
  removal or conclusion.
- **When** an authorised staff member ends the association.
- **Then** the association no longer represents active
  tenancy participation from its applicable effective date.
- **And** historical association information is retained.

**Scenario 7: Access following tenant association**

- **Given** a tenant with a valid association to a tenancy.
- **When** the tenant attempts to access the associated
  tenancy.
- **Then** access is evaluated according to the tenant's
  applicable permissions and association.

**Scenario 8: Access following association removal**

- **Given** a tenant whose association has ended.
- **When** the tenant attempts to access protected tenancy
  functionality.
- **Then** the ended association no longer grants active
  operational access.
- **And** any permitted historical access is evaluated
  according to applicable access rules.

**Scenario 9: Invalid tenant association**

- **Given** an authorised agency staff member.
- **When** the staff member submits a tenant association
  that violates applicable relationship constraints.
- **Then** the operation is rejected.
- **And** no invalid tenant association is established.

**Scenario 10: Unauthorised tenant association management**

- **Given** a user without the required association
  management permissions.
- **When** the user attempts to establish, modify or end
  a tenant association.
- **Then** the operation is rejected.
- **And** existing tenant associations remain unchanged.

### 3.3 FT-TEN-003 - Rental Agreement Management

#### Feature Description

Enables authorised agency staff to establish, retrieve
and amend rental agreement terms while preserving
historical contractual information.

Rental agreements establish applicable tenancy periods,
rental amounts, payment frequencies and other supported
contractual conditions.

#### Feature Attributes

- **Parent Epic:** EP-TEN
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-004
  - DR-RET-002
  - DR-VAL-004
  - DR-AUD-002
- **Dependencies:**
  - US-TEN-001
  - US-TEN-008
  - US-IAM-009

#### Business Value

Provides agencies and authorised stakeholders with
consistent rental agreement information while preserving
historical terms and establishing a reliable contractual
foundation for rental obligations.

#### Associated User Stories

| Identifier | User Story                    | Priority  | Release |
|------------|-------------------------------|-----------|---------|
| US-TEN-004 | Manage Rental Agreement Terms | Must Have | MVP     |

#### US-TEN-004 - Manage Rental Agreement Terms

**User Story**

As a property manager,
I want to establish and maintain rental agreement terms,
so that tenancy periods, rental amounts, payment
frequencies and contractual conditions are accurately
represented.

**Attributes**

- **Parent Epic:** EP-TEN
- **Parent Feature:** FT-TEN-003
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-OWN, PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-004
  - DR-STO-003
  - DR-RET-002
  - DR-VAL-004
  - DR-AUD-002
- **Dependencies:**
  - US-TEN-001
  - US-IAM-009

**Acceptance Criteria**

**Scenario 1: Establish rental agreement terms**

- **Given** an existing tenancy and an authorised agency
  staff member.
- **When** the staff member submits valid rental agreement
  terms.
- **Then** the agreement terms are recorded.
- **And** the agreement terms are associated with the
  relevant tenancy.

**Scenario 2: Record essential agreement information**

- **Given** an authorised agency staff member establishing
  rental agreement terms.
- **When** valid agreement information is submitted.
- **Then** the applicable tenancy period, rental amount
  and payment frequency are recorded.

**Scenario 3: Retrieve rental agreement terms**

- **Given** a tenancy containing established rental
  agreement terms.
- **When** an authorised user retrieves the agreement.
- **Then** the agreement information permitted by the
  user's access scope is displayed.

**Scenario 4: Invalid rental agreement terms**

- **Given** an authorised agency staff member.
- **When** the staff member submits invalid rental amounts,
  payment frequencies or tenancy periods.
- **Then** the agreement operation is rejected.
- **And** no invalid agreement terms are established.

**Scenario 5: Inconsistent agreement terms**

- **Given** an existing tenancy.
- **When** proposed rental agreement terms conflict with
  applicable tenancy constraints.
- **Then** the operation is rejected.
- **And** existing tenancy and agreement information
  remain consistent.

**Scenario 6: Amend rental agreement terms**

- **Given** an existing rental agreement eligible for
  amendment.
- **When** an authorised staff member submits valid
  amended terms.
- **Then** the amended terms are recorded.
- **And** their applicable effective dates are established.

**Scenario 7: Historical agreement preservation**

- **Given** a rental agreement that has been amended.
- **When** an authorised user retrieves historical
  agreement information.
- **Then** the previous agreement terms remain accessible.
- **And** the historical terms can be distinguished from
  the amended terms.

**Scenario 8: Agreement amendment introducing a conflict**

- **Given** an existing rental agreement.
- **When** a proposed amendment introduces a prohibited
  tenancy period conflict.
- **Then** the amendment is rejected.
- **And** the original agreement terms remain unchanged.

**Scenario 9: Unauthorised agreement modification**

- **Given** a user without rental agreement modification
  permissions.
- **When** the user attempts to establish or amend
  rental agreement terms.
- **Then** the operation is rejected.
- **And** existing agreement information remains unchanged.

**Scenario 10: Unauthorised agreement retrieval**

- **Given** a user without access to a particular rental
  agreement.
- **When** the user attempts to retrieve the agreement.
- **Then** access is denied.
- **And** protected agreement information is not disclosed.

### 3.4 FT-TEN-004 - Rental Obligation Management

#### Feature Description

Enables authorised agency staff to establish and maintain
rental obligations derived from applicable rental
agreement terms.

Rental obligations define the contractual basis for
subsequent rental charge generation.

#### Feature Attributes

- **Parent Epic:** EP-TEN
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-TEN
  - PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-009
  - FR-TEN-004
  - FR-FIN-001
  - DR-STO-003
  - DR-INT-005
- **Dependencies:**
  - US-TEN-001
  - US-TEN-004
  - US-IAM-009

#### Business Value

Provides an accurate and historically traceable
representation of contractual rental obligations,
supporting consistent rental charge generation and
financial management.

#### Associated User Stories

| Identifier | User Story                | Priority  | Release |
|------------|---------------------------|-----------|---------|
| US-TEN-009 | Manage Rental Obligations | Must Have | MVP     |

#### US-TEN-009 - Manage Rental Obligations

**User Story**

As a property manager,
I want to establish and maintain rental obligations
associated with tenancy agreements,
so that rental charges can be generated according to
the applicable contractual terms.

**Attributes**

- **Parent Epic:** EP-TEN
- **Parent Feature:** FT-TEN-004
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-TEN, PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-009
  - FR-TEN-004
  - FR-FIN-001
  - DR-STO-003
  - DR-INT-005
  - DR-RET-002
- **Dependencies:**
  - US-TEN-001
  - US-TEN-004
  - US-IAM-009

**Acceptance Criteria**

**Scenario 1: Establish a rental obligation**

- **Given** a tenancy containing valid rental agreement
  terms.
- **When** an authorised agency staff member establishes
  the applicable rental obligation.
- **Then** the rental obligation is recorded.
- **And** the obligation reflects the applicable rental
  agreement terms.

**Scenario 2: Retrieve rental obligations**

- **Given** a tenancy containing existing rental obligations.
- **When** an authorised user retrieves the rental
  obligation information.
- **Then** the applicable rental obligations are displayed.

**Scenario 3: Modify a rental obligation**

- **Given** an existing rental obligation eligible for
  modification.
- **When** an authorised staff member submits a valid
  obligation change.
- **Then** the updated obligation is recorded.
- **And** the change has a defined effective date.

**Scenario 4: Future-effective rental obligation change**

- **Given** an existing rental obligation and an approved
  future-effective obligation change.
- **When** the applicable rental obligation is evaluated
  before the change takes effect.
- **Then** the existing obligation remains applicable.
- **And** the future obligation is not applied prematurely.

**Scenario 5: Effective rental obligation change**

- **Given** an approved rental obligation change with
  a defined effective date.
- **When** the obligation is evaluated on or after its
  effective date within its applicable period.
- **Then** the updated obligation is applied according
  to the relevant business rules.

**Scenario 6: Invalid rental obligation information**

- **Given** an authorised agency staff member.
- **When** the staff member submits rental obligation
  information that violates applicable validation rules.
- **Then** the operation is rejected.
- **And** no invalid rental obligation is established.

**Scenario 7: Conflicting rental obligation periods**

- **Given** a tenancy containing an existing rental
  obligation schedule.
- **When** a proposed change introduces a prohibited
  overlap between applicable rental obligation periods.
- **Then** the operation is rejected.
- **And** the obligation schedule remains consistent.

**Scenario 8: Historical rental obligation preservation**

- **Given** a tenancy containing amended rental obligations.
- **When** an authorised user retrieves historical
  obligation information.
- **Then** previous rental obligations remain accessible.
- **And** their applicable effective periods can be
  determined.

**Scenario 9: Consistency with rental agreement terms**

- **Given** a tenancy with established rental agreement
  terms.
- **When** the applicable rental obligations are evaluated.
- **Then** the obligations remain consistent with the
  relevant agreement terms.
- **And** inconsistent obligation changes are prevented.

**Scenario 10: Existing financial record preservation**

- **Given** a tenancy with rental charges generated from
  previously applicable rental obligations.
- **When** a rental obligation is validly amended.
- **Then** existing financial records are not implicitly
  overwritten.
- **And** any required financial adjustments are handled
  through authorised financial management operations.

**Scenario 11: Unauthorised rental obligation modification**

- **Given** a user without the required rental obligation
  management permissions.
- **When** the user attempts to establish or modify a
  rental obligation.
- **Then** the operation is rejected.
- **And** existing rental obligations remain unchanged.

### 3.5 FT-TEN-005 - Tenancy Documentation and History

#### Feature Description

Enables authorised users to manage documents associated
with tenancies and rental agreements and retrieve
historical tenancy records associated with rental units.

#### Feature Attributes

- **Parent Epic:** EP-TEN
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-010
  - FR-TEN-011
  - DR-STO-002
  - DR-RET-002
  - FR-IAM-009
- **Dependencies:**
  - US-TEN-001
  - US-TEN-004
  - US-TEN-008
  - US-IAM-009

#### Business Value

Preserves tenancy documentation and historical operational
information, supporting administrative continuity,
accountability and authorised access to previous rental
arrangements.

#### Associated User Stories

| Identifier | User Story               | Priority    | Release |
|------------|--------------------------|-------------|---------|
| US-TEN-010 | Manage Tenancy Documents | Should Have | MVP     |
| US-TEN-011 | View Tenancy History     | Must Have   | MVP     |

#### US-TEN-010 - Manage Tenancy Documents

**User Story**

As a property manager,
I want to upload, retrieve and manage documents associated
with tenancies and rental agreements,
so that relevant tenancy documentation can be maintained
within a centralised location.

**Attributes**

- **Parent Epic:** EP-TEN
- **Parent Feature:** FT-TEN-005
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-TEN, PER-OWN
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-010
  - DR-STO-002
  - FR-IAM-009
  - NFR-SEC-006
- **Dependencies:**
  - US-TEN-001
  - US-IAM-009
  - DR-STO-002

**Acceptance Criteria**

**Scenario 1: Upload a tenancy document**

- **Given** an authorised user and an existing tenancy.
- **When** the user uploads a valid supported document.
- **Then** the document is successfully stored.
- **And** the document is associated with the relevant
  tenancy.

**Scenario 2: Associate rental agreement documentation**

- **Given** a tenancy containing established rental
  agreement information.
- **When** an authorised user uploads applicable rental
  agreement documentation.
- **Then** the document is associated with the relevant
  tenancy and agreement context.

**Scenario 3: Retrieve tenancy documentation**

- **Given** a tenancy containing uploaded documents.
- **When** an authorised user retrieves the tenancy
  documentation.
- **Then** documents permitted by the user's access scope
  are available for retrieval.

**Scenario 4: Remove tenancy documentation**

- **Given** an existing tenancy document eligible for
  removal.
- **When** an authorised user removes the document.
- **Then** the document is no longer available through
  active tenancy documentation.
- **And** applicable retention and disposal requirements
  are respected.

**Scenario 5: Invalid document upload**

- **Given** an authorised user attempting to upload a
  tenancy document.
- **When** the user submits an unsupported or invalid
  document.
- **Then** the upload is rejected.
- **And** appropriate validation feedback is provided.

**Scenario 6: Historical documentation preservation**

- **Given** a tenancy containing retained historical
  documentation.
- **When** the tenancy is renewed or terminated.
- **Then** the retained documentation remains associated
  with the applicable tenancy or agreement context.
- **And** authorised historical retrieval remains possible.

**Scenario 7: Unauthorised document retrieval**

- **Given** a tenancy document outside a user's authorised
  access scope.
- **When** the user attempts to retrieve the document.
- **Then** access is denied.
- **And** protected document information is not disclosed.

**Scenario 8: Unauthorised document management**

- **Given** a user without the required tenancy document
  management permissions.
- **When** the user attempts to upload or remove a tenancy
  document.
- **Then** the operation is rejected.
- **And** existing tenancy documentation remains unchanged.

#### US-TEN-011 - View Tenancy History

**User Story**

As a property manager,
I want to retrieve historical tenancy records associated
with rental units,
so that previous rental arrangements and lifecycle
events remain available for operational reference.

**Attributes**

- **Parent Epic:** EP-TEN
- **Parent Feature:** FT-TEN-005
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-OWN, PER-TEN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-TEN-011
  - FR-TEN-006
  - FR-TEN-007
  - DR-RET-002
  - FR-IAM-009
- **Dependencies:**
  - US-PRP-004
  - US-TEN-001
  - US-TEN-008
  - US-IAM-009

**Acceptance Criteria**

**Scenario 1: Retrieve rental unit tenancy history**

- **Given** a rental unit containing historical tenancy
  records.
- **When** an authorised user retrieves its tenancy
  history.
- **Then** the historical tenancies within the user's
  authorised scope are returned.

**Scenario 2: Historical rental unit associations**

- **Given** a concluded tenancy.
- **When** an authorised user retrieves its historical
  information.
- **Then** the tenancy remains associated with its
  respective rental unit.

**Scenario 3: History following tenancy renewal**

- **Given** a tenancy that has been renewed.
- **When** an authorised user retrieves historical tenancy
  information.
- **Then** previous rental agreement information remains
  accessible.
- **And** historical and renewed agreement information
  can be distinguished.

**Scenario 4: History following tenancy termination**

- **Given** a tenancy that has been terminated.
- **When** an authorised user retrieves the rental unit's
  tenancy history.
- **Then** the terminated tenancy remains accessible.
- **And** applicable historical tenancy information is
  retained.

**Scenario 5: Historical tenant associations**

- **Given** a tenancy containing historical tenant
  associations.
- **When** an authorised user retrieves the applicable
  tenancy history.
- **Then** historical tenant participation information
  remains accessible according to the user's permissions.

**Scenario 6: Historical tenancy lifecycle information**

- **Given** a tenancy containing historical lifecycle
  events.
- **When** an authorised user retrieves the tenancy
  history.
- **Then** the applicable lifecycle information is
  available.
- **And** the sequence of historical events can be
  determined.

**Scenario 7: Rental unit without tenancy history**

- **Given** a rental unit without historical tenancy
  records.
- **When** an authorised user retrieves its tenancy
  history.
- **Then** an empty historical result is returned.
- **And** the operation completes without an unexpected
  error.

**Scenario 8: History following property archival**

- **Given** an archived property containing rental units
  with historical tenancy records.
- **When** an authorised user retrieves the applicable
  tenancy history.
- **Then** the retained historical tenancy records remain
  accessible.

**Scenario 9: Unauthorised historical tenancy retrieval**

- **Given** a user without access to particular historical
  tenancy records.
- **When** the user attempts to retrieve those records.
- **Then** access is denied.
- **And** protected historical information is not disclosed.

## 4. Requirement Traceability

The following table establishes traceability between
tenancy management functional requirements, features
and user stories.

| Requirement | Feature    | User Story | Priority    | Release |
|-------------|------------|------------|-------------|---------|
| FR-TEN-001  | FT-TEN-001 | US-TEN-001 | Must Have   | MVP     |
| FR-TEN-002  | FT-TEN-001 | US-TEN-002 | Must Have   | MVP     |
| FR-TEN-003  | FT-TEN-002 | US-TEN-003 | Must Have   | MVP     |
| FR-TEN-004  | FT-TEN-003 | US-TEN-004 | Must Have   | MVP     |
| FR-TEN-005  | FT-TEN-001 | US-TEN-005 | Must Have   | MVP     |
| FR-TEN-006  | FT-TEN-001 | US-TEN-006 | Must Have   | MVP     |
| FR-TEN-007  | FT-TEN-001 | US-TEN-007 | Must Have   | MVP     |
| FR-TEN-008  | FT-TEN-001 | US-TEN-008 | Must Have   | MVP     |
| FR-TEN-009  | FT-TEN-004 | US-TEN-009 | Must Have   | MVP     |
| FR-TEN-010  | FT-TEN-005 | US-TEN-010 | Should Have | MVP     |
| FR-TEN-011  | FT-TEN-005 | US-TEN-011 | Must Have   | MVP     |

Additional non-functional, data and technical requirements
shall be addressed through applicable acceptance criteria,
implementation tasks, architectural decisions and
verification activities.

## 5. Implementation Dependencies

Tenancy management depends on foundational identity,
agency and property management capabilities.

It establishes contractual and operational information
required by subsequent financial, maintenance,
communication and reporting functionality.

### 5.1 Proposed Implementation Sequence

| Sequence | Capability                                        | Backlog Reference      |
|----------|---------------------------------------------------|------------------------|
| 1        | Foundational identity and access management       | EP-IAM                 |
| 2        | Foundational agency management and data isolation | EP-AGY                 |
| 3        | Property and rental unit management               | EP-PRP                 |
| 4        | Tenancy creation and information management       | US-TEN-001, US-TEN-002 |
| 5        | Foundational tenancy lifecycle state management   | US-TEN-008             |
| 6        | Tenant association management                     | US-TEN-003             |
| 7        | Rental agreement management                       | US-TEN-004             |
| 8        | Rental obligation management                      | US-TEN-009             |
| 9        | Tenancy commencement                              | US-TEN-005             |
| 10       | Property occupancy and archival safeguards        | US-PRP-003, US-PRP-010 |
| 11       | Tenancy renewal and termination                   | US-TEN-006, US-TEN-007 |
| 12       | Historical tenancy retrieval                      | US-TEN-011             |
| 13       | Tenancy documentation management                  | US-TEN-010             |

This sequence represents an initial implementation proposal
and may be refined during system design and development
planning.

Foundational tenancy status management shall be established
before commencement, renewal and termination operations
are introduced.

Historical record preservation shall be implemented
alongside the operations that create or modify historical
information rather than deferred until the completion
of tenancy history retrieval functionality.

### 5.2 Cross-Epic Dependencies

| Epic   | Relationship                                                                                                    |
|--------|-----------------------------------------------------------------------------------------------------------------|
| EP-IAM | Provides authentication, stakeholder associations and resource-level access control.                            |
| EP-AGY | Provides organisational context, staff memberships and agency data isolation.                                   |
| EP-PRP | Provides properties and rental units and consumes tenancy information for occupancy and archival safeguards.    |
| EP-FIN | Consumes rental agreement terms, rental obligations and tenancy lifecycle information for financial operations. |
| EP-MNT | Uses tenancy and rental unit associations for applicable maintenance activities.                                |
| EP-COM | Uses tenancy and stakeholder associations for contextual communication.                                         |
| EP-INS | Uses tenancy information for applicable inspection activities.                                                  |
| EP-CMP | Uses tenancy and agreement information for applicable compliance obligations.                                   |
| EP-RPT | Uses tenancy lifecycle and occupancy information for reporting.                                                 |

### 5.3 Cross-Cutting Constraints

The following constraints shall be addressed throughout
tenancy management functionality:

- Organisational data isolation.
- Resource-level authorisation.
- Tenancy period conflict prevention.
- Concurrent operation consistency.
- Transaction atomicity.
- Valid lifecycle transitions.
- Historical record preservation.
- Effective-date consistency.
- Rental agreement and obligation consistency.
- Tenancy and occupancy consistency.
- Preservation of historical financial records.

Detailed domain constraints and lifecycle transition rules
shall be established within the Business Rules specification.

## 6. Release Summary

### 6.1 MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Epics        |         1 |           0 |     1 |
| Features     |         5 |           0 |     5 |
| User Stories |        10 |           1 |    11 |

### 6.2 Post-MVP Coverage

No Post-MVP user stories are currently defined within
this epic.

Additional tenancy management capabilities may be
introduced through subsequent backlog refinement and
approved scope changes.

Comprehensive inspection management, automated compliance
management and external payment processing are addressed
through their respective epics and release classifications.

### 6.3 Epic Completion Criteria

The epic shall be considered complete for the MVP release
when:

- All Must Have user stories have been implemented.
- All applicable acceptance criteria have been satisfied.
- All mandatory tenancy management requirements have
  been verified.
- Valid tenancies can be established for rental units.
- Conflicting tenancy periods are prevented.
- Concurrent tenancy operations maintain data consistency.
- Multiple tenants can be associated with a single tenancy.
- Duplicate tenant associations are prevented.
- Rental agreement terms can be established and maintained.
- Historical rental agreement terms remain accessible.
- Eligible tenancies can commence, renew and terminate.
- Invalid tenancy lifecycle transitions are prevented.
- Tenancy statuses accurately reflect applicable lifecycle
  events.
- Property and rental unit occupancy information remains
  consistent with applicable tenancy records.
- Rental obligations reflect applicable agreement terms.
- Rental obligation changes have defined effective dates.
- Historical rental obligations remain accessible.
- Historical tenancy and tenant association information
  is retained.
- Historical financial records are preserved following
  tenancy lifecycle events.
- Unauthorised tenancy access and modification are
  prevented.
- Applicable security and data integrity requirements
  have been satisfied.
- Relevant documentation and verification artefacts have
  been updated.
- No unresolved defects prevent release acceptance.
- Any deferred Should Have functionality has been
  documented.
