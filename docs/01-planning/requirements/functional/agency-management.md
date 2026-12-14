# 3.1 Agency and Organisation Management

[System Requirements](../README.md) |
[Functional Requirements](README.md)

## FR-AGY-001 - Agency Registration

The system shall allow registered users to establish a new
real estate agency within EstateCore.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Valid registration creates an agency.
  - Invalid registration is rejected.
  - The registering user becomes an agency administrator.

## FR-AGY-002 - Agency Profile Management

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

## FR-AGY-003 - Agency Configuration Management

The system shall allow authorised agency administrators
to manage their agency's operational settings.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.1
- **Verification Criteria:**
  - Valid configuration changes are persisted.
  - Invalid configuration changes are rejected.
  - Configuration changes only affect the associated agency.

## FR-AGY-004 - Agency Staff Invitation

The system shall allow authorised agency administrators
to invite individuals to join their agency.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Valid invitations are created and issued.
  - Duplicate pending invitations are prevented.
  - Unauthorised users cannot issue invitations.

## FR-AGY-005 - Agency Invitation Acceptance

The system shall allow invited individuals to accept
valid invitations and establish agency memberships.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Accepting a valid invitation creates an agency membership.
  - Expired, revoked or previously accepted invitations are rejected.
  - Invitations cannot be accepted by unintended recipients.

## FR-AGY-006 - Agency Membership Retrieval

The system shall allow authorised agency administrators
to view their agency's memberships and associated roles.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Existing agency memberships can be retrieved.
  - Membership information includes associated roles and statuses.
  - Memberships belonging to unauthorised agencies are not disclosed.

## FR-AGY-007 - Agency Staff Role Management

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

## FR-AGY-008 - Agency Membership Removal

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

## FR-AGY-009 - Agency Data Isolation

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
  
