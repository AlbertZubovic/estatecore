# Compliance Management Business Rules

[Business Rules Specification](README.md) | [Cross-Domain Business Rules](cross-domain.md) | [Functional Requirements](../requirements/functional/compliance-management.md) | [Epics, Features and User Stories](../user-stories/compliance-management.md)

## 1. Introduction

### 1.1 Purpose

This document defines the business rules governing
compliance management within EstateCore.

These rules establish the conditions under which
compliance documents, regulatory obligations,
supporting evidence, deadlines, reminders and
historical compliance information may be established,
managed and retrieved.

The specification ensures that compliance information
remains organisationally isolated, appropriately
authorised, historically traceable and operationally
consistent.

### 1.2 Scope

This specification covers:

- Compliance record identity.
- Compliance organisational ownership.
- Compliance resource associations.
- Compliance documentation management.
- Document classification.
- Document issue and expiry dates.
- Document validity classifications.
- Document replacement and supersession.
- Regulatory obligation establishment.
- Regulatory obligation applicability.
- Regulatory obligation responsibility.
- Regulatory obligation lifecycle management.
- Supporting compliance evidence.
- Obligation completion.
- Compliance deadlines.
- Recurring compliance obligations.
- Compliance reminders.
- Historical compliance preservation.
- Compliance information access.
- Compliance operation consistency.

EstateCore provides operational compliance tracking
and record management.

The following capabilities are outside the currently
defined compliance management scope:

- Automated legal advice.
- Automated regulatory certification.
- Independent document authenticity certification.
- Automatic determination of statutory compliance.
- Direct regulatory authority submissions.
- Automated jurisdiction-specific legal interpretation.

### 1.3 Associated Epic

- **Epic:** EP-CMP - Compliance Management
- **Release:** Post-MVP

### 1.4 Associated Personas

| Persona | Compliance Responsibilities                                                          |
|---------|--------------------------------------------------------------------------------------|
| PER-AGY | Oversees agency compliance operations, responsibilities and outstanding obligations. |
| PER-MGR | Manages property compliance documentation, obligations, evidence and deadlines.      |
| PER-OWN | Retrieves authorised compliance information concerning owned properties.             |
| PER-TEN | Retrieves applicable compliance information concerning associated tenancies.         |
| PER-CON | Provides relevant supporting information through authorised maintenance workflows.   |

Persona association does not independently establish
compliance management permissions.

### 1.5 Related Specifications

- [Cross-Domain Business Rules](cross-domain.md)
- [Agency and Organisation Management](agency-management.md)
- [User and Access Management](user-access-management.md)
- [Property and Portfolio Management](property-management.md)
- [Tenancy Management](tenancy-management.md)
- [Maintenance and Contractor Management](maintenance-management.md)
- [Communication and Notifications](communication-notifications.md)
- [Inspection Management](inspection-management.md)
- [Compliance Management Functional Requirements](../requirements/functional/compliance-management.md)
- [Compliance Management Epic and User Stories](../user-stories/compliance-management.md)

## 2. Business Rule Catalogue

| Identifier | Business Rule                                    | Category              | Enforcement | Release  |
|------------|--------------------------------------------------|-----------------------|-------------|----------|
| BR-CMP-001 | Stable Compliance Record Identity                | Structural Constraint | Mandatory   | Post-MVP |
| BR-CMP-002 | Compliance Organisational Ownership              | Structural Constraint | Mandatory   | Post-MVP |
| BR-CMP-003 | Compliance Resource Association                  | Structural Constraint | Mandatory   | Post-MVP |
| BR-CMP-004 | Compliance Management Authority                  | Authorisation         | Mandatory   | Post-MVP |
| BR-CMP-005 | Compliance Documentation Registration            | Operational           | Mandatory   | Post-MVP |
| BR-CMP-006 | Compliance Document Classification               | Structural Constraint | Mandatory   | Post-MVP |
| BR-CMP-007 | Compliance Document Metadata Validity            | Structural Constraint | Mandatory   | Post-MVP |
| BR-CMP-008 | Compliance Document Content Validity             | Structural Constraint | Mandatory   | Post-MVP |
| BR-CMP-009 | Compliance Document Issue Date Validity          | Temporal              | Mandatory   | Post-MVP |
| BR-CMP-010 | Compliance Document Expiry Date Validity         | Temporal              | Mandatory   | Post-MVP |
| BR-CMP-011 | Compliance Document Temporal Classification      | Derivation            | Mandatory   | Post-MVP |
| BR-CMP-012 | Compliance Document Lifecycle                    | Lifecycle             | Mandatory   | Post-MVP |
| BR-CMP-013 | Compliance Document Modification                 | Authorisation         | Mandatory   | Post-MVP |
| BR-CMP-014 | Compliance Document Replacement                  | Historical            | Mandatory   | Post-MVP |
| BR-CMP-015 | Compliance Document Withdrawal                   | Lifecycle             | Mandatory   | Post-MVP |
| BR-CMP-016 | Compliance Document Authenticity Independence    | Operational           | Mandatory   | Post-MVP |
| BR-CMP-017 | Compliance Document Access                       | Authorisation         | Mandatory   | Post-MVP |
| BR-CMP-018 | Regulatory Obligation Identity                   | Structural Constraint | Mandatory   | Post-MVP |
| BR-CMP-019 | Regulatory Obligation Establishment              | Operational           | Mandatory   | Post-MVP |
| BR-CMP-020 | Regulatory Obligation Classification             | Structural Constraint | Mandatory   | Post-MVP |
| BR-CMP-021 | Regulatory Obligation Source Attribution         | Historical            | Mandatory   | Post-MVP |
| BR-CMP-022 | Regulatory Obligation Applicability              | Operational           | Mandatory   | Post-MVP |
| BR-CMP-023 | Regulatory Obligation Responsibility             | Authorisation         | Mandatory   | Post-MVP |
| BR-CMP-024 | Regulatory Obligation Modification               | Operational           | Mandatory   | Post-MVP |
| BR-CMP-025 | Regulatory Obligation Lifecycle                  | Lifecycle             | Mandatory   | Post-MVP |
| BR-CMP-026 | Regulatory Obligation Cancellation               | Lifecycle             | Mandatory   | Post-MVP |
| BR-CMP-027 | Regulatory Obligation Reopening                  | Lifecycle             | Mandatory   | Post-MVP |
| BR-CMP-028 | Compliance Evidence Association                  | Structural Constraint | Mandatory   | Post-MVP |
| BR-CMP-029 | Compliance Evidence Suitability                  | Operational           | Mandatory   | Post-MVP |
| BR-CMP-030 | Compliance Evidence Temporal Eligibility         | Temporal              | Mandatory   | Post-MVP |
| BR-CMP-031 | Compliance Evidence Historical Preservation      | Historical            | Mandatory   | Post-MVP |
| BR-CMP-032 | Regulatory Obligation Completion Eligibility     | Lifecycle             | Mandatory   | Post-MVP |
| BR-CMP-033 | Regulatory Obligation Completion Accountability  | Historical            | Mandatory   | Post-MVP |
| BR-CMP-034 | Regulatory Compliance Determination Independence | Operational           | Mandatory   | Post-MVP |
| BR-CMP-035 | Compliance Deadline Validity                     | Temporal              | Conditional | Post-MVP |
| BR-CMP-036 | Compliance Deadline Modification                 | Historical            | Conditional | Post-MVP |
| BR-CMP-037 | Compliance Overdue Classification                | Derivation            | Conditional | Post-MVP |
| BR-CMP-038 | Historical Completion Timeliness                 | Derivation            | Conditional | Post-MVP |
| BR-CMP-039 | Recurring Obligation Independence                | Temporal              | Conditional | Post-MVP |
| BR-CMP-040 | Compliance Reminder Eligibility                  | Operational           | Conditional | Post-MVP |
| BR-CMP-041 | Compliance Reminder Recipient Eligibility        | Authorisation         | Conditional | Post-MVP |
| BR-CMP-042 | Compliance Reminder Schedule Consistency         | Temporal              | Conditional | Post-MVP |
| BR-CMP-043 | Duplicate Compliance Reminder Prevention         | Operational           | Conditional | Post-MVP |
| BR-CMP-044 | Compliance Reminder Delivery Independence        | Operational           | Conditional | Post-MVP |
| BR-CMP-045 | Cross-Domain Compliance Independence             | Operational           | Mandatory   | Post-MVP |
| BR-CMP-046 | Compliance History Preservation                  | Historical            | Mandatory   | Post-MVP |
| BR-CMP-047 | Historical Compliance Access                     | Authorisation         | Mandatory   | Post-MVP |
| BR-CMP-048 | Compliance Record Retention and Disposal         | Historical            | Mandatory   | Post-MVP |
| BR-CMP-049 | Compliance Administrative Accountability         | Historical            | Mandatory   | Post-MVP |
| BR-CMP-050 | Compliance Operation Atomicity                   | Operational           | Mandatory   | Post-MVP |
| BR-CMP-051 | Concurrent Compliance Operation Consistency      | Structural Constraint | Mandatory   | Post-MVP |
| BR-CMP-052 | Duplicate Compliance Operation Prevention        | Structural Constraint | Mandatory   | Post-MVP |

## 3. Compliance Identity and Organisational Scope

### BR-CMP-001 - Stable Compliance Record Identity

**Rule Statement**

Every compliance record must possess a stable and
unique identity throughout its lifecycle.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Regulatory Obligation, Compliance Evidence
- **Requirement References:** FR-CMP-001,
  FR-CMP-002, DR-INT-001
- **User Story References:** US-CMP-001,
  US-CMP-004
- **Related Business Rules:** BR-GLB-005

**Rationale**

Compliance information must remain identifiable
independently of document replacement, obligation
completion and historical changes.

**Conditions**

- Every compliance record must possess a unique
  identity.
- Ordinary modifications must preserve identity.
- Document replacement must not reuse the identity
  of the replaced document.
- Completed obligations must retain their original
  identities.
- Historical references must remain identifiable.

**Exceptions**

None.

**Violation Handling**

Reject duplicate or inconsistent record identities.

**Verification Criteria**

- Compliance records possess unique identities.
- Ordinary modifications preserve identity.
- Replacement documents receive distinct identities.

### BR-CMP-002 - Compliance Organisational Ownership

**Rule Statement**

Every agency-scoped compliance record must belong
to exactly one agency.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Agency, Compliance Document,
  Regulatory Obligation, Compliance Evidence
- **Requirement References:** FR-CMP-001,
  FR-CMP-002, FR-AGY-009, DR-ISO-001
- **User Story References:** US-CMP-001,
  US-CMP-004
- **Related Business Rules:** BR-GLB-001,
  BR-GLB-002, BR-GLB-003

**Conditions**

- Every agency-scoped compliance record must
  identify its owning agency.
- Associated operational resources must belong
  to the same agency.
- Compliance evidence must remain within the
  applicable organisational scope.
- Compliance records must not be transferred
  between agencies through ordinary modification.

**Exceptions**

Future platform-level reference catalogues may
contain shared regulatory classifications without
containing agency-specific compliance records.

**Violation Handling**

Reject cross-organisational compliance relationships.

**Verification Criteria**

- Compliance records belong to one agency.
- Cross-agency associations are rejected.
- Compliance collections remain organisationally
  isolated.

### BR-CMP-003 - Compliance Resource Association

**Rule Statement**

Compliance records must identify their applicable
organisational or operational resource scope.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Regulatory Obligation, Agency, Property,
  Rental Unit, Tenancy
- **Requirement References:** FR-CMP-001,
  FR-CMP-002, DR-INT-004
- **User Story References:** US-CMP-001,
  US-CMP-004
- **Related Business Rules:** BR-GLB-003,
  BR-GLB-006

**Conditions**

The proposed compliance scope classifications are:

| Scope       | Description                               |
|-------------|-------------------------------------------|
| Agency      | Applies to the agency as an organisation. |
| Property    | Applies to a particular property.         |
| Rental Unit | Applies to a particular rental unit.      |
| Tenancy     | Applies to a particular tenancy.          |

- Every record must identify its primary scope.
- Resource references must exist.
- Associated resources must remain organisationally
  consistent.
- Rental unit associations must identify the
  applicable property relationship.
- Tenancy associations must identify the
  applicable rental unit relationship.

A record must not be interpreted as applying to
every resource merely because it belongs to an
agency.

**Exceptions**

Agency-level records may omit property, rental
unit and tenancy associations.

**Violation Handling**

Reject missing or inconsistent resource associations.

**Verification Criteria**

- Agency-level compliance records can be created.
- Property-specific compliance records can be created.
- Unrelated rental unit associations are rejected.
- Cross-agency resource associations are rejected.

### BR-CMP-004 - Compliance Management Authority

**Rule Statement**

Compliance management operations may only be
performed by authenticated users possessing
applicable organisational and resource-level
authority.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** User, Agency Membership,
  Compliance Document, Regulatory Obligation
- **Requirement References:** FR-CMP-001,
  FR-CMP-002, FR-IAM-007, FR-IAM-009
- **User Story References:** US-CMP-001,
  US-CMP-004, US-CMP-005
- **Related Business Rules:** BR-GLB-009,
  BR-GLB-010

**Conditions**

Authorisation must evaluate:

- User account eligibility.
- Agency account eligibility.
- Effective agency membership.
- Applicable permissions.
- Applicable resource access.
- Requested compliance operation.

External stakeholder associations must not
independently establish compliance management
authority.

**Exceptions**

Explicitly authorised automated operations may
perform defined compliance activities under
approved service permissions.

**Violation Handling**

Reject unauthorised compliance operations.

**Verification Criteria**

- Authorised agency staff can manage compliance
  records.
- Unauthorised stakeholders cannot modify records.
- Cross-agency operations are rejected.
- Revoked permissions prevent further access.

## 4. Compliance Documentation Management

### BR-CMP-005 - Compliance Documentation Registration

**Rule Statement**

Compliance documentation may only be registered
through an authorised operation satisfying
applicable document registration requirements.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Document, User
- **Requirement References:** FR-CMP-001
- **User Story References:** US-CMP-001

**Conditions**

- The originating actor must possess registration
  authority.
- The document must identify its organisational
  scope.
- Applicable resource associations must be valid.
- Required metadata must be supplied.
- Supporting file content must satisfy applicable
  document handling requirements.
- Registration must establish attributable
  creation information.

**Exceptions**

Approved historical document imports may use
controlled registration procedures.

**Violation Handling**

Reject invalid or unauthorised document registration.

**Verification Criteria**

- Valid documents can be registered.
- Incomplete registrations are rejected.
- Registered documents retain originating actor
  information.

### BR-CMP-006 - Compliance Document Classification

**Rule Statement**

Every compliance document must possess a supported
document classification.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Document Classification
- **Requirement References:** FR-CMP-001
- **User Story References:** US-CMP-001,
  US-CMP-002

**Conditions**

The proposed document classifications are:

| Classification          | Description                                                    |
|-------------------------|----------------------------------------------------------------|
| Safety Certificate      | Documentation concerning a safety assessment or certification. |
| Inspection Report       | Documentation concerning an inspection or assessment.          |
| Maintenance Certificate | Documentation concerning completed maintenance or servicing.   |
| Insurance Document      | Documentation concerning insurance arrangements.               |
| Licence or Registration | Documentation concerning a licence or registration.            |
| Regulatory Notice       | Documentation concerning a regulatory communication.           |
| Compliance Assessment   | Documentation concerning an assessment of an obligation.       |
| Other                   | Other supported compliance documentation.                      |

Document classification must not independently
establish legal validity or regulatory acceptance.

**Exceptions**

Additional classifications may be introduced
through approved specification changes.

**Violation Handling**

Reject unsupported document classifications.

**Verification Criteria**

- Supported classifications can be assigned.
- Unsupported classifications are rejected.
- Classification does not establish legal validity.

### BR-CMP-007 - Compliance Document Metadata Validity

**Rule Statement**

Every compliance document must contain sufficient
valid metadata to identify its purpose, scope
and historical context.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document
- **Requirement References:** FR-CMP-001,
  DR-VAL-001, DR-VAL-003
- **User Story References:** US-CMP-001,
  US-CMP-002

**Conditions**

Required metadata must include:

- Document identity.
- Owning agency.
- Applicable resource scope.
- Meaningful document title.
- Document classification.
- Originating actor.
- Registration timestamp.
- Document lifecycle state.

Optional or classification-dependent metadata
may include:

- Issuing organisation.
- External document reference.
- Issue date.
- Effective commencement date.
- Expiry date.
- Description.
- Applicable jurisdiction.
- Related regulatory obligations.

Unknown information must remain distinguishable
from information that is not applicable.

**Exceptions**

Historical documents may contain explicitly
identified metadata limitations.

**Violation Handling**

Reject incomplete or invalid mandatory metadata.

**Verification Criteria**

- Complete valid metadata is accepted.
- Missing mandatory information is rejected.
- Unknown information is not represented as
  confirmed information.

### BR-CMP-008 - Compliance Document Content Validity

**Rule Statement**

Compliance document content must satisfy applicable
file handling, security and storage requirements.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Document
- **Requirement References:** FR-CMP-001,
  DR-STO-002, NFR-SEC-006
- **User Story References:** US-CMP-001

**Conditions**

Document content must satisfy approved:

- File type restrictions.
- File size restrictions.
- Content validation requirements.
- Security screening requirements.
- Storage integrity requirements.
- Access control requirements.

Successful file upload must not independently
establish document authenticity.

A document must not be represented as available
until its required content has been successfully
stored and associated.

**Exceptions**

Approved historical metadata-only records may
exist where the original content is unavailable,
provided that limitation is explicitly recorded.

**Violation Handling**

Reject invalid or unsafe document content.

**Verification Criteria**

- Supported documents can be uploaded.
- Unsupported or unsafe content is rejected.
- Failed uploads do not establish available
  documents.
- Missing historical content remains identifiable.

### BR-CMP-009 - Compliance Document Issue Date Validity

**Rule Statement**

Compliance document issue dates must accurately
represent the applicable document issuance
information.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document
- **Requirement References:** FR-CMP-001,
  DR-STO-004, DR-VAL-004
- **User Story References:** US-CMP-003
- **Related Business Rules:** BR-GLB-013,
  BR-GLB-014

**Conditions**

- Issue dates must use the approved business
  date representation.
- Issue dates must remain distinguishable from
  registration dates.
- A confirmed issue date must not ordinarily
  occur after the current business date.
- Unknown issue dates must remain explicitly
  distinguishable.
- Effective commencement dates may differ from
  issue dates.

**Exceptions**

Approved prospective document records may contain
future expected issuance information.

Expected issuance must not be represented as
confirmed issuance.

**Violation Handling**

Reject inconsistent or misleading issue date
information.

**Verification Criteria**

- Valid historical issue dates are accepted.
- Registration dates do not replace issue dates.
- Unsupported future confirmed issue dates are
  rejected.
- Unknown issue dates remain distinguishable.

### BR-CMP-010 - Compliance Document Expiry Date Validity

**Rule Statement**

Compliance document expiry information must possess
valid and consistently interpreted temporal
boundaries.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document
- **Requirement References:** FR-CMP-001,
  DR-STO-004, DR-VAL-004
- **User Story References:** US-CMP-003

**Conditions**

- Expiry dates must use the approved business
  date representation.
- Where both are known, expiry must not precede
  issue.
- Where an effective commencement date exists,
  expiry must not precede that date.
- Missing expiry information must remain
  distinguishable from confirmed non-expiring
  documentation.
- Expiry interpretation must follow the
  applicable document validity policy.

The proposed default convention treats a stated
expiry date as the final included business date.

Where half-open internal intervals are used:

    Exclusive End Date = Stated Expiry Date + 1 Day

This convention must not override an explicitly
different authoritative expiry interpretation.

**Exceptions**

Documents without applicable expiry dates may
be classified as non-expiring where supported
by their authoritative information.

**Violation Handling**

Reject invalid expiry information.

**Verification Criteria**

- Valid expiry dates are accepted.
- Expiry preceding issue is rejected.
- Unknown expiry remains distinguishable from
  non-expiring documentation.
- Expiry boundary interpretation remains
  consistent.

### BR-CMP-011 - Compliance Document Temporal Classification

**Rule Statement**

Compliance document temporal classifications must
be derived from authoritative effective dates
and expiry information.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document
- **Requirement References:** FR-CMP-001
- **User Story References:** US-CMP-002,
  US-CMP-003
- **Related Business Rules:** BR-GLB-036,
  BR-GLB-037, BR-GLB-038

**Conditions**

The proposed temporal classifications are:

| Classification         | Description                                                             |
|------------------------|-------------------------------------------------------------------------|
| Not Yet Effective      | The document's known effective commencement date has not arrived.       |
| Within Validity Period | The current business date falls within the established validity period. |
| Expired                | The established validity period has elapsed.                            |
| Non-Expiring           | Authoritative information establishes that no expiry applies.           |
| Unknown                | Insufficient information exists to determine temporal validity.         |

A document within its recorded validity period
must not automatically be represented as
authentic, legally sufficient or regulator-approved.

Expiry classifications must remain distinguishable
from document lifecycle states.

**Exceptions**

Classification-specific validity policies may
establish additional temporal conditions.

**Violation Handling**

Prevent unsupported or inconsistent temporal
classifications.

**Verification Criteria**

- Future-effective documents are identified.
- Expired documents are identified.
- Unknown expiry is not treated as non-expiring.
- Temporal validity does not establish legal
  compliance.

### BR-CMP-012 - Compliance Document Lifecycle

**Rule Statement**

Every compliance document must occupy a supported
lifecycle state and may only transition through
explicitly permitted operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Document Status History
- **Requirement References:** FR-CMP-001
- **User Story References:** US-CMP-001,
  US-CMP-002
- **Related Business Rules:** BR-GLB-025

**Conditions**

The proposed lifecycle states are:

| State      | Description                                                                                  |
|------------|----------------------------------------------------------------------------------------------|
| Registered | The document has been successfully registered.                                               |
| Superseded | A replacement document has been established.                                                 |
| Withdrawn  | The document has been removed from ordinary operational use through an authorised operation. |

Permitted transitions are defined in Section 14.1.

Expired is a temporal classification rather
than an independently managed lifecycle state.

**Exceptions**

Approved historical imports may establish
historical lifecycle information.

**Violation Handling**

Reject unsupported lifecycle transitions.

**Verification Criteria**

- New ordinary documents begin as Registered.
- Valid transitions succeed.
- Invalid transitions are rejected.
- Expiry does not automatically withdraw or
  supersede a document.

### BR-CMP-013 - Compliance Document Modification

**Rule Statement**

Compliance document information may only be
modified through authorised operations that
preserve required historical information.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Document Revision
- **Requirement References:** FR-CMP-001,
  DR-AUD-002
- **User Story References:** US-CMP-002,
  US-CMP-003

**Conditions**

- The actor must possess modification authority.
- Modified information must remain valid.
- Protected document content must not be
  silently overwritten.
- Significant metadata corrections must remain
  attributable.
- Changes affecting associated obligations
  must trigger applicable evidence review.

**Exceptions**

Approved privacy, retention and correction
procedures may modify protected information
where explicitly permitted.

**Violation Handling**

Reject unauthorised or historically destructive
modifications.

**Verification Criteria**

- Authorised metadata modifications succeed.
- Unauthorised modifications are rejected.
- Significant corrections remain traceable.
- Protected document content is not silently
  overwritten.

### BR-CMP-014 - Compliance Document Replacement

**Rule Statement**

Replacing a compliance document must preserve
the original document identity and applicable
historical replacement relationships.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Document Replacement
- **Requirement References:** FR-CMP-001,
  FR-CMP-004, DR-RET-002
- **User Story References:** US-CMP-002,
  US-CMP-010, US-CMP-011

**Conditions**

- The replacement must possess a distinct identity.
- The replacement must satisfy applicable
  registration requirements.
- Both documents must belong to the same agency.
- Their resource scopes must be compatible.
- The replacement relationship must remain
  attributable.
- The original document must remain historically
  identifiable.
- Replacement relationships must not form cycles.

Registering a replacement document must not
automatically substitute it for historical
evidence used to complete an earlier obligation.

The effective supersession time must follow
the approved replacement policy.

**Exceptions**

Approved correction procedures may establish
document revisions without representing them
as renewed external documents.

**Violation Handling**

Reject invalid or historically destructive
replacement operations.

**Verification Criteria**

- Replacement documents receive distinct identities.
- Original documents remain historically identifiable.
- Cross-agency replacements are rejected.
- Circular replacement relationships are prevented.
- Historical evidence associations remain intact.

### BR-CMP-015 - Compliance Document Withdrawal

**Rule Statement**

Compliance documents may only be withdrawn
through authorised operations that preserve
required historical information.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Document Status History
- **Requirement References:** FR-CMP-001,
  FR-CMP-004
- **User Story References:** US-CMP-002,
  US-CMP-011

**Conditions**

- The document must possess an eligible state.
- The actor must possess withdrawal authority.
- A meaningful withdrawal reason must be recorded.
- Withdrawal must remain historically attributable.
- Existing evidence associations must remain
  identifiable.
- Affected active obligations must receive
  applicable evidence reassessment.

Withdrawal must not be represented as proof
that an issuing authority has revoked the
underlying document.

**Exceptions**

Approved retention procedures may subsequently
dispose of withdrawn documents where permitted.

**Violation Handling**

Reject unsupported withdrawal operations.

**Verification Criteria**

- Eligible documents can be withdrawn.
- Withdrawal requires a meaningful reason.
- Withdrawal preserves historical associations.
- Withdrawn documents are excluded from ordinary
  current evidence selection.

### BR-CMP-016 - Compliance Document Authenticity Independence

**Rule Statement**

Document registration and temporal validity must
not independently establish document authenticity
or regulatory acceptance.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Regulatory Obligation
- **Requirement References:** FR-CMP-001,
  FR-CMP-002
- **User Story References:** US-CMP-001,
  US-CMP-006

**Conditions**

The following concepts must remain distinguishable:

- Successful document registration.
- Successful file validation.
- Recorded document validity period.
- Internal evidence assessment.
- External document authenticity.
- Regulatory acceptance.

EstateCore must not represent uploaded documentation
as independently certified unless an explicitly
approved verification capability establishes
that outcome.

**Exceptions**

Future authoritative verification integrations
may establish additional verification information.

**Violation Handling**

Prevent unsupported authenticity or certification
claims.

**Verification Criteria**

- Upload success does not establish authenticity.
- Temporal validity does not establish authenticity.
- Internal assessment remains distinguishable
  from regulatory acceptance.

### BR-CMP-017 - Compliance Document Access

**Rule Statement**

Compliance documents may only be retrieved by
users possessing applicable organisational,
resource-level and information-level permissions.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  User
- **Requirement References:** FR-CMP-001,
  FR-IAM-009, NFR-PRV-002
- **User Story References:** US-CMP-002
- **Related Business Rules:** BR-GLB-010,
  BR-GLB-035

**Conditions**

Document access must evaluate:

- Effective account eligibility.
- Effective agency membership.
- Applicable stakeholder relationships.
- Document resource scope.
- Document sensitivity.
- Applicable disclosure restrictions.

Access to compliance metadata must not
automatically establish access to underlying
document content.

Direct file retrieval must enforce applicable
document access restrictions.

**Exceptions**

Approved legal disclosure procedures may
establish additional access conditions.

**Violation Handling**

Deny unauthorised document retrieval.

**Verification Criteria**

- Authorised users can retrieve permitted documents.
- Unrelated stakeholders cannot retrieve documents.
- Direct file references do not bypass access
  restrictions.

## 5. Regulatory Obligation Establishment

### BR-CMP-018 - Regulatory Obligation Identity

**Rule Statement**

Every regulatory obligation occurrence must possess
a stable and independently identifiable identity.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation
- **Requirement References:** FR-CMP-002,
  DR-INT-001
- **User Story References:** US-CMP-004

**Conditions**

- Every obligation occurrence must possess a
  unique identity.
- Obligation modification must preserve identity.
- Completion must preserve identity.
- Recurring obligation occurrences must remain
  independently identifiable.
- Historical obligation identities must not be
  reused.

**Exceptions**

None.

**Violation Handling**

Reject duplicate or inconsistent obligation
identities.

**Verification Criteria**

- Distinct obligations possess unique identities.
- Completion preserves obligation identity.
- Recurring occurrences remain distinguishable.

### BR-CMP-019 - Regulatory Obligation Establishment

**Rule Statement**

Regulatory obligations may only be established
through authorised operations satisfying applicable
obligation registration requirements.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  User
- **Requirement References:** FR-CMP-002
- **User Story References:** US-CMP-004

**Conditions**

An obligation must identify:

- Owning agency.
- Applicable resource scope.
- Meaningful obligation title.
- Obligation description.
- Obligation classification.
- Applicable source information.
- Applicability assessment.
- Originating actor.
- Creation timestamp.
- Initial lifecycle state.

Where applicable, additional information may
include:

- Jurisdiction.
- Responsible user.
- Effective commencement date.
- Due date.
- Evidence requirements.
- Recurrence information.

**Exceptions**

Approved historical imports may establish
obligations with explicitly identified
historical information limitations.

**Violation Handling**

Reject incomplete or invalid obligation
establishment.

**Verification Criteria**

- Valid obligations can be established.
- Missing mandatory information is rejected.
- Obligation creation remains attributable.

### BR-CMP-020 - Regulatory Obligation Classification

**Rule Statement**

Every regulatory obligation must possess a
supported obligation classification.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Obligation Classification
- **Requirement References:** FR-CMP-002
- **User Story References:** US-CMP-004,
  US-CMP-005

**Conditions**

The proposed classifications are:

| Classification          | Description                                                 |
|-------------------------|-------------------------------------------------------------|
| Property Safety         | Obligations concerning property safety requirements.        |
| Inspection              | Obligations concerning required inspections or assessments. |
| Maintenance             | Obligations concerning required maintenance or servicing.   |
| Documentation           | Obligations concerning required records or documents.       |
| Licence or Registration | Obligations concerning licences or registrations.           |
| Regulatory Reporting    | Obligations concerning required regulatory reporting.       |
| Other                   | Other supported regulatory obligations.                     |

Classifications organise obligations but do
not independently establish their legal
applicability.

**Exceptions**

Additional classifications may be introduced
through approved specification changes.

**Violation Handling**

Reject unsupported obligation classifications.

**Verification Criteria**

- Supported classifications can be assigned.
- Unsupported classifications are rejected.
- Classification does not establish applicability.

### BR-CMP-021 - Regulatory Obligation Source Attribution

**Rule Statement**

Regulatory obligations must retain sufficient
source attribution to identify the basis on
which they were established.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Regulatory Source
- **Requirement References:** FR-CMP-002,
  FR-CMP-004
- **User Story References:** US-CMP-004,
  US-CMP-011

**Conditions**

Source information should identify applicable:

- Source title.
- Issuing authority.
- Jurisdiction.
- Legislative or regulatory reference.
- Source URL or document reference.
- Effective date or version.
- Source review date.
- Responsible reviewing actor.

An obligation whose regulatory basis has not
been confirmed must remain distinguishable
from an obligation with a reviewed source.

Source changes must not silently alter the
historical basis of completed obligations.

**Exceptions**

Historical obligations may contain explicitly
identified source information limitations.

**Violation Handling**

Prevent unsupported claims of confirmed
regulatory applicability.

**Verification Criteria**

- Source information remains retrievable.
- Source review information remains attributable.
- Unconfirmed sources remain distinguishable.
- Historical source references remain preserved.

### BR-CMP-022 - Regulatory Obligation Applicability

**Rule Statement**

Regulatory obligation applicability must be
explicitly assessed rather than inferred solely
from obligation classification or resource
association.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Applicability Assessment
- **Requirement References:** FR-CMP-002
- **User Story References:** US-CMP-004,
  US-CMP-005

**Conditions**

The proposed applicability classifications are:

| Classification | Description                                                           |
|----------------|-----------------------------------------------------------------------|
| Unassessed     | Applicability has not been established.                               |
| Applicable     | An authorised assessment identifies the obligation as applicable.     |
| Not Applicable | An authorised assessment identifies the obligation as not applicable. |

Applicability assessments must identify:

- Responsible actor.
- Assessment timestamp.
- Applicable justification.
- Relevant source information.
- Applicable resource context.

An Unassessed obligation must not be treated
as Not Applicable.

A Not Applicable assessment must not be
represented as obligation completion.

**Exceptions**

Future validated regulatory rule engines may
support automated applicability assessments
under separately approved policies.

**Violation Handling**

Reject unsupported applicability conclusions.

**Verification Criteria**

- Unassessed obligations remain identifiable.
- Applicability assessments remain attributable.
- Not Applicable does not establish completion.
- Resource association alone does not establish
  applicability.

### BR-CMP-023 - Regulatory Obligation Responsibility

**Rule Statement**

Regulatory obligations may only be assigned to
eligible and appropriately authorised responsible
users.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Obligation Assignment, User
- **Requirement References:** FR-CMP-002,
  FR-IAM-009
- **User Story References:** US-CMP-004,
  US-CMP-005

**Conditions**

The proposed responsibility model permits zero
or one active responsible agency user per
obligation.

- Assigned users must possess eligible agency
  memberships.
- Assigned users must possess applicable resource
  access.
- Assignment must not independently establish
  unrestricted compliance access.
- Responsibility changes must remain attributable.
- Loss of eligibility must prevent further
  unauthorised obligation handling.

An unassigned obligation must remain visible
to appropriately authorised agency staff.

**Exceptions**

Additional responsibility models may be
introduced through approved scope changes.

**Violation Handling**

Reject ineligible or unauthorised assignments.

**Verification Criteria**

- Eligible users can receive assignments.
- Cross-agency assignments are rejected.
- Reassignment preserves historical responsibility.
- Unassigned obligations remain identifiable.

### BR-CMP-024 - Regulatory Obligation Modification

**Rule Statement**

Regulatory obligation information may only be
modified through authorised operations that
preserve applicable historical information.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Obligation Revision
- **Requirement References:** FR-CMP-002,
  DR-AUD-002
- **User Story References:** US-CMP-005

**Conditions**

- The actor must possess modification authority.
- The obligation must possess an eligible state.
- Modified information must remain valid.
- Significant changes must remain attributable.
- Changes affecting applicability, deadlines
  or evidence requirements must preserve their
  previous effective information.
- Completed obligations must not be silently
  redefined.

**Exceptions**

Approved historical corrections may supplement
completed obligation information without
silently replacing its original meaning.

**Violation Handling**

Reject invalid or historically destructive
modifications.

**Verification Criteria**

- Eligible obligations can be modified.
- Invalid modifications are rejected.
- Significant changes remain traceable.
- Completed obligations cannot be silently
  redefined.

## 6. Regulatory Obligation Lifecycle

### BR-CMP-025 - Regulatory Obligation Lifecycle

**Rule Statement**

Every regulatory obligation must occupy a supported
lifecycle state and may only transition through
explicitly permitted operations.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Obligation Status History
- **Requirement References:** FR-CMP-002
- **User Story References:** US-CMP-004,
  US-CMP-005, US-CMP-007
- **Related Business Rules:** BR-GLB-025

**Conditions**

The proposed obligation lifecycle states are:

| State       | Description                                                                   |
|-------------|-------------------------------------------------------------------------------|
| Open        | The obligation has been established and remains outstanding.                  |
| In Progress | Activities addressing the obligation are underway.                            |
| Completed   | An authorised completion outcome has been recorded.                           |
| Cancelled   | The tracked obligation has been discontinued through an authorised operation. |

Permitted transitions are defined in Section 14.2.

Overdue must remain a derived temporal
classification.

Applicability must remain independently
represented.

**Exceptions**

Approved historical imports may establish
historical lifecycle information.

**Violation Handling**

Reject unsupported lifecycle transitions.

**Verification Criteria**

- New ordinary obligations begin as Open.
- Valid transitions succeed.
- Invalid transitions are rejected.
- Passing a deadline does not independently
  modify lifecycle state.

### BR-CMP-026 - Regulatory Obligation Cancellation

**Rule Statement**

Regulatory obligations may only be cancelled
through authorised operations that establish
an attributable cancellation justification.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Obligation Status History
- **Requirement References:** FR-CMP-002,
  FR-CMP-004
- **User Story References:** US-CMP-005,
  US-CMP-011

**Conditions**

- The obligation must possess a cancellable state.
- The actor must possess cancellation authority.
- A meaningful cancellation reason must be supplied.
- Applicable source and applicability information
  must remain identifiable.
- Existing evidence must remain historically
  traceable.

Cancellation of an EstateCore obligation must
not be represented as extinguishing an
underlying legal obligation.

**Exceptions**

Approved duplicate-operation handling may return
an existing cancellation result.

**Violation Handling**

Reject invalid or unsupported cancellation.

**Verification Criteria**

- Eligible obligations can be cancelled.
- Cancellation requires a meaningful reason.
- Historical information remains preserved.
- Cancellation does not establish legal exemption.

### BR-CMP-027 - Regulatory Obligation Reopening

**Rule Statement**

Completed or cancelled regulatory obligations
may only be reopened through explicitly authorised
operations that preserve previous outcomes.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Obligation Status History
- **Requirement References:** FR-CMP-002,
  FR-CMP-004
- **User Story References:** US-CMP-005,
  US-CMP-011

**Conditions**

The proposed reopening policy permits reopening
where:

- A previous completion outcome requires review.
- Supporting evidence is found to be unsuitable.
- A cancellation decision requires correction.
- The original obligation occurrence remains
  applicable.

Reopening must establish:

- Responsible actor.
- Reopening timestamp.
- Meaningful justification.
- Previous lifecycle state.
- Applicable evidence reassessment requirements.

Previous completion or cancellation information
must remain historically identifiable.

A new recurring obligation occurrence must not
be represented as reopening a completed earlier
occurrence.

**Exceptions**

None outside approved reopening operations.

**Violation Handling**

Reject unsupported reopening.

**Verification Criteria**

- Eligible obligations can be reopened.
- Reopening requires an attributable reason.
- Previous outcomes remain preserved.
- Recurring occurrences remain independent.

## 7. Compliance Evidence

### BR-CMP-028 - Compliance Evidence Association

**Rule Statement**

Compliance evidence may only be associated with
valid and organisationally consistent regulatory
obligations.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Compliance Document, Compliance Evidence
- **Requirement References:** FR-CMP-002,
  DR-INT-002, DR-INT-004
- **User Story References:** US-CMP-006

**Conditions**

- The originating obligation must exist.
- The supporting document must exist.
- Both records must belong to the same agency.
- Their resource scopes must be compatible.
- Duplicate equivalent associations must be
  prevented.
- Evidence associations must remain attributable.

The proposed association model permits:

- An obligation to reference multiple documents.
- A document to support multiple obligations.

Document reuse must satisfy each obligation's
individual evidence requirements.

**Exceptions**

Broader-scope documentation may support a
narrower-scope obligation where its coverage
has been explicitly assessed.

**Violation Handling**

Reject invalid or inconsistent evidence
associations.

**Verification Criteria**

- Multiple documents can support an obligation.
- A suitable document can support multiple
  obligations.
- Cross-agency associations are rejected.
- Duplicate equivalent associations are prevented.

### BR-CMP-029 - Compliance Evidence Suitability

**Rule Statement**

Compliance evidence must be assessed against
the applicable requirements of the obligation
it is intended to support.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Evidence,
  Regulatory Obligation, Evidence Assessment
- **Requirement References:** FR-CMP-002
- **User Story References:** US-CMP-006,
  US-CMP-007

**Conditions**

Evidence suitability may depend on:

- Document classification.
- Resource coverage.
- Applicable jurisdiction.
- Issuing organisation.
- Document content.
- Relevant validity period.
- Obligation-specific evidence requirements.
- Applicable source requirements.

The proposed evidence assessment outcomes are:

| Outcome        | Description                                                                  |
|----------------|------------------------------------------------------------------------------|
| Pending Review | Suitability has not been established.                                        |
| Accepted       | Evidence has been accepted for the specified internal obligation assessment. |
| Rejected       | Evidence has been assessed as unsuitable for the specified obligation.       |

Evidence acceptance must remain specific to
the associated obligation.

**Exceptions**

Obligations that do not require documentary
evidence may use another explicitly approved
completion assessment method.

**Violation Handling**

Prevent unsuitable or unassessed evidence from
satisfying mandatory evidence requirements.

**Verification Criteria**

- Evidence can be assessed independently.
- Rejected evidence does not satisfy mandatory
  evidence requirements.
- Acceptance for one obligation does not
  automatically establish acceptance for another.

### BR-CMP-030 - Compliance Evidence Temporal Eligibility

**Rule Statement**

Compliance evidence must satisfy the temporal
requirements applicable to the obligation
assessment it supports.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Evidence,
  Compliance Document, Regulatory Obligation
- **Requirement References:** FR-CMP-002
- **User Story References:** US-CMP-006,
  US-CMP-007

**Conditions**

Evidence assessment must evaluate applicable:

- Document issue date.
- Effective commencement date.
- Expiry date.
- Obligation occurrence period.
- Relevant assessment date.
- Required evidence coverage period.

Evidence must not be rejected solely because
it has expired after the historical assessment
date it legitimately supported.

Similarly, currently unexpired evidence must
not automatically be accepted for an earlier
period that it did not cover.

**Exceptions**

Some obligations may require evidence of a
historical event rather than continuously
valid documentation.

Such evidence must follow the applicable
obligation-specific policy.

**Violation Handling**

Prevent temporally unsuitable evidence from
satisfying applicable evidence requirements.

**Verification Criteria**

- Evidence is assessed against the relevant date
  or period.
- Later expiry does not erase historical
  evidence suitability.
- Future-effective evidence does not satisfy
  earlier coverage requirements.

### BR-CMP-031 - Compliance Evidence Historical Preservation

**Rule Statement**

Evidence used to support completed regulatory
obligations must remain historically identifiable.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Evidence,
  Compliance Document, Obligation Completion
- **Requirement References:** FR-CMP-004,
  DR-RET-002, DR-AUD-002
- **User Story References:** US-CMP-006,
  US-CMP-010, US-CMP-011

**Conditions**

Historical evidence must preserve applicable:

- Document identity and revision.
- Obligation identity.
- Evidence assessment outcome.
- Assessment actor.
- Assessment timestamp.
- Relevant assessment date or period.
- Applicable assessment justification.

Document replacement must not silently alter
the evidence supporting an earlier completion.

Subsequent evidence concerns must be recorded
as new attributable information.

**Exceptions**

Approved privacy, retention and legal procedures
may restrict or remove evidence where explicitly
permitted.

**Violation Handling**

Prevent unauthorised historical evidence
replacement or removal.

**Verification Criteria**

- Historical evidence remains identifiable.
- Replacement documents do not overwrite earlier
  evidence associations.
- Subsequent assessments preserve previous
  assessment outcomes.

## 8. Regulatory Obligation Completion

### BR-CMP-032 - Regulatory Obligation Completion Eligibility

**Rule Statement**

Regulatory obligations may only be completed
through authorised operations satisfying their
applicable completion requirements.

**Attributes**

- **Category:** Lifecycle
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Compliance Evidence, Obligation Completion
- **Requirement References:** FR-CMP-002
- **User Story References:** US-CMP-007

**Conditions**

- The obligation must possess a completable state.
- The actor must possess completion authority.
- Applicability must have been appropriately
  assessed.
- Required activities must have been assessed.
- Mandatory evidence requirements must be satisfied.
- Applicable evidence assessments must be complete.
- Required completion information must be supplied.

Under the proposed policy, an obligation
classified as Not Applicable must not be
completed merely to remove it from an
outstanding obligation collection.

**Exceptions**

Obligations without documentary evidence
requirements may be completed using another
approved assessment method.

**Violation Handling**

Reject completion where applicable requirements
are not satisfied.

**Verification Criteria**

- Eligible obligations can be completed.
- Missing mandatory evidence prevents completion.
- Rejected evidence does not satisfy completion
  requirements.
- Not Applicable is not treated as Completed.

### BR-CMP-033 - Regulatory Obligation Completion Accountability

**Rule Statement**

Every completed regulatory obligation must retain
attributable completion and assessment information.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Obligation Completion, Compliance Evidence
- **Requirement References:** FR-CMP-002,
  FR-CMP-004, DR-AUD-001, DR-AUD-002
- **User Story References:** US-CMP-007,
  US-CMP-011

**Conditions**

Completion information must identify:

- Completed obligation.
- Responsible completing actor.
- Completion business date.
- Completion recording timestamp.
- Completion justification.
- Applicable evidence associations.
- Applicable evidence assessment outcomes.
- Effective deadline at completion.
- Applicable source information.

The completion business date and recording
timestamp must remain distinguishable.

Retrospective completion recording must not
silently misrepresent the recording time.

**Exceptions**

Approved historical imports may contain
explicitly identified historical information
limitations.

**Violation Handling**

Reject incomplete or misleading completion
information.

**Verification Criteria**

- Completed obligations retain completion
  accountability information.
- Completion evidence remains historically
  identifiable.
- Retrospective recording remains distinguishable.
- Historical deadlines remain identifiable.

### BR-CMP-034 - Regulatory Compliance Determination Independence

**Rule Statement**

Completing an EstateCore regulatory obligation
must not independently establish legal or
regulatory compliance.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Compliance Assessment, Property, Agency
- **Requirement References:** FR-CMP-002,
  FR-CMP-004
- **User Story References:** US-CMP-007,
  US-CMP-010

**Rationale**

An internal operational completion outcome is
distinct from a determination made under
applicable legislation or by an authorised
regulatory authority.

**Conditions**

The following concepts must remain distinguishable:

- Obligation applicability assessment.
- Internal evidence acceptance.
- Internal obligation completion.
- Document temporal validity.
- External certification.
- Regulatory acceptance.
- Legal compliance.

Completing all tracked obligations must not
automatically establish that a property or
agency satisfies every applicable legal
requirement.

**Exceptions**

Future authoritative verification capabilities
may establish additional externally supported
determinations.

**Violation Handling**

Prevent unsupported regulatory compliance
conclusions.

**Verification Criteria**

- Completed obligations are represented as
  internal completion outcomes.
- Document validity does not establish legal
  compliance.
- Completion of tracked obligations does not
  establish comprehensive regulatory compliance.

## 9. Compliance Deadlines and Recurrence

### BR-CMP-035 - Compliance Deadline Validity

**Rule Statement**

Compliance deadlines must possess valid and
consistently interpreted temporal information.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Compliance Deadline
- **Requirement References:** FR-CMP-003,
  DR-STO-004
- **User Story References:** US-CMP-008
- **Related Business Rules:** BR-GLB-013,
  BR-GLB-014

**Conditions**

- Deadlines must use approved temporal conventions.
- A deadline must identify its applicable
  obligation occurrence.
- Where an obligation commencement date exists,
  the deadline must satisfy applicable temporal
  constraints.
- Missing deadlines must remain distinguishable
  from elapsed deadlines.
- Document expiry and obligation deadlines must
  remain independently represented.

An existing overdue obligation may be registered
with a past deadline.

Registration time must not replace the original
applicable deadline.

**Exceptions**

Obligations without defined deadlines may omit
deadline information.

**Violation Handling**

Reject invalid or inconsistent deadline information.

**Verification Criteria**

- Valid deadlines can be recorded.
- Existing overdue obligations can be registered.
- Missing deadlines remain distinguishable.
- Document expiry does not automatically establish
  an obligation deadline.

### BR-CMP-036 - Compliance Deadline Modification

**Rule Statement**

Compliance deadline modifications must preserve
their previous effective information and
applicable justification.

**Attributes**

- **Category:** Historical
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Deadline,
  Deadline History
- **Requirement References:** FR-CMP-003,
  FR-CMP-004
- **User Story References:** US-CMP-008,
  US-CMP-011

**Conditions**

Deadline modifications must identify:

- Previous deadline.
- Replacement deadline.
- Responsible actor.
- Modification timestamp.
- Applicable reason.
- Supporting source or authorisation information,
  where required.

Modifying a tracked deadline must not be
represented as obtaining a legal extension.

Historical completion assessments must retain
the deadline effective at the relevant time.

**Exceptions**

Approved corrections may identify an earlier
recorded deadline as erroneous without erasing
its historical existence.

**Violation Handling**

Reject unsupported or historically destructive
deadline modifications.

**Verification Criteria**

- Deadline changes preserve previous values.
- Changes remain attributable.
- Historical completion assessments remain
  reproducible.
- Deadline modification does not establish
  legal extension approval.

### BR-CMP-037 - Compliance Overdue Classification

**Rule Statement**

Compliance overdue classifications must be
derived from authoritative deadlines, applicability
information and effective lifecycle states.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation
- **Requirement References:** FR-CMP-003
- **User Story References:** US-CMP-008
- **Related Business Rules:** BR-GLB-036,
  BR-GLB-037

**Conditions**

Under the proposed date-based deadline policy:

    Is Overdue =
        Due Date Exists
        AND Current Business Date > Due Date
        AND Applicability = Applicable
        AND Status IN (Open, In Progress)

An obligation due on the current business date
is not yet overdue under this convention.

Completed and Cancelled obligations must not
appear as currently overdue tracked obligations.

Unassessed obligations with elapsed deadlines
must remain visible through a separate review
indicator.

Not Applicable obligations must not be included
in the applicable overdue obligation count.

**Exceptions**

Authoritative deadline requirements specifying
different temporal boundaries must follow their
approved interpretation.

**Violation Handling**

Prevent inconsistent or misleading overdue
classifications.

**Verification Criteria**

- Outstanding applicable obligations past their
  deadlines are classified as overdue.
- Obligations due today are not yet overdue.
- Completed obligations are not currently overdue.
- Unassessed obligations with elapsed deadlines
  remain identifiable for review.

### BR-CMP-038 - Historical Completion Timeliness

**Rule Statement**

Historical obligation completion timeliness
must be derived using the completion business
date and applicable effective deadline.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Obligation Completion
- **Requirement References:** FR-CMP-003,
  FR-CMP-004
- **User Story References:** US-CMP-008,
  US-CMP-011

**Conditions**

Where an applicable deadline exists:

    Completed Late =
        Completion Business Date > Effective Due Date

Historical timeliness must remain distinguishable
from current overdue classification.

Subsequent deadline changes must not silently
alter previous completion assessments.

Where no applicable deadline exists, completion
timeliness must be represented as Not Applicable
or Unknown, as appropriate.

**Exceptions**

Approved historical corrections may establish
revised assessments while preserving previous
assessment information.

**Violation Handling**

Prevent inconsistent historical completion
classifications.

**Verification Criteria**

- Completion after the effective deadline is
  identified as late.
- Completion on the deadline is not late under
  the proposed date-based convention.
- Completed obligations are not currently overdue.
- Missing deadline information is handled explicitly.

### BR-CMP-039 - Recurring Obligation Independence

**Rule Statement**

Recurring regulatory obligations must preserve
independent obligation occurrences and historical
completion outcomes.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Recurrence Definition
- **Requirement References:** FR-CMP-002,
  FR-CMP-003, FR-CMP-004
- **User Story References:** US-CMP-004,
  US-CMP-008, US-CMP-010

**Conditions**

Where recurring obligations are supported:

- Every occurrence must possess a distinct identity.
- Each occurrence must identify its applicable
  period or deadline.
- Completion of one occurrence must not complete
  subsequent occurrences.
- Previous completion evidence must remain
  historically identifiable.
- Recurrence changes must preserve existing
  historical occurrences.
- Duplicate equivalent occurrences must be prevented.

Recurrence calculations must follow an approved
source-specific recurrence policy.

The next deadline must not universally be
calculated from the previous completion date.

**Exceptions**

Approved correction procedures may modify
incorrect future occurrences without erasing
historical completion information.

**Violation Handling**

Reject duplicate or inconsistent recurring
obligation occurrences.

**Verification Criteria**

- Recurring occurrences possess distinct identities.
- Completing one occurrence does not complete
  subsequent occurrences.
- Historical deadlines remain identifiable.
- Duplicate occurrences are prevented.

## 10. Compliance Reminders

### BR-CMP-040 - Compliance Reminder Eligibility

**Rule Statement**

Compliance reminders may only be generated for
records satisfying applicable reminder eligibility
conditions.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Compliance Document, Reminder
- **Requirement References:** FR-CMP-003,
  FR-COM-005
- **User Story References:** US-CMP-009

**Conditions**

Supported reminder events may include:

- Approaching obligation deadline.
- Elapsed obligation deadline.
- Approaching document expiry.
- Expired documentation.
- Unassessed obligation requiring review.

Reminder eligibility must evaluate applicable:

- Record lifecycle state.
- Applicability assessment.
- Effective deadline or expiry date.
- Reminder configuration.
- Recipient eligibility.
- Existing reminder history.

Completed obligations must not receive ordinary
outstanding-obligation reminders.

Superseded or withdrawn documents must not
receive ordinary current-document expiry
reminders.

**Exceptions**

Approved historical review or escalation
workflows may establish separate reminder types.

**Violation Handling**

Prevent reminders for ineligible records.

**Verification Criteria**

- Eligible reminders can be generated.
- Completed obligations do not receive ordinary
  deadline reminders.
- Withdrawn documents do not receive ordinary
  expiry reminders.

### BR-CMP-041 - Compliance Reminder Recipient Eligibility

**Rule Statement**

Compliance reminders may only be delivered to
eligible recipients possessing applicable access
to the referenced information.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Reminder, User,
  Regulatory Obligation, Compliance Document
- **Requirement References:** FR-CMP-003,
  FR-COM-005, FR-IAM-009
- **User Story References:** US-CMP-009

**Conditions**

Recipient eligibility must evaluate:

- User account eligibility.
- Agency account eligibility.
- Effective permissions.
- Applicable resource access.
- Responsibility assignments.
- Notification preferences.
- Information sensitivity.

Responsibility assignment alone must not bypass
applicable information access restrictions.

Unassigned obligations may use an approved
agency-level reminder recipient policy.

**Exceptions**

Approved escalation policies may notify
additional authorised recipients.

**Violation Handling**

Prevent unauthorised reminder delivery.

**Verification Criteria**

- Eligible responsible users receive reminders.
- Unauthorised users do not receive reminders.
- Removed agency members do not receive further
  confidential reminders.
- Unassigned obligations follow the approved
  recipient policy.

### BR-CMP-042 - Compliance Reminder Schedule Consistency

**Rule Statement**

Compliance reminder schedules must remain
consistent with effective deadlines, expiry
information and reminder configuration.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Reminder Schedule,
  Regulatory Obligation, Compliance Document
- **Requirement References:** FR-CMP-003,
  FR-COM-005
- **User Story References:** US-CMP-008,
  US-CMP-009

**Conditions**

- Reminder schedules must reference effective
  deadline or expiry information.
- Reminder offsets must follow approved
  configuration.
- Deadline changes must invalidate or update
  obsolete pending reminder schedules.
- Document replacement must trigger applicable
  reminder eligibility reassessment.
- Eligibility must be re-evaluated before
  reminder delivery.

The proposed reminder offsets may include:

- 30 days before the applicable date.
- 7 days before the applicable date.
- On the applicable date.
- After the applicable date, where configured.

These offsets are proposed operational defaults,
not statutory notice requirements.

**Exceptions**

Approved obligation-specific reminder policies
may establish different offsets.

**Violation Handling**

Prevent delivery of obsolete or inconsistent
scheduled reminders.

**Verification Criteria**

- Reminders use effective dates.
- Deadline changes update pending schedules.
- Completed obligations do not receive stale
  pending reminders.
- Replacement documents receive independently
  evaluated reminder schedules.

### BR-CMP-043 - Duplicate Compliance Reminder Prevention

**Rule Statement**

Repeated reminder processing must not establish
duplicate unintended compliance reminders.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Reminder,
  Reminder Delivery
- **Requirement References:** FR-CMP-003,
  NFR-REL-003
- **User Story References:** US-CMP-009
- **Related Business Rules:** BR-GLB-023

**Conditions**

Logical reminder identity must distinguish
applicable:

- Referenced compliance record.
- Reminder event type.
- Effective deadline or expiry revision.
- Scheduled reminder occurrence.
- Recipient.
- Delivery channel.

Repeated processing of the same logical reminder
must not establish unintended duplicate deliveries.

Distinct configured reminder occurrences must
remain independently deliverable.

**Exceptions**

Explicitly authorised reminder resending may
establish a separately attributable delivery
attempt.

**Violation Handling**

Prevent duplicate logical reminder processing.

**Verification Criteria**

- Repeated processing does not create duplicate
  logical reminders.
- Distinct reminder occurrences remain supported.
- Authorised resending remains distinguishable.
- Concurrent reminder processing preserves
  logical uniqueness.

### BR-CMP-044 - Compliance Reminder Delivery Independence

**Rule Statement**

Compliance reminder delivery outcomes must remain
independent of regulatory obligation completion
and document validity.

**Attributes**

- **Category:** Operational
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Reminder,
  Regulatory Obligation, Compliance Document
- **Requirement References:** FR-CMP-003,
  FR-COM-005
- **User Story References:** US-CMP-009

**Conditions**

- Reminder delivery must not complete an obligation.
- Reminder acknowledgement must not complete
  an obligation.
- Failed reminder delivery must not extend
  an obligation deadline.
- Failed reminder delivery must not extend
  document validity.
- Reminder delivery must not establish legally
  sufficient regulatory notice.
- Delivery outcomes must remain independently
  identifiable.

**Exceptions**

None for ordinary operational reminders.

**Violation Handling**

Prevent unsupported compliance state changes
arising from reminder delivery.

**Verification Criteria**

- Successful delivery does not complete obligations.
- Failed delivery does not modify deadlines.
- Acknowledgement does not establish compliance.
- Delivery outcomes remain traceable.

## 11. Cross-Domain Compliance Relationships

### BR-CMP-045 - Cross-Domain Compliance Independence

**Rule Statement**

Compliance records must retain independently
governed operational lifecycles when associated
with other EstateCore business domains.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Regulatory Obligation,
  Compliance Document, Inspection,
  Maintenance Request, Work Order, Tenancy
- **Requirement References:** FR-CMP-002,
  FR-CMP-004
- **User Story References:** US-CMP-006,
  US-CMP-007

**Conditions**

The following operations must not independently
establish obligation completion:

- Inspection completion.
- Maintenance request completion.
- Work order completion.
- Tenancy commencement.
- Tenancy termination.
- Document upload.
- Document replacement.
- Reminder acknowledgement.

Relevant operational records may support
compliance assessments where their associations
and evidence suitability satisfy applicable
requirements.

An inspection finding classified as a compliance
concern must not independently establish
regulatory non-compliance.

**Exceptions**

Approved automated assessment workflows may
initiate defined compliance operations without
bypassing applicable completion requirements.

**Violation Handling**

Prevent unsupported cross-domain lifecycle
changes.

**Verification Criteria**

- Maintenance completion does not automatically
  complete regulatory obligations.
- Inspection completion does not establish
  regulatory compliance.
- Document replacement does not automatically
  complete obligations.
- Relevant operational information can support
  authorised assessments.

## 12. Compliance History and Access

### BR-CMP-046 - Compliance History Preservation

**Rule Statement**

Compliance management must preserve required
historical information throughout applicable
retention periods.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Regulatory Obligation, Compliance Evidence,
  Compliance History
- **Requirement References:** FR-CMP-004,
  DR-RET-002, DR-AUD-002
- **User Story References:** US-CMP-010,
  US-CMP-011
- **Related Business Rules:** BR-GLB-026,
  BR-GLB-027

**Conditions**

Required historical information includes:

- Original document identities.
- Document replacement relationships.
- Document issue and expiry information.
- Obligation identities.
- Applicable resource associations.
- Regulatory source information.
- Applicability assessments.
- Responsibility history.
- Deadline history.
- Evidence associations.
- Evidence assessment outcomes.
- Lifecycle transitions.
- Completion outcomes.
- Cancellation and reopening information.
- Applicable corrections.

Current compliance summaries must not silently
replace historical compliance information.

**Exceptions**

Approved privacy and retention procedures may
modify or remove information where explicitly
permitted.

**Violation Handling**

Prevent ordinary operations from erasing
required compliance history.

**Verification Criteria**

- Historical documents remain identifiable.
- Completed obligations remain historically
  retrievable.
- Previous evidence assessments remain preserved.
- Deadline and applicability changes remain
  traceable.

### BR-CMP-047 - Historical Compliance Access

**Rule Statement**

Historical compliance information must remain
subject to effective access permissions and
approved historical relationship policies.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance History,
  User, Property Ownership, Tenancy Association
- **Requirement References:** FR-CMP-004,
  FR-IAM-009
- **User Story References:** US-CMP-010,
  US-CMP-011
- **Related Business Rules:** BR-IAM-039,
  BR-GLB-027

**Conditions**

- Historical association must not independently
  establish permanent compliance access.
- Former owners must not automatically receive
  subsequent compliance information.
- Former tenants must not automatically receive
  unrelated subsequent tenancy information.
- Current stakeholders must not automatically
  receive confidential historical information
  concerning unrelated stakeholders.
- Historical access must follow an approved
  disclosure policy.

**Exceptions**

Approved legal disclosure and personal
information access procedures may establish
additional eligibility.

**Violation Handling**

Deny unsupported historical compliance access.

**Verification Criteria**

- Authorised users can retrieve permitted history.
- Former stakeholders cannot retrieve unrelated
  subsequent records.
- Confidential historical information remains
  protected.

### BR-CMP-048 - Compliance Record Retention and Disposal

**Rule Statement**

Compliance records and associated evidence must
be retained and disposed of according to approved
retention, privacy and preservation policies.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Regulatory Obligation, Compliance Evidence
- **Requirement References:** FR-CMP-004,
  DR-RET-001, DR-RET-003, NFR-PRV-005
- **User Story References:** US-CMP-010,
  US-CMP-011
- **Related Business Rules:** BR-GLB-031,
  BR-GLB-032

**Conditions**

- Retention periods must be explicitly defined.
- Records subject to preservation obligations
  must not be prematurely disposed of.
- Document expiry must not establish immediate
  disposal eligibility.
- Obligation completion must not establish
  immediate disposal eligibility.
- Property archival must not automatically
  delete compliance history.
- Disposal must remain authorised and attributable.

Retention periods must be validated against
applicable legal and organisational requirements.

**Exceptions**

Approved legal preservation obligations may
suspend ordinary disposal eligibility.

**Violation Handling**

Reject unauthorised or premature disposal.

**Verification Criteria**

- Required historical records remain retained.
- Expired documents are not automatically deleted.
- Property archival preserves compliance history.
- Approved disposal remains accountable.

### BR-CMP-049 - Compliance Administrative Accountability

**Rule Statement**

Designated significant compliance operations
must establish attributable historical activity
information.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Regulatory Obligation, Compliance Evidence,
  Audit Event
- **Requirement References:** FR-CMP-004,
  DR-AUD-001, DR-AUD-002
- **User Story References:** US-CMP-011
- **Related Business Rules:** BR-GLB-033,
  BR-GLB-034

**Conditions**

Significant operations include applicable:

- Document registration.
- Significant document correction.
- Document replacement.
- Document withdrawal.
- Obligation establishment.
- Applicability assessment.
- Responsibility assignment.
- Regulatory source modification.
- Deadline modification.
- Evidence association.
- Evidence acceptance or rejection.
- Obligation completion.
- Obligation cancellation.
- Obligation reopening.
- Historical record disposal.

Activity information must identify the
responsible actor, affected resource,
operation, timestamp and applicable outcome.

**Exceptions**

Routine read operations may follow a separately
approved audit coverage policy.

**Violation Handling**

Prevent designated successful operations from
becoming effective without required
accountability information.

**Verification Criteria**

- Significant operations establish required
  activity information.
- Failed operations do not establish misleading
  success records.
- Historical activity information remains
  protected.

## 13. Compliance Operational Consistency

### BR-CMP-050 - Compliance Operation Atomicity

**Rule Statement**

Compliance operations affecting multiple dependent
business records must complete atomically wherever
partial completion would establish inconsistent
business information.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Regulatory Obligation, Compliance Evidence
- **Requirement References:** NFR-REL-001
- **User Story References:** US-CMP-002,
  US-CMP-006, US-CMP-007, US-CMP-008
- **Related Business Rules:** BR-GLB-021

**Conditions**

Applicable atomic operations include:

- Document replacement and replacement history.
- Document withdrawal and required status history.
- Applicability assessment and assessment history.
- Evidence assessment and required accountability.
- Obligation completion and completion information.
- Deadline modification and required deadline history.
- Obligation reopening and required status history.

External file storage and reminder delivery
may require separate consistency and recovery
procedures.

Database rollback must not be assumed to
automatically reverse external storage or
delivery operations.

**Exceptions**

Independent external operations may occur
separately where business integrity remains
preserved.

**Violation Handling**

Prevent incomplete or inconsistent compliance
operations from becoming authoritative.

**Verification Criteria**

- Failed replacement preserves previous valid
  document information.
- Failed completion does not establish a
  completed obligation.
- Failed deadline modification preserves the
  previous effective deadline.
- External storage failures do not expose
  incomplete documents as available.

### BR-CMP-051 - Concurrent Compliance Operation Consistency

**Rule Statement**

Concurrent compliance operations must preserve
applicable lifecycle, association, evidence and
historical integrity constraints.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Regulatory Obligation, Compliance Evidence,
  Reminder
- **Requirement References:** NFR-REL-002
- **User Story References:** US-CMP-002,
  US-CMP-006, US-CMP-007, US-CMP-008,
  US-CMP-009
- **Related Business Rules:** BR-GLB-022

**Conditions**

Consistency must be preserved during concurrent:

- Document replacement.
- Document withdrawal and evidence assessment.
- Obligation completion and cancellation.
- Obligation completion and evidence modification.
- Obligation completion and deadline modification.
- Obligation reopening.
- Equivalent evidence association creation.
- Recurring obligation generation.
- Reminder generation.
- Property archival and obligation establishment.

Conflicting operations must not silently
overwrite protected changes.

**Exceptions**

None.

**Violation Handling**

Reject or safely resolve conflicting operations.

**Verification Criteria**

- Concurrent operations preserve valid states.
- Completion evaluates consistent evidence
  information.
- Duplicate equivalent associations are prevented.
- Concurrent reminder processing preserves
  logical uniqueness.

### BR-CMP-052 - Duplicate Compliance Operation Prevention

**Rule Statement**

Repeated execution of the same identifiable
compliance operation must not establish duplicate
unintended business consequences.

**Attributes**

- **Category:** Structural Constraint
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Compliance Document,
  Regulatory Obligation, Compliance Evidence,
  Compliance Operation
- **Requirement References:** NFR-REL-003
- **User Story References:** US-CMP-001,
  US-CMP-004, US-CMP-006, US-CMP-007
- **Related Business Rules:** BR-GLB-023

**Conditions**

Duplicate-operation prevention applies to
applicable:

- Document registration.
- Document replacement.
- Obligation establishment.
- Evidence association.
- Obligation completion.
- Obligation cancellation.
- Obligation reopening.
- Recurring occurrence generation.

Distinct legitimate compliance records must
not be treated as duplicates solely because
they concern the same resource or classification.

**Exceptions**

Separate authorised operations may establish
independent compliance records.

**Violation Handling**

Return the existing logical operation result
or reject conflicting operation identity reuse.

**Verification Criteria**

- Retried registration does not create unintended
  duplicate documents.
- Retried obligation creation does not create
  unintended duplicate obligations.
- Retried completion does not create duplicate
  effective transitions.
- Distinct legitimate occurrences remain
  independently recordable.

## 14. Lifecycle Specifications

### 14.1 Compliance Document Lifecycle

The proposed compliance document lifecycle is:

```mermaid
stateDiagram-v2
    [*] --> Registered

    Registered --> Superseded: Replace
    Registered --> Withdrawn: Withdraw

    Superseded --> [*]
    Withdrawn --> [*]
```

| Current State | Operation | Resulting State | Preconditions                                           |
|---------------|-----------|-----------------|---------------------------------------------------------|
| None          | Register  | Registered      | Valid document content, metadata and authority          |
| Registered    | Replace   | Superseded      | Eligible replacement and valid replacement relationship |
| Registered    | Withdraw  | Withdrawn       | Authorised withdrawal and valid reason                  |

Superseded and Withdrawn are proposed terminal
operational states.

Historical correction procedures remain
independently governed.

Document expiry does not independently establish
a lifecycle transition.

### 14.2 Regulatory Obligation Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open

    Open --> InProgress: Commence
    Open --> Completed: Immediate completion
    Open --> Cancelled: Cancel

    InProgress --> Completed: Complete
    InProgress --> Cancelled: Cancel

    Completed --> Open: Reopen
    Cancelled --> Open: Reopen
```

| Current State | Operation | Resulting State | Preconditions                          |
|---------------|-----------|-----------------|----------------------------------------|
| None          | Establish | Open            | Valid obligation information           |
| Open          | Commence  | In Progress     | Applicable authority and eligibility   |
| Open          | Complete  | Completed       | All applicable completion requirements |
| Open          | Cancel    | Cancelled       | Valid cancellation justification       |
| In Progress   | Complete  | Completed       | All applicable completion requirements |
| In Progress   | Cancel    | Cancelled       | Valid cancellation justification       |
| Completed     | Reopen    | Open            | Approved reopening justification       |
| Cancelled     | Reopen    | Open            | Approved reopening justification       |

Reopening must preserve previous lifecycle
outcomes.

### 14.3 Evidence Assessment Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PendingReview

    PendingReview --> Accepted: Accept evidence
    PendingReview --> Rejected: Reject evidence

    Accepted --> PendingReview: Reassess
    Rejected --> PendingReview: Reassess
```

| Current State  | Operation             | Resulting State |
|----------------|-----------------------|-----------------|
| None           | Associate evidence    | Pending Review  |
| Pending Review | Accept                | Accepted        |
| Pending Review | Reject                | Rejected        |
| Accepted       | Initiate reassessment | Pending Review  |
| Rejected       | Initiate reassessment | Pending Review  |

Evidence reassessment must preserve previous
assessment outcomes.

Reassessment of evidence supporting a completed
obligation must not silently erase the original
completion assessment.

### 14.4 Lifecycle Independence

Compliance management must distinguish:

- Document lifecycle state.
- Document temporal classification.
- Obligation lifecycle state.
- Obligation applicability classification.
- Evidence assessment outcome.
- Current overdue classification.
- Historical completion timeliness.
- Reminder delivery outcome.

These concepts must not be combined into a
single ambiguous compliance status.

## 15. Conceptual Domain Relationships

### 15.1 Compliance Domain Relationships

The following diagram represents proposed
conceptual business relationships rather than
a final database schema.

```mermaid
erDiagram
    AGENCY ||--o{ COMPLIANCE_DOCUMENT : owns
    AGENCY ||--o{ REGULATORY_OBLIGATION : owns

    PROPERTY o|--o{ COMPLIANCE_DOCUMENT : concerns
    RENTAL_UNIT o|--o{ COMPLIANCE_DOCUMENT : concerns
    TENANCY o|--o{ COMPLIANCE_DOCUMENT : concerns

    PROPERTY o|--o{ REGULATORY_OBLIGATION : concerns
    RENTAL_UNIT o|--o{ REGULATORY_OBLIGATION : concerns
    TENANCY o|--o{ REGULATORY_OBLIGATION : concerns

    REGULATORY_SOURCE ||--o{ REGULATORY_OBLIGATION : informs

    COMPLIANCE_DOCUMENT ||--o{ DOCUMENT_REVISION : retains
    COMPLIANCE_DOCUMENT ||--o{ DOCUMENT_STATUS_HISTORY : retains

    REGULATORY_OBLIGATION ||--o{ APPLICABILITY_ASSESSMENT : retains
    REGULATORY_OBLIGATION ||--o{ OBLIGATION_ASSIGNMENT : retains
    REGULATORY_OBLIGATION ||--o{ DEADLINE_HISTORY : retains
    REGULATORY_OBLIGATION ||--o{ OBLIGATION_STATUS_HISTORY : retains
    REGULATORY_OBLIGATION ||--o{ OBLIGATION_COMPLETION : retains

    REGULATORY_OBLIGATION ||--o{ COMPLIANCE_EVIDENCE : requires
    COMPLIANCE_DOCUMENT ||--o{ COMPLIANCE_EVIDENCE : supports

    COMPLIANCE_EVIDENCE ||--o{ EVIDENCE_ASSESSMENT : retains

    RECURRENCE_DEFINITION o|--o{ REGULATORY_OBLIGATION : generates

    REGULATORY_OBLIGATION o|--o{ REMINDER : triggers
    COMPLIANCE_DOCUMENT o|--o{ REMINDER : triggers

    USER ||--o{ OBLIGATION_ASSIGNMENT : receives
    USER ||--o{ REMINDER : receives
```

The optional resource associations represent
alternative or contextual compliance scopes.

The final domain model must enforce their
applicable combination constraints.

Each reminder must identify one supported
originating compliance record.

### 15.2 Relationship Constraints

| Relationship                                      | Proposed Cardinality |
|---------------------------------------------------|----------------------|
| Agency to Compliance Document                     | One-to-many          |
| Agency to Regulatory Obligation                   | One-to-many          |
| Regulatory Source to Regulatory Obligation        | One-to-many          |
| Compliance Document to Document Revision          | One-to-many          |
| Regulatory Obligation to Applicability Assessment | One-to-many          |
| Regulatory Obligation to Historical Assignment    | One-to-many          |
| Regulatory Obligation to Deadline History         | One-to-many          |
| Regulatory Obligation to Completion Record        | One-to-many          |
| Regulatory Obligation to Compliance Document      | Many-to-many         |
| Compliance Evidence to Evidence Assessment        | One-to-many          |
| Recurrence Definition to Obligation Occurrence    | One-to-many          |
| Compliance Document to Reminder                   | One-to-many          |
| Regulatory Obligation to Reminder                 | One-to-many          |

Multiple historical completion records may exist
where an obligation has been reopened and
subsequently completed again.

Only the applicable effective completion outcome
may represent the current completed state.

## 16. Compliance Documentation Policies

### 16.1 Document Lifecycle and Temporal Validity

Document lifecycle and temporal classification
represent independent business concepts.

| Lifecycle State | Temporal Classification | Interpretation                                                                 |
|-----------------|-------------------------|--------------------------------------------------------------------------------|
| Registered      | Within Validity Period  | Registered document within its recorded validity period.                       |
| Registered      | Expired                 | Registered document whose recorded validity period has elapsed.                |
| Registered      | Unknown                 | Registered document with insufficient validity information.                    |
| Registered      | Not Yet Effective       | Registered document whose effective period has not commenced.                  |
| Superseded      | Within Validity Period  | Historically replaced document whose recorded validity period has not elapsed. |
| Withdrawn       | Within Validity Period  | Withdrawn document that remains within its recorded validity period.           |

A document may remain within its recorded
validity period while being unsuitable for
current operational use.

### 16.2 Proposed Expiry Calculation

Under the proposed inclusive expiry date policy:

    Is Expired =
        Expiry Date Exists
        AND Current Business Date > Expiry Date

Example:

    Expiry Date = 2027-06-30

| Evaluation Date | Expired |
|-----------------|---------|
| 2027-06-29      | No      |
| 2027-06-30      | No      |
| 2027-07-01      | Yes     |

Where an authoritative document specifies a
different expiry boundary, its approved
interpretation must take precedence.

### 16.3 Document Replacement Example

| Attribute      | Original Document | Replacement Document |
|----------------|-------------------|----------------------|
| Identity       | DOC-001           | DOC-002              |
| Issue Date     | 2026-07-01        | 2027-06-20           |
| Effective Date | 2026-07-01        | 2027-07-01           |
| Expiry Date    | 2027-06-30        | 2028-06-30           |

The replacement may be registered before its
effective commencement date.

Under the proposed policy, registering the
replacement must not prematurely remove an
otherwise eligible original document from
current operational use.

The original document becomes Superseded when
the approved replacement operation becomes
effective.

Historical obligations supported by DOC-001
must retain their original evidence associations.

### 16.4 Document Authenticity and Suitability

The following questions must be assessed
independently:

| Question                                          | Applicable Concept        |
|---------------------------------------------------|---------------------------|
| Has the document been successfully uploaded?      | Registration              |
| Is the file supported and safely stored?          | Content validation        |
| Is the document within its recorded dates?        | Temporal classification   |
| Does the document cover the relevant resource?    | Resource suitability      |
| Has it been accepted for a particular obligation? | Evidence assessment       |
| Is the document genuine?                          | Authenticity verification |
| Does it satisfy applicable legal requirements?    | Regulatory assessment     |

Successful completion of one assessment must
not automatically establish the others.

## 17. Regulatory Obligation Policies

### 17.1 Applicability and Lifecycle Independence

| Applicability  | Lifecycle State | Interpretation                                                                                     |
|----------------|-----------------|----------------------------------------------------------------------------------------------------|
| Unassessed     | Open            | Obligation requires applicability review.                                                          |
| Applicable     | Open            | Applicable obligation remains outstanding.                                                         |
| Applicable     | In Progress     | Activities addressing the obligation are underway.                                                 |
| Applicable     | Completed       | Internal completion has been recorded.                                                             |
| Not Applicable | Open            | Obligation has been assessed as not applicable and is excluded from applicable outstanding counts. |
| Applicable     | Cancelled       | Internal tracking has been discontinued; underlying legal applicability may remain.                |

The final lifecycle and applicability combination
policy must define any additional restrictions.

### 17.2 Proposed Obligation Completion Workflow

```mermaid
flowchart TD
    A[Establish obligation] --> B[Review regulatory source]
    B --> C[Assess applicability]

    C --> D{Applicable?}

    D -->|Unassessed| E[Retain for review]
    D -->|No| F[Record not applicable assessment]
    D -->|Yes| G[Establish completion requirements]

    G --> H[Perform required activities]
    H --> I[Associate supporting evidence]
    I --> J[Assess evidence suitability]

    J --> K{Requirements satisfied?}

    K -->|No| L[Continue assessment or corrective activity]
    L --> H

    K -->|Yes| M[Record authorised completion]
    M --> N[Preserve completion history]
```

The workflow represents internal operational
tracking rather than a legally certified
compliance assessment.

### 17.3 Evidence Assessment Example

A property has two tracked regulatory
obligations.

| Obligation   | Evidence Requirement                                   |
|--------------|--------------------------------------------------------|
| Obligation A | Documentation covering a specified assessment period.  |
| Obligation B | Documentation concerning a separate safety assessment. |

A document accepted for Obligation A must
not automatically satisfy Obligation B.

Each evidence association must receive its
own applicable suitability assessment.

### 17.4 Recurring Obligation Occurrences

Where recurrence is supported, independent
occurrences must remain distinguishable.

Example:

| Occurrence | Due Date   | Lifecycle State |
|------------|------------|-----------------|
| OCC-001    | 2027-06-30 | Completed       |
| OCC-002    | 2028-06-30 | Open            |
| OCC-003    | 2029-06-30 | Open            |

Completing OCC-001 must not modify the
completion states of OCC-002 or OCC-003.

The example uses an illustrative annual
recurrence and does not establish a statutory
inspection or certification frequency.

### 17.5 Recurrence Calculation Policies

Potential recurrence calculation methods
include:

- Fixed calendar recurrence.
- Recurrence based on an authoritative due date.
- Recurrence based on a qualifying assessment date.
- Recurrence based on document expiry.
- Manually established subsequent occurrences.

The applicable method must be explicitly
defined.

A universal recurrence calculation based on
the previous completion date must not be
assumed.

Automated recurrence generation requires
separate scope confirmation.

## 18. Deadline and Reminder Policies

### 18.1 Current Overdue Classification

The proposed date-based overdue calculation is:

    Is Overdue =
        Due Date Exists
        AND Current Business Date > Due Date
        AND Applicability = Applicable
        AND Status IN (Open, In Progress)

Example evaluation date:

    Current Business Date = 2027-07-15

| Obligation | Due Date   | Applicability  | State       | Overdue |
|------------|------------|----------------|-------------|---------|
| A          | 2027-07-14 | Applicable     | Open        | Yes     |
| B          | 2027-07-15 | Applicable     | In Progress | No      |
| C          | 2027-07-20 | Applicable     | Open        | No      |
| D          | 2027-07-10 | Applicable     | Completed   | No      |
| E          | None       | Applicable     | Open        | No      |
| F          | 2027-07-10 | Not Applicable | Open        | No      |
| G          | 2027-07-10 | Unassessed     | Open        | No      |
| H          | 2027-07-10 | Applicable     | Cancelled   | No      |

Obligation G requires applicability review.

Obligation H must not be interpreted as
having no underlying legal risk merely
because internal tracking was cancelled.

### 18.2 Historical Completion Timeliness

Example:

    Effective Due Date = 2027-07-10

    Completion Business Date = 2027-07-12

    Days Late = 2

The obligation may therefore be:

- Currently Completed.
- Not currently overdue.
- Historically completed late.

These classifications must remain independently
distinguishable.

### 18.3 Proposed Reminder Schedule

For an obligation due on 2027-07-31:

| Reminder Event          | Scheduled Date |
|-------------------------|----------------|
| 30 days before deadline | 2027-07-01     |
| 7 days before deadline  | 2027-07-24     |
| On deadline             | 2027-07-31     |
| Overdue reminder        | 2027-08-01     |

These dates represent illustrative operational
reminder configuration.

They do not establish statutory notice periods.

### 18.4 Deadline Modification and Reminder Consistency

Example:

    Original Due Date = 2027-07-31

    Replacement Due Date = 2027-08-15

Following an authorised deadline modification:

- Original deadline information remains historical.
- Pending reminders based on the original deadline
  must be invalidated or updated.
- New reminder occurrences must use the effective
  replacement deadline.
- Previously delivered reminders remain historically
  identifiable.
- The modification must not be represented as
  regulatory approval of an extension.

### 18.5 Reminder Delivery Outcomes

Reminder delivery must distinguish applicable:

- Pending delivery.
- Successful delivery.
- Failed delivery.
- Suppressed delivery.
- Cancelled delivery.

Successful delivery does not necessarily
establish that the recipient has read or
acknowledged the reminder.

Reminder acknowledgement does not establish
completion of the referenced obligation.

## 19. Compliance Information Access Policies

### 19.1 Proposed Access Matrix

| Capability                       | Agency Administrator | Property Manager | Property Owner                 | Tenant                        | Contractor    |
|----------------------------------|----------------------|------------------|--------------------------------|-------------------------------|---------------|
| Register compliance documents    | With permission      | With permission  | No by default                  | No                            | No            |
| View compliance documents        | Authorised scope     | Authorised scope | Permitted property information | Permitted tenancy information | No by default |
| Modify document metadata         | With permission      | With permission  | No                             | No                            | No            |
| Replace documents                | With permission      | With permission  | No                             | No                            | No            |
| Withdraw documents               | With permission      | With permission  | No                             | No                            | No            |
| Establish regulatory obligations | With permission      | With permission  | No                             | No                            | No            |
| Assess applicability             | With permission      | With permission  | No                             | No                            | No            |
| Manage obligation deadlines      | With permission      | With permission  | No                             | No                            | No            |
| Associate supporting evidence    | With permission      | With permission  | No by default                  | No                            | No by default |
| Assess evidence                  | With permission      | With permission  | No                             | No                            | No            |
| Complete obligations             | With permission      | With permission  | No                             | No                            | No            |
| View compliance history          | Authorised scope     | Authorised scope | Permitted information          | Permitted information         | No by default |
| Receive compliance reminders     | Eligible scope       | Eligible scope   | Where explicitly authorised    | Where explicitly authorised   | No by default |

This matrix establishes proposed conceptual
business access boundaries.

The final permission matrix must be established
during security design.

### 19.2 Stakeholder Information Restrictions

Property ownership must not independently
establish unrestricted access to:

- Confidential tenant documentation.
- Internal agency compliance assessments.
- Unrelated property compliance records.
- Confidential regulatory communications.
- Personal information contained in evidence.

Tenancy association must not independently
establish access to:

- Unrelated property obligations.
- Confidential owner documentation.
- Internal agency records.
- Other tenancy compliance evidence.

Contractor assignment must not independently
establish unrestricted compliance document
access.

Contractors should ordinarily provide supporting
maintenance information through their authorised
maintenance workflows.

### 19.3 Platform Administrative Access

Platform administrative permissions must not
automatically establish unrestricted compliance
document or evidence access.

Compliance information remains subject to
applicable platform administration and user
access management business rules.

## 20. Historical Preservation Policies

### 20.1 Historical Record Corrections

The proposed correction policy distinguishes:

| Operation                                | Treatment                                          |
|------------------------------------------|----------------------------------------------------|
| Modify eligible current metadata         | Authorised modification with applicable history    |
| Correct a recorded issue date            | Attributable metadata correction                   |
| Register a renewed certificate           | New document identity and replacement relationship |
| Change an obligation deadline            | New effective deadline with preserved history      |
| Correct a completed obligation           | Controlled correction or reopening                 |
| Record a subsequent recurring obligation | New independent obligation occurrence              |
| Reassess previously accepted evidence    | New assessment preserving previous outcomes        |
| Dispose of retained information          | Approved retention and disposal procedure          |

Historical corrections must not silently
replace previous effective business information.

### 20.2 Subsequent Evidence Expiry

A document may legitimately support an
obligation at completion and expire later.

Example:

    Document Expiry Date = 2027-06-30

    Obligation Completion Date = 2027-06-15

    Current Business Date = 2027-07-10

The document is currently expired.

Its later expiry does not independently
invalidate the historical completion outcome.

Where the underlying obligation requires
continuous coverage, the expiry may require
a new assessment or obligation occurrence
under the applicable approved policy.

### 20.3 Resource Lifecycle Changes

The following operations must preserve required
compliance history:

- Property archival.
- Rental unit archival.
- Tenancy termination.
- Ownership relationship termination.
- Property manager reassignment.
- Agency membership removal.
- User account suspension.
- Agency account suspension.

Outstanding obligations affected by resource
lifecycle changes must follow an approved
review, reassignment or cancellation policy.

Resource archival must not automatically
establish regulatory exemption.

## 21. Requirement Traceability

### 21.1 Functional Requirement Traceability

| Requirement | Principal Business Rule References                                                                                                                 |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| FR-CMP-001  | BR-CMP-001–017                                                                                                                                     |
| FR-CMP-002  | BR-CMP-018–034, BR-CMP-039, BR-CMP-045                                                                                                             |
| FR-CMP-003  | BR-CMP-035–044                                                                                                                                     |
| FR-CMP-004  | BR-CMP-014, BR-CMP-015, BR-CMP-021, BR-CMP-026, BR-CMP-027, BR-CMP-031, BR-CMP-033, BR-CMP-034, BR-CMP-036, BR-CMP-038, BR-CMP-039, BR-CMP-045–049 |
| FR-AGY-009  | BR-CMP-002                                                                                                                                         |
| FR-IAM-007  | BR-CMP-004                                                                                                                                         |
| FR-IAM-009  | BR-CMP-004, BR-CMP-017, BR-CMP-023, BR-CMP-041, BR-CMP-047                                                                                         |
| FR-COM-005  | BR-CMP-040–042, BR-CMP-044                                                                                                                         |

### 21.2 Cross-Cutting Requirement Traceability

| Requirement | Principal Business Rule References                                     |
|-------------|------------------------------------------------------------------------|
| NFR-SEC-006 | BR-CMP-008                                                             |
| NFR-PRV-002 | BR-CMP-017                                                             |
| NFR-PRV-005 | BR-CMP-048                                                             |
| NFR-REL-001 | BR-CMP-050                                                             |
| NFR-REL-002 | BR-CMP-051                                                             |
| NFR-REL-003 | BR-CMP-043, BR-CMP-052                                                 |
| DR-STO-002  | BR-CMP-008                                                             |
| DR-STO-004  | BR-CMP-009, BR-CMP-010, BR-CMP-035                                     |
| DR-INT-001  | BR-CMP-001, BR-CMP-018                                                 |
| DR-INT-002  | BR-CMP-028                                                             |
| DR-INT-004  | BR-CMP-003, BR-CMP-028                                                 |
| DR-ISO-001  | BR-CMP-002                                                             |
| DR-VAL-001  | BR-CMP-007                                                             |
| DR-VAL-003  | BR-CMP-007                                                             |
| DR-VAL-004  | BR-CMP-009, BR-CMP-010                                                 |
| DR-RET-001  | BR-CMP-048                                                             |
| DR-RET-002  | BR-CMP-014, BR-CMP-031, BR-CMP-046                                     |
| DR-RET-003  | BR-CMP-048                                                             |
| DR-AUD-001  | BR-CMP-033, BR-CMP-049                                                 |
| DR-AUD-002  | BR-CMP-013, BR-CMP-024, BR-CMP-031, BR-CMP-033, BR-CMP-046, BR-CMP-049 |

### 21.3 User Story Traceability

| User Story | Principal Business Rule References                                                                                         |
|------------|----------------------------------------------------------------------------------------------------------------------------|
| US-CMP-001 | BR-CMP-001–008, BR-CMP-012, BR-CMP-016, BR-CMP-052                                                                         |
| US-CMP-002 | BR-CMP-006, BR-CMP-007, BR-CMP-011–015, BR-CMP-017, BR-CMP-050, BR-CMP-051                                                 |
| US-CMP-003 | BR-CMP-009–011, BR-CMP-013                                                                                                 |
| US-CMP-004 | BR-CMP-001–004, BR-CMP-018–023, BR-CMP-025, BR-CMP-039, BR-CMP-052                                                         |
| US-CMP-005 | BR-CMP-004, BR-CMP-020, BR-CMP-022–027                                                                                     |
| US-CMP-006 | BR-CMP-016, BR-CMP-028–031, BR-CMP-045, BR-CMP-050–052                                                                     |
| US-CMP-007 | BR-CMP-025, BR-CMP-029, BR-CMP-030, BR-CMP-032–034, BR-CMP-045, BR-CMP-050–052                                             |
| US-CMP-008 | BR-CMP-035–039, BR-CMP-042, BR-CMP-050, BR-CMP-051                                                                         |
| US-CMP-009 | BR-CMP-040–044, BR-CMP-051                                                                                                 |
| US-CMP-010 | BR-CMP-014, BR-CMP-031, BR-CMP-034, BR-CMP-039, BR-CMP-046–048                                                             |
| US-CMP-011 | BR-CMP-014, BR-CMP-015, BR-CMP-021, BR-CMP-026, BR-CMP-027, BR-CMP-031, BR-CMP-033, BR-CMP-036, BR-CMP-038, BR-CMP-046–049 |

Cross-domain business rules remain applicable
even where they are not repeated in these
traceability tables.

## 22. Domain Dependencies

### 22.1 Agency and Organisation Management

Compliance management depends on:

- Valid agency accounts.
- Organisational ownership.
- Agency membership.
- Organisational data isolation.
- Agency account eligibility.

### 22.2 User and Access Management

Compliance management depends on:

- Global user identities.
- Authentication.
- Role-based access control.
- Resource-level authorisation.
- Stakeholder associations.
- Effective access revocation.

### 22.3 Property and Portfolio Management

Compliance management depends on:

- Valid property records.
- Rental unit relationships.
- Property lifecycle eligibility.
- Property ownership relationships.
- Property manager assignments.

Property archival must preserve applicable
compliance history.

### 22.4 Tenancy Management

Tenancy-specific compliance management depends on:

- Valid tenancy records.
- Rental unit associations.
- Tenancy lifecycle information.
- Tenant associations.
- Historical tenancy relationships.

Tenancy termination must not automatically
establish compliance obligation completion.

### 22.5 Maintenance and Contractor Management

Maintenance information may support compliance
assessments through applicable:

- Maintenance requests.
- Work orders.
- Completion records.
- Contractor documentation.
- Supporting maintenance evidence.

Maintenance completion remains independently
governed.

### 22.6 Inspection Management

Inspection information may support compliance
assessments through applicable:

- Inspection records.
- Condition observations.
- Inspection findings.
- Supporting evidence.
- Follow-up outcomes.

Inspection completion must not independently
establish regulatory compliance.

Compliance management must not require the
inspection domain for obligations that can
be assessed independently.

### 22.7 Communication and Notifications

Compliance management may use communication
functionality for:

- Approaching deadline reminders.
- Overdue obligation reminders.
- Document expiry reminders.
- Responsibility notifications.
- Evidence review notifications.

Notification functionality must not bypass
compliance information access restrictions.

### 22.8 Reporting and Analytics

Compliance information may support future
reporting concerning:

- Applicable outstanding obligations.
- Completed obligations.
- Overdue obligations.
- Unassessed obligations.
- Expired documentation.
- Approaching document expiry.
- Historical completion timeliness.

Reporting must distinguish tracked operational
outcomes from legal compliance determinations.

## 23. Release and Enforcement Considerations

### 23.1 MVP Exclusion

Compliance management is outside the currently
defined MVP.

Mandatory MVP functionality must not depend
on compliance-specific documents, regulatory
obligations, evidence assessments or reminders.

In particular:

- Property registration must remain independently
  implementable.
- Tenancy creation must not require compliance
  obligation records under the current MVP scope.
- Maintenance requests must remain independently
  creatable.
- Property condition tracking must not depend
  on compliance assessments.

This software scope exclusion does not imply
that real-world regulatory obligations are
unnecessary.

### 23.2 Post-MVP Mandatory Functionality

Mandatory Post-MVP compliance capabilities include:

- Compliance document registration.
- Compliance document retrieval and management.
- Document issue and expiry information.
- Regulatory obligation establishment.
- Regulatory obligation management.
- Supporting compliance evidence.
- Regulatory obligation completion.
- Historical compliance retrieval.
- Historical evidence and status information.

### 23.3 Post-MVP Conditional Functionality

Conditional business rules govern applicable:

- Deadline management.
- Deadline modification.
- Overdue classifications.
- Historical completion timeliness.
- Recurring obligation handling.
- Compliance reminders.
- Reminder scheduling.
- Reminder recipient selection.
- Duplicate reminder prevention.
- Reminder delivery outcomes.

Conditional enforcement remains distinguishable
from requirement priority.

Once an applicable capability is implemented,
its business rules must be enforced whenever
their defined conditions are satisfied.

### 23.4 Regulatory Rule Validation

Jurisdiction-specific legal rules must not
be introduced solely through implementation
assumptions.

Any future automated regulatory rule enforcement
must establish:

- Applicable jurisdiction.
- Authoritative regulatory source.
- Effective legislative or regulatory version.
- Applicability conditions.
- Relevant exceptions.
- Temporal interpretation.
- Evidence requirements.
- Approved verification criteria.

### 23.5 Implementation Dependency Independence

Compliance management should reuse established
domain capabilities rather than duplicate:

- User identity management.
- Organisational ownership.
- Property and rental unit records.
- Tenancy records.
- Document storage.
- Maintenance records.
- Inspection records.
- Notification delivery.
- Historical activity recording.

## 24. Unresolved Business Decisions

The following decisions require confirmation
before affected business rules are considered
final.

| Identifier | Decision                                          | Related Business Rules             | Proposed Direction                                                                | Status     |
|------------|---------------------------------------------------|------------------------------------|-----------------------------------------------------------------------------------|------------|
| BD-CMP-001 | Compliance resource scope                         | BR-CMP-003                         | Agency, property, rental unit and tenancy scopes                                  | Proposed   |
| BD-CMP-002 | Compliance document classification catalogue      | BR-CMP-006                         | Supported operational document categories                                         | Proposed   |
| BD-CMP-003 | Mandatory document metadata                       | BR-CMP-007                         | Common mandatory attributes with classification-specific additions                | Unresolved |
| BD-CMP-004 | Supported document content and upload limits      | BR-CMP-008                         | Approved image and document formats                                               | Unresolved |
| BD-CMP-005 | Historical metadata-only document registration    | BR-CMP-008                         | Controlled registration with explicit content limitations                         | Proposed   |
| BD-CMP-006 | Document issue and effective date requirements    | BR-CMP-009                         | Independently represented dates                                                   | Proposed   |
| BD-CMP-007 | Expiry boundary interpretation                    | BR-CMP-010                         | Inclusive stated expiry date unless authoritative information specifies otherwise | Proposed   |
| BD-CMP-008 | Unknown and non-expiring documentation            | BR-CMP-011                         | Explicitly distinguish both classifications                                       | Proposed   |
| BD-CMP-009 | Document lifecycle                                | BR-CMP-012                         | Registered, Superseded and Withdrawn                                              | Proposed   |
| BD-CMP-010 | Document revision and replacement distinction     | BR-CMP-013, BR-CMP-014             | Metadata corrections retain history; renewed documents receive new identities     | Proposed   |
| BD-CMP-011 | Effective document supersession timing            | BR-CMP-014                         | Explicit effective replacement operation                                          | Unresolved |
| BD-CMP-012 | Document withdrawal consequences                  | BR-CMP-015                         | Preserve historical evidence and reassess affected active obligations             | Proposed   |
| BD-CMP-013 | Document authenticity verification                | BR-CMP-016                         | No independent authenticity certification within current scope                    | Proposed   |
| BD-CMP-014 | Document disclosure restrictions                  | BR-CMP-017                         | Resource-level and information-level access                                       | Unresolved |
| BD-CMP-015 | Mandatory obligation attributes                   | BR-CMP-019                         | Scope, classification, source, applicability and accountability information       | Unresolved |
| BD-CMP-016 | Obligation classification catalogue               | BR-CMP-020                         | Operational regulatory obligation categories                                      | Proposed   |
| BD-CMP-017 | Regulatory source attribution requirements        | BR-CMP-021                         | Source, jurisdiction, version and review information                              | Unresolved |
| BD-CMP-018 | Applicability assessment model                    | BR-CMP-022                         | Unassessed, Applicable and Not Applicable                                         | Proposed   |
| BD-CMP-019 | Obligation responsibility cardinality             | BR-CMP-023                         | Zero or one active responsible agency user                                        | Proposed   |
| BD-CMP-020 | Obligation lifecycle                              | BR-CMP-025                         | Open, In Progress, Completed and Cancelled                                        | Proposed   |
| BD-CMP-021 | Obligation cancellation policy                    | BR-CMP-026                         | Attributable cancellation without implying legal exemption                        | Proposed   |
| BD-CMP-022 | Obligation reopening policy                       | BR-CMP-027                         | Controlled reopening with preserved previous outcomes                             | Proposed   |
| BD-CMP-023 | Document-to-obligation evidence cardinality       | BR-CMP-028                         | Many-to-many evidence associations                                                | Proposed   |
| BD-CMP-024 | Evidence assessment model                         | BR-CMP-029                         | Pending Review, Accepted and Rejected                                             | Proposed   |
| BD-CMP-025 | Evidence suitability and coverage requirements    | BR-CMP-029, BR-CMP-030             | Obligation-specific assessment policies                                           | Unresolved |
| BD-CMP-026 | Obligation completion requirements                | BR-CMP-032                         | Authorised assessment and applicable evidence                                     | Unresolved |
| BD-CMP-027 | Retrospective completion recording                | BR-CMP-033                         | Distinct completion date and recording timestamp                                  | Proposed   |
| BD-CMP-028 | Deadline representation                           | BR-CMP-035                         | Date-based deadlines with authoritative exceptions                                | Proposed   |
| BD-CMP-029 | Deadline modification authority                   | BR-CMP-036                         | Attributable changes preserving previous deadlines                                | Unresolved |
| BD-CMP-030 | Overdue classification                            | BR-CMP-037                         | Derived from deadline, applicability and lifecycle state                          | Proposed   |
| BD-CMP-031 | Recurring obligation support                      | BR-CMP-039                         | Independent occurrences; automation requires scope confirmation                   | Unresolved |
| BD-CMP-032 | Recurrence calculation methods                    | BR-CMP-039                         | Source-specific recurrence policies                                               | Unresolved |
| BD-CMP-033 | Reminder event coverage                           | BR-CMP-040                         | Deadline, expiry and review reminders                                             | Unresolved |
| BD-CMP-034 | Reminder recipient and escalation policies        | BR-CMP-041                         | Eligible responsible users and authorised agency recipients                       | Unresolved |
| BD-CMP-035 | Default reminder offsets                          | BR-CMP-042                         | Illustrative 30-day, 7-day, due-date and overdue reminders                        | Proposed   |
| BD-CMP-036 | Reminder deduplication and resending              | BR-CMP-043                         | Logical reminder identity and attributable resending                              | Proposed   |
| BD-CMP-037 | Historical stakeholder access                     | BR-CMP-047                         | Explicit historical relationship and disclosure policies                          | Unresolved |
| BD-CMP-038 | Compliance retention periods                      | BR-CMP-048                         | Validated legal and organisational retention schedules                            | Unresolved |
| BD-CMP-039 | Compliance audit coverage                         | BR-CMP-049                         | Significant document, obligation and evidence operations                          | Unresolved |
| BD-CMP-040 | Resource archival with outstanding obligations    | BR-CMP-045, BR-CMP-046, BR-CMP-051 | Explicit review, reassignment or cancellation policy                              | Unresolved |
| BD-CMP-041 | External storage and delivery consistency         | BR-CMP-050                         | Explicit failure recovery and cleanup procedures                                  | Unresolved |
| BD-CMP-042 | Jurisdiction-specific regulatory rule enforcement | BR-CMP-021, BR-CMP-022, BR-CMP-034 | Separately validated authoritative regulatory policies                            | Unresolved |

Unresolved decisions must not be silently
resolved through implementation choices.

Decisions affecting approved requirements,
release scope, legal obligations or security
policies must be reviewed against the
corresponding planning specifications.

## 25. Verification Summary

### 25.1 Compliance Documentation Verification

Verification must establish that:

- Documents possess stable unique identities.
- Documents remain organisationally isolated.
- Resource associations remain valid.
- Mandatory metadata is enforced.
- Unsupported file content is rejected.
- Issue and expiry information remains valid.
- Unknown expiry remains distinguishable from
  non-expiring documentation.
- Document replacement preserves history.
- Document withdrawal preserves history.
- Registration does not establish authenticity.

### 25.2 Regulatory Obligation Verification

Verification must establish that:

- Obligations possess stable unique identities.
- Obligation classifications remain supported.
- Source information remains attributable.
- Applicability assessments remain distinguishable.
- Responsibility assignments remain eligible.
- Valid lifecycle transitions succeed.
- Invalid transitions are rejected.
- Cancellation does not establish legal exemption.
- Reopening preserves previous outcomes.

### 25.3 Evidence and Completion Verification

Verification must establish that:

- Evidence associations remain valid.
- Cross-agency evidence associations are rejected.
- Evidence suitability is assessed independently.
- Mandatory evidence requirements are enforced.
- Temporal evidence requirements are enforced.
- Completion requires applicable authority.
- Completion information remains attributable.
- Historical evidence remains preserved.
- Internal completion does not establish legal
  compliance.

### 25.4 Deadline and Reminder Verification

Where deadline and reminder functionality is
implemented, verification must establish that:

- Deadlines remain valid.
- Deadline modifications preserve history.
- Overdue classifications remain consistent.
- Historical completion timeliness remains
  reproducible.
- Recurring occurrences remain independent.
- Reminders use effective dates.
- Reminder recipients remain eligible.
- Duplicate logical reminders are prevented.
- Delivery outcomes do not modify obligation
  completion or document validity.

### 25.5 Historical Access Verification

Verification must establish that:

- Historical compliance records remain retrievable
  by authorised users.
- Former stakeholders cannot retrieve unrelated
  subsequent records.
- Confidential compliance evidence remains protected.
- Resource archival preserves required history.
- Approved retention requirements remain enforceable.

### 25.6 Operational Consistency Verification

Verification must establish that:

- Failed operations do not establish partial
  business changes.
- Concurrent operations preserve valid lifecycle
  states.
- Concurrent completion evaluates consistent
  evidence information.
- Duplicate operations do not establish unintended
  duplicate records.
- Required historical activity information remains
  consistent with effective business operations.

### 25.7 Representative Business Scenarios

| Scenario                                                         | Expected Outcome                                                         |
|------------------------------------------------------------------|--------------------------------------------------------------------------|
| Agency registers a valid property compliance document            | Document is registered within the agency scope.                          |
| Agency associates documentation with another agency's property   | Operation is rejected.                                                   |
| Document expiry precedes its issue date                          | Temporal information is rejected.                                        |
| Document expiry is unknown                                       | Document is not automatically classified as non-expiring.                |
| Document remains within its recorded validity period             | No automatic authenticity or legal compliance conclusion is established. |
| Replacement certificate is registered                            | Original document remains historically identifiable.                     |
| Replacement certificate is not yet effective                     | Original document is not prematurely superseded solely by registration.  |
| Registered document expires                                      | Temporal classification changes without automatic deletion.              |
| Document is withdrawn                                            | Required historical evidence remains identifiable.                       |
| Obligation is established without confirmed applicability        | Obligation remains identifiable as Unassessed.                           |
| Obligation is assessed as Not Applicable                         | It is not represented as Completed.                                      |
| Responsible user belongs to another agency                       | Assignment is rejected.                                                  |
| Evidence is associated with an unrelated property obligation     | Association is rejected.                                                 |
| Document is accepted for one obligation                          | Acceptance does not automatically extend to another obligation.          |
| Mandatory evidence is missing                                    | Obligation completion is rejected.                                       |
| Evidence is rejected during assessment                           | Evidence does not satisfy mandatory completion requirements.             |
| Obligation is completed successfully                             | Internal completion and supporting evidence are preserved.               |
| All tracked obligations are completed                            | No unsupported comprehensive legal compliance conclusion is established. |
| Supporting document expires after obligation completion          | Historical completion is not automatically invalidated.                  |
| Completed obligation requires reassessment                       | Authorised reopening preserves previous completion history.              |
| Obligation is cancelled                                          | Cancellation does not establish legal exemption.                         |
| Applicable outstanding obligation passes its deadline            | Obligation is classified as overdue.                                     |
| Unassessed obligation passes its deadline                        | Obligation remains visible for applicability review.                     |
| Obligation is due today                                          | It is not overdue under the proposed date-based convention.              |
| Obligation is completed after its deadline                       | Historical late completion is recorded or derived.                       |
| Obligation deadline is modified                                  | Previous deadline remains historically identifiable.                     |
| Recurring obligation occurrence is completed                     | Subsequent occurrences remain independent.                               |
| Pending reminder references an obsolete deadline                 | Reminder is invalidated or updated.                                      |
| Reminder processing is retried                                   | No unintended duplicate logical reminder is established.                 |
| Reminder delivery fails                                          | Obligation deadline and lifecycle remain unchanged.                      |
| Maintenance work order is completed                              | Associated compliance obligation is not automatically completed.         |
| Inspection identifies a compliance concern                       | Regulatory non-compliance is not automatically established.              |
| Property containing historical compliance records is archived    | Required compliance history remains preserved.                           |
| Former owner requests unrelated subsequent compliance records    | Access is denied.                                                        |
| Obligation completion and evidence withdrawal occur concurrently | Applicable evidence and lifecycle integrity remain preserved.            |
| Obligation creation is retried                                   | No unintended duplicate obligation is established.                       |

## 26. Specification Maintenance

This document must be reviewed whenever changes
affect:

- Compliance resource scopes.
- Document classifications.
- Document metadata requirements.
- Document validity interpretation.
- Document replacement policies.
- Document withdrawal policies.
- Regulatory source attribution.
- Obligation applicability assessment.
- Obligation responsibility assignments.
- Obligation lifecycle definitions.
- Evidence association requirements.
- Evidence suitability requirements.
- Obligation completion requirements.
- Deadline interpretation.
- Recurrence policies.
- Reminder configuration.
- Compliance information access.
- Historical compliance preservation.
- Compliance retention requirements.
- Applicable regulatory requirements.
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
- Background processing workflows.
- Notification delivery.
- Reporting calculations.
- Automated verification scenarios.

Approved changes must remain traceable through
the applicable project change management process.
