# EP-COM - Communication and Notifications

[User Stories](README.md) | [User Roles and Personas](personas.md) | [Functional Requirements](../requirements/functional/communication-notifications.md)

## 1. Epic Overview

### 1.1 Description

The Communication and Notifications epic establishes
the capabilities required to facilitate communication
between authorised EstateCore users and provide
visibility into significant operational events.

This epic encompasses internal agency communication,
stakeholder communication, contextual messaging,
operational notifications, deadline reminders and
historical communication retrieval.

Communication capabilities support operational
coordination across agency, property, tenancy,
financial and maintenance management activities.

### 1.2 Business Objectives

- Centralise operational communications.
- Improve communication between agency staff.
- Facilitate communication between authorised
  stakeholders.
- Associate communications with relevant operational
  records.
- Improve visibility into significant operational events.
- Reduce the likelihood of overlooked operational
  obligations.
- Preserve historical communication information.
- Improve accountability and communication traceability.
- Prevent unauthorised communication and disclosure.
- Maintain organisational and resource-level access
  boundaries.

### 1.3 Associated Personas

| Persona Identifier | Persona              | Relationship                                                                                      |
|--------------------|----------------------|---------------------------------------------------------------------------------------------------|
| PER-AGY            | Agency Administrator | Coordinates internal agency communications and oversees operational activities.                   |
| PER-MGR            | Property Manager     | Communicates with relevant stakeholders regarding property management activities.                 |
| PER-OWN            | Property Owner       | Receives relevant property-related communications and notifications.                              |
| PER-TEN            | Tenant               | Communicates with authorised stakeholders regarding tenancy and maintenance activities.           |
| PER-CON            | Contractor           | Communicates regarding assigned maintenance work and receives relevant operational notifications. |

### 1.4 Business Value

This epic reduces fragmented communication by enabling
relevant operational discussions to occur within
EstateCore.

Contextual communication improves the traceability
of discussions associated with properties, tenancies,
maintenance requests and work orders.

Operational notifications and deadline reminders
support timely awareness of significant events and
outstanding obligations.

Historical communication records provide additional
operational context and accountability.

### 1.5 Scope

The scope of this epic includes:

- Internal agency messaging.
- Authorised stakeholder messaging.
- Message sender and recipient identification.
- Contextual communication associations.
- Operational notification generation.
- Notification retrieval.
- Notification read and unread status tracking.
- Deadline reminder generation.
- Deadline reminder updates and cancellation.
- Historical communication retrieval.
- Communication access control.

The MVP focuses on contextual operational
communication rather than establishing a standalone
general-purpose messaging platform.

Real-time chat, voice communication, video
communication and advanced communication automation
are outside the MVP scope.

### 1.6 Requirement References

- FR-COM-001 - Internal Agency Communication.
- FR-COM-002 - Stakeholder Communication.
- FR-COM-003 - Contextual Communication.
- FR-COM-004 - Operational Notifications.
- FR-COM-005 - Deadline Reminders.
- FR-COM-006 - Communication History.

### 1.7 Dependencies

- EP-AGY - Agency and Organisation Management.
- EP-IAM - User and Access Management.
- EP-PRP - Property and Portfolio Management.
- EP-TEN - Tenancy Management.
- EP-MNT - Maintenance and Contractor Management.

Communication functionality depends on established
user accounts, organisational environments, stakeholder
associations and applicable resource-level permissions.

Contextual communication additionally depends on
the availability of its associated operational records.

Operational notifications and deadline reminders
depend on supported events and obligations originating
from relevant business domains.

### 1.8 Release Coverage

- **Priority:** Must Have
- **Release:** MVP and Post-MVP

Stakeholder communication, contextual communication
and communication history constitute mandatory MVP
functionality.

Internal agency communication and operational
notifications are classified as Should Have
functionality within the MVP.

Deadline reminders are classified as Should Have
Post-MVP functionality.

## 2. Feature Catalogue

| Feature Identifier | Feature                                  | Priority    | Release          |
|--------------------|------------------------------------------|-------------|------------------|
| FT-COM-001         | Internal Agency Communication            | Should Have | MVP              |
| FT-COM-002         | Stakeholder and Contextual Communication | Must Have   | MVP              |
| FT-COM-003         | Notifications and Reminders              | Should Have | MVP and Post-MVP |
| FT-COM-004         | Communication History                    | Must Have   | MVP              |

## 3. Features and User Stories

### 3.1 FT-COM-001 - Internal Agency Communication

#### Feature Description

Enables authorised agency staff to exchange internal
communications regarding operational activities
within their agency.

Internal communications may be associated with
relevant operational records and shall remain
restricted to authorised agency staff.

#### Feature Attributes

- **Parent Epic:** EP-COM
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-COM-001
  - FR-AGY-009
  - FR-IAM-007
  - FR-IAM-009
- **Dependencies:**
  - EP-AGY
  - EP-IAM

#### Business Value

Improves coordination between agency staff and
provides a centralised mechanism for discussing
operational activities without disclosing internal
communications to external stakeholders.

#### Associated User Stories

| Identifier | User Story                        | Priority    | Release |
|------------|-----------------------------------|-------------|---------|
| US-COM-001 | Exchange Internal Agency Messages | Should Have | MVP     |

#### US-COM-001 - Exchange Internal Agency Messages

**User Story**

As a property manager,
I want to exchange internal messages with authorised
staff members within my agency,
so that operational activities can be coordinated
without relying on external communication channels.

**Attributes**

- **Parent Epic:** EP-COM
- **Parent Feature:** FT-COM-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-COM-001
  - FR-AGY-009
  - FR-IAM-007
  - FR-IAM-009
  - DR-AUD-001
- **Dependencies:**
  - EP-AGY
  - EP-IAM

**Acceptance Criteria**

**Scenario 1: Send an internal agency message**

- **Given** an authorised agency staff member and
  an eligible recipient within the same agency.
- **When** the staff member submits a valid internal
  message.
- **Then** the message is successfully recorded.
- **And** the intended recipient can retrieve the
  message.

**Scenario 2: Retrieve internal agency messages**

- **Given** existing internal agency communications.
- **When** an authorised agency staff member retrieves
  their permitted communications.
- **Then** applicable internal messages are returned.

**Scenario 3: Associate an internal message with an operational record**

- **Given** an authorised agency staff member and
  an accessible operational record.
- **When** the staff member submits an internal
  message associated with that record.
- **Then** the message is associated with the relevant
  operational record.

**Scenario 4: Internal message identification**

- **Given** a successfully submitted internal message.
- **When** an authorised user retrieves the message.
- **Then** the message identifies its sender, intended
  recipients and submission timestamp.

**Scenario 5: Invalid internal message**

- **Given** an authorised agency staff member.
- **When** incomplete or invalid message information
  is submitted.
- **Then** the submission is rejected.
- **And** no invalid communication record is created.

**Scenario 6: External stakeholder access restriction**

- **Given** an internal agency communication.
- **When** an external stakeholder without applicable
  internal communication permissions attempts to
  retrieve the message.
- **Then** access is denied.
- **And** the internal message is not disclosed.

**Scenario 7: Cross-agency internal communication**

- **Given** an agency staff member operating within
  an authorised agency environment.
- **When** the staff member attempts to establish
  an internal communication with an unauthorised
  recipient from another agency.
- **Then** the operation is rejected.

**Scenario 8: Revoked agency membership**

- **Given** a user whose applicable agency membership
  has been removed.
- **When** the user attempts to access internal
  communications using permissions previously granted
  by that membership.
- **Then** access is denied.

### 3.2 FT-COM-002 - Stakeholder and Contextual Communication

#### Feature Description

Enables authorised EstateCore users to exchange
messages with relevant stakeholders within their
permitted organisational and resource associations.

Communications may be associated with supported
operational records to preserve relevant business
context.

#### Feature Attributes

- **Parent Epic:** EP-COM
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
  - PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-COM-002
  - FR-COM-003
  - FR-IAM-008
  - FR-IAM-009
  - FR-AGY-009
  - DR-ISO-002
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP
  - EP-TEN
  - EP-MNT

#### Business Value

Provides stakeholders with a centralised mechanism
for communicating regarding relevant property
management activities.

Associating communications with operational records
improves traceability and reduces the separation
between business activities and their associated
discussions.

#### Associated User Stories

| Identifier | User Story                                        | Priority  | Release |
|------------|---------------------------------------------------|-----------|---------|
| US-COM-002 | Exchange Stakeholder Messages                     | Must Have | MVP     |
| US-COM-003 | Associate Communications with Operational Records | Must Have | MVP     |
| US-COM-004 | View Contextual Communications                    | Must Have | MVP     |

#### US-COM-002 - Exchange Stakeholder Messages

**User Story**

As a property manager,
I want to exchange messages with authorised property
owners, tenants and contractors,
so that relevant property management activities
can be coordinated effectively.

**Attributes**

- **Parent Epic:** EP-COM
- **Parent Feature:** FT-COM-002
- **Persona:** PER-MGR
- **Additional Beneficiaries:** PER-AGY, PER-OWN,
  PER-TEN, PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-COM-002
  - FR-IAM-008
  - FR-IAM-009
  - FR-AGY-009
  - DR-AUD-001
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - Relevant stakeholder associations

**Acceptance Criteria**

**Scenario 1: Property manager communication with a property owner**

- **Given** a property manager and a property owner
  with applicable authorised property associations.
- **When** the property manager submits a valid
  message to the owner.
- **Then** the message is successfully recorded.
- **And** the intended recipient can retrieve it.

**Scenario 2: Tenant communication with agency staff**

- **Given** a tenant with an applicable tenancy
  association.
- **When** the tenant submits a valid message to
  an eligible agency staff member.
- **Then** the message is successfully recorded.
- **And** the intended recipient can retrieve it.

**Scenario 3: Contractor communication regarding assigned work**

- **Given** a contractor assigned to an authorised
  maintenance work order.
- **When** the contractor submits a permitted
  communication regarding the assigned work.
- **Then** the communication is successfully recorded.
- **And** it is accessible to the authorised intended
  recipients.

**Scenario 4: Respond to a stakeholder message**

- **Given** an existing stakeholder communication.
- **When** an authorised recipient submits a valid
  response.
- **Then** the response is successfully recorded.
- **And** its applicable communication context is
  retained.

**Scenario 5: Stakeholder message identification**

- **Given** a successfully submitted stakeholder
  message.
- **When** an authorised user retrieves the message.
- **Then** the sender, intended recipients, message
  content and submission timestamp are available.

**Scenario 6: Invalid stakeholder message**

- **Given** an authorised user.
- **When** invalid or incomplete message information
  is submitted.
- **Then** the submission is rejected.
- **And** no invalid message is created.

**Scenario 7: Unauthorised stakeholder recipient**

- **Given** a user without an applicable communication
  relationship to another stakeholder.
- **When** the user attempts to send a message to
  that stakeholder.
- **Then** the operation is rejected.

**Scenario 8: Unauthorised message retrieval**

- **Given** an existing stakeholder communication.
- **When** a user without applicable communication
  access attempts to retrieve the message.
- **Then** access is denied.
- **And** protected message content is not disclosed.

**Scenario 9: Cross-agency stakeholder communication**

- **Given** a user operating within an authorised
  agency context.
- **When** the user attempts to establish an
  unauthorised communication across agency boundaries.
- **Then** the operation is rejected.
- **And** organisational data isolation is preserved.

#### US-COM-003 - Associate Communications with Operational Records

**User Story**

As a property manager,
I want to associate communications with relevant
operational records,
so that discussions remain connected to the business
activities they concern.

**Attributes**

- **Parent Epic:** EP-COM
- **Parent Feature:** FT-COM-002
- **Persona:** PER-MGR
- **Additional Beneficiaries:** PER-AGY, PER-OWN,
  PER-TEN, PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-COM-003
  - FR-IAM-009
  - DR-INT-002
  - DR-ISO-002
- **Dependencies:**
  - US-COM-002
  - EP-PRP
  - EP-TEN
  - EP-MNT

**Acceptance Criteria**

**Scenario 1: Property-related communication**

- **Given** an authorised user and an accessible
  property.
- **When** the user submits a valid communication
  associated with the property.
- **Then** the communication is successfully recorded.
- **And** its property association is retained.

**Scenario 2: Tenancy-related communication**

- **Given** an authorised user and an accessible
  tenancy.
- **When** the user submits a valid communication
  associated with the tenancy.
- **Then** the communication is successfully recorded.
- **And** its tenancy association is retained.

**Scenario 3: Maintenance request communication**

- **Given** an authorised user and an accessible
  maintenance request.
- **When** the user submits a valid communication
  associated with the request.
- **Then** the communication is successfully recorded.
- **And** its maintenance request association is
  retained.

**Scenario 4: Work order communication**

- **Given** an authorised user and an accessible
  maintenance work order.
- **When** the user submits a valid communication
  associated with the work order.
- **Then** the communication is successfully recorded.
- **And** its work order association is retained.

**Scenario 5: Invalid operational record association**

- **Given** an authorised user submitting a contextual
  communication.
- **When** the communication references a nonexistent
  or unsupported operational record.
- **Then** the submission is rejected.
- **And** no invalid communication association is
  established.

**Scenario 6: Unauthorised operational record association**

- **Given** a user without access to a particular
  operational record.
- **When** the user attempts to associate a
  communication with that record.
- **Then** the operation is rejected.

**Scenario 7: Unauthorised contextual recipient**

- **Given** an authorised user and an accessible
  operational record.
- **When** the user attempts to include a recipient
  who is not authorised to participate in the
  contextual communication.
- **Then** the operation is rejected.
- **And** protected operational information is not
  disclosed.

**Scenario 8: Cross-agency contextual association**

- **Given** a communication belonging to one agency
  environment.
- **When** an association with an unauthorised
  operational record belonging to another agency
  is attempted.
- **Then** the operation is rejected.
- **And** no inconsistent cross-agency relationship
  is established.

#### US-COM-004 - View Contextual Communications

**User Story**

As a property manager,
I want to retrieve communications associated with
relevant operational records,
so that previous discussions can be reviewed within
their original business context.

**Attributes**

- **Parent Epic:** EP-COM
- **Parent Feature:** FT-COM-002
- **Persona:** PER-MGR
- **Additional Beneficiaries:** PER-AGY, PER-OWN,
  PER-TEN, PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-COM-003
  - FR-COM-006
  - FR-IAM-009
  - FR-AGY-009
  - NFR-PER-004
- **Dependencies:**
  - US-COM-002
  - US-COM-003

**Acceptance Criteria**

**Scenario 1: Retrieve property communications**

- **Given** a property containing associated
  communications.
- **When** an authorised user retrieves its
  communications.
- **Then** permitted communications associated
  with the property are returned.

**Scenario 2: Retrieve tenancy communications**

- **Given** a tenancy containing associated
  communications.
- **When** an authorised user retrieves its
  communications.
- **Then** permitted communications associated
  with the tenancy are returned.

**Scenario 3: Retrieve maintenance communications**

- **Given** a maintenance request or work order
  containing associated communications.
- **When** an authorised user retrieves its
  communications.
- **Then** permitted contextual communications
  are returned.

**Scenario 4: Contextual communication access boundaries**

- **Given** an operational record containing both
  accessible and restricted communications.
- **When** an authorised stakeholder retrieves
  contextual communications.
- **Then** only communications permitted by the
  stakeholder's access scope are returned.

**Scenario 5: Internal communication confidentiality**

- **Given** a property containing internal agency
  communications and external stakeholder
  communications.
- **When** an external stakeholder retrieves the
  property's communications.
- **Then** restricted internal communications are
  excluded from the results.

**Scenario 6: Chronological communication retrieval**

- **Given** an operational record containing multiple
  associated communications.
- **When** an authorised user retrieves those
  communications.
- **Then** their chronological sequence can be
  determined from retained timestamps.

**Scenario 7: Empty contextual communications**

- **Given** an operational record without accessible
  communications.
- **When** an authorised user retrieves its
  communications.
- **Then** an empty result is returned.

**Scenario 8: Paginated communication retrieval**

- **Given** a contextual communication collection
  exceeding the supported page size.
- **When** an authorised user retrieves the
  collection.
- **Then** the results are returned according to
  applicable pagination requirements.

**Scenario 9: Unauthorised contextual communication retrieval**

- **Given** a user without access to particular
  contextual communications.
- **When** the user attempts to retrieve them.
- **Then** access is denied.
- **And** protected communication information is
  not disclosed.

### 3.3 FT-COM-003 - Notifications and Reminders

#### Feature Description

Enables EstateCore to generate operational
notifications for relevant users following supported
business events.

This feature additionally supports notification
retrieval, read status tracking and Post-MVP
deadline reminders.

Operational notifications represent information about
significant business events, while deadline reminders
represent time-dependent notifications concerning
upcoming obligations.

#### Feature Attributes

- **Parent Epic:** EP-COM
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
  - PER-CON
- **Priority:** Should Have
- **Release:** MVP and Post-MVP
- **Requirement References:**
  - FR-COM-004
  - FR-COM-005
  - FR-IAM-009
  - NFR-REL-003
  - DR-STO-004
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - Relevant operational event sources
  - Relevant operational deadline sources

#### Business Value

Improves stakeholder awareness of significant
operational events and reduces the likelihood of
important activities and obligations being overlooked.

#### Associated User Stories

| Identifier | User Story                        | Priority    | Release  |
|------------|-----------------------------------|-------------|----------|
| US-COM-005 | Receive Operational Notifications | Should Have | MVP      |
| US-COM-006 | View Notifications                | Should Have | MVP      |
| US-COM-007 | Manage Notification Read Status   | Should Have | MVP      |
| US-COM-008 | Receive Deadline Reminders        | Should Have | Post-MVP |

#### US-COM-005 - Receive Operational Notifications

**User Story**

As a property manager,
I want to receive notifications regarding significant
operational events,
so that I can remain informed about activities
requiring my attention.

**Attributes**

- **Parent Epic:** EP-COM
- **Parent Feature:** FT-COM-003
- **Persona:** PER-MGR
- **Additional Beneficiaries:** PER-AGY, PER-OWN,
  PER-TEN, PER-CON
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-COM-004
  - FR-IAM-009
  - FR-AGY-009
  - NFR-REL-003
  - DR-AUD-001
- **Dependencies:**
  - EP-IAM
  - Supported operational event sources

**Acceptance Criteria**

**Scenario 1: Generate an operational notification**

- **Given** a supported operational event and an
  eligible notification recipient.
- **When** the operational event successfully occurs.
- **Then** an applicable notification is generated.
- **And** the notification is associated with the
  intended recipient.

**Scenario 2: Maintenance request notification**

- **Given** a supported maintenance request submission
  event.
- **When** a valid maintenance request is successfully
  submitted.
- **Then** relevant authorised recipients receive
  the applicable notification.

**Scenario 3: Contractor assignment notification**

- **Given** a supported contractor assignment event.
- **When** an eligible contractor is successfully
  assigned to a work order.
- **Then** the assigned contractor receives the
  applicable notification.

**Scenario 4: Notification information**

- **Given** a successfully generated operational
  notification.
- **When** its intended recipient retrieves it.
- **Then** the notification identifies the relevant
  event, applicable timestamp and permitted
  operational context.

**Scenario 5: Notification recipient authorisation**

- **Given** an operational event involving protected
  business information.
- **When** applicable notifications are generated.
- **Then** notifications are restricted to eligible
  authorised recipients.

**Scenario 6: Failed operational event**

- **Given** an attempted operational event that
  does not successfully complete.
- **When** the associated business operation fails.
- **Then** no notification incorrectly representing
  the operation as successful is generated.

**Scenario 7: Duplicate notification prevention**

- **Given** an operational event that has already
  been processed for notification generation.
- **When** the same logical event is processed again.
- **Then** no unintended duplicate notification
  is established for the same recipient.

**Scenario 8: Cross-agency notification isolation**

- **Given** an operational event belonging to a
  particular agency.
- **When** applicable notifications are generated.
- **Then** unrelated agency users do not receive
  notifications containing protected event information.

#### US-COM-006 - View Notifications

**User Story**

As an EstateCore user,
I want to retrieve my operational notifications,
so that I can review significant events relevant
to my responsibilities.

**Attributes**

- **Parent Epic:** EP-COM
- **Parent Feature:** FT-COM-003
- **Persona:** PER-AGY, PER-MGR, PER-OWN,
  PER-TEN, PER-CON
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-COM-004
  - FR-IAM-009
  - NFR-PER-004
- **Dependencies:**
  - US-COM-005

**Acceptance Criteria**

**Scenario 1: Retrieve operational notifications**

- **Given** a user with existing operational
  notifications.
- **When** the user retrieves their notifications.
- **Then** notifications within the user's authorised
  scope are returned.

**Scenario 2: Retrieve notification details**

- **Given** an existing notification belonging to
  an authorised user.
- **When** the user retrieves its details.
- **Then** the permitted notification information
  is available.

**Scenario 3: Notification operational context**

- **Given** a notification associated with an
  operational record.
- **When** an authorised recipient accesses the
  notification.
- **Then** the relevant operational context can
  be identified.
- **And** access to the associated record remains
  subject to applicable resource-level permissions.

**Scenario 4: Revoked operational access**

- **Given** a notification referencing an operational
  record that the recipient is no longer authorised
  to access.
- **When** the recipient attempts to retrieve
  protected operational information through the
  notification.
- **Then** unauthorised information is not disclosed.

**Scenario 5: Empty notification collection**

- **Given** a user without accessible notifications.
- **When** the user retrieves their notifications.
- **Then** an empty result is returned.

**Scenario 6: Paginated notification retrieval**

- **Given** a notification collection exceeding
  the supported page size.
- **When** the user retrieves their notifications.
- **Then** the results are returned according to
  applicable pagination requirements.

**Scenario 7: Unauthorised notification retrieval**

- **Given** a notification belonging to another user.
- **When** an unauthorised user attempts to retrieve
  the notification.
- **Then** access is denied.
- **And** protected notification information is not
  disclosed.

#### US-COM-007 - Manage Notification Read Status

**User Story**

As an EstateCore user,
I want to distinguish read and unread notifications,
so that I can identify operational events that I
have not yet reviewed.

**Attributes**

- **Parent Epic:** EP-COM
- **Parent Feature:** FT-COM-003
- **Persona:** PER-AGY, PER-MGR, PER-OWN,
  PER-TEN, PER-CON
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-COM-004
  - FR-IAM-009
  - DR-VAL-004
- **Dependencies:**
  - US-COM-005
  - US-COM-006

**Acceptance Criteria**

**Scenario 1: Initial notification read status**

- **Given** a newly generated notification.
- **When** its intended recipient retrieves it
  before marking it as read.
- **Then** the notification is identifiable as
  unread.

**Scenario 2: Mark a notification as read**

- **Given** an unread notification belonging to
  an authorised user.
- **When** the user marks the notification as read.
- **Then** its read status is successfully updated.

**Scenario 3: Mark a notification as unread**

- **Given** a read notification belonging to an
  authorised user.
- **When** the user marks the notification as unread.
- **Then** its read status is successfully updated.

**Scenario 4: Retrieve notification read status**

- **Given** a user containing both read and unread
  notifications.
- **When** the user retrieves their notifications.
- **Then** read and unread notifications can be
  distinguished.

**Scenario 5: Read status persistence**

- **Given** a successfully updated notification
  read status.
- **When** the user subsequently retrieves the
  notification.
- **Then** the effective read status is returned.

**Scenario 6: Repeated read status update**

- **Given** a notification already recorded as read.
- **When** the user repeats the operation to mark
  the notification as read.
- **Then** the notification remains read.
- **And** no inconsistent notification state is
  established.

**Scenario 7: Independent recipient read status**

- **Given** an operational event generating
  notifications for multiple recipients.
- **When** one recipient updates their notification
  read status.
- **Then** the notification read statuses of other
  recipients remain unchanged.

**Scenario 8: Unauthorised read status modification**

- **Given** a notification belonging to another user.
- **When** an unauthorised user attempts to modify
  its read status.
- **Then** the operation is rejected.
- **And** the existing notification state remains
  unchanged.

#### US-COM-008 - Receive Deadline Reminders

**User Story**

As a property manager,
I want to receive reminders regarding upcoming
operational deadlines and outstanding obligations,
so that important property management activities
can be completed on time.

**Attributes**

- **Parent Epic:** EP-COM
- **Parent Feature:** FT-COM-003
- **Persona:** PER-MGR
- **Additional Beneficiaries:** PER-AGY, PER-OWN,
  PER-TEN, PER-CON
- **Priority:** Should Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-COM-005
  - FR-IAM-009
  - DR-STO-004
  - NFR-REL-003
- **Dependencies:**
  - US-COM-005
  - US-COM-006
  - Relevant operational deadline sources

**Acceptance Criteria**

**Scenario 1: Generate an upcoming deadline reminder**

- **Given** an outstanding operational obligation
  containing a supported deadline.
- **When** the applicable reminder generation
  conditions are satisfied.
- **Then** a reminder is generated.
- **And** it is associated with the relevant
  obligation.

**Scenario 2: Deliver a deadline reminder**

- **Given** an eligible operational deadline and
  an authorised reminder recipient.
- **When** the applicable reminder becomes due.
- **Then** the reminder is delivered to the
  intended recipient.

**Scenario 3: Reminder information**

- **Given** a successfully generated deadline
  reminder.
- **When** an authorised recipient retrieves it.
- **Then** the reminder identifies the relevant
  obligation, applicable deadline and permitted
  operational context.

**Scenario 4: Updated operational deadline**

- **Given** an outstanding obligation containing
  an existing deadline.
- **When** an authorised operation changes the
  deadline.
- **Then** pending reminders reflect the updated
  deadline.
- **And** obsolete pending reminders are not
  incorrectly delivered.

**Scenario 5: Completed operational obligation**

- **Given** an outstanding obligation containing
  pending reminders.
- **When** the obligation is successfully completed.
- **Then** further reminders for that completed
  obligation are prevented.

**Scenario 6: Cancelled operational obligation**

- **Given** an operational obligation containing
  pending reminders.
- **When** the obligation is successfully cancelled.
- **Then** further reminders for that cancelled
  obligation are prevented.

**Scenario 7: Duplicate reminder prevention**

- **Given** a reminder occurrence that has already
  been successfully processed.
- **When** the same logical reminder occurrence is
  processed again.
- **Then** no unintended duplicate reminder is
  generated.

**Scenario 8: Invalid deadline information**

- **Given** an operational obligation containing
  invalid or unsupported deadline information.
- **When** reminder generation is evaluated.
- **Then** no invalid reminder is generated.
- **And** the failure is handled according to
  applicable reliability requirements.

**Scenario 9: Revoked reminder recipient access**

- **Given** a pending reminder associated with a
  recipient who is no longer authorised to access
  its operational context.
- **When** reminder delivery is evaluated.
- **Then** protected reminder information is not
  disclosed to the unauthorised recipient.

**Scenario 10: Cross-agency reminder isolation**

- **Given** an operational deadline belonging to
  a particular agency.
- **When** applicable reminders are generated.
- **Then** reminders are restricted to relevant
  authorised recipients.
- **And** unrelated agency information is not
  disclosed.

### 3.4 FT-COM-004 - Communication History

#### Feature Description

Enables authorised users to retrieve historical
communications associated with their permitted
organisational and operational contexts.

Historical communication records retain relevant
sender information, timestamps and operational
associations.

#### Feature Attributes

- **Parent Epic:** EP-COM
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
  - PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-COM-006
  - FR-IAM-009
  - FR-AGY-009
  - DR-RET-002
  - DR-AUD-001
- **Dependencies:**
  - FT-COM-002

#### Business Value

Preserves operational discussions and supports
accountability by enabling authorised stakeholders
to review historical communications within their
relevant business contexts.

#### Associated User Stories

| Identifier | User Story                 | Priority  | Release |
|------------|----------------------------|-----------|---------|
| US-COM-009 | View Communication History | Must Have | MVP     |

#### US-COM-009 - View Communication History

**User Story**

As a property manager,
I want to retrieve historical communications
associated with relevant operational activities,
so that previous discussions and decisions can
be reviewed when managing properties and stakeholder
relationships.

**Attributes**

- **Parent Epic:** EP-COM
- **Parent Feature:** FT-COM-004
- **Persona:** PER-MGR
- **Additional Beneficiaries:** PER-AGY, PER-OWN,
  PER-TEN, PER-CON
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-COM-006
  - FR-COM-003
  - FR-IAM-009
  - FR-AGY-009
  - DR-RET-002
  - DR-AUD-001
  - NFR-PER-004
- **Dependencies:**
  - US-COM-002
  - US-COM-003
  - US-COM-004

**Acceptance Criteria**

**Scenario 1: Retrieve historical stakeholder communications**

- **Given** existing historical stakeholder
  communications.
- **When** an authorised user retrieves their
  communication history.
- **Then** permitted historical communications
  are returned.

**Scenario 2: Retrieve historical internal communications**

- **Given** existing historical internal agency
  communications.
- **When** an authorised agency staff member
  retrieves applicable communication history.
- **Then** permitted internal communications
  remain accessible.

This scenario applies where internal agency
communication functionality has been implemented.

**Scenario 3: Historical communication identification**

- **Given** a retained historical communication.
- **When** an authorised user retrieves its
  information.
- **Then** the original sender information,
  intended recipients and applicable timestamps
  remain available.

**Scenario 4: Historical operational associations**

- **Given** a historical communication associated
  with an operational record.
- **When** an authorised user retrieves its history.
- **Then** the relevant operational association
  remains identifiable.

**Scenario 5: Communication history following tenancy termination**

- **Given** historical communications associated
  with a concluded tenancy.
- **When** an authorised user retrieves its
  communication history.
- **Then** retained historical communications
  remain accessible according to applicable
  retention and access rules.

**Scenario 6: Communication history following maintenance completion**

- **Given** historical communications associated
  with completed maintenance work.
- **When** an authorised user retrieves the
  communication history.
- **Then** retained communications remain associated
  with their relevant maintenance records.

**Scenario 7: Communication history following property archival**

- **Given** an archived property containing retained
  communications.
- **When** an authorised user retrieves its
  communication history.
- **Then** applicable historical communications
  remain accessible according to archival rules.

**Scenario 8: Historical communication access boundaries**

- **Given** historical communications containing
  information with different access restrictions.
- **When** an authorised user retrieves their
  communication history.
- **Then** only communications within the user's
  permitted scope are returned.

**Scenario 9: Revoked communication access**

- **Given** a user whose applicable access
  permissions have been revoked.
- **When** the user attempts to retrieve historical
  communications using those former permissions.
- **Then** access is denied unless another valid
  access rule applies.

**Scenario 10: Empty communication history**

- **Given** a user or operational record without
  accessible historical communications.
- **When** communication history is retrieved.
- **Then** an empty result is returned.

**Scenario 11: Paginated communication history**

- **Given** a communication history collection
  exceeding the supported page size.
- **When** an authorised user retrieves the
  collection.
- **Then** the results are returned according to
  applicable pagination requirements.

**Scenario 12: Unauthorised communication history retrieval**

- **Given** a user without access to particular
  historical communications.
- **When** the user attempts to retrieve those
  communications.
- **Then** access is denied.
- **And** protected historical information is not
  disclosed.

## 4. Requirement Traceability

The following table establishes traceability between
communication and notification functional requirements,
features and user stories.

| Requirement | Feature    | User Stories                       | Priority    | Release  |
|-------------|------------|------------------------------------|-------------|----------|
| FR-COM-001  | FT-COM-001 | US-COM-001                         | Should Have | MVP      |
| FR-COM-002  | FT-COM-002 | US-COM-002                         | Must Have   | MVP      |
| FR-COM-003  | FT-COM-002 | US-COM-003, US-COM-004             | Must Have   | MVP      |
| FR-COM-004  | FT-COM-003 | US-COM-005, US-COM-006, US-COM-007 | Should Have | MVP      |
| FR-COM-005  | FT-COM-003 | US-COM-008                         | Should Have | Post-MVP |
| FR-COM-006  | FT-COM-004 | US-COM-009                         | Must Have   | MVP      |

Additional non-functional, data and technical
requirements shall be addressed through applicable
acceptance criteria, implementation tasks,
architectural decisions and verification activities.

## 5. Implementation Dependencies

Communication and notification functionality depends
on foundational identity, agency and resource-level
access management capabilities.

Contextual communications additionally depend on
the availability of supported operational records.

Notification and reminder generation depends on
relevant business events and operational obligations.

### 5.1 Proposed Implementation Sequence

| Sequence | Capability                                                | Backlog Reference      | Release  |
|----------|-----------------------------------------------------------|------------------------|----------|
| 1        | Foundational identity and access management               | EP-IAM                 | MVP      |
| 2        | Agency management and organisational isolation            | EP-AGY                 | MVP      |
| 3        | Relevant operational records and stakeholder associations | EP-PRP, EP-TEN, EP-MNT | MVP      |
| 4        | Stakeholder communication                                 | US-COM-002             | MVP      |
| 5        | Contextual communication associations                     | US-COM-003             | MVP      |
| 6        | Contextual communication retrieval                        | US-COM-004             | MVP      |
| 7        | Communication history                                     | US-COM-009             | MVP      |
| 8        | Internal agency communication                             | US-COM-001             | MVP      |
| 9        | Operational notification generation                       | US-COM-005             | MVP      |
| 10       | Notification retrieval                                    | US-COM-006             | MVP      |
| 11       | Notification read status management                       | US-COM-007             | MVP      |
| 12       | Deadline reminder generation and delivery                 | US-COM-008             | Post-MVP |

This sequence represents an initial implementation
proposal and may be refined during system design
and development planning.

Mandatory stakeholder communication functionality
shall not depend on the implementation of optional
internal agency communication, operational
notifications or deadline reminders.

Contextual communication support may be introduced
incrementally as relevant business domains become
available.

### 5.2 Cross-Epic Dependencies

| Epic   | Relationship                                                                                        |
|--------|-----------------------------------------------------------------------------------------------------|
| EP-AGY | Provides agency environments, staff memberships and organisational isolation.                       |
| EP-IAM | Provides authentication, stakeholder associations and resource-level permissions.                   |
| EP-PRP | Provides property records and property stakeholder associations.                                    |
| EP-TEN | Provides tenancy records, tenant associations and relevant tenancy events.                          |
| EP-FIN | May provide supported rental events and financial obligations for notifications and reminders.      |
| EP-MNT | Provides maintenance requests, work orders, contractor assignments and relevant maintenance events. |
| EP-INS | May provide Post-MVP inspection events and deadlines.                                               |
| EP-CMP | May provide Post-MVP compliance obligations and deadlines.                                          |

Business domains shall not depend on optional
notification functionality to complete their
mandatory operational workflows.

### 5.3 Cross-Cutting Constraints

The following constraints shall be addressed throughout
communication and notification functionality:

- Organisational data isolation.
- Resource-level authorisation.
- Stakeholder communication eligibility.
- Internal communication confidentiality.
- Valid communication recipient associations.
- Valid contextual resource associations.
- Communication sender identification.
- Communication timestamp preservation.
- Historical communication preservation.
- Notification recipient authorisation.
- Independent notification read status.
- Duplicate notification prevention.
- Operational event consistency.
- Deadline reminder consistency.
- Protection of confidential stakeholder information.
- Auditability of significant communication operations.

Detailed communication permissions, supported
notification events, reminder conditions and
historical access rules shall be established within
the Business Rules specification.

### 5.4 Communication Domain Considerations

Communication and notification management shall
distinguish between:

- Internal agency communications.
- External stakeholder communications.
- Communication participants.
- Communication messages.
- Contextual communication associations.
- Operational events.
- Operational notifications.
- Notification recipients.
- Notification read statuses.
- Operational deadlines.
- Deadline reminders.
- Historical communication records.

These concepts represent distinct operational
responsibilities and shall not be treated as
interchangeable records.

A communication message represents information
intentionally exchanged between authorised users.

An operational notification represents information
generated in response to a supported business event.

A deadline reminder represents a time-dependent
notification associated with an upcoming obligation.

An operational event may result in notifications
for multiple authorised recipients.

Each recipient's notification read status shall
remain independent of other recipients.

The detailed domain representation of these
concepts shall be established during domain
modelling and database design.

### 5.5 Communication Access Considerations

Access to an operational record shall not
automatically grant unrestricted access to all
communications associated with that record.

Communication access shall consider applicable:

- Agency memberships.
- Organisational roles.
- Resource-level permissions.
- Stakeholder associations.
- Communication participation.
- Internal communication restrictions.
- Contractor assignments.
- Historical access rules.

For example, a property owner may be authorised
to retrieve particular property information
without being authorised to retrieve internal
agency discussions concerning that property.

Similarly, a contractor may be authorised to
participate in communications associated with an
assigned work order without receiving access to
unrelated tenancy or financial communications.

Detailed communication eligibility and visibility
rules shall be established during business rule
definition and security design.

### 5.6 Notification Generation Considerations

Operational notifications shall represent
successfully established business events rather
than unsuccessful or incomplete operations.

Potential notification event sources include:

- Maintenance request submission.
- Maintenance assessment decisions.
- Contractor assignments.
- Maintenance progress changes.
- Maintenance completion.
- Tenancy lifecycle changes.
- Relevant rental account events.
- Contextual stakeholder communications.

The final supported event catalogue, notification
recipient rules and delivery mechanisms shall be
established during business rule definition and
system design.

Notification generation shall account for:

- Successful business operation completion.
- Recipient eligibility.
- Organisational isolation.
- Duplicate event processing.
- Notification delivery failures.
- Changes to recipient access permissions.
- Confidential operational information.

The detailed notification processing architecture
shall be established during system design.

### 5.7 Deadline Reminder Considerations

Deadline reminders shall be associated with
supported operational obligations and their
applicable deadlines.

Potential Post-MVP reminder sources include:

- Upcoming tenancy expiration.
- Outstanding rental obligations.
- Scheduled maintenance activities.
- Upcoming property inspections.
- Outstanding inspection actions.
- Compliance obligations.
- Compliance documentation expiration.

The final supported reminder catalogue shall be
established during business rule definition and
subsequent Post-MVP planning.

Reminder generation shall account for:

- Applicable deadline information.
- Reminder timing conditions.
- Eligible notification recipients.
- Deadline modifications.
- Obligation completion.
- Obligation cancellation.
- Duplicate reminder processing.
- Changes to recipient access permissions.

Detailed scheduling mechanisms and reminder
processing architecture shall be established
during system design.

## 6. Release Summary

### 6.1 MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Epics        |         1 |           0 |     1 |
| Features     |         2 |           2 |     4 |
| User Stories |         4 |           4 |     8 |

The MVP establishes mandatory stakeholder
communication, contextual communication associations,
contextual communication retrieval and historical
communication retrieval.

Internal agency communication and operational
notifications are included as Should Have
functionality.

### 6.2 Post-MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| User Stories |         0 |           1 |     1 |

Post-MVP functionality extends the notification
capabilities through deadline reminder generation
and delivery.

FT-COM-003 spans both MVP and Post-MVP releases.

### 6.3 Future Considerations

Potential future communication and notification
enhancements may include:

- Real-time messaging.
- Communication attachments.
- Communication search.
- Notification preference management.
- Configurable reminder schedules.
- Email notification delivery.
- SMS notification delivery.
- Push notification delivery.
- Notification digests.
- Communication templates.
- Automated communication workflows.
- Advanced communication analytics.

These enhancements represent potential future
capabilities and are not approved backlog
commitments.

Additional requirements and user stories shall
be established through subsequent scope refinement
before these capabilities are implemented.

### 6.4 MVP Epic Completion Criteria

The MVP portion of this epic shall be considered
complete when:

- All MVP Must Have user stories have been
  implemented.
- All applicable acceptance criteria have been
  satisfied.
- All mandatory MVP communication requirements
  have been verified.
- Authorised stakeholders can exchange messages.
- Communications identify their senders and
  intended recipients.
- Communications can be associated with supported
  operational records.
- Contextual communications can be retrieved
  from their associated records.
- Invalid communication associations are prevented.
- Unauthorised stakeholder communications are
  prevented.
- Communication access respects applicable
  resource-level permissions.
- Historical communications remain accessible
  to authorised users.
- Historical communication records retain
  applicable sender information and timestamps.
- Historical operational associations are preserved.
- Restricted internal communications are not
  disclosed where internal communication
  functionality is implemented.
- Operational notifications are restricted to
  eligible recipients where notification
  functionality is implemented.
- Applicable security and data integrity
  requirements have been satisfied.
- Organisational data isolation is preserved.
- Relevant documentation and verification
  artefacts have been updated.
- No unresolved defects prevent release acceptance.
- Any deferred Should Have functionality has
  been documented.

### 6.5 Post-MVP Completion Criteria

The deadline reminder extension shall be considered
complete when:

- US-COM-008 has been implemented and verified.
- Applicable deadline reminder acceptance criteria
  have been satisfied.
- Supported operational deadlines generate
  appropriate reminders.
- Reminders are delivered to authorised recipients.
- Pending reminders reflect applicable deadline
  changes.
- Completed and cancelled obligations do not
  generate further reminders.
- Duplicate reminder processing is prevented.
- Applicable security, reliability and data
  integrity requirements have been satisfied.
- Relevant documentation and verification
  artefacts have been updated.
- No unresolved defects prevent acceptance of
  the implemented extension.
