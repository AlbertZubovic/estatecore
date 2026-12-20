# EP-AGY - Agency and Organisation Management

[User Stories](README.md) | [User Roles and Personas](personas.md) | [Functional Requirements](../requirements/functional/agency-management.md)

## 1. Epic Overview

### 1.1 Description

The Agency and Organisation Management epic establishes the organisational foundation of EstateCore by enabling real estate agencies to register, configure and administer their independent operational environments.

This epic encompasses agency registration, profile management, organisational configuration, staff onboarding, membership administration and organisational data isolation.

### 1.2 Business Objectives

- Enable real estate agencies to establish independent organisational environments.
- Centralise agency administration and configuration.
- Streamline staff invitation and onboarding processes.
- Enable effective management of agency memberships and organisational roles.
- Prevent unauthorised access to agency-specific information.
- Establish the organisational foundation for subsequent operational capabilities.

### 1.3 Associated Personas

| Persona Identifier | Persona              | Relationship                                                        |
|--------------------|----------------------|---------------------------------------------------------------------|
| PER-AGY            | Agency Administrator | Primary persona responsible for agency administration.              |
| PER-MGR            | Property Manager     | Agency staff member requiring authorised organisational access.     |
| PER-OWN            | Property Owner       | External stakeholder benefiting from organisational data isolation. |
| PER-TEN            | Tenant               | External stakeholder benefiting from organisational data isolation. |
| PER-CON            | Contractor           | External stakeholder benefiting from organisational data isolation. |

### 1.4 Business Value

This epic enables agencies to operate independently within a shared application environment while maintaining control over their organisational information, staff memberships and access permissions.

The associated capabilities reduce administrative overhead, improve staff onboarding efficiency and establish secure organisational boundaries.

### 1.5 Scope

The scope of this epic includes:

- Agency registration.
- Agency profile management.
- Agency configuration management.
- Agency staff invitations.
- Invitation acceptance and staff onboarding.
- Agency membership retrieval.
- Organisational role assignment and modification.
- Agency membership removal and access revocation.
- Organisational data isolation.

### 1.6 Requirement References

- FR-AGY-001 - Agency Registration.
- FR-AGY-002 - Agency Profile Management.
- FR-AGY-003 - Agency Configuration Management.
- FR-AGY-004 - Agency Staff Invitation.
- FR-AGY-005 - Agency Invitation Acceptance.
- FR-AGY-006 - Agency Membership Retrieval.
- FR-AGY-007 - Agency Staff Role Management.
- FR-AGY-008 - Agency Membership Removal.
- FR-AGY-009 - Agency Data Isolation.

### 1.7 Dependencies

- FR-IAM-001 - User Registration.
- FR-IAM-002 - User Authentication.
- FR-IAM-007 - Role-Based Access Control.
- FR-IAM-009 - Resource-Level Access Control.
- TR-EXT-001 - Email Delivery Service.

Agency and organisation management shall be developed in coordination with user and access management functionality.

### 1.8 Release Coverage

- **Priority:** Must Have
- **Release:** MVP

## 2. Feature Catalogue

| Feature Identifier | Feature                               | Priority  | Release |
|--------------------|---------------------------------------|-----------|---------|
| FT-AGY-001         | Agency Registration and Configuration | Must Have | MVP     |
| FT-AGY-002         | Staff Invitation and Onboarding       | Must Have | MVP     |
| FT-AGY-003         | Agency Membership Management          | Must Have | MVP     |
| FT-AGY-004         | Agency Data Isolation                 | Must Have | MVP     |

## 3. Features and User Stories

### 3.1 FT-AGY-001 - Agency Registration and Configuration

#### Feature Description

Enables registered users to establish real estate agencies and authorised agency administrators to maintain organisational information and operational settings.

#### Feature Attributes

- **Parent Epic:** EP-AGY
- **Associated Personas:** PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-001
  - FR-AGY-002
  - FR-AGY-003
- **Dependencies:**
  - FR-IAM-001
  - FR-IAM-002
  - FR-IAM-007

#### Business Value

Provides agencies with independent organisational environments and centralised management of agency information and operational settings.

#### Associated User Stories

| Identifier | User Story                  | Priority    | Release |
|------------|-----------------------------|-------------|---------|
| US-AGY-001 | Register an Agency          | Must Have   | MVP     |
| US-AGY-002 | Manage Agency Profile       | Must Have   | MVP     |
| US-AGY-003 | Manage Agency Configuration | Should Have | MVP     |

#### US-AGY-001 - Register an Agency

**User Story**

As a prospective agency administrator,
I want to register a real estate agency within EstateCore,
so that I can establish an independent organisational environment for managing agency operations.

**Attributes**

- **Parent Epic:** EP-AGY
- **Parent Feature:** FT-AGY-001
- **Persona:** PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-001
- **Dependencies:**
  - FR-IAM-001
  - FR-IAM-002

**Acceptance Criteria**

**Scenario 1: Successful agency registration**

- **Given** an authenticated registered user.
- **When** the user submits valid agency registration information.
- **Then** a new agency is created.
- **And** the agency becomes available to the registering user.

**Scenario 2: Initial administrator assignment**

- **Given** a registered user successfully establishes an agency.
- **When** agency registration is completed.
- **Then** the registering user becomes an administrator of the newly created agency.

**Scenario 3: Invalid registration information**

- **Given** an authenticated registered user.
- **When** the user submits incomplete or invalid agency registration information.
- **Then** the registration is rejected.
- **And** appropriate validation feedback is provided.
- **And** no agency is created.

**Scenario 4: Unauthenticated registration attempt**

- **Given** an unauthenticated user.
- **When** the user attempts to register an agency.
- **Then** the operation is rejected.
- **And** no agency is created.

#### US-AGY-002 - Manage Agency Profile

**User Story**

As an agency administrator,
I want to view and update my agency's profile information,
so that organisational information remains accurate and current.

**Attributes**

- **Parent Epic:** EP-AGY
- **Parent Feature:** FT-AGY-001
- **Persona:** PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-002
- **Dependencies:**
  - US-AGY-001
  - FR-IAM-007

**Acceptance Criteria**

**Scenario 1: View agency profile**

- **Given** an authorised agency administrator.
- **When** the administrator accesses their agency's profile.
- **Then** the existing agency profile information is displayed.

**Scenario 2: Update agency profile**

- **Given** an authorised agency administrator.
- **When** the administrator submits valid profile changes.
- **Then** the changes are persisted.
- **And** the updated information is available upon subsequent retrieval.

**Scenario 3: Invalid profile changes**

- **Given** an authorised agency administrator.
- **When** the administrator submits invalid profile information.
- **Then** the changes are rejected.
- **And** appropriate validation feedback is provided.
- **And** the existing profile information remains unchanged.

**Scenario 4: Unauthorised profile modification**

- **Given** a user without the required administrative permissions.
- **When** the user attempts to modify an agency profile.
- **Then** the operation is rejected.
- **And** the agency profile remains unchanged.

#### US-AGY-003 - Manage Agency Configuration

**User Story**

As an agency administrator,
I want to manage my agency's operational settings,
so that EstateCore can support my agency's organisational requirements.

**Attributes**

- **Parent Epic:** EP-AGY
- **Parent Feature:** FT-AGY-001
- **Persona:** PER-AGY
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-003
- **Dependencies:**
  - US-AGY-001
  - FR-IAM-007

**Acceptance Criteria**

**Scenario 1: Update agency configuration**

- **Given** an authorised agency administrator.
- **When** the administrator submits valid changes to supported operational settings.
- **Then** the configuration changes are persisted.
- **And** the updated settings apply to the associated agency.

**Scenario 2: Invalid configuration changes**

- **Given** an authorised agency administrator.
- **When** the administrator submits invalid configuration values.
- **Then** the changes are rejected.
- **And** the existing configuration remains unchanged.

**Scenario 3: Configuration isolation**

- **Given** two independently registered agencies.
- **When** an administrator updates the configuration of their authorised agency.
- **Then** the configuration changes affect only that agency.
- **And** the configuration of the other agency remains unchanged.

**Scenario 4: Unauthorised configuration modification**

- **Given** a user without the required administrative permissions.
- **When** the user attempts to modify agency configuration.
- **Then** the operation is rejected.

### 3.2 FT-AGY-002 - Staff Invitation and Onboarding

#### Feature Description

Enables agency administrators to invite individuals to join their organisation and allows invited individuals to establish agency memberships through valid invitation acceptance.

#### Feature Attributes

- **Parent Epic:** EP-AGY
- **Associated Personas:** PER-AGY, PER-MGR
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-004
  - FR-AGY-005
- **Dependencies:**
  - FT-AGY-001
  - FR-IAM-001
  - FR-IAM-002
  - FR-IAM-007
  - TR-EXT-001

#### Business Value

Reduces manual staff onboarding activities and provides a controlled mechanism for establishing organisational memberships.

#### Associated User Stories

| Identifier | User Story                  | Priority  | Release |
|------------|-----------------------------|-----------|---------|
| US-AGY-004 | Invite Agency Staff         | Must Have | MVP     |
| US-AGY-005 | Accept an Agency Invitation | Must Have | MVP     |

#### US-AGY-004 - Invite Agency Staff

**User Story**

As an agency administrator,
I want to invite individuals to join my agency,
so that authorised staff members can participate in agency operations.

**Attributes**

- **Parent Epic:** EP-AGY
- **Parent Feature:** FT-AGY-002
- **Persona:** PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-004
- **Dependencies:**
  - US-AGY-001
  - FR-IAM-007
  - TR-EXT-001

**Acceptance Criteria**

**Scenario 1: Successful staff invitation**

- **Given** an authorised agency administrator.
- **When** the administrator submits valid invitation information.
- **Then** an invitation is created for the intended recipient.
- **And** the invitation is associated with the relevant agency.
- **And** the invitation is issued to the intended recipient.

**Scenario 2: Duplicate pending invitation**

- **Given** an existing pending invitation for an individual within an agency.
- **When** an administrator attempts to issue another invitation to the same individual for that agency.
- **Then** the duplicate invitation is rejected.
- **And** the existing invitation remains unchanged.

**Scenario 3: Invalid invitation information**

- **Given** an authorised agency administrator.
- **When** the administrator submits invalid invitation information.
- **Then** the invitation is rejected.
- **And** appropriate validation feedback is provided.

**Scenario 4: Unauthorised invitation attempt**

- **Given** a user without invitation management permissions.
- **When** the user attempts to issue an agency invitation.
- **Then** the operation is rejected.
- **And** no invitation is created.

#### US-AGY-005 - Accept an Agency Invitation

**User Story**

As an invited agency staff member,
I want to accept a valid agency invitation,
so that I can establish an agency membership and access authorised organisational resources.

**Attributes**

- **Parent Epic:** EP-AGY
- **Parent Feature:** FT-AGY-002
- **Persona:** PER-MGR or PER-AGY, as applicable
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-005
- **Dependencies:**
  - US-AGY-004
  - FR-IAM-001
  - FR-IAM-002

**Acceptance Criteria**

**Scenario 1: Successful invitation acceptance**

- **Given** an individual with a valid agency invitation and a registered user account.
- **When** the intended recipient accepts the invitation.
- **Then** an agency membership is established.
- **And** the invitation is recorded as accepted.
- **And** the user can access resources permitted by the resulting membership.

**Scenario 2: Expired invitation**

- **Given** an expired agency invitation.
- **When** an individual attempts to accept the invitation.
- **Then** the operation is rejected.
- **And** no agency membership is created.

**Scenario 3: Revoked invitation**

- **Given** a revoked agency invitation.
- **When** an individual attempts to accept the invitation.
- **Then** the operation is rejected.
- **And** no agency membership is created.

**Scenario 4: Previously accepted invitation**

- **Given** an invitation that has already been accepted.
- **When** an individual attempts to accept the invitation again.
- **Then** the operation is rejected.
- **And** no duplicate agency membership is created.

**Scenario 5: Unintended invitation recipient**

- **Given** a valid invitation issued to a specific individual.
- **When** a different individual attempts to accept the invitation.
- **Then** the operation is rejected.
- **And** no unauthorised agency membership is created.

### 3.3 FT-AGY-003 - Agency Membership Management

#### Feature Description

Enables authorised agency administrators to retrieve agency memberships, manage organisational roles and remove memberships when organisational access is no longer required.

#### Feature Attributes

- **Parent Epic:** EP-AGY
- **Associated Personas:** PER-AGY, PER-MGR
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-006
  - FR-AGY-007
  - FR-AGY-008
- **Dependencies:**
  - FT-AGY-001
  - FR-IAM-007
  - FR-IAM-009

#### Business Value

Provides agencies with centralised control over staff access, organisational responsibilities and membership administration while reducing the risk of outdated or unauthorised access permissions.

#### Associated User Stories

| Identifier | User Story                  | Priority  | Release |
|------------|-----------------------------|-----------|---------|
| US-AGY-006 | View Agency Memberships     | Must Have | MVP     |
| US-AGY-007 | Manage Agency Staff Roles   | Must Have | MVP     |
| US-AGY-008 | Remove an Agency Membership | Must Have | MVP     |

#### US-AGY-006 - View Agency Memberships

**User Story**

As an agency administrator,
I want to view my agency's memberships and associated roles,
so that I can understand who has organisational access and their assigned responsibilities.

**Attributes**

- **Parent Epic:** EP-AGY
- **Parent Feature:** FT-AGY-003
- **Persona:** PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-006
- **Dependencies:**
  - US-AGY-001
  - FR-IAM-007

**Acceptance Criteria**

**Scenario 1: Retrieve agency memberships**

- **Given** an authorised agency administrator and existing agency memberships.
- **When** the administrator accesses the agency membership list.
- **Then** memberships belonging to the authorised agency are displayed.
- **And** each membership includes its associated role and status.

**Scenario 2: Unauthorised membership retrieval**

- **Given** a user without the required membership management permissions.
- **When** the user attempts to retrieve agency memberships.
- **Then** the operation is rejected.

**Scenario 3: Cross-agency membership retrieval**

- **Given** an administrator authorised to manage one agency but not another.
- **When** the administrator retrieves agency memberships.
- **Then** memberships belonging to the unauthorised agency are not disclosed.

#### US-AGY-007 - Manage Agency Staff Roles

**User Story**

As an agency administrator,
I want to assign and modify organisational roles for agency staff,
so that staff members have access appropriate to their responsibilities.

**Attributes**

- **Parent Epic:** EP-AGY
- **Parent Feature:** FT-AGY-003
- **Persona:** PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-007
  - FR-IAM-007
- **Dependencies:**
  - US-AGY-006
  - FR-IAM-007

**Acceptance Criteria**

**Scenario 1: Successful role assignment**

- **Given** an authorised agency administrator and an existing agency membership.
- **When** the administrator assigns a valid organisational role.
- **Then** the role assignment is persisted.
- **And** the assigned role is reflected in the membership information.

**Scenario 2: Permission changes following role modification**

- **Given** an existing agency staff member.
- **When** an authorised administrator modifies the member's organisational role.
- **Then** subsequent authorisation decisions reflect the updated role.
- **And** permissions no longer granted by the updated role are revoked unless granted through another valid access relationship.

**Scenario 3: Unauthorised role assignment**

- **Given** a user without the required role management permissions.
- **When** the user attempts to assign or modify an organisational role.
- **Then** the operation is rejected.
- **And** the existing role assignment remains unchanged.

**Scenario 4: Protection of the final agency administrator**

- **Given** an agency with exactly one administrator.
- **When** a role modification would leave the agency without an administrator.
- **Then** the operation is rejected.
- **And** the existing administrator retains their administrative role.

#### US-AGY-008 - Remove an Agency Membership

**User Story**

As an agency administrator,
I want to remove an individual's agency membership,
so that organisational access is revoked when it is no longer required.

**Attributes**

- **Parent Epic:** EP-AGY
- **Parent Feature:** FT-AGY-003
- **Persona:** PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-008
- **Dependencies:**
  - US-AGY-006
  - FR-IAM-007
  - FR-IAM-009

**Acceptance Criteria**

**Scenario 1: Successful membership removal**

- **Given** an authorised agency administrator and a removable agency membership.
- **When** the administrator removes the membership.
- **Then** the membership is removed from active agency access.
- **And** the affected individual loses access granted by that membership.

**Scenario 2: Preservation of other agency memberships**

- **Given** an individual with memberships in multiple agencies.
- **When** an authorised administrator removes the individual's membership from one agency.
- **Then** access granted by the removed membership is revoked.
- **And** memberships in other agencies remain unaffected.

**Scenario 3: Protection of the final agency administrator**

- **Given** an agency with exactly one administrator.
- **When** an attempt is made to remove the final administrator's membership.
- **Then** the operation is rejected.
- **And** the agency retains its administrator.

**Scenario 4: Unauthorised membership removal**

- **Given** a user without the required membership management permissions.
- **When** the user attempts to remove an agency membership.
- **Then** the operation is rejected.
- **And** the existing membership remains unchanged.

### 3.4 FT-AGY-004 - Agency Data Isolation

#### Feature Description

Establishes logical isolation between independent agency environments and ensures agency-specific operations remain restricted to authorised organisational contexts.

#### Feature Attributes

- **Parent Epic:** EP-AGY
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
  - PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-009
  - FR-IAM-007
  - FR-IAM-009
  - NFR-SEC-004
  - DR-ISO-001
  - DR-ISO-002
  - DR-ISO-003
- **Dependencies:**
  - FT-AGY-001
  - FR-IAM-002
  - FR-IAM-007
  - FR-IAM-009

#### Business Value

Protects confidential organisational information, prevents unauthorised cross-agency operations and establishes trust in EstateCore's multi-tenant operating environment.

#### Associated User Stories

| Identifier | User Story                       | Priority  | Release |
|------------|----------------------------------|-----------|---------|
| US-AGY-009 | Maintain Independent Agency Data | Must Have | MVP     |

#### US-AGY-009 - Maintain Independent Agency Data

**User Story**

As an agency administrator,
I want my agency's information to remain isolated from unauthorised organisations,
so that confidential operational information is protected from unauthorised access and modification.

**Attributes**

- **Parent Epic:** EP-AGY
- **Parent Feature:** FT-AGY-004
- **Persona:** PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-AGY-009
  - FR-IAM-009
  - NFR-SEC-004
  - DR-ISO-001
  - DR-ISO-002
  - DR-ISO-003
- **Dependencies:**
  - US-AGY-001
  - FR-IAM-002
  - FR-IAM-007
  - FR-IAM-009

**Acceptance Criteria**

**Scenario 1: Authorised agency operations**

- **Given** a user with appropriate permissions within an agency.
- **When** the user performs an authorised agency-specific operation.
- **Then** the operation succeeds within the authorised organisational context.

**Scenario 2: Unauthorised cross-agency data retrieval**

- **Given** two independent agencies and a user authorised to access only one agency.
- **When** the user attempts to retrieve information belonging to the unauthorised agency.
- **Then** the operation is rejected.
- **And** unauthorised organisational information is not disclosed.

**Scenario 3: Unauthorised cross-agency data modification**

- **Given** a user without access to a particular agency.
- **When** the user attempts to create, modify or remove resources within that agency.
- **Then** the operation is rejected.
- **And** the unauthorised agency's information remains unchanged.

**Scenario 4: Multiple authorised agency memberships**

- **Given** a user with valid memberships in multiple agencies.
- **When** the user performs an agency-specific operation within an authorised organisational context.
- **Then** the operation is evaluated against the user's permissions within that agency.
- **And** permissions associated with another agency do not grant additional access.

**Scenario 5: Cross-agency resource association**

- **Given** two independent agencies containing agency-specific resources.
- **When** a user attempts to establish a prohibited relationship between resources belonging to different agencies.
- **Then** the operation is rejected.
- **And** no invalid cross-agency relationship is established.

**Scenario 6: Access following membership removal**

- **Given** a user whose agency membership has been removed and who has no other valid access relationship with that agency.
- **When** the user attempts to access protected agency resources.
- **Then** the operation is rejected.
- **And** access to other authorised agencies remains unaffected.

## 4. Requirement Traceability

The following table establishes traceability between agency management functional requirements, features and user stories.

| Requirement | Feature    | User Story | Priority    | Release |
|-------------|------------|------------|-------------|---------|
| FR-AGY-001  | FT-AGY-001 | US-AGY-001 | Must Have   | MVP     |
| FR-AGY-002  | FT-AGY-001 | US-AGY-002 | Must Have   | MVP     |
| FR-AGY-003  | FT-AGY-001 | US-AGY-003 | Should Have | MVP     |
| FR-AGY-004  | FT-AGY-002 | US-AGY-004 | Must Have   | MVP     |
| FR-AGY-005  | FT-AGY-002 | US-AGY-005 | Must Have   | MVP     |
| FR-AGY-006  | FT-AGY-003 | US-AGY-006 | Must Have   | MVP     |
| FR-AGY-007  | FT-AGY-003 | US-AGY-007 | Must Have   | MVP     |
| FR-AGY-008  | FT-AGY-003 | US-AGY-008 | Must Have   | MVP     |
| FR-AGY-009  | FT-AGY-004 | US-AGY-009 | Must Have   | MVP     |

Additional non-functional, data and technical requirements shall be addressed through applicable acceptance criteria, implementation tasks, architectural decisions and verification activities.

## 5. Implementation Dependencies

Agency and organisation management provides foundational capabilities required by other EstateCore epics.

The following implementation sequence is proposed:

| Sequence | Capability                                           | Dependency             |
|----------|------------------------------------------------------|------------------------|
| 1        | User registration and authentication                 | EP-IAM                 |
| 2        | Agency registration                                  | US-AGY-001             |
| 3        | Foundational agency authorisation and data isolation | FT-AGY-004             |
| 4        | Agency profile and configuration management          | US-AGY-002, US-AGY-003 |
| 5        | Staff invitation and onboarding                      | FT-AGY-002             |
| 6        | Agency membership management                         | FT-AGY-003             |

This sequence represents an initial implementation proposal and may be refined during system design and development planning.

Organisational data isolation shall be implemented alongside agency-specific functionality rather than deferred until the completion of the epic.

## 6. Release Summary

### 6.1 MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Epics        |         1 |           0 |     1 |
| Features     |         4 |           0 |     4 |
| User Stories |         8 |           1 |     9 |

### 6.2 Post-MVP Coverage

No Post-MVP user stories are currently defined within this epic.

Additional agency management capabilities may be introduced through subsequent backlog refinement and approved scope changes.

### 6.3 Epic Completion Criteria

The epic shall be considered complete for the MVP release when:

- All Must Have user stories have been implemented.
- All applicable acceptance criteria have been satisfied.
- All mandatory agency management requirements have been verified.
- Agency registration and administration functionality operates correctly.
- Staff invitation and membership management functionality operates correctly.
- Unauthorised cross-agency access is prevented.
- Applicable security and data integrity requirements have been satisfied.
- Relevant documentation and verification artefacts have been updated.
- No unresolved defects prevent release acceptance.
- Any deferred Should Have functionality has been documented.
