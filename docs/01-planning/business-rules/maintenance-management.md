# Maintenance and Contractor Management Business Rules

[Business Rules Specification](README.md) | [Cross-Domain Business Rules](cross-domain.md) | [Functional Requirements](../requirements/functional/maintenance-management.md) | [Epics, Features and User Stories](../user-stories/maintenance-management.md)

## 1. Introduction

### 1.1 Purpose

This document defines the business rules governing
maintenance and contractor management within EstateCore.

These rules establish the conditions under which
maintenance requests, contractor associations, work
orders, contractor assignments, maintenance schedules
and maintenance progress records may be established,
modified, completed and retained.

The rules ensure that maintenance operations remain
authorised, consistent, traceable and aligned with
the operational responsibilities of relevant
stakeholders.

### 1.2 Scope

This specification covers:

- Maintenance request eligibility and submission.
- Maintenance request property and rental unit associations.
- Maintenance request management.
- Maintenance assessment and prioritisation.
- Maintenance approval and rejection.
- Contractor association management.
- Contractor eligibility and deactivation.
- Work order creation and management.
- Contractor assignment and reassignment.
- Maintenance scheduling.
- Maintenance progress reporting.
- Maintenance lifecycle management.
- Maintenance completion confirmation.
- Maintenance cancellation and reopening.
- Maintenance history and accountability.
- Maintenance access restrictions.
- Maintenance operational consistency.

Contractor invoice management is governed separately
by the Financial Management Business Rules.

Maintenance communications and operational
notifications are governed by the Communication
and Notifications Business Rules.

Advanced contractor procurement, quotation comparison,
workforce optimisation and advanced scheduling are
outside the MVP scope.

### 1.3 Applicability

These rules apply to:

- Agency administrators.
- Property managers.
- Property owners.
- Tenants.
- Contractors.
- Authorised automated system operations.

All maintenance operations remain subject to the
applicable cross-domain business rules.

### 1.4 Related Specifications

- [Cross-Domain Business Rules](cross-domain.md)
- [Agency and Organisation Management](agency-management.md)
- [User and Access Management](user-access-management.md)
- [Property and Portfolio Management](property-management.md)
- [Tenancy Management](tenancy-management.md)
- [Financial Management](financial-management.md)
- [Communication and Notifications](communication-notifications.md)
- [Maintenance Functional Requirements](../requirements/functional/maintenance-management.md)
- [Maintenance Epic and User Stories](../user-stories/maintenance-management.md)

## 2. Business Rule Catalogue

| Identifier | Business Rule                                  | Category      | Enforcement | Release |
|------------|------------------------------------------------|---------------|-------------|---------|
| BR-MNT-001 | Maintenance Request Submission Eligibility     | Authorisation | Mandatory   | MVP     |
| BR-MNT-002 | Maintenance Request Organisational Ownership   | Structural    | Mandatory   | MVP     |
| BR-MNT-003 | Maintenance Request Property Context           | Structural    | Mandatory   | MVP     |
| BR-MNT-004 | Maintenance Request Information Validity       | Constraint    | Mandatory   | MVP     |
| BR-MNT-005 | Maintenance Request Modification Eligibility   | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-006 | Maintenance Request Assessment                 | Operational   | Mandatory   | MVP     |
| BR-MNT-007 | Maintenance Priority Classification            | Constraint    | Mandatory   | MVP     |
| BR-MNT-008 | Maintenance Approval Eligibility               | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-009 | Maintenance Rejection Accountability           | Historical    | Mandatory   | MVP     |
| BR-MNT-010 | Maintenance Request Lifecycle                  | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-011 | Contractor Agency Association                  | Structural    | Mandatory   | MVP     |
| BR-MNT-012 | Contractor Association Uniqueness              | Constraint    | Mandatory   | MVP     |
| BR-MNT-013 | Contractor Assignment Eligibility              | Constraint    | Mandatory   | MVP     |
| BR-MNT-014 | Contractor Association Deactivation            | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-015 | Contractor Association Reactivation            | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-016 | Contractor Association Independence            | Constraint    | Mandatory   | MVP     |
| BR-MNT-017 | Work Order Creation Eligibility                | Constraint    | Mandatory   | MVP     |
| BR-MNT-018 | Work Order Context Consistency                 | Structural    | Mandatory   | MVP     |
| BR-MNT-019 | Work Order Information Validity                | Constraint    | Mandatory   | MVP     |
| BR-MNT-020 | Maintenance Request and Work Order Cardinality | Structural    | Mandatory   | MVP     |
| BR-MNT-021 | Work Order Modification Eligibility            | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-022 | Work Order Lifecycle                           | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-023 | Contractor Assignment Cardinality              | Constraint    | Mandatory   | MVP     |
| BR-MNT-024 | Contractor Reassignment                        | Operational   | Mandatory   | MVP     |
| BR-MNT-025 | Contractor Assignment History                  | Historical    | Mandatory   | MVP     |
| BR-MNT-026 | Contractor Work Order Access                   | Authorisation | Mandatory   | MVP     |
| BR-MNT-027 | Maintenance Scheduling Eligibility             | Constraint    | Conditional | MVP     |
| BR-MNT-028 | Maintenance Schedule Validity                  | Temporal      | Conditional | MVP     |
| BR-MNT-029 | Maintenance Schedule Modification              | Operational   | Conditional | MVP     |
| BR-MNT-030 | Maintenance Progress Reporting Eligibility     | Authorisation | Mandatory   | MVP     |
| BR-MNT-031 | Maintenance Progress Record Accountability     | Historical    | Mandatory   | MVP     |
| BR-MNT-032 | Work Order Completion Reporting                | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-033 | Work Order Completion Confirmation             | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-034 | Maintenance Request Completion Eligibility     | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-035 | Maintenance Completion Accountability          | Historical    | Mandatory   | MVP     |
| BR-MNT-036 | Work Order Cancellation                        | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-037 | Maintenance Request Cancellation               | Lifecycle     | Mandatory   | MVP     |
| BR-MNT-038 | Maintenance Reopening                          | Lifecycle     | Conditional | MVP     |
| BR-MNT-039 | Maintenance Historical Record Preservation     | Historical    | Mandatory   | MVP     |
| BR-MNT-040 | Maintenance Stakeholder Access                 | Authorisation | Mandatory   | MVP     |
| BR-MNT-041 | Maintenance Operation Atomicity                | Operational   | Mandatory   | MVP     |
| BR-MNT-042 | Concurrent Maintenance Operation Consistency   | Constraint    | Mandatory   | MVP     |
| BR-MNT-043 | Duplicate Maintenance Operation Prevention     | Constraint    | Mandatory   | MVP     |
| BR-MNT-044 | Maintenance Financial Independence             | Constraint    | Mandatory   | MVP     |
| BR-MNT-045 | Maintenance Notification Consistency           | Operational   | Conditional | MVP     |

## 3. Maintenance Request Management

### BR-MNT-001 - Maintenance Request Submission Eligibility

**Rule Statement**

A maintenance request may only be submitted by an
authorised stakeholder with an eligible relationship
to the relevant property or rental unit.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request, User,
  Property, Rental Unit, Tenancy
- **Requirement References:** FR-MNT-001, FR-IAM-009
- **User Story References:** US-MNT-001
- **Related Business Rules:** BR-GLB-009, BR-GLB-010

**Rationale**

Maintenance requests must originate from stakeholders
with legitimate operational responsibilities or
interests in the affected property.

**Conditions**

- Agency staff must possess the required maintenance
  submission permissions.
- Property owners must possess an eligible ownership
  association.
- Tenants must possess an eligible tenancy association.
- The affected property or rental unit must be within
  the stakeholder's authorised scope.

**Exceptions**

Authorised agency staff may submit a maintenance
request on behalf of another stakeholder.

The submitting actor and represented stakeholder
must remain distinguishable where applicable.

**Violation Handling**

Reject the submission without creating a maintenance
request or disclosing protected property information.

**Examples**

- A tenant reports a leaking tap in their rental unit.
- A property manager reports damage identified during
  a property visit.
- A tenant cannot submit a request against an unrelated
  rental unit.

**Verification Criteria**

- Eligible stakeholders can submit maintenance requests.
- Unrelated stakeholders cannot submit requests.
- On-behalf-of submissions remain attributable.
- Cross-agency submissions are rejected.

### BR-MNT-002 - Maintenance Request Organisational Ownership

**Rule Statement**

Every maintenance request must belong to exactly one
agency and remain within that agency's operational
data boundary.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Maintenance Request
- **Requirement References:** FR-MNT-001, FR-AGY-009,
  DR-ISO-001
- **User Story References:** US-MNT-001
- **Related Business Rules:** BR-GLB-001, BR-GLB-002

**Conditions**

- Agency ownership must be consistent with the
  affected property.
- Related work orders and maintenance activities
  must remain within the same agency boundary.
- A stakeholder's association with multiple agencies
  does not permit cross-agency maintenance relationships.

**Exceptions**

None.

**Violation Handling**

Reject any operation establishing inconsistent
organisational ownership.

**Verification Criteria**

- Every maintenance request has one agency context.
- Cross-agency maintenance relationships are prevented.

### BR-MNT-003 - Maintenance Request Property Context

**Rule Statement**

Every maintenance request must identify the property
affected by the reported maintenance issue.

Where a request concerns a specific rental unit,
the rental unit must belong to the associated property.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Property, Rental Unit
- **Requirement References:** FR-MNT-001, DR-INT-004
- **User Story References:** US-MNT-001
- **Related Business Rules:** BR-MNT-002, BR-GLB-006

**Conditions**

- Property-level requests may omit a rental unit.
- Unit-level requests must identify a valid rental unit.
- The property and rental unit must be organisationally
  consistent.
- The affected resource must be eligible for new
  maintenance activity.

**Exceptions**

Historical maintenance records may retain associations
with subsequently archived properties or rental units.

**Violation Handling**

Reject missing, invalid or inconsistent property
associations.

**Examples**

- A damaged communal entrance is a property-level issue.
- A broken kitchen appliance is a rental unit-level issue.

**Verification Criteria**

- Valid property-level requests are accepted.
- Valid rental unit-level requests are accepted.
- A rental unit belonging to another property is rejected.
- Historical property associations remain retained.

### BR-MNT-004 - Maintenance Request Information Validity

**Rule Statement**

A maintenance request must contain sufficient valid
information to identify and assess the reported issue.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request
- **Requirement References:** FR-MNT-001, DR-VAL-001,
  DR-VAL-004
- **User Story References:** US-MNT-001
- **Related Business Rules:** BR-GLB-008

**Conditions**

A maintenance request must identify:

- The affected property context.
- The reported maintenance issue.
- The submitting stakeholder.
- The submission timestamp.

Additional information may include:

- Issue location.
- Supporting photographs or documentation.
- Reported urgency.
- Relevant access considerations.

Supporting attachments are not universally mandatory.

**Exceptions**

None.

**Violation Handling**

Reject submissions containing missing mandatory
information or invalid values.

**Verification Criteria**

- Requests containing mandatory information are accepted.
- Requests without a meaningful issue description are
  rejected.
- Optional information does not become an unintended
  submission prerequisite.

### BR-MNT-005 - Maintenance Request Modification Eligibility

**Rule Statement**

Maintenance request information may only be modified
by authorised users while the relevant information
remains eligible for modification.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request
- **Requirement References:** FR-MNT-002, FR-MNT-009
- **User Story References:** US-MNT-003
- **Related Business Rules:** BR-GLB-025, BR-GLB-026

**Conditions**

- Modifications must respect the request lifecycle.
- Original submission information must remain traceable.
- Assessment decisions must not be silently overwritten.
- Changes must not invalidate existing work orders.
- Completed, rejected and cancelled requests must not
  undergo ordinary operational modification.

**Exceptions**

Authorised historical corrections may be recorded
through an explicitly defined correction process.

**Violation Handling**

Reject prohibited modifications and preserve existing
maintenance information.

**Verification Criteria**

- Permitted request information can be modified.
- Historical decisions remain traceable.
- Terminal request states prevent ordinary modification.

## 4. Maintenance Assessment and Prioritisation

### BR-MNT-006 - Maintenance Request Assessment

**Rule Statement**

Maintenance requests must receive an authorised
assessment before ordinary maintenance work is approved.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Maintenance Assessment
- **Requirement References:** FR-MNT-003
- **User Story References:** US-MNT-004, US-MNT-005
- **Related Business Rules:** BR-MNT-008, BR-MNT-009

**Conditions**

An assessment must establish:

- The assessed maintenance issue.
- The applicable priority.
- The required maintenance action or decision.
- The assessing agency staff member.
- The assessment timestamp.

Subsequent reassessments must preserve applicable
previous assessment decisions.

**Exceptions**

Assessment and approval may occur within one authorised
business operation provided all required information
and decisions are recorded.

**Violation Handling**

Prevent ordinary approval where the required assessment
information is absent.

**Verification Criteria**

- Authorised staff can assess submitted requests.
- Assessment information remains attributable.
- Reassessment does not erase previous decisions.

### BR-MNT-007 - Maintenance Priority Classification

**Rule Statement**

An assessed maintenance request must possess a valid
priority classification representing its assessed
operational urgency.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Maintenance Assessment
- **Requirement References:** FR-MNT-003
- **User Story References:** US-MNT-004

**Conditions**

The proposed MVP priority classifications are:

| Priority | Description                                              |
|----------|----------------------------------------------------------|
| Low      | Minor maintenance with limited operational impact.       |
| Medium   | Routine maintenance requiring planned attention.         |
| High     | Significant maintenance requiring prioritised attention. |
| Urgent   | Maintenance requiring immediate operational attention.   |

- Reported urgency may be supplied by a stakeholder.
- Assessed priority must be determined by authorised
  agency staff.
- Priority changes must remain traceable.
- Priority does not independently authorise work order
  creation or contractor assignment.

**Exceptions**

An unassessed request may remain without an assessed
priority.

**Violation Handling**

Reject unsupported priority values and unauthorised
priority changes.

**Verification Criteria**

- Only supported priority values are accepted.
- Reported urgency and assessed priority remain
  distinguishable.
- Priority changes remain traceable.

### BR-MNT-008 - Maintenance Approval Eligibility

**Rule Statement**

A maintenance request may only be approved by
authorised agency staff after the applicable assessment
conditions have been satisfied.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Maintenance Assessment
- **Requirement References:** FR-MNT-003, FR-MNT-005
- **User Story References:** US-MNT-005, US-MNT-009
- **Related Business Rules:** BR-MNT-006, BR-MNT-010

**Conditions**

- The request must be in an eligible lifecycle state.
- Required assessment information must exist.
- The approving actor must possess the required
  permissions.
- The approval decision and its rationale must be
  retained.

Approval permits subsequent maintenance coordination
but does not establish contractor assignment,
work commencement or work completion.

**Exceptions**

No implicit approval exception is established by
maintenance priority.

**Violation Handling**

Reject approval attempts that do not satisfy the
required conditions.

**Verification Criteria**

- Eligible assessed requests can be approved.
- Unauthorised approval is rejected.
- Approval does not automatically establish work orders
  or contractor assignments.

### BR-MNT-009 - Maintenance Rejection Accountability

**Rule Statement**

A maintenance request rejection must identify the
authorised decision-maker, rejection reason and
decision timestamp.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Maintenance Assessment
- **Requirement References:** FR-MNT-003, FR-MNT-009
- **User Story References:** US-MNT-005
- **Related Business Rules:** BR-MNT-010, BR-MNT-017

**Conditions**

- Rejection must occur from an eligible lifecycle state.
- A meaningful rejection reason must be recorded.
- Rejected requests must remain historically accessible
  to authorised stakeholders.
- Ordinary work order creation must not occur against
  rejected requests.

**Exceptions**

None.

**Violation Handling**

Reject incomplete or lifecycle-prohibited rejection
operations.

**Verification Criteria**

- Rejection reasons are mandatory.
- Rejected requests remain historically retained.
- Work order creation against rejected requests fails.

### BR-MNT-010 - Maintenance Request Lifecycle

**Rule Statement**

A maintenance request must occupy a valid lifecycle
state and may only transition between states through
explicitly permitted business operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request
- **Requirement References:** FR-MNT-002, FR-MNT-003,
  FR-MNT-008
- **User Story References:** US-MNT-005, US-MNT-014,
  US-MNT-015
- **Related Business Rules:** BR-GLB-025, BR-MNT-034,
  BR-MNT-037, BR-MNT-038

**Conditions**

The proposed maintenance request lifecycle states are:

| State            | Description                                                     |
|------------------|-----------------------------------------------------------------|
| Submitted        | The maintenance issue has been reported.                        |
| Under Assessment | Authorised staff are assessing the issue.                       |
| Approved         | Maintenance action has been authorised.                         |
| In Progress      | Maintenance work has commenced.                                 |
| Completed        | Resolution of the maintenance issue has been confirmed.         |
| Rejected         | The request has been assessed and declined.                     |
| Cancelled        | The request has been discontinued without confirmed resolution. |

The permitted transitions are defined in Section 13.1.

**Exceptions**

Reopening may only occur through an explicitly
authorised reopening operation where supported.

**Violation Handling**

Reject unsupported lifecycle transitions without
altering the effective request state.

**Verification Criteria**

- Permitted transitions succeed.
- Unsupported transitions are rejected.
- Lifecycle decisions remain traceable.
- Terminal states prevent ordinary operational changes.

## 5. Contractor Management

### BR-MNT-011 - Contractor Agency Association

**Rule Statement**

A contractor must possess an eligible association
with an agency before being considered available
for that agency's maintenance assignments.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Contractor, Agency,
  Contractor Association
- **Requirement References:** FR-MNT-004, FR-MNT-006
- **User Story References:** US-MNT-006, US-MNT-010
- **Related Business Rules:** BR-GLB-003, BR-MNT-013

**Conditions**

- The contractor association must identify the
  contractor and relevant agency.
- The association must be established by authorised
  agency staff.
- Contractor identity and agency-specific eligibility
  must remain distinguishable.

**Exceptions**

Historical assignments may retain references to
inactive contractor associations.

**Violation Handling**

Reject assignments involving contractors without
the required agency association.

**Verification Criteria**

- Valid contractor associations can be established.
- Contractors without eligible associations cannot
  receive new assignments.
- Historical associations remain retained.

### BR-MNT-012 - Contractor Association Uniqueness

**Rule Statement**

A contractor must not possess multiple simultaneously
effective equivalent associations with the same agency.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Contractor Association
- **Requirement References:** FR-MNT-004, DR-INT-003
- **User Story References:** US-MNT-006
- **Related Business Rules:** BR-GLB-007

**Conditions**

- Uniqueness applies within the relevant agency.
- Historical association periods may be retained.
- Reactivation must not create conflicting effective
  associations.

**Exceptions**

None.

**Violation Handling**

Reject conflicting associations or return the existing
result for an identified repeated operation.

**Verification Criteria**

- Duplicate effective associations are prevented.
- Concurrent creation attempts preserve uniqueness.
- Associations with different agencies remain permitted.

### BR-MNT-013 - Contractor Assignment Eligibility

**Rule Statement**

A contractor may receive a new work order assignment
only when all applicable contractor and work order
eligibility conditions are satisfied.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Contractor,
  Contractor Association, Work Order
- **Requirement References:** FR-MNT-004, FR-MNT-006
- **User Story References:** US-MNT-008, US-MNT-010
- **Related Business Rules:** BR-MNT-011, BR-MNT-022

**Conditions**

- The contractor association must be active.
- The association must belong to the work order's agency.
- The work order must permit contractor assignment.
- The contractor must satisfy any applicable assignment
  restrictions.
- The assigning actor must possess the required
  permissions.

Where contractor interaction requires an EstateCore
user account, the account must satisfy applicable
identity and access eligibility rules.

**Exceptions**

None.

**Violation Handling**

Reject the assignment without modifying existing
contractor relationships or access permissions.

**Verification Criteria**

- Eligible contractors can receive assignments.
- Inactive contractors cannot receive new assignments.
- Cross-agency assignments are rejected.
- Terminal work orders cannot receive new assignments.

### BR-MNT-014 - Contractor Association Deactivation

**Rule Statement**

A contractor association may be deactivated only when
the operation preserves the consistency of outstanding
maintenance assignments and historical relationships.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Contractor Association,
  Contractor Assignment, Work Order
- **Requirement References:** FR-MNT-004, FR-MNT-006
- **User Story References:** US-MNT-008
- **Related Business Rules:** BR-GLB-012, BR-GLB-027,
  BR-MNT-024

**Conditions**

Under the proposed MVP policy:

- Deactivation prevents new contractor assignments.
- Outstanding effective assignments must first be
  resolved through completion, cancellation,
  unassignment or reassignment.
- Historical contractor relationships must remain
  retained.
- Access dependent on the active association must
  be revoked when deactivation becomes effective.

**Exceptions**

A future controlled deactivation operation may resolve
outstanding assignments within the same atomic
business operation.

**Violation Handling**

Reject ordinary deactivation while unresolved
effective assignments remain.

**Verification Criteria**

- Eligible contractor associations can be deactivated.
- Deactivation with unresolved assignments is rejected.
- Historical assignments remain retained.
- Deactivation does not silently cancel maintenance work.

### BR-MNT-015 - Contractor Association Reactivation

**Rule Statement**

An inactive contractor association may be reactivated
only when the association satisfies current
eligibility requirements.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Contractor Association
- **Requirement References:** FR-MNT-004
- **User Story References:** US-MNT-008
- **Related Business Rules:** BR-MNT-012, BR-MNT-013

**Conditions**

- Reactivation must be authorised.
- The contractor must satisfy current eligibility
  conditions.
- No conflicting effective association may exist.
- Previous assignments must not automatically become
  effective again.

**Exceptions**

None.

**Violation Handling**

Reject reactivation where current eligibility
conditions are not satisfied.

**Verification Criteria**

- Eligible inactive associations can be reactivated.
- Reactivation does not restore previous assignments.
- Conflicting associations remain prevented.

### BR-MNT-016 - Contractor Association Independence

**Rule Statement**

Contractor associations with different agencies must
remain operationally independent.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Contractor, Agency,
  Contractor Association
- **Requirement References:** FR-MNT-004, FR-AGY-009
- **User Story References:** US-MNT-006, US-MNT-008
- **Related Business Rules:** BR-GLB-002, BR-GLB-012

**Conditions**

- An agency may only manage its own contractor
  associations.
- Deactivation within one agency must not deactivate
  unrelated agency associations.
- Contractor assignment eligibility must be evaluated
  independently for each agency.

**Exceptions**

Global user account suspension may restrict contractor
authentication across all agencies without modifying
the independent association records.

**Violation Handling**

Reject unauthorised cross-agency association changes.

**Verification Criteria**

- A contractor may possess associations with multiple
  agencies.
- Agency-specific deactivation does not alter unrelated
  associations.
- Global account restrictions remain distinguishable
  from agency-specific restrictions.

## 6. Work Order Management

### BR-MNT-017 - Work Order Creation Eligibility

**Rule Statement**

A work order may only be created against an approved
maintenance request that remains eligible for
maintenance action.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order
- **Requirement References:** FR-MNT-003, FR-MNT-005
- **User Story References:** US-MNT-009
- **Related Business Rules:** BR-MNT-008, BR-MNT-010

**Conditions**

- The originating maintenance request must exist.
- The request must have received valid approval.
- The request must be in an eligible operational state.
- The creating actor must possess work order
  management permissions.
- The required maintenance work must be defined.

**Exceptions**

None within the ordinary MVP workflow.

Urgent maintenance may receive expedited assessment
and approval but must not silently bypass the
required authorisation process.

**Violation Handling**

Reject work order creation against unapproved,
rejected, cancelled or completed maintenance requests.

**Verification Criteria**

- Work orders can be created against eligible approved
  requests.
- Unapproved requests cannot receive work orders.
- Terminal maintenance requests cannot receive new
  work orders through ordinary creation.

### BR-MNT-018 - Work Order Context Consistency

**Rule Statement**

Every work order must retain a consistent organisational
and property context with its originating maintenance
request.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Work Order,
  Maintenance Request, Property, Rental Unit
- **Requirement References:** FR-MNT-005, DR-INT-004,
  DR-ISO-002
- **User Story References:** US-MNT-009
- **Related Business Rules:** BR-MNT-002, BR-MNT-003

**Conditions**

- The work order must belong to the same agency as
  its originating request.
- The affected property must remain consistent.
- Any rental unit context must be consistent with
  the originating maintenance issue.
- Work orders must not be transferred to unrelated
  maintenance requests through ordinary modification.

**Exceptions**

None.

**Violation Handling**

Reject inconsistent work order relationships.

**Verification Criteria**

- Work orders retain valid maintenance request context.
- Cross-property inconsistencies are prevented.
- Cross-agency work order relationships are rejected.

### BR-MNT-019 - Work Order Information Validity

**Rule Statement**

A work order must contain sufficient valid information
to define the maintenance work required.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Work Order
- **Requirement References:** FR-MNT-005, DR-VAL-001
- **User Story References:** US-MNT-009
- **Related Business Rules:** BR-GLB-008

**Conditions**

A work order must identify:

- Its originating maintenance request.
- The required maintenance work.
- Its effective lifecycle state.
- Its creating actor.
- Its creation timestamp.

Contractor assignment and scheduling may occur
after initial work order creation.

**Exceptions**

None.

**Violation Handling**

Reject incomplete or invalid work order information.

**Verification Criteria**

- Valid work orders can be established.
- Work orders without a work description are rejected.
- Initial creation does not require a contractor
  assignment or maintenance schedule.

### BR-MNT-020 - Maintenance Request and Work Order Cardinality

**Rule Statement**

A maintenance request may contain zero or more work
orders, while each work order must belong to exactly
one originating maintenance request.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order
- **Requirement References:** FR-MNT-005, DR-INT-004
- **User Story References:** US-MNT-009
- **Related Business Rules:** BR-MNT-017, BR-MNT-034

**Rationale**

A reported maintenance issue may require multiple
independent maintenance activities or contractors.

**Conditions**

- Each work order must possess an independent identity.
- Work orders may progress independently.
- Completion of one work order must not automatically
  establish completion of unrelated work orders.
- Request completion must evaluate the overall
  maintenance outcome.

**Exceptions**

None.

**Examples**

A water leak may require:

- A plumbing work order to repair the leak.
- A plastering work order to repair resulting damage.
- A painting work order to restore the affected surface.

All three work orders may belong to the same
maintenance request.

**Verification Criteria**

- Multiple work orders can belong to one request.
- A work order cannot belong to multiple requests.
- Independent work order states remain distinguishable.

### BR-MNT-021 - Work Order Modification Eligibility

**Rule Statement**

Work order information may only be modified by
authorised users while the work order remains
eligible for the requested modification.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Work Order
- **Requirement References:** FR-MNT-005, FR-MNT-009
- **User Story References:** US-MNT-009
- **Related Business Rules:** BR-MNT-022, BR-GLB-026

**Conditions**

- Modifications must preserve the originating
  maintenance request association.
- Assignment changes must follow contractor
  assignment rules.
- Scheduling changes must follow maintenance
  scheduling rules.
- Lifecycle changes must occur through permitted
  transitions.
- Material changes to required work must remain
  traceable.
- Completed and cancelled work orders must not undergo
  ordinary operational modification.

**Exceptions**

Explicitly authorised historical corrections may be
recorded without erasing original outcomes.

**Violation Handling**

Reject prohibited modifications.

**Verification Criteria**

- Permitted work order changes succeed.
- Direct modification cannot bypass lifecycle rules.
- Terminal work order information remains protected.

### BR-MNT-022 - Work Order Lifecycle

**Rule Statement**

A work order must occupy a valid lifecycle state and
may only transition through explicitly permitted
business operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Work Order
- **Requirement References:** FR-MNT-005, FR-MNT-008
- **User Story References:** US-MNT-009, US-MNT-013,
  US-MNT-014, US-MNT-015
- **Related Business Rules:** BR-GLB-025

**Conditions**

The proposed work order lifecycle states are:

| State                 | Description                                          |
|-----------------------|------------------------------------------------------|
| Created               | The required maintenance work has been defined.      |
| Assigned              | An eligible contractor has been assigned.            |
| In Progress           | Maintenance work has commenced.                      |
| Awaiting Confirmation | Work completion has been reported but not confirmed. |
| Completed             | Maintenance work completion has been confirmed.      |
| Cancelled             | The work order has been discontinued.                |

Scheduling information is maintained separately
from the work order lifecycle.

A scheduled work order does not necessarily indicate
that maintenance work has commenced.

The permitted transitions are defined in Section 13.2.

**Exceptions**

None outside explicitly defined lifecycle operations.

**Violation Handling**

Reject unsupported transitions and preserve the
existing effective state.

**Verification Criteria**

- Permitted work order transitions succeed.
- Invalid transitions are rejected.
- Scheduling does not independently establish
  maintenance commencement.
- Completion reporting and confirmation remain
  distinguishable.

## 7. Contractor Assignment Management

### BR-MNT-023 - Contractor Assignment Cardinality

**Rule Statement**

A work order must not possess more than one effective
contractor assignment at the same time under the
proposed MVP assignment model.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Work Order,
  Contractor Assignment
- **Requirement References:** FR-MNT-006, DR-INT-004,
  NFR-REL-002
- **User Story References:** US-MNT-010
- **Related Business Rules:** BR-MNT-013, BR-MNT-024,
  BR-GLB-022

**Conditions**

- A newly created work order may remain unassigned.
- An assigned or in-progress work order must possess
  an effective contractor assignment.
- Multiple historical assignments may be retained.
- Effective assignment periods must not conflict.
- A contractor may receive multiple independent
  work order assignments.

**Exceptions**

Multi-contractor work orders may be introduced through
an explicitly approved future extension.

**Violation Handling**

Reject conflicting effective assignments.

**Verification Criteria**

- Unassigned work orders can exist.
- Multiple simultaneous effective assignments to
  one work order are prevented.
- Historical assignments remain retained.
- Concurrent assignment attempts preserve cardinality.

### BR-MNT-024 - Contractor Reassignment

**Rule Statement**

Contractor reassignment must replace the existing
effective assignment with an eligible replacement
assignment while preserving historical accountability.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Work Order,
  Contractor Assignment
- **Requirement References:** FR-MNT-006, DR-AUD-002,
  NFR-REL-001
- **User Story References:** US-MNT-010
- **Related Business Rules:** BR-MNT-013, BR-MNT-023,
  BR-MNT-025, BR-GLB-012

**Conditions**

- The work order must permit reassignment.
- The replacement contractor must be eligible.
- The previous assignment must cease to be effective.
- The replacement assignment must become effective
  consistently with the previous assignment ending.
- Access dependent on the previous effective
  assignment must be revoked.
- Applicable progress and scheduling information
  must remain traceable.
- Existing schedules must be reviewed where contractor
  availability or responsibility changes.

Reassignment must not erase maintenance progress
recorded by the previous contractor.

**Exceptions**

Reassignment of in-progress work requires an
authorised decision and a recorded handover reason.

**Violation Handling**

Reject invalid reassignment and preserve the original
effective assignment.

**Verification Criteria**

- Eligible contractors can replace existing contractors.
- Previous assignments remain historically retained.
- Previous contractors lose active assignment permissions.
- Failed reassignment preserves the original assignment.
- Existing progress information remains retained.

### BR-MNT-025 - Contractor Assignment History

**Rule Statement**

Contractor assignment history must remain sufficient
to establish which contractor was responsible for
maintenance work during each applicable assignment
period.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Contractor Assignment,
  Work Order
- **Requirement References:** FR-MNT-006, FR-MNT-009,
  DR-AUD-002
- **User Story References:** US-MNT-010, US-MNT-016
- **Related Business Rules:** BR-GLB-027

**Conditions**

Assignment history must identify:

- The associated work order.
- The assigned contractor.
- The assignment commencement timestamp.
- The assignment ending timestamp, where applicable.
- The responsible assigning actor.
- The applicable reassignment or ending reason.

**Exceptions**

None.

**Violation Handling**

Prevent operations that erase required assignment
history.

**Verification Criteria**

- Previous contractor assignments remain traceable.
- Effective and historical assignments are distinguishable.
- Reassignment does not overwrite the original contractor.

### BR-MNT-026 - Contractor Work Order Access

**Rule Statement**

A contractor may only access work order information
within the scope of an authorised contractor assignment
or an explicitly permitted historical access policy.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Contractor, Work Order,
  Contractor Assignment
- **Requirement References:** FR-MNT-006, FR-IAM-009,
  FR-AGY-009
- **User Story References:** US-MNT-011
- **Related Business Rules:** BR-GLB-010, BR-GLB-012,
  BR-GLB-035

**Conditions**

- Active work order access requires an eligible
  effective assignment.
- Contractors may retrieve information necessary
  for their assigned maintenance responsibilities.
- Unrelated tenancy, financial and internal agency
  information must not be disclosed.
- Historical access must not grant active operational
  modification permissions.
- Assignment access must be evaluated independently
  for each agency.

**Exceptions**

Explicitly authorised historical access may be
retained according to the applicable access policy.

**Violation Handling**

Deny unauthorised retrieval or modification without
disclosing protected maintenance information.

**Verification Criteria**

- Contractors can retrieve assigned work orders.
- Unassigned work orders remain inaccessible.
- Unrelated property and tenancy information remains
  protected.
- Previous contractors cannot perform operations
  requiring active assignments.

## 8. Maintenance Scheduling

### BR-MNT-027 - Maintenance Scheduling Eligibility

**Rule Statement**

Maintenance scheduling may only occur against a work
order that remains eligible for planned maintenance
activity.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Work Order,
  Maintenance Schedule
- **Requirement References:** FR-MNT-007
- **User Story References:** US-MNT-012
- **Related Business Rules:** BR-MNT-022

**Conditions**

- The work order must exist.
- The work order must not be completed or cancelled.
- The scheduling actor must possess the required
  permissions.
- Contractor scheduling operations require an eligible
  effective assignment.
- Scheduling must not independently establish a
  contractor assignment.

**Exceptions**

Authorised agency staff may establish a provisional
schedule before contractor assignment.

**Violation Handling**

Reject scheduling operations against ineligible
work orders.

**Verification Criteria**

- Eligible work orders can receive schedules.
- Completed and cancelled work orders cannot receive
  new operational schedules.
- Scheduling does not implicitly assign a contractor.

### BR-MNT-028 - Maintenance Schedule Validity

**Rule Statement**

Maintenance scheduling information must represent
a valid and internally consistent planned maintenance
date or time period.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Maintenance Schedule
- **Requirement References:** FR-MNT-007, DR-VAL-004
- **User Story References:** US-MNT-012
- **Related Business Rules:** BR-GLB-013, BR-GLB-014,
  BR-GLB-016

**Conditions**

- Scheduled dates must be valid calendar dates.
- Scheduled time periods must possess valid boundaries.
- Where start and end timestamps are supplied, the
  end must occur after the start.
- Planned maintenance dates must remain distinguishable
  from actual commencement and completion timestamps.
- New operational schedules must not be established
  retrospectively through ordinary scheduling.

**Exceptions**

Authorised historical recording may capture previously
performed maintenance without representing it as
a new future schedule.

**Violation Handling**

Reject invalid or inconsistent scheduling information.

**Verification Criteria**

- Valid maintenance schedules are accepted.
- Invalid date and time boundaries are rejected.
- Planned and actual maintenance timestamps remain
  distinguishable.

### BR-MNT-029 - Maintenance Schedule Modification

**Rule Statement**

Maintenance schedule changes must preserve the
consistency and accountability of the affected
maintenance activity.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Maintenance Schedule,
  Work Order
- **Requirement References:** FR-MNT-007, DR-AUD-002
- **User Story References:** US-MNT-012
- **Related Business Rules:** BR-MNT-027, BR-MNT-028

**Conditions**

- The work order must remain eligible for scheduling.
- The replacement schedule must be valid.
- Material rescheduling and cancellation decisions
  must remain traceable.
- Contractor reassignment must trigger review of
  affected scheduling commitments.
- Notifications must follow the applicable communication
  rules where implemented.

**Exceptions**

None.

**Violation Handling**

Reject invalid schedule modifications and preserve
the existing effective schedule.

**Verification Criteria**

- Valid schedules can be modified.
- Previous material scheduling decisions remain
  traceable.
- Invalid modifications preserve existing information.

## 9. Maintenance Progress and Completion

### BR-MNT-030 - Maintenance Progress Reporting Eligibility

**Rule Statement**

Maintenance progress may only be recorded by authorised
agency staff or an eligible contractor assigned to
the relevant work order.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Work Order,
  Maintenance Progress Record, Contractor Assignment
- **Requirement References:** FR-MNT-008, FR-MNT-006
- **User Story References:** US-MNT-013
- **Related Business Rules:** BR-MNT-026, BR-MNT-022

**Conditions**

- The work order must permit progress reporting.
- Contractors must possess an effective assignment.
- Agency staff must possess the required permissions.
- Progress updates must not establish unsupported
  lifecycle transitions.
- Terminal work orders must not receive ordinary
  progress updates.

**Exceptions**

Authorised historical corrections may be recorded
through an explicitly supported correction process.

**Violation Handling**

Reject unauthorised or lifecycle-prohibited progress
updates.

**Verification Criteria**

- Assigned contractors can record progress.
- Authorised agency staff can record progress.
- Previous contractors cannot record active progress.
- Terminal work orders reject ordinary progress updates.

### BR-MNT-031 - Maintenance Progress Record Accountability

**Rule Statement**

Every maintenance progress record must remain
attributable to its originating work order, author
and recording timestamp.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Progress Record,
  Work Order, User
- **Requirement References:** FR-MNT-008, FR-MNT-009,
  DR-AUD-002
- **User Story References:** US-MNT-013, US-MNT-016
- **Related Business Rules:** BR-GLB-028, BR-GLB-033

**Conditions**

A progress record must identify:

- The associated work order.
- The recording actor.
- The recording timestamp.
- The progress information or reported outcome.
- Any associated lifecycle transition.

Where an actual activity timestamp is recorded,
it must remain distinguishable from the recording
timestamp.

**Exceptions**

None.

**Violation Handling**

Reject progress records lacking mandatory
accountability information.

**Verification Criteria**

- Progress records remain attributable.
- Actual activity and recording timestamps remain
  distinguishable.
- Historical progress remains retained after
  contractor reassignment.

### BR-MNT-032 - Work Order Completion Reporting

**Rule Statement**

An eligible assigned contractor or authorised agency
staff member may report that maintenance work has
been completed, but completion reporting does not
independently establish confirmed completion.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Work Order,
  Maintenance Progress Record
- **Requirement References:** FR-MNT-008
- **User Story References:** US-MNT-013, US-MNT-015
- **Related Business Rules:** BR-MNT-022, BR-MNT-033

**Conditions**

- The work order must be eligible for completion
  reporting.
- The reporting actor must be authorised.
- The reported completion outcome must be recorded.
- The reported completion timestamp must be retained.
- The work order must enter the Awaiting Confirmation
  state.

**Exceptions**

Authorised agency staff may report and confirm
completion within one business operation provided
both decisions and their required information
remain distinguishable.

**Violation Handling**

Reject invalid completion reporting operations.

**Verification Criteria**

- Eligible contractors can report work completion.
- Completion reporting establishes Awaiting Confirmation.
- Contractor reporting does not establish final
  agency confirmation.
- Reported completion information remains traceable.

### BR-MNT-033 - Work Order Completion Confirmation

**Rule Statement**

A work order may only enter the Completed state
following an authorised agency completion
confirmation decision.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Work Order,
  Maintenance Completion Record
- **Requirement References:** FR-MNT-008, DR-AUD-002
- **User Story References:** US-MNT-015
- **Related Business Rules:** BR-MNT-032, BR-MNT-035

**Conditions**

- The work order must be awaiting completion
  confirmation.
- The confirming actor must possess the required
  agency permissions.
- The reported maintenance outcome must be reviewed.
- The confirmation outcome and timestamp must be
  retained.
- The effective operational contractor assignment
  must end consistently with confirmed completion.

Where the reported outcome is insufficient, authorised
staff may return the work order to In Progress with
a recorded reason.

**Exceptions**

Reporting and confirmation may occur within one
authorised operation as defined by BR-MNT-032.

**Violation Handling**

Reject unauthorised or lifecycle-prohibited completion
confirmation.

**Verification Criteria**

- Authorised agency staff can confirm eligible work.
- Contractors cannot independently confirm final
  completion.
- Insufficient work may be returned for further action.
- Repeated confirmation does not establish duplicate
  completion outcomes.

### BR-MNT-034 - Maintenance Request Completion Eligibility

**Rule Statement**

A maintenance request may only be completed when
its overall maintenance outcome has been reviewed
and all associated work requiring resolution has
been appropriately addressed.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order
- **Requirement References:** FR-MNT-008
- **User Story References:** US-MNT-014, US-MNT-015
- **Related Business Rules:** BR-MNT-020, BR-MNT-033

**Conditions**

- The request must have received maintenance approval.
- No unresolved operational work orders may remain.
- Required work orders must have received confirmed
  completion.
- Cancelled work orders must have an accepted
  cancellation disposition.
- Authorised agency staff must confirm that the
  reported maintenance issue has been resolved.
- The request completion outcome must be retained.

A cancelled work order does not independently
represent successfully completed maintenance.

**Exceptions**

An approved request may be completed without a work
order where authorised staff record a valid resolution
that did not require contractor work.

**Violation Handling**

Reject request completion while required maintenance
work remains unresolved.

**Examples**

- A plumbing work order is completed while a plastering
  work order remains in progress. The request cannot
  yet be completed.
- All required work orders are completed and agency
  staff confirm resolution. The request may be completed.
- A contractor work order is cancelled because it is
  no longer required. The cancellation reason must be
  considered during request completion.

**Verification Criteria**

- Requests with outstanding work cannot be completed.
- Completion of one work order does not automatically
  complete its originating request.
- Cancelled work is not treated as completed work.
- Valid no-work-order resolutions remain attributable.

### BR-MNT-035 - Maintenance Completion Accountability

**Rule Statement**

Maintenance completion must retain sufficient
information to distinguish reported completion,
confirmed completion and the resulting maintenance
outcome.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, Maintenance Completion Record
- **Requirement References:** FR-MNT-008, FR-MNT-009,
  DR-AUD-002
- **User Story References:** US-MNT-015, US-MNT-016
- **Related Business Rules:** BR-MNT-032, BR-MNT-033,
  BR-MNT-034

**Conditions**

Where applicable, completion information must retain:

- The reporting actor.
- The reported completion timestamp.
- The reported maintenance outcome.
- The confirming agency staff member.
- The confirmation timestamp.
- The confirmed maintenance outcome.
- Supporting completion information.

Confirmation must not silently overwrite the
original reported outcome.

**Exceptions**

None.

**Violation Handling**

Reject completion operations lacking mandatory
accountability information.

**Verification Criteria**

- Reported and confirmed completion remain
  distinguishable.
- Completion actors and timestamps remain retained.
- Historical completion outcomes remain retrievable.

## 10. Maintenance Cancellation and Reopening

### BR-MNT-036 - Work Order Cancellation

**Rule Statement**

A work order may only be cancelled by an authorised
actor while cancellation remains permitted by its
effective lifecycle state.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Work Order,
  Contractor Assignment, Maintenance Schedule
- **Requirement References:** FR-MNT-005, FR-MNT-009
- **User Story References:** US-MNT-009
- **Related Business Rules:** BR-MNT-022, BR-MNT-025

**Conditions**

- The work order must be eligible for cancellation.
- A cancellation reason must be recorded.
- Effective operational assignments must end.
- Outstanding operational schedules must be cancelled
  or otherwise resolved.
- Historical progress and assignment information
  must remain retained.
- The originating maintenance request must remain
  independently evaluated.

**Exceptions**

Completed work orders must not be cancelled through
ordinary cancellation.

**Violation Handling**

Reject prohibited cancellation operations and
preserve existing maintenance information.

**Verification Criteria**

- Eligible work orders can be cancelled.
- Cancellation reasons remain retained.
- Active assignment permissions cease.
- Historical maintenance activity remains available.
- Work order cancellation does not automatically
  complete or cancel the originating request.

### BR-MNT-037 - Maintenance Request Cancellation

**Rule Statement**

A maintenance request may only be cancelled when
the operation preserves the consistency of all
associated maintenance work.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order
- **Requirement References:** FR-MNT-002, FR-MNT-008,
  FR-MNT-009
- **User Story References:** US-MNT-003, US-MNT-016
- **Related Business Rules:** BR-MNT-010, BR-MNT-036

**Conditions**

- The request must be in an eligible lifecycle state.
- The cancelling actor must be authorised.
- A cancellation reason must be recorded.
- Outstanding work orders must first be appropriately
  resolved.
- Previously completed work orders must remain
  historically retained.
- Cancellation must not erase existing financial
  obligations or maintenance activity.

**Exceptions**

A controlled cancellation operation may cancel
eligible outstanding work orders within the same
atomic business operation.

**Violation Handling**

Reject cancellation where unresolved work orders
would remain in an inconsistent state.

**Verification Criteria**

- Eligible maintenance requests can be cancelled.
- Unresolved work orders prevent ordinary cancellation.
- Completed work remains historically retained.
- Cancellation does not erase financial obligations.

### BR-MNT-038 - Maintenance Reopening

**Rule Statement**

Where maintenance reopening is supported, a terminal
maintenance request may only be reopened through an
explicitly authorised and traceable reopening decision.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Maintenance Request
- **Requirement References:** FR-MNT-002, FR-MNT-008,
  FR-MNT-009
- **User Story References:** US-MNT-003, US-MNT-014
- **Related Business Rules:** BR-MNT-010, BR-GLB-026

**Conditions**

Under the proposed reopening policy:

- Only completed maintenance requests may be reopened.
- A reopening reason must be recorded.
- Previous completion information must remain retained.
- The request must return to Under Assessment.
- Previously completed or cancelled work orders must
  remain in their historical terminal states.
- Further maintenance work requires new eligible
  work orders.

**Exceptions**

If reopening is not included in the MVP, a new
maintenance request must be established for further
maintenance activity.

The new request may reference the previous request
where such relationships are supported.

**Violation Handling**

Reject unsupported or unauthorised reopening
operations.

**Verification Criteria**

- Reopening requires explicit authorisation.
- Previous completion history remains retained.
- Reopening does not reactivate historical work orders.
- Reopened requests require renewed assessment.

## 11. Maintenance History and Access

### BR-MNT-039 - Maintenance Historical Record Preservation

**Rule Statement**

Maintenance records must remain historically
traceable following completion, rejection,
cancellation, reassignment or relevant stakeholder
relationship changes.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, Contractor Assignment,
  Maintenance Progress Record
- **Requirement References:** FR-MNT-009, DR-RET-002
- **User Story References:** US-MNT-016
- **Related Business Rules:** BR-GLB-026, BR-GLB-027,
  BR-GLB-032

**Conditions**

Historical maintenance information must retain
applicable:

- Original request information.
- Property and rental unit associations.
- Assessment decisions.
- Priority changes.
- Approval and rejection decisions.
- Work order information.
- Contractor assignment history.
- Progress records.
- Completion outcomes.
- Cancellation and reopening decisions.

Historical records remain subject to applicable
retention, privacy and access requirements.

**Exceptions**

Approved retention and disposal processes may remove
information when permitted by applicable rules.

**Violation Handling**

Prevent ordinary operations that erase required
maintenance history.

**Verification Criteria**

- Completed maintenance remains historically retrievable.
- Cancelled maintenance remains historically retrievable.
- Reassignment does not erase previous contractor history.
- Property archival does not silently remove maintenance
  records.

### BR-MNT-040 - Maintenance Stakeholder Access

**Rule Statement**

Maintenance information must only be disclosed to
stakeholders possessing an applicable authorised
relationship to the maintenance activity.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, User, Stakeholder Association
- **Requirement References:** FR-MNT-002, FR-MNT-009,
  FR-IAM-009
- **User Story References:** US-MNT-002, US-MNT-011,
  US-MNT-014, US-MNT-016
- **Related Business Rules:** BR-GLB-002, BR-GLB-010,
  BR-MNT-026

**Conditions**

- Agency staff access must respect agency permissions
  and resource responsibilities.
- Property owner access must respect applicable
  ownership associations.
- Tenant access must respect applicable tenancy
  associations and maintenance relevance.
- Contractor access must respect work order assignment
  boundaries.
- Internal agency assessments and sensitive stakeholder
  information must not be universally disclosed.
- Historical record retention does not independently
  establish historical access eligibility.

**Exceptions**

Explicitly authorised historical access may be
provided under the applicable historical access
policy.

**Violation Handling**

Deny unauthorised access without disclosing protected
maintenance information.

**Verification Criteria**

- Eligible stakeholders can retrieve permitted records.
- Unrelated property maintenance remains inaccessible.
- Contractors cannot access unrelated work orders.
- Cross-agency maintenance disclosure is prevented.
- Sensitive information remains protected independently
  of general record access.

## 12. Maintenance Operational Consistency

### BR-MNT-041 - Maintenance Operation Atomicity

**Rule Statement**

Maintenance operations affecting multiple dependent
business records must complete atomically wherever
partial completion would establish an inconsistent
maintenance state.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, Contractor Assignment,
  Maintenance Progress Record
- **Requirement References:** NFR-REL-001, DR-INT-004
- **User Story References:** US-MNT-010, US-MNT-015
- **Related Business Rules:** BR-GLB-021

**Conditions**

Atomic maintenance operations include:

- Contractor reassignment.
- Work order completion confirmation.
- Work order cancellation affecting assignments.
- Maintenance request cancellation affecting
  associated work orders.
- Lifecycle transitions requiring historical records.

**Exceptions**

Independent external notification delivery may
occur separately following successful completion
of the originating business operation.

**Violation Handling**

Prevent partial maintenance changes from becoming
effective.

**Verification Criteria**

- Failed reassignment preserves the original assignment.
- Failed completion does not establish partial outcomes.
- Failed cancellation preserves consistent maintenance
  states.

### BR-MNT-042 - Concurrent Maintenance Operation Consistency

**Rule Statement**

Concurrent maintenance operations must preserve all
applicable maintenance lifecycle, assignment and
relationship constraints.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, Contractor Association,
  Contractor Assignment
- **Requirement References:** NFR-REL-002, DR-INT-004
- **User Story References:** US-MNT-010, US-MNT-013,
  US-MNT-015
- **Related Business Rules:** BR-GLB-022

**Conditions**

Consistency must be preserved during concurrent:

- Contractor assignment attempts.
- Contractor reassignment attempts.
- Contractor deactivation and assignment operations.
- Work order completion and cancellation operations.
- Maintenance request completion and work order
  creation operations.
- Conflicting maintenance lifecycle transitions.

**Exceptions**

None.

**Violation Handling**

Reject or safely resolve conflicting operations
without establishing invalid effective states.

**Verification Criteria**

- Concurrent assignment preserves assignment cardinality.
- A contractor cannot become ineligible while receiving
  an inconsistent new assignment.
- A work order cannot become both completed and cancelled.
- A completed maintenance request cannot contain a
  newly created unresolved work order.

### BR-MNT-043 - Duplicate Maintenance Operation Prevention

**Rule Statement**

Repeated execution of the same identifiable maintenance
operation must not establish duplicate effective
maintenance outcomes.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, Contractor Assignment,
  Maintenance Completion Record
- **Requirement References:** NFR-REL-003
- **User Story References:** US-MNT-001, US-MNT-010,
  US-MNT-015
- **Related Business Rules:** BR-GLB-023

**Conditions**

Duplicate prevention applies to identifiable retries
of operations including:

- Maintenance request submission.
- Work order creation.
- Contractor assignment.
- Completion reporting.
- Completion confirmation.
- Maintenance cancellation.

Independent maintenance issues must not be treated
as duplicates solely because they possess similar
descriptions.

**Exceptions**

Distinct authorised operations may establish separate
maintenance records where appropriate.

**Violation Handling**

Return the existing logical operation result or
reject conflicting duplicate execution.

**Verification Criteria**

- Retried submissions do not create duplicate requests.
- Repeated assignments do not create duplicate effective
  relationships.
- Repeated completion confirmation does not establish
  duplicate completion outcomes.
- Distinct maintenance issues remain independently
  recordable.

### BR-MNT-044 - Maintenance Financial Independence

**Rule Statement**

Maintenance lifecycle operations must not independently
establish, settle, reverse or remove financial
obligations unless an explicitly defined financial
business operation authorises that consequence.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, Expense, Contractor Invoice
- **Requirement References:** FR-MNT-008, FR-FIN-010,
  FR-FIN-011
- **User Story References:** US-MNT-015
- **Related Business Rules:** BR-GLB-036

**Conditions**

- Work order completion does not automatically indicate
  contractor payment.
- Maintenance request completion does not indicate
  invoice settlement.
- Work order cancellation does not automatically
  reverse an existing financial obligation.
- Contractor invoices and maintenance expenses must
  follow the applicable financial management rules
  when those capabilities are implemented.

**Exceptions**

Explicitly defined financial integration operations
may establish financial consequences in accordance
with the applicable financial business rules.

**Verification Criteria**

- Maintenance completion does not create an unsupported
  payment transaction.
- Maintenance cancellation does not erase financial
  records.
- Maintenance and financial statuses remain independently
  represented.

### BR-MNT-045 - Maintenance Notification Consistency

**Rule Statement**

Where maintenance notifications are supported,
notifications representing successful maintenance
operations must only originate from successfully
completed business operations.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, Contractor Assignment, Notification
- **Requirement References:** FR-MNT-008, FR-COM-004,
  NFR-REL-001
- **User Story References:** US-MNT-010, US-MNT-015,
  US-COM-005
- **Related Business Rules:** BR-GLB-024

**Conditions**

Potential maintenance notification events include:

- Maintenance request submission.
- Maintenance approval or rejection.
- Contractor assignment or reassignment.
- Maintenance scheduling changes.
- Maintenance completion reporting.
- Maintenance completion confirmation.
- Maintenance cancellation.

Notifications must:

- Identify the applicable maintenance event.
- Target eligible recipients.
- Respect stakeholder information access boundaries.
- Avoid duplicate delivery of the same logical
  notification where duplicate prevention applies.

**Exceptions**

Failure notifications may be generated independently
where they accurately represent a failed operation.

**Violation Handling**

Prevent misleading success notifications and
unauthorised maintenance disclosures.

**Verification Criteria**

- Failed maintenance operations do not generate
  success notifications.
- Eligible recipients receive applicable notifications.
- Duplicate operation retries do not establish
  duplicate logical notifications.
- Notification content respects maintenance access
  restrictions.

## 13. Maintenance Lifecycle Specifications

### 13.1 Maintenance Request Lifecycle

The following table defines the proposed permitted
maintenance request lifecycle transitions.

| Current State    | Operation or Event                    | Resulting State  | Preconditions                                | Business Rule References |
|------------------|---------------------------------------|------------------|----------------------------------------------|--------------------------|
| None             | Submit request                        | Submitted        | Valid submission and stakeholder eligibility | BR-MNT-001, BR-MNT-004   |
| Submitted        | Begin assessment                      | Under Assessment | Authorised agency staff                      | BR-MNT-006               |
| Under Assessment | Approve request                       | Approved         | Valid assessment and approval                | BR-MNT-008               |
| Under Assessment | Reject request                        | Rejected         | Valid rejection reason                       | BR-MNT-009               |
| Approved         | Maintenance work commences            | In Progress      | Eligible work order commencement             | BR-MNT-010, BR-MNT-022   |
| Approved         | Confirm resolution without work order | Completed        | Valid recorded resolution                    | BR-MNT-034               |
| Approved         | Confirm overall resolution            | Completed        | All completion conditions satisfied          | BR-MNT-034               |
| In Progress      | Confirm overall resolution            | Completed        | All required work resolved                   | BR-MNT-034               |
| Submitted        | Cancel request                        | Cancelled        | Valid cancellation                           | BR-MNT-037               |
| Under Assessment | Cancel request                        | Cancelled        | Valid cancellation                           | BR-MNT-037               |
| Approved         | Cancel request                        | Cancelled        | Outstanding work appropriately resolved      | BR-MNT-037               |
| In Progress      | Cancel request                        | Cancelled        | Outstanding work appropriately resolved      | BR-MNT-037               |
| Completed        | Reopen request                        | Under Assessment | Reopening supported and authorised           | BR-MNT-038               |

Transitions not explicitly permitted by this table
must be rejected.

Assessment and approval may occur within one
authorised operation provided the required intermediate
assessment information remains recorded.

### 13.2 Work Order Lifecycle

| Current State         | Operation or Event   | Resulting State       | Preconditions                                           | Business Rule References |
|-----------------------|----------------------|-----------------------|---------------------------------------------------------|--------------------------|
| None                  | Create work order    | Created               | Approved eligible request                               | BR-MNT-017               |
| Created               | Assign contractor    | Assigned              | Eligible contractor                                     | BR-MNT-013, BR-MNT-023   |
| Assigned              | Reassign contractor  | Assigned              | Eligible replacement contractor                         | BR-MNT-024               |
| Assigned              | Remove assignment    | Created               | Authorised unassignment before commencement             | BR-MNT-023, BR-MNT-025   |
| Assigned              | Commence work        | In Progress           | Effective contractor assignment                         | BR-MNT-022, BR-MNT-030   |
| In Progress           | Record progress      | In Progress           | Authorised progress update                              | BR-MNT-030               |
| In Progress           | Reassign contractor  | In Progress           | Valid handover and replacement assignment               | BR-MNT-024               |
| In Progress           | Report completion    | Awaiting Confirmation | Valid completion report                                 | BR-MNT-032               |
| Awaiting Confirmation | Request further work | In Progress           | Authorised review and recorded reason                   | BR-MNT-033               |
| Awaiting Confirmation | Confirm completion   | Completed             | Authorised completion confirmation                      | BR-MNT-033               |
| Created               | Cancel work order    | Cancelled             | Valid cancellation                                      | BR-MNT-036               |
| Assigned              | Cancel work order    | Cancelled             | Valid cancellation and assignment resolution            | BR-MNT-036               |
| In Progress           | Cancel work order    | Cancelled             | Valid cancellation and recorded outcome                 | BR-MNT-036               |
| Awaiting Confirmation | Cancel work order    | Cancelled             | Authorised exceptional cancellation and recorded reason | BR-MNT-036               |

Completed and Cancelled are terminal work order
states under the proposed MVP lifecycle.

Further maintenance work must be represented by a
new eligible work order rather than reactivating a
historical terminal work order.

### 13.3 Contractor Association Lifecycle

| Current State | Operation              | Resulting State | Preconditions                              |
|---------------|------------------------|-----------------|--------------------------------------------|
| None          | Establish association  | Active          | Valid contractor and agency relationship   |
| Active        | Deactivate association | Inactive        | Outstanding assignments resolved           |
| Inactive      | Reactivate association | Active          | Current eligibility requirements satisfied |

Contractor association state must remain independent
of individual work order states and global user
account status.

### 13.4 Lifecycle Independence

Maintenance requests, work orders, contractor
associations, contractor assignments and maintenance
schedules represent distinct business concepts.

The following consequences must not be inferred
solely from another entity's state:

- Request approval does not indicate work commencement.
- Contractor assignment does not indicate work commencement.
- Scheduling does not indicate work commencement.
- Work completion reporting does not indicate confirmed
  completion.
- Work order completion does not independently indicate
  request completion.
- Request cancellation does not erase completed work.
- Contractor deactivation does not erase assignment history.
- Maintenance completion does not indicate financial
  settlement.

## 14. Maintenance Derivation and Operational Conventions

### 14.1 Outstanding Work Orders

A work order is operationally outstanding when its
effective lifecycle state is one of:

- Created.
- Assigned.
- In Progress.
- Awaiting Confirmation.

Completed and Cancelled work orders are not
operationally outstanding.

Cancelled work orders must remain distinguishable
from successfully completed work orders.

### 14.2 Effective Contractor Assignment

An effective contractor assignment is an assignment
that has commenced and has not ended.

Assignment effectiveness must be evaluated using
the applicable temporal business rules.

Historical assignments must not be interpreted as
effective assignments.

### 14.3 Maintenance Request Progress

Maintenance request progress must be evaluated using
its effective lifecycle state and associated work
order information.

The existence of a completed work order does not
independently establish that the originating request
has been resolved.

A maintenance request may remain In Progress after
all associated work orders have reached terminal
states while awaiting an authorised overall
resolution decision.

### 14.4 Work Order Completion Percentage

Where work order completion percentages are
presented, the proposed calculation is:

    Completion Percentage =
        Completed Work Orders
        / Non-Cancelled Work Orders
        × 100

The following conditions apply:

- Only work orders belonging to the relevant
  maintenance request are included.
- Cancelled work orders are excluded from both
  the numerator and denominator.
- A zero denominator produces an undefined or
  not-applicable result.
- The percentage represents work order completion,
  not overall maintenance request resolution.
- The calculation does not weight work orders by
  complexity, cost or required effort.

Example:

| Work Order | State       |
|------------|-------------|
| WO-001     | Completed   |
| WO-002     | Completed   |
| WO-003     | In Progress |
| WO-004     | Cancelled   |

    Completion Percentage = 2 / 3 × 100
                          = 66.67%

This metric is optional and does not introduce a
mandatory MVP reporting capability.

### 14.5 Maintenance Priority and Legal Obligations

Maintenance priority classifications represent
EstateCore operational classifications.

They must not be treated as independently establishing:

- Statutory urgent repair classifications.
- Legally prescribed repair deadlines.
- Property entry authorisation.
- Contractor licensing compliance.
- Tenant reimbursement entitlements.

Applicable jurisdiction-specific obligations must
be independently validated before being represented
as enforceable legal business rules.

### 14.6 Scheduling Conventions

Basic MVP maintenance scheduling records planned
maintenance activity.

It does not establish:

- Automated contractor availability verification.
- Workforce capacity optimisation.
- Route planning.
- Guaranteed contractor attendance.
- Automatic property entry authorisation.
- Automated statutory notice compliance.

These capabilities require separately defined
requirements and business rules.

## 15. Requirement Traceability

| Requirement | Business Rule References                                                               |
|-------------|----------------------------------------------------------------------------------------|
| FR-MNT-001  | BR-MNT-001–004, BR-MNT-043                                                             |
| FR-MNT-002  | BR-MNT-005, BR-MNT-010, BR-MNT-037, BR-MNT-038, BR-MNT-040                             |
| FR-MNT-003  | BR-MNT-006–010, BR-MNT-017                                                             |
| FR-MNT-004  | BR-MNT-011–016                                                                         |
| FR-MNT-005  | BR-MNT-017–022, BR-MNT-036                                                             |
| FR-MNT-006  | BR-MNT-013, BR-MNT-014, BR-MNT-023–026, BR-MNT-030                                     |
| FR-MNT-007  | BR-MNT-027–029                                                                         |
| FR-MNT-008  | BR-MNT-010, BR-MNT-022, BR-MNT-030–035, BR-MNT-037, BR-MNT-038, BR-MNT-044, BR-MNT-045 |
| FR-MNT-009  | BR-MNT-005, BR-MNT-009, BR-MNT-021, BR-MNT-025, BR-MNT-031, BR-MNT-035–040             |
| FR-AGY-009  | BR-MNT-002, BR-MNT-016, BR-MNT-026                                                     |
| FR-IAM-009  | BR-MNT-001, BR-MNT-026, BR-MNT-040                                                     |
| FR-FIN-010  | BR-MNT-044                                                                             |
| FR-FIN-011  | BR-MNT-044                                                                             |
| FR-COM-004  | BR-MNT-045                                                                             |
| DR-INT-003  | BR-MNT-012                                                                             |
| DR-INT-004  | BR-MNT-003, BR-MNT-018, BR-MNT-020, BR-MNT-023, BR-MNT-041, BR-MNT-042                 |
| DR-ISO-001  | BR-MNT-002                                                                             |
| DR-ISO-002  | BR-MNT-018                                                                             |
| DR-VAL-001  | BR-MNT-004, BR-MNT-019                                                                 |
| DR-VAL-004  | BR-MNT-004, BR-MNT-028                                                                 |
| DR-RET-002  | BR-MNT-039                                                                             |
| DR-AUD-002  | BR-MNT-024, BR-MNT-025, BR-MNT-029, BR-MNT-031, BR-MNT-033, BR-MNT-035                 |
| NFR-REL-001 | BR-MNT-024, BR-MNT-041, BR-MNT-045                                                     |
| NFR-REL-002 | BR-MNT-023, BR-MNT-042                                                                 |
| NFR-REL-003 | BR-MNT-043                                                                             |

Detailed user story traceability is established
within the individual business rule attributes.

## 16. Domain Dependencies

### 16.1 Agency and Organisation Management

Maintenance operations depend on:

- Valid agency contexts.
- Agency data isolation.
- Eligible agency memberships.
- Agency-specific operational permissions.

### 16.2 User and Access Management

Maintenance operations depend on:

- Authenticated user identities.
- Role-based authorisation.
- Resource-level access restrictions.
- Stakeholder association eligibility.
- Effective access revocation.

### 16.3 Property and Portfolio Management

Maintenance operations depend on:

- Valid property records.
- Valid rental unit relationships.
- Property ownership associations.
- Property manager responsibilities.
- Property lifecycle eligibility.

### 16.4 Tenancy Management

Tenant maintenance operations depend on:

- Valid tenancy associations.
- Applicable tenancy effective periods.
- Rental unit context.
- Historical tenant access restrictions.

### 16.5 Financial Management

Financial management may consume maintenance
information for:

- Maintenance expense recording.
- Contractor invoice management.
- Property financial reporting.

These integrations must not introduce a mandatory
dependency on Post-MVP financial functionality
for core MVP maintenance operations.

### 16.6 Communication and Notifications

Maintenance operations may establish contextual
communication and notification events.

Maintenance operations must remain consistent
when optional notification functionality is
unavailable or deferred.

### 16.7 Inspection Management

Future inspection functionality may establish
maintenance requests originating from inspection
findings.

Inspection-originated maintenance requests must
remain subject to the applicable maintenance
eligibility, assessment and approval rules.

### 16.8 Reporting and Analytics

Maintenance information may support:

- Outstanding maintenance reporting.
- Maintenance priority reporting.
- Contractor assignment reporting.
- Maintenance completion reporting.
- Historical maintenance analysis.

Reporting must consume authoritative maintenance
information and preserve stakeholder access
boundaries.

## 17. Unresolved Business Decisions

The following decisions require confirmation before
the affected business rules are considered final.

| Identifier | Decision                                                   | Related Business Rules             | Proposed Direction                                                                    | Status     |
|------------|------------------------------------------------------------|------------------------------------|---------------------------------------------------------------------------------------|------------|
| BD-MNT-001 | Maintenance request lifecycle states                       | BR-MNT-010                         | Submitted, Under Assessment, Approved, In Progress, Completed, Rejected and Cancelled | Proposed   |
| BD-MNT-002 | Work order lifecycle states                                | BR-MNT-022                         | Created, Assigned, In Progress, Awaiting Confirmation, Completed and Cancelled        | Proposed   |
| BD-MNT-003 | Maintenance priority classifications                       | BR-MNT-007                         | Low, Medium, High and Urgent                                                          | Proposed   |
| BD-MNT-004 | Work order cardinality                                     | BR-MNT-020                         | Multiple work orders per maintenance request                                          | Proposed   |
| BD-MNT-005 | Effective contractor assignment cardinality                | BR-MNT-023                         | One effective contractor per work order                                               | Proposed   |
| BD-MNT-006 | Contractor deactivation with outstanding assignments       | BR-MNT-014                         | Require assignment resolution before ordinary deactivation                            | Proposed   |
| BD-MNT-007 | Maintenance completion without work orders                 | BR-MNT-034                         | Permit authorised recorded resolutions                                                | Proposed   |
| BD-MNT-008 | Maintenance reopening                                      | BR-MNT-038                         | Permit controlled reopening of completed requests if included in MVP                  | Proposed   |
| BD-MNT-009 | Contractor historical access                               | BR-MNT-026, BR-MNT-040             | Restrict historical access to explicitly authorised information                       | Unresolved |
| BD-MNT-010 | Maintenance scheduling conflicts                           | BR-MNT-028, BR-MNT-029             | Basic scheduling without advanced availability optimisation                           | Proposed   |
| BD-MNT-011 | Urgent maintenance approval process                        | BR-MNT-007, BR-MNT-008, BR-MNT-017 | Expedited assessment and approval without implicit bypass                             | Proposed   |
| BD-MNT-012 | Maintenance attachment requirements                        | BR-MNT-004                         | Optional supporting evidence unless a specific operation requires it                  | Proposed   |
| BD-MNT-013 | Jurisdiction-specific maintenance obligations              | BR-MNT-007, BR-MNT-027             | Validate applicable Victorian residential tenancy obligations separately              | Unresolved |
| BD-MNT-014 | Maintenance notification event coverage                    | BR-MNT-045                         | Establish a defined set of supported operational events                               | Unresolved |
| BD-MNT-015 | Maintenance progress percentage                            | Section 14.4                       | Optional unweighted work order completion metric                                      | Proposed   |
| BD-MNT-016 | Agency-performed maintenance without contractor assignment | BR-MNT-023, BR-MNT-034             | Support recorded direct resolution initially; assess internal work orders separately  | Proposed   |
| BD-MNT-017 | Maintenance historical correction process                  | BR-MNT-005, BR-MNT-021, BR-MNT-030 | Preserve original outcomes through attributable corrections                           | Unresolved |

Unresolved decisions must not be silently resolved
through implementation choices.

Decisions affecting approved requirements or release
scope must be reviewed against the corresponding
planning specifications.

## 18. Verification Summary

### 18.1 Structural Verification

Verification must establish that:

- Maintenance requests possess valid agency ownership.
- Property and rental unit relationships remain consistent.
- Work orders belong to valid maintenance requests.
- Contractor associations remain organisationally consistent.
- Effective contractor assignment cardinality is preserved.
- Historical relationships remain retained.

### 18.2 Lifecycle Verification

Verification must establish that:

- Maintenance request transitions follow the defined
  lifecycle.
- Work order transitions follow the defined lifecycle.
- Contractor association transitions remain valid.
- Invalid transitions are rejected.
- Completion reporting and confirmation remain distinct.
- Cancellation preserves related record consistency.
- Reopening does not erase historical outcomes.

### 18.3 Authorisation Verification

Verification must establish that:

- Only eligible stakeholders can submit maintenance
  requests.
- Only authorised staff can assess and approve requests.
- Only eligible contractors can receive assignments.
- Contractors cannot access unrelated work orders.
- Contractors cannot independently confirm final
  maintenance completion.
- Assignment revocation removes applicable active access.
- Cross-agency maintenance access is prevented.

### 18.4 Temporal Verification

Verification must establish that:

- Maintenance schedules contain valid temporal information.
- Effective assignment periods remain consistent.
- Historical assignment periods remain distinguishable.
- Reported and confirmed completion timestamps remain
  distinguishable.
- Planned and actual maintenance activity remain
  distinguishable.

### 18.5 Operational Consistency Verification

Verification must establish that:

- Failed maintenance operations do not establish
  partial changes.
- Concurrent assignment operations preserve cardinality.
- Concurrent completion and cancellation operations
  preserve valid lifecycle states.
- Concurrent contractor deactivation and assignment
  operations preserve eligibility.
- Repeated logical operations do not create duplicate
  maintenance outcomes.
- Maintenance completion does not establish unsupported
  financial consequences.

### 18.6 Representative Business Scenarios

| Scenario                                                           | Expected Outcome                                                         |
|--------------------------------------------------------------------|--------------------------------------------------------------------------|
| Tenant reports an issue in their own rental unit                   | Valid request is established.                                            |
| Tenant reports an issue against an unrelated property              | Submission is rejected.                                                  |
| Agency staff attempt work order creation before approval           | Creation is rejected.                                                    |
| Agency staff assign an inactive contractor                         | Assignment is rejected.                                                  |
| Two staff members concurrently assign different contractors        | No conflicting effective assignments are established.                    |
| Contractor is reassigned during maintenance work                   | Previous assignment ends and historical progress remains retained.       |
| Previous contractor attempts a new progress update                 | Operation is rejected.                                                   |
| Contractor reports completed work                                  | Work order enters Awaiting Confirmation.                                 |
| Agency staff reject an insufficient completion outcome             | Work order returns to In Progress.                                       |
| One of several required work orders remains outstanding            | Maintenance request completion is rejected.                              |
| Completed work order receives a cancellation request               | Ordinary cancellation is rejected.                                       |
| Contractor deactivation is attempted with outstanding assignments  | Ordinary deactivation is rejected.                                       |
| Completed maintenance request is reopened where supported          | Previous completion history remains retained.                            |
| Maintenance cancellation occurs after an expense has been recorded | Existing financial information remains unaffected.                       |
| Maintenance completion operation fails                             | No partial completion or misleading success notification is established. |

## 19. Specification Maintenance

This document must be reviewed whenever changes
affect:

- Maintenance functional requirements.
- Maintenance user stories.
- Maintenance request lifecycle definitions.
- Work order lifecycle definitions.
- Contractor eligibility requirements.
- Contractor assignment cardinality.
- Maintenance scheduling capabilities.
- Maintenance completion policies.
- Stakeholder access restrictions.
- Historical record preservation.
- Applicable residential tenancy obligations.

Business rule identifiers must remain stable
throughout the specification lifecycle.

Changes must be evaluated for their impact on:

- System requirements.
- User stories.
- Related business rules.
- Domain models.
- Database constraints.
- Application interfaces.
- Authorisation policies.
- Automated verification scenarios.
- Historical maintenance information.

Approved changes must remain traceable through
the applicable project change management process.
