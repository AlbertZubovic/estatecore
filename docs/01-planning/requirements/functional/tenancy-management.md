# 3.4 Tenancy Management

[System Requirements](../README.md) |
[Functional Requirements](README.md)

## FR--TEN-001 - Tenancy Creation

The system shall allow authorised agency staff to establish
tenancies for rental units within their authorised property
portfolio.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Valid tenancy creation establishes a tenancy record.
  - Each tenancy is associated with a rental unit.
  - Invalid tenancy creation is rejected.
  - Conflicting tenancy periods for the same rental unit
    are prevented.

## FR--TEN-002 - Tenancy Information Management

The system shall allow authorised users to view tenancy
information and authorised agency staff to update permitted
tenancy information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Existing tenancy information can be retrieved.
  - Valid tenancy information changes are persisted.
  - Invalid or unauthorised modifications are rejected.
  - Changes comply with applicable tenancy lifecycle rules.

## FR--TEN-003 - Tenant Association Management

The system shall allow authorised agency staff to manage
associations between tenants and rental agreements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Valid tenant associations can be established.
  - Multiple tenants can be associated with a single tenancy.
  - Duplicate tenant associations are prevented.
  - Historical tenant associations are retained.

## FR--TEN-004 - Rental Agreement Management

The system shall allow authorised agency staff to establish
and manage the terms and conditions of rental agreements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Rental agreement terms can be recorded and retrieved.
  - Rental agreements define applicable tenancy periods,
    rental amounts and payment frequencies.
  - Invalid or inconsistent agreement terms are rejected.
  - Historical agreement terms are retained when amended.

## FR--TEN-005 - Tenancy Commencement

The system shall support the commencement of tenancies
in accordance with their established rental agreements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Eligible tenancies can commence.
  - Tenancies that do not satisfy commencement
    requirements cannot commence.
  - Commencement is reflected in tenancy status.
  - Commencement is reflected in rental unit occupancy.

## FR--TEN-006 - Tenancy Renewal

The system shall allow authorised agency staff to renew
eligible tenancies under updated or extended rental
agreement terms.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Eligible tenancies can be renewed.
  - Updated rental agreement terms can be established.
  - Renewals cannot introduce conflicting tenancy periods.
  - Previous rental agreement records remain accessible.

## FR--TEN-007 - Tenancy Termination

The system shall allow authorised agency staff to terminate
tenancies in accordance with applicable tenancy lifecycle
rules.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Eligible tenancies can be terminated.
  - Termination dates and reasons can be recorded.
  - Termination is reflected in tenancy and occupancy status
    when it takes effect.
  - Historical tenancy and financial records are retained.

## FR--TEN-008 - Tenancy Status Tracking

The system shall maintain and provide access to the
current lifecycle status of each tenancy.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Current tenancy statuses can be retrieved.
  - Statuses reflect applicable tenancy lifecycle events.
  - Invalid lifecycle transitions are prevented.
  - Historical status changes are retained.

## FR--TEN-009 - Rental Obligation Management

The system shall allow authorised agency staff to establish
and manage rental obligations associated with tenancy
agreements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.4 and 8.2
- **Verification Criteria:**
  - Rental obligations can be established from agreement terms.
  - Changes to rental obligations have defined effective dates.
  - Invalid rental obligation changes are rejected.
  - Historical rental obligations remain accessible.

## FR--TEN-010 - Tenancy Documentation Management

The system shall allow authorised users to upload, retrieve
and manage documents associated with tenancies and rental
agreements.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** REF-001, Section 6.4
- **Verification Criteria:**
  - Supported tenancy documents can be uploaded.
  - Documents are associated with the relevant tenancy.
  - Authorised users can retrieve tenancy documents.
  - Unauthorised document access is prevented.

## FR--TEN-011 - Tenancy History

The system shall allow authorised users to retrieve
historical tenancy records associated with rental units
within their authorised scope.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.4
- **Verification Criteria:**
  - Historical tenancies can be retrieved.
  - Historical tenancies remain associated with their
    respective rental units.
  - Historical tenancy information remains accessible
    following renewal or termination.
  - Unauthorised historical records are not disclosed.
