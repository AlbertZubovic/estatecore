# 3.7 Communication and Notifications

[System Requirements](../README.md) |
[Functional Requirements](README.md)

## FR--COM-001 - Internal Agency Communication

The system shall allow authorised agency staff to
communicate with other staff members within their
agency regarding operational activities.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.7 and 8.2
- **Verification Criteria:**
  - Agency staff can submit and retrieve internal messages.
  - Messages can be associated with relevant operational
    records.
  - Internal communications are restricted to authorised
    agency staff.

## FR--COM-002 - Stakeholder Communication

The system shall allow authorised users to exchange
messages with relevant stakeholders within their
authorised organisational and property associations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.7 and 8.2
- **Verification Criteria:**
  - Messages can be exchanged between authorised stakeholders.
  - Messages identify their sender and intended recipients.
  - Unauthorised stakeholder communication is prevented.

## FR--COM-003 - Contextual Communication

The system shall allow authorised users to associate
communications with relevant properties, tenancies,
maintenance requests and work orders.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.7 and 8.2
- **Verification Criteria:**
  - Communications can be associated with supported records.
  - Associated communications can be retrieved from
    their relevant records.
  - Communication access respects applicable resource-level
    permissions.

## FR--COM-004 - Operational Notifications

The system shall notify relevant users of significant
operational events within their authorised scope.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.7
- **Verification Criteria:**
  - Supported operational events generate notifications.
  - Notifications are delivered to relevant authorised users.
  - Users can retrieve their notifications.
  - Users can distinguish read and unread notifications.

## FR--COM-005 - Deadline Reminders

The system shall notify relevant users of upcoming
operational deadlines and outstanding obligations.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** REF-001, Section 6.7
- **Verification Criteria:**
  - Reminders are generated for supported deadlines.
  - Reminders are delivered to relevant authorised users.
  - Reminders reflect changes to applicable deadlines.
  - Completed or cancelled obligations do not generate
    further reminders.

## FR--COM-006 - Communication History

The system shall maintain and provide access to
historical communications within each user's
authorised scope.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.7
- **Verification Criteria:**
  - Historical communications can be retrieved.
  - Communication records retain sender information
    and timestamps.
  - Communications remain associated with their
    relevant operational records.
  - Unauthorised communication history is not disclosed.
  
