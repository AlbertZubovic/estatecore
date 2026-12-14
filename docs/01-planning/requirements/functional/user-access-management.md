# 3.2 User and Access Management

[System Requirements](../README.md) |
[Functional Requirements](README.md)

## FR--IAM-001 - User Registration

The system shall allow individuals to register a user
account within EstateCore.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Valid registration creates a user account.
  - Invalid registration is rejected.
  - Duplicate accounts using the same email address are prevented.

## FR--IAM-002 - User Authentication

The system shall allow registered users to authenticate
using valid account credentials.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Valid credentials establish an authenticated session.
  - Invalid credentials are rejected.
  - Disabled accounts cannot authenticate.

## FR--IAM-003 - User Logout

The system shall allow authenticated users to terminate
their current authenticated session.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.2 and 8.2
- **Verification Criteria:**
  - Authenticated users can successfully log out.
  - Terminated sessions cannot be reused to access
    protected resources.

## FR--IAM-004 - User Profile Management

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

## FR--IAM-005 - Password Management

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

## FR--IAM-006 - Account Recovery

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

## FR--IAM-007 - Role-Based Access Control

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

## FR--IAM-008 - Stakeholder Association Management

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

## FR--IAM-009 - Resource-Level Access Control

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
