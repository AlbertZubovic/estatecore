# 5. Data Requirements

[System Requirements](README.md)

This section defines the data requirements governing
the storage, integrity, isolation, validation, retention,
archival and auditability of information managed
within EstateCore.

Data requirements establish the constraints and
expectations necessary to ensure that operational,
financial and administrative information remains
accurate, consistent, secure and appropriately
managed throughout its lifecycle.

These requirements apply to all relevant information
managed by the system, including organisational,
user, property, tenancy, financial, maintenance
and administrative records.

Data requirements are documented in accordance with
the requirement conventions established in Section 2
and shall support the functional and non-functional
requirements established in Sections 3 and 4.

## 5.1 Data Storage

### DR-STO-001 - Persistent Data Storage

The system shall persist structured operational,
financial and administrative information within
a persistent data storage environment.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Storage Objectives
- **Verification Criteria:**
  - Operational records are persistently stored.
  - Stored records remain retrievable across
    application sessions and service restarts.
  - Each persistent record has a unique identifier
    within its applicable entity type.
  - Relationships between stored records can be
    represented and retrieved.
  - Persistent storage supports applicable data
    integrity and organisational isolation requirements.

### DR-STO-002 - Document and File Storage

The system shall support persistent storage of
uploaded documents and files associated with
operational records.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Data Storage Objectives
- **Verification Criteria:**
  - Supported documents and files are persistently stored.
  - Stored files are associated with their corresponding
    operational records.
  - File metadata includes the original filename,
    content type, file size and upload timestamp.
  - Stored files remain retrievable by authorised users.
  - File storage complies with applicable security,
    organisational isolation and retention requirements.
  - Stored files are included in applicable backup
    and recovery procedures.

### DR-STO-003 - Monetary Data Representation

The system shall store monetary values using exact
decimal representations to preserve financial accuracy
and prevent unintended precision loss.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Storage Objectives
- **Verification Criteria:**
  - Monetary values are represented using exact
    decimal precision.
  - Monetary amounts denominated in Australian dollars
    support precision to two decimal places.
  - Monetary values are stored without unintended
    rounding or precision loss.
  - Intermediate financial calculations preserve
    sufficient precision before rounding.
  - Financial rounding follows documented business rules.
  - Stored monetary values remain consistent across
    storage, retrieval and financial calculations.

### DR-STO-004 - Temporal Data Representation

The system shall store and represent dates, times
and temporal periods consistently to support accurate
operational processing and historical records.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Storage Objectives
- **Verification Criteria:**
  - Event timestamps are stored using a consistent
    Coordinated Universal Time (UTC) representation.
  - Date-only values are preserved independently
    of time zone conversions.
  - Temporal periods support applicable commencement
    and termination dates.
  - Stored timestamps can be represented in the
    applicable operational time zone.
  - Time zone conversions preserve the original
    chronological meaning of recorded events.
  - Temporal data remains consistent across storage,
    retrieval and application processing.
  
## 5.2 Data Integrity

### DR-INT-001 - Entity Integrity

The system shall maintain the integrity and
unambiguous identification of persistent entities
throughout their lifecycle.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Integrity Objectives
- **Verification Criteria:**
  - Each persistent entity has a non-null identifier.
  - Entity identifiers are unique within their
    applicable entity type.
  - Entity identifiers remain stable throughout
    the entity lifecycle.
  - Previously assigned identifiers are not reused
    for unrelated entities.
  - Operations that violate entity integrity
    constraints are rejected.

### DR-INT-002 - Referential Integrity

The system shall maintain valid references between
related entities to prevent invalid relationships
and unintended orphaned records.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Integrity Objectives
- **Verification Criteria:**
  - Entity references identify valid related entities.
  - Mandatory entity relationships cannot be absent.
  - References to nonexistent entities are rejected.
  - Entity modification and deletion operations
    preserve applicable referential integrity constraints.
  - Historical relationships remain valid where
    historical record preservation is required.

### DR-INT-003 - Data Uniqueness

The system shall enforce applicable uniqueness
constraints to prevent unintended duplication
of operational and administrative information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Integrity Objectives
- **Verification Criteria:**
  - Attributes requiring unique values are subject
    to documented uniqueness constraints.
  - User email addresses are unique according to
    documented normalisation rules.
  - Duplicate agency membership associations
    are prevented.
  - Duplicate stakeholder associations are prevented
    where prohibited by applicable business rules.
  - Uniqueness constraints remain effective during
    concurrent data modification operations.
  - Uniqueness is enforced within the appropriate
    global or organisational scope.

### DR-INT-004 - Domain Relationship Consistency

The system shall maintain consistent relationships
between operational entities in accordance with
documented domain constraints and business rules.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Integrity Objectives
- **Verification Criteria:**
  - Each rental unit is associated with a valid property.
  - Each tenancy is associated with a valid rental unit.
  - Tenant associations satisfy applicable tenancy
    relationship constraints.
  - Conflicting tenancy periods are prevented in
    accordance with documented business rules.
  - Property ownership and management associations
    reference valid and eligible entities.
  - Maintenance requests and work orders maintain
    valid operational relationships.
  - Entity relationships satisfy applicable
    organisational boundaries and cardinality constraints.

### DR-INT-005 - Financial Data Integrity

The system shall maintain accurate and internally
consistent financial records in accordance with
documented financial business rules.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Integrity Objectives
- **Verification Criteria:**
  - Rental charges reference valid rental obligations.
  - Duplicate rental charges are prevented.
  - Payment allocations reference valid payments
    and rental charges.
  - Payment allocations do not exceed available
    payment amounts or outstanding charge balances.
  - Outstanding rental balances reconcile with
    applicable charges, allocations and adjustments.
  - Financial adjustments maintain traceability
    to their original transactions.
  - Financial data integrity constraints remain
    effective during concurrent operations and
    transaction failures.

## 5.3 Data Isolation

### DR-ISO-001 - Organisational Data Ownership

The system shall maintain explicit organisational
ownership of agency-specific operational data to
establish unambiguous data isolation boundaries.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Isolation Objectives
- **Verification Criteria:**
  - Agency-specific operational records are associated
    with exactly one owning agency, either directly
    or through an unambiguous entity relationship.
  - Organisational ownership can be determined for
    every agency-specific operational record.
  - Agency-specific records cannot exist without
    a valid organisational ownership association.
  - Unauthorised changes to organisational ownership
    are prevented.
  - Historical records retain their applicable
    organisational ownership associations.

### DR-ISO-002 - Cross-Organisational Relationship Integrity

The system shall prevent relationships between
agency-specific entities belonging to different
organisational environments where such relationships
violate organisational data boundaries.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Isolation Objectives
- **Verification Criteria:**
  - Related agency-specific entities belong to
    the same organisational environment.
  - Cross-agency relationships between isolated
    operational records are rejected.
  - Property, tenancy, financial and maintenance
    relationships preserve organisational boundaries.
  - Shared platform-level entities may participate
    in multiple organisational environments through
    valid and authorised associations.
  - Concurrent data modification operations preserve
    organisational relationship integrity.

### DR-ISO-003 - Data Scope Classification

The system shall distinguish between platform-level,
agency-specific and user-specific information to
ensure that stored data is managed within its
appropriate isolation boundary.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Isolation Objectives
- **Verification Criteria:**
  - Persistent entity types have a documented
    data scope classification.
  - Agency-specific information remains associated
    with its owning organisational environment.
  - Platform-level information is distinguishable
    from agency-specific operational information.
  - User-specific information is associated with
    its corresponding user account.
  - Users associated with multiple agencies do not
    cause operational data from separate agencies
    to become combined or incorrectly associated.
  - Data scope classifications are documented
    within the system data dictionary.
  
## 5.4 Data Validation

### DR-VAL-001 - Mandatory Attribute Validation

The system shall validate the presence of mandatory
data attributes before accepting operational,
financial and administrative records.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Validation Objectives
- **Verification Criteria:**
  - Mandatory attributes are documented for each
    applicable entity type.
  - Records containing missing mandatory attributes
    are rejected.
  - Null, empty and whitespace-only values are rejected
    where meaningful values are required.
  - Conditionally mandatory attributes are validated
    according to applicable business rules.
  - Optional attributes may be omitted where permitted.

### DR-VAL-002 - Data Type and Format Validation

The system shall validate submitted information
against documented data types and supported
attribute formats.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Validation Objectives
- **Verification Criteria:**
  - Submitted values conform to their expected
    data types.
  - Email addresses conform to supported formats.
  - Date and time values conform to supported
    temporal representations.
  - Monetary values conform to applicable precision
    and representation requirements.
  - Attribute normalisation follows documented rules.
  - Unsupported data types and invalid formats
    are rejected.

### DR-VAL-003 - Attribute Constraint Validation

The system shall validate attribute values against
documented value constraints, permitted ranges
and supported classifications.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Validation Objectives
- **Verification Criteria:**
  - Text attributes satisfy applicable length constraints.
  - Numeric attributes satisfy applicable minimum
    and maximum value constraints.
  - Enumerated attributes contain supported values.
  - Monetary amounts satisfy applicable financial
    business rules.
  - Uploaded files satisfy supported file type
    and size constraints.
  - Values outside documented constraints are rejected.

### DR-VAL-004 - Cross-Attribute and Business Rule Validation

The system shall validate relationships and
dependencies between submitted attributes and
existing operational records in accordance with
documented business rules.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Validation Objectives
- **Verification Criteria:**
  - Temporal periods satisfy applicable commencement
    and termination date constraints.
  - Dependent attributes satisfy documented
    conditional requirements.
  - Submitted entity relationships satisfy applicable
    domain and organisational constraints.
  - Proposed financial operations satisfy applicable
    financial business rules.
  - Validation is enforced server-side regardless
    of the originating application interface.
  - Failed validation prevents invalid data from
    being committed to persistent storage.
  - Validation failures identify the applicable
    attributes or violated constraints without
    disclosing sensitive information.

## 5.5 Data Retention

### DR-RET-001 - Data Retention Policies

The system shall support documented data retention
policies governing the preservation of information
throughout its lifecycle.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Retention Objectives
- **Verification Criteria:**
  - Retention requirements are documented for each
    applicable data category.
  - Retention periods are established according to
    operational, legal and regulatory requirements.
  - Retention commencement conditions are documented
    for applicable data categories.
  - Records are not retained beyond their justified
    retention periods unless a valid exception applies.
  - Data retention policies are consistent with
    applicable privacy requirements.

### DR-RET-002 - Historical Record Preservation

The system shall preserve historical operational,
financial and administrative records necessary
to support accountability, reporting and
continuity of business operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Retention Objectives
- **Verification Criteria:**
  - Historical property and tenancy records are
    preserved throughout applicable retention periods.
  - Historical financial transactions and associated
    adjustments remain retrievable.
  - Completed and cancelled maintenance records
    remain available where retention is required.
  - Historical relationships remain identifiable
    following changes to associated active records.
  - Historical records remain accessible to
    appropriately authorised users.
  - Record archival does not prematurely terminate
    applicable retention obligations.

### DR-RET-003 - Retention Obligation Enforcement

The system shall enforce applicable data retention
obligations and prevent premature disposal of
information subject to mandatory preservation
requirements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Retention Objectives
- **Verification Criteria:**
  - Records subject to mandatory retention periods
    cannot be permanently deleted before those
    periods expire.
  - Records subject to applicable legal holds or
    preservation obligations remain protected
    from permanent deletion.
  - Agency membership removal, account closure
    and operational record archival do not override
    applicable retention obligations.
  - Retention exceptions are documented and
    subject to appropriate authorisation.
  - Records become eligible for disposal when
    applicable retention obligations have expired
    and no preservation exceptions remain.

## 5.6 Data Archival and Deletion

### DR-ARC-001 - Operational Record Archival

The system shall support archival of eligible
operational records that are no longer required
for active business operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Archival Objectives
- **Verification Criteria:**
  - Eligible operational records can be archived
    by authorised users.
  - Archived records are excluded from active
    operational views by default.
  - Archived records remain retrievable by
    appropriately authorised users.
  - Archival preserves applicable historical
    relationships and associated information.
  - Archival does not override applicable
    data retention obligations.
  - Archival operations are recorded for
    accountability purposes.

### DR-ARC-002 - Archived Record Restoration

The system shall support restoration of eligible
archived records to active operational use where
permitted by applicable business rules.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Data Archival Objectives
- **Verification Criteria:**
  - Eligible archived records can be restored
    by authorised users.
  - Restoration is subject to applicable data
    integrity and business rule constraints.
  - Restored records become available within
    applicable active operational views.
  - Restoration preserves historical information
    and organisational ownership associations.
  - Records that no longer satisfy restoration
    eligibility conditions cannot be restored.
  - Restoration operations are recorded for
    accountability purposes.

### DR-ARC-003 - Record Deletion Eligibility

The system shall restrict permanent record deletion
according to applicable business rules, data integrity
constraints and retention obligations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Deletion Objectives
- **Verification Criteria:**
  - Permanent deletion is restricted to
    appropriately authorised operations.
  - Records subject to mandatory retention
    obligations cannot be prematurely deleted.
  - Records subject to applicable preservation
    exceptions remain protected from deletion.
  - Deletion operations do not create invalid
    relationships or unintended orphaned records.
  - Financial records are protected against
    deletion that would compromise transaction
    history or financial reconciliation.
  - Deletion eligibility is evaluated before
    permanent disposal occurs.

### DR-ARC-004 - Secure Data Disposal

The system shall support secure disposal of
information that is no longer required and
has satisfied applicable retention obligations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Deletion Objectives
- **Verification Criteria:**
  - Eligible information can be permanently
    deleted or appropriately de-identified.
  - Permanently deleted information is no longer
    retrievable through application interfaces
    or active data storage.
  - Associated files and derived data are disposed
    of where required by applicable policies.
  - Backup copies are managed in accordance with
    documented backup retention policies.
  - Recovery procedures prevent disposed information
    from being unintentionally returned to active use.
  - Disposal operations are recorded without
    unnecessarily retaining the disposed information.
  - Disposal preserves the integrity of remaining
    operational and historical records.

## 5.7 Data Auditability

### DR-AUD-001 - Record Lifecycle Metadata

The system shall maintain appropriate lifecycle
metadata for persistent records to support
historical traceability and operational accountability.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Auditability Objectives
- **Verification Criteria:**
  - Applicable persistent records contain creation
    timestamps.
  - Modifiable records contain their most recent
    modification timestamps.
  - Applicable records identify the user or system
    process responsible for their creation and
    modification.
  - Lifecycle metadata accurately reflects
    corresponding operational events.
  - Lifecycle metadata is protected against
    unauthorised modification.
  - Lifecycle metadata follows applicable temporal
    data representation requirements.

### DR-AUD-002 - Historical Change Tracking

The system shall maintain historical records of
significant changes to operational, financial
and administrative information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Auditability Objectives
- **Verification Criteria:**
  - Significant auditable operations are documented.
  - Historical change records identify the affected
    entity, operation, responsible actor and timestamp.
  - Previous and resulting attribute values are
    preserved where required for historical traceability.
  - Historical change records retain applicable
    organisational ownership associations.
  - Historical change records are protected against
    unauthorised modification and deletion.
  - Historical change records remain retrievable
    throughout applicable retention periods.
  - Sensitive information is excluded or appropriately
    redacted from historical change records.

### DR-AUD-003 - Financial Transaction Traceability

The system shall maintain traceable financial
transaction records sufficient to reconstruct
financial activities and verify historical
financial balances.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Data Auditability Objectives
- **Verification Criteria:**
  - Financial transactions have unique identifiers.
  - Financial transactions identify their applicable
    organisational and operational associations.
  - Financial transactions record their effective
    dates, recording timestamps and responsible actors.
  - Payment allocations remain traceable to their
    originating payments and associated rental charges.
  - Financial adjustments and reversals reference
    their corresponding original transactions.
  - Original financial transaction information
    remains preserved following adjustments.
  - Historical financial balances can be reconstructed
    from applicable transaction records.
  - Financial transaction history is protected
    against unauthorised modification and deletion.
