# 3.3 Property and Portfolio Management

[System Requirements](../README.md) |
[Functional Requirements](README.md)

## FR--PRP-001 - Property Registration

The system shall allow authorised agency staff to register
residential properties within their agency's portfolio.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Valid property registration creates a property record.
  - Invalid property registration is rejected.
  - Registered properties are associated with the relevant agency.
  - Unauthorised users cannot register properties.

## FR--PRP-002 - Property Information Management

The system shall allow authorised agency staff to view and
update property information within their authorised portfolio.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Existing property information can be retrieved.
  - Valid property information changes are persisted.
  - Invalid property information changes are rejected.
  - Unauthorised property modifications are prevented.

## FR--PRP-003 - Property Archival

The system shall allow authorised agency staff to archive
properties that are no longer under active agency management.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.3
- **Verification Criteria:**
  - Eligible properties can be archived.
  - Properties with active tenancies cannot be archived.
  - Archived properties are excluded from active portfolios.
  - Historical property records remain accessible to
    authorised users.

## FR--PRP-004 - Rental Unit Management

The system shall allow authorised agency staff to create,
view and update individual rental units associated with
residential properties.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Valid rental units can be created.
  - Each rental unit is associated with a property.
  - A property can contain multiple rental units.
  - Authorised rental unit information changes are persisted.

## FR--PRP-005 - Property Portfolio Management

The system shall allow authorised agency staff to view,
search and filter properties within their authorised
property portfolio.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Authorised properties are displayed within the portfolio.
  - Properties can be searched using relevant property information.
  - Properties can be filtered using supported criteria.
  - Unauthorised properties are excluded from portfolio results.

## FR--PRP-006 - Property Ownership Management

The system shall allow authorised agency staff to establish
and manage ownership associations between property owners
and residential properties.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Valid property ownership associations can be established.
  - A property can be associated with multiple owners.
  - An owner can be associated with multiple properties.
  - Historical ownership associations are retained.

## FR--PRP-007 - Property Manager Assignment

The system shall allow authorised agency administrators
to assign and reassign property managers to properties
within their agency's portfolio.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Eligible property managers can be assigned to properties.
  - Existing property manager assignments can be modified.
  - Property managers belonging to unauthorised agencies
    cannot be assigned.
  - Assignment changes are reflected in applicable
    resource-level access permissions.

## FR--PRP-008 - Property Documentation Management

The system shall allow authorised users to upload, retrieve
and manage documents associated with residential properties.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.3
- **Verification Criteria:**
  - Supported documents can be uploaded.
  - Uploaded documents are associated with the relevant property.
  - Authorised users can retrieve and remove documents.
  - Unsupported or invalid document uploads are rejected.

## FR--PRP-009 - Property Condition Tracking

The system shall allow authorised agency staff to record
and review the condition of managed properties and their
associated rental units.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.3
- **Verification Criteria:**
  - Property and rental unit condition information can be recorded.
  - Existing condition information can be retrieved.
  - Authorised condition updates are persisted.
  - Historical condition records are retained.

## FR--PRP-010 - Property Occupancy Tracking

The system shall allow authorised users to determine the
current occupancy status of managed rental units and
their associated properties.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.3 and 8.2
- **Verification Criteria:**
  - Rental unit occupancy status can be retrieved.
  - Occupancy status reflects applicable tenancy records.
  - Occupancy changes are reflected following relevant
    tenancy lifecycle events.
  - Property-level occupancy reflects the occupancy of
    its associated rental units.
