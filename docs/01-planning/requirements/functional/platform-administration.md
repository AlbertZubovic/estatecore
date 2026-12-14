# 3.11 Platform Administration

[System Requirements](../README.md) |
[Functional Requirements](README.md)

## FR--ADM-001 - Agency Account Administration

The system shall allow authorised platform administrators
to oversee and administer agency accounts across
EstateCore's organisational environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.11 and 8.2
- **Verification Criteria:**
  - Registered agency accounts can be retrieved.
  - Agency account statuses can be reviewed.
  - Agency accounts can be suspended and reactivated.
  - Agency suspension prevents access to the affected
    organisational environment.
  - Historical agency records are retained.

## FR--ADM-002 - User Account Administration

The system shall allow authorised platform administrators
to oversee and administer registered user accounts.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.11 and 8.2
- **Verification Criteria:**
  - Registered user accounts can be retrieved.
  - User account statuses can be reviewed.
  - User accounts can be suspended and reactivated.
  - Suspended accounts cannot access the platform.
  - Historical user records and associations are retained.

## FR--ADM-003 - Platform-Level Access Management

The system shall allow appropriately authorised platform
administrators to manage platform-level roles and
access permissions.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.11 and 8.2
- **Verification Criteria:**
  - Platform-level administrative permissions can be
    granted and revoked by authorised administrators.
  - Platform-level permissions are managed independently
    of agency-level permissions.
  - Agency administrators cannot grant platform-level
    administrative permissions.
  - Unauthorised privilege escalation is prevented.
  - Administrative permission changes are recorded.

## FR--ADM-004 - Platform Configuration Management

The system shall allow authorised platform administrators
to retrieve and manage supported platform-wide
configuration settings.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.11
- **Verification Criteria:**
  - Supported platform configuration settings can be retrieved.
  - Valid configuration changes are persisted.
  - Invalid configuration changes are rejected.
  - Unauthorised configuration modifications are prevented.
  - Configuration changes are recorded.

## FR--ADM-005 - Platform Activity Monitoring

The system shall allow authorised platform administrators
to monitor significant administrative and security-related
activities across EstateCore.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.11 and 8.2
- **Verification Criteria:**
  - Significant administrative activities are recorded.
  - Activity records identify the responsible user,
    action, affected resource and timestamp.
  - Authorised platform administrators can retrieve
    recorded activities.
  - Activity records can be filtered by supported criteria.
  - Unauthorised access and modification of activity
    records are prevented.

## FR--ADM-006 - Administrative Issue Management

The system shall allow authorised platform administrators
to record, manage and resolve platform-level
administrative issues.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.11
- **Verification Criteria:**
  - Administrative issues can be recorded and retrieved.
  - Issues can be categorised and prioritised.
  - Issues can be assigned to responsible administrators.
  - Issue resolution statuses and outcomes can be recorded.
  - Historical administrative issue records are retained.
