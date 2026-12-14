# 3.6 Maintenance and Contractor Management

[System Requirements](../README.md) |
[Functional Requirements](README.md)

## FR--MNT-001 - Maintenance Request Submission

The system shall allow authorised users to submit
maintenance requests for properties and rental units
within their authorised scope.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Valid maintenance requests can be submitted.
  - Requests are associated with the relevant property
    or rental unit.
  - Requests include a description of the reported issue.
  - Invalid or unauthorised submissions are rejected.

## FR--MNT-002 - Maintenance Request Management

The system shall allow authorised users to retrieve
maintenance requests and authorised agency staff to
update permitted request information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Existing maintenance requests can be retrieved.
  - Valid request information changes are persisted.
  - Requests can be filtered by supported criteria.
  - Unauthorised access and modifications are prevented.

## FR--MNT-003 - Maintenance Assessment and Prioritisation

The system shall allow authorised agency staff to assess
maintenance requests and determine their priority and
required maintenance action.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Maintenance assessment outcomes can be recorded.
  - Maintenance requests can be assigned priority levels.
  - Requests can be approved or rejected for further action.
  - Assessment decisions and associated reasons are retained.

## FR--MNT-004 - Contractor Management

The system shall allow authorised agency staff to
establish and manage associations with contractors
available to undertake maintenance work.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.6
- **Verification Criteria:**
  - Valid contractor associations can be established.
  - Contractor information can be retrieved and updated.
  - Inactive contractor associations cannot be used
    for new maintenance assignments.
  - Historical contractor associations are retained.

## FR--MNT-005 - Work Order Management

The system shall allow authorised agency staff to create
and manage work orders associated with approved
maintenance requests.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Valid work orders can be created.
  - Work orders are associated with maintenance requests.
  - Work orders define the required maintenance work.
  - Work orders cannot be created for rejected requests.

## FR--MNT-006 - Contractor Assignment

The system shall allow authorised agency staff to assign
eligible contractors to maintenance work orders.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Eligible contractors can be assigned to work orders.
  - Existing contractor assignments can be modified.
  - Assigned contractors can access relevant work information.
  - Unauthorised contractor assignments are rejected.

## FR--MNT-007 - Maintenance Scheduling

The system shall allow authorised agency staff and
assigned contractors to coordinate scheduled
maintenance activities.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.6
- **Verification Criteria:**
  - Scheduled maintenance dates can be recorded.
  - Existing maintenance schedules can be updated.
  - Assigned contractors can retrieve relevant schedules.
  - Invalid scheduling information is rejected.

## FR--MNT-008 - Maintenance Progress and Completion Tracking

The system shall allow authorised agency staff and
assigned contractors to record and track the progress
and completion of maintenance work.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.6 and 8.2
- **Verification Criteria:**
  - Maintenance progress updates can be recorded.
  - Current maintenance and work order statuses
    can be retrieved.
  - Invalid lifecycle transitions are prevented.
  - Authorised agency staff can confirm work completion.
  - Completion dates and outcomes are retained.

## FR--MNT-009 - Maintenance History

The system shall allow authorised users to retrieve
historical maintenance requests, work orders and
associated maintenance activities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.6
- **Verification Criteria:**
  - Historical maintenance records can be retrieved.
  - Records remain associated with their relevant properties
    or rental units.
  - Completed and cancelled maintenance records are retained.
  - Unauthorised maintenance records are not disclosed.
