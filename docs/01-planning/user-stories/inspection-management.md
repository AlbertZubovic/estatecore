# EP-INS - Inspection Management

[User Stories](README.md) | [User Roles and Personas](personas.md) | [Functional Requirements](../requirements/functional/inspection-management.md)

## 1. Epic Overview

### 1.1 Description

The Inspection Management epic establishes the
capabilities required for real estate agencies to
schedule, conduct, document and manage inspections
associated with residential properties and rental
units.

This epic encompasses inspection scheduling,
inspection record management, property condition
documentation, inspection findings management and
follow-up action tracking.

The associated capabilities support structured
property condition assessments, historical inspection
records and the identification of maintenance
activities arising from inspection findings.

### 1.2 Business Objectives

- Centralise property inspection information.
- Enable structured inspection scheduling.
- Establish accountability for scheduled inspections.
- Maintain accurate inspection records.
- Document observed property and rental unit conditions.
- Associate supporting evidence with inspection records.
- Identify and categorise inspection findings.
- Support maintenance activities arising from inspections.
- Track outstanding inspection follow-up actions.
- Preserve historical inspection information.
- Improve visibility into property condition changes.
- Prevent unauthorised inspection access and modification.

### 1.3 Associated Personas

| Persona Identifier | Persona              | Relationship                                                                                          |
|--------------------|----------------------|-------------------------------------------------------------------------------------------------------|
| PER-AGY            | Agency Administrator | Oversees agency inspection activities and operational responsibilities.                               |
| PER-MGR            | Property Manager     | Schedules inspections, documents property conditions, records findings and manages follow-up actions. |
| PER-OWN            | Property Owner       | Benefits from improved property condition visibility and maintenance coordination.                    |
| PER-TEN            | Tenant               | Benefits from structured inspection coordination and the identification of property condition issues. |
| PER-CON            | Contractor           | Undertakes maintenance work arising from inspection findings where assigned.                          |

Property owners, tenants and contractors are indirect
beneficiaries of inspection management functionality.

Their association with this epic does not automatically
grant access to inspection records or supporting
documentation.

### 1.4 Business Value

This epic enables real estate agencies to maintain
structured and traceable records of property
inspections.

The associated capabilities improve visibility into
property conditions, support the identification of
maintenance issues and reduce the likelihood of
inspection findings remaining unresolved.

Historical inspection records provide additional
operational context for property management,
maintenance planning and compliance activities.

### 1.5 Scope

The scope of this epic includes:

- Property inspection scheduling.
- Rental unit inspection scheduling.
- Inspection type identification.
- Responsible staff assignment.
- Inspection rescheduling and cancellation.
- Inspection record creation and management.
- Inspection completion recording.
- Property condition documentation.
- Supporting photograph and document associations.
- Inspection finding creation and management.
- Inspection finding categorisation and prioritisation.
- Maintenance request associations.
- Inspection follow-up action management.
- Action responsibility and due date tracking.
- Action completion recording.
- Historical inspection retrieval.

Automated inspection scheduling, advanced inspection
templates, electronic signatures, automated condition
assessment and external inspection service integrations
are outside the currently defined scope.

### 1.6 Requirement References

- FR-INS-001 - Inspection Scheduling.
- FR-INS-002 - Inspection Record Management.
- FR-INS-003 - Inspection Condition Documentation.
- FR-INS-004 - Inspection Findings Management.
- FR-INS-005 - Inspection Action Tracking.

### 1.7 Dependencies

- EP-AGY - Agency and Organisation Management.
- EP-IAM - User and Access Management.
- EP-PRP - Property and Portfolio Management.
- EP-MNT - Maintenance and Contractor Management.

Inspection management depends on established agency
environments, authorised agency staff and managed
properties and rental units.

Inspection findings requiring maintenance additionally
depend on maintenance request management capabilities.

Tenancy information may provide relevant operational
context for inspections involving occupied rental units.

### 1.8 Release Coverage

- **Priority:** Must Have
- **Release:** Post-MVP

Inspection scheduling, inspection record management,
condition documentation and inspection findings
management constitute mandatory functionality within
the intended inspection management release.

Inspection action tracking is classified as Should
Have Post-MVP functionality.

No inspection management functionality is required
for the initial EstateCore MVP.

## 2. Feature Catalogue

| Feature Identifier | Feature                                        | Priority  | Release  |
|--------------------|------------------------------------------------|-----------|----------|
| FT-INS-001         | Inspection Scheduling                          | Must Have | Post-MVP |
| FT-INS-002         | Inspection Records and Condition Documentation | Must Have | Post-MVP |
| FT-INS-003         | Inspection Findings and Action Tracking        | Must Have | Post-MVP |

## 3. Features and User Stories

### 3.1 FT-INS-001 - Inspection Scheduling

#### Feature Description

Enables authorised agency staff to schedule property
and rental unit inspections, assign responsible staff
members and manage existing inspection schedules.

This feature additionally supports inspection
rescheduling and cancellation.

#### Feature Attributes

- **Parent Epic:** EP-INS
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-001
  - FR-IAM-009
  - FR-AGY-009
  - DR-STO-004
  - DR-ISO-002
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP

#### Business Value

Provides agencies with a centralised mechanism for
organising inspection activities and establishing
responsibility for scheduled inspections.

#### Associated User Stories

| Identifier | User Story                         | Priority  | Release  |
|------------|------------------------------------|-----------|----------|
| US-INS-001 | Schedule a Property Inspection     | Must Have | Post-MVP |
| US-INS-002 | View Scheduled Inspections         | Must Have | Post-MVP |
| US-INS-003 | Reschedule or Cancel an Inspection | Must Have | Post-MVP |

#### US-INS-001 - Schedule a Property Inspection

**User Story**

As a property manager,
I want to schedule inspections for managed properties
and rental units,
so that property condition assessments can be
organised and undertaken at appropriate times.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-001
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-OWN, PER-TEN
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-001
  - FR-IAM-009
  - FR-AGY-009
  - DR-STO-004
  - DR-VAL-001
  - DR-ISO-002
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP

**Acceptance Criteria**

**Scenario 1: Schedule a property inspection**

- **Given** an authorised agency staff member and
  an eligible managed property.
- **When** valid property inspection scheduling
  information is submitted.
- **Then** the inspection is successfully scheduled.
- **And** the inspection is associated with the
  relevant property.

**Scenario 2: Schedule a rental unit inspection**

- **Given** an authorised agency staff member and
  an eligible rental unit.
- **When** valid rental unit inspection scheduling
  information is submitted.
- **Then** the inspection is successfully scheduled.
- **And** the inspection is associated with the
  relevant rental unit.

**Scenario 3: Required inspection scheduling information**

- **Given** an authorised agency staff member
  scheduling an inspection.
- **When** valid scheduling information is submitted.
- **Then** the scheduled inspection identifies its
  inspection type, scheduled date and responsible
  staff member.

**Scenario 4: Assign a responsible staff member**

- **Given** an eligible agency staff member.
- **When** the staff member is assigned responsibility
  for a scheduled inspection.
- **Then** the responsibility association is
  successfully established.

**Scenario 5: Invalid responsible staff assignment**

- **Given** a staff member who is not eligible to
  undertake an inspection within the relevant agency.
- **When** an inspection assignment is attempted.
- **Then** the assignment is rejected.
- **And** no invalid responsibility association
  is established.

**Scenario 6: Invalid property and rental unit association**

- **Given** a rental unit belonging to a particular
  property.
- **When** an inspection is scheduled using an
  incompatible property and rental unit association.
- **Then** the operation is rejected.
- **And** no inconsistent inspection record is created.

**Scenario 7: Invalid inspection scheduling information**

- **Given** an authorised agency staff member.
- **When** incomplete or invalid inspection scheduling
  information is submitted.
- **Then** the operation is rejected.
- **And** appropriate validation feedback is provided.

**Scenario 8: Unauthorised inspection scheduling**

- **Given** a user without applicable inspection
  scheduling permissions.
- **When** the user attempts to schedule an inspection.
- **Then** the operation is rejected.
- **And** no unauthorised inspection is established.

**Scenario 9: Cross-agency inspection scheduling**

- **Given** a user operating within an authorised
  agency environment.
- **When** the user attempts to schedule an inspection
  for an unauthorised property belonging to another
  agency.
- **Then** the operation is rejected.
- **And** organisational data isolation is preserved.

#### US-INS-002 - View Scheduled Inspections

**User Story**

As a property manager,
I want to retrieve scheduled inspections associated
with my authorised property portfolio,
so that upcoming inspection responsibilities can
be identified and managed.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-001
  - FR-INS-002
  - FR-IAM-009
  - FR-AGY-009
  - NFR-PER-004
- **Dependencies:**
  - US-INS-001

**Acceptance Criteria**

**Scenario 1: Retrieve scheduled inspections**

- **Given** an agency containing scheduled inspections.
- **When** an authorised staff member retrieves
  scheduled inspections.
- **Then** inspections within the user's authorised
  scope are returned.

**Scenario 2: Retrieve inspection scheduling details**

- **Given** an existing scheduled inspection.
- **When** an authorised staff member retrieves
  its scheduling information.
- **Then** the inspection type, scheduled date,
  responsible staff member and applicable property
  or rental unit association are available.

**Scenario 3: Filter inspections by property**

- **Given** scheduled inspections associated with
  multiple properties.
- **When** an authorised staff member applies a
  supported property filter.
- **Then** only authorised inspections matching
  the selected property are returned.

**Scenario 4: Filter inspections by date**

- **Given** inspections scheduled for different dates.
- **When** an authorised staff member applies a
  supported date range filter.
- **Then** only authorised inspections matching
  the selected date range are returned.

**Scenario 5: Filter inspections by responsible staff member**

- **Given** inspections assigned to different
  agency staff members.
- **When** an authorised user applies a supported
  responsibility filter.
- **Then** only authorised inspections matching
  the selected staff member are returned.

**Scenario 6: Empty inspection collection**

- **Given** an authorised user without matching
  scheduled inspections.
- **When** scheduled inspections are retrieved.
- **Then** an empty result is returned.

**Scenario 7: Paginated inspection retrieval**

- **Given** an inspection collection exceeding
  the supported page size.
- **When** an authorised user retrieves the collection.
- **Then** the results are returned according to
  applicable pagination requirements.

**Scenario 8: Unauthorised inspection retrieval**

- **Given** a user without access to a particular
  scheduled inspection.
- **When** the user attempts to retrieve the
  inspection.
- **Then** access is denied.
- **And** protected inspection information is not
  disclosed.

#### US-INS-003 - Reschedule or Cancel an Inspection

**User Story**

As a property manager,
I want to reschedule or cancel existing inspections,
so that inspection arrangements can accommodate
changing operational circumstances.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-001
  - FR-IAM-009
  - DR-VAL-004
  - DR-AUD-002
  - NFR-REL-002
- **Dependencies:**
  - US-INS-001
  - US-INS-002

**Acceptance Criteria**

**Scenario 1: Reschedule an inspection**

- **Given** an existing inspection eligible for
  rescheduling.
- **When** an authorised staff member submits valid
  scheduling changes.
- **Then** the updated inspection schedule is
  successfully persisted.

**Scenario 2: Reassign inspection responsibility**

- **Given** an inspection eligible for responsibility
  reassignment.
- **When** an authorised staff member assigns an
  eligible replacement staff member.
- **Then** the effective responsibility association
  is updated.

**Scenario 3: Cancel a scheduled inspection**

- **Given** an inspection eligible for cancellation.
- **When** an authorised staff member completes a
  valid cancellation.
- **Then** the inspection is recorded as cancelled.
- **And** the cancellation outcome is retained.

**Scenario 4: Preserve inspection scheduling history**

- **Given** an existing inspection.
- **When** an authorised rescheduling or cancellation
  operation is completed.
- **Then** applicable historical scheduling changes
  remain traceable.

**Scenario 5: Invalid inspection schedule modification**

- **Given** an existing scheduled inspection.
- **When** invalid scheduling changes are submitted.
- **Then** the operation is rejected.
- **And** the existing schedule remains unchanged.

**Scenario 6: Invalid inspection lifecycle transition**

- **Given** an inspection in a lifecycle state that
  prohibits rescheduling or cancellation.
- **When** the prohibited operation is attempted.
- **Then** the operation is rejected.
- **And** the existing inspection state remains
  unchanged.

**Scenario 7: Concurrent inspection modifications**

- **Given** an existing scheduled inspection.
- **When** incompatible rescheduling and cancellation
  operations are attempted concurrently.
- **Then** the resulting inspection state remains
  consistent.
- **And** incompatible changes cannot both become
  effective.

**Scenario 8: Unauthorised inspection modification**

- **Given** a user without the required inspection
  management permissions.
- **When** the user attempts to reschedule, reassign
  or cancel an inspection.
- **Then** the operation is rejected.
- **And** existing inspection information remains
  unchanged.

### 3.2 FT-INS-002 - Inspection Records and Condition Documentation

#### Feature Description

Enables authorised agency staff to establish and
manage inspection records, document observed property
conditions and associate supporting photographs and
documents with inspections.

This feature additionally supports inspection
completion recording and historical inspection
retrieval.

#### Feature Attributes

- **Parent Epic:** EP-INS
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-002
  - FR-INS-003
  - FR-IAM-009
  - DR-STO-002
  - DR-RET-002
  - DR-AUD-002
- **Dependencies:**
  - EP-PRP
  - FT-INS-001
  - Supporting file storage capabilities

#### Business Value

Establishes structured and historically traceable
inspection records that support property condition
assessment, maintenance decisions and operational
accountability.

#### Associated User Stories

| Identifier | User Story                            | Priority  | Release  |
|------------|---------------------------------------|-----------|----------|
| US-INS-004 | Create and Manage Inspection Records  | Must Have | Post-MVP |
| US-INS-005 | Document Property Conditions          | Must Have | Post-MVP |
| US-INS-006 | Attach Supporting Inspection Evidence | Must Have | Post-MVP |
| US-INS-007 | Record Inspection Completion          | Must Have | Post-MVP |
| US-INS-008 | View Inspection History               | Must Have | Post-MVP |

#### US-INS-004 - Create and Manage Inspection Records

**User Story**

As a property manager,
I want to create and manage inspection records
associated with managed properties and rental units,
so that inspection activities are accurately
documented.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-002
  - FR-IAM-009
  - DR-INT-002
  - DR-ISO-002
  - DR-AUD-001
  - DR-AUD-002
- **Dependencies:**
  - EP-PRP
  - FT-INS-001

**Acceptance Criteria**

**Scenario 1: Establish an inspection record**

- **Given** an authorised agency staff member and
  an eligible inspection context.
- **When** valid inspection record information is
  submitted.
- **Then** the inspection record is successfully
  established.

**Scenario 2: Inspection property association**

- **Given** an inspection concerning a managed
  property.
- **When** its inspection record is established.
- **Then** the record is associated with the
  relevant property.

**Scenario 3: Inspection rental unit association**

- **Given** an inspection concerning a rental unit.
- **When** its inspection record is established.
- **Then** the record is associated with the
  relevant rental unit.

**Scenario 4: Scheduled inspection association**

- **Given** an inspection record arising from an
  existing scheduled inspection.
- **When** the inspection record is established.
- **Then** its relationship to the scheduled
  inspection remains identifiable.

**Scenario 5: Retrieve inspection information**

- **Given** an existing inspection record.
- **When** an authorised staff member retrieves
  its information.
- **Then** the permitted inspection information
  is available.

**Scenario 6: Update inspection information**

- **Given** an inspection record eligible for
  modification.
- **When** an authorised staff member submits valid
  changes to permitted inspection information.
- **Then** the changes are successfully persisted.

**Scenario 7: Invalid inspection record information**

- **Given** an authorised agency staff member.
- **When** invalid or incomplete inspection record
  information is submitted.
- **Then** the operation is rejected.
- **And** no invalid inspection record is established.

**Scenario 8: Protected inspection information**

- **Given** an inspection record containing
  lifecycle-restricted attributes.
- **When** a prohibited modification is attempted.
- **Then** the operation is rejected.
- **And** existing inspection information remains
  unchanged.

**Scenario 9: Unauthorised inspection record management**

- **Given** a user without the required inspection
  management permissions.
- **When** the user attempts to create or modify
  an inspection record.
- **Then** the operation is rejected.

#### US-INS-005 - Document Property Conditions

**User Story**

As a property manager,
I want to document property and rental unit
conditions observed during inspections,
so that accurate condition information can be
retained and reviewed.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-002
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-OWN, PER-TEN
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-003
  - FR-PRP-009
  - FR-IAM-009
  - DR-VAL-001
  - DR-RET-002
  - DR-AUD-002
- **Dependencies:**
  - US-INS-004

**Acceptance Criteria**

**Scenario 1: Record a condition observation**

- **Given** an existing inspection eligible for
  condition documentation.
- **When** an authorised staff member submits a
  valid condition observation.
- **Then** the observation is successfully recorded.
- **And** the observation is associated with the
  relevant inspection.

**Scenario 2: Document multiple condition observations**

- **Given** an inspection involving multiple
  observed property conditions.
- **When** an authorised staff member records
  valid individual observations.
- **Then** the observations are successfully retained.
- **And** each observation remains associated with
  the originating inspection.

**Scenario 3: Identify the observed property area**

- **Given** an inspection involving a particular
  property area or rental unit component.
- **When** a valid condition observation is recorded.
- **Then** the relevant observed area or component
  can be identified.

**Scenario 4: Retrieve condition observations**

- **Given** an inspection containing recorded
  condition observations.
- **When** an authorised staff member retrieves
  its condition documentation.
- **Then** the applicable observations are available.

**Scenario 5: Update condition documentation**

- **Given** an existing condition observation
  eligible for modification.
- **When** an authorised staff member submits valid
  changes.
- **Then** the changes are successfully persisted.
- **And** applicable historical changes remain
  traceable.

**Scenario 6: Preserve historical condition observations**

- **Given** a property containing observations
  from previous inspections.
- **When** a subsequent inspection documents
  updated property conditions.
- **Then** previous inspection observations remain
  retained.
- **And** the new observations do not overwrite
  historical inspection evidence.

**Scenario 7: Invalid condition documentation**

- **Given** an existing inspection.
- **When** incomplete or invalid condition
  information is submitted.
- **Then** the operation is rejected.
- **And** no invalid observation is established.

**Scenario 8: Unauthorised condition documentation**

- **Given** a user without the required inspection
  condition management permissions.
- **When** the user attempts to record or modify
  a condition observation.
- **Then** the operation is rejected.

#### US-INS-006 - Attach Supporting Inspection Evidence

**User Story**

As a property manager,
I want to associate photographs and supporting
documents with inspection records,
so that observed property conditions can be
supported by relevant evidence.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-003
  - FR-IAM-009
  - DR-STO-002
  - DR-INT-002
  - DR-ISO-002
  - NFR-SEC-006
- **Dependencies:**
  - US-INS-004
  - US-INS-005
  - Supporting file storage capabilities

**Acceptance Criteria**

**Scenario 1: Attach an inspection photograph**

- **Given** an existing inspection and an authorised
  agency staff member.
- **When** a valid supported photograph is uploaded.
- **Then** the photograph is successfully stored.
- **And** it is associated with the relevant
  inspection record.

**Scenario 2: Attach a supporting inspection document**

- **Given** an existing inspection.
- **When** an authorised staff member uploads a
  valid supported document.
- **Then** the document is successfully stored.
- **And** its inspection association is retained.

**Scenario 3: Associate evidence with a condition observation**

- **Given** an inspection containing a recorded
  condition observation.
- **When** an authorised staff member associates
  valid supporting evidence with that observation.
- **Then** the relationship between the evidence
  and condition observation is retained.

**Scenario 4: Retrieve supporting inspection evidence**

- **Given** an inspection containing stored
  photographs or documents.
- **When** an authorised staff member retrieves
  its supporting evidence.
- **Then** the permitted evidence is accessible.

**Scenario 5: Unsupported evidence upload**

- **Given** an authorised staff member uploading
  inspection evidence.
- **When** an unsupported or invalid file is submitted.
- **Then** the upload is rejected.
- **And** no invalid evidence association is created.

**Scenario 6: Inspection evidence upload failure**

- **Given** an attempted inspection evidence upload.
- **When** the storage operation fails before
  successful completion.
- **Then** the operation is not incorrectly
  represented as successful.
- **And** no inconsistent evidence reference
  remains accessible.

**Scenario 7: Historical evidence preservation**

- **Given** a completed inspection containing
  retained supporting evidence.
- **When** a subsequent inspection is conducted.
- **Then** the previous inspection evidence remains
  associated with its originating inspection.

**Scenario 8: Unauthorised inspection evidence access**

- **Given** a user without access to particular
  inspection evidence.
- **When** the user attempts to retrieve or modify
  that evidence.
- **Then** the operation is rejected.
- **And** protected inspection evidence is not
  disclosed or modified.

**Scenario 9: Cross-agency evidence association**

- **Given** inspection evidence belonging to one
  agency environment.
- **When** an unauthorised association with an
  inspection belonging to another agency is attempted.
- **Then** the operation is rejected.
- **And** organisational data isolation is preserved.

#### US-INS-007 - Record Inspection Completion

**User Story**

As a property manager,
I want to record the completion and outcome of
an inspection,
so that completed inspection activities can be
formally documented and distinguished from
outstanding inspections.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-002
  - DR-VAL-004
  - DR-RET-002
  - DR-AUD-002
  - NFR-REL-001
  - NFR-REL-002
  - NFR-REL-003
- **Dependencies:**
  - US-INS-004
  - US-INS-005

**Acceptance Criteria**

**Scenario 1: Complete an inspection**

- **Given** an inspection satisfying the applicable
  completion conditions.
- **When** an authorised staff member records its
  completion.
- **Then** the inspection is recorded as completed.

**Scenario 2: Record inspection completion information**

- **Given** an inspection eligible for completion.
- **When** an authorised staff member completes
  the inspection.
- **Then** its completion date and outcome are
  retained.
- **And** the responsible completing user remains
  identifiable.

**Scenario 3: Distinguish completed inspections**

- **Given** an agency containing completed and
  outstanding inspections.
- **When** an authorised user retrieves inspection
  information.
- **Then** completed and outstanding inspections
  can be distinguished.

**Scenario 4: Incomplete inspection information**

- **Given** an inspection that does not satisfy
  its applicable completion conditions.
- **When** completion is attempted.
- **Then** the operation is rejected.
- **And** the inspection is not incorrectly recorded
  as completed.

**Scenario 5: Invalid inspection completion transition**

- **Given** an inspection in a lifecycle state
  that prohibits completion.
- **When** completion is attempted.
- **Then** the operation is rejected.
- **And** the existing inspection state remains
  unchanged.

**Scenario 6: Repeated inspection completion**

- **Given** an inspection that has already been
  successfully completed.
- **When** the same logical completion operation
  is retried.
- **Then** no unintended duplicate completion
  event is established.

**Scenario 7: Inspection completion transaction failure**

- **Given** an inspection completion operation
  affecting multiple related records.
- **When** a failure occurs before the transaction
  completes.
- **Then** incomplete completion changes are not
  persisted.
- **And** the inspection remains in a consistent
  operational state.

**Scenario 8: Unauthorised inspection completion**

- **Given** a user without the required inspection
  completion permissions.
- **When** the user attempts to complete an
  inspection.
- **Then** the operation is rejected.
- **And** existing inspection information remains
  unchanged.

#### US-INS-008 - View Inspection History

**User Story**

As a property manager,
I want to retrieve historical inspections and
their associated condition documentation,
so that previous property conditions and inspection
outcomes can be reviewed.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-002
  - FR-INS-003
  - FR-IAM-009
  - FR-AGY-009
  - DR-RET-002
  - NFR-PER-004
- **Dependencies:**
  - US-INS-004
  - US-INS-005
  - US-INS-006
  - US-INS-007

**Acceptance Criteria**

**Scenario 1: Retrieve property inspection history**

- **Given** a property containing historical
  inspection records.
- **When** an authorised staff member retrieves
  its inspection history.
- **Then** applicable historical inspections
  are returned.

**Scenario 2: Retrieve rental unit inspection history**

- **Given** a rental unit containing historical
  inspection records.
- **When** an authorised staff member retrieves
  its inspection history.
- **Then** applicable historical inspections
  associated with the rental unit are returned.

**Scenario 3: Retrieve historical inspection outcomes**

- **Given** a completed historical inspection.
- **When** an authorised staff member retrieves
  its information.
- **Then** its completion date and recorded
  outcome remain available.

**Scenario 4: Retrieve historical condition observations**

- **Given** a historical inspection containing
  condition documentation.
- **When** an authorised staff member retrieves
  its condition observations.
- **Then** retained historical observations
  remain accessible.

**Scenario 5: Retrieve historical inspection evidence**

- **Given** a historical inspection containing
  supporting photographs or documents.
- **When** an authorised staff member retrieves
  its supporting evidence.
- **Then** retained evidence remains accessible
  according to applicable retention rules.

**Scenario 6: Inspection history following property archival**

- **Given** an archived property containing
  historical inspection records.
- **When** an authorised staff member retrieves
  its inspection history.
- **Then** retained inspection records remain
  accessible according to applicable archival rules.

**Scenario 7: Inspection history following tenancy termination**

- **Given** a rental unit containing historical
  inspections associated with a concluded tenancy.
- **When** an authorised staff member retrieves
  its inspection history.
- **Then** retained inspection information remains
  accessible.
- **And** tenancy termination does not automatically
  remove historical inspection records.

**Scenario 8: Empty inspection history**

- **Given** a property or rental unit without
  historical inspection records.
- **When** an authorised staff member retrieves
  its inspection history.
- **Then** an empty result is returned.

**Scenario 9: Paginated inspection history**

- **Given** an inspection history collection
  exceeding the supported page size.
- **When** an authorised staff member retrieves
  the collection.
- **Then** results are returned according to
  applicable pagination requirements.

**Scenario 10: Unauthorised inspection history retrieval**

- **Given** a user without access to particular
  historical inspection records.
- **When** the user attempts to retrieve those
  records.
- **Then** access is denied.
- **And** protected inspection information is
  not disclosed.

### 3.3 FT-INS-003 - Inspection Findings and Action Tracking

#### Feature Description

Enables authorised agency staff to record, categorise
and prioritise findings identified during property
inspections.

Inspection findings requiring maintenance may be
associated with maintenance requests.

This feature additionally supports the establishment
and tracking of follow-up actions arising from
inspection findings.

#### Feature Attributes

- **Parent Epic:** EP-INS
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-004
  - FR-INS-005
  - FR-MNT-001
  - FR-IAM-009
  - DR-INT-004
  - DR-ISO-002
  - DR-AUD-002
- **Dependencies:**
  - FT-INS-002
  - EP-MNT

#### Business Value

Transforms inspection observations into actionable
operational information.

The associated capabilities support maintenance
coordination, accountability for follow-up activities
and visibility into unresolved inspection findings.

#### Associated User Stories

| Identifier | User Story                                              | Priority    | Release  |
|------------|---------------------------------------------------------|-------------|----------|
| US-INS-009 | Record and Manage Inspection Findings                   | Must Have   | Post-MVP |
| US-INS-010 | Associate Inspection Findings with Maintenance Requests | Must Have   | Post-MVP |
| US-INS-011 | Establish Inspection Follow-Up Actions                  | Should Have | Post-MVP |
| US-INS-012 | Track and Complete Inspection Actions                   | Should Have | Post-MVP |

#### US-INS-009 - Record and Manage Inspection Findings

**User Story**

As a property manager,
I want to record and categorise findings identified
during property inspections,
so that significant property condition issues
can be evaluated and prioritised.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-003
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-004
  - FR-IAM-009
  - DR-VAL-004
  - DR-INT-002
  - DR-AUD-002
- **Dependencies:**
  - US-INS-004
  - US-INS-005

**Acceptance Criteria**

**Scenario 1: Record an inspection finding**

- **Given** an inspection eligible for finding
  documentation.
- **When** an authorised staff member submits a
  valid inspection finding.
- **Then** the finding is successfully recorded.
- **And** the finding is associated with its
  originating inspection.

**Scenario 2: Record multiple inspection findings**

- **Given** an inspection containing multiple
  identified issues.
- **When** an authorised staff member records
  valid individual findings.
- **Then** each finding is successfully retained.
- **And** each finding remains associated with
  its originating inspection.

**Scenario 3: Categorise an inspection finding**

- **Given** an existing inspection finding.
- **When** an authorised staff member assigns a
  supported finding category.
- **Then** the selected category is successfully
  recorded.

**Scenario 4: Prioritise an inspection finding**

- **Given** an existing inspection finding.
- **When** an authorised staff member assigns a
  supported priority level.
- **Then** the selected priority is successfully
  recorded.

**Scenario 5: Identify maintenance-related findings**

- **Given** an inspection finding concerning a
  property condition issue requiring maintenance.
- **When** an authorised staff member classifies
  the finding.
- **Then** the finding can be identified as
  requiring maintenance action.

**Scenario 6: Retrieve inspection findings**

- **Given** an inspection containing recorded
  findings.
- **When** an authorised staff member retrieves
  its findings.
- **Then** applicable findings, categories and
  priorities are available.

**Scenario 7: Update an inspection finding**

- **Given** an inspection finding eligible for
  modification.
- **When** an authorised staff member submits
  valid changes.
- **Then** the changes are successfully persisted.
- **And** applicable historical changes remain
  traceable.

**Scenario 8: Invalid inspection finding information**

- **Given** an authorised agency staff member.
- **When** invalid finding information, categories
  or priority levels are submitted.
- **Then** the operation is rejected.
- **And** no invalid finding information is
  established.

**Scenario 9: Unauthorised inspection finding management**

- **Given** a user without the required inspection
  finding management permissions.
- **When** the user attempts to create or modify
  an inspection finding.
- **Then** the operation is rejected.

#### US-INS-010 - Associate Inspection Findings with Maintenance Requests

**User Story**

As a property manager,
I want to associate inspection findings requiring
maintenance with relevant maintenance requests,
so that identified property issues can be addressed
through established maintenance workflows.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-003
- **Persona:** PER-MGR, PER-AGY
- **Additional Beneficiaries:** PER-OWN, PER-TEN,
  PER-CON
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-004
  - FR-MNT-001
  - FR-MNT-002
  - FR-IAM-009
  - DR-INT-004
  - DR-ISO-002
- **Dependencies:**
  - US-INS-009
  - EP-MNT

**Acceptance Criteria**

**Scenario 1: Associate a finding with a maintenance request**

- **Given** an inspection finding requiring
  maintenance and an eligible maintenance request.
- **When** an authorised staff member establishes
  a valid association.
- **Then** the association is successfully recorded.
- **And** the maintenance request remains traceable
  to the relevant inspection finding.

**Scenario 2: Establish a maintenance request arising from a finding**

- **Given** an inspection finding requiring
  maintenance.
- **When** an authorised staff member establishes
  a valid maintenance request using the applicable
  maintenance workflow.
- **Then** the maintenance request can be associated
  with the originating inspection finding.

**Scenario 3: Retrieve associated maintenance information**

- **Given** an inspection finding associated with
  a maintenance request.
- **When** an authorised staff member retrieves
  the finding.
- **Then** the associated maintenance request can
  be identified.

**Scenario 4: Preserve maintenance workflow independence**

- **Given** a maintenance request associated with
  an inspection finding.
- **When** the maintenance request progresses through
  its lifecycle.
- **Then** applicable maintenance business rules
  remain enforced.
- **And** the inspection association does not
  bypass maintenance assessment or approval
  requirements.

**Scenario 5: Incompatible property association**

- **Given** an inspection finding and a maintenance
  request with incompatible property or rental
  unit associations.
- **When** an association is attempted.
- **Then** the operation is rejected.
- **And** no inconsistent relationship is established.

**Scenario 6: Duplicate maintenance association**

- **Given** an existing association between an
  inspection finding and a maintenance request.
- **When** an equivalent association is attempted.
- **Then** no invalid duplicate association is
  established.

**Scenario 7: Cross-agency maintenance association**

- **Given** an inspection finding belonging to
  one agency environment.
- **When** an association with an unauthorised
  maintenance request belonging to another agency
  is attempted.
- **Then** the operation is rejected.

**Scenario 8: Historical maintenance association**

- **Given** an inspection finding associated with
  a completed maintenance request.
- **When** an authorised staff member retrieves
  the historical inspection finding.
- **Then** the retained maintenance association
  remains identifiable.

**Scenario 9: Unauthorised maintenance association**

- **Given** a user without applicable inspection
  or maintenance permissions.
- **When** the user attempts to establish a
  maintenance association.
- **Then** the operation is rejected.
- **And** existing inspection and maintenance
  information remains unchanged.

#### US-INS-011 - Establish Inspection Follow-Up Actions

**User Story**

As a property manager,
I want to establish follow-up actions arising
from inspection findings,
so that identified issues can be assigned clear
responsibilities and completion deadlines.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-003
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Should Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-005
  - FR-IAM-009
  - DR-STO-004
  - DR-VAL-004
  - DR-ISO-002
  - DR-AUD-001
- **Dependencies:**
  - US-INS-009

**Acceptance Criteria**

**Scenario 1: Establish a follow-up action**

- **Given** an existing inspection finding.
- **When** an authorised staff member submits
  valid follow-up action information.
- **Then** the action is successfully established.
- **And** the action is associated with the
  relevant inspection finding.

**Scenario 2: Establish multiple follow-up actions**

- **Given** an inspection finding requiring
  multiple follow-up activities.
- **When** valid individual actions are established.
- **Then** each action is successfully recorded.
- **And** each action remains associated with
  the originating finding.

**Scenario 3: Assign action responsibility**

- **Given** an existing follow-up action and an
  eligible responsible individual.
- **When** an authorised staff member assigns
  responsibility for the action.
- **Then** the responsibility association is
  successfully recorded.

**Scenario 4: Establish an action due date**

- **Given** an inspection follow-up action.
- **When** an authorised staff member assigns
  a valid due date.
- **Then** the due date is successfully recorded.

**Scenario 5: Update action information**

- **Given** an outstanding follow-up action.
- **When** an authorised staff member submits
  valid changes to permitted action information.
- **Then** the changes are successfully persisted.

**Scenario 6: Invalid follow-up action information**

- **Given** an authorised agency staff member.
- **When** invalid or incomplete action information
  is submitted.
- **Then** the operation is rejected.
- **And** no invalid follow-up action is established.

**Scenario 7: Invalid action responsibility assignment**

- **Given** an individual who is not eligible
  to receive responsibility for a follow-up action.
- **When** an assignment is attempted.
- **Then** the assignment is rejected.

**Scenario 8: Cross-agency follow-up action**

- **Given** an inspection finding belonging to
  a particular agency.
- **When** an unauthorised action association
  across agency boundaries is attempted.
- **Then** the operation is rejected.
- **And** organisational data isolation is preserved.

**Scenario 9: Unauthorised follow-up action management**

- **Given** a user without the required inspection
  action management permissions.
- **When** the user attempts to establish or
  modify a follow-up action.
- **Then** the operation is rejected.

#### US-INS-012 - Track and Complete Inspection Actions

**User Story**

As a property manager,
I want to track outstanding inspection actions
and record their completion,
so that follow-up activities can be monitored
and their outcomes remain traceable.

**Attributes**

- **Parent Epic:** EP-INS
- **Parent Feature:** FT-INS-003
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Should Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-INS-005
  - FR-IAM-009
  - DR-RET-002
  - DR-AUD-002
  - NFR-REL-002
  - NFR-REL-003
- **Dependencies:**
  - US-INS-011

**Acceptance Criteria**

**Scenario 1: Retrieve outstanding inspection actions**

- **Given** an inspection containing outstanding
  follow-up actions.
- **When** an authorised staff member retrieves
  its outstanding actions.
- **Then** applicable outstanding actions are
  returned.

**Scenario 2: Retrieve action responsibility and deadline**

- **Given** an existing follow-up action.
- **When** an authorised staff member retrieves
  its details.
- **Then** the responsible individual, applicable
  due date and effective action status are
  available.

**Scenario 3: Distinguish outstanding and completed actions**

- **Given** an inspection containing outstanding
  and completed follow-up actions.
- **When** an authorised staff member retrieves
  its actions.
- **Then** outstanding and completed actions
  can be distinguished.

**Scenario 4: Identify overdue inspection actions**

- **Given** an outstanding follow-up action
  whose applicable due date has passed.
- **When** the action's deadline status is
  evaluated.
- **Then** the action is identifiable as overdue.

**Scenario 5: Complete an inspection action**

- **Given** an outstanding follow-up action
  satisfying applicable completion conditions.
- **When** an authorised user records its completion.
- **Then** the action is recorded as completed.

**Scenario 6: Record action completion information**

- **Given** a successfully completed follow-up
  action.
- **When** an authorised staff member retrieves
  its completion information.
- **Then** the completion date and recorded
  outcome are available.

**Scenario 7: Preserve completed action history**

- **Given** a completed inspection follow-up action.
- **When** an authorised staff member retrieves
  historical inspection information.
- **Then** the completed action remains accessible.
- **And** its association with the originating
  finding is retained.

**Scenario 8: Invalid action lifecycle transition**

- **Given** an action in a lifecycle state that
  prohibits the attempted transition.
- **When** the transition is attempted.
- **Then** the operation is rejected.
- **And** the existing action state remains
  unchanged.

**Scenario 9: Repeated action completion**

- **Given** an action that has already been
  successfully completed.
- **When** the same logical completion operation
  is retried.
- **Then** no unintended duplicate completion
  event is established.

**Scenario 10: Unauthorised action completion**

- **Given** a user without applicable action
  completion permissions.
- **When** the user attempts to complete an
  inspection follow-up action.
- **Then** the operation is rejected.
- **And** existing action information remains
  unchanged.

## 4. Requirement Traceability

The following table establishes traceability between
inspection management functional requirements,
features and user stories.

| Requirement | Feature    | User Stories                       | Priority    | Release  |
|-------------|------------|------------------------------------|-------------|----------|
| FR-INS-001  | FT-INS-001 | US-INS-001, US-INS-002, US-INS-003 | Must Have   | Post-MVP |
| FR-INS-002  | FT-INS-002 | US-INS-004, US-INS-007, US-INS-008 | Must Have   | Post-MVP |
| FR-INS-003  | FT-INS-002 | US-INS-005, US-INS-006, US-INS-008 | Must Have   | Post-MVP |
| FR-INS-004  | FT-INS-003 | US-INS-009, US-INS-010             | Must Have   | Post-MVP |
| FR-INS-005  | FT-INS-003 | US-INS-011, US-INS-012             | Should Have | Post-MVP |

Additional non-functional, data and technical
requirements shall be addressed through applicable
acceptance criteria, implementation tasks,
architectural decisions and verification activities.

## 5. Implementation Dependencies

Inspection management depends on foundational agency,
identity and property management capabilities.

Maintenance integration additionally depends on
established maintenance request functionality.

Inspection action tracking shall extend inspection
findings management without becoming a mandatory
dependency for core inspection functionality.

### 5.1 Proposed Implementation Sequence

| Sequence | Capability                                     | Backlog Reference | Release  |
|----------|------------------------------------------------|-------------------|----------|
| 1        | Foundational identity and access management    | EP-IAM            | MVP      |
| 2        | Agency management and organisational isolation | EP-AGY            | MVP      |
| 3        | Property and rental unit management            | EP-PRP            | MVP      |
| 4        | Maintenance request management                 | EP-MNT            | MVP      |
| 5        | Inspection scheduling                          | US-INS-001        | Post-MVP |
| 6        | Scheduled inspection retrieval                 | US-INS-002        | Post-MVP |
| 7        | Inspection rescheduling and cancellation       | US-INS-003        | Post-MVP |
| 8        | Inspection record management                   | US-INS-004        | Post-MVP |
| 9        | Property condition documentation               | US-INS-005        | Post-MVP |
| 10       | Supporting inspection evidence                 | US-INS-006        | Post-MVP |
| 11       | Inspection findings management                 | US-INS-009        | Post-MVP |
| 12       | Maintenance request associations               | US-INS-010        | Post-MVP |
| 13       | Inspection completion recording                | US-INS-007        | Post-MVP |
| 14       | Historical inspection retrieval                | US-INS-008        | Post-MVP |
| 15       | Inspection follow-up action establishment      | US-INS-011        | Post-MVP |
| 16       | Inspection action tracking and completion      | US-INS-012        | Post-MVP |

This sequence represents an initial implementation
proposal and may be refined during system design
and subsequent Post-MVP development planning.

Supporting file storage capabilities shall be
available before inspection evidence management
is implemented.

Where optional MVP property documentation
functionality has been deferred, its underlying
file storage capabilities shall be established
as part of the inspection management release.

### 5.2 Cross-Epic Dependencies

| Epic   | Relationship                                                                               |
|--------|--------------------------------------------------------------------------------------------|
| EP-AGY | Provides agency environments, staff memberships and organisational data isolation.         |
| EP-IAM | Provides authentication, inspection permissions and resource-level access control.         |
| EP-PRP | Provides managed properties, rental units and property management associations.            |
| EP-TEN | Provides relevant tenancy context for inspections involving occupied rental units.         |
| EP-MNT | Provides maintenance request workflows for inspection findings requiring maintenance.      |
| EP-COM | May provide notifications and reminders for scheduled inspections and outstanding actions. |
| EP-CMP | May consume inspection records and supporting evidence for compliance activities.          |
| EP-RPT | May consume inspection records and action information for operational reporting.           |

Optional notification and reminder functionality
shall not be required to complete mandatory
inspection management workflows.

### 5.3 Cross-Cutting Constraints

The following constraints shall be addressed throughout
inspection management functionality:

- Organisational data isolation.
- Resource-level authorisation.
- Valid property and rental unit associations.
- Responsible staff eligibility.
- Inspection scheduling validity.
- Inspection lifecycle consistency.
- Inspection condition documentation integrity.
- Secure supporting evidence storage.
- Inspection evidence access control.
- Historical inspection preservation.
- Historical condition observation preservation.
- Inspection finding traceability.
- Maintenance association integrity.
- Follow-up action responsibility integrity.
- Action deadline consistency.
- Concurrent operation consistency.
- Transaction atomicity.
- Protection of confidential stakeholder information.
- Auditability of significant inspection operations.

Detailed inspection types, lifecycle transitions,
finding categories, priority classifications and
action completion conditions shall be established
within the Business Rules specification.

### 5.4 Inspection Domain Considerations

Inspection management shall distinguish between:

- Scheduled inspection information.
- Inspection responsibility assignments.
- Inspection records.
- Inspection completion outcomes.
- Property condition observations.
- Supporting inspection evidence.
- Inspection findings.
- Maintenance request associations.
- Inspection follow-up actions.
- Action responsibility assignments.
- Action deadlines.
- Action completion outcomes.
- Historical inspection records.

These concepts represent distinct operational
responsibilities and shall not be treated as
interchangeable records.

An inspection represents a structured property
condition assessment activity.

A condition observation represents information
recorded about an observed property or rental
unit condition.

An inspection finding represents an identified
issue or significant observation requiring
evaluation or potential further action.

A follow-up action represents a defined activity
arising from an inspection finding.

A maintenance request represents a reported
maintenance issue managed through the maintenance
management domain.

The detailed domain representation of these
concepts shall be established during domain
modelling and database design.

### 5.5 Inspection Lifecycle Considerations

Inspection management shall maintain a consistent
representation of inspection scheduling, execution,
completion and cancellation.

The following lifecycle considerations shall be
addressed during business rule definition:

- Initial inspection states.
- Inspection scheduling eligibility.
- Responsible staff assignment eligibility.
- Inspection rescheduling conditions.
- Inspection cancellation conditions.
- Inspection commencement conditions.
- Condition documentation eligibility.
- Inspection finding management eligibility.
- Inspection completion conditions.
- Completed inspection modification restrictions.
- Historical inspection correction procedures.
- Inspection lifecycle transition preservation.

Inspection completion shall be distinguished from
the resolution of findings and follow-up actions
arising from that inspection.

A completed inspection may contain unresolved
findings, outstanding maintenance requests or
incomplete follow-up actions.

Specific lifecycle states and transition rules
shall be established within the Business Rules
specification.

### 5.6 Property Condition and Evidence Considerations

Inspection condition documentation shall preserve
the observed condition of a property or rental
unit at the time of the relevant inspection.

Subsequent inspections shall not overwrite
historical condition observations or supporting
inspection evidence.

The relationship between general property condition
tracking and inspection-specific condition
documentation shall be established during domain
modelling.

Supporting inspection evidence shall be managed
according to applicable:

- File validation requirements.
- File storage requirements.
- Resource-level access restrictions.
- Organisational data isolation requirements.
- Historical record retention requirements.
- Privacy requirements.
- Secure data disposal requirements.

Detailed file formats, upload limits, storage
mechanisms and evidence correction procedures
shall be established during system design.

### 5.7 Inspection and Maintenance Integration

Inspection findings requiring maintenance shall
be capable of association with relevant
maintenance requests.

Maintenance requests arising from inspections
shall remain subject to established maintenance
management rules.

The inspection management domain shall not
duplicate maintenance request assessment,
contractor assignment, work order management
or maintenance completion functionality.

The following integration considerations shall
be addressed during business rule definition:

- Maintenance-related finding classifications.
- Maintenance request association eligibility.
- Property and rental unit relationship consistency.
- Duplicate maintenance association prevention.
- Historical maintenance association preservation.
- Finding resolution following maintenance completion.
- Handling of rejected or cancelled maintenance
  requests.

The detailed relationship between inspection
findings and maintenance requests shall be
established during domain modelling.

### 5.8 Inspection Action Tracking Considerations

Inspection follow-up actions shall represent
defined activities arising from inspection
findings.

Follow-up actions may include activities that
do not require maintenance requests.

Potential follow-up activities include:

- Reviewing supporting property documentation.
- Requesting additional information.
- Reviewing a previously identified condition.
- Coordinating a subsequent inspection.
- Following up on an outstanding maintenance issue.
- Reviewing a completed maintenance outcome.

Follow-up action completion shall not automatically
represent maintenance completion or regulatory
compliance.

Each associated business domain shall retain
responsibility for its own lifecycle and
completion rules.

### 5.9 Regulatory and Privacy Considerations

Inspection scheduling and documentation shall
support applicable operational and regulatory
requirements.

The following considerations shall be evaluated
before the inspection management release:

- Permitted inspection types.
- Applicable inspection frequency restrictions.
- Property entry and notice requirements.
- Tenant privacy requirements.
- Inspection photography restrictions.
- Inspection record retention obligations.
- Access to inspection records and evidence.

Jurisdiction-specific requirements shall be
established through subsequent regulatory
analysis and business rule definition.

Inspection scheduling functionality shall not
be interpreted as automatic confirmation that
a scheduled inspection satisfies all applicable
legal requirements.

## 6. Release Summary

### 6.1 MVP Coverage

No standalone MVP features or user stories are
defined within this epic.

Inspection management is excluded from the
initial EstateCore MVP.

Foundational property, tenancy, identity and
maintenance capabilities established during
the MVP shall support subsequent inspection
management development.

### 6.2 Post-MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Epics        |         1 |           0 |     1 |
| Features     |         3 |           0 |     3 |
| User Stories |        10 |           2 |    12 |

Post-MVP inspection management establishes
structured inspection scheduling, inspection
record management, condition documentation,
supporting evidence management, inspection
findings management and maintenance associations.

Inspection follow-up action management and
tracking are classified as Should Have
functionality.

### 6.3 Future Considerations

Potential future inspection management enhancements
may include:

- Configurable inspection templates.
- Room-based inspection checklists.
- Recurring inspection scheduling.
- Automated inspection reminders.
- Inspection report generation.
- Property condition comparison reports.
- Electronic inspection acknowledgement.
- Electronic signatures.
- Mobile-optimised inspection workflows.
- Offline inspection documentation.
- Automated photograph classification.
- Advanced inspection analytics.
- External inspection service integrations.

These enhancements represent potential future
capabilities and are not approved backlog
commitments.

Additional requirements and user stories shall
be established through subsequent scope refinement
before these capabilities are implemented.

### 6.4 Post-MVP Epic Completion Criteria

The intended inspection management release shall
be considered complete when:

- All applicable Must Have user stories have
  been implemented.
- All applicable acceptance criteria have been
  satisfied.
- All mandatory inspection management requirements
  have been verified.
- Authorised agency staff can schedule property
  and rental unit inspections.
- Scheduled inspections identify their inspection
  types, dates and responsible staff members.
- Scheduled inspections can be retrieved.
- Eligible inspections can be rescheduled or
  cancelled.
- Valid inspection records can be established.
- Inspection records maintain valid property
  or rental unit associations.
- Property condition observations can be recorded.
- Supporting photographs and documents can be
  associated with inspection records.
- Supporting inspection evidence can be securely
  retrieved by authorised users.
- Inspection completion dates and outcomes can
  be recorded.
- Historical inspection records remain accessible.
- Historical condition observations remain retained.
- Inspection findings can be recorded and retrieved.
- Inspection findings can be categorised and
  prioritised.
- Maintenance-related findings can be associated
  with relevant maintenance requests.
- Inspection associations do not bypass established
  maintenance management rules.
- Invalid inspection lifecycle transitions are
  prevented.
- Invalid inspection and maintenance associations
  are prevented.
- Unauthorised inspection access and modification
  are prevented.
- Cross-agency inspection relationships are
  prevented.
- Applicable privacy and regulatory requirements
  have been evaluated.
- Applicable security and data integrity
  requirements have been satisfied.
- Relevant documentation and verification
  artefacts have been updated.
- No unresolved defects prevent release acceptance.
- Any deferred Should Have functionality has
  been documented.

Where inspection action tracking is included
in the release:

- Follow-up actions can be established from
  inspection findings.
- Actions can be assigned responsible individuals
  and due dates.
- Outstanding and completed actions can be
  distinguished.
- Overdue actions can be identified.
- Action completion dates and outcomes are
  retained.
- Historical follow-up actions remain traceable.
