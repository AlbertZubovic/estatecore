# User and Access Management Business Rules

[Business Rules Specification](README.md) | [Cross-Domain Business Rules](cross-domain.md) | [Functional Requirements](../requirements/functional/user-access-management.md) | [Epics, Features and User Stories](../user-stories/user-access-management.md)

## 1. Introduction

### 1.1 Purpose

This document establishes the business rules governing user identity, account management, authentication, account security, authorisation and stakeholder access within EstateCore.

The purpose of these rules is to ensure that users possess valid and distinguishable identities, maintain appropriate account security and access business functionality only within their explicitly authorised scope.

These rules establish the business foundations for EstateCore's identity and access management capabilities and support consistent enforcement of organisational isolation, role-based permissions and resource-level access restrictions.

### 1.2 Scope

This specification establishes business rules governing:

- User registration.
- Global user identity.
- Email address uniqueness.
- User account lifecycle.
- Authentication eligibility.
- Authentication failure handling.
- Session validity and termination.
- User profile management.
- Password management.
- Account recovery.
- Role-based access control.
- Organisational access contexts.
- Permission evaluation.
- Stakeholder associations.
- Resource-level access control.
- Access revocation.
- Historical stakeholder access.
- Identity and access management accountability.

These rules primarily support the Minimum Viable Product (MVP) and shall remain applicable to subsequent functionality where relevant.

### 1.3 Associated Epic

- **Epic Identifier:** EP-IAM
- **Epic Name:** User and Access Management
- **Epic Specification:** [User and Access Management](../user-stories/user-access-management.md)

### 1.4 Associated Personas

| Persona Identifier | Persona                | Relationship                                                             |
|--------------------|------------------------|--------------------------------------------------------------------------|
| PER-PLA            | Platform Administrator | Administers platform-level user accounts and permissions.                |
| PER-AGY            | Agency Administrator   | Administers authorised agency memberships and staff permissions.         |
| PER-MGR            | Property Manager       | Accesses authorised property management functionality.                   |
| PER-OWN            | Property Owner         | Accesses information associated with authorised ownership relationships. |
| PER-TEN            | Tenant                 | Accesses information associated with authorised tenancy participation.   |
| PER-CON            | Contractor             | Accesses information associated with authorised maintenance assignments. |

### 1.5 References

| Reference                                                                                       | Description                                                                    |
|-------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| [Project Scope](../scope.md)                                                                    | Establishes project objectives and functional boundaries.                      |
| [User and Access Management Requirements](../requirements/functional/user-access-management.md) | Establishes functional identity and access management requirements.            |
| [Non-Functional Requirements](../requirements/non-functional.md)                                | Establishes applicable security, privacy and reliability requirements.         |
| [Data Requirements](../requirements/data.md)                                                    | Establishes applicable identity, integrity and data preservation requirements. |
| [User and Access Management Epic](../user-stories/user-access-management.md)                    | Establishes associated features, user stories and acceptance criteria.         |
| [User Roles and Personas](../user-stories/personas.md)                                          | Establishes stakeholder responsibilities and access boundaries.                |
| [Cross-Domain Business Rules](cross-domain.md)                                                  | Establishes shared business invariants.                                        |
| [Business Rule Conventions](README.md#2-business-rule-conventions)                              | Establishes business rule documentation conventions.                           |

## 2. Business Rule Catalogue

| Identifier | Business Rule                               | Category      | Enforcement | Release |
|------------|---------------------------------------------|---------------|-------------|---------|
| BR-IAM-001 | Global User Identity                        | Structural    | Mandatory   | MVP     |
| BR-IAM-002 | User Email Address Uniqueness               | Constraint    | Mandatory   | MVP     |
| BR-IAM-003 | Email Address Normalisation                 | Operational   | Mandatory   | MVP     |
| BR-IAM-004 | User Registration Eligibility               | Operational   | Mandatory   | MVP     |
| BR-IAM-005 | Initial Account Permissions                 | Authorisation | Mandatory   | MVP     |
| BR-IAM-006 | Account Email Ownership Verification        | Operational   | Mandatory   | MVP     |
| BR-IAM-007 | User Account Lifecycle                      | Lifecycle     | Mandatory   | MVP     |
| BR-IAM-008 | Account Suspension Boundaries               | Authorisation | Mandatory   | MVP     |
| BR-IAM-009 | Authentication Eligibility                  | Authorisation | Mandatory   | MVP     |
| BR-IAM-010 | Authentication Credential Validity          | Constraint    | Mandatory   | MVP     |
| BR-IAM-011 | Authentication Failure Confidentiality      | Operational   | Mandatory   | MVP     |
| BR-IAM-012 | Authentication Attempt Restrictions         | Constraint    | Mandatory   | MVP     |
| BR-IAM-013 | Authenticated Session Validity              | Constraint    | Mandatory   | MVP     |
| BR-IAM-014 | Session Expiration                          | Temporal      | Mandatory   | MVP     |
| BR-IAM-015 | User Logout                                 | Operational   | Mandatory   | MVP     |
| BR-IAM-016 | Security-Related Session Revocation         | Operational   | Conditional | MVP     |
| BR-IAM-017 | Personal Profile Management                 | Authorisation | Mandatory   | MVP     |
| BR-IAM-018 | Account Email Address Changes               | Operational   | Conditional | MVP     |
| BR-IAM-019 | Password Eligibility                        | Constraint    | Mandatory   | MVP     |
| BR-IAM-020 | Password Confidentiality                    | Constraint    | Mandatory   | MVP     |
| BR-IAM-021 | Authenticated Password Changes              | Operational   | Mandatory   | MVP     |
| BR-IAM-022 | Account Recovery Eligibility                | Operational   | Mandatory   | MVP     |
| BR-IAM-023 | Account Recovery Credential Validity        | Constraint    | Mandatory   | MVP     |
| BR-IAM-024 | Account Recovery Credential Consumption     | Lifecycle     | Mandatory   | MVP     |
| BR-IAM-025 | Account Recovery Consequences               | Operational   | Mandatory   | MVP     |
| BR-IAM-026 | Role Assignment Scope                       | Structural    | Mandatory   | MVP     |
| BR-IAM-027 | Role and Permission Evaluation              | Authorisation | Mandatory   | MVP     |
| BR-IAM-028 | Permission Denial by Default                | Authorisation | Mandatory   | MVP     |
| BR-IAM-029 | Permission Delegation Boundaries            | Authorisation | Mandatory   | MVP     |
| BR-IAM-030 | Organisational Context Selection            | Authorisation | Mandatory   | MVP     |
| BR-IAM-031 | Independent Organisational Permissions      | Authorisation | Mandatory   | MVP     |
| BR-IAM-032 | Stakeholder Association Eligibility         | Structural    | Mandatory   | MVP     |
| BR-IAM-033 | Stakeholder Association Uniqueness          | Constraint    | Mandatory   | MVP     |
| BR-IAM-034 | Stakeholder Association Effective Periods   | Temporal      | Conditional | MVP     |
| BR-IAM-035 | Stakeholder Association Termination         | Lifecycle     | Mandatory   | MVP     |
| BR-IAM-036 | Resource-Level Access Eligibility           | Authorisation | Mandatory   | MVP     |
| BR-IAM-037 | Information-Level Access Restrictions       | Authorisation | Mandatory   | MVP     |
| BR-IAM-038 | Collection and Search Access Restrictions   | Authorisation | Mandatory   | MVP     |
| BR-IAM-039 | Historical Stakeholder Access               | Authorisation | Conditional | MVP     |
| BR-IAM-040 | Access Revocation Consistency               | Authorisation | Mandatory   | MVP     |
| BR-IAM-041 | Identity and Access Activity Accountability | Historical    | Mandatory   | MVP     |
| BR-IAM-042 | Account History Preservation                | Historical    | Mandatory   | MVP     |

## 3. User Identity and Registration

### BR-IAM-001 - Global User Identity

**Rule Statement**

Each registered user must possess a global user identity that remains independent of their agency memberships, stakeholder associations and assigned operational roles.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency Membership, Stakeholder Association
- **Requirement References:** FR-IAM-001, FR-IAM-008, DR-INT-001
- **User Story References:** US-IAM-001, US-IAM-008
- **Related Business Rules:** BR-GLB-004, BR-GLB-005

**Rationale**

Allow a user to participate in multiple organisational and stakeholder contexts without requiring separate accounts for each context.

**Conditions**

A global user identity may be associated with:

- Multiple agency memberships.
- Multiple property ownership relationships.
- Multiple tenancy participation relationships.
- Multiple contractor associations.
- Explicit platform-level permissions.

A user's global identity must not independently establish agency membership or operational permissions.

Changes to an associated role or relationship must not require creation of a replacement user identity.

**Verification Criteria**

- A user may participate in multiple authorised organisational contexts using one account.
- Removing an agency membership does not remove the global user identity.
- Stakeholder associations reference the applicable global user identity.
- Changes to operational roles do not change user identity.

### BR-IAM-002 - User Email Address Uniqueness

**Rule Statement**

A normalised email address must not be associated with multiple registered user accounts simultaneously.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Email Address
- **Requirement References:** FR-IAM-001, DR-INT-003
- **User Story References:** US-IAM-001
- **Related Business Rules:** BR-GLB-007, BR-IAM-003

**Rationale**

Prevent ambiguous authentication identities and account recovery destinations.

**Conditions**

Email address uniqueness applies across the entire EstateCore platform rather than within individual agencies.

Suspended accounts continue to participate in email address uniqueness evaluation.

An email address associated with an existing account must not be used to create a duplicate account when the user joins another agency.

Email address reuse following permanent account disposal requires an explicitly approved policy.

**Violation Handling**

Operations introducing duplicate normalised email addresses must be rejected without disclosing unnecessary information about the existing account.

**Verification Criteria**

- Duplicate email registration is prevented.
- Email uniqueness is enforced across agencies.
- Suspended accounts retain their email uniqueness reservation.
- Concurrent registration attempts cannot establish duplicate accounts.
- Email address changes cannot introduce duplicate account identities.

### BR-IAM-003 - Email Address Normalisation

**Rule Statement**

Email addresses must be interpreted consistently across registration, authentication, account recovery, invitation acceptance and account modification operations.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Email Address, Agency Invitation
- **Requirement References:** FR-IAM-001, FR-IAM-002, FR-IAM-006, DR-VAL-002
- **User Story References:** US-IAM-001, US-IAM-002, US-IAM-006
- **Related Business Rules:** BR-IAM-002

**Rationale**

Prevent inconsistent account identification caused by differences in email address representation.

**Conditions**

The proposed MVP email normalisation policy shall:

- Remove leading and trailing whitespace.
- Validate the supported email address format.
- Apply case-insensitive account identification.
- Apply the same normalisation behaviour across relevant operations.

Provider-specific transformations must not be applied without an explicitly supported policy.

Such transformations include:

- Removing periods from local email address components.
- Removing plus-addressing suffixes.
- Treating different email domains as equivalent.

The original deliverable email address may be preserved separately from its normalised account identifier.

**Examples**

| Email Address A        | Email Address B       | Proposed Interpretation        |
|------------------------|-----------------------|--------------------------------|
| user@example.com       | USER@example.com      | Equivalent account identifiers |
| user@example.com       | user@example.org      | Distinct account identifiers   |
| user@example.com       | user+work@example.com | Distinct account identifiers   |
| first.last@example.com | firstlast@example.com | Distinct account identifiers   |

**Verification Criteria**

- Equivalent supported email representations resolve consistently.
- Registration and authentication apply consistent normalisation.
- Account recovery uses the same identity interpretation.
- Provider-specific aliases are not automatically merged.
- Normalisation does not introduce duplicate account identities.

### BR-IAM-004 - User Registration Eligibility

**Rule Statement**

A user account may be registered only when all applicable registration information, identity and credential requirements are satisfied.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Registration Information
- **Requirement References:** FR-IAM-001, DR-VAL-001, DR-VAL-002
- **User Story References:** US-IAM-001
- **Related Business Rules:** BR-GLB-008, BR-IAM-002, BR-IAM-019

**Rationale**

Ensure registered accounts contain valid information and satisfy applicable account security requirements.

**Conditions**

Registration must establish:

- Required personal identification information.
- A valid and unique email address.
- An eligible authentication credential.
- Required account lifecycle information.

Registration does not require an existing agency membership unless a specific registration workflow explicitly requires one.

Invitation-based registration must additionally satisfy applicable invitation eligibility conditions.

**Violation Handling**

Invalid registration attempts must not establish partially registered operational accounts.

**Verification Criteria**

- Registration succeeds when all required conditions are satisfied.
- Registration with missing mandatory information is rejected.
- Registration with invalid credentials is rejected.
- Duplicate registration is prevented.
- Failed registration does not establish unintended permissions.

### BR-IAM-005 - Initial Account Permissions

**Rule Statement**

Registration of a global user account must not independently grant agency-level, stakeholder-level or platform-level administrative permissions.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Role, Permission, Agency Membership
- **Requirement References:** FR-IAM-001, FR-IAM-007, FR-ADM-003
- **User Story References:** US-IAM-001, US-IAM-007
- **Related Business Rules:** BR-GLB-009, BR-GLB-011, BR-IAM-026

**Rationale**

Prevent privilege escalation through ordinary account registration.

**Conditions**

A newly registered account may access only explicitly permitted account-level functionality until additional operational permissions are established.

Additional permissions must originate from an approved operation, including:

- Agency registration.
- Valid agency invitation acceptance.
- Authorised stakeholder association.
- Authorised platform permission assignment.

Agency registration may establish an initial agency administrator membership as part of the applicable agency creation operation.

**Verification Criteria**

- Ordinary registration does not grant administrative privileges.
- Registration cannot assign arbitrary operational roles.
- Newly registered users cannot access unrelated agency information.
- Additional permissions originate from explicitly authorised operations.

### BR-IAM-006 - Account Email Ownership Verification

**Rule Statement**

A user must establish control of their registered email address before that address may be treated as a verified account identity or trusted account recovery destination.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Email Address, Verification Credential
- **Requirement References:** FR-IAM-001, FR-IAM-006, NFR-SEC-001
- **User Story References:** US-IAM-001, US-IAM-006
- **Related Business Rules:** BR-IAM-004, BR-IAM-007, BR-IAM-018

**Rationale**

Reduce account impersonation and prevent reliance on unverified communication destinations.

**Conditions**

The proposed account activation policy requires email ownership verification before unrestricted authenticated functionality becomes available.

Verification credentials must:

- Be associated with the intended account and email address.
- Have a finite validity period.
- Be usable only for their intended verification purpose.
- Become invalid following successful consumption.
- Become invalid when the associated verification request is superseded.

A successful verification operation must not independently grant operational roles or stakeholder access.

**Violation Handling**

Invalid, expired or previously consumed verification credentials must not establish verified account status.

**Verification Criteria**

- Valid verification establishes email ownership status.
- Expired verification credentials are rejected.
- Verification credentials cannot be reused.
- Verification for one account cannot verify another account.
- Verification does not independently grant operational permissions.

## 4. User Account Lifecycle

### BR-IAM-007 - User Account Lifecycle

**Rule Statement**

A user account must possess a valid lifecycle state and may transition between account states only through explicitly permitted account lifecycle operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, User Account
- **Requirement References:** FR-IAM-001, FR-IAM-002, FR-ADM-002
- **User Story References:** US-IAM-001, US-IAM-002
- **Related Business Rules:** BR-GLB-025, BR-IAM-006, BR-IAM-008

**Rationale**

Establish consistent account eligibility throughout registration, activation, suspension and reactivation.

**Conditions**

The proposed MVP account lifecycle includes:

- Pending Verification.
- Active.
- Suspended.

Account verification information and administrative suspension information must remain distinguishable.

Authentication failures and temporary authentication restrictions do not independently change the administrative account lifecycle state.

Account recovery does not independently establish an account lifecycle transition.

**Violation Handling**

Undefined or unauthorised account lifecycle transitions must be rejected.

**Verification Criteria**

- Registered accounts enter an appropriate initial lifecycle state.
- Eligible verified accounts may become active.
- Authorised suspension prevents protected account access.
- Reactivation restores only otherwise eligible account functionality.
- Account recovery cannot bypass account lifecycle restrictions.

### BR-IAM-008 - Account Suspension Boundaries

**Rule Statement**

Suspension of a global user account must prevent the user from exercising protected account functionality across all organisational and stakeholder contexts.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency Membership, Stakeholder Association, Session
- **Requirement References:** FR-IAM-002, FR-ADM-002, NFR-SEC-003
- **User Story References:** US-IAM-002, US-IAM-009
- **Related Business Rules:** BR-GLB-012, BR-IAM-007, BR-IAM-016

**Rationale**

Ensure platform-level account restrictions remain effective across the user's entire operational scope.

**Conditions**

Account suspension must prevent:

- New authenticated operational sessions.
- Protected agency operations.
- Protected stakeholder operations.
- Protected platform administrative operations.
- Continued use of existing authenticated access.

Account suspension must not automatically:

- Delete agency memberships.
- Terminate tenancy participation.
- Remove property ownership relationships.
- Cancel contractor assignments.
- Cancel financial obligations.
- Delete historical information.

Agency suspension and agency membership removal are distinct operations with narrower organisational scope.

**Verification Criteria**

- Suspended accounts cannot authenticate for protected operations.
- Existing sessions cannot bypass account suspension.
- Account suspension applies across all associated agencies.
- Historical relationships and business obligations remain preserved.
- Reactivation does not restore previously revoked permissions or sessions.

## 5. Authentication

### BR-IAM-009 - Authentication Eligibility

**Rule Statement**

A user may establish an authenticated operational session only when their identity, credentials and applicable account eligibility conditions are valid.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Authentication Credential, Session
- **Requirement References:** FR-IAM-002, NFR-SEC-001
- **User Story References:** US-IAM-002
- **Related Business Rules:** BR-IAM-007, BR-IAM-008, BR-IAM-010

**Rationale**

Prevent authentication by invalid, unverified or administratively restricted accounts.

**Conditions**

Authentication eligibility requires:

- A valid registered account identity.
- Valid authentication credentials.
- An eligible account lifecycle state.
- Satisfaction of applicable verification requirements.
- Satisfaction of applicable authentication attempt restrictions.

Successful authentication establishes identity but does not independently establish agency or resource access.

**Verification Criteria**

- Eligible users with valid credentials can authenticate.
- Invalid credentials are rejected.
- Suspended accounts cannot establish protected sessions.
- Unverified accounts cannot establish unrestricted operational sessions.
- Authentication does not bypass resource authorisation.

### BR-IAM-010 - Authentication Credential Validity

**Rule Statement**

Authentication must succeed only when the submitted authentication credentials satisfy the applicable credential verification requirements.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Authentication Credential
- **Requirement References:** FR-IAM-002, NFR-SEC-001, NFR-SEC-002
- **User Story References:** US-IAM-002
- **Related Business Rules:** BR-IAM-009, BR-IAM-020

**Rationale**

Ensure authenticated identity is established through valid credential verification.

**Conditions**

Credential verification must not rely solely on:

- Knowledge of a user identifier.
- Knowledge of an email address.
- Knowledge of an agency identifier.
- Possession of an expired or revoked credential.
- Previously established but invalidated authentication state.

Password verification must use the applicable secure credential verification mechanism.

**Verification Criteria**

- Valid credentials authenticate eligible accounts.
- Incorrect credentials do not authenticate accounts.
- Expired or revoked credentials are rejected.
- User identifiers alone cannot establish authentication.

### BR-IAM-011 - Authentication Failure Confidentiality

**Rule Statement**

Authentication failures must not disclose unnecessary information that allows an unauthorised actor to determine whether a particular account exists or identify its confidential security state.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Authentication Attempt, User Account
- **Requirement References:** NFR-SEC-001, NFR-PRV-002
- **User Story References:** US-IAM-002
- **Related Business Rules:** BR-GLB-035, BR-IAM-012

**Rationale**

Reduce account enumeration and targeted authentication abuse.

**Conditions**

Unauthenticated failure responses must not unnecessarily distinguish between:

- Nonexistent accounts.
- Incorrect credentials.
- Suspended accounts.
- Other confidential account eligibility conditions.

Detailed failure information may be retained within appropriately protected security records.

**Verification Criteria**

- Authentication failure responses do not unnecessarily reveal account existence.
- Confidential account states are not disclosed to unauthorised actors.
- Detailed security information remains restricted.
- Failure handling does not expose authentication credentials.

### BR-IAM-012 - Authentication Attempt Restrictions

**Rule Statement**

Repeated unsuccessful authentication attempts must be subject to explicitly defined restrictions that reduce credential guessing and authentication abuse.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Authentication Attempt, User Account
- **Requirement References:** NFR-SEC-001, NFR-SEC-006
- **User Story References:** US-IAM-002
- **Related Business Rules:** BR-IAM-009, BR-IAM-011, BR-IAM-041

**Rationale**

Protect user accounts against repeated unauthorised authentication attempts.

**Conditions**

The authentication restriction policy must establish:

- Applicable attempt evaluation criteria.
- Attempt evaluation periods.
- Temporary restriction conditions.
- Restriction expiration conditions.
- Permitted recovery behaviour.
- Applicable security event recording.

Temporary authentication restrictions must remain distinguishable from administrative account suspension.

Restriction behaviour must consider the risk of malicious actors deliberately preventing legitimate users from accessing their accounts.

Specific thresholds and restriction durations shall be established during security design.

**Verification Criteria**

- Repeated unsuccessful attempts trigger the applicable restrictions.
- Restricted attempts cannot bypass the established policy.
- Temporary restrictions expire according to the applicable policy.
- Authentication restrictions do not silently establish administrative suspension.
- Relevant security events are recorded.

## 6. Session Management

### BR-IAM-013 - Authenticated Session Validity

**Rule Statement**

An authenticated session may authorise protected operations only while its authentication state and associated account eligibility remain valid.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Session, Authentication Credential
- **Requirement References:** FR-IAM-002, NFR-SEC-007
- **User Story References:** US-IAM-002, US-IAM-009
- **Related Business Rules:** BR-IAM-009, BR-IAM-014, BR-IAM-016

**Rationale**

Prevent expired, revoked or otherwise invalid authentication state from authorising protected operations.

**Conditions**

Session validity requires:

- An identifiable authenticated user.
- An eligible account lifecycle state.
- Satisfaction of applicable session validity periods.
- Absence of effective session revocation.
- Satisfaction of applicable security conditions.

A valid session does not guarantee authorisation for a particular operation or resource.

**Verification Criteria**

- Valid sessions establish authenticated identity.
- Expired sessions cannot authorise protected operations.
- Revoked sessions cannot authorise protected operations.
- Sessions associated with suspended accounts are rejected.
- Resource permissions remain independently evaluated.

### BR-IAM-014 - Session Expiration

**Rule Statement**

Authenticated sessions and associated authentication credentials must be subject to explicitly defined validity periods.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Session, Authentication Credential
- **Requirement References:** NFR-SEC-007
- **User Story References:** US-IAM-002, US-IAM-003
- **Related Business Rules:** BR-GLB-013, BR-IAM-013

**Rationale**

Limit the duration for which previously established authentication state remains usable.

**Conditions**

The applicable session policy must establish:

- Maximum session validity.
- Inactivity expiration behaviour, where applicable.
- Credential renewal eligibility.
- Reauthentication conditions.
- Expiration boundary semantics.

Expired authentication state must not be extended without satisfying the applicable renewal or reauthentication conditions.

Specific durations shall be established during security design.

**Verification Criteria**

- Authentication state expires according to the applicable policy.
- Expired credentials cannot authorise protected operations.
- Credential renewal follows the applicable eligibility conditions.
- Session expiration is evaluated consistently at its defined boundaries.

### BR-IAM-015 - User Logout

**Rule Statement**

A successful logout operation must terminate the authenticated session targeted by that operation.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Session
- **Requirement References:** FR-IAM-003, NFR-SEC-007
- **User Story References:** US-IAM-003
- **Related Business Rules:** BR-IAM-013, BR-IAM-016

**Rationale**

Allow users to terminate their authenticated access reliably.

**Conditions**

Logout must invalidate the targeted session and its associated authentication credentials.

Removing authentication information from the user interface alone does not constitute complete session termination.

Ordinary logout applies to the targeted session unless an explicitly supported all-session logout operation is requested.

Logout must not:

- Delete the user account.
- Remove agency memberships.
- Remove stakeholder associations.
- Change assigned permissions.
- Terminate unrelated business obligations.

**Verification Criteria**

- Successful logout invalidates the targeted session.
- Previously invalidated authentication credentials cannot restore that session.
- Unrelated sessions remain unaffected by ordinary session-specific logout.
- Logout does not modify operational relationships or account identity.

### BR-IAM-016 - Security-Related Session Revocation

**Rule Statement**

Existing authenticated sessions must be revoked when an applicable security-related event requires termination of previously established authentication state.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** User, Session, Security Event
- **Requirement References:** FR-IAM-005, FR-IAM-006, NFR-SEC-007
- **User Story References:** US-IAM-005, US-IAM-006
- **Related Business Rules:** BR-GLB-012, BR-IAM-008, BR-IAM-013

**Rationale**

Prevent continued use of authentication state that is no longer considered trustworthy.

**Conditions**

Security-related session revocation may apply following:

- Account suspension.
- Successful password recovery.
- Successful password modification.
- Confirmed credential compromise.
- Authorised administrative session termination.

The proposed MVP policy requires all previously established sessions to be revoked following successful password recovery or password modification.

A new authenticated session may be established only through an eligible authentication operation.

Agency membership removal and role modification must revoke affected operational access but do not necessarily require termination of the user's entire global session.

**Verification Criteria**

- Applicable security events revoke the required sessions.
- Revoked sessions cannot authorise subsequent protected operations.
- Password recovery invalidates previously established sessions.
- Account reactivation does not restore revoked sessions.
- Agency-specific access revocation does not unnecessarily terminate unrelated organisational access.

## 7. User Profile Management

### BR-IAM-017 - Personal Profile Management

**Rule Statement**

An authenticated user may modify only the personal profile information explicitly designated as user-editable.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, User Profile
- **Requirement References:** FR-IAM-004, DR-VAL-004
- **User Story References:** US-IAM-004
- **Related Business Rules:** BR-GLB-008, BR-GLB-010, BR-IAM-018

**Rationale**

Allow users to maintain personal information without modifying protected account or operational attributes.

**Conditions**

User-editable profile information may include:

- Personal display information.
- Contact information.
- Supported personal preferences.

Ordinary profile modification must not permit changes to:

- Global user identity.
- Account lifecycle state.
- Platform administrative permissions.
- Agency membership roles.
- Stakeholder association eligibility.
- Credential verification state.
- Protected audit information.

Security-sensitive information must be modified through its applicable dedicated operation.

**Verification Criteria**

- Users may modify permitted personal profile attributes.
- Users cannot modify another user's profile without explicit authorisation.
- Protected account attributes cannot be modified through ordinary profile operations.
- Invalid profile information is rejected.

### BR-IAM-018 - Account Email Address Changes

**Rule Statement**

A registered account email address may be changed only through an authorised operation that preserves account identity, email uniqueness and verified ownership requirements.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** User, Email Address, Verification Credential
- **Requirement References:** FR-IAM-004, FR-IAM-006, NFR-SEC-001
- **User Story References:** US-IAM-004, US-IAM-006
- **Related Business Rules:** BR-IAM-002, BR-IAM-003, BR-IAM-006

**Rationale**

Prevent unauthorised account takeover through modification of the account's primary identity and recovery destination.

**Conditions**

Where email address modification is supported:

- The operation must require appropriate authentication.
- The replacement address must satisfy applicable uniqueness requirements.
- Ownership of the replacement address must be verified.
- The replacement address must not become the trusted recovery destination before successful verification.
- Existing account identity and operational relationships must remain preserved.
- Outstanding verification requests must remain subject to expiration and revocation.

The proposed policy retains the existing verified email address until the replacement address is successfully verified.

Uniqueness must be reassessed when the replacement address becomes effective.

**Verification Criteria**

- Eligible users may establish a verified replacement email address.
- Duplicate replacement addresses are rejected.
- Unverified replacement addresses cannot become trusted recovery destinations.
- Email changes preserve the global user identity.
- Failed email changes preserve the existing valid account identity.

## 8. Password Management

### BR-IAM-019 - Password Eligibility

**Rule Statement**

A password may be established or modified only when it satisfies the applicable password security policy.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Password
- **Requirement References:** FR-IAM-001, FR-IAM-005, FR-IAM-006, NFR-SEC-002
- **User Story References:** US-IAM-001, US-IAM-005, US-IAM-006
- **Related Business Rules:** BR-IAM-004, BR-IAM-020

**Rationale**

Ensure account passwords satisfy consistent security requirements across account lifecycle operations.

**Conditions**

The password policy must apply consistently to:

- User registration.
- Authenticated password modification.
- Account recovery.
- Other explicitly supported password establishment operations.

For single-factor password authentication, the minimum password length shall be 15 characters in accordance with the established security requirements.

The password policy must additionally establish:

- Supported maximum password length.
- Supported character handling.
- Common or compromised password rejection.
- Applicable password normalisation behaviour.
- Secure credential verification requirements.

Passwords must not be silently truncated.

Arbitrary periodic password changes and unnecessary composition requirements shall not be introduced without an explicitly justified security policy.

**Violation Handling**

Passwords failing applicable eligibility conditions must be rejected without modifying existing valid credentials.

**Verification Criteria**

- Passwords below the established minimum length are rejected.
- Eligible passwords are accepted.
- Registration and recovery apply consistent password requirements.
- Rejected password changes preserve existing credentials.
- Password processing does not silently truncate submitted values.

### BR-IAM-020 - Password Confidentiality

**Rule Statement**

User passwords must not be retained, retrieved or disclosed in a recoverable plaintext form.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Password, Authentication Credential
- **Requirement References:** NFR-SEC-002, NFR-SEC-009
- **User Story References:** US-IAM-001, US-IAM-002, US-IAM-005
- **Related Business Rules:** BR-GLB-035, BR-IAM-010, BR-IAM-019

**Rationale**

Protect authentication credentials against unauthorised disclosure.

**Conditions**

Password information must not be exposed through:

- User profile retrieval.
- Administrative account retrieval.
- Application programming interface responses.
- Operational logs.
- Audit records.
- Notifications.
- Account recovery communications.
- Reporting functionality.

Stored password verification information must satisfy the established adaptive hashing and salting requirements.

Platform administrators and agency administrators must not be able to retrieve a user's original password.

**Verification Criteria**

- Stored password information is not recoverable as plaintext.
- User retrieval operations do not disclose password verification information.
- Passwords are excluded from logs and audit records.
- Administrative permissions do not permit password retrieval.
- Account recovery establishes replacement credentials rather than revealing existing passwords.

### BR-IAM-021 - Authenticated Password Changes

**Rule Statement**

An authenticated password modification must require verification of the user's existing password and satisfaction of the applicable replacement password requirements.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Password, Session
- **Requirement References:** FR-IAM-005, NFR-SEC-002
- **User Story References:** US-IAM-005
- **Related Business Rules:** BR-IAM-016, BR-IAM-019, BR-IAM-020

**Rationale**

Prevent unauthorised credential modification through possession of an unattended or compromised authenticated session.

**Conditions**

Successful password modification requires:

- An eligible authenticated account.
- Verification of the current password.
- An eligible replacement password.
- Satisfaction of applicable security restrictions.

Successful modification must invalidate the previous password and apply the relevant session revocation policy.

Account recovery is a separate operation and does not require knowledge of the existing password.

**Violation Handling**

Failed password modification must preserve the existing valid credential.

**Verification Criteria**

- Eligible users may change their passwords after verifying the current password.
- Incorrect current passwords prevent modification.
- Invalid replacement passwords are rejected.
- Previous passwords cannot authenticate following successful modification.
- Applicable existing sessions are revoked.

## 9. Account Recovery

### BR-IAM-022 - Account Recovery Eligibility

**Rule Statement**

Account recovery may establish replacement authentication credentials only for an eligible account through an approved account recovery mechanism.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Recovery Request, Verified Email Address
- **Requirement References:** FR-IAM-006, NFR-SEC-001
- **User Story References:** US-IAM-006
- **Related Business Rules:** BR-IAM-006, BR-IAM-011, BR-IAM-023

**Rationale**

Allow legitimate users to recover account access without weakening account security.

**Conditions**

The proposed MVP recovery mechanism uses the account's verified email address.

Recovery initiation must:

- Accept an account identifier.
- Evaluate account recovery eligibility.
- Apply applicable request restrictions.
- Avoid unnecessary disclosure of account existence.
- Establish recovery credentials only for eligible accounts.

Suspended accounts must not regain operational access through account recovery.

The proposed policy prevents ordinary recovery completion while an account remains suspended.

**Verification Criteria**

- Eligible accounts can initiate recovery.
- Recovery credentials are delivered only through approved recovery destinations.
- Recovery initiation does not unnecessarily disclose account existence.
- Recovery does not bypass administrative account restrictions.
- Recovery requests remain subject to applicable abuse prevention policies.

### BR-IAM-023 - Account Recovery Credential Validity

**Rule Statement**

An account recovery credential may authorise password replacement only when it is valid, unexpired, unused and associated with the intended account and recovery purpose.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Recovery Credential
- **Requirement References:** FR-IAM-006, NFR-SEC-001, NFR-SEC-007
- **User Story References:** US-IAM-006
- **Related Business Rules:** BR-GLB-013, BR-IAM-022, BR-IAM-024

**Rationale**

Prevent unauthorised credential replacement through invalid or misapplied recovery credentials.

**Conditions**

Recovery credentials must:

- Be associated with exactly one intended account.
- Be restricted to the intended recovery purpose.
- Have a finite validity period.
- Become invalid following successful consumption.
- Become invalid following applicable revocation events.

The proposed MVP recovery policy permits only the latest issued recovery credential for an account to remain eligible.

Specific recovery credential validity durations shall be established during security design.

**Verification Criteria**

- Valid recovery credentials authorise eligible recovery operations.
- Expired recovery credentials are rejected.
- Previously consumed recovery credentials are rejected.
- Recovery credentials cannot be applied to unrelated accounts.
- Superseded recovery credentials are rejected under the proposed policy.

### BR-IAM-024 - Account Recovery Credential Consumption

**Rule Statement**

A recovery credential must not authorise more than one successful password replacement operation.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Recovery Credential, User, Password
- **Requirement References:** FR-IAM-006, NFR-REL-001, NFR-REL-002
- **User Story References:** US-IAM-006
- **Related Business Rules:** BR-GLB-021, BR-GLB-022, BR-IAM-023

**Rationale**

Prevent repeated or concurrent use of account recovery credentials.

**Conditions**

Successful password replacement and recovery credential consumption must constitute a consistent business operation.

A failed password replacement caused by invalid replacement password information must not independently consume an otherwise eligible recovery credential.

Applicable abuse prevention restrictions remain enforceable.

Concurrent recovery completion attempts using the same credential must not establish multiple successful password replacement operations.

**Verification Criteria**

- A recovery credential can authorise only one successful password replacement.
- Concurrent attempts cannot consume the same credential successfully more than once.
- Failed validation preserves credential eligibility where appropriate.
- Successful consumption cannot occur without successful password replacement.

### BR-IAM-025 - Account Recovery Consequences

**Rule Statement**

Successful account recovery must replace the applicable authentication credential without independently modifying account lifecycle state, organisational permissions or stakeholder relationships.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Password, Session, Recovery Credential
- **Requirement References:** FR-IAM-006, NFR-SEC-007
- **User Story References:** US-IAM-006
- **Related Business Rules:** BR-IAM-007, BR-IAM-016, BR-IAM-024

**Rationale**

Restore legitimate credential access without introducing unintended operational or administrative consequences.

**Conditions**

Successful account recovery must:

- Establish the replacement password.
- Invalidate the previous password.
- Consume the applicable recovery credential.
- Invalidate other outstanding recovery credentials.
- Revoke previously established authenticated sessions.
- Record applicable security activity.

Successful account recovery must not:

- Reactivate a suspended account.
- Restore revoked agency memberships.
- Restore revoked permissions.
- Restore terminated stakeholder relationships.
- Establish administrative privileges.

**Verification Criteria**

- Successful recovery replaces the existing password.
- Previous credentials cannot authenticate.
- Previously established sessions are revoked.
- Outstanding recovery credentials become invalid.
- Existing account lifecycle and operational relationships remain unchanged.

## 10. Role-Based Access Control

### BR-IAM-026 - Role Assignment Scope

**Rule Statement**

Every operational role assignment must have an explicitly identifiable authorisation scope.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Role, Permission, Agency Membership
- **Requirement References:** FR-IAM-007, FR-AGY-007, FR-ADM-003
- **User Story References:** US-IAM-007
- **Related Business Rules:** BR-GLB-004, BR-GLB-011, BR-IAM-031

**Rationale**

Prevent ambiguity regarding the organisational or platform context in which a role applies.

**Conditions**

Role assignment scopes may include:

- Platform-level administrative scope.
- Agency-level operational scope.
- Explicitly supported resource-level scope.

Agency staff roles must be associated with an identifiable agency membership.

Platform-level administrative permissions must remain independent of agency memberships.

Stakeholder access may be established through domain-specific relationships rather than unrestricted global role assignments.

Personas describe stakeholder responsibilities and do not necessarily correspond directly to application roles.

**Verification Criteria**

- Every operational role has an identifiable scope.
- Agency role assignments do not grant unrelated agency access.
- Platform roles remain independently evaluated.
- Stakeholder relationships do not grant unrestricted operational permissions.

### BR-IAM-027 - Role and Permission Evaluation

**Rule Statement**

A protected operation may be authorised only when all applicable account, organisational, permission, resource and business eligibility conditions are satisfied.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Role, Permission, Business Resource
- **Requirement References:** FR-IAM-007, FR-IAM-009, NFR-SEC-003
- **User Story References:** US-IAM-007, US-IAM-009
- **Related Business Rules:** BR-GLB-009, BR-GLB-010, BR-IAM-028

**Rationale**

Ensure operational permissions are evaluated collectively rather than through isolated role checks.

**Conditions**

Protected operation eligibility must consider:

- Authentication validity.
- Account lifecycle eligibility.
- Applicable organisational context.
- Agency lifecycle eligibility.
- Applicable membership or stakeholder relationship.
- Required operational permission.
- Resource-level access restrictions.
- Information-level access restrictions.
- Applicable business rules.

Where multiple valid roles or relationships provide permissions within the same context, the proposed policy permits their authorised grants to be combined.

Combined grants must not override account restrictions, organisational boundaries, resource restrictions or business invariants.

**Verification Criteria**

- Role permissions alone do not bypass other eligibility conditions.
- Invalid account or organisational conditions prevent protected operations.
- Multiple valid permission grants are evaluated within their applicable scope.
- Resource and business restrictions remain enforceable.

### BR-IAM-028 - Permission Denial by Default

**Rule Statement**

A protected operation must be denied unless an explicitly applicable authorisation policy permits it.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Permission, Business Operation
- **Requirement References:** FR-IAM-007, FR-IAM-009, NFR-SEC-003
- **User Story References:** US-IAM-007, US-IAM-009
- **Related Business Rules:** BR-GLB-009, BR-IAM-027

**Rationale**

Prevent unintended access resulting from missing or undefined permission assignments.

**Conditions**

Absence of an explicit permission grant must not be interpreted as permission.

Undefined roles, unsupported operations and missing authorisation policies must not establish protected access.

New protected functionality must have an explicitly established authorisation policy before becoming available.

**Verification Criteria**

- Operations without applicable permission grants are denied.
- Undefined roles do not grant protected access.
- Missing authorisation policies do not establish unrestricted access.
- Newly introduced functionality remains restricted until its access policy is established.

### BR-IAM-029 - Permission Delegation Boundaries

**Rule Statement**

An actor may assign, modify or revoke permissions only within their explicitly authorised delegation scope.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Role, Permission, Administrative Actor
- **Requirement References:** FR-IAM-007, FR-AGY-007, FR-ADM-003
- **User Story References:** US-IAM-007
- **Related Business Rules:** BR-GLB-011, BR-IAM-026, BR-IAM-028

**Rationale**

Prevent unauthorised privilege escalation and permission modification.

**Conditions**

Permission delegation must consider:

- The assigning actor's authority.
- The target user's eligibility.
- The applicable organisational or platform scope.
- The permitted roles or permissions.
- Applicable minimum administrator requirements.
- Applicable administrative lockout prevention rules.

Possession of an operational permission does not independently grant authority to delegate that permission.

Agency administrators must not assign platform-level administrative permissions.

Users must not modify their own permissions unless an explicitly authorised operation permits the modification.

**Verification Criteria**

- Authorised delegation operations succeed within their permitted scope.
- Unauthorised role assignments are rejected.
- Agency-level authority cannot assign platform-level privileges.
- Users cannot arbitrarily elevate their own permissions.
- Delegation remains subject to applicable administrator preservation rules.

## 11. Organisational Access Context

### BR-IAM-030 - Organisational Context Selection

**Rule Statement**

An agency-scoped operation must execute within an explicitly identifiable organisational context for which the actor possesses applicable access eligibility.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency, Organisational Context
- **Requirement References:** FR-IAM-007, FR-IAM-009, FR-AGY-009
- **User Story References:** US-IAM-007, US-IAM-009
- **Related Business Rules:** BR-GLB-001, BR-GLB-002, BR-IAM-031

**Rationale**

Ensure agency-scoped operations cannot accidentally or deliberately execute within an unrelated organisational context.

**Conditions**

A user may select or operate within an agency context only where an applicable membership, stakeholder relationship or explicitly authorised administrative operation permits it.

A submitted agency identifier does not independently establish organisational access.

The applicable resource must belong to the intended agency context.

The selected organisational context must be independently validated for each protected operation.

**Verification Criteria**

- Eligible users may operate within authorised agency contexts.
- Selecting an unauthorised agency context is rejected.
- Submitted agency identifiers cannot bypass authorisation.
- Resources from unrelated agencies cannot be accessed through a valid agency context.

### BR-IAM-031 - Independent Organisational Permissions

**Rule Statement**

Permissions established within one agency context must not independently grant equivalent permissions within another agency context.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency, Agency Membership, Permission
- **Requirement References:** FR-IAM-007, FR-IAM-009, FR-AGY-009
- **User Story References:** US-IAM-007, US-IAM-009
- **Related Business Rules:** BR-GLB-002, BR-IAM-026, BR-IAM-030

**Rationale**

Preserve independent organisational permission boundaries for users participating in multiple agencies.

**Conditions**

A user may possess different roles and permissions within separate agencies.

Permission evaluation must use the roles and relationships applicable to the intended organisational context.

Removal or modification of permissions within one agency must not independently alter unrelated permissions within another agency.

**Examples**

| Agency A Role        | Agency B Role    | Expected Behaviour                                     |
|----------------------|------------------|--------------------------------------------------------|
| Agency Administrator | Property Manager | Administrative permissions apply only within Agency A. |
| Property Manager     | Tenant           | Staff permissions apply only within Agency A.          |
| Contractor           | No Association   | No operational access to Agency B.                     |

**Verification Criteria**

- Users may possess different permissions across agencies.
- Permissions are evaluated independently within each agency.
- Administrative privileges in one agency do not extend to another.
- Agency-specific revocation preserves unrelated valid permissions.

## 12. Stakeholder Associations

### BR-IAM-032 - Stakeholder Association Eligibility

**Rule Statement**

A stakeholder association may be established only when the associated user, business resource, organisational context and relationship type satisfy the applicable domain-specific eligibility conditions.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Stakeholder Association, Business Resource
- **Requirement References:** FR-IAM-008, DR-INT-004, DR-ISO-002
- **User Story References:** US-IAM-008
- **Related Business Rules:** BR-GLB-003, BR-GLB-006, BR-IAM-036

**Rationale**

Ensure stakeholder access originates from valid business relationships.

**Conditions**

Supported stakeholder relationships may include:

- Property ownership.
- Property management assignment.
- Tenancy participation.
- Contractor association.
- Maintenance work order assignment.

Each relationship type must define its applicable:

- Participant eligibility.
- Resource eligibility.
- Organisational ownership.
- Relationship cardinality.
- Lifecycle conditions.
- Authorisation consequences.

Establishing a stakeholder association must not automatically establish agency staff membership.

**Verification Criteria**

- Eligible stakeholder associations can be established.
- Invalid resource relationships are rejected.
- Prohibited cross-agency associations are rejected.
- Stakeholder associations do not automatically grant agency staff permissions.

### BR-IAM-033 - Stakeholder Association Uniqueness

**Rule Statement**

A user must not possess duplicate stakeholder associations representing the same business relationship within a prohibited uniqueness scope.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Stakeholder Association, Business Resource
- **Requirement References:** FR-IAM-008, DR-INT-003
- **User Story References:** US-IAM-008
- **Related Business Rules:** BR-GLB-007, BR-GLB-022, BR-IAM-032

**Rationale**

Prevent ambiguous stakeholder participation and duplicate access relationships.

**Conditions**

Domain-specific association rules must establish:

- The relationship uniqueness scope.
- Applicable participant and resource identifiers.
- Applicable relationship types.
- Applicable effective periods.
- Whether historical relationships participate in uniqueness evaluation.

A user may possess multiple distinct legitimate stakeholder relationships.

Historical relationships must not be treated as prohibited duplicates solely because they involve the same participant and resource.

**Verification Criteria**

- Prohibited duplicate stakeholder relationships are rejected.
- Distinct legitimate relationships remain permitted.
- Historical associations remain distinguishable.
- Concurrent operations cannot introduce prohibited duplicate associations.

### BR-IAM-034 - Stakeholder Association Effective Periods

**Rule Statement**

A stakeholder association subject to an effective period must grant active operational access only within its applicable effective period and lifecycle conditions.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Stakeholder Association, Effective Period
- **Requirement References:** FR-IAM-008, FR-IAM-009, DR-STO-004
- **User Story References:** US-IAM-008, US-IAM-009
- **Related Business Rules:** BR-GLB-015, BR-GLB-016, BR-GLB-017

**Rationale**

Ensure stakeholder access reflects the period during which the relevant business relationship applies.

**Conditions**

Effective-dated associations must establish:

- Applicable start boundary.
- Applicable end boundary.
- Permitted open-ended behaviour.
- Relationship lifecycle eligibility.
- Applicable evaluation date.

Future-effective associations must not independently grant current operational access before their applicable start boundary.

Expired associations must not independently grant current operational access.

Explicitly authorised pre-commencement or historical access may be supported through separate domain-specific policies.

**Verification Criteria**

- Active eligible associations grant only their authorised access.
- Future-effective associations do not grant premature operational access.
- Expired associations do not grant active operational access.
- Effective-period boundaries are evaluated consistently.
- Explicitly permitted historical or pre-commencement access remains separately evaluated.

### BR-IAM-035 - Stakeholder Association Termination

**Rule Statement**

Termination of a stakeholder association must remove the active operational access derived from that association while preserving required historical relationship information.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Stakeholder Association, Business Resource
- **Requirement References:** FR-IAM-008, FR-IAM-009, DR-RET-002
- **User Story References:** US-IAM-008, US-IAM-009
- **Related Business Rules:** BR-GLB-012, BR-GLB-027, BR-IAM-039

**Rationale**

Ensure ended business relationships no longer grant inappropriate operational access.

**Conditions**

Association termination must consider:

- Applicable termination eligibility.
- Effective termination boundary.
- Historical preservation requirements.
- Existing independent access relationships.
- Applicable historical access policies.

Termination of one stakeholder relationship must not revoke access independently granted through another valid relationship.

Association termination must not independently delete the associated global user identity.

**Verification Criteria**

- Terminated associations no longer grant active operational access.
- Required historical relationships remain preserved.
- Unrelated valid stakeholder associations remain unaffected.
- Global user identity remains unchanged.
- Historical access remains subject to explicitly established policies.

## 13. Resource-Level Access Control

### BR-IAM-036 - Resource-Level Access Eligibility

**Rule Statement**

Access to a protected business resource must require an applicable permission and an authorised relationship or responsibility connecting the actor to that resource.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Business Resource, Permission, Stakeholder Association
- **Requirement References:** FR-IAM-009, NFR-SEC-003, NFR-SEC-004
- **User Story References:** US-IAM-009
- **Related Business Rules:** BR-GLB-002, BR-GLB-010, BR-IAM-027

**Rationale**

Prevent users from accessing unrelated operational information merely because they possess a general role or permission.

**Conditions**

Resource eligibility may be established through:

- Authorised agency administrative responsibility.
- Applicable property management assignment.
- Applicable property ownership association.
- Applicable tenancy participation.
- Applicable contractor assignment.
- Explicit communication participation.
- Explicitly authorised platform administrative responsibility.

Each domain must establish the resource access boundaries associated with its supported relationships.

Knowledge of a resource identifier does not independently grant access.

**Verification Criteria**

- Authorised users can access eligible resources.
- Unrelated resource access is denied.
- Resource identifiers cannot bypass authorisation.
- Role permissions do not independently grant unrestricted resource access.
- Cross-agency access restrictions remain enforceable.

### BR-IAM-037 - Information-Level Access Restrictions

**Rule Statement**

Access to a business resource must not independently grant access to every attribute, attachment or related record associated with that resource.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Business Resource, Protected Information
- **Requirement References:** FR-IAM-009, NFR-PRV-001, NFR-PRV-002
- **User Story References:** US-IAM-009
- **Related Business Rules:** BR-GLB-010, BR-GLB-035, BR-IAM-036

**Rationale**

Prevent unnecessary disclosure of confidential or operationally irrelevant information.

**Conditions**

Information-level restrictions may apply to:

- Personal contact information.
- Tenant personal information.
- Financial information.
- Internal agency notes.
- Contractor information.
- Private communications.
- Supporting documents.
- Security and audit information.

Information disclosure must reflect the actor's responsibilities and applicable business purpose.

Associated documents and related resources must remain subject to their own access policies.

**Verification Criteria**

- Users receive only information permitted by their applicable access policy.
- Resource access does not expose prohibited confidential attributes.
- Related documents remain independently protected.
- Stakeholder access does not expose unrelated internal agency information.

### BR-IAM-038 - Collection and Search Access Restrictions

**Rule Statement**

Collections, search results, reports and aggregated information must include only information permitted within the actor's authorised access scope.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Business Resource Collection, Report
- **Requirement References:** FR-IAM-009, NFR-SEC-003, NFR-SEC-004
- **User Story References:** US-IAM-009
- **Related Business Rules:** BR-GLB-002, BR-IAM-036, BR-IAM-037

**Rationale**

Prevent unauthorised information disclosure through indirect retrieval and aggregation operations.

**Conditions**

Access restrictions must apply to:

- Resource collections.
- Search results.
- Filtered results.
- Pagination metadata.
- Record counts.
- Aggregated values.
- Dashboard summaries.
- Report exports, where supported.

Unauthorised records must not contribute to visible aggregates unless an explicitly authorised aggregation policy permits the disclosure.

Collection access must remain consistent with the applicable individual resource access policies.

**Verification Criteria**

- Collections exclude unauthorised resources.
- Search results exclude unauthorised information.
- Pagination metadata does not reveal prohibited record counts.
- Reports do not expose unauthorised financial or operational information.
- Changing search filters cannot bypass access restrictions.

### BR-IAM-039 - Historical Stakeholder Access

**Rule Statement**

A former stakeholder may access historical business information only where an explicitly established historical access policy permits that access.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** User, Historical Stakeholder Association, Historical Business Record
- **Requirement References:** FR-IAM-009, DR-RET-002
- **User Story References:** US-IAM-009
- **Related Business Rules:** BR-GLB-012, BR-GLB-027, BR-IAM-035

**Rationale**

Balance legitimate historical information access against the need to revoke active operational permissions.

**Conditions**

Historical access policies must establish:

- Eligible former stakeholder categories.
- Eligible historical information.
- Applicable historical relationship periods.
- Permitted operations.
- Applicable access duration.
- Applicable privacy restrictions.
- Applicable legal and contractual obligations.

Historical access must not independently grant permission to modify current operational records.

Historical relationship preservation does not automatically establish historical access eligibility.

The proposed default policy denies former stakeholder access unless a domain-specific rule explicitly permits it.

**Verification Criteria**

- Former stakeholders cannot access current operational information through ended relationships.
- Explicitly permitted historical information remains accessible.
- Historical access does not grant active modification permissions.
- Historical access remains restricted to eligible information and periods.

### BR-IAM-040 - Access Revocation Consistency

**Rule Statement**

Effective access revocation must be reflected in all subsequent protected operations affected by the revoked permission or relationship.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Permission, Membership, Stakeholder Association, Session
- **Requirement References:** FR-IAM-007, FR-IAM-009, FR-AGY-008, NFR-SEC-007
- **User Story References:** US-IAM-007, US-IAM-009
- **Related Business Rules:** BR-GLB-012, BR-IAM-016, BR-IAM-035

**Rationale**

Prevent stale authentication or authorisation information from preserving revoked access.

**Conditions**

Access revocation may result from:

- Account suspension.
- Agency suspension.
- Membership removal.
- Role modification.
- Permission revocation.
- Stakeholder association termination.
- Property manager reassignment.
- Contractor assignment termination.

Previously established sessions or cached authorisation information must not independently preserve revoked permissions.

Operations beginning after revocation becomes effective must evaluate the updated access conditions.

Concurrent revocation and protected modification operations must preserve applicable authorisation and business consistency requirements.

**Verification Criteria**

- Revoked access cannot authorise subsequent protected operations.
- Existing sessions do not bypass effective permission revocation.
- Collection and search results reflect updated access eligibility.
- Unrelated valid permissions remain unaffected.
- Concurrent operations do not undermine effective access restrictions.

## 14. Identity and Access Accountability

### BR-IAM-041 - Identity and Access Activity Accountability

**Rule Statement**

Identity and access management activities designated as security-significant must retain sufficient protected audit information to establish the activity, applicable actor, affected account and outcome.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Authentication Attempt, Security Event, Audit Record
- **Requirement References:** NFR-SEC-008, DR-AUD-002, FR-ADM-005
- **User Story References:** US-IAM-002, US-IAM-005, US-IAM-006, US-IAM-007
- **Related Business Rules:** BR-GLB-033, BR-GLB-034, BR-IAM-020

**Rationale**

Support investigation of account security events, permission changes and significant identity management operations.

**Conditions**

Security-significant activities include:

- Successful authentication.
- Unsuccessful authentication.
- Authentication restriction events.
- Password modification.
- Account recovery initiation and completion.
- Session revocation.
- Email address modification.
- Account suspension and reactivation.
- Role and permission changes.
- Stakeholder association changes affecting access.

Audit information must not contain:

- Plaintext passwords.
- Password verification hashes.
- Raw session credentials.
- Raw account recovery credentials.
- Raw email verification credentials.
- Unnecessary confidential personal information.

Audit information must remain subject to applicable access, retention and integrity requirements.

**Verification Criteria**

- Designated security activities produce appropriate audit records.
- Successful and unsuccessful activities remain distinguishable.
- Account and permission changes remain attributable to responsible actors.
- Authentication credentials are excluded from audit records.
- Audit records remain protected against unauthorised modification.

### BR-IAM-042 - Account History Preservation

**Rule Statement**

Changes to user account information, account eligibility and operational access must preserve historical information required for business accountability and relationship integrity.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Historical Account Record, Stakeholder Association
- **Requirement References:** DR-RET-002, DR-AUD-002, DR-ARC-003
- **User Story References:** US-IAM-004, US-IAM-008
- **Related Business Rules:** BR-GLB-026, BR-GLB-027, BR-GLB-031

**Rationale**

Preserve reliable attribution of historical operational, contractual, financial and administrative activities.

**Conditions**

Account changes must not unnecessarily destroy:

- Historical agency participation.
- Historical property ownership relationships.
- Historical tenancy participation.
- Historical contractor assignments.
- Historical financial activity attribution.
- Historical administrative activity attribution.
- Required security event information.

Permanent account deletion or de-identification must remain subject to applicable retention, privacy and referential integrity requirements.

Historical preservation does not require indefinite retention of unnecessary personal information.

**Verification Criteria**

- Account modifications preserve required historical attribution.
- Account suspension does not delete historical relationships.
- Membership and stakeholder termination preserve required historical information.
- Permanent disposal respects applicable preservation obligations.
- Historical information remains subject to applicable access restrictions.

## 15. Lifecycle Definitions

### 15.1 User Account Lifecycle

The proposed MVP user account lifecycle contains the following states.

| State                | Description                                                                            | Operational Access                                               |
|----------------------|----------------------------------------------------------------------------------------|------------------------------------------------------------------|
| Pending Verification | A registered account that has not satisfied required email ownership verification.     | Restricted verification and account activation functionality.    |
| Active               | An account satisfying applicable activation and administrative eligibility conditions. | Permitted according to applicable permissions and relationships. |
| Suspended            | An account subject to an effective administrative suspension.                          | Protected operational access prohibited.                         |

Account verification status must remain independently identifiable when an account is suspended.

Temporary authentication restrictions shall not be represented as administrative suspension.

### 15.2 User Account State Transitions

| Current State        | Operation or Event            | Resulting State      | Preconditions                                                               | Business Rule References |
|----------------------|-------------------------------|----------------------|-----------------------------------------------------------------------------|--------------------------|
| None                 | Register account              | Pending Verification | Valid registration information and eligible credentials.                    | BR-IAM-004, BR-IAM-005   |
| Pending Verification | Verify email ownership        | Active               | Valid verification credential and no administrative restriction.            | BR-IAM-006, BR-IAM-007   |
| Pending Verification | Suspend account               | Suspended            | Authorised administrative operation.                                        | BR-IAM-007, BR-IAM-008   |
| Active               | Suspend account               | Suspended            | Authorised administrative operation.                                        | BR-IAM-007, BR-IAM-008   |
| Suspended            | Reactivate verified account   | Active               | Authorised reactivation and applicable verification requirements satisfied. | BR-IAM-007, BR-IAM-008   |
| Suspended            | Reactivate unverified account | Pending Verification | Authorised reactivation with outstanding verification requirements.         | BR-IAM-006, BR-IAM-007   |

All undefined transitions are prohibited unless explicitly established through an approved business rule change.

### 15.3 User Account State Diagram

    stateDiagram-v2
        [*] --> PendingVerification: Register

        PendingVerification --> Active: Verify email
        PendingVerification --> Suspended: Suspend account

        Active --> Suspended: Suspend account

        Suspended --> Active: Reactivate verified account
        Suspended --> PendingVerification: Reactivate unverified account

The diagram represents the proposed logical account lifecycle.

The technical representation of verification and suspension conditions shall be established during domain and data design.

### 15.4 Authenticated Session Lifecycle

| State   | Description                                                               |
|---------|---------------------------------------------------------------------------|
| Valid   | Authentication state satisfies applicable session eligibility conditions. |
| Expired | Authentication state has exceeded its permitted validity period.          |
| Revoked | Authentication state has been explicitly invalidated.                     |

Expired and revoked sessions must not return to a valid state.

A new eligible authentication operation may establish a new session.

### 15.5 Authenticated Session State Transitions

| Current State | Operation or Event          | Resulting State | Preconditions                                 | Business Rule References |
|---------------|-----------------------------|-----------------|-----------------------------------------------|--------------------------|
| None          | Authenticate                | Valid           | Authentication eligibility satisfied.         | BR-IAM-009, BR-IAM-010   |
| Valid         | Reach expiration boundary   | Expired         | Applicable session validity period has ended. | BR-IAM-014               |
| Valid         | Log out                     | Revoked         | Targeted session termination.                 | BR-IAM-015               |
| Valid         | Security-related revocation | Revoked         | Applicable revocation event.                  | BR-IAM-016               |

Session expiration may be derived from applicable temporal information rather than maintained as an independently stored state.

### 15.6 Account Recovery Credential Lifecycle

| State    | Description                                                             |
|----------|-------------------------------------------------------------------------|
| Issued   | A recovery credential has been established and may be eligible for use. |
| Consumed | The credential has authorised a successful password replacement.        |
| Expired  | The credential has exceeded its permitted validity period.              |
| Revoked  | The credential has been invalidated before successful consumption.      |

Consumed, expired and revoked credentials are terminal.

### 15.7 Account Recovery Credential State Transitions

| Current State | Operation or Event        | Resulting State | Preconditions                                         | Business Rule References |
|---------------|---------------------------|-----------------|-------------------------------------------------------|--------------------------|
| None          | Issue recovery credential | Issued          | Eligible account recovery request.                    | BR-IAM-022               |
| Issued        | Complete recovery         | Consumed        | Valid credential and successful password replacement. | BR-IAM-023, BR-IAM-024   |
| Issued        | Reach expiration boundary | Expired         | Credential validity period has ended.                 | BR-IAM-023               |
| Issued        | Revoke credential         | Revoked         | Applicable revocation or supersession event.          | BR-IAM-023, BR-IAM-025   |

A recovery credential may be consumed only once.

## 16. Authorisation Policy

### 16.1 Authorisation Dimensions

Authorisation shall distinguish the following dimensions.

| Dimension                  | Evaluation Purpose                                                             |
|----------------------------|--------------------------------------------------------------------------------|
| Authentication             | Establishes the identity of the requesting actor.                              |
| Account Eligibility        | Establishes whether the account may exercise protected functionality.          |
| Organisational Context     | Establishes the agency or platform context of the operation.                   |
| Organisational Eligibility | Establishes whether the relevant organisational context permits the operation. |
| Role and Permission        | Establishes whether the requested operation is explicitly permitted.           |
| Stakeholder Relationship   | Establishes the actor's applicable business relationship.                      |
| Resource Eligibility       | Establishes whether the target resource falls within the authorised scope.     |
| Information Eligibility    | Establishes which information may be disclosed or modified.                    |
| Business Eligibility       | Establishes whether the operation satisfies applicable business rules.         |

### 16.2 Authorisation Decision Model

A protected operation may proceed only when all applicable eligibility conditions are satisfied.

The conceptual operation eligibility model is:

    Operation Eligible =
        Authentication Valid
        AND Account Eligible
        AND Organisational Context Eligible
        AND Required Permission Granted
        AND Resource Access Eligible
        AND Information Access Eligible
        AND Business Conditions Satisfied

Conditions that do not apply to a particular operation must be explicitly identified by its authorisation policy.

A failed applicable condition must prevent the operation from proceeding.

The order of technical evaluation shall be established during security and system design.

### 16.3 Permission Precedence

The following principles govern permission evaluation:

1. Invalid authentication prevents protected operations.
2. Global account restrictions apply across organisational contexts.
3. Applicable agency restrictions apply within the affected agency.
4. Permissions must originate from explicitly authorised grants.
5. Resource restrictions remain enforceable regardless of role permissions.
6. Information-level restrictions remain enforceable regardless of resource access.
7. Applicable business invariants remain enforceable regardless of administrative privileges.
8. Absence of an applicable authorisation grant results in denial.

Multiple valid permission grants may be combined only within their applicable scope.

An authorisation grant must not override a mandatory access restriction.

### 16.4 Conceptual Persona Access Boundaries

The following table establishes high-level stakeholder access boundaries.

It does not represent the final role and permission matrix.

| Persona                | Primary Access Scope                                                     | Principal Restrictions                                                      |
|------------------------|--------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| Platform Administrator | Explicitly authorised platform administration.                           | No unrestricted agency operational access.                                  |
| Agency Administrator   | Authorised agency administration and operational resources.              | No unrelated agency or platform administrative access.                      |
| Property Manager       | Authorised agency and assigned operational responsibilities.             | No unrelated properties or unauthorised administrative operations.          |
| Property Owner         | Authorised property ownership relationships.                             | No unrestricted tenant personal information or internal agency information. |
| Tenant                 | Authorised tenancy participation and associated personal operations.     | No unrelated tenancy or property financial information.                     |
| Contractor             | Authorised maintenance assignments and required operational information. | No unrelated maintenance, tenancy or financial information.                 |

Detailed operation-level permissions shall be established during security design.

### 16.5 Multiple Roles and Relationships

A global user identity may possess multiple valid operational relationships.

For example, a user may simultaneously be:

- An agency administrator within one agency.
- A property manager within another agency.
- A property owner associated with a managed property.
- A tenant participating in a separate tenancy.

Each relationship must be independently evaluated.

The presence of one relationship must not invalidate unrelated legitimate relationships unless an explicitly established conflict-of-interest policy requires that restriction.

Permissions must remain limited to their applicable organisational and resource scope.

### 16.6 Access Revocation Scope

| Revocation Event                  | Affected Access                                            | Unaffected Access                                                    |
|-----------------------------------|------------------------------------------------------------|----------------------------------------------------------------------|
| Global account suspension         | All protected user access.                                 | Historical records and business relationships remain preserved.      |
| Agency suspension                 | Protected operational access within the affected agency.   | Unrelated eligible agency contexts.                                  |
| Agency membership removal         | Access derived from the removed membership.                | Independent stakeholder relationships and other agency memberships.  |
| Role modification                 | Permissions removed from the affected role assignment.     | Independently granted valid permissions.                             |
| Property manager reassignment     | Access derived from the terminated assignment.             | Other valid property assignments.                                    |
| Tenancy participation termination | Active access derived from the ended participation.        | Explicitly authorised historical access and unrelated relationships. |
| Contractor assignment termination | Access derived from the ended maintenance assignment.      | Other valid contractor assignments.                                  |
| Session revocation                | Authentication state associated with the affected session. | Account identity and operational relationships.                      |

## 17. Shared Operational Conventions

### 17.1 Account Identity Conventions

| Concept                 | Convention                                             |
|-------------------------|--------------------------------------------------------|
| User Identity           | Global and independent of organisational context.      |
| Email Identifier        | Platform-wide unique normalised email address.         |
| Initial Permissions     | No implicit operational or administrative permissions. |
| Agency Membership       | Explicit organisational relationship.                  |
| Stakeholder Association | Explicit domain-specific business relationship.        |
| Platform Permissions    | Independently evaluated administrative permissions.    |

### 17.2 Authentication Conventions

| Concept                | Convention                                                    |
|------------------------|---------------------------------------------------------------|
| Authentication         | Establishes user identity rather than unrestricted access.    |
| Password Verification  | Secure verification against protected credential information. |
| Authentication Failure | Confidential failure response.                                |
| Temporary Restrictions | Distinct from administrative suspension.                      |
| Session Validity       | Subject to expiration, revocation and account eligibility.    |
| Logout                 | Terminates the targeted authenticated session.                |

### 17.3 Credential Management Conventions

| Concept                        | Convention                                                  |
|--------------------------------|-------------------------------------------------------------|
| Minimum Password Length        | 15 characters for single-factor password authentication.    |
| Password Storage               | Secure salted adaptive password hashing.                    |
| Password Modification          | Requires verification of the current password.              |
| Account Recovery               | Uses an approved verified recovery destination.             |
| Recovery Credential            | Purpose-specific, time-limited and single-use.              |
| Password Recovery Consequences | Replacement credential and revocation of previous sessions. |
| Administrative Password Access | Retrieval of user passwords is prohibited.                  |

## 18. Cross-Domain Business Rule Applicability

| Cross-Domain Rule | Application to User and Access Management                                            |
|-------------------|--------------------------------------------------------------------------------------|
| BR-GLB-001        | Agency-scoped memberships and operational relationships have identifiable ownership. |
| BR-GLB-002        | Agency access remains independently restricted.                                      |
| BR-GLB-003        | Stakeholder relationships preserve organisational integrity.                         |
| BR-GLB-004        | User identities and operational records have distinct data scope classifications.    |
| BR-GLB-005        | User identities remain stable.                                                       |
| BR-GLB-006        | Memberships and stakeholder relationships reference valid entities.                  |
| BR-GLB-007        | Email and relationship uniqueness constraints remain enforceable.                    |
| BR-GLB-008        | Account information satisfies applicable validation requirements.                    |
| BR-GLB-009        | Protected operations require applicable authorisation.                               |
| BR-GLB-010        | Resource-level access restrictions remain enforceable.                               |
| BR-GLB-011        | Administrative privileges remain within their authorised scope.                      |
| BR-GLB-012        | Effective access revocation is consistently enforced.                                |
| BR-GLB-013        | Security event timestamps remain unambiguous.                                        |
| BR-GLB-015        | Effective-dated stakeholder relationships use defined boundaries.                    |
| BR-GLB-016        | Stakeholder effective periods remain valid.                                          |
| BR-GLB-017        | Future-effective relationships do not grant premature access.                        |
| BR-GLB-021        | Related account and credential changes remain consistent.                            |
| BR-GLB-022        | Concurrent registration and recovery operations preserve invariants.                 |
| BR-GLB-023        | Applicable repeated security operations do not duplicate consequences.               |
| BR-GLB-024        | Security notifications reflect actual operation outcomes.                            |
| BR-GLB-025        | Account, session and credential lifecycle transitions remain valid.                  |
| BR-GLB-026        | Required historical account information remains preserved.                           |
| BR-GLB-027        | Historical stakeholder relationships remain identifiable.                            |
| BR-GLB-028        | Applicable account lifecycle metadata remains available.                             |
| BR-GLB-031        | Account deletion remains subject to eligibility constraints.                         |
| BR-GLB-032        | Account information retention follows applicable policies.                           |
| BR-GLB-033        | Security-significant activities remain accountable.                                  |
| BR-GLB-034        | Identity and access audit information remains protected.                             |
| BR-GLB-035        | Personal information remains appropriately minimised.                                |
| BR-GLB-039        | Authorisation exceptions require explicit eligibility.                               |

## 19. Requirement Traceability

### 19.1 Functional Requirement Coverage

| Requirement | Description                        | Associated Business Rules                                                                                                          |
|-------------|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| FR-IAM-001  | User Registration                  | BR-IAM-001, BR-IAM-002, BR-IAM-003, BR-IAM-004, BR-IAM-005, BR-IAM-006, BR-IAM-007, BR-IAM-019                                     |
| FR-IAM-002  | User Authentication                | BR-IAM-003, BR-IAM-007, BR-IAM-008, BR-IAM-009, BR-IAM-010, BR-IAM-011, BR-IAM-012, BR-IAM-013, BR-IAM-020                         |
| FR-IAM-003  | User Logout                        | BR-IAM-014, BR-IAM-015                                                                                                             |
| FR-IAM-004  | User Profile Management            | BR-IAM-017, BR-IAM-018, BR-IAM-042                                                                                                 |
| FR-IAM-005  | Password Management                | BR-IAM-016, BR-IAM-019, BR-IAM-021                                                                                                 |
| FR-IAM-006  | Account Recovery                   | BR-IAM-003, BR-IAM-006, BR-IAM-016, BR-IAM-018, BR-IAM-019, BR-IAM-022, BR-IAM-023, BR-IAM-024, BR-IAM-025                         |
| FR-IAM-007  | Role-Based Access Control          | BR-IAM-005, BR-IAM-026, BR-IAM-027, BR-IAM-028, BR-IAM-029, BR-IAM-030, BR-IAM-031, BR-IAM-040                                     |
| FR-IAM-008  | Stakeholder Association Management | BR-IAM-001, BR-IAM-032, BR-IAM-033, BR-IAM-034, BR-IAM-035                                                                         |
| FR-IAM-009  | Resource-Level Access Control      | BR-IAM-027, BR-IAM-028, BR-IAM-030, BR-IAM-031, BR-IAM-034, BR-IAM-035, BR-IAM-036, BR-IAM-037, BR-IAM-038, BR-IAM-039, BR-IAM-040 |

### 19.2 Supporting Requirement Coverage

| Requirement Group | Business Rule Coverage                                                                    |
|-------------------|-------------------------------------------------------------------------------------------|
| FR-AGY            | Organisational context, agency membership and permission boundaries.                      |
| FR-ADM            | Global account administration, platform permissions and security activity accountability. |
| NFR-SEC           | Authentication, credential protection, authorisation, session management and auditing.    |
| NFR-PRV           | Personal information protection and restricted disclosure.                                |
| NFR-REL           | Atomic credential operations and concurrent operation consistency.                        |
| DR-INT            | User identity, uniqueness and relationship integrity.                                     |
| DR-ISO            | Organisational ownership and relationship isolation.                                      |
| DR-VAL            | Account and credential information validity.                                              |
| DR-RET            | Historical account and relationship preservation.                                         |
| DR-ARC            | Account disposal eligibility.                                                             |
| DR-AUD            | Identity and access management accountability.                                            |

### 19.3 User Story Traceability

| User Story | Description                          | Associated Business Rules                                                                                    |
|------------|--------------------------------------|--------------------------------------------------------------------------------------------------------------|
| US-IAM-001 | Register a User Account              | BR-IAM-001 through BR-IAM-007, BR-IAM-019, BR-IAM-020                                                        |
| US-IAM-002 | Authenticate a User Account          | BR-IAM-003, BR-IAM-007 through BR-IAM-014, BR-IAM-020, BR-IAM-041                                            |
| US-IAM-003 | Log Out of EstateCore                | BR-IAM-014, BR-IAM-015                                                                                       |
| US-IAM-004 | Manage Personal Profile              | BR-IAM-017, BR-IAM-018, BR-IAM-042                                                                           |
| US-IAM-005 | Change Account Password              | BR-IAM-016, BR-IAM-019, BR-IAM-020, BR-IAM-021, BR-IAM-041                                                   |
| US-IAM-006 | Recover Account Access               | BR-IAM-003, BR-IAM-006, BR-IAM-016, BR-IAM-018 through BR-IAM-020, BR-IAM-022 through BR-IAM-025, BR-IAM-041 |
| US-IAM-007 | Access Role-Authorised Functionality | BR-IAM-005, BR-IAM-026 through BR-IAM-031, BR-IAM-040, BR-IAM-041                                            |
| US-IAM-008 | Manage Stakeholder Associations      | BR-IAM-001, BR-IAM-032 through BR-IAM-035, BR-IAM-042                                                        |
| US-IAM-009 | Access Authorised Resources          | BR-IAM-008, BR-IAM-013, BR-IAM-027, BR-IAM-028, BR-IAM-030, BR-IAM-031, BR-IAM-034 through BR-IAM-040        |

Cross-domain business rules additionally apply according to their defined conditions.

## 20. Domain Dependencies

### 20.1 Prerequisite Business Rules

User and Access Management depends on the shared business invariants established within:

- [Cross-Domain Business Rules](cross-domain.md).

Core user identity and account authentication capabilities shall provide foundational functionality for subsequent business domains.

### 20.2 Coordinated Domain Dependencies

| Domain                                | Dependency                                                                                     |
|---------------------------------------|------------------------------------------------------------------------------------------------|
| Agency and Organisation Management    | Agency membership, organisational roles, invitation acceptance and agency access restrictions. |
| Property and Portfolio Management     | Property ownership and property manager relationships.                                         |
| Tenancy Management                    | Tenant participation and tenancy-related access eligibility.                                   |
| Maintenance and Contractor Management | Contractor relationships and work order access eligibility.                                    |
| Communication and Notifications       | Communication participation and notification recipient eligibility.                            |
| Platform Administration               | Account suspension, reactivation, platform permissions and security activity monitoring.       |

These dependencies represent coordinated business relationships rather than requiring every dependent domain to be implemented before core identity functionality.

### 20.3 Downstream Domain Dependencies

All protected EstateCore functional domains depend on applicable User and Access Management business rules.

Downstream functionality includes:

- Property and portfolio management.
- Tenancy management.
- Financial management.
- Maintenance and contractor management.
- Communication and notifications.
- Inspection management.
- Compliance management.
- Reporting and analytics.
- Platform administration.

### 20.4 Implementation Sequencing Considerations

The recommended capability sequence is:

1. Global user identity and registration.
2. Account lifecycle and authentication.
3. Session management.
4. Agency membership integration.
5. Role and permission evaluation.
6. Personal profile and credential management.
7. Account recovery.
8. Stakeholder association integration.
9. Resource-level access enforcement.
10. Security activity accountability and verification.

Security and access restrictions must be introduced alongside the functionality they protect rather than deferred until all functional domains are implemented.

## 21. Unresolved Business Decisions

The following decisions require review before their proposed behaviour is treated as approved.

| Identifier | Decision                                           | Related Business Rules | Proposed Direction                                                                                                     | Status     |
|------------|----------------------------------------------------|------------------------|------------------------------------------------------------------------------------------------------------------------|------------|
| BD-IAM-001 | Email normalisation policy                         | BR-IAM-002, BR-IAM-003 | Use case-insensitive account identifiers without provider-specific alias transformations.                              | Proposed   |
| BD-IAM-002 | Email ownership verification                       | BR-IAM-006, BR-IAM-007 | Require verified email ownership before unrestricted account activation.                                               | Proposed   |
| BD-IAM-003 | Account lifecycle representation                   | BR-IAM-007, BR-IAM-008 | Use Pending Verification, Active and Suspended logical states while preserving verification information independently. | Proposed   |
| BD-IAM-004 | Authentication restriction thresholds              | BR-IAM-012             | Establish appropriate attempt restrictions during security design.                                                     | Unresolved |
| BD-IAM-005 | Session validity periods                           | BR-IAM-013, BR-IAM-014 | Establish finite session validity and applicable renewal conditions during security design.                            | Unresolved |
| BD-IAM-006 | Session revocation following password modification | BR-IAM-016, BR-IAM-021 | Revoke all previously established sessions following password modification.                                            | Proposed   |
| BD-IAM-007 | Account email modification                         | BR-IAM-018             | Preserve the existing verified address until replacement ownership is verified.                                        | Proposed   |
| BD-IAM-008 | Password policy details                            | BR-IAM-019             | Establish maximum length, compromised password screening and supported character handling.                             | Unresolved |
| BD-IAM-009 | Suspended account recovery                         | BR-IAM-022, BR-IAM-025 | Prevent ordinary recovery completion while an account remains suspended.                                               | Proposed   |
| BD-IAM-010 | Recovery credential validity duration              | BR-IAM-023             | Establish a finite recovery credential validity period during security design.                                         | Unresolved |
| BD-IAM-011 | Outstanding recovery credentials                   | BR-IAM-023, BR-IAM-025 | Permit only the latest issued recovery credential to remain eligible.                                                  | Proposed   |
| BD-IAM-012 | Agency role assignment cardinality                 | BR-IAM-026, BR-IAM-027 | Determine whether each membership supports one staff role or multiple simultaneous staff roles.                        | Unresolved |
| BD-IAM-013 | Multiple permission grant evaluation               | BR-IAM-027             | Combine applicable grants within the same scope while preserving mandatory restrictions.                               | Proposed   |
| BD-IAM-014 | Historical stakeholder access                      | BR-IAM-039             | Deny former stakeholder access by default and establish explicit domain-specific exceptions.                           | Proposed   |
| BD-IAM-015 | Account deletion and email reuse                   | BR-IAM-002, BR-IAM-042 | Establish retention, de-identification and identity reuse policies.                                                    | Unresolved |
| BD-IAM-016 | Email verification credential validity             | BR-IAM-006             | Establish verification credential duration, resend behaviour and request restrictions.                                 | Unresolved |
| BD-IAM-017 | Stakeholder onboarding                             | BR-IAM-032             | Determine how stakeholder records are associated with existing or newly registered global user accounts.               | Unresolved |
| BD-IAM-018 | Concurrent revocation behaviour                    | BR-IAM-040             | Establish consistency requirements for protected operations executing concurrently with access revocation.             | Unresolved |

Decisions affecting mandatory MVP functionality must be resolved before the affected functionality is accepted for release.

Where a proposed business rule introduces functionality beyond the established requirements, the corresponding requirement and user story documentation must be reviewed and updated before approval.

## 22. Verification Summary

### 22.1 Identity and Registration Verification

Verification shall establish that:

- Global user identities remain independent of organisational relationships.
- Duplicate account identities cannot be established.
- Email address normalisation remains consistent.
- Invalid registration information is rejected.
- Registration does not grant unintended permissions.
- Email ownership verification remains appropriately restricted.
- Concurrent registration preserves account uniqueness.

### 22.2 Authentication and Session Verification

Verification shall establish that:

- Eligible accounts can authenticate using valid credentials.
- Invalid credentials are rejected.
- Suspended accounts cannot exercise protected functionality.
- Authentication failures do not unnecessarily disclose account information.
- Repeated authentication attempts remain subject to applicable restrictions.
- Expired and revoked sessions cannot authorise protected operations.
- Logout terminates the targeted session.
- Security-related revocation remains effective.

### 22.3 Credential Management Verification

Verification shall establish that:

- Password eligibility requirements remain consistent.
- Password information remains confidential.
- Authenticated password changes require current credential verification.
- Invalid password changes preserve existing credentials.
- Account recovery credentials remain purpose-specific and time-limited.
- Recovery credentials cannot be consumed more than once.
- Concurrent recovery attempts preserve credential integrity.
- Account recovery does not restore revoked permissions or account eligibility.

### 22.4 Authorisation Verification

Verification shall establish that:

- Operational roles remain limited to their authorised scope.
- Protected operations are denied by default.
- Permission delegation remains appropriately restricted.
- Agency contexts remain independently evaluated.
- Stakeholder relationships establish only explicitly authorised access.
- Resource-level restrictions remain enforceable.
- Information-level restrictions remain enforceable.
- Collection and reporting operations exclude unauthorised information.
- Historical access remains explicitly controlled.
- Revoked permissions cannot authorise subsequent protected operations.

### 22.5 Accountability Verification

Verification shall establish that:

- Security-significant activities produce appropriate audit information.
- Authentication credentials are excluded from audit records.
- Account and relationship changes remain historically attributable.
- Historical information remains protected.
- Account disposal respects applicable preservation requirements.

Detailed test cases shall be established during subsequent testing and implementation activities.

## 23. Release Summary

### 23.1 MVP Business Rules

This specification establishes 42 business rules applicable to MVP User and Access Management functionality.

| Classification | Number of Rules |
|----------------|----------------:|
| Mandatory      |              38 |
| Conditional    |               4 |
| Total          |              42 |

Conditional rules remain mandatory whenever their defined applicability conditions are satisfied.

The MVP shall establish consistent identity management, authentication, credential management, authorisation and stakeholder access behaviour.

### 23.2 Post-MVP Considerations

Future identity and access management extensions may include:

- Multi-factor authentication.
- External identity provider integration.
- Single sign-on.
- Advanced session management.
- Advanced security activity analysis.
- Additional authentication credential types.
- More granular delegated permission management.

These considerations do not establish approved Post-MVP requirements.

Any future capability must be assessed against the established project scope and introduced through the applicable requirement and business rule change management processes.

### 23.3 Release Completion Criteria

User and Access Management functionality shall be considered eligible for release when:

- Applicable mandatory requirements have been satisfied.
- Applicable business rules have been implemented and verified.
- Required account lifecycle behaviour has been established.
- Authentication and credential protection requirements have been satisfied.
- Organisational and resource access restrictions have been verified.
- Effective access revocation has been verified.
- Critical concurrency and integrity conditions have been verified.
- Required security activity accountability has been established.
- Unresolved decisions affecting mandatory functionality have been resolved.
- No unresolved critical identity or access management defects remain.

## 24. Specification Maintenance

User and Access Management business rules shall remain consistent with:

- Established project scope.
- Applicable system requirements.
- Cross-domain business rules.
- Agency and Organisation Management business rules.
- Platform Administration business rules.
- Domain-specific stakeholder access policies.
- Domain and data models.
- Security design.
- Application architecture.
- Implementation artefacts.
- Verification evidence.

Changes affecting identity, authentication or authorisation shall be assessed for their impact across all applicable functional domains.

Changes shall follow the business rule change management conventions established in the [Business Rules Specification](README.md).
