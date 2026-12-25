# Inspection Management Business Rules

[Business Rules Specification](README.md) | [Cross-Domain Business Rules](cross-domain.md) | [Functional Requirements](../requirements/functional/inspection-management.md) | [Epics, Features and User Stories](../user-stories/inspection-management.md)

## 1. Introduction

### 1.1 Purpose

This document defines the business rules governing
property inspection management within EstateCore.

These rules establish the conditions under which
inspections may be scheduled, rescheduled, cancelled,
conducted, documented and completed.

They also govern inspection evidence, property
condition observations, inspection findings,
follow-up actions, maintenance associations and
historical inspection information.

The rules ensure that inspection management remains
organisationally isolated, historically traceable,
operationally consistent and appropriately authorised.

### 1.2 Scope

This specification covers:

- Inspection identity and organisational ownership.
- Inspection classification.
- Inspection scheduling eligibility.
- Inspection scheduling information.
- Inspection responsibility assignment.
- Inspection scheduling conflicts.
- Inspection rescheduling.
- Inspection cancellation.
- Inspection lifecycle management.
- Inspection record creation.
- Property condition documentation.
- Supporting inspection evidence.
- Inspection completion.
- Inspection findings.
- Maintenance request associations.
- Inspection follow-up actions.
- Inspection history.
- Inspection information access.
- Inspection operation consistency.

Automated statutory entry authorisation, legally
certified condition reports, external inspection
service integrations and automated property condition
assessment are outside the currently defined scope.

### 1.3 Associated Epic

- **Epic:** EP-INS - Inspection Management
- **Release:** Post-MVP

### 1.4 Associated Personas

| Persona | Inspection Responsibilities                                                             |
|---------|-----------------------------------------------------------------------------------------|
| PER-AGY | Oversees agency inspection operations and administrative responsibilities.              |
| PER-MGR | Schedules inspections, records observations and manages findings and follow-up actions. |
| PER-OWN | Retrieves authorised inspection information concerning owned properties.                |
| PER-TEN | Retrieves authorised inspection information concerning associated tenancies.            |
| PER-CON | Receives authorised maintenance information originating from inspection findings.       |

Persona association does not independently establish
inspection access permissions.

### 1.5 Related Specifications

- [Cross-Domain Business Rules](cross-domain.md)
- [User and Access Management](user-access-management.md)
- [Agency and Organisation Management](agency-management.md)
- [Property and Portfolio Management](property-management.md)
- [Tenancy Management](tenancy-management.md)
- [Maintenance and Contractor Management](maintenance-management.md)
- [Communication and Notifications](communication-notifications.md)
- [Inspection Management Functional Requirements](../requirements/functional/inspection-management.md)
- [Inspection Management Epic and User Stories](../user-stories/inspection-management.md)

## 2. Business Rule Catalogue

| Identifier | Business Rule                               | Category              | Enforcement | Release  |
|------------|---------------------------------------------|-----------------------|-------------|----------|
| BR-INS-001 | Stable Inspection Identity                  | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-002 | Inspection Organisational Ownership         | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-003 | Inspection Resource Association             | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-004 | Inspection Classification                   | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-005 | Inspection Scheduling Authority             | Authorisation         | Mandatory   | Post-MVP |
| BR-INS-006 | Inspection Scheduling Eligibility           | Operational           | Mandatory   | Post-MVP |
| BR-INS-007 | Inspection Scheduling Information           | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-008 | Inspection Scheduling Period Validity       | Temporal              | Mandatory   | Post-MVP |
| BR-INS-009 | Inspection Responsibility Assignment        | Authorisation         | Mandatory   | Post-MVP |
| BR-INS-010 | Inspection Scheduling Conflict Management   | Temporal              | Conditional | Post-MVP |
| BR-INS-011 | Inspection Entry Authorisation Independence | Operational           | Mandatory   | Post-MVP |
| BR-INS-012 | Inspection Notification Independence        | Operational           | Conditional | Post-MVP |
| BR-INS-013 | Inspection Rescheduling Eligibility         | Lifecycle             | Mandatory   | Post-MVP |
| BR-INS-014 | Inspection Rescheduling History             | Historical            | Mandatory   | Post-MVP |
| BR-INS-015 | Inspection Cancellation Eligibility         | Lifecycle             | Mandatory   | Post-MVP |
| BR-INS-016 | Inspection Cancellation Accountability      | Historical            | Mandatory   | Post-MVP |
| BR-INS-017 | Inspection Lifecycle Validity               | Lifecycle             | Mandatory   | Post-MVP |
| BR-INS-018 | Inspection Commencement Eligibility         | Lifecycle             | Mandatory   | Post-MVP |
| BR-INS-019 | Inspection Record Creation Eligibility      | Operational           | Mandatory   | Post-MVP |
| BR-INS-020 | Inspection Record Modification Eligibility  | Authorisation         | Mandatory   | Post-MVP |
| BR-INS-021 | Inspection Observation Validity             | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-022 | Inspection Condition Classification         | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-023 | Inspection Condition Temporal Context       | Temporal              | Mandatory   | Post-MVP |
| BR-INS-024 | Inspection Condition Independence           | Derivation            | Mandatory   | Post-MVP |
| BR-INS-025 | Inspection Evidence Association             | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-026 | Inspection Evidence Validity                | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-027 | Inspection Evidence Access                  | Authorisation         | Mandatory   | Post-MVP |
| BR-INS-028 | Inspection Evidence Historical Preservation | Historical            | Mandatory   | Post-MVP |
| BR-INS-029 | Inspection Completion Eligibility           | Lifecycle             | Mandatory   | Post-MVP |
| BR-INS-030 | Inspection Completion Accountability        | Historical            | Mandatory   | Post-MVP |
| BR-INS-031 | Completed Inspection Record Protection      | Historical            | Mandatory   | Post-MVP |
| BR-INS-032 | Inspection Finding Association              | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-033 | Inspection Finding Information Validity     | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-034 | Inspection Finding Classification           | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-035 | Inspection Finding Severity                 | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-036 | Inspection Finding Lifecycle                | Lifecycle             | Mandatory   | Post-MVP |
| BR-INS-037 | Inspection Finding Resolution Eligibility   | Lifecycle             | Mandatory   | Post-MVP |
| BR-INS-038 | Inspection Finding Maintenance Association  | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-039 | Inspection Finding Maintenance Independence | Operational           | Mandatory   | Post-MVP |
| BR-INS-040 | Inspection Follow-Up Action Association     | Structural Constraint | Conditional | Post-MVP |
| BR-INS-041 | Inspection Follow-Up Action Validity        | Structural Constraint | Conditional | Post-MVP |
| BR-INS-042 | Inspection Follow-Up Responsibility         | Authorisation         | Conditional | Post-MVP |
| BR-INS-043 | Inspection Follow-Up Deadline Validity      | Temporal              | Conditional | Post-MVP |
| BR-INS-044 | Inspection Follow-Up Lifecycle              | Lifecycle             | Conditional | Post-MVP |
| BR-INS-045 | Inspection Follow-Up Completion Eligibility | Lifecycle             | Conditional | Post-MVP |
| BR-INS-046 | Inspection Follow-Up Overdue Derivation     | Derivation            | Conditional | Post-MVP |
| BR-INS-047 | Inspection History Preservation             | Historical            | Mandatory   | Post-MVP |
| BR-INS-048 | Inspection Information Access               | Authorisation         | Mandatory   | Post-MVP |
| BR-INS-049 | Historical Inspection Access                | Authorisation         | Mandatory   | Post-MVP |
| BR-INS-050 | Inspection Record Retention and Disposal    | Historical            | Mandatory   | Post-MVP |
| BR-INS-051 | Inspection Administrative Accountability    | Historical            | Mandatory   | Post-MVP |
| BR-INS-052 | Inspection Operation Atomicity              | Operational           | Mandatory   | Post-MVP |
| BR-INS-053 | Concurrent Inspection Operation Consistency | Structural Constraint | Mandatory   | Post-MVP |
| BR-INS-054 | Duplicate Inspection Operation Prevention   | Structural Constraint | Mandatory   | Post-MVP |

## 3. Inspection Identity and Classification

### BR-INS-001 - Stable Inspection Identity

**Rule Statement**

Every inspection must possess a stable and unique
identity throughout its lifecycle.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection
- **Requirement References:** FR-INS-001, DR-INT-001
- **User Story References:** US-INS-001
- **Related Business Rules:** BR-GLB-005

**Rationale**

Inspection records must remain identifiable
independently of scheduling changes, responsibility
changes and lifecycle transitions.

**Conditions**

- Every inspection must possess a unique identity.
- Rescheduling must preserve the inspection identity.
- Cancellation must not permit identity reuse.
- Historical references must remain associated with
  the original inspection.

**Exceptions**

None.

**Violation Handling**

Reject operations that establish duplicate or
inconsistent inspection identities.

**Verification Criteria**

- Newly created inspections possess unique identities.
- Rescheduling preserves inspection identity.
- Cancelled inspection identities are not reused.

### BR-INS-002 - Inspection Organisational Ownership

**Rule Statement**

Every inspection must belong to exactly one agency.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection, Agency
- **Requirement References:** FR-INS-001, FR-AGY-009,
  DR-ISO-001
- **User Story References:** US-INS-001
- **Related Business Rules:** BR-GLB-001,
  BR-GLB-002, BR-GLB-003

**Conditions**

- An inspection must have an identifiable owning
  agency.
- Associated operational resources must belong to
  the same agency.
- Inspection records must not be transferred between
  agencies through ordinary modification operations.
- Inspection findings, evidence and follow-up actions
  must inherit the applicable organisational scope.

**Exceptions**

None for ordinary inspection operations.

**Violation Handling**

Reject cross-organisational inspection relationships.

**Verification Criteria**

- Inspections belong to exactly one agency.
- Cross-agency inspection associations are rejected.
- Inspection collections remain organisationally
  isolated.

### BR-INS-003 - Inspection Resource Association

**Rule Statement**

Every inspection must be associated with a valid
property and, where applicable, a valid rental unit
and tenancy.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection, Property,
  Rental Unit, Tenancy
- **Requirement References:** FR-INS-001, DR-INT-002,
  DR-INT-004
- **User Story References:** US-INS-001
- **Related Business Rules:** BR-GLB-006,
  BR-GLB-003

**Conditions**

Under the proposed inspection scope model:

- Every inspection must reference one property.
- A unit-specific inspection must reference one
  rental unit belonging to that property.
- A tenancy-specific inspection must reference a
  tenancy associated with the selected rental unit.
- Property-wide inspections may exist without a
  specific rental unit or tenancy.
- All associated resources must belong to the
  inspection's owning agency.
- Resource associations must remain historically
  identifiable.

**Exceptions**

Property-wide inspections may omit rental unit
and tenancy associations.

**Violation Handling**

Reject invalid or inconsistent resource associations.

**Verification Criteria**

- Valid property-wide inspections can be created.
- Valid unit-specific inspections can be created.
- A rental unit belonging to another property
  cannot be associated.
- An unrelated tenancy cannot be associated.

### BR-INS-004 - Inspection Classification

**Rule Statement**

Every inspection must possess a supported
inspection classification.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection, Inspection Type
- **Requirement References:** FR-INS-001
- **User Story References:** US-INS-001

**Conditions**

The proposed inspection classifications are:

| Classification | Description                                              |
|----------------|----------------------------------------------------------|
| Routine        | Periodic assessment of property conditions.              |
| Entry          | Assessment associated with tenancy commencement.         |
| Exit           | Assessment associated with tenancy termination.          |
| Maintenance    | Assessment associated with maintenance concerns.         |
| Follow-Up      | Assessment of previously identified findings or actions. |
| General        | Other authorised property condition assessments.         |

Each classification may establish additional
association and scheduling requirements.

Entry and exit inspections should identify their
associated tenancy under the proposed policy.

Inspection classification does not independently
establish statutory compliance.

**Exceptions**

Additional classifications may be introduced
through approved specification changes.

**Violation Handling**

Reject unsupported inspection classifications.

**Verification Criteria**

- Inspections possess supported classifications.
- Unsupported classifications are rejected.
- Classification-specific association requirements
  are enforced.

## 4. Inspection Scheduling

### BR-INS-005 - Inspection Scheduling Authority

**Rule Statement**

An inspection may only be scheduled by an
authenticated user possessing applicable
inspection scheduling authority.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection, User,
  Agency Membership
- **Requirement References:** FR-INS-001,
  FR-IAM-007, FR-IAM-009
- **User Story References:** US-INS-001
- **Related Business Rules:** BR-GLB-009,
  BR-GLB-010

**Conditions**

- The user account must be eligible.
- The agency account must be eligible.
- The user must possess applicable scheduling
  permissions.
- The user must possess authorised access to the
  affected property or rental unit.
- External stakeholder relationships must not
  independently establish scheduling authority.

**Exceptions**

Explicitly authorised automated scheduling
operations may be introduced through approved
operational policies.

**Violation Handling**

Reject unauthorised inspection scheduling.

**Verification Criteria**

- Authorised agency staff can schedule inspections.
- Unauthorised stakeholders cannot schedule
  inspections.
- Cross-agency scheduling attempts are rejected.

### BR-INS-006 - Inspection Scheduling Eligibility

**Rule Statement**

An inspection may only be scheduled against
resources that satisfy applicable inspection
eligibility conditions.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection, Property,
  Rental Unit, Tenancy
- **Requirement References:** FR-INS-001,
  FR-PRP-003, DR-INT-004
- **User Story References:** US-INS-001

**Conditions**

- The associated property must exist.
- Associated rental units and tenancies must exist.
- The selected resources must satisfy applicable
  lifecycle restrictions.
- Archived properties and rental units must not
  ordinarily receive new scheduled inspections.
- Tenancy-specific inspections must satisfy their
  applicable tenancy association requirements.
- Inspection eligibility must be re-evaluated
  when relevant scheduling information changes.

An inspection does not necessarily require an
active tenancy.

Vacant properties may receive authorised
inspections.

**Exceptions**

Approved historical recording or archival
correction procedures may establish historical
inspection information without creating a new
future operational inspection.

**Violation Handling**

Reject inspections involving ineligible resources.

**Verification Criteria**

- Eligible occupied properties can be inspected.
- Eligible vacant properties can be inspected.
- Archived resources cannot ordinarily receive
  new scheduled inspections.
- Invalid tenancy associations are rejected.

### BR-INS-007 - Inspection Scheduling Information

**Rule Statement**

Every scheduled inspection must contain sufficient
valid information to identify its purpose,
location and scheduled occurrence.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection
- **Requirement References:** FR-INS-001,
  DR-VAL-001, DR-VAL-003
- **User Story References:** US-INS-001

**Conditions**

Required scheduling information must include:

- Owning agency.
- Associated property.
- Applicable rental unit and tenancy references.
- Inspection classification.
- Scheduled commencement timestamp.
- Scheduled conclusion timestamp.
- Originating user.
- Creation timestamp.
- Initial lifecycle state.

Optional information may include:

- Inspection purpose.
- Scheduling instructions.
- Responsible inspector.
- Relevant access arrangements.

The final mandatory attribute set must be
confirmed during domain and data design.

**Exceptions**

An inspection may remain unassigned where
the approved responsibility policy permits it.

**Violation Handling**

Reject incomplete or invalid scheduling information.

**Verification Criteria**

- Complete valid scheduling information is accepted.
- Missing mandatory information is rejected.
- Optional information may be omitted.

### BR-INS-008 - Inspection Scheduling Period Validity

**Rule Statement**

An inspection scheduling period must possess
valid and consistently interpreted temporal
boundaries.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Schedule
- **Requirement References:** FR-INS-001,
  DR-STO-004, DR-VAL-004
- **User Story References:** US-INS-001,
  US-INS-003
- **Related Business Rules:** BR-GLB-013,
  BR-GLB-014, BR-GLB-015, BR-GLB-016

**Conditions**

- Scheduled commencement must precede scheduled
  conclusion.
- Scheduling timestamps must follow the approved
  temporal representation conventions.
- Ordinary future scheduling must not create
  inspections entirely in the past.
- Scheduling periods must use consistent timezone
  interpretation.
- Scheduled and actual occurrence timestamps must
  remain distinguishable.

Under the proposed interval convention:

    Inspection Period = [Scheduled Start, Scheduled End)

**Exceptions**

Approved historical inspection recording may
contain past occurrence timestamps.

**Violation Handling**

Reject invalid inspection scheduling periods.

**Verification Criteria**

- Valid scheduling periods are accepted.
- Zero-duration periods are rejected.
- Reversed scheduling periods are rejected.
- Timezone conversion preserves the intended
  inspection occurrence.

### BR-INS-009 - Inspection Responsibility Assignment

**Rule Statement**

An inspection may only be assigned to an eligible
and appropriately authorised inspection
responsible party.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection, User,
  Agency Membership, Inspection Assignment
- **Requirement References:** FR-INS-001,
  FR-IAM-009
- **User Story References:** US-INS-001,
  US-INS-004

**Conditions**

Under the proposed responsibility model:

- An inspection may possess zero or one active
  responsible inspector.
- The responsible inspector must possess an
  eligible agency membership.
- The inspector must possess applicable inspection
  permissions.
- The inspector must possess authorised access to
  the associated property.
- Assignment must not independently grant
  unrestricted property access.
- Responsibility changes must remain traceable.

**Exceptions**

External inspection providers may be supported
through an explicitly approved future assignment
model.

**Violation Handling**

Reject assignments involving ineligible or
unauthorised responsible parties.

**Verification Criteria**

- Eligible agency staff can receive assignments.
- Unrelated agency staff cannot receive assignments.
- Suspended or removed members cannot receive
  new active assignments.
- Previous responsibility assignments remain
  historically identifiable.

### BR-INS-010 - Inspection Scheduling Conflict Management

**Rule Statement**

Inspection scheduling conflicts must be identified
and handled according to an approved scheduling
conflict policy.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Schedule, Inspection Assignment
- **Requirement References:** FR-INS-001
- **User Story References:** US-INS-001,
  US-INS-003
- **Related Business Rules:** BR-GLB-015,
  BR-INS-008

**Conditions**

Potential conflicts include:

- Overlapping inspections assigned to the same
  responsible inspector.
- Overlapping inspections concerning the same
  rental unit.
- Overlapping property-wide and unit-specific
  inspections.
- Conflicting rescheduling operations.

Two half-open periods overlap when:

    Start A < End B
    AND
    Start B < End A

The proposed policy rejects overlapping active
appointments assigned to the same inspector.

Property-level and rental-unit-level conflicts
may require warnings or rejection depending on
the approved inspection coordination policy.

Cancelled and completed inspections must not
create future scheduling conflicts solely because
their historical scheduled periods overlap.

**Exceptions**

Explicitly approved coordinated inspections
may permit otherwise conflicting appointments.

**Violation Handling**

Reject prohibited conflicts or present the
applicable conflict warning.

**Verification Criteria**

- Overlapping inspector appointments are
  identified.
- Adjacent half-open periods do not overlap.
- Cancelled inspections do not create active
  scheduling conflicts.
- Concurrent scheduling preserves approved
  conflict constraints.

### BR-INS-011 - Inspection Entry Authorisation Independence

**Rule Statement**

Creating or scheduling an inspection within
EstateCore must not independently establish
legal authorisation to enter a rental property.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection, Tenancy,
  Rental Unit
- **Requirement References:** FR-INS-001,
  FR-INS-002
- **User Story References:** US-INS-001,
  US-INS-003

**Rationale**

An operational scheduling record is distinct
from statutory entry rights, required notices
and applicable access arrangements.

**Conditions**

- Scheduling must not be represented as proof
  of lawful entry.
- Tenant notification must not automatically
  establish legally sufficient notice.
- Inspection classification must not independently
  establish entry eligibility.
- Applicable legal requirements must be assessed
  separately.
- Any future automated legal eligibility rules
  must be jurisdiction-specific and validated
  against authoritative sources.

**Exceptions**

None.

**Violation Handling**

Prevent unsupported legal authorisation or
compliance conclusions.

**Verification Criteria**

- Scheduled inspections are not represented as
  legally authorised solely through scheduling.
- Notification delivery does not establish
  statutory notice compliance.
- Inspection records remain distinguishable
  from legal compliance determinations.

### BR-INS-012 - Inspection Notification Independence

**Rule Statement**

Inspection-related notifications must accurately
represent effective inspection scheduling
information without independently establishing
inspection lifecycle changes.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Inspection, Notification,
  User
- **Requirement References:** FR-INS-001,
  FR-COM-004
- **User Story References:** US-INS-001,
  US-INS-003
- **Related Business Rules:** BR-GLB-024

**Conditions**

Supported notification events may include:

- Inspection scheduled.
- Inspection rescheduled.
- Inspection cancelled.
- Inspection reminder.
- Inspection completed.

Notifications must:

- Reference effective inspection information.
- Be delivered only to eligible recipients.
- Respect applicable information access restrictions.
- Avoid misleading statements concerning legal
  entry authorisation.
- Remain distinguishable from legally prescribed
  notices.

Optional notification delivery failure must
not independently reverse a valid scheduling
operation.

**Exceptions**

Future legally significant notification workflows
may establish additional delivery requirements
through approved compliance specifications.

**Violation Handling**

Prevent unauthorised or misleading notifications.

**Verification Criteria**

- Failed scheduling operations do not generate
  successful scheduling notifications.
- Rescheduling notifications contain updated
  scheduling information.
- Unauthorised recipients do not receive
  confidential inspection information.

## 5. Inspection Rescheduling and Cancellation

### BR-INS-013 - Inspection Rescheduling Eligibility

**Rule Statement**

An inspection may only be rescheduled through
an authorised operation when its current
lifecycle state permits rescheduling.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Schedule
- **Requirement References:** FR-INS-001
- **User Story References:** US-INS-003
- **Related Business Rules:** BR-INS-008,
  BR-INS-010, BR-INS-017

**Conditions**

- The inspection must exist.
- The responsible actor must possess applicable
  rescheduling authority.
- The inspection must possess a reschedulable
  lifecycle state.
- The replacement scheduling period must be valid.
- Applicable scheduling conflicts must be
  re-evaluated.
- Resource and responsibility eligibility must
  remain satisfied.

Under the proposed lifecycle, ordinary
rescheduling is permitted only while the
inspection is Scheduled.

**Exceptions**

Approved historical correction procedures may
correct inaccurate historical scheduling
information without representing the correction
as an ordinary rescheduling operation.

**Violation Handling**

Reject invalid or unauthorised rescheduling.

**Verification Criteria**

- Scheduled inspections can be rescheduled.
- Completed inspections cannot be ordinarily
  rescheduled.
- Cancelled inspections cannot be ordinarily
  rescheduled.
- Failed rescheduling preserves the previous
  effective scheduling information.

### BR-INS-014 - Inspection Rescheduling History

**Rule Statement**

Every successful inspection rescheduling operation
must preserve attributable historical scheduling
information.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Schedule History
- **Requirement References:** FR-INS-001,
  FR-INS-002, DR-AUD-002
- **User Story References:** US-INS-003,
  US-INS-008
- **Related Business Rules:** BR-GLB-026,
  BR-GLB-033

**Conditions**

Rescheduling history must retain:

- Previous scheduled commencement.
- Previous scheduled conclusion.
- Replacement scheduled commencement.
- Replacement scheduled conclusion.
- Responsible actor.
- Change timestamp.
- Applicable rescheduling reason.

Rescheduling must preserve the original
inspection identity.

**Exceptions**

None for successful rescheduling operations.

**Violation Handling**

Prevent successful rescheduling without required
historical accountability information.

**Verification Criteria**

- Previous scheduling periods remain identifiable.
- Rescheduling does not create a replacement
  inspection identity.
- Rescheduling actors and timestamps remain
  traceable.

### BR-INS-015 - Inspection Cancellation Eligibility

**Rule Statement**

An inspection may only be cancelled through
an authorised operation when its current
lifecycle state permits cancellation.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection
- **Requirement References:** FR-INS-001
- **User Story References:** US-INS-003
- **Related Business Rules:** BR-INS-017

**Conditions**

- The inspection must exist.
- The actor must possess cancellation authority.
- The inspection must possess a cancellable state.
- A meaningful cancellation reason must be supplied.
- Required historical information must be retained.

Under the proposed lifecycle, Scheduled
inspections may be cancelled.

In Progress inspections may be cancelled
through an explicitly authorised abandonment
operation.

Completed inspections must not be ordinarily
cancelled.

**Exceptions**

Repeated cancellation requests may receive
defined duplicate-operation treatment.

**Violation Handling**

Reject invalid or unauthorised cancellation.

**Verification Criteria**

- Eligible inspections can be cancelled.
- Completed inspections cannot be ordinarily
  cancelled.
- Cancellation requires a meaningful reason.
- Cancellation does not delete the inspection.

### BR-INS-016 - Inspection Cancellation Accountability

**Rule Statement**

Inspection cancellation must preserve the
inspection's historical information and
applicable cancellation justification.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Status History
- **Requirement References:** FR-INS-001,
  FR-INS-002, DR-AUD-002
- **User Story References:** US-INS-003,
  US-INS-008

**Conditions**

Cancellation history must identify:

- The cancelled inspection.
- Previous lifecycle state.
- Resulting lifecycle state.
- Responsible actor.
- Cancellation timestamp.
- Cancellation reason.

Existing observations and evidence must remain
subject to applicable historical preservation
and retention requirements.

Cancellation must not automatically cancel
independently established maintenance requests
or other operational obligations.

**Exceptions**

Approved retention and disposal procedures
may remove information where explicitly permitted.

**Violation Handling**

Prevent cancellation from erasing required
historical information.

**Verification Criteria**

- Cancelled inspections remain historically
  identifiable.
- Cancellation reasons remain retrievable by
  authorised users.
- Associated operational records are not
  automatically cancelled.

## 6. Inspection Lifecycle and Records

### BR-INS-017 - Inspection Lifecycle Validity

**Rule Statement**

Every inspection must occupy a supported
lifecycle state and may only transition
through explicitly permitted operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Status History
- **Requirement References:** FR-INS-001,
  FR-INS-002
- **User Story References:** US-INS-003,
  US-INS-004, US-INS-007
- **Related Business Rules:** BR-GLB-025

**Conditions**

The proposed inspection lifecycle states are:

| State       | Description                                             |
|-------------|---------------------------------------------------------|
| Scheduled   | The inspection has been arranged but has not commenced. |
| In Progress | The inspection has commenced or is being documented.    |
| Completed   | The inspection record has been finalised.               |
| Cancelled   | The inspection has been cancelled or abandoned.         |

Permitted transitions are defined in
Section 13.1.

The scheduled commencement time passing
must not independently establish that an
inspection has commenced.

The scheduled conclusion time passing
must not independently establish completion.

**Exceptions**

Approved historical recording may use a
controlled historical creation workflow.

**Violation Handling**

Reject unsupported lifecycle transitions.

**Verification Criteria**

- New ordinary inspections begin as Scheduled.
- Valid lifecycle transitions succeed.
- Invalid lifecycle transitions are rejected.
- Scheduled timestamps do not automatically
  establish actual occurrence.

### BR-INS-018 - Inspection Commencement Eligibility

**Rule Statement**

An inspection may only commence through an
authorised operation when applicable
commencement conditions are satisfied.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection, User
- **Requirement References:** FR-INS-002
- **User Story References:** US-INS-004
- **Related Business Rules:** BR-INS-011,
  BR-INS-017

**Conditions**

- The inspection must exist.
- Its lifecycle state must permit commencement.
- The responsible actor must possess applicable
  inspection permissions.
- The associated resources must remain eligible.
- Actual commencement information must be recorded.
- Commencement must not be inferred solely from
  the scheduled commencement timestamp.

The actual commencement timestamp may differ
from the scheduled commencement timestamp.

**Exceptions**

Approved retrospective recording may establish
an actual commencement timestamp preceding
the record creation timestamp.

**Violation Handling**

Reject invalid inspection commencement.

**Verification Criteria**

- Eligible scheduled inspections can commence.
- Cancelled inspections cannot commence.
- Actual commencement remains distinguishable
  from scheduled commencement.
- Unauthorised users cannot commence inspections.

### BR-INS-019 - Inspection Record Creation Eligibility

**Rule Statement**

Inspection records may only be created in
association with a valid inspection through
an authorised recording operation.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Record
- **Requirement References:** FR-INS-002
- **User Story References:** US-INS-004

**Conditions**

Under the proposed record model:

- An inspection may possess zero or one
  authoritative inspection record.
- The record must reference its originating
  inspection.
- Record creation must establish attributable
  recording information.
- The inspection must possess an eligible
  lifecycle state.
- The record must remain within the inspection's
  organisational scope.

A record may contain multiple condition
observations, evidence items and findings.

**Exceptions**

Approved historical correction procedures may
establish attributable record revisions.

**Violation Handling**

Reject duplicate, invalid or unauthorised
inspection record creation.

**Verification Criteria**

- Eligible inspections can receive records.
- Unrelated records cannot be associated.
- Duplicate authoritative records are prevented.
- Record creation remains attributable.

### BR-INS-020 - Inspection Record Modification Eligibility

**Rule Statement**

Inspection records may only be modified by
authorised users while the applicable record
and inspection states permit modification.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Record, User
- **Requirement References:** FR-INS-002,
  FR-IAM-009
- **User Story References:** US-INS-004
- **Related Business Rules:** BR-INS-031

**Conditions**

- The record must exist.
- The actor must possess modification authority.
- The inspection must possess an eligible state.
- Modified information must satisfy applicable
  validation requirements.
- Required historical information must remain
  preserved.

Ordinary record modification is proposed to
be permitted while an inspection is In Progress.

**Exceptions**

Completed inspection records may receive
approved attributable corrections or addenda.

**Violation Handling**

Reject unauthorised or invalid record modification.

**Verification Criteria**

- Eligible records can be modified.
- Unauthorised users cannot modify records.
- Completed records cannot be silently overwritten.
- Failed modifications preserve valid information.

## 7. Property Condition Documentation

### BR-INS-021 - Inspection Observation Validity

**Rule Statement**

Every inspection condition observation must
contain sufficient valid information to identify
the observed condition and its applicable
property context.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Record,
  Condition Observation
- **Requirement References:** FR-INS-003,
  DR-VAL-001
- **User Story References:** US-INS-005

**Conditions**

An observation must identify:

- Its originating inspection record.
- The observed property area, component or item.
- Applicable condition classification.
- Responsible recording actor.
- Observation timestamp.

Supporting information may include:

- Descriptive notes.
- Observed damage.
- Relevant measurements.
- Supporting evidence.
- Associated inspection findings.

Observation information must remain consistent
with the inspection's resource scope.

**Exceptions**

A general property observation may omit a
specific room or component where appropriate.

**Violation Handling**

Reject incomplete or inconsistent observations.

**Verification Criteria**

- Valid observations can be recorded.
- Observations identify their originating record.
- Observations concerning unrelated properties
  are rejected.

### BR-INS-022 - Inspection Condition Classification

**Rule Statement**

Inspection condition observations must use
supported and consistently interpreted
condition classifications.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Condition Observation,
  Condition Classification
- **Requirement References:** FR-INS-003
- **User Story References:** US-INS-005

**Conditions**

The proposed condition classifications are:

| Classification | Description                                                         |
|----------------|---------------------------------------------------------------------|
| Excellent      | Observed condition shows no material deterioration.                 |
| Good           | Observed condition remains satisfactory with limited deterioration. |
| Fair           | Observed condition shows noticeable deterioration.                  |
| Poor           | Observed condition shows significant deterioration or damage.       |
| Unknown        | A reliable condition assessment could not be established.           |
| Not Applicable | The condition assessment does not apply to the observed item.       |

Unknown and Not Applicable must remain
distinguishable.

An unassessed item must not automatically
receive a satisfactory condition classification.

Condition classifications must remain consistent
with the Property and Portfolio Management
specification.

**Exceptions**

Additional classifications may be introduced
through approved specification changes.

**Violation Handling**

Reject unsupported condition classifications.

**Verification Criteria**

- Supported classifications can be recorded.
- Unsupported classifications are rejected.
- Unknown conditions are not represented as Good.
- Not Applicable remains distinguishable from
  missing information.

### BR-INS-023 - Inspection Condition Temporal Context

**Rule Statement**

Inspection condition observations must represent
conditions observed at an identifiable point
or period in time.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Condition Observation,
  Inspection Record
- **Requirement References:** FR-INS-003,
  DR-STO-004
- **User Story References:** US-INS-005,
  US-INS-008

**Conditions**

- Observation timestamps must remain identifiable.
- Observation time and recording time must remain
  distinguishable where they differ.
- Retrospective observations must identify their
  applicable historical context.
- Later observations must not silently replace
  earlier historical observations.

**Exceptions**

An exact observation time may be unknown where
an approved historical recording policy permits
less precise temporal information.

Unknown precision must not be represented as
an exact confirmed timestamp.

**Violation Handling**

Reject misleading or inconsistent temporal
information.

**Verification Criteria**

- Observations retain their historical context.
- Later observations preserve earlier observations.
- Retrospective recording remains distinguishable
  from contemporaneous recording.

### BR-INS-024 - Inspection Condition Independence

**Rule Statement**

Inspection condition observations must remain
distinguishable from the authoritative current
condition of a property or rental unit.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Condition Observation,
  Property, Rental Unit
- **Requirement References:** FR-INS-003,
  FR-PRP-009
- **User Story References:** US-INS-005
- **Related Business Rules:** BR-GLB-036,
  BR-GLB-037

**Conditions**

- An observation represents an inspection-specific
  assessment.
- A historical observation must not automatically
  be represented as a current condition.
- A component-level observation must not
  independently determine the overall property
  condition.
- Inspection completion must not automatically
  overwrite authoritative property condition
  information.
- Current condition updates must follow an
  explicitly approved derivation or authorised
  modification policy.

**Exceptions**

An approved property condition derivation
policy may use eligible inspection observations
as authoritative inputs.

**Violation Handling**

Prevent unsupported current condition changes.

**Verification Criteria**

- Historical observations remain independently
  retrievable.
- Completing an inspection does not silently
  overwrite current property conditions.
- Current condition derivation follows the
  approved policy.

## 8. Inspection Evidence

### BR-INS-025 - Inspection Evidence Association

**Rule Statement**

Every inspection evidence item must be associated
with a valid inspection record and, where
applicable, an eligible observation or finding.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Evidence,
  Inspection Record, Condition Observation,
  Inspection Finding
- **Requirement References:** FR-INS-003,
  DR-INT-002
- **User Story References:** US-INS-006

**Conditions**

- Every evidence item must reference an inspection
  record.
- Observation-specific evidence must reference
  an observation belonging to that record.
- Finding-specific evidence must reference a
  finding belonging to that inspection.
- Evidence associations must remain within the
  same agency.
- General inspection evidence may exist without
  a specific observation or finding.

**Exceptions**

None outside approved historical migration
or correction procedures.

**Violation Handling**

Reject invalid or cross-organisational evidence
associations.

**Verification Criteria**

- Evidence can be associated with eligible records.
- Evidence cannot reference unrelated observations.
- Cross-agency evidence associations are rejected.

### BR-INS-026 - Inspection Evidence Validity

**Rule Statement**

Inspection evidence must satisfy applicable
content, metadata and file handling requirements.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Evidence,
  Document
- **Requirement References:** FR-INS-003,
  DR-STO-002, NFR-SEC-006
- **User Story References:** US-INS-006

**Conditions**

Supported evidence may include:

- Property photographs.
- Inspection documents.
- Supporting condition reports.
- Other explicitly supported file types.

Evidence metadata must identify applicable:

- Evidence identity.
- Originating inspection record.
- Uploading actor.
- Upload timestamp.
- File classification.
- Original filename.
- Content type.
- Capture timestamp, where reliably available.

File types, file sizes and upload limits must
follow approved document handling policies.

An uploaded file must not be treated as verified
or authentic solely because it has been accepted
by EstateCore.

**Exceptions**

Unsupported evidence formats may be introduced
through approved specification changes.

**Violation Handling**

Reject invalid or unsafe evidence submissions.

**Verification Criteria**

- Supported evidence can be uploaded.
- Unsupported files are rejected.
- Evidence metadata remains attributable.
- Upload acceptance does not establish evidence
  authenticity.

### BR-INS-027 - Inspection Evidence Access

**Rule Statement**

Inspection evidence may only be retrieved by
users possessing applicable evidence access
permissions.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Evidence,
  User, Inspection Record
- **Requirement References:** FR-INS-003,
  FR-IAM-009, NFR-PRV-002
- **User Story References:** US-INS-006,
  US-INS-008
- **Related Business Rules:** BR-GLB-010,
  BR-GLB-035

**Conditions**

Evidence access must evaluate:

- User account eligibility.
- Agency account eligibility.
- Effective permissions.
- Applicable stakeholder relationships.
- Inspection resource scope.
- Evidence sensitivity.
- Applicable disclosure restrictions.

Access to an inspection summary must not
automatically establish access to every
associated evidence item.

Direct file retrieval must enforce the same
applicable access restrictions as ordinary
inspection evidence retrieval.

**Exceptions**

Approved legal disclosure or preservation
procedures may establish additional access
conditions.

**Violation Handling**

Deny unauthorised evidence retrieval.

**Verification Criteria**

- Authorised users can retrieve permitted evidence.
- Unrelated stakeholders cannot retrieve evidence.
- Direct file references do not bypass access
  restrictions.
- Confidential evidence remains protected.

### BR-INS-028 - Inspection Evidence Historical Preservation

**Rule Statement**

Inspection evidence must remain historically
traceable throughout its applicable retention
period.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Evidence,
  Evidence Revision
- **Requirement References:** FR-INS-003,
  DR-RET-002, DR-AUD-002
- **User Story References:** US-INS-006,
  US-INS-008

**Conditions**

- Evidence must retain its originating inspection
  association.
- Evidence replacement must not silently overwrite
  protected historical evidence.
- Completed inspection evidence must remain
  protected against ordinary modification.
- Corrections and replacements must remain
  attributable.
- Evidence disposal must follow approved
  retention and privacy requirements.

**Exceptions**

Approved privacy correction, security quarantine
and retention procedures may restrict or remove
evidence where explicitly permitted.

**Violation Handling**

Prevent unauthorised evidence modification or
disposal.

**Verification Criteria**

- Historical evidence remains identifiable.
- Evidence replacements remain traceable.
- Completed inspection evidence cannot be
  ordinarily overwritten.
- Approved disposal remains accountable.

## 9. Inspection Completion

### BR-INS-029 - Inspection Completion Eligibility

**Rule Statement**

An inspection may only be completed through
an authorised operation when all applicable
inspection completion conditions are satisfied.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Record
- **Requirement References:** FR-INS-002,
  FR-INS-003
- **User Story References:** US-INS-007
- **Related Business Rules:** BR-INS-017,
  BR-INS-019

**Conditions**

- The inspection must possess a completable state.
- The actor must possess completion authority.
- An eligible inspection record must exist.
- Required inspection information must be complete.
- Actual occurrence information must be valid.
- Applicable mandatory observations must be
  recorded.
- Required completion accountability information
  must be established.

Outstanding findings and follow-up actions
must not independently prevent completion
unless an explicitly approved inspection
completion policy requires their resolution.

An inspection may be completed without
identified defects.

**Exceptions**

Approved historical recording procedures may
establish completed inspections through
controlled validation.

**Violation Handling**

Reject completion where applicable conditions
are not satisfied.

**Verification Criteria**

- Eligible inspections can be completed.
- Inspections lacking mandatory records cannot
  be completed.
- Inspections without findings can be completed.
- Completion does not automatically resolve
  outstanding findings.

### BR-INS-030 - Inspection Completion Accountability

**Rule Statement**

Every completed inspection must retain
attributable completion and actual occurrence
information.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Record, Inspection Status History
- **Requirement References:** FR-INS-002,
  DR-AUD-001, DR-AUD-002
- **User Story References:** US-INS-007,
  US-INS-008

**Conditions**

Completion information must identify:

- The completed inspection.
- Actual commencement information.
- Actual conclusion information.
- Responsible inspector.
- Completing actor.
- Completion recording timestamp.
- Applicable completion notes.

Actual inspection conclusion must not precede
actual commencement.

Actual occurrence and administrative completion
recording must remain distinguishable.

**Exceptions**

Approved historical records may contain
explicitly identified temporal precision
limitations.

**Violation Handling**

Reject inconsistent or incomplete completion
information.

**Verification Criteria**

- Completed inspections retain completion
  accountability information.
- Invalid actual occurrence periods are rejected.
- Scheduled and actual occurrence information
  remain distinguishable.

### BR-INS-031 - Completed Inspection Record Protection

**Rule Statement**

Completed inspection records must be protected
against ordinary modification that would
silently alter their historical meaning.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Record,
  Condition Observation, Inspection Evidence
- **Requirement References:** FR-INS-002,
  FR-INS-003, DR-RET-002
- **User Story References:** US-INS-007,
  US-INS-008

**Conditions**

After completion:

- Original inspection observations must remain
  historically identifiable.
- Original evidence associations must remain
  historically identifiable.
- Actual occurrence information must not be
  silently overwritten.
- Corrections must identify their responsible
  actor, reason and recording timestamp.
- Later findings and follow-up activity must
  remain distinguishable from original inspection
  observations.

**Exceptions**

Approved correction, addendum, privacy and
retention procedures may modify or supplement
information where explicitly permitted.

**Violation Handling**

Reject unsupported modification of completed
inspection records.

**Verification Criteria**

- Completed records cannot be ordinarily edited.
- Approved corrections remain attributable.
- Subsequent follow-up activity does not alter
  original inspection observations.

## 10. Inspection Findings

### BR-INS-032 - Inspection Finding Association

**Rule Statement**

Every inspection finding must be associated
with a valid inspection record.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Finding,
  Inspection Record, Condition Observation
- **Requirement References:** FR-INS-004,
  DR-INT-002
- **User Story References:** US-INS-009

**Conditions**

- Every finding must reference one originating
  inspection record.
- A finding may reference an applicable condition
  observation.
- Associated observations must belong to the
  originating inspection record.
- Findings must remain within the inspection's
  organisational scope.
- An inspection may possess zero or more findings.

**Exceptions**

A general finding may exist without a specific
condition observation.

**Violation Handling**

Reject invalid finding associations.

**Verification Criteria**

- Multiple findings can be recorded for an
  inspection.
- Findings cannot reference unrelated observations.
- Cross-agency finding associations are rejected.

### BR-INS-033 - Inspection Finding Information Validity

**Rule Statement**

Every inspection finding must contain sufficient
valid information to identify the observed
concern and its operational significance.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Finding
- **Requirement References:** FR-INS-004,
  DR-VAL-001
- **User Story References:** US-INS-009

**Conditions**

Required finding information must include:

- Finding identity.
- Originating inspection record.
- Meaningful title or description.
- Finding classification.
- Assessed severity.
- Responsible recording actor.
- Recording timestamp.
- Initial lifecycle state.

Optional information may include:

- Associated condition observation.
- Supporting evidence.
- Recommended action.
- Relevant maintenance request associations.

**Exceptions**

None for mandatory finding information.

**Violation Handling**

Reject incomplete or invalid findings.

**Verification Criteria**

- Valid findings can be recorded.
- Empty mandatory descriptions are rejected.
- Finding accountability information is retained.

### BR-INS-034 - Inspection Finding Classification

**Rule Statement**

Every inspection finding must possess a
supported finding classification.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Finding,
  Finding Classification
- **Requirement References:** FR-INS-004
- **User Story References:** US-INS-009

**Conditions**

The proposed classifications are:

| Classification     | Description                                        |
|--------------------|----------------------------------------------------|
| Damage             | Observed physical damage.                          |
| Deterioration      | Observed degradation or wear.                      |
| Maintenance        | Condition requiring maintenance assessment.        |
| Safety Concern     | Observed condition requiring safety assessment.    |
| Cleanliness        | Observed cleanliness-related concern.              |
| Compliance Concern | Potential concern requiring compliance assessment. |
| Other              | Other relevant inspection findings.                |

Classification must not independently establish:

- Tenant liability.
- Contractor responsibility.
- Financial liability.
- Regulatory non-compliance.
- A legally determined breach.

**Exceptions**

Additional classifications may be introduced
through approved specification changes.

**Violation Handling**

Reject unsupported classifications and
unsupported liability conclusions.

**Verification Criteria**

- Supported classifications can be assigned.
- Unsupported classifications are rejected.
- Classification does not automatically
  establish financial or legal liability.

### BR-INS-035 - Inspection Finding Severity

**Rule Statement**

Every inspection finding must possess a
supported severity reflecting its assessed
condition and potential operational impact.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Finding,
  Finding Severity
- **Requirement References:** FR-INS-004
- **User Story References:** US-INS-009

**Conditions**

The proposed severity classifications are:

| Severity | Description                                                              |
|----------|--------------------------------------------------------------------------|
| Low      | Minor concern with limited observed impact.                              |
| Medium   | Meaningful concern requiring assessment or follow-up.                    |
| High     | Significant concern requiring prioritised attention.                     |
| Critical | Potentially severe concern requiring immediate assessment or escalation. |

Severity assessment may consider:

- Observed condition.
- Potential safety implications.
- Potential property damage.
- Operational impact.
- Urgency of further assessment.

Finding severity must remain distinguishable
from maintenance request priority.

A Critical classification does not replace
appropriate emergency response procedures.

**Exceptions**

Additional severity classifications may be
introduced through approved specification
changes.

**Violation Handling**

Reject unsupported severity values.

**Verification Criteria**

- Supported severity values can be recorded.
- Severity changes remain attributable.
- Finding severity does not automatically
  establish maintenance priority.

### BR-INS-036 - Inspection Finding Lifecycle

**Rule Statement**

Inspection findings must possess independently
managed and valid lifecycle states.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Finding,
  Finding Status History
- **Requirement References:** FR-INS-004
- **User Story References:** US-INS-009
- **Related Business Rules:** BR-GLB-025

**Conditions**

The proposed finding lifecycle states are:

| State        | Description                                                                  |
|--------------|------------------------------------------------------------------------------|
| Open         | The finding has been recorded and requires assessment or action.             |
| Under Review | The finding is undergoing assessment or resolution activity.                 |
| Resolved     | An authorised resolution outcome has been recorded.                          |
| Dismissed    | An authorised assessment has established that further action is unnecessary. |

Finding lifecycle transitions must remain
independent of inspection lifecycle transitions.

Permitted transitions are defined in
Section 13.2.

**Exceptions**

None outside approved lifecycle operations.

**Violation Handling**

Reject unsupported finding lifecycle transitions.

**Verification Criteria**

- New findings begin in an approved initial state.
- Valid transitions succeed.
- Invalid transitions are rejected.
- Inspection completion does not automatically
  resolve findings.

### BR-INS-037 - Inspection Finding Resolution Eligibility

**Rule Statement**

An inspection finding may only be resolved or
dismissed through an authorised operation
that records an applicable assessment outcome.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Finding,
  Finding Resolution
- **Requirement References:** FR-INS-004
- **User Story References:** US-INS-009

**Conditions**

- The finding must possess an eligible state.
- The actor must possess applicable authority.
- A meaningful resolution or dismissal reason
  must be supplied.
- Required supporting information must be
  recorded.
- The responsible actor and timestamp must
  remain identifiable.

Associated unresolved actions must be evaluated
according to the approved finding resolution
policy.

Resolution must not falsely establish that
physical repairs or corrective work have occurred.

**Exceptions**

An authorised dismissal may establish that
corrective work is unnecessary.

**Violation Handling**

Reject invalid or unsupported finding resolution.

**Verification Criteria**

- Eligible findings can be resolved.
- Eligible findings can be dismissed.
- Resolution without required information is
  rejected.
- Historical resolution outcomes remain
  attributable.

### BR-INS-038 - Inspection Finding Maintenance Association

**Rule Statement**

Inspection findings may only be associated
with valid and organisationally consistent
maintenance requests.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Finding,
  Maintenance Request
- **Requirement References:** FR-INS-004,
  FR-MNT-001, DR-INT-004
- **User Story References:** US-INS-010

**Conditions**

- The originating finding must exist.
- The associated maintenance request must exist
  or be created through an authorised operation.
- Both records must belong to the same agency.
- Associated property and rental unit information
  must remain compatible.
- Duplicate equivalent associations must be
  prevented.
- Historical associations must remain traceable.

The proposed association model permits:

- A finding to reference multiple related
  maintenance requests.
- A maintenance request to address multiple
  related findings.

**Exceptions**

Property-wide maintenance requests may address
compatible unit-specific findings where the
approved resource association policy permits it.

**Violation Handling**

Reject invalid or inconsistent maintenance
associations.

**Verification Criteria**

- Valid findings can be associated with maintenance
  requests.
- Unrelated property associations are rejected.
- Cross-agency associations are rejected.
- Duplicate equivalent associations are prevented.

### BR-INS-039 - Inspection Finding Maintenance Independence

**Rule Statement**

Inspection findings and maintenance requests
must retain independently governed operational
lifecycles.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Finding,
  Maintenance Request, Work Order
- **Requirement References:** FR-INS-004,
  FR-MNT-008
- **User Story References:** US-INS-010
- **Related Business Rules:** BR-GLB-036

**Conditions**

Recording a finding must not automatically:

- Create a maintenance request.
- Assign a contractor.
- Create a work order.
- Establish maintenance priority.
- Establish a financial obligation.

Completing a maintenance request must not
automatically establish that every associated
inspection finding has been satisfactorily
resolved.

An authorised workflow may initiate a
maintenance request from a finding, provided
all applicable maintenance business rules
remain satisfied.

**Exceptions**

Approved automation may initiate explicitly
defined operations without bypassing their
domain validation requirements.

**Violation Handling**

Prevent unsupported cross-domain lifecycle
changes.

**Verification Criteria**

- Findings can exist without maintenance requests.
- Maintenance requests can exist independently
  of inspection findings.
- Maintenance completion does not silently
  resolve inspection findings.
- Generated maintenance requests satisfy
  maintenance business rules.

## 11. Inspection Follow-Up Actions

### BR-INS-040 - Inspection Follow-Up Action Association

**Rule Statement**

Every inspection follow-up action must be
associated with a valid inspection record
and, where applicable, an eligible finding.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Follow-Up
  Action, Inspection Record, Inspection Finding
- **Requirement References:** FR-INS-005,
  DR-INT-002
- **User Story References:** US-INS-011

**Conditions**

- Every action must reference an originating
  inspection record.
- A finding-specific action must reference a
  finding belonging to that inspection.
- All associations must remain organisationally
  consistent.
- An inspection may possess multiple actions.
- A finding may possess multiple related actions.

**Exceptions**

General inspection follow-up actions may exist
without a specific finding.

**Violation Handling**

Reject invalid follow-up action associations.

**Verification Criteria**

- Multiple actions can be associated with an
  inspection.
- Finding-specific actions reference eligible
  findings.
- Cross-agency associations are rejected.

### BR-INS-041 - Inspection Follow-Up Action Validity

**Rule Statement**

Every inspection follow-up action must contain
sufficient valid information to identify its
required operational outcome.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Follow-Up
  Action
- **Requirement References:** FR-INS-005,
  DR-VAL-001
- **User Story References:** US-INS-011

**Conditions**

Required action information must include:

- Unique action identity.
- Originating inspection record.
- Meaningful action title or description.
- Originating actor.
- Creation timestamp.
- Initial lifecycle state.

Optional information may include:

- Associated finding.
- Responsible user.
- Due date.
- Supporting evidence.
- Completion instructions.

**Exceptions**

An action may remain unassigned or without a
due date where the approved policy permits it.

**Violation Handling**

Reject incomplete or invalid action information.

**Verification Criteria**

- Valid actions can be created.
- Empty mandatory descriptions are rejected.
- Required accountability information remains
  identifiable.

### BR-INS-042 - Inspection Follow-Up Responsibility

**Rule Statement**

Inspection follow-up actions may only be
assigned to eligible and appropriately
authorised responsible users.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Follow-Up
  Action, User, Action Assignment
- **Requirement References:** FR-INS-005,
  FR-IAM-009
- **User Story References:** US-INS-011,
  US-INS-012

**Conditions**

The proposed responsibility model permits
zero or one active responsible agency user
per action.

- The responsible user must possess an eligible
  agency membership.
- The user must possess applicable resource
  access.
- Assignment must not independently establish
  unrestricted inspection access.
- Reassignment must preserve historical
  responsibility information.
- Loss of eligibility must prevent further
  unauthorised action handling.

Contractor work must ordinarily be coordinated
through maintenance requests and work orders
rather than direct inspection action assignment.

**Exceptions**

Additional stakeholder assignment capabilities
may be introduced through approved scope changes.

**Violation Handling**

Reject ineligible or unauthorised assignments.

**Verification Criteria**

- Eligible agency users can receive assignments.
- Cross-agency assignments are rejected.
- Reassignment preserves historical responsibility.
- Revoked users cannot continue unauthorised
  action handling.

### BR-INS-043 - Inspection Follow-Up Deadline Validity

**Rule Statement**

Inspection follow-up deadlines must possess
valid and consistently interpreted temporal
information.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Follow-Up
  Action
- **Requirement References:** FR-INS-005,
  DR-STO-004
- **User Story References:** US-INS-011,
  US-INS-012

**Conditions**

- Due dates must use the approved business
  date convention.
- Ordinary newly established due dates must
  not precede the action's creation business
  date.
- Deadline changes must remain attributable.
- Missing deadlines must remain distinguishable
  from overdue deadlines.
- Deadline changes must not silently alter
  historical overdue assessments.

**Exceptions**

Approved retrospective recording may establish
historical actions with past due dates.

**Violation Handling**

Reject invalid deadline information.

**Verification Criteria**

- Valid deadlines can be established.
- Invalid ordinary historical deadlines are
  rejected.
- Actions without deadlines remain distinguishable.
- Deadline changes remain historically traceable.

### BR-INS-044 - Inspection Follow-Up Lifecycle

**Rule Statement**

Inspection follow-up actions must possess
valid and independently governed lifecycle
states.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Follow-Up
  Action, Action Status History
- **Requirement References:** FR-INS-005
- **User Story References:** US-INS-012

**Conditions**

The proposed action lifecycle states are:

| State       | Description                                             |
|-------------|---------------------------------------------------------|
| Pending     | The action has been established but has not commenced.  |
| In Progress | The required activity is underway.                      |
| Completed   | An authorised completion outcome has been recorded.     |
| Cancelled   | The action is no longer required or has been abandoned. |

Permitted transitions are defined in
Section 13.3.

Overdue must remain a derived temporal
classification rather than an independently
managed lifecycle state.

**Exceptions**

None outside approved lifecycle operations.

**Violation Handling**

Reject unsupported action lifecycle transitions.

**Verification Criteria**

- New actions begin as Pending.
- Valid transitions succeed.
- Invalid transitions are rejected.
- Passing a deadline does not automatically
  modify the action lifecycle state.

### BR-INS-045 - Inspection Follow-Up Completion Eligibility

**Rule Statement**

An inspection follow-up action may only be
completed through an authorised operation
that establishes an applicable completion
outcome.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Follow-Up
  Action, Action Completion
- **Requirement References:** FR-INS-005
- **User Story References:** US-INS-012

**Conditions**

- The action must possess a completable state.
- The actor must possess completion authority.
- Required completion information must be
  recorded.
- Applicable supporting evidence must be
  supplied where required.
- The responsible actor and completion timestamp
  must remain identifiable.

Completing an action must not automatically
resolve its associated finding unless an
approved resolution policy establishes that
all required conditions have been satisfied.

**Exceptions**

Approved immediate completion may permit
Pending actions to transition directly to
Completed.

**Violation Handling**

Reject invalid or unsupported action completion.

**Verification Criteria**

- Eligible actions can be completed.
- Completion requires applicable information.
- Cancelled actions cannot be ordinarily
  completed.
- Action completion does not silently resolve
  associated findings.

### BR-INS-046 - Inspection Follow-Up Overdue Derivation

**Rule Statement**

Inspection follow-up overdue classifications
must be derived from authoritative action
deadlines and effective lifecycle states.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Inspection Follow-Up
  Action
- **Requirement References:** FR-INS-005
- **User Story References:** US-INS-012
- **Related Business Rules:** BR-GLB-036,
  BR-GLB-037

**Conditions**

Under the proposed date-based deadline policy:

    Is Overdue =
        Due Date Exists
        AND Current Business Date > Due Date
        AND Status IN (Pending, In Progress)

An action due on the current business date
is not yet overdue.

Completed and Cancelled actions must not
appear as currently overdue.

Historical late completion may be derived
separately from the deadline effective at
completion.

**Exceptions**

An action without a due date must not receive
an overdue classification.

**Violation Handling**

Prevent inconsistent or misleading overdue
classifications.

**Verification Criteria**

- Outstanding actions past their deadlines
  are classified as overdue.
- Actions due today are not yet overdue.
- Completed actions are not currently overdue.
- Actions without deadlines are not overdue.

## 12. Inspection History, Access and Consistency

### BR-INS-047 - Inspection History Preservation

**Rule Statement**

Inspection management must preserve required
historical information throughout applicable
retention periods.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Record, Inspection Finding,
  Inspection Follow-Up Action
- **Requirement References:** FR-INS-002,
  DR-RET-002, DR-AUD-002
- **User Story References:** US-INS-008
- **Related Business Rules:** BR-GLB-026,
  BR-GLB-027

**Conditions**

Required historical information includes:

- Original inspection identity.
- Property and rental unit associations.
- Applicable tenancy associations.
- Scheduling history.
- Responsibility history.
- Lifecycle transitions.
- Condition observations.
- Evidence associations.
- Findings.
- Follow-up actions.
- Maintenance associations.
- Completion information.
- Applicable corrections and addenda.

Changes to associated operational resources
must not silently alter historical inspection
meaning.

**Exceptions**

Approved privacy and retention procedures
may modify or remove information where
explicitly permitted.

**Violation Handling**

Prevent ordinary operations from erasing
required historical inspection information.

**Verification Criteria**

- Completed and cancelled inspections remain
  historically identifiable.
- Historical scheduling information remains
  retrievable.
- Archived resources remain historically
  identifiable.
- Later inspections do not overwrite earlier
  inspection records.

### BR-INS-048 - Inspection Information Access

**Rule Statement**

Inspection information may only be retrieved
by users possessing applicable organisational,
resource-level and information-level access
permissions.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Record, User
- **Requirement References:** FR-INS-001,
  FR-INS-002, FR-IAM-009
- **User Story References:** US-INS-002,
  US-INS-008
- **Related Business Rules:** BR-GLB-002,
  BR-GLB-009, BR-GLB-010

**Conditions**

Inspection access must evaluate:

- Effective user account eligibility.
- Effective agency account eligibility.
- Applicable agency membership.
- Applicable property responsibilities.
- Applicable ownership relationships.
- Applicable tenancy relationships.
- Information sensitivity.
- Field-level disclosure restrictions.

Access to a scheduled inspection must not
automatically establish access to every
associated finding or evidence item.

**Exceptions**

Approved administrative, legal and preservation
procedures may establish separately authorised
access conditions.

**Violation Handling**

Deny unauthorised inspection information access.

**Verification Criteria**

- Authorised agency staff can retrieve permitted
  inspection information.
- Owners can retrieve only eligible property
  inspection information.
- Tenants cannot retrieve unrelated tenancy
  inspection information.
- Cross-agency inspection access is prevented.

### BR-INS-049 - Historical Inspection Access

**Rule Statement**

Historical inspection information must remain
subject to effective access permissions and
approved historical relationship policies.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  User, Property Ownership, Tenancy Association
- **Requirement References:** FR-INS-002,
  FR-IAM-009
- **User Story References:** US-INS-008
- **Related Business Rules:** BR-IAM-039,
  BR-GLB-027

**Conditions**

- Historical association does not independently
  establish permanent inspection access.
- Former tenants must not automatically receive
  access to subsequent tenancy inspections.
- Former property owners must not automatically
  receive unrestricted subsequent inspection
  information.
- Current stakeholders must not automatically
  receive confidential historical information
  concerning unrelated stakeholders.
- Historical access must follow an explicitly
  approved disclosure policy.

**Exceptions**

Approved historical record access, legal
disclosure and personal information access
procedures may establish additional eligibility.

**Violation Handling**

Deny unsupported historical inspection access.

**Verification Criteria**

- Historical inspection access remains authorised.
- Former tenants cannot retrieve unrelated
  subsequent inspections.
- Current ownership does not automatically
  expose confidential historical tenant evidence.

### BR-INS-050 - Inspection Record Retention and Disposal

**Rule Statement**

Inspection records and associated evidence
must be retained and disposed of according
to approved retention, privacy and historical
preservation policies.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Record, Inspection Evidence
- **Requirement References:** FR-INS-002,
  DR-RET-001, DR-RET-003, NFR-PRV-005
- **User Story References:** US-INS-008
- **Related Business Rules:** BR-GLB-031,
  BR-GLB-032

**Conditions**

- Retention periods must be explicitly defined.
- Records subject to preservation obligations
  must not be prematurely disposed of.
- Inspection completion must not establish
  immediate disposal eligibility.
- Property archival must not automatically
  delete historical inspections.
- Evidence disposal must remain consistent
  with applicable record references.
- Disposal must remain appropriately authorised
  and accountable.

**Exceptions**

Approved legal preservation obligations may
suspend ordinary disposal eligibility.

**Violation Handling**

Reject unauthorised or premature disposal.

**Verification Criteria**

- Required inspection records remain retained.
- Property archival preserves inspection history.
- Premature disposal is prevented.
- Approved disposal remains accountable.

### BR-INS-051 - Inspection Administrative Accountability

**Rule Statement**

Designated significant inspection operations
must establish attributable historical
activity information.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Finding, Inspection Follow-Up Action,
  Audit Event
- **Requirement References:** FR-INS-002,
  DR-AUD-001, DR-AUD-002
- **User Story References:** US-INS-003,
  US-INS-007, US-INS-008, US-INS-009,
  US-INS-012
- **Related Business Rules:** BR-GLB-033,
  BR-GLB-034

**Conditions**

Significant operations include applicable:

- Inspection scheduling.
- Inspection rescheduling.
- Inspection cancellation.
- Responsibility assignment.
- Inspection commencement.
- Inspection completion.
- Completed record correction.
- Evidence replacement or disposal.
- Finding resolution or dismissal.
- Maintenance association changes.
- Follow-up action completion or cancellation.

Activity information must identify the
responsible actor, affected resource,
operation, timestamp and applicable outcome.

**Exceptions**

Routine draft observation modifications may
follow a separately approved audit coverage
policy.

**Violation Handling**

Prevent designated successful operations from
becoming effective without required
accountability information.

**Verification Criteria**

- Significant operations establish required
  historical activity information.
- Failed operations do not establish misleading
  success records.
- Historical activity information remains
  protected.

### BR-INS-052 - Inspection Operation Atomicity

**Rule Statement**

Inspection operations affecting multiple
dependent business records must complete
atomically wherever partial completion would
establish inconsistent business information.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Record, Inspection Finding,
  Inspection Follow-Up Action
- **Requirement References:** NFR-REL-001
- **User Story References:** US-INS-003,
  US-INS-007, US-INS-010, US-INS-012
- **Related Business Rules:** BR-GLB-021

**Conditions**

Applicable atomic operations include:

- Rescheduling and required scheduling history.
- Cancellation and required cancellation history.
- Inspection completion and completion history.
- Finding resolution and required resolution
  information.
- Maintenance request creation and required
  originating finding association.
- Follow-up completion and required completion
  information.

External file storage and notification delivery
may require separate consistency and recovery
procedures.

A database rollback must not be assumed to
automatically reverse external file storage
operations.

**Exceptions**

Independent external delivery and cleanup
operations may occur separately where business
integrity remains preserved.

**Violation Handling**

Prevent incomplete or inconsistent inspection
operations from becoming authoritative.

**Verification Criteria**

- Failed rescheduling preserves previous valid
  scheduling information.
- Failed completion does not establish a
  completed inspection.
- Failed maintenance creation does not leave
  invalid finding associations.
- External storage failures do not expose
  incomplete evidence as successfully available.

### BR-INS-053 - Concurrent Inspection Operation Consistency

**Rule Statement**

Concurrent inspection operations must preserve
applicable scheduling, lifecycle, association
and historical integrity constraints.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Record, Inspection Finding,
  Inspection Follow-Up Action
- **Requirement References:** NFR-REL-002
- **User Story References:** US-INS-001,
  US-INS-003, US-INS-007, US-INS-010,
  US-INS-012
- **Related Business Rules:** BR-GLB-022

**Conditions**

Consistency must be preserved during concurrent:

- Inspection scheduling.
- Inspection rescheduling.
- Inspection cancellation and commencement.
- Inspection completion and record modification.
- Inspection completion and evidence attachment.
- Finding resolution and action creation.
- Equivalent maintenance associations.
- Follow-up action completion and cancellation.
- Property archival and inspection scheduling.

Conflicting operations must not silently
overwrite protected changes.

**Exceptions**

None.

**Violation Handling**

Reject or safely resolve conflicting operations.

**Verification Criteria**

- Concurrent operations preserve valid lifecycle
  states.
- Prohibited scheduling conflicts are prevented.
- Completed inspection records cannot receive
  unauthorised concurrent modifications.
- Duplicate equivalent associations are prevented.

### BR-INS-054 - Duplicate Inspection Operation Prevention

**Rule Statement**

Repeated execution of the same identifiable
inspection operation must not establish duplicate
unintended business consequences.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Inspection,
  Inspection Operation, Inspection Finding,
  Inspection Follow-Up Action
- **Requirement References:** NFR-REL-003
- **User Story References:** US-INS-001,
  US-INS-003, US-INS-007, US-INS-010,
  US-INS-012
- **Related Business Rules:** BR-GLB-023

**Conditions**

Duplicate-operation prevention applies to
applicable:

- Inspection creation.
- Inspection rescheduling.
- Inspection cancellation.
- Inspection completion.
- Maintenance request creation from findings.
- Maintenance association creation.
- Follow-up action creation.
- Follow-up action completion.

Distinct legitimate inspections must not be
treated as duplicates solely because they
concern the same property.

**Exceptions**

Separate authorised operations may establish
independent inspection records or follow-up
actions.

**Violation Handling**

Return the existing logical operation result
or reject conflicting operation identity reuse.

**Verification Criteria**

- Retried inspection creation does not establish
  unintended duplicate inspections.
- Retried completion does not establish
  duplicate effective transitions.
- Retried maintenance creation does not
  establish unintended duplicate requests.
- Distinct legitimate inspections remain
  independently recordable.

## 13. Lifecycle Specifications

### 13.1 Inspection Lifecycle

The proposed inspection lifecycle is:

```mermaid
stateDiagram-v2
    [*] --> Scheduled

    Scheduled --> Scheduled: Reschedule
    Scheduled --> InProgress: Commence
    Scheduled --> Cancelled: Cancel

    InProgress --> Completed: Complete
    InProgress --> Cancelled: Abandon

    Completed --> [*]
    Cancelled --> [*]
```

| Current State | Operation  | Resulting State | Preconditions                                         |
|---------------|------------|-----------------|-------------------------------------------------------|
| None          | Schedule   | Scheduled       | Valid resources, scheduling information and authority |
| Scheduled     | Reschedule | Scheduled       | Valid replacement period and authority                |
| Scheduled     | Commence   | In Progress     | Eligible resources and commencement information       |
| Scheduled     | Cancel     | Cancelled       | Valid reason and authority                            |
| In Progress   | Complete   | Completed       | Applicable completion requirements satisfied          |
| In Progress   | Abandon    | Cancelled       | Explicit authority and valid abandonment reason       |

Completed and Cancelled inspections are proposed
terminal lifecycle states.

Corrections and addenda do not independently
reopen completed inspections.

A replacement appointment following cancellation
must ordinarily establish a new inspection.

### 13.2 Inspection Finding Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open

    Open --> UnderReview: Assess
    Open --> Dismissed: Dismiss

    UnderReview --> Resolved: Resolve
    UnderReview --> Dismissed: Dismiss

    Resolved --> UnderReview: Reopen
    Dismissed --> UnderReview: Reopen
```

| Current State | Operation        | Resulting State | Preconditions                         |
|---------------|------------------|-----------------|---------------------------------------|
| None          | Record finding   | Open            | Valid finding information             |
| Open          | Begin assessment | Under Review    | Authorised assessment                 |
| Open          | Dismiss          | Dismissed       | Valid dismissal reason                |
| Under Review  | Resolve          | Resolved        | Applicable resolution conditions      |
| Under Review  | Dismiss          | Dismissed       | Valid dismissal reason                |
| Resolved      | Reopen           | Under Review    | Authorised reopening and valid reason |
| Dismissed     | Reopen           | Under Review    | Authorised reopening and valid reason |

Reopening must preserve previous resolution
or dismissal information.

### 13.3 Inspection Follow-Up Action Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending

    Pending --> InProgress: Commence
    Pending --> Completed: Immediate completion
    Pending --> Cancelled: Cancel

    InProgress --> Completed: Complete
    InProgress --> Cancelled: Cancel

    Completed --> [*]
    Cancelled --> [*]
```

| Current State | Operation     | Resulting State | Preconditions                                   |
|---------------|---------------|-----------------|-------------------------------------------------|
| None          | Create action | Pending         | Valid action information                        |
| Pending       | Commence      | In Progress     | Authorised action handling                      |
| Pending       | Complete      | Completed       | Approved immediate completion and valid outcome |
| Pending       | Cancel        | Cancelled       | Valid cancellation reason                       |
| In Progress   | Complete      | Completed       | Applicable completion requirements              |
| In Progress   | Cancel        | Cancelled       | Valid cancellation reason                       |

Completed and Cancelled actions are proposed
terminal states.

Further required work may establish a new
follow-up action.

### 13.4 Lifecycle Independence

Inspection management must distinguish:

- Inspection lifecycle state.
- Finding lifecycle state.
- Follow-up action lifecycle state.
- Maintenance request lifecycle state.
- Work order lifecycle state.
- Property condition classification.
- Follow-up deadline classification.

The following consequences must not be inferred:

- Inspection completion does not resolve findings.
- Finding resolution does not complete inspections.
- Action completion does not complete inspections.
- Maintenance completion does not automatically
  resolve findings.
- Inspection cancellation does not cancel
  independently established maintenance requests.
- Passing an inspection appointment does not
  establish inspection completion.
- Passing a follow-up deadline does not establish
  a lifecycle transition.

## 14. Conceptual Domain Relationships

### 14.1 Inspection Domain Relationships

The following diagram represents proposed
conceptual business relationships rather than
a final database schema.

```mermaid
erDiagram
    AGENCY ||--o{ INSPECTION : owns

    PROPERTY ||--o{ INSPECTION : concerns
    RENTAL_UNIT o|--o{ INSPECTION : specifies
    TENANCY o|--o{ INSPECTION : contextualises

    INSPECTION ||--o| INSPECTION_RECORD : produces
    INSPECTION ||--o{ SCHEDULE_HISTORY : retains
    INSPECTION ||--o{ STATUS_HISTORY : retains
    INSPECTION ||--o{ INSPECTION_ASSIGNMENT : retains

    INSPECTION_RECORD ||--o{ CONDITION_OBSERVATION : contains
    INSPECTION_RECORD ||--o{ INSPECTION_EVIDENCE : contains
    INSPECTION_RECORD ||--o{ INSPECTION_FINDING : contains
    INSPECTION_RECORD ||--o{ FOLLOW_UP_ACTION : contains

    CONDITION_OBSERVATION o|--o{ INSPECTION_FINDING : supports
    CONDITION_OBSERVATION o|--o{ INSPECTION_EVIDENCE : supports

    INSPECTION_FINDING o|--o{ INSPECTION_EVIDENCE : supports
    INSPECTION_FINDING o|--o{ FOLLOW_UP_ACTION : requires

    INSPECTION_FINDING ||--o{ FINDING_MAINTENANCE_LINK : references
    MAINTENANCE_REQUEST ||--o{ FINDING_MAINTENANCE_LINK : addresses

    USER ||--o{ INSPECTION_ASSIGNMENT : receives
```

### 14.2 Relationship Constraints

| Relationship                               | Proposed Cardinality |
|--------------------------------------------|----------------------|
| Agency to Inspection                       | One-to-many          |
| Property to Inspection                     | One-to-many          |
| Rental Unit to Inspection                  | Optional one-to-many |
| Tenancy to Inspection                      | Optional one-to-many |
| Inspection to Inspection Record            | One-to-zero-or-one   |
| Inspection to Schedule History             | One-to-many          |
| Inspection to Status History               | One-to-many          |
| Inspection to Historical Assignments       | One-to-many          |
| Inspection Record to Condition Observation | One-to-many          |
| Inspection Record to Evidence              | One-to-many          |
| Inspection Record to Finding               | One-to-many          |
| Inspection Record to Follow-Up Action      | One-to-many          |
| Finding to Maintenance Request             | Many-to-many         |
| Finding to Follow-Up Action                | One-to-many          |

Historical assignment cardinality must remain
distinguishable from active assignment
cardinality.

The proposed model permits at most one active
responsible inspector per inspection.

## 15. Inspection Scheduling Policies

### 15.1 Scheduling Conflict Derivation

Two eligible inspection scheduling periods
overlap when:

    Start A < End B
    AND
    Start B < End A

Example:

| Inspection   | Start | End   |
|--------------|-------|-------|
| Inspection A | 09:00 | 10:00 |
| Inspection B | 09:30 | 10:30 |
| Inspection C | 10:00 | 11:00 |

Results:

- Inspection A and Inspection B overlap.
- Inspection A and Inspection C do not overlap.
- Inspection B and Inspection C overlap.

Temporal overlap alone does not necessarily
establish a prohibited business conflict.

The approved conflict policy must also evaluate
responsibility assignments, resource scope
and applicable inspection states.

### 15.2 Proposed Scheduling Conflict Policy

| Conflict                                                           | Proposed Treatment                                   |
|--------------------------------------------------------------------|------------------------------------------------------|
| Same inspector assigned to overlapping active inspections          | Reject                                               |
| Same rental unit has overlapping active inspections                | Reject unless explicitly coordinated                 |
| Different units within the same property                           | Permit unless another conflict exists                |
| Property-wide inspection overlaps a unit inspection                | Evaluate according to coordination policy            |
| Cancelled inspection overlaps a new inspection                     | Permit                                               |
| Completed historical inspection overlaps another historical record | Preserve historical information                      |
| Adjacent inspection periods                                        | Permit unless a travel or preparation policy applies |

Travel time and preparation time constraints
are not currently defined.

### 15.3 Inspection Scheduling and Actual Occurrence

Scheduled and actual inspection information
must remain independently represented.

Example:

| Attribute              | Value |
|------------------------|-------|
| Scheduled commencement | 10:00 |
| Scheduled conclusion   | 11:00 |
| Actual commencement    | 10:15 |
| Actual conclusion      | 10:50 |
| Record completion      | 14:30 |

These values represent distinct business
events and must not be treated as equivalent.

### 15.4 Missed Inspection Appointments

A scheduled inspection whose scheduled period
has elapsed without commencement must not
automatically become Completed.

The proposed missed appointment classification
is:

    Is Missed Appointment =
        Status = Scheduled
        AND Current Timestamp >= Scheduled End

This classification is proposed as a derived
operational indicator rather than an additional
lifecycle state.

An authorised user may subsequently reschedule
or cancel the inspection.

### 15.5 Inspection Entry and Notice Requirements

Inspection scheduling functionality must not
be represented as a complete legal entry
management solution.

Any future jurisdiction-specific implementation
must evaluate applicable:

- Permitted reasons for entry.
- Required notice periods.
- Permitted entry times.
- Inspection frequency restrictions.
- Applicable tenant consent requirements.
- Notice delivery requirements.
- Exceptions and emergency circumstances.

These requirements must be validated against
authoritative jurisdiction-specific sources
before being adopted as enforceable legal
business rules.

## 16. Inspection Condition and Finding Policies

### 16.1 Condition, Finding and Action Independence

The following concepts serve different purposes:

| Concept               | Purpose                                                          |
|-----------------------|------------------------------------------------------------------|
| Condition Observation | Records an observed condition at a particular time.              |
| Inspection Finding    | Identifies a concern requiring assessment or consideration.      |
| Follow-Up Action      | Defines an operational activity arising from an inspection.      |
| Maintenance Request   | Establishes a maintenance concern within the maintenance domain. |
| Work Order            | Establishes authorised maintenance work.                         |

An observation does not necessarily require
a finding.

A finding does not necessarily require
maintenance work.

A follow-up action does not necessarily
require contractor involvement.

### 16.2 Representative Inspection Workflow

```mermaid
flowchart TD
    A[Schedule inspection] --> B[Conduct inspection]
    B --> C[Record condition observations]
    C --> D{Concern identified?}

    D -->|No| E[Complete inspection record]
    D -->|Yes| F[Record inspection finding]

    F --> G{Maintenance required?}

    G -->|Yes| H[Create or associate maintenance request]
    G -->|No| I[Assess other follow-up requirements]

    H --> J[Track maintenance independently]
    I --> K[Create follow-up action if required]

    F --> E

    J --> L[Review resolution evidence]
    K --> L

    L --> M{Finding satisfactorily addressed?}

    M -->|Yes| N[Resolve finding]
    M -->|No| O[Continue assessment]
```

Inspection completion and finding resolution
may occur at different times.

### 16.3 Finding Severity and Maintenance Priority

Finding severity and maintenance priority
must remain independently assessed.

Example:

| Finding                             | Finding Severity | Potential Maintenance Treatment         |
|-------------------------------------|------------------|-----------------------------------------|
| Minor cosmetic deterioration        | Low              | Routine assessment                      |
| Persistent water damage             | High             | Prioritised maintenance assessment      |
| Potential electrical safety concern | Critical         | Immediate appropriate safety assessment |

These examples are illustrative and do not
establish automatic maintenance priority
mappings.

### 16.4 Finding Resolution Policy

The proposed resolution policy requires:

- An authorised resolution assessment.
- Meaningful resolution information.
- Evaluation of applicable outstanding actions.
- Evaluation of associated maintenance outcomes.
- Supporting evidence where required.

The existence of a completed maintenance
request is relevant evidence but is not
independently sufficient to establish that
every associated finding has been resolved.

## 17. Follow-Up Action Policies

### 17.1 Current Overdue Classification

The proposed overdue classification is:

    Is Overdue =
        Due Date Exists
        AND Current Business Date > Due Date
        AND Status IN (Pending, In Progress)

Example evaluation date:

    Current Business Date = 2027-01-15

| Action | Due Date   | Status      | Overdue |
|--------|------------|-------------|---------|
| A      | 2027-01-14 | Pending     | Yes     |
| B      | 2027-01-15 | In Progress | No      |
| C      | 2027-01-20 | Pending     | No      |
| D      | 2027-01-10 | Completed   | No      |
| E      | None       | Pending     | No      |
| F      | 2027-01-10 | Cancelled   | No      |

### 17.2 Historical Completion Classification

Where an action possesses an applicable
deadline at completion:

    Completed Late =
        Completion Business Date > Effective Due Date

Example:

    Due Date = 2027-01-10
    Completion Business Date = 2027-01-12

    Completed Late = True

An action may therefore be:

- Currently Completed.
- Not currently overdue.
- Historically completed late.

These classifications must remain independently
distinguishable.

### 17.3 Follow-Up Progress Derivation

Where inspection follow-up progress is
presented, the proposed calculation is:

    Eligible Actions =
        Pending Actions
        + In Progress Actions
        + Completed Actions

    Completion Percentage =
        Completed Actions / Eligible Actions * 100

Cancelled actions are excluded from the
proposed denominator.

Where no eligible actions exist, completion
percentage must be represented as Not Applicable
rather than automatically returning 100%.

Example:

    Pending Actions = 2
    In Progress Actions = 1
    Completed Actions = 5
    Cancelled Actions = 2

    Eligible Actions = 8

    Completion Percentage = 5 / 8 * 100
                          = 62.5%

This calculation represents follow-up action
completion rather than inspection completion
or property condition.

## 18. Inspection Information Access Policies

### 18.1 Proposed Access Matrix

| Capability                              | Agency Administrator | Property Manager | Property Owner           | Tenant                  | Contractor          |
|-----------------------------------------|----------------------|------------------|--------------------------|-------------------------|---------------------|
| Schedule inspection                     | With permission      | With permission  | No                       | No                      | No                  |
| View scheduled inspections              | Authorised scope     | Authorised scope | Permitted property scope | Permitted tenancy scope | No by default       |
| Reschedule inspection                   | With permission      | With permission  | No                       | No                      | No                  |
| Cancel inspection                       | With permission      | With permission  | No                       | No                      | No                  |
| Record observations                     | With permission      | With permission  | No                       | No                      | No                  |
| Upload inspection evidence              | With permission      | With permission  | No by default            | No by default           | No by default       |
| Complete inspection                     | With permission      | With permission  | No                       | No                      | No                  |
| Manage findings                         | With permission      | With permission  | No                       | No                      | No                  |
| Manage follow-up actions                | With permission      | With permission  | No                       | No                      | No                  |
| View inspection history                 | Authorised scope     | Authorised scope | Permitted information    | Permitted information   | No by default       |
| View associated maintenance information | Authorised scope     | Authorised scope | Permitted information    | Permitted information   | Assigned work scope |

This matrix represents conceptual business
access boundaries.

The final permission matrix must be established
during security design.

### 18.2 Stakeholder Information Restrictions

Property ownership must not independently
establish unrestricted access to:

- Confidential tenant photographs.
- Personal belongings visible in evidence.
- Internal agency notes.
- Unrelated tenancy documentation.
- Confidential stakeholder communications.

Tenancy association must not independently
establish access to:

- Other rental units.
- Unrelated tenancy inspections.
- Confidential owner information.
- Internal agency assessments.
- Unrelated inspection evidence.

Contractor assignment must not independently
establish unrestricted inspection record access.

Contractors should ordinarily receive only
information necessary for their authorised
maintenance responsibilities.

### 18.3 Platform Administrative Access

Platform administrative permissions must not
automatically establish unrestricted inspection
record or evidence access.

Inspection information remains subject to
the Platform Administration and User and
Access Management business rules.

## 19. Historical Preservation Policies

### 19.1 Inspection Record Corrections

The proposed correction policy distinguishes:

| Operation                                              | Treatment                               |
|--------------------------------------------------------|-----------------------------------------|
| Modify an eligible in-progress record                  | Ordinary authorised modification        |
| Correct a completed inspection record                  | Attributable correction or addendum     |
| Replace protected historical evidence                  | Controlled replacement with history     |
| Record a later property observation                    | New observation or inspection           |
| Resolve an existing finding                            | Independent finding lifecycle operation |
| Remove information under approved privacy requirements | Controlled and accountable procedure    |

Historical corrections must not be represented
as new contemporaneous observations.

### 19.2 Property and Tenancy Lifecycle Changes

The following operations must preserve required
inspection history:

- Property archival.
- Rental unit archival.
- Tenancy termination.
- Ownership relationship termination.
- Property manager reassignment.
- Agency membership removal.
- User account suspension.
- Agency account suspension.

Future scheduled inspections affected by these
operations must follow an approved operational
review, cancellation or reassignment policy.

### 19.3 Historical Inspection Retrieval

Historical retrieval must distinguish:

- Scheduled inspection history.
- Completed inspection history.
- Cancelled inspection history.
- Historical condition observations.
- Historical findings.
- Historical follow-up activity.
- Historical maintenance associations.

Current operational summaries must not
silently replace historical inspection
information.

## 20. Requirement Traceability

### 20.1 Functional Requirement Traceability

| Requirement | Business Rule References                                                           |
|-------------|------------------------------------------------------------------------------------|
| FR-INS-001  | BR-INS-001–018, BR-INS-048                                                         |
| FR-INS-002  | BR-INS-017–020, BR-INS-029–031, BR-INS-047–051                                     |
| FR-INS-003  | BR-INS-021–031                                                                     |
| FR-INS-004  | BR-INS-032–039                                                                     |
| FR-INS-005  | BR-INS-040–046                                                                     |
| FR-AGY-009  | BR-INS-002                                                                         |
| FR-IAM-007  | BR-INS-005                                                                         |
| FR-IAM-009  | BR-INS-005, BR-INS-009, BR-INS-020, BR-INS-027, BR-INS-042, BR-INS-048, BR-INS-049 |
| FR-PRP-003  | BR-INS-006                                                                         |
| FR-PRP-009  | BR-INS-024                                                                         |
| FR-MNT-001  | BR-INS-038                                                                         |
| FR-MNT-008  | BR-INS-039                                                                         |
| FR-COM-004  | BR-INS-012                                                                         |

### 20.2 Cross-Cutting Requirement Traceability

| Requirement | Business Rule References                                               |
|-------------|------------------------------------------------------------------------|
| NFR-SEC-006 | BR-INS-026                                                             |
| NFR-PRV-002 | BR-INS-027                                                             |
| NFR-PRV-005 | BR-INS-050                                                             |
| NFR-REL-001 | BR-INS-052                                                             |
| NFR-REL-002 | BR-INS-053                                                             |
| NFR-REL-003 | BR-INS-054                                                             |
| DR-STO-002  | BR-INS-026                                                             |
| DR-STO-004  | BR-INS-008, BR-INS-023, BR-INS-043                                     |
| DR-INT-001  | BR-INS-001                                                             |
| DR-INT-002  | BR-INS-003, BR-INS-025, BR-INS-032, BR-INS-040                         |
| DR-INT-004  | BR-INS-003, BR-INS-006, BR-INS-038                                     |
| DR-ISO-001  | BR-INS-002                                                             |
| DR-VAL-001  | BR-INS-007, BR-INS-021, BR-INS-033, BR-INS-041                         |
| DR-VAL-003  | BR-INS-007                                                             |
| DR-VAL-004  | BR-INS-008                                                             |
| DR-RET-001  | BR-INS-050                                                             |
| DR-RET-002  | BR-INS-028, BR-INS-031, BR-INS-047                                     |
| DR-RET-003  | BR-INS-050                                                             |
| DR-AUD-001  | BR-INS-030, BR-INS-051                                                 |
| DR-AUD-002  | BR-INS-014, BR-INS-016, BR-INS-028, BR-INS-030, BR-INS-047, BR-INS-051 |

### 20.3 User Story Traceability

| User Story | Principal Business Rule References                                 |
|------------|--------------------------------------------------------------------|
| US-INS-001 | BR-INS-001–012, BR-INS-053, BR-INS-054                             |
| US-INS-002 | BR-INS-048                                                         |
| US-INS-003 | BR-INS-008, BR-INS-010–017, BR-INS-051–054                         |
| US-INS-004 | BR-INS-009, BR-INS-017–020                                         |
| US-INS-005 | BR-INS-021–024                                                     |
| US-INS-006 | BR-INS-025–028                                                     |
| US-INS-007 | BR-INS-017, BR-INS-029–031, BR-INS-051–054                         |
| US-INS-008 | BR-INS-014, BR-INS-016, BR-INS-023, BR-INS-027–031, BR-INS-047–051 |
| US-INS-009 | BR-INS-032–037, BR-INS-051                                         |
| US-INS-010 | BR-INS-038, BR-INS-039, BR-INS-052–054                             |
| US-INS-011 | BR-INS-040–043                                                     |
| US-INS-012 | BR-INS-042–046, BR-INS-051–054                                     |

Cross-domain business rules remain applicable
even where they are not repeated in these
traceability tables.

## 21. Domain Dependencies

### 21.1 Agency and Organisation Management

Inspection management depends on:

- Valid agency accounts.
- Organisational data ownership.
- Agency membership.
- Organisational data isolation.
- Agency account eligibility.

### 21.2 User and Access Management

Inspection management depends on:

- Global user identities.
- Authentication.
- Role-based access control.
- Resource-level authorisation.
- Stakeholder associations.
- Effective access revocation.

### 21.3 Property and Portfolio Management

Inspection management depends on:

- Valid property records.
- Rental unit relationships.
- Property lifecycle eligibility.
- Property manager assignments.
- Ownership relationships.
- Property condition classifications.

### 21.4 Tenancy Management

Tenancy-specific inspection management depends on:

- Valid tenancy records.
- Rental unit associations.
- Tenancy lifecycle information.
- Tenancy commencement information.
- Tenancy termination information.
- Tenant relationships.

Inspection scheduling must not independently
modify tenancy lifecycle states.

### 21.5 Maintenance and Contractor Management

Inspection findings may establish associations
with maintenance requests.

Maintenance requests and work orders remain
governed by their own:

- Creation requirements.
- Assessment requirements.
- Priority classifications.
- Responsibility assignments.
- Lifecycle transitions.
- Completion requirements.

### 21.6 Communication and Notifications

Inspection management may use supported
communication functionality for:

- Scheduling notifications.
- Rescheduling notifications.
- Cancellation notifications.
- Inspection reminders.
- Contextual communications.
- Follow-up notifications.

Notification functionality must not bypass
inspection information access restrictions.

### 21.7 Compliance Management

Inspection findings may identify potential
compliance concerns.

Inspection completion must not independently
establish regulatory compliance.

Any future compliance obligation associations
must follow the Compliance Management business
rules.

### 21.8 Reporting and Analytics

Inspection information may support future
reporting concerning:

- Scheduled inspections.
- Completed inspections.
- Cancelled inspections.
- Outstanding findings.
- Finding severity.
- Follow-up completion.
- Overdue actions.
- Inspection activity by property.

Reporting must use authoritative inspection
information and preserve applicable access
restrictions.

## 22. Release and Enforcement Considerations

### 22.1 MVP Exclusion

Inspection management is outside the currently
defined MVP.

Mandatory MVP functionality must not depend
on inspection-specific records, findings,
evidence or follow-up actions.

In particular:

- Property condition tracking must remain
  independently implementable.
- Maintenance requests must remain independently
  creatable.
- Tenancy commencement and termination must not
  require inspection records under the current
  MVP scope.

This MVP exclusion does not imply that real-world
inspection obligations are unnecessary.

### 22.2 Post-MVP Mandatory Functionality

The proposed mandatory Post-MVP inspection
capabilities include:

- Inspection scheduling.
- Inspection retrieval.
- Inspection rescheduling.
- Inspection cancellation.
- Inspection record management.
- Property condition documentation.
- Supporting inspection evidence.
- Inspection completion.
- Inspection history.
- Inspection finding management.
- Maintenance request associations.

### 22.3 Post-MVP Conditional Functionality

Conditional inspection rules govern applicable:

- Scheduling conflict policies.
- Inspection notifications.
- Follow-up action management.
- Follow-up responsibility assignments.
- Follow-up deadlines.
- Follow-up completion.
- Overdue action derivation.

Conditional enforcement must remain
distinguishable from requirement priority.

Once an applicable capability is implemented,
its corresponding business rules must be
enforced whenever their defined conditions
are satisfied.

### 22.4 Implementation Dependency Independence

Inspection management should reuse established
domain capabilities rather than duplicate:

- User identity management.
- Organisational ownership.
- Property records.
- Tenancy records.
- Maintenance requests.
- Document storage.
- Communication services.
- Historical activity recording.

## 23. Unresolved Business Decisions

The following decisions require confirmation
before the affected business rules are
considered final.

| Identifier | Decision                                           | Related Business Rules | Proposed Direction                                                                            | Status     |
|------------|----------------------------------------------------|------------------------|-----------------------------------------------------------------------------------------------|------------|
| BD-INS-001 | Inspection resource granularity                    | BR-INS-003             | Property required, rental unit and tenancy conditional                                        | Proposed   |
| BD-INS-002 | Inspection classification catalogue                | BR-INS-004             | Routine, Entry, Exit, Maintenance, Follow-Up and General                                      | Proposed   |
| BD-INS-003 | Classification-specific association requirements   | BR-INS-004             | Entry and exit inspections reference their applicable tenancy                                 | Proposed   |
| BD-INS-004 | Inspection mandatory scheduling attributes         | BR-INS-007             | Property, classification, period and accountability information                               | Unresolved |
| BD-INS-005 | Inspection responsibility cardinality              | BR-INS-009             | Zero or one active responsible inspector                                                      | Proposed   |
| BD-INS-006 | External inspector eligibility                     | BR-INS-009             | Agency staff initially; external providers require separate scope approval                    | Proposed   |
| BD-INS-007 | Scheduling conflict enforcement                    | BR-INS-010             | Reject overlapping appointments for the same inspector                                        | Proposed   |
| BD-INS-008 | Property and rental unit scheduling conflicts      | BR-INS-010             | Resource-specific rejection or warning policy                                                 | Unresolved |
| BD-INS-009 | Inspection entry and statutory notice requirements | BR-INS-011             | Separate validated jurisdiction-specific policies                                             | Unresolved |
| BD-INS-010 | Inspection notification coverage                   | BR-INS-012             | Scheduling, rescheduling, cancellation and selected reminders                                 | Unresolved |
| BD-INS-011 | Rescheduling and cancellation reason requirements  | BR-INS-014, BR-INS-015 | Attributable reasons retained                                                                 | Proposed   |
| BD-INS-012 | Inspection lifecycle                               | BR-INS-017             | Scheduled, In Progress, Completed and Cancelled                                               | Proposed   |
| BD-INS-013 | Missed inspection treatment                        | BR-INS-017             | Derived indicator rather than lifecycle state                                                 | Proposed   |
| BD-INS-014 | Historical inspection recording                    | BR-INS-018, BR-INS-019 | Controlled retrospective recording procedure                                                  | Unresolved |
| BD-INS-015 | Inspection record cardinality                      | BR-INS-019             | One authoritative record per inspection                                                       | Proposed   |
| BD-INS-016 | Property area and component classification         | BR-INS-021             | Structured observation locations with descriptive information                                 | Unresolved |
| BD-INS-017 | Inspection condition classification                | BR-INS-022             | Shared property condition classifications with explicit Unknown and Not Applicable handling   | Proposed   |
| BD-INS-018 | Current property condition derivation              | BR-INS-024             | Explicit authorised update or approved derivation policy                                      | Unresolved |
| BD-INS-019 | Supported evidence types and limits                | BR-INS-026             | Approved image and document formats with controlled upload limits                             | Unresolved |
| BD-INS-020 | Inspection evidence disclosure                     | BR-INS-027             | Resource-level and information-level authorisation                                            | Unresolved |
| BD-INS-021 | Inspection completion requirements                 | BR-INS-029             | Valid record, occurrence information and mandatory observations                               | Unresolved |
| BD-INS-022 | Completed record correction policy                 | BR-INS-031             | Attributable corrections or addenda                                                           | Proposed   |
| BD-INS-023 | Finding classifications                            | BR-INS-034             | Damage, Deterioration, Maintenance, Safety Concern, Cleanliness, Compliance Concern and Other | Proposed   |
| BD-INS-024 | Finding severity classifications                   | BR-INS-035             | Low, Medium, High and Critical                                                                | Proposed   |
| BD-INS-025 | Finding lifecycle                                  | BR-INS-036             | Open, Under Review, Resolved and Dismissed                                                    | Proposed   |
| BD-INS-026 | Finding resolution requirements                    | BR-INS-037             | Authorised assessment and applicable supporting evidence                                      | Unresolved |
| BD-INS-027 | Finding-to-maintenance cardinality                 | BR-INS-038             | Many-to-many associations                                                                     | Proposed   |
| BD-INS-028 | Follow-up action responsibility                    | BR-INS-042             | Zero or one eligible agency user                                                              | Proposed   |
| BD-INS-029 | Follow-up deadline representation                  | BR-INS-043             | Date-based business deadlines                                                                 | Proposed   |
| BD-INS-030 | Follow-up action lifecycle                         | BR-INS-044             | Pending, In Progress, Completed and Cancelled                                                 | Proposed   |
| BD-INS-031 | Historical stakeholder inspection access           | BR-INS-049             | Explicit relationship and disclosure policies                                                 | Unresolved |
| BD-INS-032 | Inspection record and evidence retention           | BR-INS-050             | Approved retention schedules and preservation requirements                                    | Unresolved |
| BD-INS-033 | Property archival with outstanding inspections     | BR-INS-006, BR-INS-053 | Reject archival or require explicit operational resolution                                    | Unresolved |
| BD-INS-034 | Inspection audit event coverage                    | BR-INS-051             | Significant lifecycle, evidence and responsibility operations                                 | Unresolved |
| BD-INS-035 | External evidence storage consistency              | BR-INS-052             | Explicit failure recovery and cleanup policy                                                  | Unresolved |

Unresolved decisions must not be silently
resolved through implementation choices.

Decisions affecting approved requirements,
release scope, legal obligations or security
policies must be reviewed against the
corresponding planning specifications.

## 24. Verification Summary

### 24.1 Inspection Scheduling Verification

Verification must establish that:

- Inspections possess stable unique identities.
- Inspections remain organisationally isolated.
- Resource associations remain valid.
- Only authorised users can schedule inspections.
- Scheduling periods remain valid.
- Prohibited scheduling conflicts are prevented.
- Scheduling does not establish legal entry
  authorisation.

### 24.2 Inspection Lifecycle Verification

Verification must establish that:

- Valid inspection lifecycle transitions succeed.
- Invalid transitions are rejected.
- Rescheduling preserves historical appointments.
- Cancellation preserves inspection records.
- Scheduled timestamps do not establish actual
  occurrence.
- Completion requires applicable record information.
- Completed records remain historically protected.

### 24.3 Condition and Evidence Verification

Verification must establish that:

- Observations possess valid property context.
- Supported condition classifications are enforced.
- Historical observations remain identifiable.
- Unknown conditions are not represented as
  satisfactory conditions.
- Evidence associations remain valid.
- Invalid evidence submissions are rejected.
- Confidential evidence remains protected.
- Evidence replacement remains traceable.

### 24.4 Finding Verification

Verification must establish that:

- Findings reference eligible inspection records.
- Finding classifications remain supported.
- Finding severity remains valid.
- Finding lifecycle transitions remain valid.
- Resolution requires applicable accountability
  information.
- Maintenance associations remain consistent.
- Inspection completion does not automatically
  resolve findings.
- Maintenance completion does not automatically
  resolve findings.

### 24.5 Follow-Up Action Verification

Where follow-up functionality is implemented,
verification must establish that:

- Actions possess valid originating associations.
- Responsibility assignments remain eligible.
- Deadlines remain valid.
- Lifecycle transitions remain valid.
- Completion requires applicable outcome
  information.
- Overdue classifications are derived consistently.
- Completed actions remain distinguishable
  from currently overdue actions.

### 24.6 Historical Access Verification

Verification must establish that:

- Historical inspections remain retrievable
  by authorised users.
- Former stakeholders cannot retrieve unrelated
  subsequent inspections.
- Confidential historical evidence remains
  protected.
- Property archival preserves required history.
- Approved retention requirements remain
  enforceable.

### 24.7 Operational Consistency Verification

Verification must establish that:

- Failed operations do not establish partial
  business changes.
- Concurrent scheduling preserves applicable
  conflict constraints.
- Concurrent completion and modification
  preserve completed record integrity.
- Duplicate requests do not establish duplicate
  unintended consequences.
- Required activity information remains
  consistent with effective business operations.

### 24.8 Representative Business Scenarios

| Scenario                                                             | Expected Outcome                                                                         |
|----------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Agency schedules an inspection for its own property                  | Inspection is created in Scheduled state.                                                |
| Agency schedules an inspection against another agency's property     | Operation is rejected.                                                                   |
| Unit-specific inspection references an unrelated rental unit         | Operation is rejected.                                                                   |
| Inspection commencement equals its scheduled conclusion              | Scheduling period is rejected.                                                           |
| Two appointments overlap for the same inspector                      | Approved scheduling conflict policy is enforced.                                         |
| Two appointments have adjacent scheduling periods                    | No temporal overlap exists.                                                              |
| Inspection is scheduled successfully                                 | No automatic legal entry authorisation is established.                                   |
| Scheduled inspection is rescheduled                                  | Original identity and scheduling history are preserved.                                  |
| Completed inspection is rescheduled                                  | Ordinary operation is rejected.                                                          |
| Inspection appointment passes without commencement                   | Inspection is not automatically completed.                                               |
| Scheduled inspection is cancelled                                    | Inspection history remains retained.                                                     |
| Inspector records an unknown property condition                      | Condition is not represented as satisfactory.                                            |
| New observation is recorded for a previously inspected room          | Earlier observations remain preserved.                                                   |
| Tenant attempts to retrieve another tenancy's inspection photographs | Access is denied.                                                                        |
| Inspection is completed without required record information          | Completion is rejected.                                                                  |
| Inspection containing outstanding findings is completed              | Findings remain independently outstanding.                                               |
| Completed inspection evidence is ordinarily overwritten              | Operation is rejected.                                                                   |
| Inspection finding is recorded                                       | No maintenance request is automatically created.                                         |
| Finding is associated with a maintenance request from another agency | Association is rejected.                                                                 |
| Associated maintenance request is completed                          | Finding requires its own resolution assessment.                                          |
| Follow-up action passes its due date while Pending                   | Action is classified as overdue.                                                         |
| Follow-up action is due today                                        | Action is not yet overdue.                                                               |
| Overdue action is completed                                          | Current overdue classification is removed; historical late completion remains derivable. |
| Former tenant requests a subsequent tenancy inspection               | Access is denied.                                                                        |
| Property containing completed inspections is archived                | Required inspection history remains retained.                                            |
| Inspection completion and record modification occur concurrently     | Completed record integrity is preserved.                                                 |
| Maintenance creation from a finding is retried                       | No unintended duplicate maintenance request is established.                              |
| Inspection notification delivery fails                               | Valid inspection state remains consistent.                                               |

## 25. Specification Maintenance

This document must be reviewed whenever changes
affect:

- Inspection classifications.
- Inspection resource associations.
- Inspection scheduling policies.
- Inspection responsibility assignments.
- Scheduling conflict requirements.
- Inspection entry and notice requirements.
- Inspection lifecycle definitions.
- Condition classification policies.
- Inspection record completion requirements.
- Inspection evidence management.
- Inspection finding classifications.
- Finding resolution requirements.
- Maintenance request associations.
- Follow-up action management.
- Inspection information access.
- Historical inspection preservation.
- Inspection retention requirements.
- Relevant cross-domain business rules.

Business rule identifiers must remain stable
throughout the specification lifecycle.

Changes must be evaluated for their impact on:

- System requirements.
- Epics, features and user stories.
- Related business rules.
- Domain models.
- Database relationships and constraints.
- Security permission matrices.
- Application interfaces.
- Document storage policies.
- Operational workflows.
- Reporting calculations.
- Automated verification scenarios.

Approved changes must remain traceable through
the applicable project change management process.
