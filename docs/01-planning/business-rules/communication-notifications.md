# Communication and Notifications Business Rules

[Business Rules Specification](README.md) | [Cross-Domain Business Rules](cross-domain.md) | [Functional Requirements](../requirements/functional/communication-notifications.md) | [Epics, Features and User Stories](../user-stories/communication-notifications.md)

## 1. Introduction

### 1.1 Purpose

This document defines the business rules governing
communication and notification functionality within
EstateCore.

These rules establish the conditions under which
communications, contextual associations, operational
notifications and deadline reminders may be created,
distributed, retrieved, modified and retained.

The rules ensure that communication activities remain
authorised, organisationally isolated, contextually
consistent and historically traceable.

### 1.2 Scope

This specification covers:

- Internal agency communication.
- Stakeholder communication.
- Communication participant eligibility.
- Communication sender and recipient identification.
- Contextual communication associations.
- Communication visibility and confidentiality.
- Communication content validity.
- Communication history preservation.
- Operational event eligibility.
- Notification generation.
- Notification recipient eligibility.
- Notification read status management.
- Notification delivery consistency.
- Duplicate notification prevention.
- Deadline reminder generation.
- Deadline reminder rescheduling and cancellation.
- Communication operational consistency.

Standalone real-time chat, voice communication,
video communication, general-purpose social messaging
and advanced communication automation are outside
the MVP scope.

### 1.3 Applicability

These rules apply to:

- Agency administrators.
- Property managers.
- Property owners.
- Tenants.
- Contractors.
- Authorised automated system operations.

Platform administrators do not independently receive
access to confidential agency communications solely
because they possess platform-level permissions.

All communication operations remain subject to the
applicable cross-domain business rules.

### 1.4 Related Specifications

- [Cross-Domain Business Rules](cross-domain.md)
- [Agency and Organisation Management](agency-management.md)
- [User and Access Management](user-access-management.md)
- [Property and Portfolio Management](property-management.md)
- [Tenancy Management](tenancy-management.md)
- [Financial Management](financial-management.md)
- [Maintenance and Contractor Management](maintenance-management.md)
- [Inspection Management](inspection-management.md)
- [Compliance Management](compliance-management.md)
- [Communication Functional Requirements](../requirements/functional/communication-notifications.md)
- [Communication Epic and User Stories](../user-stories/communication-notifications.md)

## 2. Business Rule Catalogue

| Identifier | Business Rule                                  | Category      | Enforcement | Release  |
|------------|------------------------------------------------|---------------|-------------|----------|
| BR-COM-001 | Communication Organisational Ownership         | Structural    | Mandatory   | MVP      |
| BR-COM-002 | Communication Classification                   | Structural    | Mandatory   | MVP      |
| BR-COM-003 | Communication Sender Eligibility               | Authorisation | Mandatory   | MVP      |
| BR-COM-004 | Communication Recipient Eligibility            | Authorisation | Mandatory   | MVP      |
| BR-COM-005 | Communication Participant Consistency          | Constraint    | Mandatory   | MVP      |
| BR-COM-006 | Communication Content Validity                 | Constraint    | Mandatory   | MVP      |
| BR-COM-007 | Communication Sender Accountability            | Historical    | Mandatory   | MVP      |
| BR-COM-008 | Communication Submission Consistency           | Operational   | Mandatory   | MVP      |
| BR-COM-009 | Internal Agency Communication Eligibility      | Authorisation | Conditional | MVP      |
| BR-COM-010 | Internal Communication Confidentiality         | Authorisation | Conditional | MVP      |
| BR-COM-011 | Stakeholder Communication Eligibility          | Authorisation | Mandatory   | MVP      |
| BR-COM-012 | Stakeholder Communication Boundaries           | Constraint    | Mandatory   | MVP      |
| BR-COM-013 | Contextual Communication Association           | Structural    | Mandatory   | MVP      |
| BR-COM-014 | Contextual Resource Eligibility                | Constraint    | Mandatory   | MVP      |
| BR-COM-015 | Contextual Communication Consistency           | Constraint    | Mandatory   | MVP      |
| BR-COM-016 | Contextual Communication Visibility            | Authorisation | Mandatory   | MVP      |
| BR-COM-017 | Communication Audience Preservation            | Historical    | Mandatory   | MVP      |
| BR-COM-018 | Communication Access Revocation                | Authorisation | Mandatory   | MVP      |
| BR-COM-019 | Historical Communication Access                | Authorisation | Mandatory   | MVP      |
| BR-COM-020 | Communication Historical Record Preservation   | Historical    | Mandatory   | MVP      |
| BR-COM-021 | Communication Modification Restrictions        | Constraint    | Mandatory   | MVP      |
| BR-COM-022 | Communication Chronological Consistency        | Temporal      | Mandatory   | MVP      |
| BR-COM-023 | Communication Retention and Disposal           | Historical    | Mandatory   | MVP      |
| BR-COM-024 | Operational Event Eligibility                  | Constraint    | Conditional | MVP      |
| BR-COM-025 | Successful Business Event Consistency          | Operational   | Conditional | MVP      |
| BR-COM-026 | Notification Recipient Eligibility             | Authorisation | Conditional | MVP      |
| BR-COM-027 | Notification Information Validity              | Constraint    | Conditional | MVP      |
| BR-COM-028 | Notification Recipient Ownership               | Structural    | Conditional | MVP      |
| BR-COM-029 | Notification Disclosure Restrictions           | Authorisation | Conditional | MVP      |
| BR-COM-030 | Duplicate Notification Prevention              | Constraint    | Conditional | MVP      |
| BR-COM-031 | Notification Delivery Independence             | Operational   | Conditional | MVP      |
| BR-COM-032 | Notification Delivery Outcome Accountability   | Historical    | Conditional | MVP      |
| BR-COM-033 | Notification Initial Read Status               | Lifecycle     | Conditional | MVP      |
| BR-COM-034 | Notification Read Status Modification          | Lifecycle     | Conditional | MVP      |
| BR-COM-035 | Independent Notification Read Status           | Constraint    | Conditional | MVP      |
| BR-COM-036 | Notification Read Status Derivation            | Derivation    | Conditional | MVP      |
| BR-COM-037 | Deadline Reminder Eligibility                  | Constraint    | Conditional | Post-MVP |
| BR-COM-038 | Deadline Reminder Temporal Validity            | Temporal      | Conditional | Post-MVP |
| BR-COM-039 | Deadline Reminder Recipient Eligibility        | Authorisation | Conditional | Post-MVP |
| BR-COM-040 | Deadline Reminder Rescheduling                 | Operational   | Conditional | Post-MVP |
| BR-COM-041 | Deadline Reminder Cancellation                 | Lifecycle     | Conditional | Post-MVP |
| BR-COM-042 | Duplicate Deadline Reminder Prevention         | Constraint    | Conditional | Post-MVP |
| BR-COM-043 | Deadline Reminder Lifecycle                    | Lifecycle     | Conditional | Post-MVP |
| BR-COM-044 | Communication Operation Atomicity              | Operational   | Mandatory   | MVP      |
| BR-COM-045 | Concurrent Communication Operation Consistency | Constraint    | Mandatory   | MVP      |
| BR-COM-046 | Duplicate Communication Operation Prevention   | Constraint    | Mandatory   | MVP      |
| BR-COM-047 | Communication Information Minimisation         | Constraint    | Mandatory   | MVP      |
| BR-COM-048 | Communication Business Domain Independence     | Constraint    | Mandatory   | MVP      |

## 3. General Communication Management

### BR-COM-001 - Communication Organisational Ownership

**Rule Statement**

Every agency-scoped communication must belong to
exactly one agency and remain within that agency's
organisational data boundary.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Communication,
  Message
- **Requirement References:** FR-COM-002, FR-COM-003,
  FR-AGY-009, DR-ISO-001
- **User Story References:** US-COM-001, US-COM-002,
  US-COM-003
- **Related Business Rules:** BR-GLB-001, BR-GLB-002,
  BR-GLB-003

**Conditions**

- Communication ownership must identify the relevant
  agency.
- Contextual resources must belong to the same agency.
- Communication participants must possess eligible
  relationships within the relevant agency context.
- A user's association with multiple agencies does
  not permit unrestricted cross-agency communication.

**Exceptions**

Platform-level account and security communications
may exist independently of an agency context.

Such communications must remain separately classified
and must not establish access to agency operational
information.

**Violation Handling**

Reject operations establishing inconsistent
organisational communication relationships.

**Verification Criteria**

- Every agency-scoped communication has one agency.
- Cross-agency contextual associations are prevented.
- Communication access remains organisationally isolated.

### BR-COM-002 - Communication Classification

**Rule Statement**

Every communication must possess a valid business
classification determining its applicable audience,
purpose and access restrictions.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Communication, Message,
  Notification
- **Requirement References:** FR-COM-001, FR-COM-002,
  FR-COM-003, FR-COM-004
- **User Story References:** US-COM-001, US-COM-002,
  US-COM-003, US-COM-005
- **Related Business Rules:** BR-GLB-004

**Conditions**

The proposed communication classifications are:

| Classification           | Description                                                         |
|--------------------------|---------------------------------------------------------------------|
| Internal Agency Message  | Communication restricted to authorised agency staff.                |
| Stakeholder Message      | Communication exchanged between eligible operational stakeholders.  |
| Operational Notification | System-generated information concerning a supported business event. |
| Deadline Reminder        | Time-dependent notification concerning an operational obligation.   |

Contextual association is an additional communication
characteristic rather than a mutually exclusive
communication classification.

A stakeholder message may therefore also be associated
with a maintenance request or tenancy.

**Exceptions**

Platform account and security communications may
possess separate classifications governed by their
applicable business domains.

**Violation Handling**

Reject unsupported or inconsistent communication
classifications.

**Verification Criteria**

- Communication classifications remain distinguishable.
- Internal communications retain their confidentiality.
- Contextual association does not override audience
  restrictions.

### BR-COM-003 - Communication Sender Eligibility

**Rule Statement**

A message may only be submitted by an authenticated
and authorised user possessing an eligible relationship
to its intended communication context.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Message,
  Stakeholder Association
- **Requirement References:** FR-COM-001, FR-COM-002,
  FR-IAM-009
- **User Story References:** US-COM-001, US-COM-002
- **Related Business Rules:** BR-GLB-009, BR-GLB-010

**Conditions**

- The sender's account must permit the operation.
- The sender must possess applicable communication
  permissions.
- The sender must possess an eligible organisational
  or stakeholder relationship.
- Contextual messages require appropriate access to
  the associated operational resource.
- The sender must not impersonate another user.

**Exceptions**

System-generated notifications may originate from
authorised automated operations rather than an
individual human sender.

**Violation Handling**

Reject unauthorised message submission without
creating or distributing communication records.

**Verification Criteria**

- Eligible users can submit messages.
- Suspended users cannot submit messages.
- Unrelated stakeholders cannot submit contextual
  messages.
- Sender impersonation is prevented.

### BR-COM-004 - Communication Recipient Eligibility

**Rule Statement**

A message may only be addressed to recipients
eligible to participate in its intended communication
context.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message, User,
  Communication Recipient
- **Requirement References:** FR-COM-001, FR-COM-002,
  FR-IAM-009
- **User Story References:** US-COM-001, US-COM-002
- **Related Business Rules:** BR-COM-003, BR-GLB-010

**Conditions**

- Each recipient must identify a valid user.
- Each recipient must possess an eligible relationship
  to the communication context.
- Internal communications must only identify eligible
  agency staff.
- External stakeholder recipients must satisfy the
  applicable stakeholder communication policy.
- Recipient eligibility must be evaluated independently
  for every intended recipient.

**Exceptions**

Historical recipient relationships may remain retained
after the recipient becomes ineligible for new
communications.

**Violation Handling**

Reject message submission containing an ineligible
recipient.

No message must be partially distributed to an
unintended subset of recipients.

**Verification Criteria**

- Eligible recipients can receive communications.
- Unrelated recipients are rejected.
- Mixed eligible and ineligible recipient submissions
  do not establish partial communication outcomes.

### BR-COM-005 - Communication Participant Consistency

**Rule Statement**

Every submitted message must identify exactly one
sender and at least one distinct eligible recipient.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message, User,
  Communication Recipient
- **Requirement References:** FR-COM-002, DR-INT-003,
  DR-INT-004
- **User Story References:** US-COM-002
- **Related Business Rules:** BR-COM-003, BR-COM-004,
  BR-GLB-007

**Conditions**

Under the proposed participant model:

- A message must identify one sender.
- A message must identify one or more recipients.
- The same user must not appear more than once
  within the recipient collection.
- The sender must not be the sole recipient.
- Every participant must satisfy applicable
  communication eligibility rules.

**Exceptions**

System-generated notifications do not require an
individual human sender.

**Violation Handling**

Reject invalid participant collections.

**Verification Criteria**

- Messages without recipients are rejected.
- Duplicate recipient relationships are prevented.
- Invalid sender relationships are rejected.
- Supported multi-recipient communications remain
  organisationally consistent.

### BR-COM-006 - Communication Content Validity

**Rule Statement**

A message must contain valid and meaningful
communication content before it may be submitted.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message
- **Requirement References:** FR-COM-002, DR-VAL-001,
  DR-VAL-003, NFR-SEC-006
- **User Story References:** US-COM-001, US-COM-002
- **Related Business Rules:** BR-GLB-008

**Conditions**

- Message content must not be empty.
- Whitespace-only content must not constitute a
  valid message.
- Content must satisfy supported format and length
  restrictions.
- Message content must not establish executable
  application behaviour.
- Supporting attachments must satisfy applicable
  file access and validation rules where supported.

**Exceptions**

Attachment-only communication may be introduced
through a separately approved communication policy.

**Violation Handling**

Reject invalid content without creating a submitted
message.

**Verification Criteria**

- Valid message content is accepted.
- Empty and whitespace-only content is rejected.
- Unsupported content formats are rejected.
- Content is handled according to applicable
  application security requirements.

### BR-COM-007 - Communication Sender Accountability

**Rule Statement**

Every submitted message must remain attributable
to its actual submitting user and submission
timestamp.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message, User
- **Requirement References:** FR-COM-002, FR-COM-006,
  DR-AUD-001
- **User Story References:** US-COM-002, US-COM-009
- **Related Business Rules:** BR-GLB-005, BR-GLB-028

**Conditions**

A submitted message must retain:

- Its unique identity.
- Its actual sender identity.
- Its submission timestamp.
- Its organisational context.
- Its applicable recipient relationships.
- Its contextual resource association, where applicable.

Subsequent user profile changes must not alter the
identity of the original submitting actor.

**Exceptions**

System-generated communications must identify their
authorised originating operation or event.

**Violation Handling**

Reject communication records lacking mandatory
accountability information.

**Verification Criteria**

- Messages remain attributable to their original
  sender.
- Sender identity remains stable following profile
  changes.
- Automated communications remain attributable to
  their originating events.

### BR-COM-008 - Communication Submission Consistency

**Rule Statement**

A message becomes successfully submitted only when
its content, sender, recipients and required
contextual relationships have been validly established.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message,
  Communication Recipient, Contextual Association
- **Requirement References:** FR-COM-002, FR-COM-003,
  NFR-REL-001
- **User Story References:** US-COM-002, US-COM-003
- **Related Business Rules:** BR-GLB-021, BR-COM-044

**Conditions**

- Sender eligibility must be established.
- Recipient eligibility must be established.
- Required content must be valid.
- Contextual associations must be valid.
- Required communication records must be established
  consistently.

Successful message submission does not independently
indicate that a recipient has viewed the message.

**Exceptions**

Optional external notification delivery may occur
independently after successful submission.

**Violation Handling**

Prevent incomplete communication records from
becoming effective.

**Verification Criteria**

- Valid messages become successfully submitted.
- Failed submissions do not establish partial
  recipient relationships.
- Submission does not falsely indicate recipient
  acknowledgement.

## 4. Internal Agency Communication

### BR-COM-009 - Internal Agency Communication Eligibility

**Rule Statement**

Where internal agency communication is supported,
only eligible agency staff may participate in
internal communications belonging to that agency.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Agency Membership,
  User, Message
- **Requirement References:** FR-COM-001, FR-IAM-007,
  FR-AGY-009
- **User Story References:** US-COM-001
- **Related Business Rules:** BR-COM-003, BR-COM-004

**Conditions**

- Participants must possess eligible agency
  memberships.
- Participants must possess applicable internal
  communication permissions.
- Contextual internal communications must satisfy
  applicable resource-level access restrictions.
- Membership in another agency does not establish
  internal communication eligibility.

**Exceptions**

Historical internal communications may remain
retained after membership termination.

Retention does not independently grant continued
access.

**Violation Handling**

Reject internal communication operations involving
ineligible participants.

**Verification Criteria**

- Eligible agency staff can exchange internal messages.
- External stakeholders cannot participate solely
  through property or tenancy associations.
- Unrelated agency staff cannot participate.

### BR-COM-010 - Internal Communication Confidentiality

**Rule Statement**

Internal agency communications must remain restricted
to authorised internal agency participants and any
explicitly authorised supervisory access scope.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Message, User,
  Agency Membership
- **Requirement References:** FR-COM-001, FR-COM-003,
  FR-IAM-009
- **User Story References:** US-COM-001, US-COM-004,
  US-COM-009
- **Related Business Rules:** BR-GLB-010, BR-GLB-011

**Conditions**

- External stakeholder access to a property does not
  establish access to internal property communications.
- Tenant access to a tenancy does not establish
  access to internal tenancy discussions.
- Contractor assignment does not establish access
  to internal maintenance discussions.
- Internal communication content must not be disclosed
  through notifications, searches or reporting results
  to unauthorised users.

**Exceptions**

A user possessing multiple roles may access internal
communications only when acting within an eligible
internal agency access scope.

**Violation Handling**

Deny unauthorised access without disclosing protected
communication information.

**Verification Criteria**

- Internal messages remain inaccessible to external
  stakeholders without eligible internal permissions.
- Contextual retrieval excludes restricted internal
  communications.
- Notification content does not expose confidential
  internal discussions.

## 5. Stakeholder Communication

### BR-COM-011 - Stakeholder Communication Eligibility

**Rule Statement**

Stakeholder communication may only occur between
users possessing an authorised operational
communication relationship.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Message,
  Stakeholder Association
- **Requirement References:** FR-COM-002, FR-IAM-008,
  FR-IAM-009
- **User Story References:** US-COM-002
- **Related Business Rules:** BR-COM-003, BR-COM-004

**Conditions**

The proposed baseline communication relationships
are:

| Participant Relationship        | Eligibility                                                     |
|---------------------------------|-----------------------------------------------------------------|
| Agency staff and property owner | Eligible within the relevant managed property context.          |
| Agency staff and tenant         | Eligible within the relevant tenancy or maintenance context.    |
| Agency staff and contractor     | Eligible within the relevant contractor or maintenance context. |
| Property owner and tenant       | Not enabled by default.                                         |
| Property owner and contractor   | Not enabled by default.                                         |
| Tenant and contractor           | Not enabled by default.                                         |
| Unrelated external stakeholders | Prohibited.                                                     |

Eligibility remains subject to applicable permissions
and resource relationships.

**Exceptions**

Direct communication between external stakeholders
may be introduced through explicitly approved
context-specific communication policies.

**Violation Handling**

Reject communications between unsupported or
ineligible stakeholder relationships.

**Verification Criteria**

- Supported agency-mediated communications succeed.
- Unrelated stakeholder communication is rejected.
- Direct external stakeholder communication is not
  implicitly enabled.
- Communication eligibility remains context-specific.

### BR-COM-012 - Stakeholder Communication Boundaries

**Rule Statement**

Stakeholder communication must not establish access
to unrelated operational resources or confidential
stakeholder information.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message, User,
  Stakeholder Association
- **Requirement References:** FR-COM-002, FR-IAM-009,
  NFR-PRV-001
- **User Story References:** US-COM-002
- **Related Business Rules:** BR-GLB-010, BR-GLB-035

**Conditions**

- Communication participation does not establish
  property ownership.
- Communication participation does not establish
  tenancy membership.
- Communication participation does not establish
  contractor assignment.
- Communication participation does not establish
  agency membership.
- Participant contact information must only be
  disclosed where necessary and authorised.

**Exceptions**

None.

**Violation Handling**

Prevent communication operations from establishing
unsupported resource permissions or information
disclosures.

**Verification Criteria**

- Message recipients do not acquire unrelated
  operational permissions.
- Confidential stakeholder information remains
  protected.
- Communication relationships remain distinguishable
  from operational stakeholder relationships.

## 6. Contextual Communication

### BR-COM-013 - Contextual Communication Association

**Rule Statement**

A contextual communication must identify a valid
operational resource representing the business
context of the communication.

**Attributes**

- **Category:** Structural
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message,
  Contextual Association, Operational Resource
- **Requirement References:** FR-COM-003, DR-INT-004
- **User Story References:** US-COM-003
- **Related Business Rules:** BR-GLB-006, BR-COM-001

**Conditions**

Supported MVP contextual resources include:

- Properties.
- Rental units.
- Tenancies.
- Maintenance requests.
- Work orders.

The proposed MVP model permits one primary
contextual resource per message.

Related property or agency context may be derived
from the primary resource.

**Exceptions**

Internal agency communications may exist without
a specific operational resource where authorised.

Future business domains may introduce additional
supported contextual resource types.

**Violation Handling**

Reject missing or unsupported required contextual
associations.

**Verification Criteria**

- Supported operational resources can receive
  contextual communications.
- Invalid contextual associations are rejected.
- Contextual resource types remain distinguishable.

### BR-COM-014 - Contextual Resource Eligibility

**Rule Statement**

New contextual communications may only be associated
with operational resources eligible for the
requested communication activity.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message, Property,
  Tenancy, Maintenance Request, Work Order
- **Requirement References:** FR-COM-003, FR-IAM-009
- **User Story References:** US-COM-003
- **Related Business Rules:** BR-COM-013, BR-GLB-025

**Conditions**

- The contextual resource must exist.
- The contextual resource must belong to the
  communication's agency.
- The sender must possess applicable resource access.
- Recipients must satisfy the relevant communication
  eligibility conditions.
- Resource lifecycle restrictions must be respected.

**Exceptions**

Authorised follow-up communication may occur against
completed operational resources where an explicit
policy permits such communication.

Historical communications may retain associations
with archived resources.

**Violation Handling**

Reject communication creation against ineligible
contextual resources.

**Verification Criteria**

- Eligible resources can receive communications.
- Non-existent resources are rejected.
- Cross-agency resources are rejected.
- Historical associations remain retained.

### BR-COM-015 - Contextual Communication Consistency

**Rule Statement**

A communication's contextual resource, organisational
ownership and participant relationships must remain
mutually consistent.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message,
  Contextual Association, Agency, User
- **Requirement References:** FR-COM-003, DR-ISO-002,
  DR-INT-004
- **User Story References:** US-COM-003
- **Related Business Rules:** BR-COM-001, BR-COM-013,
  BR-GLB-003

**Conditions**

- The primary contextual resource must belong to
  the communication's agency.
- Derived property context must remain consistent
  with the primary resource.
- Participants must possess eligible communication
  relationships to that context.
- Submitted communications must not be transferred
  to unrelated operational resources through
  ordinary modification.

**Exceptions**

An explicitly authorised historical correction
process may record a corrected association without
silently erasing the original association.

**Violation Handling**

Reject inconsistent contextual communication
relationships.

**Verification Criteria**

- Valid contextual relationships are established.
- Conflicting property associations are rejected.
- Cross-agency communication relationships are
  prevented.
- Submitted messages cannot be silently relocated.

### BR-COM-016 - Contextual Communication Visibility

**Rule Statement**

Access to an operational resource does not
independently establish access to every communication
associated with that resource.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message,
  Contextual Association, User
- **Requirement References:** FR-COM-003, FR-COM-006,
  FR-IAM-009
- **User Story References:** US-COM-004, US-COM-009
- **Related Business Rules:** BR-COM-010, BR-GLB-010

**Rationale**

Different stakeholders may possess legitimate access
to the same property or maintenance request while
requiring different communication visibility.

**Conditions**

Communication visibility must evaluate:

- Organisational access.
- Contextual resource access.
- Communication classification.
- Participant relationships.
- Explicit supervisory permissions.
- Applicable historical access restrictions.

These conditions must be evaluated independently
of general resource retrieval permissions.

**Exceptions**

None.

**Violation Handling**

Exclude unauthorised communications from retrieval
results and reject direct unauthorised access.

**Examples**

A maintenance request may contain:

- An internal discussion between property managers.
- A message from the tenant to the property manager.
- A work-related message addressed to a contractor.

The tenant must not automatically receive access
to all three communications.

**Verification Criteria**

- Resource access does not expose all associated
  communications.
- Internal communications remain confidential.
- Participant-specific communications remain
  appropriately restricted.
- Unauthorised communication counts and summaries
  are not disclosed.

## 7. Communication Access and History

### BR-COM-017 - Communication Audience Preservation

**Rule Statement**

The original intended audience of a submitted
communication must remain historically traceable.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message,
  Communication Recipient
- **Requirement References:** FR-COM-002, FR-COM-006,
  DR-RET-002
- **User Story References:** US-COM-002, US-COM-009
- **Related Business Rules:** BR-GLB-026, BR-GLB-027

**Conditions**

- Original recipient relationships must remain
  identifiable.
- Changes to property ownership must not silently
  alter the original communication audience.
- Changes to tenancy membership must not silently
  alter the original communication audience.
- Contractor reassignment must not automatically
  expose previous contractor communications to
  replacement contractors.

**Exceptions**

Explicitly authorised supervisory or historical
access may permit retrieval by users who were not
original recipients.

Such access must not alter the original recipient
relationships.

**Violation Handling**

Prevent operations that silently replace or erase
the original communication audience.

**Verification Criteria**

- Original recipients remain historically identifiable.
- New stakeholder associations do not automatically
  expand historical message audiences.
- Historical access remains distinguishable from
  original participation.

### BR-COM-018 - Communication Access Revocation

**Rule Statement**

Communication access dependent on an effective
organisational or stakeholder relationship must
cease when that relationship no longer authorises
the relevant access.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Message,
  Stakeholder Association, Agency Membership
- **Requirement References:** FR-COM-006, FR-IAM-009,
  FR-AGY-009
- **User Story References:** US-COM-004, US-COM-009
- **Related Business Rules:** BR-GLB-012, BR-COM-019

**Conditions**

Access revocation must account for:

- Agency membership removal.
- User account suspension.
- Agency account suspension.
- Property ownership changes.
- Tenancy association termination.
- Contractor reassignment.
- Contractor association deactivation.
- Relevant permission changes.

Previously authenticated sessions must not bypass
effective access revocation.

**Exceptions**

Explicitly authorised historical access may remain
available under the applicable historical access
policy.

**Violation Handling**

Deny operations requiring access that has ceased
to be effective.

**Verification Criteria**

- Revoked users cannot retrieve newly restricted
  communications.
- Previous contractor assignments do not establish
  continuing active access.
- Unrelated authorised agency relationships remain
  unaffected.

### BR-COM-019 - Historical Communication Access

**Rule Statement**

Historical communications may only be retrieved
under an applicable authorised historical access
policy.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message, User,
  Stakeholder Association
- **Requirement References:** FR-COM-006, FR-IAM-009
- **User Story References:** US-COM-009
- **Related Business Rules:** BR-COM-017, BR-COM-018,
  BR-GLB-027

**Conditions**

- Historical record retention does not independently
  establish historical access.
- Original participation does not automatically
  guarantee indefinite access.
- Current stakeholder relationships do not
  automatically grant access to all previous
  communications.
- Authorised agency staff may retrieve applicable
  historical communications within their current
  operational responsibilities.
- External historical access must follow explicitly
  defined eligibility conditions.

**Exceptions**

Applicable legal information access obligations
may require separately authorised disclosure.

**Violation Handling**

Deny historical communication retrieval where the
required access conditions are absent.

**Verification Criteria**

- Authorised historical communications are retrievable.
- Previous stakeholders do not receive unrestricted
  historical access.
- Newly associated stakeholders do not automatically
  receive previous confidential communications.

### BR-COM-020 - Communication Historical Record Preservation

**Rule Statement**

Submitted communications must remain historically
traceable for their applicable retention period.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message,
  Communication Recipient, Contextual Association
- **Requirement References:** FR-COM-006, DR-RET-002
- **User Story References:** US-COM-009
- **Related Business Rules:** BR-GLB-026, BR-GLB-027

**Conditions**

Historical communication information must retain
applicable:

- Message content.
- Original sender identity.
- Original recipient relationships.
- Submission timestamp.
- Communication classification.
- Organisational ownership.
- Contextual resource associations.
- Authorised correction or redaction history.

Completion or archival of an operational resource
must not silently erase its communication history.

**Exceptions**

Approved retention, disposal or privacy correction
processes may modify or remove information where
permitted by applicable rules.

**Violation Handling**

Prevent ordinary operations that erase required
communication history.

**Verification Criteria**

- Historical communications remain retrievable by
  authorised users.
- Resource archival does not silently remove
  communication history.
- Stakeholder relationship changes preserve
  historical accountability.

### BR-COM-021 - Communication Modification Restrictions

**Rule Statement**

Successfully submitted message content and original
participant relationships must not undergo ordinary
untraceable modification.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message,
  Communication Recipient
- **Requirement References:** FR-COM-006, DR-RET-002,
  DR-AUD-002
- **User Story References:** US-COM-009
- **Related Business Rules:** BR-COM-017, BR-COM-020

**Conditions**

Under the proposed MVP policy:

- Submitted messages cannot be ordinarily edited.
- Submitted messages cannot be ordinarily recalled.
- Corrections may be communicated through a new
  attributable message.
- Original sender and recipient relationships must
  remain historically identifiable.

**Exceptions**

Explicitly authorised privacy redaction, retention
or legal correction processes may modify protected
information according to applicable rules.

Such operations must preserve appropriate
accountability without unnecessarily retaining
information that must lawfully be removed.

**Violation Handling**

Reject unsupported message modification or deletion.

**Verification Criteria**

- Submitted message content cannot be silently edited.
- Corrections can be represented by new messages.
- Original participant relationships remain retained.
- Approved redaction processes remain accountable.

### BR-COM-022 - Communication Chronological Consistency

**Rule Statement**

Communication history must preserve sufficient
temporal information to establish a consistent
chronological sequence of submitted communications.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message, Notification,
  Communication History
- **Requirement References:** FR-COM-006, DR-STO-004
- **User Story References:** US-COM-004, US-COM-009
- **Related Business Rules:** BR-GLB-013, BR-GLB-028

**Conditions**

- Submission timestamps must represent authoritative
  submission events.
- Client-provided timestamps must not override
  authoritative submission timestamps.
- Event occurrence and notification generation
  timestamps must remain distinguishable.
- Communications sharing the same timestamp must
  possess a deterministic secondary ordering
  convention.

**Exceptions**

Historical imported communications may retain
verified original occurrence timestamps separately
from their import timestamps.

**Violation Handling**

Reject invalid temporal information and prevent
ambiguous communication ordering.

**Verification Criteria**

- Communication chronology remains consistent.
- Equal timestamps do not produce unstable ordering.
- Event and notification timestamps remain
  distinguishable.

### BR-COM-023 - Communication Retention and Disposal

**Rule Statement**

Communication records must be retained and disposed
of according to applicable approved retention,
privacy and historical preservation policies.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message, Notification,
  Communication History
- **Requirement References:** FR-COM-006, DR-RET-001,
  DR-RET-003, NFR-PRV-005
- **User Story References:** US-COM-009
- **Related Business Rules:** BR-GLB-031, BR-GLB-032

**Conditions**

- Retention periods must be defined through an
  approved retention policy.
- Communication records subject to preservation
  obligations must not be prematurely deleted.
- Personal information must not be retained
  indefinitely without an applicable purpose or
  obligation.
- Disposal must preserve required operational and
  audit consistency.

**Exceptions**

Applicable legal preservation obligations may
require suspension of ordinary disposal operations.

**Violation Handling**

Reject unauthorised or premature communication
disposal.

**Verification Criteria**

- Required communication records remain retained.
- Approved disposal operations respect retention
  conditions.
- Historical preservation obligations remain
  enforceable.

## 8. Operational Notifications

### BR-COM-024 - Operational Event Eligibility

**Rule Statement**

An operational notification may only originate from
a supported and identifiable business event.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Business Event,
  Notification
- **Requirement References:** FR-COM-004
- **User Story References:** US-COM-005
- **Related Business Rules:** BR-GLB-024

**Conditions**

A supported business event must identify:

- Its unique event identity.
- Its event classification.
- Its originating business domain.
- Its occurrence timestamp.
- Its applicable organisational context.
- Its associated operational resource, where relevant.

Only explicitly supported event classifications
may generate operational notifications.

**Exceptions**

Account and security notifications may originate
from separately defined identity or administrative
events.

**Violation Handling**

Prevent notification generation from unsupported
or invalid events.

**Verification Criteria**

- Supported events can generate notifications.
- Unsupported events do not generate unintended
  notifications.
- Notifications remain attributable to originating
  events.

### BR-COM-025 - Successful Business Event Consistency

**Rule Statement**

Notifications representing successful business
operations must only originate from operations
that have successfully completed.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Business Event,
  Notification
- **Requirement References:** FR-COM-004,
  NFR-REL-001
- **User Story References:** US-COM-005
- **Related Business Rules:** BR-GLB-021, BR-GLB-024,
  BR-MNT-045

**Conditions**

- A successful event must represent an effective
  business outcome.
- Failed or rolled-back operations must not generate
  misleading success notifications.
- Notification content must accurately represent
  the originating event.
- Subsequent business changes must not silently
  rewrite the historical event outcome.

**Exceptions**

Explicitly supported failure notifications may
originate from failed operations when their content
accurately represents the failure.

**Violation Handling**

Suppress notifications representing unsuccessful
or invalid business outcomes.

**Verification Criteria**

- Successful operations can establish notifications.
- Failed operations do not generate success
  notifications.
- Transaction rollback does not establish false
  notification outcomes.

### BR-COM-026 - Notification Recipient Eligibility

**Rule Statement**

An operational notification may only be generated
for a recipient eligible to receive information
about its originating business event.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Notification, User,
  Business Event
- **Requirement References:** FR-COM-004, FR-IAM-009,
  FR-AGY-009
- **User Story References:** US-COM-005
- **Related Business Rules:** BR-GLB-010, BR-COM-029

**Conditions**

Recipient eligibility must evaluate:

- The supported event recipient policy.
- The recipient's account eligibility.
- The relevant organisational context.
- Applicable stakeholder relationships.
- Applicable resource-level permissions.
- The information sensitivity of the notification.

An event may legitimately produce no notifications
where no eligible recipients exist.

**Exceptions**

Security notifications may be addressed to users
under separately defined account security policies.

**Violation Handling**

Exclude ineligible recipients from notification
generation and delivery.

**Verification Criteria**

- Eligible recipients receive applicable notifications.
- Unrelated users do not receive notifications.
- Cross-agency notification disclosure is prevented.
- Events without eligible recipients remain valid
  business events.

### BR-COM-027 - Notification Information Validity

**Rule Statement**

An operational notification must contain sufficient
valid information to identify its purpose and
originating business event.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Notification,
  Business Event
- **Requirement References:** FR-COM-004, DR-VAL-001,
  DR-AUD-001
- **User Story References:** US-COM-005, US-COM-006
- **Related Business Rules:** BR-COM-024, BR-GLB-008

**Conditions**

A notification must identify:

- Its intended recipient.
- Its notification classification.
- Its originating business event.
- Its generation timestamp.
- Its permitted informational content.
- Its organisational context, where applicable.
- Its associated operational resource, where applicable.

Notification information must not misrepresent
the originating business outcome.

**Exceptions**

Some platform-level notifications may not require
an agency or operational resource association.

**Violation Handling**

Reject invalid notification records.

**Verification Criteria**

- Notifications identify their originating events.
- Required recipient information is retained.
- Notification content remains contextually
  consistent.

### BR-COM-028 - Notification Recipient Ownership

**Rule Statement**

Every recipient-specific notification must belong
to exactly one intended user.

**Attributes**

- **Category:** Structural
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Notification, User,
  Business Event
- **Requirement References:** FR-COM-004, DR-INT-004
- **User Story References:** US-COM-005, US-COM-006,
  US-COM-007
- **Related Business Rules:** BR-COM-026, BR-COM-035

**Conditions**

- A business event may generate notifications for
  multiple eligible users.
- Each recipient must possess an independently
  identifiable notification relationship.
- Recipient-specific notification state must remain
  independent of other recipients.
- Agency ownership and recipient ownership must
  remain distinguishable.

**Exceptions**

Shared informational content may be represented
independently of recipient-specific notification
records.

**Violation Handling**

Reject invalid or ambiguous recipient ownership.

**Verification Criteria**

- Notifications identify exactly one intended user.
- One event can generate multiple recipient-specific
  notifications.
- Recipient-specific state remains independent.

### BR-COM-029 - Notification Disclosure Restrictions

**Rule Statement**

Notification generation, delivery and retrieval
must not disclose protected operational information
to unauthorised recipients.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Notification, User,
  Operational Resource
- **Requirement References:** FR-COM-004, FR-IAM-009,
  NFR-PRV-001
- **User Story References:** US-COM-005, US-COM-006
- **Related Business Rules:** BR-COM-018, BR-COM-026,
  BR-GLB-035

**Conditions**

- Notification eligibility must be evaluated at
  generation.
- Pending delivery must re-evaluate applicable
  recipient eligibility.
- Retrieval must respect current disclosure
  restrictions.
- Notification links must not bypass resource-level
  authorisation.
- Sensitive information must not be unnecessarily
  included in external notification content.

**Exceptions**

Explicit historical notification access may be
permitted under an approved historical access
policy.

**Violation Handling**

Suppress unauthorised delivery and prevent protected
notification retrieval.

**Verification Criteria**

- Revoked recipients do not receive pending
  protected notifications.
- Notification links do not bypass resource access
  restrictions.
- Notification retrieval remains recipient-specific.

### BR-COM-030 - Duplicate Notification Prevention

**Rule Statement**

Repeated processing of the same logical business
event must not establish duplicate equivalent
notifications for the same intended recipient.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Business Event,
  Notification, User
- **Requirement References:** FR-COM-004,
  NFR-REL-003
- **User Story References:** US-COM-005
- **Related Business Rules:** BR-GLB-023

**Conditions**

The proposed logical notification identity consists
of:

- Originating business event identity.
- Intended recipient identity.
- Notification classification.

Where multiple supported delivery channels exist,
channel-specific delivery attempts must remain
distinguishable from the logical notification.

Separate legitimate business events may generate
separate notifications even when their content is
identical.

**Exceptions**

An explicitly authorised repeat notification may
be generated as a distinct identifiable business
operation.

**Violation Handling**

Return the existing logical notification result
or suppress duplicate generation.

**Verification Criteria**

- Repeated event processing does not create duplicate
  equivalent notifications.
- Different recipients receive independent
  notifications.
- Distinct legitimate events remain independently
  notifiable.
- Concurrent processing preserves logical uniqueness.

### BR-COM-031 - Notification Delivery Independence

**Rule Statement**

Optional operational notification delivery must
remain independent of the successful completion
of its originating mandatory business operation.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Business Event,
  Notification, Delivery Attempt
- **Requirement References:** FR-COM-004,
  NFR-REL-004
- **User Story References:** US-COM-005
- **Related Business Rules:** BR-GLB-021, BR-COM-048

**Conditions**

- Notification delivery failure must not reverse a
  successfully completed mandatory business operation.
- Notification failure must remain distinguishable
  from business operation failure.
- Failed delivery may be retried according to the
  applicable delivery policy.
- Retry operations must preserve duplicate
  notification prevention.
- Unavailable notification functionality must not
  prevent mandatory stakeholder communication.

**Exceptions**

Communications that are explicitly required to
complete a security or account operation remain
subject to that operation's own requirements.

**Violation Handling**

Record or handle notification failure independently
without corrupting the originating business state.

**Verification Criteria**

- Notification failure does not reverse maintenance
  assignment or other completed business operations.
- Failed notification delivery remains identifiable.
- Retried delivery does not create duplicate logical
  notifications.

### BR-COM-032 - Notification Delivery Outcome Accountability

**Rule Statement**

Where notification delivery attempts are tracked,
their outcomes must accurately represent the
observable delivery result.

**Attributes**

- **Category:** Historical
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Notification,
  Delivery Attempt
- **Requirement References:** FR-COM-004,
  NFR-REL-004, DR-AUD-001
- **User Story References:** US-COM-005
- **Related Business Rules:** BR-COM-031, BR-GLB-028

**Conditions**

Applicable delivery information may identify:

- The associated logical notification.
- The delivery channel.
- The attempt timestamp.
- The observable delivery outcome.
- The failure classification, where applicable.

The following concepts must remain distinguishable:

- Notification generated.
- Notification made available in EstateCore.
- External delivery attempted.
- External delivery accepted or confirmed.
- Notification marked as read.

External provider acceptance must not be represented
as confirmed human acknowledgement.

**Exceptions**

An in-application notification may become available
without requiring an external delivery attempt.

**Violation Handling**

Prevent unsupported delivery success claims and
retain applicable failure information.

**Verification Criteria**

- Failed delivery is not represented as successful.
- Provider acceptance is not represented as reading.
- In-application availability remains distinguishable
  from external delivery.

## 9. Notification Read Status

### BR-COM-033 - Notification Initial Read Status

**Rule Statement**

A newly established recipient-specific notification
must initially possess an Unread status.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Notification
- **Requirement References:** FR-COM-004
- **User Story References:** US-COM-007
- **Related Business Rules:** BR-COM-028

**Conditions**

- Initial read status must be Unread.
- Notification generation does not indicate reading.
- Notification delivery does not indicate reading.
- External provider acceptance does not indicate
  reading.

**Exceptions**

None within ordinary notification generation.

**Violation Handling**

Prevent newly generated notifications from receiving
an unsupported initial Read status.

**Verification Criteria**

- Newly generated notifications are unread.
- Delivery does not automatically establish Read
  status.

### BR-COM-034 - Notification Read Status Modification

**Rule Statement**

A notification's intended recipient may explicitly
change its read status between Read and Unread.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Notification, User
- **Requirement References:** FR-COM-004, FR-IAM-009
- **User Story References:** US-COM-007
- **Related Business Rules:** BR-COM-033, BR-COM-035

**Conditions**

- The notification must exist.
- The modifying user must be its intended recipient.
- The user must possess applicable notification
  access.
- The requested read status must be valid.
- Repeating the same read status operation must
  preserve a consistent result.

Read status transitions are defined in Section 13.2.

**Exceptions**

Authorised automated operations may perform
recipient-requested bulk read status changes where
such functionality is supported.

**Violation Handling**

Reject unauthorised or invalid read status changes.

**Verification Criteria**

- Recipients can mark notifications as read.
- Recipients can mark notifications as unread.
- Repeated status updates remain consistent.
- Other users cannot modify recipient read status.

### BR-COM-035 - Independent Notification Read Status

**Rule Statement**

Notification read status must remain independent
for every intended recipient.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Notification, User,
  Business Event
- **Requirement References:** FR-COM-004, DR-INT-004
- **User Story References:** US-COM-007
- **Related Business Rules:** BR-COM-028, BR-COM-034

**Conditions**

- A business event may generate notifications for
  multiple recipients.
- One recipient's read status must not alter another
  recipient's read status.
- Shared event information must not contain a
  universal recipient read state.
- Read status changes must not alter the originating
  business event.

**Exceptions**

None.

**Violation Handling**

Reject operations that modify unrelated recipient
read states.

**Verification Criteria**

- Multiple recipients maintain independent read
  statuses.
- Updating one notification does not update another
  recipient's notification.
- Business event information remains unchanged.

### BR-COM-036 - Notification Read Status Derivation

**Rule Statement**

Notification unread counts must be derived from
the recipient's currently accessible unread
notifications.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** Notification, User
- **Requirement References:** FR-COM-004,
  FR-IAM-009
- **User Story References:** US-COM-006, US-COM-007
- **Related Business Rules:** BR-GLB-036, BR-GLB-037

**Conditions**

Where unread counts are presented:

- Only notifications belonging to the relevant
  recipient may be included.
- Only notifications currently eligible for retrieval
  may be included.
- Only notifications possessing Unread status may
  be included.
- Duplicate logical notifications must not inflate
  the result.

The count must follow the derivation convention
defined in Section 14.1.

**Exceptions**

None.

**Violation Handling**

Prevent inaccurate or unauthorised unread count
results.

**Verification Criteria**

- Marking an unread notification as read decreases
  the applicable count by one.
- Repeating the same operation does not decrease
  the count again.
- Inaccessible notifications do not contribute to
  the visible count.

## 10. Deadline Reminders

### BR-COM-037 - Deadline Reminder Eligibility

**Rule Statement**

A deadline reminder may only be established for a
supported operational obligation containing a
valid applicable deadline.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Operational Obligation,
  Deadline, Reminder
- **Requirement References:** FR-COM-005
- **User Story References:** US-COM-008
- **Related Business Rules:** BR-GLB-008

**Conditions**

Potential supported deadline sources include:

- Tenancy-related operational deadlines.
- Outstanding rental obligations.
- Scheduled maintenance activities.
- Scheduled property inspections.
- Compliance obligations.

The originating business domain must identify:

- The applicable obligation.
- Its authoritative deadline.
- Its current eligibility state.
- The supported reminder policy.

Completed or cancelled obligations must not
establish new pending reminders.

**Exceptions**

Recurring obligations may establish reminders for
distinct future obligation occurrences.

**Violation Handling**

Prevent reminder generation for invalid, unsupported
or ineligible obligations.

**Verification Criteria**

- Supported outstanding obligations can establish
  reminders.
- Invalid deadlines do not generate reminders.
- Completed obligations do not establish new
  pending reminders.

### BR-COM-038 - Deadline Reminder Temporal Validity

**Rule Statement**

A deadline reminder must possess a valid scheduled
occurrence determined from its authoritative
deadline and applicable reminder policy.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Deadline, Reminder
- **Requirement References:** FR-COM-005, DR-STO-004
- **User Story References:** US-COM-008
- **Related Business Rules:** BR-GLB-013, BR-GLB-014

**Conditions**

- The originating deadline must be valid.
- The reminder occurrence must follow an approved
  temporal policy.
- Date-only deadlines must be interpreted using
  the applicable business timezone and reminder
  time convention.
- Reminder occurrence timestamps must remain
  distinguishable from actual processing timestamps.
- A reminder must not be delivered before its
  permitted scheduled occurrence.

**Exceptions**

Explicitly supported overdue reminder policies
may establish reminder occurrences after the
original deadline.

**Violation Handling**

Reject invalid reminder schedules or suppress
ineligible occurrences.

**Verification Criteria**

- Valid reminder occurrences are established.
- Invalid temporal information is rejected.
- Timezone conversion preserves intended reminder
  timing.
- Early delivery is prevented.

### BR-COM-039 - Deadline Reminder Recipient Eligibility

**Rule Statement**

A deadline reminder may only be delivered to a
recipient authorised to receive information about
the originating obligation.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Reminder, User,
  Operational Obligation
- **Requirement References:** FR-COM-005, FR-IAM-009,
  FR-AGY-009
- **User Story References:** US-COM-008
- **Related Business Rules:** BR-COM-026, BR-COM-029

**Conditions**

- The recipient must satisfy the applicable
  obligation recipient policy.
- Organisational ownership must remain consistent.
- Applicable resource access must remain effective.
- Recipient eligibility must be re-evaluated when
  the reminder becomes due.
- Reminder content must respect applicable
  confidentiality restrictions.

**Exceptions**

None outside explicitly authorised access policies.

**Violation Handling**

Suppress reminder delivery to ineligible recipients.

**Verification Criteria**

- Eligible recipients receive applicable reminders.
- Revoked recipients do not receive pending reminders.
- Cross-agency reminder disclosure is prevented.

### BR-COM-040 - Deadline Reminder Rescheduling

**Rule Statement**

Pending deadline reminders must remain consistent
with changes to their authoritative originating
deadlines.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Deadline, Reminder,
  Operational Obligation
- **Requirement References:** FR-COM-005,
  NFR-REL-002
- **User Story References:** US-COM-008
- **Related Business Rules:** BR-COM-038, BR-GLB-036

**Conditions**

When an authoritative deadline changes:

- Existing pending reminder occurrences must be
  re-evaluated.
- Obsolete pending reminders must be cancelled
  or superseded.
- Replacement occurrences must follow the updated
  deadline and applicable reminder policy.
- Previously delivered reminders must remain
  historically distinguishable.
- The current deadline must be re-evaluated before
  pending reminder delivery.

**Exceptions**

Previously delivered reminders must not be silently
rewritten to imply that the updated deadline was
always applicable.

**Violation Handling**

Prevent obsolete pending reminders from being
delivered as current deadline information.

**Verification Criteria**

- Updated deadlines establish consistent replacement
  reminder occurrences.
- Obsolete pending reminders are suppressed.
- Previously delivered reminder history remains
  retained.

### BR-COM-041 - Deadline Reminder Cancellation

**Rule Statement**

Pending deadline reminders must cease to be eligible
for delivery when their originating obligation
no longer satisfies the applicable reminder
conditions.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Reminder,
  Operational Obligation
- **Requirement References:** FR-COM-005
- **User Story References:** US-COM-008
- **Related Business Rules:** BR-COM-037, BR-COM-043

**Conditions**

Pending reminder cancellation must occur when:

- The originating obligation is completed.
- The originating obligation is cancelled.
- The originating deadline is removed.
- The reminder occurrence becomes obsolete.
- The applicable reminder policy is withdrawn.

Cancellation must not erase previously delivered
reminder history.

**Exceptions**

A distinct recurring obligation occurrence may
establish new eligible reminders.

**Violation Handling**

Suppress delivery of cancelled or obsolete reminder
occurrences.

**Verification Criteria**

- Completed obligations stop pending reminders.
- Cancelled obligations stop pending reminders.
- Removed deadlines do not produce further reminders.
- Historical delivered reminders remain retained.

### BR-COM-042 - Duplicate Deadline Reminder Prevention

**Rule Statement**

Repeated evaluation of the same logical deadline
reminder occurrence must not establish duplicate
equivalent reminders for the same intended
recipient.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Reminder, Deadline,
  User
- **Requirement References:** FR-COM-005,
  NFR-REL-003
- **User Story References:** US-COM-008
- **Related Business Rules:** BR-COM-030, BR-GLB-023

**Conditions**

The proposed logical reminder identity includes:

- Originating obligation identity.
- Applicable deadline occurrence or revision.
- Reminder policy occurrence.
- Intended recipient identity.

Distinct scheduled reminder occurrences may produce
separate reminders.

Retries of the same occurrence must not create
additional logical reminders.

**Exceptions**

Explicitly authorised manual reminders may be
represented as separate identifiable operations.

**Violation Handling**

Suppress duplicate reminder generation or return
the existing logical reminder result.

**Verification Criteria**

- Repeated reminder evaluation preserves uniqueness.
- Concurrent reminder processing preserves uniqueness.
- Different legitimate reminder occurrences remain
  independently identifiable.

### BR-COM-043 - Deadline Reminder Lifecycle

**Rule Statement**

A deadline reminder occurrence must occupy a valid
lifecycle state and may only transition through
explicitly permitted reminder operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Reminder, Notification
- **Requirement References:** FR-COM-005,
  NFR-REL-004
- **User Story References:** US-COM-008
- **Related Business Rules:** BR-COM-040, BR-COM-041,
  BR-GLB-025

**Conditions**

The proposed reminder occurrence states are:

| State     | Description                                                                                  |
|-----------|----------------------------------------------------------------------------------------------|
| Pending   | The reminder occurrence is scheduled for evaluation.                                         |
| Processed | The occurrence has successfully established its intended logical notification.               |
| Cancelled | The occurrence has been discontinued or superseded.                                          |
| Failed    | The occurrence could not be successfully processed and requires applicable failure handling. |

Reminder processing must remain distinguishable
from notification delivery and notification read
status.

Permitted transitions are defined in Section 13.3.

**Exceptions**

None outside explicitly permitted lifecycle
operations.

**Violation Handling**

Reject unsupported reminder lifecycle transitions.

**Verification Criteria**

- Valid reminder transitions succeed.
- Cancelled reminders cannot establish new
  notifications.
- Processed reminders do not generate duplicate
  logical notifications.
- Retryable failures can be handled without
  duplicating reminder occurrences.

## 11. Communication Operational Consistency

### BR-COM-044 - Communication Operation Atomicity

**Rule Statement**

Communication operations affecting multiple dependent
business records must complete atomically wherever
partial completion would establish an inconsistent
communication outcome.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message,
  Communication Recipient, Contextual Association,
  Notification
- **Requirement References:** NFR-REL-001,
  DR-INT-004
- **User Story References:** US-COM-002, US-COM-003,
  US-COM-005
- **Related Business Rules:** BR-GLB-021, BR-COM-008

**Conditions**

Applicable atomic operations include:

- Message submission and recipient establishment.
- Message submission and required contextual
  association.
- Recipient-specific notification creation.
- Communication changes requiring mandatory
  accountability records.

Where reminders are implemented, establishing the
logical notification and recording successful
reminder processing must remain consistent.

**Exceptions**

Independent external delivery attempts may occur
separately after successful communication creation.

**Violation Handling**

Prevent incomplete communication changes from
becoming effective.

**Verification Criteria**

- Failed message submission does not leave partial
  recipient relationships.
- Failed contextual association does not establish
  an invalid submitted message.
- Notification creation preserves recipient
  consistency.

### BR-COM-045 - Concurrent Communication Operation Consistency

**Rule Statement**

Concurrent communication operations must preserve
applicable participant, access, uniqueness and
lifecycle constraints.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message, Notification,
  Communication Recipient, Stakeholder Association
- **Requirement References:** NFR-REL-002
- **User Story References:** US-COM-002, US-COM-005,
  US-COM-007
- **Related Business Rules:** BR-GLB-022

**Conditions**

Consistency must be preserved during concurrent:

- Message submission and access revocation.
- Message submission and contextual resource changes.
- Equivalent notification generation attempts.
- Notification read status modifications.
- Communication retention and retrieval operations.

Where reminders are implemented, consistency must
also be preserved during concurrent deadline
changes, cancellation and reminder processing.

**Exceptions**

None.

**Violation Handling**

Reject or safely resolve conflicting operations
without establishing invalid effective outcomes.

**Verification Criteria**

- Concurrent notification generation preserves
  logical uniqueness.
- Concurrent access revocation does not establish
  unauthorised subsequent communication operations.
- Concurrent read status changes produce a valid
  effective status.
- Reminder processing respects effective deadline
  changes where applicable.

### BR-COM-046 - Duplicate Communication Operation Prevention

**Rule Statement**

Repeated execution of the same identifiable
communication submission operation must not
establish duplicate unintended messages.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message,
  Communication Recipient
- **Requirement References:** FR-COM-002,
  NFR-REL-003
- **User Story References:** US-COM-002
- **Related Business Rules:** BR-GLB-023

**Conditions**

- Retries of the same logical submission must not
  establish additional equivalent messages.
- Reusing an operation identity with conflicting
  submission information must be rejected.
- Distinct authorised messages may contain identical
  content.
- Duplicate prevention must not rely solely on
  message text or submission timestamps.

**Exceptions**

A user may intentionally submit a new message
containing the same content as a previous message.

**Violation Handling**

Return the existing logical submission result or
reject conflicting operation identity reuse.

**Verification Criteria**

- Repeated submission retries do not create
  duplicate messages.
- Conflicting operation identity reuse is rejected.
- Distinct messages containing identical content
  remain independently recordable.

### BR-COM-047 - Communication Information Minimisation

**Rule Statement**

Communication and notification functionality must
only disclose personal and operational information
necessary for its authorised business purpose.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message, Notification,
  User, Operational Resource
- **Requirement References:** NFR-PRV-001,
  NFR-PRV-002, FR-IAM-009
- **User Story References:** US-COM-002, US-COM-004,
  US-COM-005
- **Related Business Rules:** BR-GLB-035

**Conditions**

- Recipient information must be limited to permitted
  communication purposes.
- Notification content must not unnecessarily expose
  confidential financial information.
- Contractor communications must not unnecessarily
  disclose unrelated tenant information.
- External delivery content must respect its
  applicable confidentiality boundaries.
- Application logs must not unnecessarily reproduce
  confidential communication content.

**Exceptions**

Explicitly authorised disclosure may occur where
required for a supported business purpose or
applicable legal obligation.

**Violation Handling**

Prevent unnecessary or unauthorised information
disclosure.

**Verification Criteria**

- Communication retrieval respects field-level
  information restrictions.
- Notifications do not expose unrelated confidential
  information.
- Operational logging does not unnecessarily retain
  message content.

### BR-COM-048 - Communication Business Domain Independence

**Rule Statement**

Communication and notification functionality must
not independently establish or modify authoritative
operational business outcomes unless an explicitly
defined business operation authorises that
consequence.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Message, Notification,
  Operational Resource
- **Requirement References:** FR-COM-002, FR-COM-004,
  NFR-REL-004
- **User Story References:** US-COM-002, US-COM-005
- **Related Business Rules:** BR-GLB-036, BR-COM-031

**Conditions**

- A message requesting tenancy termination does not
  independently terminate a tenancy.
- A message claiming payment does not establish a
  recorded rental payment.
- A message reporting completed maintenance does
  not independently confirm work order completion.
- Reading a notification does not complete its
  originating operational obligation.
- Receiving a reminder does not extend or modify
  its originating deadline.
- Mandatory business operations must not depend on
  optional notification or reminder functionality.

**Exceptions**

Explicitly supported communication-driven actions
may initiate authorised business operations.

Such operations must independently satisfy all
applicable domain business rules.

**Violation Handling**

Prevent communications from establishing unsupported
operational state changes.

**Verification Criteria**

- Message submission does not bypass tenancy
  lifecycle rules.
- Notification reading does not complete maintenance
  work.
- Reminder processing does not modify authoritative
  deadlines.
- Mandatory operational workflows remain available
  when optional notification functionality is
  unavailable.

## 12. Supported Communication Policies

### 12.1 Communication Participant Policy

The following table establishes the proposed
baseline communication access policy.

| Persona                | Internal Messages                     | Stakeholder Messages                           | Contextual Communications                   |
|------------------------|---------------------------------------|------------------------------------------------|---------------------------------------------|
| Agency Administrator   | Authorised                            | Authorised within agency scope                 | Authorised within applicable resource scope |
| Property Manager       | Authorised                            | Authorised within operational responsibilities | Authorised within applicable resource scope |
| Property Owner         | Not permitted through owner role      | Authorised agency-mediated communication       | Permitted ownership-related communications  |
| Tenant                 | Not permitted through tenant role     | Authorised agency-mediated communication       | Permitted tenancy-related communications    |
| Contractor             | Not permitted through contractor role | Authorised agency-mediated communication       | Permitted assignment-related communications |
| Platform Administrator | Not automatically permitted           | Not automatically permitted                    | Not automatically permitted                 |

These permissions remain subject to the applicable
role-based and resource-level authorisation rules.

The table represents communication eligibility
rather than a complete application permission
matrix.

### 12.2 Supported Contextual Resources

| Resource              | Release  | Contextual Purpose                        |
|-----------------------|----------|-------------------------------------------|
| Property              | MVP      | Property management discussions           |
| Rental Unit           | MVP      | Unit-specific operational discussions     |
| Tenancy               | MVP      | Tenancy-related stakeholder communication |
| Maintenance Request   | MVP      | Maintenance issue discussions             |
| Work Order            | MVP      | Contractor work coordination              |
| Inspection            | Post-MVP | Inspection coordination and findings      |
| Compliance Obligation | Post-MVP | Compliance-related discussions            |

Post-MVP contextual resource types require
confirmation against their corresponding functional
requirements before implementation.

### 12.3 Proposed Operational Notification Events

| Event                                 | Potential Recipients                          | Release            |
|---------------------------------------|-----------------------------------------------|--------------------|
| Maintenance request submitted         | Responsible agency staff                      | MVP                |
| Maintenance request approved          | Relevant submitting stakeholder               | MVP                |
| Maintenance request rejected          | Relevant submitting stakeholder               | MVP                |
| Contractor assigned                   | Assigned contractor                           | MVP                |
| Contractor reassigned                 | Relevant previous and replacement contractors | MVP                |
| Maintenance completion reported       | Responsible agency staff                      | MVP                |
| Maintenance completion confirmed      | Relevant authorised stakeholders              | MVP                |
| Maintenance schedule changed          | Assigned contractor and relevant stakeholders | MVP                |
| Stakeholder message submitted         | Intended eligible message recipients          | MVP                |
| Tenancy renewal recorded              | Relevant authorised tenancy stakeholders      | MVP candidate      |
| Rental obligation becomes outstanding | Relevant authorised financial stakeholders    | Post-MVP candidate |
| Inspection scheduled                  | Relevant authorised inspection stakeholders   | Post-MVP candidate |
| Compliance deadline approaching       | Responsible authorised stakeholders           | Post-MVP           |

This table represents proposed notification event
coverage.

Only explicitly approved and implemented event
classifications must generate notifications.

The presence of an event in this table does not
independently establish a mandatory release
requirement.

### 12.4 Notification Delivery Channels

The proposed MVP notification channel is
in-application notification retrieval.

Additional delivery channels may include:

- Email notifications.
- Push notifications.
- SMS notifications.

These channels require separately defined delivery,
privacy, consent and failure handling policies
before implementation.

Account verification, account recovery and agency
invitation emails remain governed by their
respective identity and agency management rules.

### 12.5 Communication Confidentiality

Communication confidentiality must be evaluated
independently of contextual resource visibility.

A single operational resource may contain multiple
communications possessing different authorised
audiences.

Communication retrieval must therefore evaluate
the visibility of individual communications rather
than assuming that every communication inherits
unrestricted access from its contextual resource.

## 13. Communication Lifecycle Specifications

### 13.1 Message Lifecycle

The proposed MVP message lifecycle is intentionally
limited.

| Current State | Operation                 | Resulting State | Preconditions                                 |
|---------------|---------------------------|-----------------|-----------------------------------------------|
| None          | Submit message            | Submitted       | Valid sender, recipients, content and context |
| Submitted     | Retrieve message          | Submitted       | Applicable communication access               |
| Submitted     | Submit correction message | Submitted       | New authorised communication operation        |

Ordinary editing, recall and deletion are not
included in the proposed submitted message
lifecycle.

Approved retention, disposal and privacy correction
operations remain separately governed.

Draft message persistence is not a mandatory MVP
capability.

### 13.2 Notification Read Status Lifecycle

| Current State | Operation             | Resulting State | Preconditions                  |
|---------------|-----------------------|-----------------|--------------------------------|
| None          | Generate notification | Unread          | Valid notification generation  |
| Unread        | Mark as read          | Read            | Authorised recipient operation |
| Read          | Mark as unread        | Unread          | Authorised recipient operation |
| Read          | Mark as read          | Read            | Repeated valid operation       |
| Unread        | Mark as unread        | Unread          | Repeated valid operation       |

Notification read status must remain independent
of delivery outcomes and originating business
resource states.

### 13.3 Deadline Reminder Lifecycle

| Current State | Operation                 | Resulting State | Preconditions                                                    |
|---------------|---------------------------|-----------------|------------------------------------------------------------------|
| None          | Establish occurrence      | Pending         | Valid obligation, deadline and reminder policy                   |
| Pending       | Process due occurrence    | Processed       | Current eligibility and successful logical notification creation |
| Pending       | Cancel occurrence         | Cancelled       | Obligation or occurrence no longer eligible                      |
| Pending       | Supersede occurrence      | Cancelled       | Authoritative deadline or reminder policy changed                |
| Pending       | Record processing failure | Failed          | Processing cannot complete successfully                          |
| Failed        | Retry occurrence          | Pending         | Retry permitted and occurrence remains eligible                  |
| Failed        | Cancel occurrence         | Cancelled       | Occurrence no longer eligible or retry discontinued              |

Processed and Cancelled are terminal reminder
occurrence states.

A superseded occurrence may be replaced by a new
independently identifiable reminder occurrence.

Successful reminder processing does not establish
confirmed external delivery or recipient reading.

### 13.4 Notification Delivery Lifecycle

Where external notification delivery is supported,
delivery attempts may possess the following
proposed outcomes:

| Outcome    | Description                                                            |
|------------|------------------------------------------------------------------------|
| Pending    | A delivery attempt is awaiting processing.                             |
| Accepted   | The external delivery provider has accepted the request.               |
| Delivered  | Delivery has been confirmed where observable.                          |
| Failed     | The delivery attempt was unsuccessful.                                 |
| Suppressed | Delivery was prevented by applicable eligibility or policy conditions. |

These outcomes apply to individual delivery
attempts rather than the originating business
event.

A retry may establish a new delivery attempt
without establishing a new logical notification.

### 13.5 Lifecycle Independence

The following business concepts must remain
independently represented:

- Submitted message.
- Business event.
- Logical notification.
- Notification delivery attempt.
- Notification read status.
- Deadline reminder occurrence.
- Operational obligation status.

The following consequences must not be inferred
solely from another entity's state:

- Message submission does not indicate reading.
- Notification generation does not indicate
  external delivery.
- External delivery does not indicate reading.
- Notification reading does not indicate acceptance
  of an operational decision.
- Reminder processing does not indicate obligation
  completion.
- Obligation completion does not erase historical
  communications.

## 14. Communication Derivation and Temporal Conventions

### 14.1 Unread Notification Count

Where unread notification counts are presented,
the count must represent the number of currently
accessible recipient-specific notifications
possessing Unread status.

    Unread Notification Count =
        Count of Accessible Unread Notifications
        Belonging to the Relevant Recipient

Example:

| Notification | Recipient | Read Status | Accessible |
|--------------|-----------|-------------|------------|
| N-001        | User A    | Unread      | Yes        |
| N-002        | User A    | Read        | Yes        |
| N-003        | User A    | Unread      | Yes        |
| N-004        | User A    | Unread      | No         |
| N-005        | User B    | Unread      | Yes        |

    User A Unread Notification Count = 2

Inaccessible notifications and notifications
belonging to other users must not contribute
to the visible count.

### 14.2 Communication Chronological Ordering

Communication history must be ordered using an
authoritative communication timestamp.

The proposed ordering convention is:

1. Submission timestamp.
2. Stable unique communication identifier.

The secondary ordering criterion ensures
deterministic retrieval where multiple
communications share the same timestamp.

Chronological ordering does not independently
establish causal relationships between separate
business operations.

### 14.3 Logical Notification Identity

The proposed logical notification identity is:

    Notification Identity =
        Business Event Identity
        + Recipient Identity
        + Notification Classification

Example:

| Event   | Recipient | Classification      | Outcome                      |
|---------|-----------|---------------------|------------------------------|
| EVT-001 | User A    | Contractor Assigned | Create notification          |
| EVT-001 | User A    | Contractor Assigned | Existing notification        |
| EVT-001 | User B    | Contractor Assigned | Create separate notification |
| EVT-002 | User A    | Contractor Assigned | Create separate notification |

The identity represents a logical uniqueness
convention rather than a prescribed database
primary key format.

### 14.4 Deadline Reminder Calculation

For reminder policies expressed as a lead time
before a deadline, the proposed calculation is:

    Reminder Occurrence =
        Authoritative Deadline
        - Applicable Reminder Lead Time

Example:

    Deadline: 20 June 2027
    Reminder Lead Time: 7 calendar days
    Reminder Date: 13 June 2027

For date-only deadlines, an approved local reminder
time must be applied before determining the
corresponding processing timestamp.

Calendar-day calculations and elapsed-duration
calculations must remain distinguishable.

### 14.5 Deadline Reminder Eligibility Evaluation

A pending reminder is eligible for processing only
when all applicable conditions are satisfied:

- The reminder occurrence remains pending.
- Its scheduled occurrence has become due.
- The originating obligation remains eligible.
- The authoritative deadline remains consistent.
- The reminder policy remains applicable.
- The intended recipient remains authorised.
- The logical reminder occurrence has not already
  been successfully processed.

Failure to satisfy an applicable condition must
prevent invalid reminder delivery.

### 14.6 Reminder Lead Time Conventions

Potential reminder lead times may include:

- Thirty calendar days before a deadline.
- Seven calendar days before a deadline.
- One calendar day before a deadline.
- The applicable deadline date.

These values are illustrative policy candidates
rather than approved universal reminder schedules.

Reminder lead times must be established according
to the originating obligation type and applicable
business requirements.

### 14.7 Historical Event Information

A notification may describe an event that was
accurate when the event occurred but no longer
represents the current operational state.

For example:

- A contractor is assigned to a work order.
- An assignment notification is generated.
- The contractor is subsequently reassigned.

The original assignment event remains historically
valid.

However, the original notification must not
establish continuing assignment access or imply
that the historical assignment remains effective.

Current operational information must be retrieved
from the authoritative originating business domain.

## 15. Requirement Traceability

| Requirement | Business Rule References                                                                                                                                       |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FR-COM-001  | BR-COM-002–004, BR-COM-009, BR-COM-010                                                                                                                         |
| FR-COM-002  | BR-COM-001–008, BR-COM-011, BR-COM-012, BR-COM-017, BR-COM-046, BR-COM-048                                                                                     |
| FR-COM-003  | BR-COM-001, BR-COM-002, BR-COM-008, BR-COM-010, BR-COM-013–016                                                                                                 |
| FR-COM-004  | BR-COM-002, BR-COM-024–036, BR-COM-048                                                                                                                         |
| FR-COM-005  | BR-COM-037–043                                                                                                                                                 |
| FR-COM-006  | BR-COM-007, BR-COM-016–023                                                                                                                                     |
| FR-AGY-009  | BR-COM-001, BR-COM-009, BR-COM-018, BR-COM-026, BR-COM-039                                                                                                     |
| FR-IAM-007  | BR-COM-009                                                                                                                                                     |
| FR-IAM-008  | BR-COM-011                                                                                                                                                     |
| FR-IAM-009  | BR-COM-003, BR-COM-004, BR-COM-010–012, BR-COM-014, BR-COM-016, BR-COM-018, BR-COM-019, BR-COM-026, BR-COM-029, BR-COM-034, BR-COM-036, BR-COM-039, BR-COM-047 |
| DR-INT-003  | BR-COM-005                                                                                                                                                     |
| DR-INT-004  | BR-COM-005, BR-COM-013, BR-COM-015, BR-COM-028, BR-COM-035, BR-COM-044                                                                                         |
| DR-ISO-001  | BR-COM-001                                                                                                                                                     |
| DR-ISO-002  | BR-COM-015                                                                                                                                                     |
| DR-VAL-001  | BR-COM-006, BR-COM-027                                                                                                                                         |
| DR-VAL-003  | BR-COM-006                                                                                                                                                     |
| DR-STO-004  | BR-COM-022, BR-COM-038                                                                                                                                         |
| DR-RET-001  | BR-COM-023                                                                                                                                                     |
| DR-RET-002  | BR-COM-017, BR-COM-020, BR-COM-021                                                                                                                             |
| DR-RET-003  | BR-COM-023                                                                                                                                                     |
| DR-AUD-001  | BR-COM-007, BR-COM-027, BR-COM-032                                                                                                                             |
| DR-AUD-002  | BR-COM-021                                                                                                                                                     |
| NFR-SEC-006 | BR-COM-006                                                                                                                                                     |
| NFR-PRV-001 | BR-COM-012, BR-COM-029, BR-COM-047                                                                                                                             |
| NFR-PRV-002 | BR-COM-047                                                                                                                                                     |
| NFR-PRV-005 | BR-COM-023                                                                                                                                                     |
| NFR-REL-001 | BR-COM-008, BR-COM-025, BR-COM-044                                                                                                                             |
| NFR-REL-002 | BR-COM-040, BR-COM-045                                                                                                                                         |
| NFR-REL-003 | BR-COM-030, BR-COM-042, BR-COM-046                                                                                                                             |
| NFR-REL-004 | BR-COM-031, BR-COM-032, BR-COM-043, BR-COM-048                                                                                                                 |

Detailed user story traceability is established
within the individual business rule attributes.

## 16. Domain Dependencies

### 16.1 Agency and Organisation Management

Communication functionality depends on:

- Valid agency contexts.
- Agency membership relationships.
- Organisational data isolation.
- Agency-specific permissions.
- Agency lifecycle restrictions.

### 16.2 User and Access Management

Communication functionality depends on:

- Authenticated user identities.
- Account eligibility.
- Role-based authorisation.
- Stakeholder association eligibility.
- Resource-level access restrictions.
- Effective access revocation.

### 16.3 Property and Portfolio Management

Property-related communications depend on:

- Valid property and rental unit records.
- Property ownership associations.
- Property manager responsibilities.
- Applicable property lifecycle restrictions.

### 16.4 Tenancy Management

Tenancy-related communications depend on:

- Valid tenancy records.
- Tenant associations.
- Applicable tenancy effective periods.
- Tenancy-related operational events.
- Historical stakeholder access policies.

### 16.5 Financial Management

Financial management may provide:

- Rental charge events.
- Rental payment recording events.
- Outstanding rental obligation information.
- Supported financial deadlines.

Communication records must not independently
establish or modify authoritative financial
transactions.

### 16.6 Maintenance and Contractor Management

Maintenance management provides:

- Maintenance request contexts.
- Work order contexts.
- Contractor associations.
- Contractor assignment relationships.
- Maintenance lifecycle events.
- Maintenance scheduling information.

Maintenance notification failure must not
independently reverse a successfully completed
maintenance operation.

### 16.7 Inspection Management

Post-MVP inspection management may provide:

- Inspection contextual resources.
- Inspection scheduling events.
- Inspection follow-up obligations.
- Supported inspection deadlines.

### 16.8 Compliance Management

Post-MVP compliance management may provide:

- Compliance contextual resources.
- Regulatory obligation information.
- Compliance documentation expiry dates.
- Supported compliance deadlines.

Reminder generation must not independently
establish legal compliance or obligation
completion.

### 16.9 Platform Administration

Platform administration provides applicable:

- User account suspension restrictions.
- Agency account suspension restrictions.
- Platform-level permission boundaries.
- Administrative activity accountability.

Platform-level administrative access must not
independently establish unrestricted access to
confidential agency communications.

## 17. Release and Enforcement Considerations

### 17.1 Mandatory MVP Functionality

The following capabilities constitute mandatory
MVP communication functionality:

- Authorised stakeholder communication.
- Contextual communication association.
- Contextual communication retrieval.
- Communication history preservation and retrieval.
- Organisational isolation.
- Communication participant eligibility.
- Communication confidentiality.
- Communication operational consistency.

### 17.2 Conditional MVP Functionality

The following capabilities remain Should Have
functionality within the MVP:

- Internal agency communication.
- Operational notification generation.
- Notification retrieval.
- Notification read status management.
- Notification unread counts where presented.

Business rules governing these capabilities become
enforceable whenever the corresponding capability
is implemented.

Conditional enforcement does not permit implemented
functionality to violate its applicable rules.

### 17.3 Post-MVP Functionality

The following capabilities are classified as
Post-MVP:

- Deadline reminder generation.
- Deadline reminder scheduling.
- Deadline reminder rescheduling.
- Deadline reminder cancellation.
- Deadline reminder duplicate prevention.
- Deadline reminder lifecycle management.

Mandatory MVP workflows must not depend on the
availability of these capabilities.

### 17.4 Business Domain Independence

The originating business domain remains authoritative
for its own operational information and lifecycle
decisions.

Communication and notification functionality
consumes or references authoritative business
information.

It must not establish a competing authoritative
representation of operational resource state.

## 18. Unresolved Business Decisions

The following decisions require confirmation before
the affected business rules are considered final.

| Identifier | Decision                                     | Related Business Rules | Proposed Direction                                                                    | Status     |
|------------|----------------------------------------------|------------------------|---------------------------------------------------------------------------------------|------------|
| BD-COM-001 | Communication classifications                | BR-COM-002             | Internal message, stakeholder message, operational notification and deadline reminder | Proposed   |
| BD-COM-002 | Message recipient cardinality                | BR-COM-005             | One sender and one or more distinct recipients                                        | Proposed   |
| BD-COM-003 | Direct external stakeholder communication    | BR-COM-011             | Agency-mediated communication by default                                              | Proposed   |
| BD-COM-004 | Primary contextual resource cardinality      | BR-COM-013             | One primary operational resource per message                                          | Proposed   |
| BD-COM-005 | Context-free stakeholder messaging           | BR-COM-011, BR-COM-013 | Require an eligible operational context for external stakeholder communication        | Proposed   |
| BD-COM-006 | Message content limits                       | BR-COM-006             | Establish supported text format and maximum content length                            | Unresolved |
| BD-COM-007 | Communication attachment support             | BR-COM-006             | Optional capability requiring separate file access rules                              | Unresolved |
| BD-COM-008 | Submitted message modification               | BR-COM-021             | No ordinary editing or recall; corrections through new messages                       | Proposed   |
| BD-COM-009 | Historical stakeholder communication access  | BR-COM-018, BR-COM-019 | Explicit relationship-specific historical access policy                               | Unresolved |
| BD-COM-010 | Supervisory communication visibility         | BR-COM-010, BR-COM-016 | Explicit agency permissions rather than universal staff access                        | Proposed   |
| BD-COM-011 | Communication retention periods              | BR-COM-023             | Establish approved retention and disposal schedules                                   | Unresolved |
| BD-COM-012 | Supported notification event coverage        | BR-COM-024             | Begin with selected maintenance and communication events                              | Proposed   |
| BD-COM-013 | Notification delivery channels               | BR-COM-031, BR-COM-032 | In-application notifications initially                                                | Proposed   |
| BD-COM-014 | Notification delivery retry policy           | BR-COM-031             | Bounded retry and identifiable failure handling                                       | Unresolved |
| BD-COM-015 | Logical notification uniqueness              | BR-COM-030             | Event, recipient and notification classification                                      | Proposed   |
| BD-COM-016 | Notification read status behaviour           | BR-COM-033–035         | Initially unread with explicit read and unread operations                             | Proposed   |
| BD-COM-017 | Notification retention policy                | BR-COM-023             | Separate appropriate notification retention policy                                    | Unresolved |
| BD-COM-018 | Supported deadline sources                   | BR-COM-037             | Explicitly approved obligation types                                                  | Unresolved |
| BD-COM-019 | Reminder lead times                          | BR-COM-038             | Obligation-specific reminder policies                                                 | Unresolved |
| BD-COM-020 | Date-only reminder processing time           | BR-COM-038             | Approved local time within applicable business timezone                               | Unresolved |
| BD-COM-021 | Missed reminder processing                   | BR-COM-038, BR-COM-043 | Establish catch-up and expiry policies                                                | Unresolved |
| BD-COM-022 | Deadline reminder lifecycle                  | BR-COM-043             | Pending, Processed, Cancelled and Failed                                              | Proposed   |
| BD-COM-023 | Completed resource communication eligibility | BR-COM-014             | Explicitly authorised follow-up communication                                         | Unresolved |
| BD-COM-024 | Notification preferences                     | BR-COM-026             | Define optional user and agency notification preferences separately                   | Unresolved |
| BD-COM-025 | Communication redaction process              | BR-COM-020, BR-COM-021 | Controlled privacy and historical correction operations                               | Unresolved |

Unresolved decisions must not be silently resolved
through implementation choices.

Decisions affecting approved requirements or
release scope must be reviewed against the
corresponding planning specifications.

## 19. Verification Summary

### 19.1 Structural Verification

Verification must establish that:

- Agency-scoped communications possess valid
  organisational ownership.
- Submitted messages identify valid senders.
- Submitted messages identify valid recipients.
- Duplicate recipient relationships are prevented.
- Contextual associations identify valid operational
  resources.
- Recipient-specific notifications possess valid
  recipient ownership.
- Cross-agency communication relationships are
  prevented.

### 19.2 Authorisation Verification

Verification must establish that:

- Only eligible users can submit communications.
- Internal communications remain confidential.
- External stakeholder communication remains
  within approved relationship boundaries.
- Contextual resource access does not expose all
  associated communications.
- Historical communication access remains
  independently authorised.
- Effective access revocation prevents subsequent
  unauthorised communication operations.
- Notification recipients satisfy applicable
  eligibility conditions.

### 19.3 Historical Verification

Verification must establish that:

- Submitted communications remain attributable.
- Original recipient relationships remain retained.
- Contextual resource associations remain traceable.
- Submitted communication content cannot be
  silently modified.
- Historical communications remain retrievable
  according to applicable access policies.
- Retention and disposal operations preserve
  required historical consistency.

### 19.4 Notification Verification

Verification must establish that:

- Supported business events generate applicable
  notifications.
- Failed business operations do not generate
  misleading success notifications.
- Duplicate event processing does not create
  duplicate logical notifications.
- Notification delivery failure remains independent
  of originating business operation success.
- Notifications remain recipient-specific.
- Read status remains independent between
  recipients.
- Unread counts remain accurate where presented.

### 19.5 Deadline Reminder Verification

Where Post-MVP reminder functionality is implemented,
verification must establish that:

- Supported outstanding obligations can establish
  valid reminders.
- Reminder occurrence timestamps remain consistent.
- Updated deadlines supersede obsolete pending
  reminders.
- Completed obligations prevent further pending
  reminder delivery.
- Cancelled obligations prevent further pending
  reminder delivery.
- Revoked recipients do not receive protected
  reminders.
- Repeated reminder processing preserves logical
  uniqueness.
- Reminder lifecycle transitions remain valid.

### 19.6 Operational Consistency Verification

Verification must establish that:

- Failed message submissions do not establish
  partial communication records.
- Concurrent notification generation preserves
  uniqueness.
- Concurrent read status operations preserve
  valid effective states.
- Duplicate message submission retries do not
  establish unintended duplicate messages.
- Communication functionality does not independently
  modify authoritative operational outcomes.
- Optional notification functionality does not
  block mandatory business operations.

### 19.7 Representative Business Scenarios

| Scenario                                                     | Expected Outcome                                                    |
|--------------------------------------------------------------|---------------------------------------------------------------------|
| Tenant messages the responsible property manager             | Valid stakeholder communication is established.                     |
| Tenant attempts to message an unrelated agency employee      | Communication is rejected.                                          |
| Property manager submits a message with an invalid recipient | Submission is rejected without partial distribution.                |
| Property owner retrieves property communications             | Only authorised communications are returned.                        |
| Tenant attempts to retrieve an internal agency discussion    | Access is denied.                                                   |
| Replacement contractor retrieves a work order                | Previous contractor communications are not automatically disclosed. |
| User attempts to edit a submitted message                    | Ordinary modification is rejected.                                  |
| User retries the same message submission                     | No unintended duplicate message is established.                     |
| Maintenance request submission succeeds                      | Applicable notifications may be generated.                          |
| Maintenance request submission fails                         | No misleading success notification is generated.                    |
| The same assignment event is processed twice                 | No duplicate equivalent notification is established.                |
| Two users receive notifications from the same event          | Each user possesses independent notification state.                 |
| One recipient marks their notification as read               | Other recipients remain unaffected.                                 |
| Notification delivery fails after contractor assignment      | The valid contractor assignment remains effective.                  |
| A notification recipient loses resource access               | Subsequent protected notification disclosure is prevented.          |
| A deadline changes before reminder processing                | Obsolete pending reminders are superseded.                          |
| An obligation is completed before its reminder becomes due   | Further pending reminder delivery is prevented.                     |
| A tenant reads an outstanding rent notification              | The outstanding rental balance remains unchanged.                   |
| A contractor reads a maintenance notification                | The work order lifecycle remains unchanged.                         |

## 20. Specification Maintenance

This document must be reviewed whenever changes
affect:

- Communication functional requirements.
- Communication user stories.
- Supported communication classifications.
- Communication participant eligibility.
- Contextual resource associations.
- Communication confidentiality policies.
- Historical communication access.
- Communication retention requirements.
- Supported operational notification events.
- Notification delivery channels.
- Notification read status behaviour.
- Deadline reminder policies.
- Relevant business domain lifecycle rules.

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
- Notification processing behaviour.
- Automated verification scenarios.
- Historical communication information.

Approved changes must remain traceable through
the applicable project change management process.
