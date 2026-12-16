# EP-CMP - Compliance Management

[User Stories](README.md) | [User Roles and Personas](personas.md) | [Functional Requirements](../requirements/functional/compliance-management.md)

## 1. Epic Overview

### 1.1 Description

The Compliance Management epic establishes the
capabilities required for real estate agencies to
record, manage and monitor regulatory obligations
associated with residential properties and tenancies.

This epic encompasses compliance documentation
management, regulatory obligation tracking,
compliance deadline management, operational
reminders and historical compliance records.

The associated capabilities support structured
compliance administration, operational accountability
and the preservation of supporting compliance
evidence.

EstateCore facilitates compliance management but
does not independently determine whether an agency,
property or tenancy satisfies all applicable
regulatory requirements.

### 1.2 Business Objectives

- Centralise compliance documentation.
- Maintain structured regulatory obligation records.
- Associate regulatory obligations with relevant
  properties and tenancies.
- Improve visibility into outstanding compliance
  obligations.
- Identify overdue regulatory obligations.
- Support compliance deadline management.
- Reduce the likelihood of missed compliance deadlines.
- Associate supporting evidence with regulatory
  obligations.
- Maintain historical compliance records.
- Preserve previous obligation statuses and outcomes.
- Improve operational accountability.
- Prevent unauthorised compliance information access.
- Support agency compliance review activities.

### 1.3 Associated Personas

| Persona Identifier | Persona              | Relationship                                                                                                |
|--------------------|----------------------|-------------------------------------------------------------------------------------------------------------|
| PER-AGY            | Agency Administrator | Oversees agency compliance activities and regulatory obligations.                                           |
| PER-MGR            | Property Manager     | Records regulatory obligations, manages compliance documentation and monitors outstanding responsibilities. |
| PER-OWN            | Property Owner       | Benefits from improved visibility into property-related regulatory responsibilities.                        |
| PER-TEN            | Tenant               | Benefits from improved management of applicable residential tenancy obligations.                            |
| PER-CON            | Contractor           | May undertake maintenance or inspection activities that produce supporting compliance evidence.             |

Property owners, tenants and contractors are indirect
beneficiaries of compliance management functionality.

Their association with this epic does not automatically
grant access to compliance records or supporting
documentation.

### 1.4 Business Value

This epic enables real estate agencies to maintain
structured and traceable records of regulatory
obligations and supporting compliance documentation.

The associated capabilities improve visibility into
outstanding responsibilities, reduce reliance on
fragmented documentation and support the timely
completion of compliance-related activities.

Historical compliance records provide operational
context for internal reviews, property management
activities and regulatory enquiries.

### 1.5 Scope

The scope of this epic includes:

- Compliance document uploading.
- Compliance document retrieval.
- Compliance document management.
- Property compliance document associations.
- Tenancy compliance document associations.
- Document issue date recording.
- Document expiry date recording.
- Regulatory obligation creation.
- Regulatory obligation management.
- Property and tenancy obligation associations.
- Supporting compliance evidence associations.
- Outstanding obligation tracking.
- Completed obligation tracking.
- Overdue obligation identification.
- Compliance deadline management.
- Compliance reminder generation.
- Historical compliance record retrieval.
- Historical obligation status preservation.
- Historical supporting documentation retrieval.

Automated legal interpretation, regulatory
certification, automated government submissions
and external regulatory authority integrations
are outside the currently defined scope.

### 1.6 Requirement References

- FR-CMP-001 - Compliance Documentation Management.
- FR-CMP-002 - Regulatory Obligation Tracking.
- FR-CMP-003 - Compliance Deadlines and Reminders.
- FR-CMP-004 - Compliance History.

### 1.7 Dependencies

- EP-AGY - Agency and Organisation Management.
- EP-IAM - User and Access Management.
- EP-PRP - Property and Portfolio Management.
- EP-TEN - Tenancy Management.

Compliance reminder functionality additionally
depends on applicable notification and reminder
capabilities established within EP-COM.

Inspection records and maintenance records may
provide supporting compliance evidence where
appropriate.

Supporting file storage capabilities are required
for compliance documentation management.

### 1.8 Release Coverage

- **Priority:** Must Have
- **Release:** Post-MVP

Compliance documentation management, regulatory
obligation tracking and historical compliance
record retrieval constitute mandatory functionality
within the intended compliance management release.

Enhanced compliance deadline management and
automated reminders are classified as Should Have
Post-MVP functionality.

Basic obligation due dates and overdue status
identification remain mandatory components of
regulatory obligation tracking.

No standalone compliance management functionality
is required for the initial EstateCore MVP.

## 2. Feature Catalogue

| Feature Identifier | Feature                             | Priority    | Release  |
|--------------------|-------------------------------------|-------------|----------|
| FT-CMP-001         | Compliance Documentation Management | Must Have   | Post-MVP |
| FT-CMP-002         | Regulatory Obligation Management    | Must Have   | Post-MVP |
| FT-CMP-003         | Compliance Deadlines and Reminders  | Should Have | Post-MVP |
| FT-CMP-004         | Compliance History                  | Must Have   | Post-MVP |

## 3. Features and User Stories

### 3.1 FT-CMP-001 - Compliance Documentation Management

#### Feature Description

Enables authorised agency staff to upload, retrieve
and manage compliance documentation associated
with managed properties and tenancies.

This feature additionally supports document issue
dates, expiry dates and the preservation of
supporting compliance documentation.

#### Feature Attributes

- **Parent Epic:** EP-CMP
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-001
  - FR-IAM-009
  - FR-AGY-009
  - DR-STO-002
  - DR-ISO-002
  - DR-RET-002
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP
  - EP-TEN
  - Supporting file storage capabilities

#### Business Value

Provides agencies with a centralised mechanism
for managing compliance documentation and
maintaining supporting evidence associated with
managed properties and tenancies.

#### Associated User Stories

| Identifier | User Story                                        | Priority  | Release  |
|------------|---------------------------------------------------|-----------|----------|
| US-CMP-001 | Upload Compliance Documentation                   | Must Have | Post-MVP |
| US-CMP-002 | Retrieve and Manage Compliance Documentation      | Must Have | Post-MVP |
| US-CMP-003 | Record Compliance Document Issue and Expiry Dates | Must Have | Post-MVP |

#### US-CMP-001 - Upload Compliance Documentation

**User Story**

As a property manager,
I want to upload compliance documentation associated
with managed properties and tenancies,
so that supporting regulatory documentation can
be securely maintained and retrieved.

**Attributes**

- **Parent Epic:** EP-CMP
- **Parent Feature:** FT-CMP-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-001
  - FR-IAM-009
  - FR-AGY-009
  - DR-STO-002
  - DR-INT-002
  - DR-ISO-002
  - NFR-SEC-006
- **Dependencies:**
  - EP-PRP
  - EP-TEN
  - Supporting file storage capabilities

**Acceptance Criteria**

**Scenario 1: Upload property compliance documentation**

- **Given** an authorised agency staff member
  and an eligible managed property.
- **When** a valid supported compliance document
  is uploaded.
- **Then** the document is successfully stored.
- **And** the document is associated with the
  relevant property.

**Scenario 2: Upload tenancy compliance documentation**

- **Given** an authorised agency staff member
  and an eligible tenancy.
- **When** a valid supported compliance document
  is uploaded.
- **Then** the document is successfully stored.
- **And** the document is associated with the
  relevant tenancy.

**Scenario 3: Record document information**

- **Given** an authorised agency staff member
  uploading compliance documentation.
- **When** valid document information is submitted.
- **Then** applicable document identification
  information is retained.
- **And** the document remains identifiable within
  its associated operational context.

**Scenario 4: Upload multiple compliance documents**

- **Given** a property or tenancy requiring
  multiple supporting compliance documents.
- **When** valid individual documents are uploaded.
- **Then** each document is successfully retained.
- **And** each document maintains its applicable
  operational associations.

**Scenario 5: Unsupported document upload**

- **Given** an authorised agency staff member.
- **When** an unsupported or invalid file is
  submitted.
- **Then** the upload is rejected.
- **And** no invalid compliance document record
  is established.

**Scenario 6: Invalid operational association**

- **Given** a compliance document upload containing
  an invalid property or tenancy association.
- **When** the upload is submitted.
- **Then** the operation is rejected.
- **And** no inconsistent document association
  is established.

**Scenario 7: Document storage failure**

- **Given** an attempted compliance document upload.
- **When** the storage operation fails before
  successful completion.
- **Then** the operation is not incorrectly
  represented as successful.
- **And** no inconsistent document reference
  remains accessible.

**Scenario 8: Unauthorised compliance document upload**

- **Given** a user without the required compliance
  documentation permissions.
- **When** the user attempts to upload a
  compliance document.
- **Then** the operation is rejected.

**Scenario 9: Cross-agency compliance document association**

- **Given** a user operating within an authorised
  agency environment.
- **When** the user attempts to associate a
  compliance document with an unauthorised
  property or tenancy belonging to another agency.
- **Then** the operation is rejected.
- **And** organisational data isolation is preserved.

#### US-CMP-002 - Retrieve and Manage Compliance Documentation

**User Story**

As a property manager,
I want to retrieve and manage existing compliance
documentation,
so that relevant regulatory information can be
reviewed and maintained throughout property and
tenancy operations.

**Attributes**

- **Parent Epic:** EP-CMP
- **Parent Feature:** FT-CMP-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-001
  - FR-IAM-009
  - FR-AGY-009
  - DR-RET-002
  - DR-RET-003
  - DR-ARC-003
  - DR-AUD-002
  - NFR-PER-004
- **Dependencies:**
  - US-CMP-001

**Acceptance Criteria**

**Scenario 1: Retrieve property compliance documentation**

- **Given** a property containing compliance
  documentation.
- **When** an authorised staff member retrieves
  its compliance documents.
- **Then** applicable authorised documents are
  returned.

**Scenario 2: Retrieve tenancy compliance documentation**

- **Given** a tenancy containing compliance
  documentation.
- **When** an authorised staff member retrieves
  its compliance documents.
- **Then** applicable authorised documents are
  returned.

**Scenario 3: Access stored compliance documentation**

- **Given** an existing stored compliance document.
- **When** an authorised staff member requests
  access to the document.
- **Then** the permitted document content is
  accessible.

**Scenario 4: Update compliance document information**

- **Given** a compliance document eligible for
  modification.
- **When** an authorised staff member submits
  valid changes to permitted document information.
- **Then** the changes are successfully persisted.
- **And** applicable historical changes remain
  traceable.

**Scenario 5: Replace outdated compliance documentation**

- **Given** an existing compliance document that
  has been superseded by newer documentation.
- **When** an authorised staff member records
  its replacement.
- **Then** the replacement document becomes
  identifiable as the applicable current document.
- **And** historical documentation remains retained
  according to applicable retention requirements.

**Scenario 6: Remove eligible compliance documentation**

- **Given** a compliance document eligible for
  removal.
- **When** an authorised staff member completes
  a valid removal operation.
- **Then** the document is removed or archived
  according to applicable data management rules.

**Scenario 7: Protected compliance documentation**

- **Given** a compliance document subject to
  mandatory retention requirements.
- **When** a prohibited permanent deletion is
  attempted.
- **Then** the operation is rejected.
- **And** the required compliance documentation
  remains retained.

**Scenario 8: Invalid document information changes**

- **Given** an existing compliance document.
- **When** invalid document information changes
  are submitted.
- **Then** the operation is rejected.
- **And** existing document information remains
  unchanged.

**Scenario 9: Paginated compliance document retrieval**

- **Given** a compliance document collection
  exceeding the supported page size.
- **When** an authorised user retrieves the
  collection.
- **Then** results are returned according to
  applicable pagination requirements.

**Scenario 10: Unauthorised document retrieval**

- **Given** a user without access to a particular
  compliance document.
- **When** the user attempts to retrieve its
  information or stored content.
- **Then** access is denied.
- **And** protected document information is
  not disclosed.

**Scenario 11: Unauthorised document modification**

- **Given** a user without the required compliance
  document management permissions.
- **When** the user attempts to modify or remove
  a compliance document.
- **Then** the operation is rejected.
- **And** existing document information remains
  unchanged.

#### US-CMP-003 - Record Compliance Document Issue and Expiry Dates

**User Story**

As a property manager,
I want to record issue and expiry dates associated
with compliance documentation,
so that time-sensitive documentation can be
identified and reviewed.

**Attributes**

- **Parent Epic:** EP-CMP
- **Parent Feature:** FT-CMP-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-001
  - DR-STO-004
  - DR-VAL-003
  - DR-VAL-004
  - DR-AUD-002
- **Dependencies:**
  - US-CMP-001
  - US-CMP-002

**Acceptance Criteria**

**Scenario 1: Record a document issue date**

- **Given** an existing compliance document
  containing an applicable issue date.
- **When** an authorised staff member records
  the valid issue date.
- **Then** the issue date is successfully retained.

**Scenario 2: Record a document expiry date**

- **Given** an existing compliance document
  containing an applicable expiry date.
- **When** an authorised staff member records
  the valid expiry date.
- **Then** the expiry date is successfully retained.

**Scenario 3: Documentation without an applicable expiry date**

- **Given** a compliance document for which
  an expiry date is not applicable.
- **When** valid document information is submitted
  without an expiry date.
- **Then** the document can be successfully
  established.

**Scenario 4: Retrieve document date information**

- **Given** a compliance document containing
  recorded issue and expiry dates.
- **When** an authorised staff member retrieves
  its information.
- **Then** the applicable document dates are
  available.

**Scenario 5: Identify expired documentation**

- **Given** a compliance document whose applicable
  expiry date has passed.
- **When** its expiry status is evaluated.
- **Then** the document is identifiable as expired.

**Scenario 6: Identify documentation without an expiry date**

- **Given** a compliance document without an
  applicable expiry date.
- **When** its expiry status is evaluated.
- **Then** the absence of an expiry date does
  not incorrectly classify the document as expired.

**Scenario 7: Invalid document date relationship**

- **Given** a compliance document requiring
  consistent issue and expiry dates.
- **When** an expiry date preceding its issue
  date is submitted.
- **Then** the operation is rejected.
- **And** no inconsistent document date information
  is established.

**Scenario 8: Correct document date information**

- **Given** an existing compliance document
  containing incorrect date information.
- **When** an authorised staff member submits
  a permitted correction.
- **Then** the corrected information is retained.
- **And** applicable historical changes remain
  traceable.

**Scenario 9: Unauthorised document date modification**

- **Given** a user without applicable document
  management permissions.
- **When** the user attempts to modify document
  issue or expiry dates.
- **Then** the operation is rejected.

### 3.2 FT-CMP-002 - Regulatory Obligation Management

#### Feature Description

Enables authorised agency staff to establish,
retrieve and manage regulatory obligations
associated with residential properties and
tenancies.

This feature supports obligation status tracking,
supporting evidence associations and the recording
of obligation completion outcomes.

#### Feature Attributes

- **Parent Epic:** EP-CMP
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-002
  - FR-IAM-009
  - FR-AGY-009
  - DR-INT-004
  - DR-ISO-002
  - DR-AUD-002
- **Dependencies:**
  - EP-PRP
  - EP-TEN
  - FT-CMP-001

#### Business Value

Provides agencies with a structured mechanism
for recording regulatory responsibilities,
monitoring outstanding obligations and retaining
supporting evidence of completed activities.

#### Associated User Stories

| Identifier | User Story                               | Priority  | Release  |
|------------|------------------------------------------|-----------|----------|
| US-CMP-004 | Establish Regulatory Obligations         | Must Have | Post-MVP |
| US-CMP-005 | View and Manage Regulatory Obligations   | Must Have | Post-MVP |
| US-CMP-006 | Associate Supporting Compliance Evidence | Must Have | Post-MVP |
| US-CMP-007 | Record Regulatory Obligation Completion  | Must Have | Post-MVP |

#### US-CMP-004 - Establish Regulatory Obligations

**User Story**

As a property manager,
I want to establish regulatory obligations associated
with managed properties and tenancies,
so that applicable regulatory responsibilities
can be recorded and monitored.

**Attributes**

- **Parent Epic:** EP-CMP
- **Parent Feature:** FT-CMP-002
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-OWN, PER-TEN
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-002
  - FR-IAM-009
  - FR-AGY-009
  - DR-VAL-001
  - DR-VAL-004
  - DR-ISO-002
  - DR-AUD-001
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP
  - EP-TEN

**Acceptance Criteria**

**Scenario 1: Establish a property regulatory obligation**

- **Given** an authorised agency staff member
  and an eligible managed property.
- **When** valid regulatory obligation information
  is submitted.
- **Then** the obligation is successfully
  established.
- **And** the obligation is associated with the
  relevant property.

**Scenario 2: Establish a tenancy regulatory obligation**

- **Given** an authorised agency staff member
  and an eligible tenancy.
- **When** valid regulatory obligation information
  is submitted.
- **Then** the obligation is successfully
  established.
- **And** the obligation is associated with the
  relevant tenancy.

**Scenario 3: Record regulatory obligation information**

- **Given** an authorised staff member establishing
  a regulatory obligation.
- **When** valid obligation information is submitted.
- **Then** its applicable identification,
  description and classification information
  are retained.

**Scenario 4: Establish an obligation with a due date**

- **Given** a regulatory obligation requiring
  completion by a specified date.
- **When** the obligation is established using
  a valid due date.
- **Then** the applicable due date is retained.

**Scenario 5: Establish an outstanding obligation**

- **Given** a newly established regulatory
  obligation that has not been completed.
- **When** its operational status is retrieved.
- **Then** the obligation is identifiable as
  outstanding.

**Scenario 6: Establish multiple regulatory obligations**

- **Given** a property or tenancy subject to
  multiple regulatory responsibilities.
- **When** valid individual obligations are
  established.
- **Then** each obligation is successfully retained.
- **And** each obligation remains independently
  identifiable.

**Scenario 7: Invalid regulatory obligation information**

- **Given** an authorised agency staff member.
- **When** incomplete or invalid regulatory
  obligation information is submitted.
- **Then** the operation is rejected.
- **And** no invalid obligation is established.

**Scenario 8: Inconsistent operational association**

- **Given** regulatory obligation information
  containing incompatible property and tenancy
  associations.
- **When** obligation creation is attempted.
- **Then** the operation is rejected.
- **And** no inconsistent relationship is
  established.

**Scenario 9: Unauthorised regulatory obligation creation**

- **Given** a user without the required regulatory
  obligation management permissions.
- **When** the user attempts to establish an
  obligation.
- **Then** the operation is rejected.

**Scenario 10: Cross-agency regulatory obligation creation**

- **Given** a user operating within an authorised
  agency environment.
- **When** the user attempts to establish an
  obligation for an unauthorised property or
  tenancy belonging to another agency.
- **Then** the operation is rejected.
- **And** organisational data isolation is preserved.

#### US-CMP-005 - View and Manage Regulatory Obligations

**User Story**

As a property manager,
I want to retrieve and manage regulatory obligations
within my authorised property portfolio,
so that outstanding, completed and overdue
responsibilities can be identified and reviewed.

**Attributes**

- **Parent Epic:** EP-CMP
- **Parent Feature:** FT-CMP-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-002
  - FR-IAM-009
  - FR-AGY-009
  - DR-VAL-004
  - DR-AUD-002
  - NFR-PER-004
- **Dependencies:**
  - US-CMP-004

**Acceptance Criteria**

**Scenario 1: Retrieve property regulatory obligations**

- **Given** a property containing regulatory
  obligations.
- **When** an authorised staff member retrieves
  its obligations.
- **Then** applicable authorised obligations
  are returned.

**Scenario 2: Retrieve tenancy regulatory obligations**

- **Given** a tenancy containing regulatory
  obligations.
- **When** an authorised staff member retrieves
  its obligations.
- **Then** applicable authorised obligations
  are returned.

**Scenario 3: Retrieve regulatory obligation details**

- **Given** an existing regulatory obligation.
- **When** an authorised staff member retrieves
  its information.
- **Then** its applicable description,
  classification, operational status, due date
  and associated records are available.

**Scenario 4: Distinguish outstanding and completed obligations**

- **Given** a collection containing outstanding
  and completed regulatory obligations.
- **When** an authorised staff member retrieves
  the collection.
- **Then** outstanding and completed obligations
  can be distinguished.

**Scenario 5: Identify overdue regulatory obligations**

- **Given** an outstanding regulatory obligation
  whose applicable due date has passed.
- **When** its deadline status is evaluated.
- **Then** the obligation is identifiable as overdue.

**Scenario 6: Identify an obligation that is not yet overdue**

- **Given** an outstanding regulatory obligation
  whose applicable due date has not passed.
- **When** its deadline status is evaluated.
- **Then** the obligation is not incorrectly
  classified as overdue.

**Scenario 7: Completed obligation deadline evaluation**

- **Given** a completed regulatory obligation
  whose original due date has passed.
- **When** its current operational status is
  evaluated.
- **Then** the obligation remains identifiable
  as completed.
- **And** it is not incorrectly classified as
  an outstanding overdue obligation.

**Scenario 8: Filter regulatory obligations**

- **Given** a collection containing regulatory
  obligations with different properties,
  tenancies and operational statuses.
- **When** an authorised staff member applies
  supported filters.
- **Then** only authorised obligations matching
  the selected criteria are returned.

**Scenario 9: Update regulatory obligation information**

- **Given** a regulatory obligation eligible
  for modification.
- **When** an authorised staff member submits
  valid changes to permitted obligation information.
- **Then** the changes are successfully persisted.
- **And** applicable historical changes remain
  traceable.

**Scenario 10: Cancel an eligible regulatory obligation record**

- **Given** a regulatory obligation record eligible
  for cancellation.
- **When** an authorised staff member records a
  valid cancellation with an appropriate reason.
- **Then** the record is identifiable as cancelled.
- **And** the cancellation reason is retained.
- **And** cancellation does not automatically
  establish that the underlying legal obligation
  has ceased to apply.

**Scenario 11: Invalid regulatory obligation modification**

- **Given** an existing regulatory obligation.
- **When** invalid or prohibited modifications
  are attempted.
- **Then** the operation is rejected.
- **And** existing obligation information remains
  unchanged.

**Scenario 12: Empty regulatory obligation collection**

- **Given** an authorised user without matching
  regulatory obligations.
- **When** regulatory obligations are retrieved.
- **Then** an empty result is returned.

**Scenario 13: Paginated regulatory obligation retrieval**

- **Given** a regulatory obligation collection
  exceeding the supported page size.
- **When** an authorised user retrieves the
  collection.
- **Then** results are returned according to
  applicable pagination requirements.

**Scenario 14: Unauthorised regulatory obligation management**

- **Given** a user without access to a particular
  regulatory obligation.
- **When** the user attempts to retrieve or modify
  the obligation.
- **Then** the operation is rejected.
- **And** protected obligation information is
  not disclosed or modified.

#### US-CMP-006 - Associate Supporting Compliance Evidence

**User Story**

As a property manager,
I want to associate supporting compliance evidence
with regulatory obligations,
so that completed compliance-related activities
can be substantiated and reviewed.

**Attributes**

- **Parent Epic:** EP-CMP
- **Parent Feature:** FT-CMP-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-002
  - FR-CMP-001
  - FR-IAM-009
  - DR-INT-004
  - DR-ISO-002
  - DR-RET-002
- **Dependencies:**
  - US-CMP-001
  - US-CMP-002
  - US-CMP-004

**Acceptance Criteria**

**Scenario 1: Associate a compliance document with an obligation**

- **Given** an existing regulatory obligation
  and an eligible compliance document.
- **When** an authorised staff member establishes
  a valid evidence association.
- **Then** the association is successfully
  recorded.
- **And** the document remains identifiable as
  supporting evidence for the obligation.

**Scenario 2: Associate multiple supporting documents**

- **Given** a regulatory obligation requiring
  multiple supporting documents.
- **When** valid individual evidence associations
  are established.
- **Then** each association is successfully retained.

**Scenario 3: Retrieve supporting compliance evidence**

- **Given** a regulatory obligation containing
  supporting evidence.
- **When** an authorised staff member retrieves
  its evidence.
- **Then** applicable authorised evidence is
  available.

**Scenario 4: Remove an eligible evidence association**

- **Given** an evidence association eligible
  for removal.
- **When** an authorised staff member completes
  a valid removal operation.
- **Then** the association is removed according
  to applicable retention rules.
- **And** the underlying document is not
  automatically deleted.

**Scenario 5: Preserve evidence history**

- **Given** a completed regulatory obligation
  containing supporting evidence.
- **When** newer compliance documentation is
  subsequently established.
- **Then** the historical obligation's supporting
  evidence remains traceable.

**Scenario 6: Invalid evidence association**

- **Given** a regulatory obligation and a
  compliance document with incompatible
  operational associations.
- **When** an evidence association is attempted.
- **Then** the operation is rejected.
- **And** no inconsistent relationship is
  established.

**Scenario 7: Duplicate evidence association**

- **Given** an existing association between
  a regulatory obligation and supporting
  compliance documentation.
- **When** an equivalent association is attempted.
- **Then** no invalid duplicate association
  is established.

**Scenario 8: Cross-agency evidence association**

- **Given** a regulatory obligation belonging
  to one agency environment.
- **When** an unauthorised evidence association
  with documentation belonging to another
  agency is attempted.
- **Then** the operation is rejected.
- **And** organisational data isolation is preserved.

**Scenario 9: Evidence does not automatically establish completion**

- **Given** an outstanding regulatory obligation.
- **When** supporting compliance evidence is
  successfully associated with the obligation.
- **Then** the evidence association is retained.
- **And** the obligation is not automatically
  recorded as completed solely because evidence
  has been attached.

**Scenario 10: Unauthorised evidence management**

- **Given** a user without applicable obligation
  or document management permissions.
- **When** the user attempts to establish or
  remove a supporting evidence association.
- **Then** the operation is rejected.

#### US-CMP-007 - Record Regulatory Obligation Completion

**User Story**

As a property manager,
I want to record the completion and outcome of
regulatory obligations,
so that completed responsibilities can be
distinguished from outstanding obligations
and reviewed when necessary.

**Attributes**

- **Parent Epic:** EP-CMP
- **Parent Feature:** FT-CMP-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-002
  - FR-CMP-004
  - DR-VAL-004
  - DR-RET-002
  - DR-AUD-002
  - NFR-REL-001
  - NFR-REL-002
  - NFR-REL-003
- **Dependencies:**
  - US-CMP-004
  - US-CMP-005
  - US-CMP-006

**Acceptance Criteria**

**Scenario 1: Record obligation completion**

- **Given** an outstanding regulatory obligation
  satisfying applicable completion conditions.
- **When** an authorised staff member records
  its completion.
- **Then** the obligation is recorded as completed.

**Scenario 2: Record obligation completion information**

- **Given** a regulatory obligation eligible
  for completion.
- **When** an authorised staff member records
  its completion.
- **Then** the completion date and applicable
  completion outcome are retained.
- **And** the responsible recording user remains
  identifiable.

**Scenario 3: Complete an overdue obligation**

- **Given** an outstanding overdue regulatory
  obligation satisfying applicable completion
  conditions.
- **When** an authorised staff member records
  its completion.
- **Then** the obligation is recorded as completed.
- **And** its original due date and actual
  completion date remain available.

**Scenario 4: Preserve supporting compliance evidence**

- **Given** a regulatory obligation containing
  supporting compliance evidence.
- **When** the obligation is successfully completed.
- **Then** its supporting evidence associations
  remain retained.

**Scenario 5: Missing required supporting evidence**

- **Given** a regulatory obligation whose
  completion conditions require supporting
  evidence.
- **When** completion is attempted without
  the required evidence.
- **Then** the operation is rejected.
- **And** the obligation remains outstanding.

**Scenario 6: Invalid obligation lifecycle transition**

- **Given** a regulatory obligation in a
  lifecycle state that prohibits completion.
- **When** completion is attempted.
- **Then** the operation is rejected.
- **And** the existing obligation state remains
  unchanged.

**Scenario 7: Repeated obligation completion**

- **Given** a regulatory obligation that has
  already been successfully completed.
- **When** the same logical completion operation
  is retried.
- **Then** no unintended duplicate completion
  event is established.

**Scenario 8: Concurrent obligation modifications**

- **Given** an existing outstanding regulatory
  obligation.
- **When** incompatible completion and cancellation
  operations are attempted concurrently.
- **Then** the resulting obligation state remains
  consistent.
- **And** incompatible changes cannot both
  become effective.

**Scenario 9: Obligation completion transaction failure**

- **Given** an obligation completion operation
  affecting multiple related records.
- **When** a failure occurs before the transaction
  completes.
- **Then** incomplete completion changes are
  not persisted.
- **And** the obligation remains in a consistent
  operational state.

**Scenario 10: Unauthorised obligation completion**

- **Given** a user without the required regulatory
  obligation completion permissions.
- **When** the user attempts to complete an
  obligation.
- **Then** the operation is rejected.
- **And** existing obligation information remains
  unchanged.

**Scenario 11: Completion does not constitute legal certification**

- **Given** a successfully completed regulatory
  obligation.
- **When** its completion information is retrieved.
- **Then** the recorded completion outcome is
  available.
- **And** the system does not represent the
  completion as independent legal certification.

### 3.3 FT-CMP-003 - Compliance Deadlines and Reminders

#### Feature Description

Enables authorised agency staff to manage
compliance deadlines and receive reminders
for upcoming regulatory obligations.

This feature supports deadline updates,
reminder generation and the prevention of
unnecessary reminders for completed or
cancelled obligations.

#### Feature Attributes

- **Parent Epic:** EP-CMP
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
- **Priority:** Should Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-003
  - FR-COM-004
  - FR-COM-005
  - DR-STO-004
  - DR-AUD-002
  - NFR-REL-003
- **Dependencies:**
  - FT-CMP-002
  - EP-COM
  - Supporting scheduled processing capabilities

#### Business Value

Improves visibility into approaching regulatory
deadlines and reduces reliance on manual
compliance monitoring.

The associated capabilities support timely
operational action and reduce the likelihood
of regulatory responsibilities being overlooked.

#### Associated User Stories

| Identifier | User Story                            | Priority    | Release  |
|------------|---------------------------------------|-------------|----------|
| US-CMP-008 | Manage Compliance Deadlines           | Should Have | Post-MVP |
| US-CMP-009 | Receive Compliance Deadline Reminders | Should Have | Post-MVP |

#### US-CMP-008 - Manage Compliance Deadlines

**User Story**

As a property manager,
I want to manage and review compliance deadlines,
so that upcoming regulatory responsibilities
can be monitored and appropriate operational
action can be undertaken.

**Attributes**

- **Parent Epic:** EP-CMP
- **Parent Feature:** FT-CMP-003
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Should Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-003
  - FR-CMP-002
  - DR-STO-004
  - DR-VAL-004
  - DR-AUD-002
- **Dependencies:**
  - US-CMP-004
  - US-CMP-005

**Acceptance Criteria**

**Scenario 1: Establish a compliance deadline**

- **Given** an existing regulatory obligation
  eligible for deadline assignment.
- **When** an authorised staff member records
  a valid compliance deadline.
- **Then** the deadline is successfully retained.

**Scenario 2: Update an existing compliance deadline**

- **Given** an outstanding regulatory obligation
  containing a recorded deadline.
- **When** an authorised staff member submits
  a permitted deadline correction or update.
- **Then** the effective deadline is updated.
- **And** applicable historical deadline information
  remains traceable.

**Scenario 3: Retrieve upcoming compliance deadlines**

- **Given** a collection of outstanding regulatory
  obligations containing future deadlines.
- **When** an authorised staff member retrieves
  upcoming compliance deadlines.
- **Then** applicable authorised deadlines are
  returned.

**Scenario 4: Filter compliance deadlines**

- **Given** regulatory obligations containing
  different compliance deadlines.
- **When** an authorised staff member applies
  a supported date range filter.
- **Then** only authorised obligations matching
  the selected date range are returned.

**Scenario 5: Retrieve overdue compliance obligations**

- **Given** outstanding regulatory obligations
  whose applicable deadlines have passed.
- **When** an authorised staff member retrieves
  overdue compliance obligations.
- **Then** applicable overdue obligations are
  returned.

**Scenario 6: Reevaluate status following a deadline change**

- **Given** an outstanding regulatory obligation
  containing a recorded deadline.
- **When** a permitted deadline update is
  successfully completed.
- **Then** its deadline status reflects the
  updated effective deadline.

**Scenario 7: Preserve previous deadline information**

- **Given** a regulatory obligation whose
  deadline has been modified.
- **When** an authorised staff member retrieves
  applicable historical changes.
- **Then** previous deadline information remains
  traceable.

**Scenario 8: Invalid compliance deadline information**

- **Given** an existing regulatory obligation.
- **When** invalid or prohibited deadline
  information is submitted.
- **Then** the operation is rejected.
- **And** the existing effective deadline
  remains unchanged.

**Scenario 9: Protected historical deadline information**

- **Given** a completed regulatory obligation
  containing historical deadline information.
- **When** a prohibited deadline modification
  is attempted.
- **Then** the operation is rejected.
- **And** historical deadline information remains
  unchanged.

**Scenario 10: Unauthorised deadline management**

- **Given** a user without applicable compliance
  deadline management permissions.
- **When** the user attempts to establish or
  modify a compliance deadline.
- **Then** the operation is rejected.

**Scenario 11: Deadline changes do not alter legal requirements**

- **Given** a regulatory obligation containing
  a recorded deadline.
- **When** an authorised staff member updates
  its recorded deadline.
- **Then** the system retains the permitted update.
- **And** the update is not represented as an
  automatic legal extension of the underlying
  regulatory deadline.

#### US-CMP-009 - Receive Compliance Deadline Reminders

**User Story**

As a property manager,
I want to receive reminders for upcoming
regulatory obligations,
so that appropriate action can be undertaken
before applicable compliance deadlines.

**Attributes**

- **Parent Epic:** EP-CMP
- **Parent Feature:** FT-CMP-003
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Should Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-003
  - FR-COM-004
  - FR-COM-005
  - FR-IAM-009
  - NFR-REL-002
  - NFR-REL-003
  - NFR-REL-004
- **Dependencies:**
  - US-CMP-008
  - EP-COM
  - Supporting scheduled processing capabilities

**Acceptance Criteria**

**Scenario 1: Generate an upcoming compliance reminder**

- **Given** an outstanding regulatory obligation
  approaching its applicable deadline.
- **When** the configured reminder conditions
  are satisfied.
- **Then** an appropriate compliance reminder
  is generated.

**Scenario 2: Deliver reminders to authorised recipients**

- **Given** a generated compliance reminder.
- **When** the reminder is delivered.
- **Then** it is delivered to relevant authorised
  recipients.
- **And** unauthorised users do not receive
  protected compliance information.

**Scenario 3: Identify the associated regulatory obligation**

- **Given** a received compliance reminder.
- **When** an authorised recipient retrieves
  its information.
- **Then** the associated regulatory obligation
  and applicable deadline are identifiable.

**Scenario 4: Retrieve compliance reminders**

- **Given** an authorised user containing
  generated compliance reminders.
- **When** the user retrieves their notifications.
- **Then** applicable compliance reminders are
  available through supported notification
  functionality.

**Scenario 5: Update reminders following a deadline change**

- **Given** an outstanding regulatory obligation
  with pending reminder activities.
- **When** its effective deadline is validly
  modified.
- **Then** future reminder activities reflect
  the updated deadline.
- **And** obsolete pending reminders are not
  incorrectly delivered.

**Scenario 6: Prevent reminders for completed obligations**

- **Given** a successfully completed regulatory
  obligation.
- **When** compliance reminder processing occurs.
- **Then** no further upcoming-deadline reminders
  are generated for that obligation.

**Scenario 7: Prevent reminders for cancelled obligations**

- **Given** a cancelled regulatory obligation
  record.
- **When** compliance reminder processing occurs.
- **Then** no further upcoming-deadline reminders
  are generated for that record.

**Scenario 8: Prevent reminders without applicable deadlines**

- **Given** a regulatory obligation without
  an applicable deadline.
- **When** deadline reminder processing occurs.
- **Then** no unsupported deadline reminder
  is generated.

**Scenario 9: Prevent duplicate reminder generation**

- **Given** a compliance reminder that has
  already been generated for a particular
  obligation and reminder occurrence.
- **When** the same logical reminder operation
  is repeated.
- **Then** no unintended duplicate reminder
  is generated.

**Scenario 10: Concurrent obligation completion and reminder processing**

- **Given** an outstanding regulatory obligation
  eligible for reminder generation.
- **When** obligation completion and reminder
  processing occur concurrently.
- **Then** the resulting reminder activity
  remains consistent with the effective
  obligation state.
- **And** pending obsolete reminders are
  suppressed before delivery where possible.

**Scenario 11: Reminder delivery failure**

- **Given** a generated compliance reminder.
- **When** its delivery operation fails.
- **Then** the failure is handled according
  to applicable reliability requirements.
- **And** the reminder is not incorrectly
  recorded as successfully delivered.

**Scenario 12: Unauthorised reminder retrieval**

- **Given** a user without access to a
  particular compliance reminder.
- **When** the user attempts to retrieve
  the reminder.
- **Then** access is denied.
- **And** protected compliance information
  is not disclosed.

### 3.4 FT-CMP-004 - Compliance History

#### Feature Description

Enables authorised agency staff to retrieve
historical regulatory obligations, previous
obligation statuses, completion information
and retained supporting compliance documentation.

This feature supports operational traceability
and the preservation of historical compliance
information throughout property and tenancy
lifecycles.

#### Feature Attributes

- **Parent Epic:** EP-CMP
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-004
  - FR-IAM-009
  - FR-AGY-009
  - DR-RET-002
  - DR-RET-003
  - DR-AUD-002
- **Dependencies:**
  - FT-CMP-001
  - FT-CMP-002

#### Business Value

Provides agencies with a traceable historical
record of regulatory responsibilities,
completion outcomes and supporting documentation.

The associated capabilities support operational
reviews, historical accountability and the
preservation of relevant compliance evidence.

#### Associated User Stories

| Identifier | User Story                                               | Priority  | Release  |
|------------|----------------------------------------------------------|-----------|----------|
| US-CMP-010 | View Historical Compliance Records                       | Must Have | Post-MVP |
| US-CMP-011 | Review Historical Compliance Evidence and Status Changes | Must Have | Post-MVP |

#### US-CMP-010 - View Historical Compliance Records

**User Story**

As an agency administrator,
I want to retrieve historical compliance records
associated with managed properties and tenancies,
so that previous regulatory responsibilities
and completion outcomes can be reviewed.

**Attributes**

- **Parent Epic:** EP-CMP
- **Parent Feature:** FT-CMP-004
- **Persona:** PER-AGY, PER-MGR
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-004
  - FR-IAM-009
  - FR-AGY-009
  - DR-RET-002
  - DR-ARC-001
  - NFR-PER-004
- **Dependencies:**
  - US-CMP-004
  - US-CMP-005
  - US-CMP-007

**Acceptance Criteria**

**Scenario 1: Retrieve property compliance history**

- **Given** a property containing historical
  regulatory obligations.
- **When** an authorised staff member retrieves
  its compliance history.
- **Then** applicable historical compliance
  records are returned.

**Scenario 2: Retrieve tenancy compliance history**

- **Given** a tenancy containing historical
  regulatory obligations.
- **When** an authorised staff member retrieves
  its compliance history.
- **Then** applicable historical compliance
  records are returned.

**Scenario 3: Retrieve completed regulatory obligations**

- **Given** a property or tenancy containing
  completed regulatory obligations.
- **When** an authorised staff member retrieves
  its historical compliance records.
- **Then** applicable completed obligations
  remain accessible.

**Scenario 4: Retrieve cancelled regulatory obligation records**

- **Given** a property or tenancy containing
  cancelled regulatory obligation records.
- **When** an authorised staff member retrieves
  applicable historical compliance information.
- **Then** retained cancelled records remain
  accessible.
- **And** their cancellation outcomes remain
  identifiable.

**Scenario 5: Retrieve historical completion information**

- **Given** a completed historical regulatory
  obligation.
- **When** an authorised staff member retrieves
  its information.
- **Then** the recorded completion date and
  applicable completion outcome remain available.

**Scenario 6: Filter historical compliance records**

- **Given** a collection containing historical
  compliance records from different periods.
- **When** an authorised staff member applies
  supported historical filters.
- **Then** only authorised records matching
  the selected criteria are returned.

**Scenario 7: Compliance history following tenancy termination**

- **Given** a terminated tenancy containing
  retained compliance records.
- **When** an authorised staff member retrieves
  its compliance history.
- **Then** retained historical compliance records
  remain accessible.
- **And** tenancy termination does not
  automatically remove required compliance
  information.

**Scenario 8: Compliance history following property archival**

- **Given** an archived property containing
  historical compliance records.
- **When** an authorised staff member retrieves
  its compliance history.
- **Then** retained historical records remain
  accessible according to applicable archival
  and retention requirements.

**Scenario 9: Empty compliance history**

- **Given** a property or tenancy without
  historical compliance records.
- **When** an authorised staff member retrieves
  its compliance history.
- **Then** an empty result is returned.

**Scenario 10: Paginated compliance history**

- **Given** a historical compliance collection
  exceeding the supported page size.
- **When** an authorised user retrieves the
  collection.
- **Then** results are returned according to
  applicable pagination requirements.

**Scenario 11: Unauthorised compliance history retrieval**

- **Given** a user without access to particular
  historical compliance records.
- **When** the user attempts to retrieve those
  records.
- **Then** access is denied.
- **And** protected compliance information is
  not disclosed.

#### US-CMP-011 - Review Historical Compliance Evidence and Status Changes

**User Story**

As an agency administrator,
I want to review historical regulatory obligation
status changes and supporting compliance evidence,
so that previous compliance-related activities
remain traceable and accountable.

**Attributes**

- **Parent Epic:** EP-CMP
- **Parent Feature:** FT-CMP-004
- **Persona:** PER-AGY, PER-MGR
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-CMP-004
  - FR-IAM-009
  - DR-RET-002
  - DR-RET-003
  - DR-AUD-001
  - DR-AUD-002
- **Dependencies:**
  - US-CMP-002
  - US-CMP-006
  - US-CMP-007
  - US-CMP-010

**Acceptance Criteria**

**Scenario 1: Retrieve historical obligation status changes**

- **Given** a regulatory obligation containing
  historical status changes.
- **When** an authorised staff member retrieves
  its status history.
- **Then** applicable previous statuses remain
  available.

**Scenario 2: Identify historical status change information**

- **Given** a retained regulatory obligation
  status change.
- **When** an authorised staff member retrieves
  its historical information.
- **Then** the applicable previous status,
  resulting status and change timestamp are
  identifiable.
- **And** the responsible user or system actor
  remains identifiable where applicable.

**Scenario 3: Retrieve historical supporting documentation**

- **Given** a historical regulatory obligation
  containing retained supporting documentation.
- **When** an authorised staff member retrieves
  its evidence.
- **Then** applicable historical supporting
  documentation remains accessible.

**Scenario 4: Preserve superseded compliance documentation**

- **Given** a completed regulatory obligation
  supported by documentation that has
  subsequently been superseded.
- **When** its historical evidence is retrieved.
- **Then** the retained original supporting
  documentation remains identifiable.
- **And** newer documentation does not incorrectly
  replace historical evidence associations.

**Scenario 5: Preserve historical completion information**

- **Given** a regulatory obligation containing
  recorded completion information.
- **When** subsequent related compliance activities
  are undertaken.
- **Then** the original completion information
  remains retained.

**Scenario 6: Trace historical corrections**

- **Given** historical compliance information
  requiring a permitted correction.
- **When** an authorised correction is completed.
- **Then** the corrected information is retained.
- **And** the applicable original information
  and correction remain traceable.

**Scenario 7: Prevent prohibited historical modification**

- **Given** a protected historical compliance
  record.
- **When** an unauthorised or prohibited
  modification is attempted.
- **Then** the operation is rejected.
- **And** historical information remains unchanged.

**Scenario 8: Enforce historical documentation retention**

- **Given** historical supporting documentation
  subject to applicable retention requirements.
- **When** premature permanent deletion is
  attempted.
- **Then** the operation is rejected.
- **And** required documentation remains retained.

**Scenario 9: Handle lawfully disposed historical documentation**

- **Given** historical supporting documentation
  that has been lawfully disposed of according
  to applicable retention requirements.
- **When** an authorised staff member retrieves
  its historical compliance record.
- **Then** disposed document content is not
  incorrectly represented as available.
- **And** permitted disposal information remains
  traceable where required.

**Scenario 10: Unauthorised historical evidence retrieval**

- **Given** a user without access to particular
  historical compliance evidence.
- **When** the user attempts to retrieve the
  evidence or associated status history.
- **Then** access is denied.
- **And** protected historical information is
  not disclosed.

## 4. Requirement Traceability

The following table establishes traceability between
compliance management functional requirements,
features and user stories.

| Requirement | Feature    | User Stories                                   | Priority    | Release  |
|-------------|------------|------------------------------------------------|-------------|----------|
| FR-CMP-001  | FT-CMP-001 | US-CMP-001, US-CMP-002, US-CMP-003             | Must Have   | Post-MVP |
| FR-CMP-002  | FT-CMP-002 | US-CMP-004, US-CMP-005, US-CMP-006, US-CMP-007 | Must Have   | Post-MVP |
| FR-CMP-003  | FT-CMP-003 | US-CMP-008, US-CMP-009                         | Should Have | Post-MVP |
| FR-CMP-004  | FT-CMP-004 | US-CMP-007, US-CMP-010, US-CMP-011             | Must Have   | Post-MVP |

Additional non-functional, data and technical
requirements shall be addressed through applicable
acceptance criteria, implementation tasks,
architectural decisions and verification activities.

## 5. Implementation Dependencies

Compliance management depends on foundational
agency, identity, property and tenancy management
capabilities.

Compliance documentation management additionally
requires secure supporting file storage.

Compliance reminder functionality depends on
applicable notification and scheduled processing
capabilities.

Core compliance management functionality shall
remain operational independently of optional
automated reminder functionality.

### 5.1 Proposed Implementation Sequence

| Sequence | Capability                                        | Backlog Reference | Release         |
|----------|---------------------------------------------------|-------------------|-----------------|
| 1        | Foundational identity and access management       | EP-IAM            | MVP             |
| 2        | Agency management and organisational isolation    | EP-AGY            | MVP             |
| 3        | Property and rental unit management               | EP-PRP            | MVP             |
| 4        | Tenancy management                                | EP-TEN            | MVP             |
| 5        | Supporting file storage capabilities              | DR-STO-002        | MVP or Post-MVP |
| 6        | Compliance document uploading                     | US-CMP-001        | Post-MVP        |
| 7        | Compliance document retrieval and management      | US-CMP-002        | Post-MVP        |
| 8        | Compliance document issue and expiry dates        | US-CMP-003        | Post-MVP        |
| 9        | Regulatory obligation establishment               | US-CMP-004        | Post-MVP        |
| 10       | Regulatory obligation retrieval and management    | US-CMP-005        | Post-MVP        |
| 11       | Supporting compliance evidence associations       | US-CMP-006        | Post-MVP        |
| 12       | Regulatory obligation completion                  | US-CMP-007        | Post-MVP        |
| 13       | Historical compliance record retrieval            | US-CMP-010        | Post-MVP        |
| 14       | Historical evidence and status retrieval          | US-CMP-011        | Post-MVP        |
| 15       | Enhanced compliance deadline management           | US-CMP-008        | Post-MVP        |
| 16       | Supporting notification and reminder capabilities | EP-COM            | Post-MVP        |
| 17       | Compliance deadline reminders                     | US-CMP-009        | Post-MVP        |

This sequence represents an initial implementation
proposal and may be refined during system design
and subsequent Post-MVP development planning.

Historical status recording and auditability
shall be established alongside regulatory
obligation management rather than deferred
until historical retrieval functionality
is implemented.

Basic obligation due dates and overdue status
evaluation shall be established within mandatory
regulatory obligation management functionality.

### 5.2 Cross-Epic Dependencies

| Epic   | Relationship                                                                                            |
|--------|---------------------------------------------------------------------------------------------------------|
| EP-AGY | Provides agency environments, staff memberships and organisational data isolation.                      |
| EP-IAM | Provides authentication, compliance permissions and resource-level access control.                      |
| EP-PRP | Provides managed properties and applicable property management associations.                            |
| EP-TEN | Provides tenancy records and applicable tenancy associations.                                           |
| EP-MNT | May provide supporting evidence of completed maintenance activities relevant to regulatory obligations. |
| EP-COM | Provides supporting notification and deadline reminder capabilities.                                    |
| EP-INS | May provide inspection records and supporting evidence relevant to regulatory obligations.              |
| EP-RPT | May consume compliance information for future operational reporting capabilities.                       |

Inspection and maintenance integrations shall
not become mandatory dependencies for establishing
regulatory obligations or uploading supporting
compliance documentation.

Where supporting evidence originates from another
operational domain, applicable resource-level
permissions and data integrity constraints
shall remain enforced.

### 5.3 Cross-Cutting Constraints

The following constraints shall be addressed
throughout compliance management functionality:

- Organisational data isolation.
- Resource-level authorisation.
- Valid property and tenancy associations.
- Compliance document integrity.
- Secure supporting file storage.
- Compliance document access control.
- Document issue and expiry date consistency.
- Regulatory obligation lifecycle consistency.
- Compliance deadline consistency.
- Accurate overdue obligation identification.
- Supporting evidence association integrity.
- Historical compliance record preservation.
- Historical status change preservation.
- Historical evidence preservation.
- Applicable data retention enforcement.
- Reminder recipient authorisation.
- Duplicate reminder prevention.
- Obsolete reminder prevention.
- Concurrent operation consistency.
- Transaction atomicity.
- Protection of confidential stakeholder information.
- Auditability of significant compliance operations.

Detailed obligation classifications, lifecycle
transitions, completion conditions, deadline
evaluation rules and reminder policies shall
be established within the Business Rules
specification.

### 5.4 Compliance Domain Considerations

Compliance management shall distinguish between:

- Regulatory obligation definitions.
- Recorded regulatory obligations.
- Compliance documents.
- Document issue dates.
- Document expiry dates.
- Obligation due dates.
- Supporting compliance evidence.
- Obligation lifecycle statuses.
- Obligation completion information.
- Compliance reminders.
- Historical obligation status changes.
- Historical compliance documentation.

These concepts represent distinct operational
responsibilities and shall not be treated as
interchangeable records.

A regulatory obligation definition represents
a description of a regulatory responsibility
that may apply under specified circumstances.

A recorded regulatory obligation represents
an individual responsibility being tracked
for a particular property or tenancy.

A compliance document represents documentation
relevant to a regulatory or compliance-related
activity.

Supporting compliance evidence represents
documentation or permitted operational records
associated with a particular regulatory obligation.

A compliance deadline represents a recorded
date by which an applicable responsibility
is expected to be completed.

A compliance reminder represents an operational
notification concerning an upcoming regulatory
responsibility.

The detailed domain representation of these
concepts shall be established during domain
modelling and database design.

### 5.5 Regulatory Obligation Lifecycle Considerations

Regulatory obligation management shall maintain
a consistent representation of outstanding,
completed and cancelled obligation records.

Overdue status shall be evaluated using the
effective obligation state, applicable due
date and relevant date evaluation rules.

The following lifecycle considerations shall
be addressed during business rule definition:

- Initial regulatory obligation states.
- Regulatory obligation creation eligibility.
- Permitted obligation information modifications.
- Obligation completion conditions.
- Supporting evidence requirements.
- Obligation cancellation conditions.
- Obligation correction procedures.
- Completed obligation modification restrictions.
- Overdue obligation evaluation.
- Historical status preservation.
- Recurring regulatory responsibilities.
- Obligation renewal and replacement relationships.

Completion of a recorded regulatory obligation
shall represent a recorded operational outcome.

It shall not independently establish that all
applicable legal requirements have been satisfied.

Cancellation of a regulatory obligation record
shall not independently establish that the
underlying legal responsibility no longer applies.

Specific lifecycle states and transition rules
shall be established within the Business Rules
specification.

### 5.6 Regulatory Obligation Status and Deadline Considerations

Regulatory obligation lifecycle information
shall be distinguished from deadline evaluation
information.

For example, an outstanding regulatory obligation
may be overdue when its applicable deadline
has passed.

A completed regulatory obligation may have
been completed after its original deadline.

The completed obligation shall remain
identifiable as completed while its historical
due date and completion date remain available.

The following concepts shall remain distinguishable:

- Current obligation lifecycle state.
- Current deadline status.
- Original obligation due date.
- Effective obligation due date.
- Actual obligation completion date.
- Historical deadline changes.
- Completion timeliness.

The detailed representation of lifecycle
states and deadline-derived classifications
shall be established during business rule
definition and domain modelling.

### 5.7 Compliance Documentation and Evidence Considerations

Compliance documentation shall remain associated
with its applicable operational context.

Supporting compliance evidence shall remain
traceable to the regulatory obligations it
supports.

The following considerations shall be addressed
during domain modelling:

- Property-level compliance documentation.
- Tenancy-level compliance documentation.
- Document classifications.
- Document issue and expiry dates.
- Document replacement relationships.
- Multiple evidence associations.
- Evidence eligibility.
- Historical evidence preservation.
- Document versioning requirements.
- Document retention requirements.
- Secure document disposal.

Document expiry and regulatory obligation
completion shall be treated as distinct
concepts.

An expired document does not automatically
establish that every associated regulatory
obligation is currently outstanding.

Similarly, an unexpired document does not
automatically establish that every associated
regulatory obligation has been satisfied.

The relationship between document validity,
supporting evidence and obligation completion
shall be established through applicable
business rules.

### 5.8 Recurring Regulatory Obligation Considerations

Certain regulatory responsibilities may arise
repeatedly throughout the operational lifecycle
of a property or tenancy.

The compliance management domain shall
distinguish historical completed obligations
from subsequent obligations representing
new compliance periods.

A subsequent regulatory obligation shall not
overwrite the historical completion information
or supporting evidence of a previous obligation.

Potential recurring responsibilities may
include:

- Periodic property safety assessments.
- Periodic inspection requirements.
- Renewal of applicable documentation.
- Scheduled maintenance-related assessments.
- Periodic regulatory reviews.

The applicable regulatory frequency and
eligibility conditions shall be established
through subsequent regulatory analysis.

Automated recurring obligation generation
is not included within the currently
defined mandatory compliance management
functionality.

### 5.9 Compliance Deadline and Reminder Considerations

Compliance reminders shall represent operational
notifications associated with recorded
regulatory deadlines.

The following considerations shall be addressed
during business rule definition:

- Reminder eligibility.
- Reminder generation conditions.
- Reminder lead times.
- Reminder recipient eligibility.
- Reminder delivery channels.
- Reminder processing frequency.
- Deadline update handling.
- Completed obligation reminder suppression.
- Cancelled obligation reminder suppression.
- Duplicate reminder prevention.
- Reminder delivery failure handling.
- Historical reminder traceability.
- Organisational time zone handling.

Compliance reminder functionality shall reuse
applicable notification capabilities established
within the Communication and Notifications epic.

The compliance management domain shall not
duplicate general notification delivery or
notification retrieval functionality.

Failure to generate or deliver a reminder
shall not alter the underlying regulatory
obligation or its applicable deadline.

### 5.10 Inspection and Maintenance Integration

Inspection records and maintenance activities
may provide relevant supporting evidence
for regulatory obligations.

The following operational records may be
considered as potential compliance evidence:

- Completed inspection records.
- Inspection condition documentation.
- Inspection findings.
- Completed maintenance requests.
- Completed work orders.
- Contractor-provided supporting documentation.
- Recorded maintenance completion outcomes.

The detailed eligibility and association rules
shall be established during business rule
definition and domain modelling.

Completion of an inspection or maintenance
activity shall not automatically establish
completion of a regulatory obligation unless
an explicitly defined and verified business
rule permits that outcome.

The compliance management domain shall not
duplicate inspection or maintenance lifecycle
management functionality.

### 5.11 Historical Compliance and Retention Considerations

Historical compliance records shall remain
traceable throughout applicable property
and tenancy lifecycle changes.

The following considerations shall be addressed
during business rule definition:

- Historical obligation status preservation.
- Historical completion date preservation.
- Historical deadline preservation.
- Supporting evidence preservation.
- Compliance document replacement.
- Historical correction procedures.
- Property archival.
- Tenancy termination.
- Applicable retention periods.
- Protected record deletion restrictions.
- Secure disposal of eligible documentation.
- Applicable legal holds and retention obligations.

Historical compliance information shall not
be retained indefinitely without consideration
of applicable privacy and data retention
requirements.

Specific retention periods shall be established
through subsequent regulatory and privacy
analysis.

### 5.12 Regulatory and Jurisdictional Considerations

Regulatory obligations may differ according
to the jurisdiction, property characteristics,
tenancy circumstances and applicable regulatory
framework.

The following considerations shall be evaluated
before the compliance management release:

- Applicable residential tenancy legislation.
- Property safety requirements.
- Applicable inspection requirements.
- Required supporting documentation.
- Regulatory responsibility allocation.
- Applicable compliance deadlines.
- Regulatory renewal frequencies.
- Regulatory record retention obligations.
- Privacy and confidentiality requirements.
- Changes to applicable regulatory requirements.

EstateCore shall support the recording and
management of identified regulatory obligations.

The system shall not be represented as a
substitute for qualified legal advice or
independent regulatory assessment.

Specific jurisdictional rules shall be
established through subsequent regulatory
analysis and approved business rule definition.

## 6. Release Summary

### 6.1 MVP Coverage

No standalone MVP features or user stories
are defined within this epic.

Compliance management is excluded from the
initial EstateCore MVP.

Foundational agency, identity, property,
tenancy and maintenance capabilities established
during the MVP shall support subsequent
compliance management development.

### 6.2 Post-MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Epics        |         1 |           0 |     1 |
| Features     |         3 |           1 |     4 |
| User Stories |         9 |           2 |    11 |

Post-MVP compliance management establishes
structured compliance documentation management,
regulatory obligation tracking, supporting
evidence management and historical compliance
record retrieval.

Enhanced compliance deadline management and
automated reminders are classified as Should
Have functionality.

Basic obligation due dates and overdue status
identification remain part of mandatory
regulatory obligation management.

### 6.3 Future Considerations

Potential future compliance management
enhancements may include:

- Configurable regulatory obligation templates.
- Jurisdiction-specific obligation catalogues.
- Automated recurring obligation generation.
- Configurable compliance checklists.
- Advanced compliance dashboards.
- Compliance evidence approval workflows.
- Automated document expiry reminders.
- Document classification assistance.
- Compliance report generation.
- Compliance risk assessments.
- Regulatory requirement version management.
- External regulatory information integrations.
- External certification service integrations.
- Electronic compliance acknowledgement.
- Advanced compliance analytics.

These enhancements represent potential future
capabilities and are not approved backlog
commitments.

Additional requirements and user stories shall
be established through subsequent scope
refinement before these capabilities are
implemented.

### 6.4 Post-MVP Epic Completion Criteria

The intended compliance management release
shall be considered complete when:

- All applicable Must Have user stories have
  been implemented.
- All applicable acceptance criteria have been
  satisfied.
- All mandatory compliance management
  requirements have been verified.
- Authorised agency staff can upload supported
  compliance documentation.
- Compliance documents maintain valid property
  or tenancy associations.
- Authorised agency staff can retrieve and
  manage compliance documentation.
- Applicable document issue and expiry dates
  can be recorded.
- Invalid document date relationships are
  prevented.
- Regulatory obligations can be established
  and retrieved.
- Regulatory obligations maintain valid property
  or tenancy associations.
- Outstanding and completed regulatory
  obligations can be distinguished.
- Overdue regulatory obligations can be
  identified.
- Supporting compliance evidence can be
  associated with regulatory obligations.
- Invalid evidence associations are prevented.
- Regulatory obligation completion dates and
  outcomes can be recorded.
- Invalid obligation lifecycle transitions
  are prevented.
- Historical compliance records remain accessible.
- Previous obligation statuses remain retained.
- Historical completion information remains
  retained.
- Historical supporting documentation remains
  accessible according to applicable retention
  requirements.
- Protected compliance records cannot be
  prematurely deleted.
- Unauthorised compliance information access
  and modification are prevented.
- Cross-agency compliance relationships are
  prevented.
- Applicable privacy and regulatory requirements
  have been evaluated.
- Applicable security and data integrity
  requirements have been satisfied.
- Relevant documentation and verification
  artefacts have been updated.
- No unresolved defects prevent release
  acceptance.
- Any deferred Should Have functionality
  has been documented.

Where enhanced compliance deadline management
and reminder functionality are included in
the release:

- Compliance deadlines can be established
  and updated.
- Upcoming compliance deadlines can be
  retrieved.
- Appropriate reminders can be generated.
- Reminders are delivered to relevant
  authorised recipients.
- Reminder activities reflect effective
  compliance deadlines.
- Completed and cancelled obligations do
  not generate further upcoming-deadline
  reminders.
- Unintended duplicate reminders are prevented.
- Reminder delivery failures are handled
  appropriately.
