# Platform Administration Business Rules

[Business Rules Specification](README.md) | [Cross-Domain Business Rules](cross-domain.md) | [Functional Requirements](../requirements/functional/platform-administration.md) | [Epics, Features and User Stories](../user-stories/platform-administration.md)

## 1. Introduction

### 1.1 Purpose

This document defines the business rules governing
platform-level administration within EstateCore.

These rules establish the conditions under which
platform administrators may administer agency
accounts, administer user accounts, manage platform
permissions, monitor administrative activities,
modify platform configuration and manage
administrative issues.

The rules ensure that platform administration
remains authorised, accountable, operationally
consistent and independent of agency-level
operational responsibilities.

### 1.2 Scope

This specification covers:

- Platform administrator eligibility.
- Platform administrative access boundaries.
- Initial administrator provisioning.
- Administrative permission assignment.
- Administrative permission revocation.
- Administrative privilege escalation prevention.
- Administrative lockout prevention.
- Agency account retrieval.
- Agency account suspension.
- Agency account reactivation.
- User account retrieval.
- User account suspension.
- User account reactivation.
- Administrative activity recording.
- Security event recording.
- Administrative activity retrieval.
- Audit record integrity.
- Platform configuration management.
- Administrative issue management.
- Administrative operation consistency.
- Historical administrative record preservation.

Subscription billing, commercial account management,
unrestricted user impersonation, customer relationship
management and advanced incident response automation
are outside the currently defined scope.

### 1.3 Applicability

These rules primarily apply to:

- Platform administrators.
- Authorised platform administrative personnel.
- Authorised automated platform operations.
- Controlled administrator provisioning operations.

Other EstateCore users may be affected by platform
administrative operations without independently
possessing platform administrative permissions.

All platform administrative operations remain subject
to applicable cross-domain business rules.

### 1.4 Related Specifications

- [Cross-Domain Business Rules](cross-domain.md)
- [User and Access Management](user-access-management.md)
- [Agency and Organisation Management](agency-management.md)
- [Property and Portfolio Management](property-management.md)
- [Tenancy Management](tenancy-management.md)
- [Financial Management](financial-management.md)
- [Maintenance and Contractor Management](maintenance-management.md)
- [Communication and Notifications](communication-notifications.md)
- [Platform Administration Functional Requirements](../requirements/functional/platform-administration.md)
- [Platform Administration Epic and User Stories](../user-stories/platform-administration.md)

## 2. Business Rule Catalogue

| Identifier | Business Rule                                    | Category      | Enforcement | Release  |
|------------|--------------------------------------------------|---------------|-------------|----------|
| BR-ADM-001 | Platform Administrator Eligibility               | Authorisation | Mandatory   | MVP      |
| BR-ADM-002 | Platform and Agency Permission Independence      | Authorisation | Mandatory   | MVP      |
| BR-ADM-003 | Administrative Least Privilege                   | Authorisation | Mandatory   | MVP      |
| BR-ADM-004 | Administrative Operational Access Boundaries     | Authorisation | Mandatory   | MVP      |
| BR-ADM-005 | Initial Platform Administrator Provisioning      | Operational   | Mandatory   | MVP      |
| BR-ADM-006 | Platform Permission Assignment Eligibility       | Authorisation | Mandatory   | MVP      |
| BR-ADM-007 | Administrative Permission Delegation Boundaries  | Authorisation | Mandatory   | MVP      |
| BR-ADM-008 | Platform Permission Assignment Uniqueness        | Constraint    | Mandatory   | MVP      |
| BR-ADM-009 | Administrative Privilege Escalation Prevention   | Constraint    | Mandatory   | MVP      |
| BR-ADM-010 | Platform Permission Revocation                   | Authorisation | Mandatory   | MVP      |
| BR-ADM-011 | Platform Administrative Lockout Prevention       | Constraint    | Mandatory   | MVP      |
| BR-ADM-012 | Administrative Recovery Eligibility              | Operational   | Conditional | MVP      |
| BR-ADM-013 | Agency Administrative Information Access         | Authorisation | Mandatory   | MVP      |
| BR-ADM-014 | Agency Account Suspension Eligibility            | Lifecycle     | Mandatory   | MVP      |
| BR-ADM-015 | Agency Suspension Reason Accountability          | Historical    | Mandatory   | MVP      |
| BR-ADM-016 | Agency Suspension Access Restrictions            | Authorisation | Mandatory   | MVP      |
| BR-ADM-017 | Agency Suspension Scope Isolation                | Constraint    | Mandatory   | MVP      |
| BR-ADM-018 | Agency Suspension Record Preservation            | Historical    | Mandatory   | MVP      |
| BR-ADM-019 | Agency Suspension Operational Independence       | Constraint    | Mandatory   | MVP      |
| BR-ADM-020 | Agency Account Reactivation Eligibility          | Lifecycle     | Mandatory   | MVP      |
| BR-ADM-021 | Agency Reactivation Access Restoration           | Authorisation | Mandatory   | MVP      |
| BR-ADM-022 | User Administrative Information Access           | Authorisation | Mandatory   | MVP      |
| BR-ADM-023 | User Account Suspension Eligibility              | Lifecycle     | Mandatory   | MVP      |
| BR-ADM-024 | User Suspension Reason Accountability            | Historical    | Mandatory   | MVP      |
| BR-ADM-025 | User Suspension Access Restrictions              | Authorisation | Mandatory   | MVP      |
| BR-ADM-026 | User Suspension Session Revocation               | Operational   | Mandatory   | MVP      |
| BR-ADM-027 | User Suspension Relationship Preservation        | Historical    | Mandatory   | MVP      |
| BR-ADM-028 | User Suspension Scope Independence               | Constraint    | Mandatory   | MVP      |
| BR-ADM-029 | User Account Reactivation Eligibility            | Lifecycle     | Mandatory   | MVP      |
| BR-ADM-030 | User Reactivation Access Restoration             | Authorisation | Mandatory   | MVP      |
| BR-ADM-031 | Administrative Activity Recording                | Historical    | Mandatory   | MVP      |
| BR-ADM-032 | Security Activity Recording                      | Historical    | Mandatory   | MVP      |
| BR-ADM-033 | Administrative Activity Attribution              | Historical    | Mandatory   | MVP      |
| BR-ADM-034 | Administrative Activity Outcome Consistency      | Constraint    | Mandatory   | MVP      |
| BR-ADM-035 | Administrative Activity Information Minimisation | Constraint    | Mandatory   | MVP      |
| BR-ADM-036 | Administrative Audit Record Integrity            | Historical    | Mandatory   | MVP      |
| BR-ADM-037 | Administrative Activity Retrieval Eligibility    | Authorisation | Mandatory   | MVP      |
| BR-ADM-038 | Administrative Activity Retrieval Consistency    | Constraint    | Mandatory   | MVP      |
| BR-ADM-039 | Administrative Activity Retention and Disposal   | Historical    | Mandatory   | MVP      |
| BR-ADM-040 | Platform Configuration Classification            | Structural    | Conditional | Post-MVP |
| BR-ADM-041 | Platform Configuration Access Eligibility        | Authorisation | Conditional | Post-MVP |
| BR-ADM-042 | Platform Configuration Value Validity            | Constraint    | Conditional | Post-MVP |
| BR-ADM-043 | Platform Configuration Scope Consistency         | Constraint    | Conditional | Post-MVP |
| BR-ADM-044 | Mandatory Security Configuration Protection      | Constraint    | Conditional | Post-MVP |
| BR-ADM-045 | Platform Configuration Change Accountability     | Historical    | Conditional | Post-MVP |
| BR-ADM-046 | Platform Configuration Change Consistency        | Operational   | Conditional | Post-MVP |
| BR-ADM-047 | Administrative Issue Creation Eligibility        | Authorisation | Conditional | Post-MVP |
| BR-ADM-048 | Administrative Issue Information Validity        | Constraint    | Conditional | Post-MVP |
| BR-ADM-049 | Administrative Issue Resource Association        | Structural    | Conditional | Post-MVP |
| BR-ADM-050 | Administrative Issue Classification              | Structural    | Conditional | Post-MVP |
| BR-ADM-051 | Administrative Issue Priority                    | Constraint    | Conditional | Post-MVP |
| BR-ADM-052 | Administrative Issue Assignment Eligibility      | Authorisation | Conditional | Post-MVP |
| BR-ADM-053 | Administrative Issue Assignment Consistency      | Constraint    | Conditional | Post-MVP |
| BR-ADM-054 | Administrative Issue Lifecycle                   | Lifecycle     | Conditional | Post-MVP |
| BR-ADM-055 | Administrative Issue Resolution Eligibility      | Lifecycle     | Conditional | Post-MVP |
| BR-ADM-056 | Administrative Issue Closure and Reopening       | Lifecycle     | Conditional | Post-MVP |
| BR-ADM-057 | Administrative Issue Operational Independence    | Constraint    | Conditional | Post-MVP |
| BR-ADM-058 | Administrative Issue Historical Preservation     | Historical    | Conditional | Post-MVP |
| BR-ADM-059 | Administrative Issue Access and Retention        | Authorisation | Conditional | Post-MVP |
| BR-ADM-060 | Administrative Operation Atomicity               | Operational   | Mandatory   | MVP      |
| BR-ADM-061 | Concurrent Administrative Operation Consistency  | Constraint    | Mandatory   | MVP      |
| BR-ADM-062 | Duplicate Administrative Operation Prevention    | Constraint    | Mandatory   | MVP      |
| BR-ADM-063 | Administrative Access Revocation Consistency     | Authorisation | Mandatory   | MVP      |
| BR-ADM-064 | Administrative Business Rule Enforcement         | Constraint    | Mandatory   | MVP      |

## 3. Platform Administrative Access

### BR-ADM-001 - Platform Administrator Eligibility

**Rule Statement**

Platform administrative operations may only be
performed by an eligible authenticated user
possessing the applicable platform-level
administrative permissions.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Platform Role,
  Platform Permission
- **Requirement References:** FR-ADM-003,
  FR-IAM-007, NFR-SEC-003
- **User Story References:** US-ADM-007,
  US-ADM-008, US-ADM-009, US-ADM-010
- **Related Business Rules:** BR-GLB-009,
  BR-IAM-027, BR-IAM-028

**Rationale**

Platform administrative operations may affect
multiple organisational environments and must
therefore remain independently authorised.

**Conditions**

- The administrator must possess an eligible account.
- Authentication must remain valid.
- The required platform permission must be effective.
- The requested operation must fall within the
  administrator's permitted administrative scope.
- Agency-level permissions alone must not establish
  platform administrative eligibility.

**Exceptions**

Controlled initial administrator provisioning
and approved administrative recovery operations
may use separately authorised procedures.

**Violation Handling**

Reject unauthorised administrative operations
without modifying protected business records.

**Verification Criteria**

- Eligible administrators can perform permitted
  administrative operations.
- Ordinary users cannot perform platform
  administrative operations.
- Agency administrators cannot perform platform
  administrative operations solely through their
  agency roles.
- Suspended administrators cannot perform protected
  administrative operations.

### BR-ADM-002 - Platform and Agency Permission Independence

**Rule Statement**

Platform-level administrative permissions and
agency-level operational permissions must remain
independently established and evaluated.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Platform Role,
  Agency Membership, Agency Role
- **Requirement References:** FR-ADM-003,
  FR-AGY-009, FR-IAM-007
- **User Story References:** US-ADM-010
- **Related Business Rules:** BR-GLB-011,
  BR-IAM-026, BR-IAM-031

**Conditions**

- Platform permissions must not automatically
  establish agency membership.
- Agency permissions must not automatically
  establish platform administrative permissions.
- A user may possess both platform and agency
  permissions through independently authorised
  relationships.
- Revoking one permission scope must not
  independently revoke unrelated permission scopes.

**Exceptions**

None.

**Violation Handling**

Prevent unsupported permission inheritance
between platform and agency scopes.

**Verification Criteria**

- Platform administrators do not automatically
  become agency administrators.
- Agency administrators do not automatically
  become platform administrators.
- Independent permission relationships remain
  independently revocable.

### BR-ADM-003 - Administrative Least Privilege

**Rule Statement**

Platform administrators must only possess and
exercise the permissions necessary for their
authorised administrative responsibilities.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Platform Role,
  Platform Permission, User
- **Requirement References:** FR-ADM-003,
  NFR-SEC-003
- **User Story References:** US-ADM-007,
  US-ADM-008, US-ADM-009
- **Related Business Rules:** BR-IAM-028,
  BR-IAM-029

**Conditions**

Administrative permissions must distinguish
applicable capabilities, including:

- Agency account retrieval.
- Agency account suspension.
- Agency account reactivation.
- User account retrieval.
- User account suspension.
- User account reactivation.
- Platform permission management.
- Administrative activity retrieval.
- Platform configuration management.
- Administrative issue management.

The ability to retrieve information must not
independently establish permission to modify it.

**Exceptions**

An explicitly authorised initial administrator
may possess a broader administrative permission
set necessary for platform provisioning.

**Violation Handling**

Reject operations exceeding the administrator's
effective permission scope.

**Verification Criteria**

- Retrieval-only administrators cannot modify
  protected records.
- Administrative permissions remain distinguishable.
- Unsupported administrative capabilities are
  denied by default.

### BR-ADM-004 - Administrative Operational Access Boundaries

**Rule Statement**

Platform administrative permissions must not
automatically grant unrestricted access to
confidential agency operational information.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency,
  Operational Resource
- **Requirement References:** FR-ADM-003,
  FR-AGY-009, FR-IAM-009, NFR-SEC-004
- **User Story References:** US-ADM-001,
  US-ADM-004, US-ADM-010
- **Related Business Rules:** BR-GLB-010,
  BR-GLB-011, BR-GLB-035

**Conditions**

Platform administrative access does not
independently establish access to:

- Confidential tenancy documentation.
- Property owner financial information.
- Tenant payment histories.
- Internal agency communications.
- Confidential maintenance documentation.
- Inspection evidence.
- Compliance documentation.

Administrative account information must remain
distinguishable from agency operational information.

**Exceptions**

Separately authorised and narrowly scoped
investigation or legal disclosure procedures
may permit specific operational information
access.

Such procedures require explicit approval,
purpose limitation and accountability.

**Violation Handling**

Deny unsupported operational information access.

**Verification Criteria**

- Platform account retrieval does not expose
  unrestricted agency operational records.
- Confidential agency information remains protected.
- Administrative information access follows
  applicable field-level restrictions.

### BR-ADM-005 - Initial Platform Administrator Provisioning

**Rule Statement**

The initial platform administrator must be
established through a controlled and explicitly
authorised provisioning operation.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Platform Role,
  Platform Permission
- **Requirement References:** FR-ADM-003,
  NFR-SEC-003, NFR-SEC-009
- **User Story References:** US-ADM-008,
  US-ADM-010
- **Related Business Rules:** BR-IAM-005,
  BR-ADM-011

**Conditions**

- Public registration must not independently
  establish platform administrative permissions.
- Initial provisioning must not depend on an
  already authenticated platform administrator.
- Provisioning must establish an identifiable
  administrative account.
- Administrative credentials must not be
  hardcoded or publicly disclosed.
- Provisioning must remain attributable to an
  authorised operational procedure.
- Repeated provisioning must not establish
  unintended privileged accounts.

**Exceptions**

Approved administrative recovery procedures may
establish or restore an eligible administrator
after initial provisioning.

**Violation Handling**

Reject unauthorised provisioning attempts.

**Verification Criteria**

- Initial administrator provisioning can be
  completed through an authorised procedure.
- Public registration cannot establish platform
  administrative privileges.
- Repeated provisioning does not create unintended
  privileged accounts.
- Provisioning credentials remain protected.

## 4. Platform Permission Management

### BR-ADM-006 - Platform Permission Assignment Eligibility

**Rule Statement**

Platform permissions may only be assigned to
eligible user accounts through an authorised
administrative operation.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Platform Role,
  Platform Permission Assignment
- **Requirement References:** FR-ADM-003,
  NFR-SEC-003
- **User Story References:** US-ADM-008
- **Related Business Rules:** BR-ADM-001,
  BR-ADM-007

**Conditions**

- The target user must exist.
- The target account must satisfy applicable
  administrative eligibility conditions.
- The requested permission or role must exist.
- The assigning administrator must possess
  applicable delegation authority.
- The assignment must not violate privilege
  escalation or lockout prevention rules.

Under the proposed policy, new administrative
permissions must not be assigned to suspended
or unverified user accounts.

**Exceptions**

Controlled provisioning and recovery operations
may follow separately defined eligibility rules.

**Violation Handling**

Reject invalid or unauthorised permission
assignments.

**Verification Criteria**

- Valid permission assignments succeed.
- Non-existent users cannot receive permissions.
- Ineligible accounts cannot receive new
  administrative permissions.
- Unauthorised assignments are rejected.

### BR-ADM-007 - Administrative Permission Delegation Boundaries

**Rule Statement**

An administrator may only delegate platform
permissions that fall within their explicitly
authorised delegation scope.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Platform Role,
  Platform Permission, User
- **Requirement References:** FR-ADM-003,
  NFR-SEC-003
- **User Story References:** US-ADM-008
- **Related Business Rules:** BR-IAM-029,
  BR-ADM-009

**Conditions**

- Permission possession does not independently
  establish permission delegation authority.
- Delegation authority must identify the
  permitted assignment scope.
- An administrator must not grant permissions
  outside that scope.
- Agency-level delegation authority must not
  establish platform-level delegation authority.

**Exceptions**

Initial administrator provisioning remains
governed by BR-ADM-005.

**Violation Handling**

Reject assignments exceeding the administrator's
delegation authority.

**Verification Criteria**

- Authorised delegation succeeds.
- Permission possession alone does not permit
  delegation.
- Restricted administrators cannot grant
  unrestricted administrative access.

### BR-ADM-008 - Platform Permission Assignment Uniqueness

**Rule Statement**

Equivalent effective platform permission
assignments must not be duplicated for the
same user.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User,
  Platform Permission Assignment
- **Requirement References:** FR-ADM-003,
  DR-INT-003, NFR-REL-003
- **User Story References:** US-ADM-008
- **Related Business Rules:** BR-GLB-007,
  BR-GLB-023

**Conditions**

- Equivalent active assignments must remain unique.
- Repeated assignment requests must not establish
  duplicate effective assignments.
- Historical revoked assignments may remain
  retained.
- Independent permission grants through different
  authorised roles must remain distinguishable.

**Exceptions**

Historical assignments representing distinct
effective periods may coexist.

**Violation Handling**

Return the existing effective assignment or
reject an invalid duplicate assignment.

**Verification Criteria**

- Duplicate active assignments are prevented.
- Repeated assignment requests remain consistent.
- Historical assignment records remain identifiable.
- Concurrent assignment operations preserve
  uniqueness.

### BR-ADM-009 - Administrative Privilege Escalation Prevention

**Rule Statement**

No user may acquire additional platform
administrative privileges through an operation
that exceeds their effective authorisation.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Platform Role,
  Platform Permission
- **Requirement References:** FR-ADM-003,
  NFR-SEC-003
- **User Story References:** US-ADM-008,
  US-ADM-010
- **Related Business Rules:** BR-IAM-029,
  BR-ADM-007

**Conditions**

Privilege escalation prevention applies to:

- User registration.
- Personal profile modification.
- Account recovery.
- Platform permission assignment.
- Agency role assignment.
- Administrative configuration modification.
- Administrative issue assignment.
- Direct administrative resource modification.

The proposed MVP policy prohibits ordinary
self-assignment of additional platform privileges.

**Exceptions**

Controlled initial provisioning and approved
administrative recovery procedures may establish
privileges through separately authorised
operations.

**Violation Handling**

Reject privilege escalation attempts and record
applicable security-related activity.

**Verification Criteria**

- Users cannot assign themselves unauthorised
  administrative privileges.
- Profile modification cannot alter administrative
  permissions.
- Agency roles cannot establish platform privileges.
- Administrative issue assignment does not grant
  additional platform permissions.

### BR-ADM-010 - Platform Permission Revocation

**Rule Statement**

Platform permissions may only be revoked through
an authorised administrative operation that
preserves applicable administrative continuity
requirements.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User,
  Platform Permission Assignment
- **Requirement References:** FR-ADM-003,
  NFR-SEC-003, NFR-SEC-007
- **User Story References:** US-ADM-009
- **Related Business Rules:** BR-ADM-011,
  BR-ADM-063

**Conditions**

- The target assignment must exist.
- The administrator must possess applicable
  revocation authority.
- The assignment must be eligible for revocation.
- Revocation must preserve administrative
  continuity.
- Historical assignment information must remain
  traceable.
- Effective permission evaluation must reflect
  the revocation.

**Exceptions**

An already revoked assignment may receive
idempotent duplicate-operation treatment.

**Violation Handling**

Reject unauthorised or inconsistent permission
revocation.

**Verification Criteria**

- Valid revocation removes the applicable grant.
- Historical assignment information remains
  identifiable.
- Existing sessions cannot continue exercising
  revoked permissions.
- Unrelated valid permissions remain unaffected.

### BR-ADM-011 - Platform Administrative Lockout Prevention

**Rule Statement**

Ordinary administrative operations must not
leave EstateCore without an eligible platform
administrative recovery path.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Platform Role,
  Platform Permission Assignment
- **Requirement References:** FR-ADM-002,
  FR-ADM-003, NFR-REL-002
- **User Story References:** US-ADM-005,
  US-ADM-009
- **Related Business Rules:** BR-ADM-005,
  BR-ADM-012, BR-GLB-022

**Rationale**

Administrative suspension or permission revocation
must not unintentionally make future platform
administration impossible.

**Conditions**

The proposed ordinary-operation policy requires
at least one eligible administrator capable of
managing essential platform administrative
permissions.

Eligibility must consider:

- Effective user account status.
- Effective platform permissions.
- Applicable administrative recovery authority.
- Pending administrative changes.
- Concurrent administrative operations.

Lockout prevention must apply to:

- Administrator account suspension.
- Administrative role revocation.
- Administrative permission revocation.
- Other operations that remove essential
  administrative eligibility.

Counting administrative role assignments alone
is insufficient where their associated accounts
cannot exercise the required permissions.

**Exceptions**

A controlled security containment or recovery
procedure may temporarily remove ordinary
administrative access where an independently
authorised recovery path exists.

**Violation Handling**

Reject operations that would eliminate the
required administrative recovery path.

**Examples**

- One eligible platform administrator remains.
- That administrator attempts to revoke their
  essential administrative permissions.
- The operation is rejected.

Where two eligible administrators remain,
concurrent revocation requests must not both
succeed if their combined effect would eliminate
the administrative recovery path.

**Verification Criteria**

- The final eligible administrator cannot be
  ordinarily removed.
- Suspended administrators are not counted as
  eligible recovery administrators.
- Concurrent administrative changes preserve
  administrative continuity.
- Approved recovery procedures remain available.

### BR-ADM-012 - Administrative Recovery Eligibility

**Rule Statement**

Administrative recovery operations may only be
performed through an explicitly authorised
recovery procedure when ordinary administrative
access cannot safely be used.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** MVP
- **Applicable Entities:** User, Platform Role,
  Administrative Activity
- **Requirement References:** FR-ADM-003,
  NFR-SEC-003, NFR-SEC-009
- **User Story References:** US-ADM-005,
  US-ADM-009
- **Related Business Rules:** BR-ADM-005,
  BR-ADM-011

**Conditions**

An approved recovery procedure must establish:

- The conditions permitting recovery.
- The authorised recovery actor.
- The permitted recovery operations.
- The required identity verification.
- The applicable accountability requirements.
- The termination of temporary recovery access,
  where applicable.

Recovery must not be available through ordinary
public registration or password recovery.

**Exceptions**

None outside approved recovery procedures.

**Violation Handling**

Reject unauthorised administrative recovery
attempts.

**Verification Criteria**

- Approved recovery operations can restore
  eligible administrative access.
- Ordinary users cannot invoke privileged
  recovery procedures.
- Recovery operations remain accountable.
- Temporary recovery privileges do not persist
  beyond their approved purpose.

## 5. Agency Account Administration

### BR-ADM-013 - Agency Administrative Information Access

**Rule Statement**

Agency administrative information may only be
retrieved by users possessing applicable
platform-level agency administration permissions.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, User
- **Requirement References:** FR-ADM-001,
  FR-IAM-009, NFR-PRV-002
- **User Story References:** US-ADM-001
- **Related Business Rules:** BR-ADM-004,
  BR-GLB-035

**Conditions**

Permitted administrative information may include:

- Agency identity.
- Registered agency name.
- Agency registration timestamp.
- Agency account status.
- Permitted administrative contact information.
- Applicable suspension information.
- Relevant administrative activity references.

Search, filtering, pagination and aggregate
results must remain subject to applicable
information access restrictions.

**Exceptions**

Agency administrators may retrieve their own
agency information under agency-level permissions
rather than platform administrative permissions.

**Violation Handling**

Deny unauthorised administrative information
retrieval.

**Verification Criteria**

- Authorised administrators can retrieve permitted
  agency account information.
- Unauthorised users cannot retrieve platform-wide
  agency account collections.
- Administrative retrieval does not disclose
  unrestricted agency operational information.

### BR-ADM-014 - Agency Account Suspension Eligibility

**Rule Statement**

An agency account may only be suspended through
an authorised administrative operation when
its current account state permits suspension.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency,
  Administrative Activity
- **Requirement References:** FR-ADM-001,
  FR-ADM-005
- **User Story References:** US-ADM-002
- **Related Business Rules:** BR-GLB-025,
  BR-ADM-015

**Conditions**

- The agency must exist.
- The agency must possess a suspendable account
  state.
- The administrator must possess agency suspension
  permission.
- A valid suspension reason must be supplied.
- Required administrative accountability
  information must be established.

The proposed MVP transition is:

    Active -> Suspended

**Exceptions**

Repeated suspension of an already suspended
agency may receive defined idempotent treatment.

**Violation Handling**

Reject invalid or unauthorised suspension
requests.

**Verification Criteria**

- Eligible active agencies can be suspended.
- Non-existent agencies cannot be suspended.
- Unauthorised suspension requests are rejected.
- Invalid lifecycle transitions are prevented.

### BR-ADM-015 - Agency Suspension Reason Accountability

**Rule Statement**

Every successful agency account suspension must
remain attributable to an identifiable
administrative reason and responsible actor.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency,
  Administrative Activity
- **Requirement References:** FR-ADM-001,
  FR-ADM-005, DR-AUD-002
- **User Story References:** US-ADM-002
- **Related Business Rules:** BR-ADM-031,
  BR-ADM-033

**Conditions**

A successful suspension must retain:

- The affected agency.
- The responsible administrator.
- The previous account status.
- The resulting account status.
- The effective suspension timestamp.
- The applicable suspension reason.

Suspension reasons must contain meaningful
information and must not unnecessarily disclose
confidential personal information.

**Exceptions**

Authorised automated suspension operations may
identify an approved originating policy and
system actor where supported.

**Violation Handling**

Prevent successful suspension without the
required accountability information.

**Verification Criteria**

- Successful suspensions retain their reasons.
- Suspension history identifies the responsible
  actor.
- Account status changes remain historically
  traceable.

### BR-ADM-016 - Agency Suspension Access Restrictions

**Rule Statement**

A suspended agency must not permit ordinary
protected operational access within its
organisational environment.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, User,
  Agency Membership, Stakeholder Association
- **Requirement References:** FR-ADM-001,
  FR-AGY-009, FR-IAM-009
- **User Story References:** US-ADM-002
- **Related Business Rules:** BR-GLB-012,
  BR-ADM-063

**Conditions**

Suspension restrictions apply to ordinary:

- Agency administration.
- Property management.
- Tenancy management.
- Financial management.
- Maintenance management.
- Contextual communication.
- Inspection management.
- Compliance management.
- Agency reporting.

Restrictions apply to agency staff and external
stakeholders accessing the suspended agency's
operational environment.

Existing authenticated sessions must not bypass
effective agency suspension.

**Exceptions**

Explicitly authorised platform administration,
security containment, data preservation and
approved information access procedures may
remain available.

Authorised system operations must follow their
separately defined suspension policies.

**Violation Handling**

Deny ordinary protected operations within the
suspended agency.

**Verification Criteria**

- Agency staff cannot continue ordinary
  operational access after suspension.
- External stakeholders cannot bypass agency
  suspension through existing relationships.
- Existing sessions do not bypass suspension.
- Authorised platform administrative operations
  remain independently available.

### BR-ADM-017 - Agency Suspension Scope Isolation

**Rule Statement**

Agency account suspension must only restrict
the affected organisational environment and
must not independently suspend unrelated
agency environments or global user accounts.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, User,
  Agency Membership
- **Requirement References:** FR-ADM-001,
  FR-AGY-009, FR-IAM-009
- **User Story References:** US-ADM-002
- **Related Business Rules:** BR-GLB-002,
  BR-IAM-031

**Conditions**

- Users may possess relationships with multiple
  independent agencies.
- Suspension must restrict the affected agency.
- Unrelated active agency relationships must
  remain independently usable.
- Global user account status must remain unchanged.
- Independent platform permissions must remain
  unaffected.

**Exceptions**

A separately authorised user suspension or
platform permission revocation may establish
additional restrictions.

**Violation Handling**

Prevent agency suspension from modifying
unrelated account or organisational states.

**Verification Criteria**

- Suspending Agency A does not suspend Agency B.
- Users associated with both agencies retain
  eligible access to Agency B.
- Global user account status remains unchanged.

### BR-ADM-018 - Agency Suspension Record Preservation

**Rule Statement**

Agency account suspension must preserve
organisational records, operational relationships
and required historical information.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Property,
  Tenancy, Financial Transaction,
  Maintenance Request
- **Requirement References:** FR-ADM-001,
  DR-RET-002
- **User Story References:** US-ADM-002,
  US-ADM-003
- **Related Business Rules:** BR-GLB-026,
  BR-GLB-027

**Conditions**

Suspension must not independently delete:

- Agency memberships.
- Property records.
- Ownership relationships.
- Tenancy records.
- Rental obligations.
- Financial transactions.
- Maintenance requests.
- Work orders.
- Communication history.
- Administrative activity records.

Suspension must remain distinguishable from
archival and deletion.

**Exceptions**

Separately authorised retention and disposal
operations remain governed by their applicable
business rules.

**Violation Handling**

Prevent suspension operations from deleting
or corrupting associated operational records.

**Verification Criteria**

- Operational records remain retained after
  suspension.
- Historical relationships remain identifiable.
- Reactivation does not require reconstruction
  of deleted operational records.

### BR-ADM-019 - Agency Suspension Operational Independence

**Rule Statement**

Agency account suspension must not independently
terminate, cancel, settle or otherwise modify
the authoritative lifecycle of associated
operational obligations.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, Tenancy,
  Rental Obligation, Work Order
- **Requirement References:** FR-ADM-001,
  DR-INT-004
- **User Story References:** US-ADM-002
- **Related Business Rules:** BR-GLB-036,
  BR-ADM-018

**Conditions**

Agency suspension must not independently:

- Terminate active tenancies.
- Cancel rental agreements.
- Remove rental obligations.
- Reverse financial transactions.
- Settle outstanding balances.
- Cancel maintenance requests.
- Complete or cancel work orders.
- Extend compliance deadlines.
- Remove existing stakeholder relationships.

Automated operations must be evaluated under
an explicit suspension processing policy.

That policy must distinguish operational access
restrictions from obligations that continue
to exist independently of platform access.

**Exceptions**

Separately authorised domain operations may
modify operational records where their own
business rules permit the change.

**Violation Handling**

Prevent unsupported operational state changes
resulting solely from agency suspension.

**Verification Criteria**

- Active tenancies remain historically and
  operationally consistent after suspension.
- Outstanding financial obligations are not
  automatically removed.
- Work order states remain unchanged solely
  because of agency suspension.
- Scheduled operations follow the approved
  suspension processing policy.

### BR-ADM-020 - Agency Account Reactivation Eligibility

**Rule Statement**

A suspended agency may only be reactivated
through an authorised administrative operation
when applicable reactivation conditions are
satisfied.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency,
  Administrative Activity
- **Requirement References:** FR-ADM-001,
  FR-ADM-005
- **User Story References:** US-ADM-003
- **Related Business Rules:** BR-GLB-025,
  BR-ADM-021

**Conditions**

- The agency must exist.
- Its account status must permit reactivation.
- The administrator must possess agency
  reactivation permission.
- Applicable suspension restrictions must be
  eligible for removal.
- A meaningful reactivation reason must be
  recorded.
- Required administrative accountability
  information must be established.

The proposed MVP transition is:

    Suspended -> Active

**Exceptions**

Repeated reactivation of an already active
agency may receive defined idempotent treatment.

**Violation Handling**

Reject invalid or unauthorised reactivation
requests.

**Verification Criteria**

- Eligible suspended agencies can be reactivated.
- Unauthorised reactivation is prevented.
- Reactivation reasons remain traceable.
- Invalid lifecycle transitions are prevented.

### BR-ADM-021 - Agency Reactivation Access Restoration

**Rule Statement**

Agency reactivation must restore only access
supported by currently effective account,
membership, permission and stakeholder
relationships.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Agency, User,
  Agency Membership, Stakeholder Association
- **Requirement References:** FR-ADM-001,
  FR-IAM-009
- **User Story References:** US-ADM-003
- **Related Business Rules:** BR-GLB-012,
  BR-IAM-040

**Conditions**

- Current agency account eligibility must be
  re-evaluated.
- User account eligibility must remain effective.
- Memberships must remain valid.
- Stakeholder relationships must remain eligible.
- Revoked permissions must not be restored.
- Expired relationships must not be reactivated.
- Previously revoked sessions must not become
  valid again.

**Exceptions**

None.

**Violation Handling**

Prevent reactivation from restoring unsupported
or expired access.

**Verification Criteria**

- Eligible agency users regain authorised access.
- Removed members do not regain membership.
- Suspended users remain restricted.
- Revoked permissions remain revoked.

## 6. User Account Administration

### BR-ADM-022 - User Administrative Information Access

**Rule Statement**

Platform-wide user administrative information
may only be retrieved by users possessing
applicable platform-level user administration
permissions.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Platform Role
- **Requirement References:** FR-ADM-002,
  FR-IAM-009, NFR-PRV-002
- **User Story References:** US-ADM-004
- **Related Business Rules:** BR-ADM-004,
  BR-GLB-035

**Conditions**

Permitted administrative information may include:

- User identity.
- Permitted account identification information.
- Account registration timestamp.
- Effective account status.
- Email verification status.
- Applicable administrative suspension information.
- Permitted platform permission information.

Administrative retrieval must not disclose:

- Passwords.
- Password hashes.
- Active authentication credentials.
- Account recovery credentials.
- Session secrets.
- Unrelated confidential operational information.

**Exceptions**

Users may retrieve their own permitted account
information under applicable identity management
rules.

**Violation Handling**

Deny unauthorised account information retrieval.

**Verification Criteria**

- Authorised administrators can retrieve
  permitted account information.
- Unauthorised users cannot retrieve platform-wide
  user collections.
- Authentication credentials remain confidential.

### BR-ADM-023 - User Account Suspension Eligibility

**Rule Statement**

A user account may only be suspended through
an authorised administrative operation when
its current account state permits suspension.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User,
  Administrative Activity
- **Requirement References:** FR-ADM-002,
  FR-ADM-005
- **User Story References:** US-ADM-005
- **Related Business Rules:** BR-IAM-007,
  BR-IAM-008, BR-ADM-011

**Conditions**

- The target user must exist.
- The target account must possess a suspendable
  state.
- The administrator must possess user suspension
  permission.
- A valid suspension reason must be supplied.
- Administrative continuity requirements must
  remain satisfied.

Applicable account states must remain consistent
with the identity and access management
specification.

**Exceptions**

Repeated suspension of an already suspended
account may receive defined idempotent treatment.

**Violation Handling**

Reject invalid or unauthorised user suspension.

**Verification Criteria**

- Eligible user accounts can be suspended.
- Invalid account transitions are prevented.
- Unauthorised suspension is rejected.
- Administrative lockout prevention remains
  effective.

### BR-ADM-024 - User Suspension Reason Accountability

**Rule Statement**

Every successful user account suspension must
remain attributable to an identifiable
administrative reason and responsible actor.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User,
  Administrative Activity
- **Requirement References:** FR-ADM-002,
  FR-ADM-005, DR-AUD-002
- **User Story References:** US-ADM-005
- **Related Business Rules:** BR-ADM-031,
  BR-ADM-033

**Conditions**

Suspension accountability information must include:

- The affected user.
- The responsible administrator.
- The previous account status.
- The resulting account status.
- The effective suspension timestamp.
- The applicable suspension reason.

Suspension reasons must remain restricted to
authorised administrative access scopes.

**Exceptions**

Approved automated suspension operations may
identify an authorised originating policy and
system actor where supported.

**Violation Handling**

Prevent successful suspension without the
required accountability information.

**Verification Criteria**

- Successful suspensions retain their reasons.
- Suspension history identifies the responsible
  actor.
- Unauthorised users cannot retrieve confidential
  administrative reasons.

### BR-ADM-025 - User Suspension Access Restrictions

**Rule Statement**

A suspended user account must not permit
ordinary protected platform access across any
organisational or administrative environment.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency Membership,
  Platform Permission, Stakeholder Association
- **Requirement References:** FR-ADM-002,
  FR-IAM-002, FR-IAM-009
- **User Story References:** US-ADM-005
- **Related Business Rules:** BR-IAM-008,
  BR-IAM-009

**Conditions**

User suspension restricts:

- Protected platform authentication.
- Agency operational access.
- Platform administrative access.
- Property owner access.
- Tenant access.
- Contractor access.
- Protected communication access.

The restriction applies independently of
the number of agencies associated with the
user.

Password recovery must not independently
remove account suspension.

**Exceptions**

Explicitly authorised public account assistance
or controlled recovery procedures may remain
available without restoring ordinary protected
access.

**Violation Handling**

Deny protected operations performed through
a suspended user account.

**Verification Criteria**

- Suspended users cannot access protected
  resources.
- Suspension applies across all associated
  agencies.
- Platform administrative access is restricted.
- Password recovery does not reactivate the
  account.

### BR-ADM-026 - User Suspension Session Revocation

**Rule Statement**

Effective user account suspension must
invalidate the user's existing authenticated
sessions.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User,
  Authenticated Session
- **Requirement References:** FR-ADM-002,
  NFR-SEC-007
- **User Story References:** US-ADM-005,
  US-ADM-006
- **Related Business Rules:** BR-IAM-016,
  BR-ADM-063

**Conditions**

- Existing authenticated sessions must cease
  to authorise protected operations.
- Existing access credentials must not bypass
  effective suspension.
- Subsequent authentication attempts must
  respect account status.
- Reactivation must not restore previously
  revoked sessions.

**Exceptions**

None for ordinary protected user sessions.

**Violation Handling**

Prevent suspended users from exercising
previously established authenticated access.

**Verification Criteria**

- Existing sessions cannot perform protected
  operations after suspension.
- Reactivation does not restore revoked sessions.
- Reactivated users must establish valid
  authenticated access again.

### BR-ADM-027 - User Suspension Relationship Preservation

**Rule Statement**

User account suspension must preserve required
organisational, stakeholder and historical
relationships.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency Membership,
  Property Ownership, Tenancy Association,
  Contractor Assignment
- **Requirement References:** FR-ADM-002,
  DR-RET-002
- **User Story References:** US-ADM-005,
  US-ADM-006
- **Related Business Rules:** BR-GLB-026,
  BR-GLB-027, BR-IAM-042

**Conditions**

Suspension must not independently remove:

- Agency membership relationships.
- Property ownership relationships.
- Tenancy associations.
- Contractor assignments.
- Historical administrative permission assignments.
- Financial transaction attribution.
- Communication sender attribution.
- Administrative activity attribution.

Preserved relationships must not bypass the
effective account suspension.

**Exceptions**

Separately authorised domain operations may
terminate or revoke relationships under their
own business rules.

**Violation Handling**

Prevent suspension from deleting required
historical relationships.

**Verification Criteria**

- Suspended users remain historically identifiable.
- Operational relationships remain retained.
- Retained relationships do not establish
  protected access while suspension remains
  effective.

### BR-ADM-028 - User Suspension Scope Independence

**Rule Statement**

Suspension of an individual user must not
independently suspend unrelated user accounts,
agency accounts or operational resources.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency,
  Operational Resource
- **Requirement References:** FR-ADM-002,
  FR-AGY-009
- **User Story References:** US-ADM-005
- **Related Business Rules:** BR-ADM-017,
  BR-ADM-027

**Conditions**

- Unrelated users must retain their eligible
  access.
- Associated agencies must retain their
  independent account statuses.
- Operational resource lifecycle states must
  remain independently governed.
- Administrative continuity requirements must
  be evaluated before suspension.

Where suspension affects the availability of
an operationally responsible user, reassignment
or recovery must occur through an explicitly
authorised operation.

**Exceptions**

Separately authorised agency suspension or
operational reassignment may establish
additional changes.

**Violation Handling**

Prevent unsupported cascading account or
operational state changes.

**Verification Criteria**

- Suspending one tenant does not suspend
  other tenants.
- Suspending a contractor does not automatically
  cancel assigned work orders.
- Suspending an agency employee does not
  automatically suspend the agency.

### BR-ADM-029 - User Account Reactivation Eligibility

**Rule Statement**

A suspended user account may only be reactivated
through an authorised administrative operation
when applicable reactivation conditions are
satisfied.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User,
  Administrative Activity
- **Requirement References:** FR-ADM-002,
  FR-ADM-005
- **User Story References:** US-ADM-006
- **Related Business Rules:** BR-IAM-007,
  BR-ADM-030

**Conditions**

- The user account must exist.
- Its current account state must permit
  reactivation.
- The administrator must possess user
  reactivation permission.
- Applicable suspension restrictions must
  be eligible for removal.
- A meaningful reactivation reason must
  be recorded.
- Required administrative accountability
  information must be established.

Reactivation must respect the account's
independent identity verification state.

**Exceptions**

Repeated reactivation requests may receive
defined idempotent treatment.

**Violation Handling**

Reject invalid or unauthorised reactivation.

**Verification Criteria**

- Eligible suspended accounts can be reactivated.
- Unauthorised reactivation is prevented.
- Reactivation does not bypass required
  identity verification.
- Reactivation history remains attributable.

### BR-ADM-030 - User Reactivation Access Restoration

**Rule Statement**

User account reactivation must restore only
access supported by currently effective
permissions and relationships.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Platform Role,
  Agency Membership, Stakeholder Association
- **Requirement References:** FR-ADM-002,
  FR-IAM-009, NFR-SEC-007
- **User Story References:** US-ADM-006
- **Related Business Rules:** BR-IAM-040,
  BR-ADM-026

**Conditions**

Reactivation must not independently restore:

- Revoked platform permissions.
- Removed agency memberships.
- Expired stakeholder relationships.
- Revoked authenticated sessions.
- Invalid authentication credentials.
- Access to suspended agency environments.

Effective access must be evaluated against
current account and organisational conditions.

**Exceptions**

None.

**Violation Handling**

Prevent restoration of unsupported access.

**Verification Criteria**

- Reactivated users regain eligible access.
- Revoked permissions remain revoked.
- Removed memberships remain removed.
- Suspended agency restrictions remain effective.
- Previously revoked sessions remain invalid.

## 7. Administrative Activity and Security Monitoring

### BR-ADM-031 - Administrative Activity Recording

**Rule Statement**

Every designated significant administrative
operation must establish an attributable
administrative activity record.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Administrative Activity,
  User, Agency
- **Requirement References:** FR-ADM-005,
  DR-AUD-001, DR-AUD-002
- **User Story References:** US-ADM-013
- **Related Business Rules:** BR-GLB-033,
  BR-ADM-060

**Conditions**

Mandatory successful administrative activity
recording includes:

- Initial administrator provisioning.
- Platform permission assignment.
- Platform permission revocation.
- Agency account suspension.
- Agency account reactivation.
- User account suspension.
- User account reactivation.
- Administrative recovery operations.

Where Post-MVP functionality is implemented,
applicable configuration changes and significant
administrative issue operations must also
remain accountable.

**Exceptions**

Routine read-only administrative operations may
follow a separately defined audit coverage policy.

**Violation Handling**

Prevent designated successful administrative
changes from becoming effective without their
required activity records.

**Verification Criteria**

- Significant administrative changes establish
  corresponding activity records.
- Activity records identify the relevant
  administrative operation.
- Required activity recording is not deferred
  until implementation of the monitoring interface.

### BR-ADM-032 - Security Activity Recording

**Rule Statement**

Designated security-related events must establish
appropriate security activity records.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Security Event,
  Administrative Activity, User
- **Requirement References:** FR-ADM-005,
  NFR-SEC-008
- **User Story References:** US-ADM-014
- **Related Business Rules:** BR-IAM-041,
  BR-GLB-033

**Conditions**

The security activity policy must address
applicable events including:

- Authentication failures.
- Authentication attempt restrictions.
- Unauthorised administrative access attempts.
- Administrative privilege escalation attempts.
- Account suspension.
- Administrative permission revocation.
- Security-related session revocation.
- Administrative recovery operations.

Security activity recording must remain
distinguishable from successful administrative
state changes.

Failed operations may require security activity
recording even where no business state change
occurs.

**Exceptions**

High-volume security events may use an approved
aggregation policy where required accountability
and investigation capabilities remain preserved.

**Violation Handling**

Record or escalate security activity recording
failures according to applicable operational
security requirements.

**Verification Criteria**

- Designated security events establish applicable
  activity records.
- Failed administrative operations remain
  distinguishable from successful operations.
- Security activity recording does not expose
  protected credentials.

### BR-ADM-033 - Administrative Activity Attribution

**Rule Statement**

Administrative activity records must retain
sufficient information to establish the actor,
action, affected resource, occurrence time
and observable outcome.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Administrative Activity,
  User, Operational Resource
- **Requirement References:** FR-ADM-005,
  DR-AUD-001, DR-AUD-002
- **User Story References:** US-ADM-013,
  US-ADM-014, US-ADM-015
- **Related Business Rules:** BR-GLB-028,
  BR-GLB-033

**Conditions**

Applicable activity information includes:

- Unique activity identity.
- Actor classification.
- Actor identity, where known.
- Action classification.
- Affected resource classification.
- Affected resource identity, where applicable.
- Organisational context, where applicable.
- Authoritative occurrence timestamp.
- Operation outcome.
- Applicable administrative reason.
- Relevant previous and resulting values.
- Operation correlation information.

Unauthenticated security events must not be
falsely attributed to a verified user.

Automated operations must identify their
authorised originating process.

**Exceptions**

Some security events may lack an identifiable
actor or affected resource.

Unknown information must remain distinguishable
from confirmed information.

**Violation Handling**

Reject invalid activity information or record
the applicable information limitation.

**Verification Criteria**

- Administrative activity records remain
  attributable.
- Automated and human actors remain
  distinguishable.
- Unknown actors are not falsely identified.
- Historical resource references remain traceable.

### BR-ADM-034 - Administrative Activity Outcome Consistency

**Rule Statement**

Administrative activity records must accurately
represent the observable outcome of their
originating operations.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Administrative Activity,
  Administrative Operation
- **Requirement References:** FR-ADM-005,
  NFR-REL-001, NFR-REL-005
- **User Story References:** US-ADM-013,
  US-ADM-014
- **Related Business Rules:** BR-GLB-024,
  BR-ADM-060

**Conditions**

Applicable activity outcomes may include:

- Successful.
- Rejected.
- Failed.
- Blocked.

A successful activity outcome must correspond
to an effective successful operation.

A rejected or failed operation must not be
represented as a successful administrative
state change.

**Exceptions**

A later corrective activity may clarify an
incorrect historical activity record without
silently replacing the original record.

**Violation Handling**

Prevent misleading administrative outcome
records from becoming authoritative.

**Verification Criteria**

- Successful activity records correspond to
  successful administrative operations.
- Rolled-back operations do not establish
  misleading success records.
- Rejected operations remain distinguishable
  from successful operations.

### BR-ADM-035 - Administrative Activity Information Minimisation

**Rule Statement**

Administrative activity records must only
retain information necessary for their
authorised accountability and security
purposes.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Administrative Activity,
  Security Event
- **Requirement References:** FR-ADM-005,
  NFR-PRV-001, NFR-SEC-008, NFR-SEC-009
- **User Story References:** US-ADM-013,
  US-ADM-014, US-ADM-016
- **Related Business Rules:** BR-GLB-035

**Conditions**

Administrative activity records must not
unnecessarily retain:

- Passwords.
- Password hashes.
- Authentication tokens.
- Account recovery credentials.
- Session secrets.
- External service credentials.
- Confidential message content.
- Unrelated financial information.
- Unnecessary personal information.

Previous and resulting values must be
appropriately restricted or redacted where
they contain sensitive information.

**Exceptions**

Explicitly authorised security investigation
information may be retained under applicable
purpose and access restrictions.

Authentication secrets must not be retained
as ordinary audit information.

**Violation Handling**

Prevent sensitive information from entering
ordinary administrative activity records.

**Verification Criteria**

- Authentication credentials are absent from
  administrative activity records.
- Sensitive configuration values are protected.
- Activity records contain sufficient but
  proportionate accountability information.

### BR-ADM-036 - Administrative Audit Record Integrity

**Rule Statement**

Administrative activity records must be
protected against unauthorised modification,
replacement and deletion.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Administrative Activity,
  Security Event
- **Requirement References:** FR-ADM-005,
  NFR-SEC-008, DR-RET-002
- **User Story References:** US-ADM-016
- **Related Business Rules:** BR-GLB-034

**Conditions**

Under the proposed audit policy:

- Ordinary administrative operations must not
  modify historical activity records.
- Activity retrieval permissions must not
  establish modification permissions.
- Administrative actors must not erase their
  own historical activities.
- Corrections must be represented through
  attributable corrective records.
- Approved disposal must follow applicable
  retention policies.

Application-level audit protection must remain
distinguishable from absolute protection against
privileged infrastructure compromise.

**Exceptions**

Approved retention, disposal and privacy
correction procedures may modify or remove
information where explicitly permitted.

**Violation Handling**

Reject unauthorised activity record modification
or deletion.

**Verification Criteria**

- Historical audit records cannot be ordinarily
  edited.
- Administrators cannot erase their own
  administrative activity.
- Corrective records preserve historical
  accountability.
- Approved disposal remains separately governed.

### BR-ADM-037 - Administrative Activity Retrieval Eligibility

**Rule Statement**

Administrative activity information may only
be retrieved by users possessing applicable
activity monitoring permissions.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Administrative Activity,
  User, Platform Permission
- **Requirement References:** FR-ADM-005,
  FR-IAM-009, NFR-SEC-003
- **User Story References:** US-ADM-015,
  US-ADM-016
- **Related Business Rules:** BR-ADM-003,
  BR-ADM-004

**Conditions**

Activity retrieval must evaluate:

- Effective user account eligibility.
- Effective platform monitoring permissions.
- Applicable activity classification.
- Applicable organisational context.
- Information sensitivity.
- Field-level disclosure restrictions.

Access to one administrative activity category
does not independently establish unrestricted
access to every activity category.

**Exceptions**

Agency-level activity monitoring may be
introduced under separately defined
agency-scoped permissions.

**Violation Handling**

Deny unauthorised activity information
retrieval.

**Verification Criteria**

- Authorised administrators can retrieve
  permitted activity records.
- Unauthorised users cannot retrieve protected
  administrative history.
- Restricted activity information remains
  protected.

### BR-ADM-038 - Administrative Activity Retrieval Consistency

**Rule Statement**

Administrative activity retrieval, filtering
and ordering must preserve accurate and
authorised historical information.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Administrative Activity,
  Security Event
- **Requirement References:** FR-ADM-005,
  NFR-PER-004, DR-STO-004
- **User Story References:** US-ADM-015
- **Related Business Rules:** BR-ADM-037,
  BR-GLB-037

**Conditions**

Supported activity filters may include:

- Actor.
- Action classification.
- Resource classification.
- Resource identity.
- Agency context.
- Operation outcome.
- Occurrence period.

Filtering and pagination must only operate
over information eligible for retrieval.

Chronological ordering must use authoritative
timestamps and a deterministic secondary
ordering convention.

**Exceptions**

None.

**Violation Handling**

Reject invalid filter criteria and prevent
unauthorised activity disclosure.

**Verification Criteria**

- Valid filters return matching authorised
  activity records.
- Invalid filters are rejected.
- Pagination does not disclose restricted
  activity counts.
- Equal timestamps do not establish unstable
  ordering.

### BR-ADM-039 - Administrative Activity Retention and Disposal

**Rule Statement**

Administrative activity records must be
retained and disposed of according to
approved accountability, security, privacy
and historical preservation policies.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Administrative Activity,
  Security Event
- **Requirement References:** FR-ADM-005,
  DR-RET-001, DR-RET-003, NFR-PRV-005
- **User Story References:** US-ADM-016
- **Related Business Rules:** BR-GLB-031,
  BR-GLB-032

**Conditions**

- Retention periods must be explicitly defined.
- Records subject to preservation obligations
  must not be prematurely disposed of.
- Disposal must require appropriate authority.
- Retention must remain proportionate to
  applicable business and legal purposes.
- Disposal operations must remain accountable.

**Exceptions**

Applicable legal preservation obligations
may suspend ordinary disposal eligibility.

**Violation Handling**

Reject unauthorised or premature disposal.

**Verification Criteria**

- Required administrative activity records
  remain retained.
- Premature disposal is prevented.
- Approved disposal respects applicable
  retention conditions.

## 8. Platform Configuration Management

### BR-ADM-040 - Platform Configuration Classification

**Rule Statement**

Every administratively manageable platform
configuration setting must possess a valid
classification and explicitly defined scope.

**Attributes**

- **Category:** Structural
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Platform Configuration,
  Configuration Setting
- **Requirement References:** FR-ADM-004
- **User Story References:** US-ADM-011,
  US-ADM-012
- **Related Business Rules:** BR-GLB-004

**Conditions**

A manageable configuration setting must define:

- Its unique identity.
- Its business purpose.
- Its applicable scope.
- Its supported value type.
- Its permitted values.
- Its sensitivity classification.
- Its modification eligibility.
- Its effective change behaviour.

Potential classifications include:

- Platform operational settings.
- Platform feature settings.
- Platform default settings.
- Communication policy settings.

Infrastructure secrets must remain outside
ordinary platform configuration management.

**Exceptions**

Read-only operational metadata may be
presented without becoming administratively
modifiable.

**Violation Handling**

Reject unsupported or unclassified
configuration settings.

**Verification Criteria**

- Supported configuration settings remain
  identifiable.
- Configuration scopes remain distinguishable.
- Infrastructure secrets are not exposed as
  ordinary configurable settings.

### BR-ADM-041 - Platform Configuration Access Eligibility

**Rule Statement**

Platform configuration information may only
be retrieved or modified through the
applicable authorised configuration
permissions.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Platform Configuration,
  User, Platform Permission
- **Requirement References:** FR-ADM-004,
  NFR-SEC-003, NFR-SEC-009
- **User Story References:** US-ADM-011,
  US-ADM-012
- **Related Business Rules:** BR-ADM-003

**Conditions**

- Configuration retrieval and modification
  permissions must remain distinguishable.
- The requested setting must be eligible
  for the operation.
- Sensitive values must remain appropriately
  protected.
- Agency administrators must not modify
  platform-wide configuration solely through
  agency-level permissions.

**Exceptions**

Controlled infrastructure configuration
operations remain governed by separate
deployment and operational procedures.

**Violation Handling**

Deny unauthorised configuration operations.

**Verification Criteria**

- Authorised administrators can retrieve
  permitted configuration information.
- Read-only permissions do not permit changes.
- Unauthorised users cannot modify platform
  settings.

### BR-ADM-042 - Platform Configuration Value Validity

**Rule Statement**

A platform configuration setting may only
receive a value satisfying its applicable
business constraints.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Configuration Setting
- **Requirement References:** FR-ADM-004,
  DR-VAL-002, DR-VAL-003, DR-VAL-004
- **User Story References:** US-ADM-012
- **Related Business Rules:** BR-GLB-008

**Conditions**

Configuration validation must evaluate:

- Supported value type.
- Required value presence.
- Permitted value range.
- Supported enumerated values.
- Applicable cross-setting dependencies.
- Applicable mandatory security restrictions.

Invalid configuration changes must not
replace the previously effective valid
configuration.

**Exceptions**

None.

**Violation Handling**

Reject invalid configuration values and
preserve the previous effective setting.

**Verification Criteria**

- Valid configuration values are accepted.
- Invalid values are rejected.
- Inconsistent configuration combinations
  are prevented.
- Failed changes preserve the previous
  effective configuration.

### BR-ADM-043 - Platform Configuration Scope Consistency

**Rule Statement**

Platform configuration changes must respect
their explicitly defined scope and applicable
configuration precedence rules.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Platform Configuration,
  Agency Configuration
- **Requirement References:** FR-ADM-004,
  FR-AGY-003, FR-AGY-009
- **User Story References:** US-ADM-012
- **Related Business Rules:** BR-GLB-002,
  BR-ADM-044

**Conditions**

The proposed configuration precedence model
distinguishes:

- Mandatory platform constraints.
- Platform-wide effective settings.
- Platform-provided default values.
- Permitted agency-specific overrides.

Agency-specific overrides must not bypass
mandatory platform constraints.

Changing a platform default must not silently
replace existing explicit agency overrides
unless the applicable setting policy requires
that behaviour.

**Exceptions**

Explicitly approved mandatory platform policy
changes may override previously permitted
agency configuration values.

Such changes must remain accountable and
operationally consistent.

**Violation Handling**

Reject configuration changes that establish
unsupported scope or precedence relationships.

**Verification Criteria**

- Agency settings remain organisationally
  isolated.
- Permitted agency overrides remain effective.
- Mandatory platform constraints cannot be
  bypassed.
- Platform default changes follow their
  defined application policy.

### BR-ADM-044 - Mandatory Security Configuration Protection

**Rule Statement**

Ordinary platform configuration management
must not permit mandatory security or
business integrity controls to be disabled.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Platform Configuration,
  Security Policy
- **Requirement References:** FR-ADM-004,
  NFR-SEC-003, NFR-SEC-004, NFR-SEC-009
- **User Story References:** US-ADM-012
- **Related Business Rules:** BR-ADM-009,
  BR-ADM-064

**Conditions**

Ordinary configuration changes must not disable:

- Authentication enforcement.
- Mandatory authorisation enforcement.
- Organisational data isolation.
- Mandatory administrative activity recording.
- Required financial integrity constraints.
- Administrative lockout prevention.
- Required historical preservation controls.

Configuration management must not constitute
a general-purpose business rule bypass.

**Exceptions**

Changes to mandatory security policy require
a separately approved specification and
security change process.

**Violation Handling**

Reject configuration changes that violate
mandatory security or business constraints.

**Verification Criteria**

- Organisational isolation cannot be disabled
  through ordinary configuration management.
- Mandatory audit recording cannot be disabled.
- Invalid security configuration changes
  preserve the previous valid configuration.

### BR-ADM-045 - Platform Configuration Change Accountability

**Rule Statement**

Every successful platform configuration change
must remain historically attributable.

**Attributes**

- **Category:** Historical
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Platform Configuration,
  Administrative Activity
- **Requirement References:** FR-ADM-004,
  FR-ADM-005, DR-AUD-002
- **User Story References:** US-ADM-012
- **Related Business Rules:** BR-ADM-031,
  BR-ADM-035

**Conditions**

Applicable configuration change history
must identify:

- The affected setting.
- The responsible administrator.
- The previous permitted value representation.
- The resulting permitted value representation.
- The change timestamp.
- The effective timestamp, where applicable.
- The administrative reason.

Sensitive configuration values must not
be unnecessarily reproduced in historical
activity records.

**Exceptions**

Sensitive values may be represented by
redacted or non-sensitive change metadata.

**Violation Handling**

Prevent successful configuration changes
without required accountability information.

**Verification Criteria**

- Configuration changes remain attributable.
- Previous and resulting permitted values
  remain traceable.
- Sensitive configuration information
  remains protected.

### BR-ADM-046 - Platform Configuration Change Consistency

**Rule Statement**

Platform configuration changes must become
effective consistently according to their
defined application behaviour.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Platform Configuration,
  Configuration Revision
- **Requirement References:** FR-ADM-004,
  NFR-REL-001, NFR-REL-002
- **User Story References:** US-ADM-012
- **Related Business Rules:** BR-GLB-021,
  BR-GLB-022

**Conditions**

Each manageable setting must define whether
changes become effective:

- Immediately.
- At a specified effective time.
- For future operations only.
- Through an explicitly approved transition.

Configuration changes must not silently
reinterpret historical business records.

Concurrent changes must not establish invalid
configuration combinations or unintentionally
overwrite protected changes.

**Exceptions**

Explicitly approved retrospective correction
operations may modify affected information
under applicable business rules.

**Violation Handling**

Reject inconsistent configuration changes
or preserve the previous valid effective
configuration.

**Verification Criteria**

- Valid configuration changes become effective
  according to their defined policy.
- Failed changes preserve the previous
  effective configuration.
- Concurrent changes preserve valid settings.
- Historical business records are not silently
  reinterpreted.

## 9. Administrative Issue Management

### BR-ADM-047 - Administrative Issue Creation Eligibility

**Rule Statement**

Administrative issues may only be created
through an authorised platform administrative
operation.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  User
- **Requirement References:** FR-ADM-006,
  FR-ADM-003
- **User Story References:** US-ADM-017
- **Related Business Rules:** BR-ADM-001

**Conditions**

- The originating administrator must possess
  issue creation permission.
- Required issue information must be valid.
- Associated resources must satisfy applicable
  eligibility conditions.
- Issue creation must establish the required
  initial lifecycle state.

**Exceptions**

Authorised automated issue creation may be
introduced through explicitly approved
platform monitoring policies.

**Violation Handling**

Reject unauthorised or invalid issue creation.

**Verification Criteria**

- Eligible administrators can create issues.
- Unauthorised users cannot create platform
  administrative issues.
- New issues establish valid initial states.

### BR-ADM-048 - Administrative Issue Information Validity

**Rule Statement**

An administrative issue must contain sufficient
valid information to identify its administrative
purpose and applicable concern.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue
- **Requirement References:** FR-ADM-006,
  DR-VAL-001, DR-VAL-003
- **User Story References:** US-ADM-017
- **Related Business Rules:** BR-GLB-008

**Conditions**

Required issue information must include:

- Unique issue identity.
- Meaningful issue title.
- Meaningful issue description.
- Originating actor.
- Creation timestamp.
- Applicable issue classification.
- Applicable priority.
- Initial lifecycle state.

Optional information may include affected
resources and an assigned administrator.

**Exceptions**

An issue may remain unassigned at creation.

**Violation Handling**

Reject administrative issues containing
invalid or incomplete mandatory information.

**Verification Criteria**

- Valid issue information is accepted.
- Empty titles and descriptions are rejected.
- Required accountability information is
  retained.
- Unassigned issues remain valid where permitted.

### BR-ADM-049 - Administrative Issue Resource Association

**Rule Statement**

An administrative issue may only be associated
with valid and appropriately authorised
affected resources.

**Attributes**

- **Category:** Structural
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  Agency, User, Operational Resource
- **Requirement References:** FR-ADM-006,
  DR-INT-002, FR-IAM-009
- **User Story References:** US-ADM-017,
  US-ADM-021
- **Related Business Rules:** BR-GLB-006,
  BR-ADM-004

**Conditions**

Potential affected resource classifications
include:

- Agency account.
- User account.
- Platform permission assignment.
- Platform configuration setting.
- Security event.
- Administrative activity record.

Resource association must not independently
grant access to the associated resource.

Cross-agency investigations require explicitly
authorised platform-level scope.

**Exceptions**

Platform-wide issues may exist without a
specific affected resource.

**Violation Handling**

Reject invalid or unauthorised resource
associations.

**Verification Criteria**

- Valid affected resources can be associated.
- Non-existent resource references are rejected.
- Issue association does not bypass resource
  access restrictions.
- Platform-wide issues may exist without an
  affected agency.

### BR-ADM-050 - Administrative Issue Classification

**Rule Statement**

Every administrative issue must possess a
supported administrative classification.

**Attributes**

- **Category:** Structural
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  Issue Classification
- **Requirement References:** FR-ADM-006
- **User Story References:** US-ADM-018
- **Related Business Rules:** BR-ADM-048

**Conditions**

Proposed issue classifications include:

| Classification | Description                                                    |
|----------------|----------------------------------------------------------------|
| Account        | User or agency account concerns.                               |
| Access Control | Permission and authorisation concerns.                         |
| Security       | Suspected or confirmed security concerns.                      |
| Operational    | Platform operational concerns.                                 |
| Data Integrity | Suspected inconsistent or invalid business information.        |
| Configuration  | Platform configuration concerns.                               |
| Other          | Administrative concerns not covered by another classification. |

Classification changes must remain
historically traceable.

**Exceptions**

Additional classifications may be introduced
through approved specification changes.

**Violation Handling**

Reject unsupported issue classifications.

**Verification Criteria**

- Issues possess valid classifications.
- Unsupported classifications are rejected.
- Classification changes remain attributable.

### BR-ADM-051 - Administrative Issue Priority

**Rule Statement**

Every administrative issue must possess a
supported priority reflecting its assessed
administrative urgency and impact.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  Issue Priority
- **Requirement References:** FR-ADM-006
- **User Story References:** US-ADM-018
- **Related Business Rules:** BR-ADM-050

**Conditions**

The proposed priority classifications are:

| Priority | Description                                                                  |
|----------|------------------------------------------------------------------------------|
| Low      | Limited impact requiring ordinary review.                                    |
| Medium   | Meaningful administrative concern requiring planned attention.               |
| High     | Significant operational or security concern requiring prioritised attention. |
| Critical | Severe or immediate platform, security or data integrity concern.            |

Priority assessment must consider applicable:

- Operational impact.
- Security implications.
- Number of affected users or agencies.
- Data integrity implications.
- Urgency of required intervention.

Priority changes must remain attributable.

Priority does not independently establish
permission to bypass business rules.

**Exceptions**

Approved automatic prioritisation policies
may establish initial priorities where
supported.

**Violation Handling**

Reject unsupported priority values.

**Verification Criteria**

- Valid priorities can be assigned.
- Invalid priorities are rejected.
- Priority changes remain historically traceable.
- Critical priority does not bypass authorisation.

### BR-ADM-052 - Administrative Issue Assignment Eligibility

**Rule Statement**

An administrative issue may only be assigned
to an eligible administrator possessing the
applicable issue handling permissions.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  User, Issue Assignment
- **Requirement References:** FR-ADM-006,
  FR-ADM-003
- **User Story References:** US-ADM-019
- **Related Business Rules:** BR-ADM-001,
  BR-ADM-009

**Conditions**

- The issue must exist.
- The target administrator must exist.
- The target administrator must possess an
  eligible account.
- The target administrator must possess
  applicable issue handling permissions.
- The assigning actor must possess applicable
  assignment authority.
- The issue state must permit assignment.

**Exceptions**

An administrative issue may remain unassigned
where permitted by its lifecycle.

**Violation Handling**

Reject assignments involving ineligible
administrators.

**Verification Criteria**

- Eligible administrators can receive
  assignments.
- Suspended administrators cannot receive
  new active assignments.
- Unauthorised assignment operations are
  rejected.

### BR-ADM-053 - Administrative Issue Assignment Consistency

**Rule Statement**

An administrative issue must maintain a
consistent and historically traceable
responsibility assignment.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  Issue Assignment
- **Requirement References:** FR-ADM-006,
  DR-INT-004, DR-AUD-002
- **User Story References:** US-ADM-019,
  US-ADM-021
- **Related Business Rules:** BR-GLB-027,
  BR-ADM-052

**Conditions**

The proposed assignment model permits:

- No active responsible administrator.
- One active responsible administrator.

Reassignment must preserve the previous
assignment history.

An administrator who loses eligibility
must not continue exercising issue handling
authority through an existing assignment.

Affected issues must remain identifiable
for reassignment or authorised review.

**Exceptions**

Multiple simultaneous responsible administrators
may be introduced through an explicitly
approved assignment model.

**Violation Handling**

Prevent conflicting active assignments and
unauthorised assignment access.

**Verification Criteria**

- Issues possess at most one active responsible
  administrator under the proposed model.
- Reassignment preserves historical responsibility.
- Revoked administrators cannot continue
  exercising issue handling authority.
- Concurrent assignments preserve consistency.

### BR-ADM-054 - Administrative Issue Lifecycle

**Rule Statement**

An administrative issue must occupy a valid
lifecycle state and may only transition
through explicitly permitted operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  Issue Status History
- **Requirement References:** FR-ADM-006
- **User Story References:** US-ADM-020,
  US-ADM-021
- **Related Business Rules:** BR-GLB-025

**Conditions**

The proposed issue lifecycle states are:

| State               | Description                                            |
|---------------------|--------------------------------------------------------|
| Open                | The issue has been recorded and awaits investigation.  |
| Under Investigation | Authorised investigation is in progress.               |
| Resolved            | An applicable resolution outcome has been recorded.    |
| Closed              | Administrative review and closure have been completed. |

Lifecycle transitions must satisfy applicable:

- Actor eligibility.
- Current state requirements.
- Assignment requirements.
- Resolution requirements.
- Historical accountability requirements.

Permitted transitions are defined in
Section 12.4.

**Exceptions**

None outside explicitly permitted lifecycle
operations.

**Violation Handling**

Reject unsupported issue lifecycle transitions.

**Verification Criteria**

- New issues begin in the approved initial
  state.
- Valid lifecycle transitions succeed.
- Invalid transitions are rejected.
- Historical state changes remain traceable.

### BR-ADM-055 - Administrative Issue Resolution Eligibility

**Rule Statement**

An administrative issue may only be resolved
through an authorised operation that records
a valid resolution outcome.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  Issue Resolution
- **Requirement References:** FR-ADM-006,
  DR-AUD-002
- **User Story References:** US-ADM-020
- **Related Business Rules:** BR-ADM-054,
  BR-ADM-057

**Conditions**

- The issue must possess a resolvable state.
- The resolving administrator must possess
  applicable resolution authority.
- A meaningful resolution description must
  be supplied.
- The resolution actor and timestamp must
  remain identifiable.
- Applicable resolution information must
  be retained.

A resolution may describe corrective action,
a verified finding, an invalid reported
concern or another approved resolution
classification.

**Exceptions**

None outside approved resolution procedures.

**Violation Handling**

Reject resolution operations lacking required
eligibility or resolution information.

**Verification Criteria**

- Eligible issues can be resolved.
- Resolution without meaningful information
  is rejected.
- Resolution actors and timestamps remain
  traceable.
- Invalid lifecycle transitions are prevented.

### BR-ADM-056 - Administrative Issue Closure and Reopening

**Rule Statement**

Administrative issue closure and reopening
must occur through explicitly authorised
lifecycle transitions.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  Issue Status History
- **Requirement References:** FR-ADM-006,
  DR-AUD-002
- **User Story References:** US-ADM-020,
  US-ADM-021
- **Related Business Rules:** BR-ADM-054,
  BR-ADM-055

**Conditions**

Under the proposed lifecycle:

- Resolved issues may be closed.
- Closure must retain the responsible actor
  and timestamp.
- Resolved or closed issues may be reopened
  where explicitly authorised.
- Reopening must retain a meaningful reason.
- Previous resolution information must
  remain historically identifiable.
- Reopening must return the issue to an
  approved investigation state.

**Exceptions**

Alternative closure policies may be introduced
through approved lifecycle specification
changes.

**Violation Handling**

Reject invalid closure or reopening
operations.

**Verification Criteria**

- Resolved issues can be closed.
- Unresolved issues cannot bypass required
  resolution conditions.
- Authorised reopening preserves previous
  resolution history.
- Reopening reasons remain traceable.

### BR-ADM-057 - Administrative Issue Operational Independence

**Rule Statement**

Administrative issue lifecycle changes must
not independently establish unsupported
changes to associated account, permission
or operational resource states.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  Agency, User, Operational Resource
- **Requirement References:** FR-ADM-006,
  DR-INT-004
- **User Story References:** US-ADM-020
- **Related Business Rules:** BR-GLB-036,
  BR-ADM-064

**Conditions**

Administrative issue resolution must not
independently:

- Reactivate suspended user accounts.
- Reactivate suspended agency accounts.
- Grant or revoke platform permissions.
- Modify financial transactions.
- Terminate tenancies.
- Complete maintenance work orders.
- Establish regulatory compliance.

Any corrective business operation must
independently satisfy its applicable
domain rules.

**Exceptions**

An explicitly supported administrative
workflow may initiate a separately authorised
business operation.

**Violation Handling**

Prevent issue lifecycle operations from
bypassing authoritative business rules.

**Verification Criteria**

- Resolving an account issue does not
  automatically reactivate the account.
- Closing a financial issue does not
  independently modify financial records.
- Corrective operations remain separately
  authorised and attributable.

### BR-ADM-058 - Administrative Issue Historical Preservation

**Rule Statement**

Administrative issues must preserve required
historical information throughout their
applicable retention periods.

**Attributes**

- **Category:** Historical
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  Issue Assignment, Issue Status History,
  Issue Resolution
- **Requirement References:** FR-ADM-006,
  DR-RET-002, DR-AUD-002
- **User Story References:** US-ADM-021
- **Related Business Rules:** BR-GLB-026,
  BR-GLB-027

**Conditions**

Required issue history includes applicable:

- Original issue information.
- Originating actor.
- Creation timestamp.
- Classification changes.
- Priority changes.
- Assignment changes.
- Lifecycle transitions.
- Resolution information.
- Closure information.
- Reopening information.
- Historical affected resource associations.

Historical information must remain distinguishable
from current effective issue information.

**Exceptions**

Approved privacy correction and retention
procedures may modify or remove information
where explicitly permitted.

**Violation Handling**

Prevent ordinary operations from erasing
required issue history.

**Verification Criteria**

- Previous issue assignments remain identifiable.
- Previous lifecycle states remain traceable.
- Reopening preserves previous resolutions.
- Archived affected resources remain historically
  identifiable.

### BR-ADM-059 - Administrative Issue Access and Retention

**Rule Statement**

Administrative issues and their historical
information must remain subject to applicable
authorisation, confidentiality and retention
policies.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Administrative Issue,
  Issue History, User
- **Requirement References:** FR-ADM-006,
  FR-IAM-009, DR-RET-003
- **User Story References:** US-ADM-017,
  US-ADM-019, US-ADM-021
- **Related Business Rules:** BR-ADM-004,
  BR-GLB-032, BR-GLB-035

**Conditions**

- Issue retrieval requires applicable permissions.
- Confidential investigation information must
  remain appropriately restricted.
- Assignment does not independently establish
  unrestricted operational access.
- Historical issue information must follow
  approved retention requirements.
- Closed issues must not be automatically
  deleted solely because they are closed.

**Exceptions**

Explicitly authorised legal disclosure and
retention procedures may establish additional
information handling requirements.

**Violation Handling**

Deny unauthorised issue retrieval or disposal.

**Verification Criteria**

- Authorised users can retrieve permitted
  issue history.
- Unauthorised users cannot retrieve confidential
  investigations.
- Closed issues remain retained where required.
- Premature disposal is prevented.

## 10. Administrative Operational Consistency

### BR-ADM-060 - Administrative Operation Atomicity

**Rule Statement**

Administrative operations affecting multiple
dependent business records must complete
atomically wherever partial completion would
establish an inconsistent administrative
outcome.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency,
  Platform Permission Assignment,
  Administrative Activity
- **Requirement References:** NFR-REL-001,
  FR-ADM-005
- **User Story References:** US-ADM-002,
  US-ADM-003, US-ADM-005, US-ADM-006,
  US-ADM-008, US-ADM-009, US-ADM-013
- **Related Business Rules:** BR-GLB-021,
  BR-ADM-031

**Conditions**

Applicable atomic business operations include:

- Agency suspension and required activity
  recording.
- Agency reactivation and required activity
  recording.
- User suspension and required activity
  recording.
- User reactivation and required activity
  recording.
- Permission assignment and required activity
  recording.
- Permission revocation and required activity
  recording.

Effective access restrictions must become
authoritative with the corresponding state
change.

Where separate session cleanup or external
notification operations are required, their
failure must not permit bypass of the
effective restriction.

Failed operation security records may require
independent recording.

**Exceptions**

Independent external delivery and operational
cleanup activities may occur separately
where they do not compromise the effective
business outcome.

**Violation Handling**

Prevent incomplete administrative changes
from becoming effective.

**Verification Criteria**

- Failed mandatory activity recording prevents
  the corresponding unaudited state change.
- Failed administrative changes do not establish
  misleading success records.
- Effective access restrictions cannot be
  bypassed through delayed cleanup.

### BR-ADM-061 - Concurrent Administrative Operation Consistency

**Rule Statement**

Concurrent administrative operations must
preserve applicable account, permission,
lifecycle and administrative continuity
constraints.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency,
  Platform Permission Assignment,
  Administrative Activity
- **Requirement References:** NFR-REL-002
- **User Story References:** US-ADM-002,
  US-ADM-003, US-ADM-005, US-ADM-006,
  US-ADM-008, US-ADM-009
- **Related Business Rules:** BR-GLB-022,
  BR-ADM-011

**Conditions**

Consistency must be preserved during concurrent:

- Agency suspension and reactivation.
- User suspension and reactivation.
- Equivalent permission assignments.
- Administrative permission revocations.
- Administrator suspension and permission
  assignment.
- Administrative access revocation and
  protected operations.

Where Post-MVP functionality is implemented,
consistency must also be preserved during
concurrent configuration changes, issue
assignments and issue lifecycle transitions.

**Exceptions**

None.

**Violation Handling**

Reject or safely resolve conflicting operations
without establishing invalid effective states.

**Verification Criteria**

- Concurrent administrative changes preserve
  valid account states.
- Duplicate active permission assignments are
  prevented.
- Concurrent administrator removal cannot
  eliminate the required recovery path.
- Conflicting administrative operations remain
  historically attributable.

### BR-ADM-062 - Duplicate Administrative Operation Prevention

**Rule Statement**

Repeated execution of the same identifiable
administrative operation must not establish
duplicate unintended business consequences.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** Administrative Operation,
  User, Agency, Platform Permission Assignment
- **Requirement References:** NFR-REL-003
- **User Story References:** US-ADM-002,
  US-ADM-003, US-ADM-005, US-ADM-006,
  US-ADM-008, US-ADM-009
- **Related Business Rules:** BR-GLB-023

**Conditions**

- Repeated requests for the same logical
  operation must receive consistent treatment.
- Equivalent active permission assignments
  must not be duplicated.
- Repeated suspension must not establish
  additional effective suspension transitions.
- Repeated reactivation must not establish
  additional effective reactivation transitions.
- Conflicting reuse of an operation identity
  must be rejected.

Distinct legitimate administrative attempts
may establish separate attempt or security
activity records.

**Exceptions**

Separate administrative operations concerning
the same resource may remain independently
recordable.

**Violation Handling**

Return the existing logical operation result
or reject conflicting operation identity reuse.

**Verification Criteria**

- Retried suspension does not duplicate
  effective suspension transitions.
- Retried permission assignment does not
  establish duplicate active grants.
- Distinct legitimate administrative actions
  remain independently attributable.

### BR-ADM-063 - Administrative Access Revocation Consistency

**Rule Statement**

Administrative account restrictions and
permission revocations must become effective
for subsequent protected operations once
the applicable administrative change becomes
effective.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency,
  Authenticated Session, Platform Permission
- **Requirement References:** FR-ADM-001,
  FR-ADM-002, FR-ADM-003, NFR-SEC-007
- **User Story References:** US-ADM-002,
  US-ADM-005, US-ADM-009
- **Related Business Rules:** BR-GLB-012,
  BR-IAM-040

**Conditions**

Effective access evaluation must account for:

- Current user account status.
- Current agency account status.
- Current platform permissions.
- Current agency permissions.
- Applicable stakeholder relationships.
- Applicable resource-level restrictions.

Previously established sessions or cached
permission information must not override
effective administrative restrictions.

**Exceptions**

Explicitly authorised recovery and preservation
operations may follow separately defined
access policies.

**Violation Handling**

Deny operations requiring access that has
ceased to be effective.

**Verification Criteria**

- Revoked administrators cannot continue
  exercising revoked permissions.
- Suspended users cannot continue protected
  operations.
- Suspended agency restrictions remain effective.
- Unrelated valid access scopes remain
  independently usable.

### BR-ADM-064 - Administrative Business Rule Enforcement

**Rule Statement**

Platform administrative authority must not
independently permit violations of mandatory
EstateCore business rules.

**Attributes**

- **Category:** Constraint
- **Enforcement:** Mandatory
- **Release:** MVP
- **Applicable Entities:** User, Agency,
  Operational Resource, Administrative Operation
- **Requirement References:** FR-ADM-003,
  NFR-SEC-003, DR-INT-004
- **User Story References:** US-ADM-010
- **Related Business Rules:** BR-GLB-011,
  BR-GLB-039

**Conditions**

Administrative authority must not independently
permit:

- Cross-agency operational relationships.
- Overlapping prohibited tenancy periods.
- Invalid financial transaction allocations.
- Unauthorised financial record modification.
- Invalid maintenance lifecycle transitions.
- Unauthorised communication disclosure.
- Untraceable audit record modification.
- Unsupported regulatory compliance conclusions.

Administrative corrective operations must
satisfy applicable domain business rules.

**Exceptions**

Explicitly approved business rule exceptions
may be exercised only where their defined
eligibility, authority and accountability
conditions are satisfied.

Mandatory non-waivable constraints remain
enforceable.

**Violation Handling**

Reject administrative operations violating
applicable mandatory business rules.

**Verification Criteria**

- Administrative privileges do not bypass
  organisational isolation.
- Administrative privileges do not bypass
  financial integrity constraints.
- Administrative privileges do not bypass
  required lifecycle validation.
- Approved exceptions remain attributable.

## 11. Administrative Access Policies

### 11.1 Administrative Scope Classification

| Scope       | Description                                                           |
|-------------|-----------------------------------------------------------------------|
| Platform    | Administrative responsibilities affecting EstateCore as a platform.   |
| Agency      | Administrative responsibilities restricted to an individual agency.   |
| Operational | Responsibilities concerning specific operational resources.           |
| Personal    | Responsibilities concerning a user's own account and information.     |
| Recovery    | Explicitly authorised exceptional administrative recovery operations. |

Administrative scopes must remain independently
established and evaluated.

Possession of one scope must not independently
establish another scope.

### 11.2 Proposed Platform Permission Catalogue

| Permission                    | Purpose                                                   | Release  |
|-------------------------------|-----------------------------------------------------------|----------|
| Agency Account View           | Retrieve permitted agency administrative information.     | MVP      |
| Agency Account Suspend        | Suspend eligible agency accounts.                         | MVP      |
| Agency Account Reactivate     | Reactivate eligible agency accounts.                      | MVP      |
| User Account View             | Retrieve permitted user administrative information.       | MVP      |
| User Account Suspend          | Suspend eligible user accounts.                           | MVP      |
| User Account Reactivate       | Reactivate eligible user accounts.                        | MVP      |
| Platform Permission View      | Retrieve permitted platform permission information.       | MVP      |
| Platform Permission Assign    | Establish authorised platform permission assignments.     | MVP      |
| Platform Permission Revoke    | Revoke eligible platform permission assignments.          | MVP      |
| Administrative Activity View  | Retrieve permitted administrative activity information.   | MVP      |
| Security Activity View        | Retrieve permitted security-related activity information. | MVP      |
| Platform Configuration View   | Retrieve permitted platform configuration information.    | Post-MVP |
| Platform Configuration Modify | Modify eligible platform configuration settings.          | Post-MVP |
| Administrative Issue Create   | Establish administrative issues.                          | Post-MVP |
| Administrative Issue View     | Retrieve permitted administrative issues.                 | Post-MVP |
| Administrative Issue Modify   | Modify permitted administrative issue information.        | Post-MVP |
| Administrative Issue Assign   | Establish or modify issue responsibility.                 | Post-MVP |
| Administrative Issue Resolve  | Resolve eligible administrative issues.                   | Post-MVP |
| Administrative Issue Close    | Close eligible administrative issues.                     | Post-MVP |
| Administrative Issue Reopen   | Reopen eligible administrative issues.                    | Post-MVP |

This catalogue represents conceptual business
permissions rather than final application
permission identifiers.

Permission grouping, role composition and
delegation relationships must be established
during security design.

### 11.3 Administrative Scope Matrix

| Capability                                       | Platform Administrator | Agency Administrator    | Property Manager           | External Stakeholder     |
|--------------------------------------------------|------------------------|-------------------------|----------------------------|--------------------------|
| View registered agency accounts platform-wide    | With permission        | No                      | No                         | No                       |
| Suspend an agency account                        | With permission        | No                      | No                         | No                       |
| Reactivate an agency account                     | With permission        | No                      | No                         | No                       |
| View registered user accounts platform-wide      | With permission        | No                      | No                         | No                       |
| Suspend a global user account                    | With permission        | No                      | No                         | No                       |
| Reactivate a global user account                 | With permission        | No                      | No                         | No                       |
| Manage platform permissions                      | With permission        | No                      | No                         | No                       |
| Manage agency staff memberships                  | Not automatically      | Within own agency       | With applicable permission | No                       |
| Retrieve platform activity records               | With permission        | No                      | No                         | No                       |
| Retrieve confidential agency operational records | Not automatically      | Within authorised scope | Within authorised scope    | Within stakeholder scope |
| Modify platform configuration                    | With permission        | No                      | No                         | No                       |
| Manage administrative issues                     | With permission        | No                      | No                         | No                       |

This matrix does not replace the complete
application security permission matrix.

### 11.4 Account Restriction Scope

| Administrative Operation            | Restriction Scope                    | Unrelated Agency Access                    | Global User Account |
|-------------------------------------|--------------------------------------|--------------------------------------------|---------------------|
| Agency suspension                   | Affected agency                      | Unaffected                                 | Unchanged           |
| User suspension                     | All protected user access            | Restricted for affected user               | Suspended           |
| Agency membership removal           | Affected membership-derived access   | Unaffected                                 | Unchanged           |
| Platform permission revocation      | Affected platform permission grant   | Unaffected                                 | Unchanged           |
| Stakeholder association termination | Affected relationship-derived access | Unaffected unless independently restricted | Unchanged           |

Multiple independent restrictions may apply
simultaneously.

Removing one restriction does not independently
remove another effective restriction.

### 11.5 Effective Access Evaluation

Protected administrative access requires all
applicable conditions to be satisfied:

    Effective Administrative Access =
        Eligible User Account
        AND Valid Authentication
        AND Effective Administrative Permission
        AND Permitted Administrative Scope
        AND Applicable Resource Eligibility
        AND Applicable Business Rule Compliance

Protected agency operational access additionally
requires an eligible agency account and the
applicable organisational or stakeholder
relationship.

## 12. Administrative Lifecycle Specifications

### 12.1 Agency Account Lifecycle

The proposed administrative agency account
states are:

| State     | Description                                                                 |
|-----------|-----------------------------------------------------------------------------|
| Active    | The agency is eligible for ordinary authorised operational access.          |
| Suspended | Ordinary protected access within the agency is administratively restricted. |

Permitted administrative transitions:

| Current State | Operation                      | Resulting State | Preconditions                                          | Business Rule References |
|---------------|--------------------------------|-----------------|--------------------------------------------------------|--------------------------|
| Active        | Suspend agency                 | Suspended       | Authorised operation and valid reason                  | BR-ADM-014, BR-ADM-015   |
| Suspended     | Reactivate agency              | Active          | Authorised operation and valid reactivation conditions | BR-ADM-020, BR-ADM-021   |
| Suspended     | Repeat equivalent suspension   | Suspended       | Defined duplicate-operation treatment                  | BR-ADM-062               |
| Active        | Repeat equivalent reactivation | Active          | Defined duplicate-operation treatment                  | BR-ADM-062               |

Agency registration and any additional agency
lifecycle states remain governed by the
Agency and Organisation Management specification.

### 12.2 User Account Administrative Lifecycle

User account administration must remain
consistent with the identity management
account lifecycle.

| Current State        | Operation                    | Resulting State      | Preconditions                                        |
|----------------------|------------------------------|----------------------|------------------------------------------------------|
| Pending Verification | Suspend user                 | Suspended            | Authorised suspension and valid reason               |
| Active               | Suspend user                 | Suspended            | Authorised suspension and valid reason               |
| Suspended            | Reactivate verified user     | Active               | Reactivation eligibility and effective verification  |
| Suspended            | Reactivate unverified user   | Pending Verification | Reactivation eligibility and incomplete verification |
| Suspended            | Repeat equivalent suspension | Suspended            | Defined duplicate-operation treatment                |

Account suspension and identity verification
must remain independently distinguishable.

Reactivation must not falsely establish
completed identity verification.

### 12.3 Platform Permission Assignment Lifecycle

| Current State | Operation                    | Resulting State | Preconditions                                       |
|---------------|------------------------------|-----------------|-----------------------------------------------------|
| None          | Assign permission            | Effective       | Eligible user and authorised delegation             |
| Effective     | Repeat equivalent assignment | Effective       | Defined duplicate-operation treatment               |
| Effective     | Revoke permission            | Revoked         | Authorised revocation and administrative continuity |
| Revoked       | Repeat equivalent revocation | Revoked         | Defined duplicate-operation treatment               |

A revoked historical assignment must not
be silently restored.

A subsequent authorised grant may establish
a new independently attributable assignment.

An effective assignment does not independently
guarantee exercisable access where the user
account is suspended or another applicable
restriction exists.

### 12.4 Administrative Issue Lifecycle

| Current State       | Operation           | Resulting State     | Preconditions                                          |
|---------------------|---------------------|---------------------|--------------------------------------------------------|
| None                | Create issue        | Open                | Valid issue information and authorised creation        |
| Open                | Begin investigation | Under Investigation | Authorised investigation and eligible responsibility   |
| Under Investigation | Resolve issue       | Resolved            | Valid resolution information and authorised resolution |
| Resolved            | Close issue         | Closed              | Applicable closure conditions satisfied                |
| Resolved            | Reopen issue        | Under Investigation | Authorised reopening and valid reason                  |
| Closed              | Reopen issue        | Under Investigation | Authorised reopening and valid reason                  |

Assignment, categorisation and prioritisation
operations do not independently establish
issue lifecycle transitions.

Unsupported transitions must be rejected.

### 12.5 Lifecycle Independence

The following concepts must remain independently
represented:

- Agency account status.
- User account status.
- User identity verification status.
- Agency membership status.
- Stakeholder relationship eligibility.
- Platform permission assignment status.
- Administrative issue status.
- Administrative activity outcome.

The following consequences must not be inferred:

- Agency suspension does not suspend every
  associated global user account.
- User suspension does not terminate agency
  membership.
- Permission revocation does not suspend the
  associated user account.
- Issue resolution does not reactivate an
  affected account.
- Account reactivation does not restore
  previously revoked permissions.
- Administrative activity success does not
  establish unrelated operational success.

## 13. Administrative Activity Policies

### 13.1 Proposed Activity Event Catalogue

| Event                                         | Classification | Recording Requirement            |
|-----------------------------------------------|----------------|----------------------------------|
| Initial administrator provisioned             | Administrative | Mandatory                        |
| Platform permission assigned                  | Administrative | Mandatory                        |
| Platform permission revoked                   | Administrative | Mandatory                        |
| Agency suspended                              | Administrative | Mandatory                        |
| Agency reactivated                            | Administrative | Mandatory                        |
| User suspended                                | Administrative | Mandatory                        |
| User reactivated                              | Administrative | Mandatory                        |
| Administrative recovery performed             | Administrative | Mandatory                        |
| Unauthorised administrative access attempted  | Security       | Mandatory                        |
| Administrative privilege escalation attempted | Security       | Mandatory                        |
| Authentication failure                        | Security       | Applicable security event policy |
| Security-related session revocation           | Security       | Applicable security event policy |
| Administrative information retrieved          | Administrative | Applicable audit coverage policy |
| Platform configuration modified               | Administrative | Mandatory where implemented      |
| Administrative issue created                  | Administrative | Mandatory where implemented      |
| Administrative issue reassigned               | Administrative | Mandatory where implemented      |
| Administrative issue resolved                 | Administrative | Mandatory where implemented      |
| Administrative issue closed                   | Administrative | Mandatory where implemented      |
| Administrative issue reopened                 | Administrative | Mandatory where implemented      |

The final activity catalogue must establish
which successful, failed and rejected
operations require recording.

### 13.2 Administrative Audit Information

A conceptual administrative activity record
may contain:

| Information            | Purpose                                                |
|------------------------|--------------------------------------------------------|
| Activity Identifier    | Stable activity identification.                        |
| Actor Type             | Distinguishes user, system and unknown actors.         |
| Actor Identifier       | Identifies the responsible actor where known.          |
| Action                 | Identifies the administrative operation.               |
| Resource Type          | Identifies the affected resource classification.       |
| Resource Identifier    | Identifies the affected resource where applicable.     |
| Agency Context         | Identifies the applicable organisational context.      |
| Occurred At            | Records the authoritative occurrence timestamp.        |
| Outcome                | Identifies the observable operation outcome.           |
| Reason                 | Retains the applicable administrative justification.   |
| Previous Values        | Retains permitted previous information.                |
| Resulting Values       | Retains permitted resulting information.               |
| Correlation Identifier | Associates related operation and activity information. |

This table defines conceptual business
information rather than a final database
schema.

### 13.3 Administrative Audit and Application Logging

Administrative audit records and application
logs serve different purposes.

| Information Type            | Primary Purpose                                         |
|-----------------------------|---------------------------------------------------------|
| Administrative Audit Record | Business accountability and administrative history.     |
| Security Activity Record    | Security monitoring and investigation.                  |
| Application Log             | Technical diagnostics and operational troubleshooting.  |
| Administrative Issue        | Coordination and resolution of administrative concerns. |

Application logs must not be treated as
an automatic substitute for required
administrative audit records.

An administrative issue may reference
relevant activity information without
replacing the original activity records.

### 13.4 Historical Actor Attribution

Changes to a user's name, account status,
permissions or organisational relationships
must not silently alter the identity of
the original administrative actor.

Historical attribution must remain sufficient
for accountability while respecting applicable
privacy and retention requirements.

### 13.5 Administrative Activity Ordering

The proposed activity ordering convention is:

1. Authoritative occurrence timestamp.
2. Stable unique activity identifier.

Equal timestamps must not establish unstable
retrieval ordering.

Chronological ordering alone does not establish
causal relationships between separate
administrative operations.

## 14. Administrative Continuity and Suspension Policies

### 14.1 Administrative Continuity Derivation

The proposed ordinary-operation continuity
condition is:

    Eligible Recovery Administrators >= 1

An eligible recovery administrator must
possess:

- An eligible user account.
- Required effective administrative permissions.
- Applicable administrative recovery authority.

The number of administrative role assignments
alone must not determine administrative
continuity.

Example:

| Administrator   | Account Status | Recovery Authority | Eligible |
|-----------------|----------------|--------------------|----------|
| Administrator A | Active         | Yes                | Yes      |
| Administrator B | Suspended      | Yes                | No       |
| Administrator C | Active         | No                 | No       |

    Eligible Recovery Administrators = 1

An ordinary operation removing Administrator A's
essential recovery authority must therefore
be rejected.

### 14.2 Agency Administrative Continuity

Platform-level administrative continuity and
agency-level administrative continuity must
remain independently evaluated.

User suspension may affect an agency's
ability to administer its own environment.

The applicable agency administrator
continuity policy must determine whether:

- Suspension must be rejected.
- An eligible replacement administrator
  must first be established.
- An authorised agency recovery procedure
  must be invoked.

A legitimate security containment operation
must not be prevented indefinitely solely
because an affected user is an agency's
last administrator.

An approved recovery path must exist for
such circumstances.

### 14.3 Suspension Processing Policy

Agency suspension must distinguish ordinary
interactive access from authorised automated
business operations.

The following represents a proposed policy
requiring confirmation:

| Operation                             | Proposed Treatment During Agency Suspension                 |
|---------------------------------------|-------------------------------------------------------------|
| Ordinary agency operational access    | Restricted                                                  |
| Ordinary external stakeholder access  | Restricted                                                  |
| Platform account administration       | Permitted with applicable authority                         |
| Security monitoring                   | Continues                                                   |
| Required audit recording              | Continues                                                   |
| Required backup operations            | Continues                                                   |
| Existing tenancy obligations          | Preserved                                                   |
| Rental charge generation              | Requires explicit processing policy                         |
| Existing maintenance obligations      | Preserved                                                   |
| Optional operational notifications    | Restricted or suppressed according to recipient eligibility |
| Deadline evaluation                   | Requires explicit processing policy                         |
| Approved data preservation operations | Permitted with applicable authority                         |

Suspension must not be treated as automatic
cancellation of contractual, financial or
regulatory obligations.

### 14.4 Suspension and Reactivation Accountability

Each successful suspension and reactivation
must retain its own attributable administrative
activity.

Example:

| Event              | Previous State | Resulting State | Reason                                       |
|--------------------|----------------|-----------------|----------------------------------------------|
| Agency suspended   | Active         | Suspended       | Administrative security concern              |
| Agency reactivated | Suspended      | Active          | Concern investigated and restriction removed |

Reactivation must not erase the previous
suspension event or its historical reason.

### 14.5 Administrative Notification Independence

Where administrative notifications are
supported:

- Notification recipients must be authorised.
- Notification content must respect
  confidentiality restrictions.
- Failed administrative operations must not
  generate misleading success notifications.
- Optional notification delivery failure must
  not reverse a valid administrative state
  change.
- Confidential suspension reasons must not
  be unnecessarily disclosed.

Administrative notification functionality
remains subject to the Communication and
Notifications business rules.

## 15. Requirement Traceability

### 15.1 Functional Requirement Traceability

| Requirement | Business Rule References                                                                                                           |
|-------------|------------------------------------------------------------------------------------------------------------------------------------|
| FR-ADM-001  | BR-ADM-013–021, BR-ADM-063                                                                                                         |
| FR-ADM-002  | BR-ADM-011, BR-ADM-022–030, BR-ADM-063                                                                                             |
| FR-ADM-003  | BR-ADM-001–012, BR-ADM-063, BR-ADM-064                                                                                             |
| FR-ADM-004  | BR-ADM-040–046                                                                                                                     |
| FR-ADM-005  | BR-ADM-015, BR-ADM-020, BR-ADM-024, BR-ADM-029, BR-ADM-031–039, BR-ADM-045, BR-ADM-060                                             |
| FR-ADM-006  | BR-ADM-047–059                                                                                                                     |
| FR-AGY-003  | BR-ADM-043                                                                                                                         |
| FR-AGY-009  | BR-ADM-002, BR-ADM-004, BR-ADM-016, BR-ADM-017, BR-ADM-028, BR-ADM-043                                                             |
| FR-IAM-002  | BR-ADM-025                                                                                                                         |
| FR-IAM-007  | BR-ADM-001, BR-ADM-002                                                                                                             |
| FR-IAM-009  | BR-ADM-004, BR-ADM-013, BR-ADM-016, BR-ADM-017, BR-ADM-021, BR-ADM-022, BR-ADM-025, BR-ADM-030, BR-ADM-037, BR-ADM-049, BR-ADM-059 |

### 15.2 Cross-Cutting Requirement Traceability

| Requirement | Business Rule References                                                                                                   |
|-------------|----------------------------------------------------------------------------------------------------------------------------|
| NFR-SEC-003 | BR-ADM-001, BR-ADM-003, BR-ADM-005–007, BR-ADM-009, BR-ADM-010, BR-ADM-012, BR-ADM-037, BR-ADM-041, BR-ADM-044, BR-ADM-064 |
| NFR-SEC-004 | BR-ADM-004, BR-ADM-044                                                                                                     |
| NFR-SEC-007 | BR-ADM-010, BR-ADM-026, BR-ADM-030, BR-ADM-063                                                                             |
| NFR-SEC-008 | BR-ADM-032, BR-ADM-035, BR-ADM-036                                                                                         |
| NFR-SEC-009 | BR-ADM-005, BR-ADM-012, BR-ADM-035, BR-ADM-041, BR-ADM-044                                                                 |
| NFR-PRV-001 | BR-ADM-035                                                                                                                 |
| NFR-PRV-002 | BR-ADM-013, BR-ADM-022                                                                                                     |
| NFR-PRV-005 | BR-ADM-039                                                                                                                 |
| NFR-PER-004 | BR-ADM-038                                                                                                                 |
| NFR-REL-001 | BR-ADM-034, BR-ADM-046, BR-ADM-060                                                                                         |
| NFR-REL-002 | BR-ADM-011, BR-ADM-046, BR-ADM-061                                                                                         |
| NFR-REL-003 | BR-ADM-008, BR-ADM-062                                                                                                     |
| NFR-REL-005 | BR-ADM-034                                                                                                                 |
| DR-INT-002  | BR-ADM-049                                                                                                                 |
| DR-INT-003  | BR-ADM-008                                                                                                                 |
| DR-INT-004  | BR-ADM-019, BR-ADM-053, BR-ADM-057, BR-ADM-064                                                                             |
| DR-STO-004  | BR-ADM-038                                                                                                                 |
| DR-VAL-001  | BR-ADM-048                                                                                                                 |
| DR-VAL-002  | BR-ADM-042                                                                                                                 |
| DR-VAL-003  | BR-ADM-042, BR-ADM-048                                                                                                     |
| DR-VAL-004  | BR-ADM-042                                                                                                                 |
| DR-RET-001  | BR-ADM-039                                                                                                                 |
| DR-RET-002  | BR-ADM-018, BR-ADM-027, BR-ADM-036, BR-ADM-058                                                                             |
| DR-RET-003  | BR-ADM-039, BR-ADM-059                                                                                                     |
| DR-AUD-001  | BR-ADM-031, BR-ADM-033                                                                                                     |
| DR-AUD-002  | BR-ADM-015, BR-ADM-024, BR-ADM-031, BR-ADM-033, BR-ADM-045, BR-ADM-053, BR-ADM-055, BR-ADM-056, BR-ADM-058                 |

### 15.3 User Story Traceability

| User Story | Principal Business Rule References                                     |
|------------|------------------------------------------------------------------------|
| US-ADM-001 | BR-ADM-004, BR-ADM-013                                                 |
| US-ADM-002 | BR-ADM-014–019, BR-ADM-060–063                                         |
| US-ADM-003 | BR-ADM-018, BR-ADM-020, BR-ADM-021, BR-ADM-060–062                     |
| US-ADM-004 | BR-ADM-004, BR-ADM-022                                                 |
| US-ADM-005 | BR-ADM-011, BR-ADM-012, BR-ADM-023–028, BR-ADM-060–063                 |
| US-ADM-006 | BR-ADM-026–027, BR-ADM-029–030, BR-ADM-060–062                         |
| US-ADM-007 | BR-ADM-001–003                                                         |
| US-ADM-008 | BR-ADM-005–009, BR-ADM-060–062                                         |
| US-ADM-009 | BR-ADM-010–012, BR-ADM-060–063                                         |
| US-ADM-010 | BR-ADM-001, BR-ADM-002, BR-ADM-004, BR-ADM-005, BR-ADM-009, BR-ADM-064 |
| US-ADM-011 | BR-ADM-040, BR-ADM-041                                                 |
| US-ADM-012 | BR-ADM-040–046                                                         |
| US-ADM-013 | BR-ADM-031, BR-ADM-033–035, BR-ADM-060                                 |
| US-ADM-014 | BR-ADM-032–035                                                         |
| US-ADM-015 | BR-ADM-033, BR-ADM-037, BR-ADM-038                                     |
| US-ADM-016 | BR-ADM-035–037, BR-ADM-039                                             |
| US-ADM-017 | BR-ADM-047–049, BR-ADM-059                                             |
| US-ADM-018 | BR-ADM-050, BR-ADM-051                                                 |
| US-ADM-019 | BR-ADM-052, BR-ADM-053, BR-ADM-059                                     |
| US-ADM-020 | BR-ADM-054–057                                                         |
| US-ADM-021 | BR-ADM-049, BR-ADM-053, BR-ADM-054, BR-ADM-056, BR-ADM-058, BR-ADM-059 |

Cross-domain business rules remain applicable
even where they are not repeated in this
traceability table.

## 16. Domain Dependencies

### 16.1 User and Access Management

Platform administration depends on:

- Global user identities.
- Account authentication.
- Account lifecycle management.
- Effective permission evaluation.
- Session management.
- Credential confidentiality.
- Effective access revocation.

User account administrative states must remain
consistent with the identity management
specification.

### 16.2 Agency and Organisation Management

Platform administration depends on:

- Valid agency accounts.
- Organisational ownership.
- Agency membership relationships.
- Agency administrative permissions.
- Agency administrative continuity.
- Organisational data isolation.

Agency account administration must not
duplicate ordinary agency management
responsibilities.

### 16.3 Property and Portfolio Management

Platform administrative restrictions may
affect access to:

- Properties.
- Rental units.
- Property ownership relationships.
- Property manager assignments.

Account suspension must not independently
modify property lifecycle states or
ownership relationships.

### 16.4 Tenancy Management

Platform administrative restrictions may
affect access to tenancy information.

Suspension must not independently:

- Terminate tenancies.
- Modify rental agreements.
- Remove tenant associations.
- Alter rental obligations.

### 16.5 Financial Management

Platform administration must preserve:

- Financial transaction integrity.
- Rental obligation history.
- Payment allocation consistency.
- Financial adjustment traceability.
- Applicable financial retention requirements.

Administrative authority must not bypass
financial business rules.

### 16.6 Maintenance and Contractor Management

Administrative restrictions may affect
contractor and agency staff access.

Suspension must not independently:

- Cancel maintenance requests.
- Complete work orders.
- Remove historical contractor assignments.
- Establish maintenance resolution.

Operational reassignment must follow the
Maintenance and Contractor Management
business rules.

### 16.7 Communication and Notifications

Communication functionality may provide
supported administrative notifications.

Administrative notification delivery must
remain independent of mandatory administrative
state changes unless explicitly required
by an applicable security operation.

### 16.8 Inspection and Compliance Management

Platform administration must preserve
inspection and compliance records and
their applicable historical information.

Administrative suspension must not
independently establish compliance,
extend deadlines or complete outstanding
obligations.

### 16.9 Reporting and Analytics

Platform administrative monitoring remains
distinguishable from ordinary agency
reporting functionality.

Platform-wide administrative reporting
must not independently expose confidential
agency operational information.

## 17. Release and Enforcement Considerations

### 17.1 Mandatory MVP Functionality

Mandatory MVP platform administration includes:

- Initial administrator provisioning.
- Independent platform administrative permissions.
- Administrative permission assignment.
- Administrative permission revocation.
- Administrative privilege escalation prevention.
- Administrative lockout prevention.
- Agency account retrieval.
- Agency account suspension and reactivation.
- User account retrieval.
- User account suspension and reactivation.
- Administrative activity recording.
- Security-related activity recording.
- Administrative activity retrieval.
- Administrative audit record protection.
- Administrative operational consistency.

### 17.2 Conditional MVP Rules

Controlled administrative recovery rules
apply when the approved recovery conditions
are satisfied.

The recovery procedure must be established
before the affected administrative continuity
requirements can be considered verified.

Conditional enforcement does not make
administrative continuity optional.

### 17.3 Post-MVP Functionality

Post-MVP platform administration includes:

- Platform configuration retrieval.
- Platform configuration modification.
- Configuration change accountability.
- Administrative issue creation.
- Administrative issue classification.
- Administrative issue prioritisation.
- Administrative issue assignment.
- Administrative issue lifecycle management.
- Administrative issue resolution.
- Administrative issue history retrieval.

Rules governing these capabilities become
enforceable whenever the corresponding
capabilities are implemented.

### 17.4 Administrative Capability Independence

Mandatory MVP administrative operations
must not depend on Post-MVP platform
configuration or administrative issue
management functionality.

Administrative activity recording must be
introduced alongside the operations that
require it.

It must not be deferred until implementation
of the administrative monitoring interface.

## 18. Unresolved Business Decisions

The following decisions require confirmation
before the affected business rules are
considered final.

| Identifier | Decision                                                 | Related Business Rules | Proposed Direction                                                                      | Status     |
|------------|----------------------------------------------------------|------------------------|-----------------------------------------------------------------------------------------|------------|
| BD-ADM-001 | Platform administrative role composition                 | BR-ADM-001, BR-ADM-003 | Explicit permission-based administrative responsibilities                               | Unresolved |
| BD-ADM-002 | Initial administrator provisioning procedure             | BR-ADM-005             | Controlled provisioning outside public registration                                     | Proposed   |
| BD-ADM-003 | Administrative delegation model                          | BR-ADM-006, BR-ADM-007 | Explicit delegation authority independent of permission possession                      | Proposed   |
| BD-ADM-004 | Administrative self-assignment policy                    | BR-ADM-009             | Prohibit ordinary self-assignment of additional privileges                              | Proposed   |
| BD-ADM-005 | Minimum administrative continuity                        | BR-ADM-011             | At least one eligible administrator with essential recovery authority                   | Proposed   |
| BD-ADM-006 | Emergency administrative recovery                        | BR-ADM-012             | Independently authorised and attributable recovery procedure                            | Unresolved |
| BD-ADM-007 | Agency administrator continuity during global suspension | BR-ADM-023, BR-ADM-028 | Require replacement or approved agency recovery procedure                               | Unresolved |
| BD-ADM-008 | Agency suspension reason classifications                 | BR-ADM-015             | Meaningful mandatory reason with optional supported classifications                     | Unresolved |
| BD-ADM-009 | User suspension reason classifications                   | BR-ADM-024             | Meaningful mandatory reason with optional supported classifications                     | Unresolved |
| BD-ADM-010 | Agency suspension processing policy                      | BR-ADM-016, BR-ADM-019 | Restrict ordinary access while preserving obligations                                   | Unresolved |
| BD-ADM-011 | Suspended agency rental charge generation                | BR-ADM-019             | Explicit continuation, deferral or reconciliation policy                                | Unresolved |
| BD-ADM-012 | Suspended agency deadline processing                     | BR-ADM-019             | Preserve authoritative deadlines and define automated processing eligibility            | Unresolved |
| BD-ADM-013 | Reactivation approval requirements                       | BR-ADM-020, BR-ADM-029 | Authorised reactivation with recorded reason                                            | Proposed   |
| BD-ADM-014 | Multiple simultaneous suspension reasons                 | BR-ADM-014, BR-ADM-023 | Determine whether independent restrictions require separate clearance                   | Unresolved |
| BD-ADM-015 | Administrative investigation access                      | BR-ADM-004             | Explicitly authorised and narrowly scoped access only                                   | Unresolved |
| BD-ADM-016 | Administrative read-operation auditing                   | BR-ADM-031             | Record designated sensitive administrative retrieval operations                         | Unresolved |
| BD-ADM-017 | Security event coverage                                  | BR-ADM-032             | Define supported security events and recording requirements                             | Unresolved |
| BD-ADM-018 | Administrative activity information structure            | BR-ADM-033             | Actor, action, resource, timestamp, outcome and applicable context                      | Proposed   |
| BD-ADM-019 | Administrative audit correction policy                   | BR-ADM-036             | Attributable corrective records rather than ordinary editing                            | Proposed   |
| BD-ADM-020 | Administrative activity retention periods                | BR-ADM-039             | Approved retention and disposal schedules                                               | Unresolved |
| BD-ADM-021 | Platform configuration catalogue                         | BR-ADM-040             | Explicitly supported business settings only                                             | Unresolved |
| BD-ADM-022 | Platform configuration precedence                        | BR-ADM-043             | Mandatory platform constraints, defaults and permitted agency overrides                 | Proposed   |
| BD-ADM-023 | Configuration effective change behaviour                 | BR-ADM-046             | Setting-specific application policy                                                     | Unresolved |
| BD-ADM-024 | Administrative issue classifications                     | BR-ADM-050             | Account, Access Control, Security, Operational, Data Integrity, Configuration and Other | Proposed   |
| BD-ADM-025 | Administrative issue priority classifications            | BR-ADM-051             | Low, Medium, High and Critical                                                          | Proposed   |
| BD-ADM-026 | Administrative issue assignment cardinality              | BR-ADM-053             | Zero or one active responsible administrator                                            | Proposed   |
| BD-ADM-027 | Administrative issue lifecycle                           | BR-ADM-054             | Open, Under Investigation, Resolved and Closed                                          | Proposed   |
| BD-ADM-028 | Administrative issue reopening policy                    | BR-ADM-056             | Authorised reopening with retained historical resolution                                | Proposed   |
| BD-ADM-029 | Administrative issue retention periods                   | BR-ADM-058, BR-ADM-059 | Approved issue-specific retention schedule                                              | Unresolved |
| BD-ADM-030 | Administrative operation retry semantics                 | BR-ADM-062             | Logical operation identity with consistent retry treatment                              | Proposed   |
| BD-ADM-031 | Concurrent administrative access revocation              | BR-ADM-061, BR-ADM-063 | Explicit effective-change and in-progress operation semantics                           | Unresolved |
| BD-ADM-032 | Administrative notification coverage                     | BR-ADM-031, BR-ADM-063 | Selected authorised account and permission events                                       | Unresolved |

Unresolved decisions must not be silently
resolved through implementation choices.

Decisions affecting approved requirements,
release scope or security policies must be
reviewed against the corresponding planning
specifications.

## 19. Verification Summary

### 19.1 Administrative Authorisation Verification

Verification must establish that:

- Only eligible users can perform platform
  administrative operations.
- Platform and agency permissions remain
  independently established.
- Administrative permissions remain appropriately
  restricted.
- Unauthorised permission delegation is prevented.
- Administrative privilege escalation is prevented.
- Platform administration does not automatically
  grant confidential agency operational access.
- Effective permission revocation prevents
  subsequent unauthorised operations.

### 19.2 Administrative Continuity Verification

Verification must establish that:

- Initial administrator provisioning remains
  controlled.
- Public registration cannot establish platform
  administrative permissions.
- Ordinary operations cannot eliminate the
  required administrative recovery path.
- Concurrent administrator removal operations
  preserve administrative continuity.
- Approved recovery operations remain
  independently authorised and attributable.

### 19.3 Agency Account Verification

Verification must establish that:

- Authorised administrators can retrieve
  permitted agency account information.
- Eligible agency accounts can be suspended.
- Suspension restricts the affected agency.
- Unrelated agencies remain unaffected.
- Global user account states remain unchanged.
- Operational records remain preserved.
- Suspension does not independently terminate
  operational obligations.
- Eligible suspended agencies can be reactivated.
- Reactivation restores only currently
  authorised access.

### 19.4 User Account Verification

Verification must establish that:

- Authorised administrators can retrieve
  permitted user account information.
- Eligible user accounts can be suspended.
- Suspension restricts protected access
  across all associated agencies.
- Existing authenticated sessions cannot
  bypass suspension.
- Historical user relationships remain retained.
- Unrelated user accounts remain unaffected.
- Password recovery cannot remove suspension.
- Reactivation respects identity verification.
- Revoked sessions and permissions remain revoked.

### 19.5 Administrative Activity Verification

Verification must establish that:

- Significant administrative operations establish
  required activity records.
- Designated security events remain recorded.
- Administrative activities remain attributable.
- Activity outcomes accurately represent
  observable business outcomes.
- Authentication secrets remain protected.
- Historical audit records cannot be ordinarily
  modified or deleted.
- Activity retrieval remains independently
  authorised.
- Retention and disposal follow approved
  policies.

### 19.6 Platform Configuration Verification

Where Post-MVP configuration functionality
is implemented, verification must establish
that:

- Supported configuration settings remain
  identifiable.
- Configuration retrieval and modification
  permissions remain distinguishable.
- Invalid configuration values are rejected.
- Configuration scope and precedence remain
  consistent.
- Mandatory security controls cannot be
  disabled.
- Successful configuration changes remain
  attributable.
- Concurrent changes preserve valid
  configuration information.

### 19.7 Administrative Issue Verification

Where Post-MVP issue management functionality
is implemented, verification must establish
that:

- Eligible administrators can create issues.
- Required issue information remains valid.
- Issue classifications and priorities remain
  supported.
- Affected resource associations remain
  consistent.
- Only eligible administrators receive
  active assignments.
- Lifecycle transitions remain valid.
- Resolution requires meaningful information.
- Reopening preserves previous resolution
  history.
- Issue resolution does not independently
  modify operational resource states.
- Historical issue information remains
  appropriately retained and protected.

### 19.8 Operational Consistency Verification

Verification must establish that:

- Failed administrative operations do not
  establish partial business changes.
- Required administrative activity recording
  remains consistent with effective changes.
- Concurrent operations preserve administrative
  continuity.
- Duplicate administrative requests do not
  establish duplicate unintended consequences.
- Administrative access revocation remains
  effective.
- Platform administrative authority does not
  bypass mandatory business rules.

### 19.9 Representative Business Scenarios

| Scenario                                                                                               | Expected Outcome                                                     |
|--------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| Ordinary user registers an account                                                                     | No platform administrative privileges are established.               |
| Agency administrator attempts to suspend another agency                                                | Operation is rejected.                                               |
| Platform administrator retrieves registered agencies                                                   | Only permitted administrative account information is returned.       |
| Platform administrator attempts to retrieve confidential tenant documents without applicable authority | Access is denied.                                                    |
| Administrator attempts to grant permissions outside their delegation scope                             | Operation is rejected.                                               |
| Equivalent platform permission assignment is submitted twice                                           | No duplicate effective assignment is established.                    |
| Final eligible recovery administrator attempts to revoke their essential permissions                   | Ordinary operation is rejected.                                      |
| Two administrators concurrently attempt to revoke the final eligible administrative permissions        | Administrative continuity is preserved.                              |
| Agency A is suspended                                                                                  | Ordinary access within Agency A is restricted.                       |
| User associated with Agency A and Agency B accesses Agency B after Agency A is suspended               | Eligible Agency B access remains available.                          |
| Agency containing active tenancies is suspended                                                        | Tenancy records and obligations remain preserved.                    |
| Suspended agency is reactivated                                                                        | Only currently eligible agency access is restored.                   |
| User associated with multiple agencies is suspended                                                    | Protected access is restricted across all associated agencies.       |
| Suspended user attempts password recovery                                                              | Suspension is not removed by recovery.                               |
| Suspended contractor possesses existing work orders                                                    | Work orders are not automatically cancelled.                         |
| User account is reactivated after permission revocation                                                | Revoked permissions remain revoked.                                  |
| Administrator attempts to modify their own historical activity record                                  | Ordinary modification is rejected.                                   |
| Administrative operation fails before completion                                                       | No misleading successful activity record is established.             |
| Required activity recording fails during account suspension                                            | The unaudited administrative state change does not become effective. |
| Administrator attempts to retrieve stored authentication secrets                                       | Access is denied.                                                    |
| Invalid platform configuration value is submitted                                                      | Previous valid configuration remains effective.                      |
| Administrator attempts to disable mandatory organisational isolation through configuration             | Operation is rejected.                                               |
| Administrative issue is assigned to a suspended administrator                                          | Assignment is rejected.                                              |
| Administrative issue is resolved without resolution information                                        | Operation is rejected.                                               |
| Resolved issue concerning a suspended account is closed                                                | Account suspension remains unchanged.                                |
| Closed administrative issue is reopened                                                                | Previous resolution history remains identifiable.                    |
| Administrator attempts to bypass financial integrity rules                                             | Operation is rejected.                                               |

## 20. Specification Maintenance

This document must be reviewed whenever changes
affect:

- Platform administrative responsibilities.
- Platform permission definitions.
- Administrative role composition.
- Administrative delegation policies.
- Initial administrator provisioning.
- Administrative recovery procedures.
- Agency account lifecycle rules.
- User account lifecycle rules.
- Account suspension policies.
- Account reactivation policies.
- Administrative activity recording.
- Security event recording.
- Administrative audit protection.
- Administrative retention requirements.
- Platform configuration policies.
- Administrative issue lifecycle rules.
- Cross-domain authorisation requirements.
- Relevant operational business rules.

Business rule identifiers must remain stable
throughout the specification lifecycle.

Changes must be evaluated for their impact on:

- System requirements.
- Epics, features and user stories.
- Related business rules.
- Domain models.
- Database constraints.
- Security permission matrices.
- Application interfaces.
- Administrative workflows.
- Operational monitoring.
- Automated verification scenarios.
- Historical administrative information.

Approved changes must remain traceable through
the applicable project change management process.
