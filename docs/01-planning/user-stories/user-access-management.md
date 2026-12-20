# EP-IAM - User and Access Management

[User Stories](README.md) | [User Roles and Personas](personas.md) | [Functional Requirements](../requirements/functional/user-access-management.md)

## 1. Epic Overview

### 1.1 Description

The User and Access Management epic establishes the identity,
authentication and authorisation capabilities of EstateCore.

This epic enables individuals to establish and manage user
accounts, authenticate securely, recover account access and
interact with system functionality according to their assigned
roles, organisational memberships and stakeholder associations.

### 1.2 Business Objectives

- Enable individuals to establish and manage user accounts.
- Provide secure authentication and session management.
- Enable users to maintain their personal information.
- Provide secure password management and account recovery.
- Enforce role-based access control.
- Establish authorised stakeholder associations.
- Prevent unauthorised access to protected resources.
- Establish a consistent security foundation for all operational
  capabilities.

### 1.3 Associated Personas

| Persona Identifier | Persona                | Relationship                                                     |
|--------------------|------------------------|------------------------------------------------------------------|
| PER-PLA            | Platform Administrator | Requires secure platform-level authentication and authorisation. |
| PER-AGY            | Agency Administrator   | Requires secure access to agency administration functionality.   |
| PER-MGR            | Property Manager       | Requires authorised access to operational resources.             |
| PER-OWN            | Property Owner         | Requires access to ownership-associated resources.               |
| PER-TEN            | Tenant                 | Requires access to tenancy-associated resources.                 |
| PER-CON            | Contractor             | Requires access to assigned maintenance resources.               |

### 1.4 Business Value

This epic establishes a secure and consistent identity and
access management foundation across EstateCore.

The associated capabilities protect confidential information,
reduce unauthorised access risks and enable stakeholders to
interact with the system according to their operational
responsibilities.

### 1.5 Scope

The scope of this epic includes:

- User account registration.
- User authentication.
- User logout and session termination.
- Personal profile management.
- Password management.
- Account recovery.
- Role-based access control.
- Stakeholder association management.
- Resource-level access control.

### 1.6 Requirement References

- FR-IAM-001 - User Registration.
- FR-IAM-002 - User Authentication.
- FR-IAM-003 - User Logout.
- FR-IAM-004 - User Profile Management.
- FR-IAM-005 - Password Management.
- FR-IAM-006 - Account Recovery.
- FR-IAM-007 - Role-Based Access Control.
- FR-IAM-008 - Stakeholder Association Management.
- FR-IAM-009 - Resource-Level Access Control.

### 1.7 Dependencies

- NFR-SEC-001 - Authentication Security.
- NFR-SEC-002 - Password Security.
- NFR-SEC-003 - Authorisation Enforcement.
- NFR-SEC-004 - Multi-Tenant Security.
- NFR-SEC-007 - Session and Credential Management.
- NFR-SEC-008 - Security Event Auditing.
- TR-EXT-001 - Email Delivery Service.

Organisational authorisation and stakeholder association
capabilities shall be developed in coordination with the
Agency and Organisation Management epic and relevant
operational epics.

Foundational user registration and authentication shall not
depend on the prior completion of agency-specific functionality.

### 1.8 Release Coverage

- **Priority:** Must Have
- **Release:** MVP

## 2. Feature Catalogue

| Feature Identifier | Feature                                      | Priority  | Release |
|--------------------|----------------------------------------------|-----------|---------|
| FT-IAM-001         | User Registration and Authentication         | Must Have | MVP     |
| FT-IAM-002         | User Profile and Account Security            | Must Have | MVP     |
| FT-IAM-003         | Role-Based Access Management                 | Must Have | MVP     |
| FT-IAM-004         | Stakeholder Associations and Resource Access | Must Have | MVP     |

## 3. Features and User Stories

### 3.1 FT-IAM-001 - User Registration and Authentication

#### Feature Description

Enables individuals to establish user accounts, authenticate
using valid account credentials and securely terminate
authenticated sessions.

#### Feature Attributes

- **Parent Epic:** EP-IAM
- **Associated Personas:**
  - PER-PLA
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
  - PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-001
  - FR-IAM-002
  - FR-IAM-003
  - NFR-SEC-001
  - NFR-SEC-002
  - NFR-SEC-007
- **Dependencies:**
  - TR-APP-001
  - TR-APP-002
  - TR-DBS-001

#### Business Value

Provides stakeholders with a consistent and secure mechanism
for establishing their identities and accessing EstateCore.

#### Associated User Stories

| Identifier | User Story                  | Priority  | Release |
|------------|-----------------------------|-----------|---------|
| US-IAM-001 | Register a User Account     | Must Have | MVP     |
| US-IAM-002 | Authenticate a User Account | Must Have | MVP     |
| US-IAM-003 | Log Out of EstateCore       | Must Have | MVP     |

#### US-IAM-001 - Register a User Account

**User Story**

As a prospective EstateCore user,
I want to register a personal user account,
so that I can establish my identity and participate in
authorised system activities.

**Attributes**

- **Parent Epic:** EP-IAM
- **Parent Feature:** FT-IAM-001
- **Persona:** PER-AGY, PER-MGR, PER-OWN, PER-TEN or PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-001
  - NFR-SEC-002
  - DR-INT-003
- **Dependencies:** None identified at the user story level.

**Acceptance Criteria**

**Scenario 1: Successful user registration**

- **Given** an individual without an existing account.
- **When** the individual submits valid registration information.
- **Then** a new user account is created.
- **And** the account is associated with the supplied email address.

**Scenario 2: Invalid registration information**

- **Given** an individual attempting to register an account.
- **When** the individual submits incomplete or invalid information.
- **Then** the registration is rejected.
- **And** appropriate validation feedback is provided.
- **And** no user account is created.

**Scenario 3: Duplicate email address**

- **Given** an existing user account associated with an email address.
- **When** an individual attempts to register another account using
  the same email address.
- **Then** the duplicate registration is rejected.
- **And** no duplicate user account is created.

**Scenario 4: Invalid registration password**

- **Given** an individual attempting to register an account.
- **When** the individual supplies a password that does not satisfy
  the defined password requirements.
- **Then** the registration is rejected.
- **And** appropriate password validation feedback is provided.

**Scenario 5: Registration without privileged access**

- **Given** an individual successfully registering a user account.
- **When** the registration process is completed.
- **Then** the account does not automatically receive platform-level
  administrative privileges or agency-specific access permissions.

#### US-IAM-002 - Authenticate a User Account

**User Story**

As a registered EstateCore user,
I want to authenticate using my account credentials,
so that I can securely access functionality and resources
available to me.

**Attributes**

- **Parent Epic:** EP-IAM
- **Parent Feature:** FT-IAM-001
- **Persona:** All personas
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-002
  - NFR-SEC-001
  - NFR-SEC-007
- **Dependencies:**
  - US-IAM-001

**Acceptance Criteria**

**Scenario 1: Successful authentication**

- **Given** an existing enabled user account.
- **When** the user submits valid account credentials.
- **Then** an authenticated session is established.
- **And** the user can access functionality permitted by their
  applicable permissions.

**Scenario 2: Invalid credentials**

- **Given** an individual attempting to authenticate.
- **When** the individual submits invalid account credentials.
- **Then** authentication is rejected.
- **And** no authenticated session is established.

**Scenario 3: Disabled user account**

- **Given** an existing disabled user account.
- **When** the user submits otherwise valid account credentials.
- **Then** authentication is rejected.
- **And** no authenticated session is established.

**Scenario 4: Unauthenticated resource access**

- **Given** an individual without a valid authenticated session.
- **When** the individual attempts to access functionality requiring
  authentication.
- **Then** access is denied.
- **And** protected information is not disclosed.

#### US-IAM-003 - Log Out of EstateCore

**User Story**

As an authenticated EstateCore user,
I want to terminate my current authenticated session,
so that my account cannot be accessed through that session
after I have finished using the system.

**Attributes**

- **Parent Epic:** EP-IAM
- **Parent Feature:** FT-IAM-001
- **Persona:** All personas
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-003
  - NFR-SEC-007
- **Dependencies:**
  - US-IAM-002

**Acceptance Criteria**

**Scenario 1: Successful logout**

- **Given** an authenticated user.
- **When** the user initiates logout.
- **Then** the current authenticated session is terminated.
- **And** the user is no longer authenticated through that session.

**Scenario 2: Reuse of a terminated session**

- **Given** a previously terminated authenticated session.
- **When** an attempt is made to access protected functionality
  using that session.
- **Then** access is denied.
- **And** protected information is not disclosed.

**Scenario 3: Authentication following logout**

- **Given** a user who has successfully logged out.
- **When** the user subsequently authenticates using valid credentials.
- **Then** a new authenticated session is established.

### 3.2 FT-IAM-002 - User Profile and Account Security

#### Feature Description

Enables authenticated users to maintain their personal profile
information, change their account passwords and recover account
access through a secure password reset process.

#### Feature Attributes

- **Parent Epic:** EP-IAM
- **Associated Personas:** All personas
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-004
  - FR-IAM-005
  - FR-IAM-006
  - NFR-SEC-002
  - NFR-SEC-007
  - NFR-PRV-004
- **Dependencies:**
  - FT-IAM-001
  - TR-EXT-001

#### Business Value

Provides stakeholders with control over their personal account
information and account security while reducing administrative
intervention in routine account management activities.

#### Associated User Stories

| Identifier | User Story              | Priority  | Release |
|------------|-------------------------|-----------|---------|
| US-IAM-004 | Manage Personal Profile | Must Have | MVP     |
| US-IAM-005 | Change Account Password | Must Have | MVP     |
| US-IAM-006 | Recover Account Access  | Must Have | MVP     |

#### US-IAM-004 - Manage Personal Profile

**User Story**

As an authenticated EstateCore user,
I want to view and update my personal profile information,
so that my account information remains accurate and current.

**Attributes**

- **Parent Epic:** EP-IAM
- **Parent Feature:** FT-IAM-002
- **Persona:** All personas
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-004
  - NFR-PRV-004
- **Dependencies:**
  - US-IAM-002

**Acceptance Criteria**

**Scenario 1: Retrieve personal profile**

- **Given** an authenticated user.
- **When** the user accesses their personal profile.
- **Then** the existing profile information is displayed.

**Scenario 2: Update personal profile**

- **Given** an authenticated user.
- **When** the user submits valid changes to permitted profile
  attributes.
- **Then** the changes are persisted.
- **And** the updated information is available upon subsequent
  retrieval.

**Scenario 3: Invalid profile information**

- **Given** an authenticated user.
- **When** the user submits invalid profile information.
- **Then** the changes are rejected.
- **And** appropriate validation feedback is provided.
- **And** the existing profile information remains unchanged.

**Scenario 4: Unauthorised profile modification**

- **Given** an authenticated user without administrative permissions
  to modify another user's profile.
- **When** the user attempts to modify that profile.
- **Then** the operation is rejected.
- **And** the other user's profile remains unchanged.

**Scenario 5: Modification of protected attributes**

- **Given** an authenticated user.
- **When** the user attempts to modify protected account attributes
  through personal profile management.
- **Then** the unauthorised changes are rejected.
- **And** existing account permissions remain unchanged.

#### US-IAM-005 - Change Account Password

**User Story**

As an authenticated EstateCore user,
I want to change my account password securely,
so that I can maintain control over my account security.

**Attributes**

- **Parent Epic:** EP-IAM
- **Parent Feature:** FT-IAM-002
- **Persona:** All personas
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-005
  - NFR-SEC-002
  - NFR-SEC-007
- **Dependencies:**
  - US-IAM-002

**Acceptance Criteria**

**Scenario 1: Successful password change**

- **Given** an authenticated user.
- **When** the user supplies their correct current password and a
  valid new password.
- **Then** the account password is successfully updated.
- **And** the new password can be used for subsequent authentication.

**Scenario 2: Incorrect current password**

- **Given** an authenticated user.
- **When** the user supplies an incorrect current password.
- **Then** the password change is rejected.
- **And** the existing password remains unchanged.

**Scenario 3: Invalid new password**

- **Given** an authenticated user who has supplied their correct
  current password.
- **When** the user supplies a new password that does not satisfy
  the defined password requirements.
- **Then** the password change is rejected.
- **And** appropriate validation feedback is provided.

**Scenario 4: Authentication using the previous password**

- **Given** a user who has successfully changed their password.
- **When** an authentication attempt is made using the previous
  password.
- **Then** authentication is rejected.

**Scenario 5: Unauthenticated password change**

- **Given** an individual without a valid authenticated session.
- **When** the individual attempts to use the authenticated password
  change functionality.
- **Then** the operation is rejected.

#### US-IAM-006 - Recover Account Access

**User Story**

As a registered EstateCore user who has lost access to my account,
I want to securely reset my account password,
so that I can regain access without requiring manual administrative
intervention.

**Attributes**

- **Parent Epic:** EP-IAM
- **Parent Feature:** FT-IAM-002
- **Persona:** All personas
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-006
  - NFR-SEC-001
  - NFR-SEC-002
  - NFR-SEC-007
  - TR-EXT-001
- **Dependencies:**
  - US-IAM-001
  - TR-EXT-001

**Acceptance Criteria**

**Scenario 1: Initiate account recovery**

- **Given** a registered user who cannot authenticate.
- **When** the user submits an account recovery request.
- **Then** a password recovery process is initiated.
- **And** recovery instructions are issued through the authorised
  account recovery channel.

**Scenario 2: Successful password reset**

- **Given** a valid and unused password recovery request.
- **When** the user successfully verifies account ownership and
  supplies a valid new password.
- **Then** the account password is updated.
- **And** the recovery request is recorded as used.
- **And** the user can authenticate using the new password, provided
  the account is enabled.

**Scenario 3: Expired recovery request**

- **Given** an expired password recovery request.
- **When** an individual attempts to reset the account password
  using that request.
- **Then** the operation is rejected.
- **And** the existing account password remains unchanged.

**Scenario 4: Previously used recovery request**

- **Given** a password recovery request that has already been used.
- **When** an individual attempts to reuse that request.
- **Then** the operation is rejected.
- **And** the account password remains unchanged.

**Scenario 5: Invalid account ownership verification**

- **Given** an individual attempting to reset an account password.
- **When** the individual fails to provide valid proof of account
  ownership.
- **Then** the password reset is rejected.

**Scenario 6: Invalid replacement password**

- **Given** a valid password recovery request and successful account
  ownership verification.
- **When** the user supplies a password that does not satisfy the
  defined password requirements.
- **Then** the password reset is rejected.
- **And** appropriate validation feedback is provided.

**Scenario 7: Account enumeration prevention**

- **Given** an individual submitting account recovery requests.
- **When** requests are submitted for registered and unregistered
  email addresses.
- **Then** the externally observable responses do not disclose
  whether an account exists for either address.

### 3.3 FT-IAM-003 - Role-Based Access Management

#### Feature Description

Restricts access to EstateCore functionality according to
the roles and permissions assigned to users within their
applicable access contexts.

#### Feature Attributes

- **Parent Epic:** EP-IAM
- **Associated Personas:** All personas
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-007
  - FR-AGY-007
  - NFR-SEC-003
  - NFR-SEC-004
- **Dependencies:**
  - FT-IAM-001
  - US-AGY-001

#### Business Value

Ensures users can perform activities appropriate to their
operational responsibilities while preventing unauthorised
operations and privilege escalation.

#### Associated User Stories

| Identifier | User Story                           | Priority  | Release |
|------------|--------------------------------------|-----------|---------|
| US-IAM-007 | Access Role-Authorised Functionality | Must Have | MVP     |

#### US-IAM-007 - Access Role-Authorised Functionality

**User Story**

As an EstateCore user,
I want my access permissions to reflect my assigned roles
and operational responsibilities,
so that I can perform authorised activities without compromising
the security of other users or organisations.

**Attributes**

- **Parent Epic:** EP-IAM
- **Parent Feature:** FT-IAM-003
- **Persona:** All personas
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-007
  - FR-AGY-007
  - NFR-SEC-003
  - NFR-SEC-004
- **Dependencies:**
  - US-IAM-002
  - US-AGY-001

**Acceptance Criteria**

**Scenario 1: Authorised operation**

- **Given** an authenticated user with a role permitting a
  particular operation within the applicable access context.
- **When** the user attempts to perform that operation.
- **Then** the role-based authorisation check succeeds.
- **And** the operation may proceed subject to other applicable
  validation and resource-level access controls.

**Scenario 2: Unauthorised operation**

- **Given** an authenticated user whose assigned roles do not
  permit a particular operation.
- **When** the user attempts to perform that operation.
- **Then** the operation is rejected.
- **And** no unauthorised changes are persisted.

**Scenario 3: Role modification**

- **Given** a user with an existing organisational role.
- **When** an authorised administrator modifies the user's role.
- **Then** subsequent authorisation decisions reflect the updated
  role assignment.

**Scenario 4: Context-specific role enforcement**

- **Given** a user holding different roles within multiple agencies.
- **When** the user performs an agency-specific operation.
- **Then** authorisation is evaluated within the applicable agency
  context.
- **And** permissions associated with another agency do not grant
  additional access.

**Scenario 5: Unauthorised privilege escalation**

- **Given** an authenticated user without privileged role management
  permissions.
- **When** the user attempts to assign additional privileges to
  themselves or another user.
- **Then** the operation is rejected.
- **And** existing role assignments remain unchanged.

**Scenario 6: Separation of platform and agency privileges**

- **Given** a user holding agency-level administrative permissions
  without platform-level administrative permissions.
- **When** the user attempts to perform a platform administration
  operation.
- **Then** the operation is rejected.

### 3.4 FT-IAM-004 - Stakeholder Associations and Resource Access

#### Feature Description

Enables authorised users to establish and maintain stakeholder
associations and restricts access to individual resources
according to applicable permissions, organisational memberships
and stakeholder relationships.

#### Feature Attributes

- **Parent Epic:** EP-IAM
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
  - PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-008
  - FR-IAM-009
  - FR-AGY-009
  - NFR-SEC-003
  - NFR-SEC-004
  - DR-ISO-001
  - DR-ISO-002
  - DR-ISO-003
- **Dependencies:**
  - FT-IAM-001
  - FT-IAM-003
  - US-AGY-001
  - Relevant operational resources and domain relationships.

#### Business Value

Provides stakeholders with access to information relevant to
their legitimate operational relationships while protecting
confidential information belonging to unrelated users,
properties and organisations.

#### Associated User Stories

| Identifier | User Story                      | Priority  | Release |
|------------|---------------------------------|-----------|---------|
| US-IAM-008 | Manage Stakeholder Associations | Must Have | MVP     |
| US-IAM-009 | Access Authorised Resources     | Must Have | MVP     |

#### US-IAM-008 - Manage Stakeholder Associations

**User Story**

As an authorised agency administrator or property manager,
I want to establish and manage associations between stakeholders
and relevant operational resources,
so that stakeholders can participate in activities appropriate
to their legitimate relationships.

**Attributes**

- **Parent Epic:** EP-IAM
- **Parent Feature:** FT-IAM-004
- **Persona:** PER-AGY, PER-MGR
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-008
  - FR-IAM-009
  - DR-INT-004
  - DR-ISO-002
- **Dependencies:**
  - US-IAM-001
  - US-IAM-007
  - US-AGY-001
  - Relevant operational resources.

**Acceptance Criteria**

**Scenario 1: Establish a stakeholder association**

- **Given** an authorised user, an existing stakeholder and a valid
  operational resource.
- **When** the user establishes a permitted stakeholder association.
- **Then** the association is successfully created.
- **And** the association references the relevant stakeholder
  and operational resource.

**Scenario 2: Retrieve stakeholder associations**

- **Given** an authorised user and existing stakeholder associations.
- **When** the user retrieves the associations for an authorised
  operational resource.
- **Then** the applicable associations are displayed.
- **And** unauthorised associations are not disclosed.

**Scenario 3: Modify a stakeholder association**

- **Given** an existing stakeholder association and an authorised user.
- **When** the user submits a valid and permitted modification.
- **Then** the changes are persisted.
- **And** subsequent retrieval reflects the updated association.

**Scenario 4: Remove a stakeholder association**

- **Given** an existing removable stakeholder association.
- **When** an authorised user removes the association.
- **Then** the association no longer grants active resource access.
- **And** historical information is retained where required by
  applicable data retention and business rules.

**Scenario 5: Invalid stakeholder association**

- **Given** an authorised user attempting to establish an association.
- **When** the supplied relationship violates applicable domain
  constraints or references an invalid resource.
- **Then** the operation is rejected.
- **And** no invalid association is established.

**Scenario 6: Unauthorised stakeholder association management**

- **Given** a user without the required association management
  permissions.
- **When** the user attempts to establish, modify or remove a
  stakeholder association.
- **Then** the operation is rejected.
- **And** existing associations remain unchanged.

**Scenario 7: Prohibited cross-agency association**

- **Given** resources belonging to independent agency environments.
- **When** a user attempts to establish a relationship that violates
  organisational data isolation rules.
- **Then** the operation is rejected.
- **And** no prohibited cross-agency relationship is established.

#### US-IAM-009 - Access Authorised Resources

**User Story**

As an EstateCore user,
I want to access resources associated with my authorised
organisational memberships and stakeholder relationships,
so that I can perform relevant activities without accessing
confidential information outside my responsibilities.

**Attributes**

- **Parent Epic:** EP-IAM
- **Parent Feature:** FT-IAM-004
- **Persona:** All personas
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-IAM-009
  - FR-IAM-007
  - FR-AGY-009
  - NFR-SEC-003
  - NFR-SEC-004
  - DR-ISO-001
  - DR-ISO-003
- **Dependencies:**
  - US-IAM-002
  - US-IAM-007
  - US-IAM-008
  - US-AGY-001
  - Relevant operational resources.

**Acceptance Criteria**

**Scenario 1: Authorised resource retrieval**

- **Given** an authenticated user with the required permissions
  and a valid access relationship to a resource.
- **When** the user attempts to retrieve that resource.
- **Then** the resource information permitted by the user's
  access scope is returned.

**Scenario 2: Unauthorised resource retrieval**

- **Given** an authenticated user without a valid access
  relationship to a protected resource.
- **When** the user attempts to retrieve that resource.
- **Then** access is denied.
- **And** protected resource information is not disclosed.

**Scenario 3: Authorised resource modification**

- **Given** an authenticated user with the required modification
  permissions and a valid resource access relationship.
- **When** the user submits a valid resource modification.
- **Then** the modification is permitted subject to applicable
  business rules.
- **And** the valid changes are persisted.

**Scenario 4: Unauthorised resource modification**

- **Given** an authenticated user without the required resource
  modification permissions.
- **When** the user attempts to modify the resource.
- **Then** the operation is rejected.
- **And** the existing resource remains unchanged.

**Scenario 5: Access following association removal**

- **Given** a user whose stakeholder association has been removed
  and who has no other valid access relationship to the resource.
- **When** the user attempts to access the resource.
- **Then** access is denied.

**Scenario 6: Authorised resource collection retrieval**

- **Given** a collection containing both authorised and unauthorised
  resources.
- **When** an authenticated user retrieves the collection.
- **Then** only resources within the user's authorised access scope
  are returned.
- **And** unauthorised resource information is not disclosed.

**Scenario 7: Direct resource identifier manipulation**

- **Given** an authenticated user with access to a particular
  operational resource.
- **When** the user attempts to access an unauthorised resource
  by substituting its identifier.
- **Then** the operation is rejected.
- **And** protected resource information is not disclosed.

**Scenario 8: Stakeholder-specific resource access**

- **Given** property owners, tenants and contractors with distinct
  authorised stakeholder associations.
- **When** each stakeholder accesses EstateCore resources.
- **Then** each stakeholder can access only the resources and
  information permitted by their applicable access relationships.
- **And** unrelated stakeholder information remains protected.

## 4. Requirement Traceability

The following table establishes traceability between user
and access management functional requirements, features
and user stories.

| Requirement | Feature    | User Story | Priority  | Release |
|-------------|------------|------------|-----------|---------|
| FR-IAM-001  | FT-IAM-001 | US-IAM-001 | Must Have | MVP     |
| FR-IAM-002  | FT-IAM-001 | US-IAM-002 | Must Have | MVP     |
| FR-IAM-003  | FT-IAM-001 | US-IAM-003 | Must Have | MVP     |
| FR-IAM-004  | FT-IAM-002 | US-IAM-004 | Must Have | MVP     |
| FR-IAM-005  | FT-IAM-002 | US-IAM-005 | Must Have | MVP     |
| FR-IAM-006  | FT-IAM-002 | US-IAM-006 | Must Have | MVP     |
| FR-IAM-007  | FT-IAM-003 | US-IAM-007 | Must Have | MVP     |
| FR-IAM-008  | FT-IAM-004 | US-IAM-008 | Must Have | MVP     |
| FR-IAM-009  | FT-IAM-004 | US-IAM-009 | Must Have | MVP     |

Additional non-functional, data and technical requirements
shall be addressed through applicable acceptance criteria,
implementation tasks, architectural decisions and verification
activities.

## 5. Implementation Dependencies

User and access management establishes foundational capabilities
required throughout EstateCore.

The following implementation sequence is proposed:

| Sequence | Capability                                               | Backlog Reference      |
|----------|----------------------------------------------------------|------------------------|
| 1        | User account registration                                | US-IAM-001             |
| 2        | Authentication and session termination                   | US-IAM-002, US-IAM-003 |
| 3        | Agency registration and initial administrator assignment | US-AGY-001             |
| 4        | Foundational role-based authorisation                    | US-IAM-007             |
| 5        | Organisational data isolation                            | US-AGY-009             |
| 6        | Personal profile and password management                 | US-IAM-004, US-IAM-005 |
| 7        | Account recovery                                         | US-IAM-006             |
| 8        | Stakeholder association management                       | US-IAM-008             |
| 9        | Resource-level access control                            | US-IAM-009             |

This sequence represents an initial implementation proposal
and may be refined during system design and development
planning.

Authentication and foundational authorisation controls shall
be established before protected functionality is made available.

Agency registration, organisational role management and
agency-specific authorisation shall be developed in a
coordinated manner.

Stakeholder association management and resource-level access
control shall be extended progressively as operational
resources are introduced through subsequent epics.

Security controls shall not be deferred until the completion
of the epic.

## 6. Release Summary

### 6.1 MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Epics        |         1 |           0 |     1 |
| Features     |         4 |           0 |     4 |
| User Stories |         9 |           0 |     9 |

### 6.2 Post-MVP Coverage

No Post-MVP user stories are currently defined within this epic.

Additional identity and access management capabilities may
be introduced through subsequent backlog refinement and
approved scope changes.

### 6.3 Epic Completion Criteria

The epic shall be considered complete for the MVP release when:

- All Must Have user stories have been implemented.
- All applicable acceptance criteria have been satisfied.
- All mandatory user and access management requirements have
  been verified.
- User registration and authentication functionality operates
  correctly.
- Authenticated sessions can be securely terminated.
- Personal profile and password management functionality
  operates correctly.
- Secure account recovery functionality operates correctly.
- Role-based authorisation is consistently enforced.
- Stakeholder associations can be established and maintained.
- Resource-level access restrictions are consistently enforced.
- Unauthorised privilege escalation is prevented.
- Applicable security, privacy and data integrity requirements
  have been satisfied.
- Relevant documentation and verification artefacts have
  been updated.
- No unresolved defects prevent release acceptance.
