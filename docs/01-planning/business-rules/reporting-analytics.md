# Reporting and Analytics Business Rules

[Business Rules Specification](README.md) | [Cross-Domain Business Rules](cross-domain.md) | [Functional Requirements](../requirements/functional/reporting-analytics.md) | [Epics, Features and User Stories](../user-stories/reporting-analytics.md)

## 1. Introduction

### 1.1 Purpose

This document defines the business rules governing
reporting and analytics within EstateCore.

These rules establish how operational and financial
information must be selected, aggregated, calculated,
classified, presented and retrieved.

The specification ensures that reporting information
remains accurate, reproducible, organisationally
isolated and consistent with authoritative business
records.

### 1.2 Scope

This specification covers:

- Reporting organisational scope.
- Reporting authorisation.
- Authoritative reporting data sources.
- Reporting periods and evaluation dates.
- Reporting filters.
- Historical reporting.
- Financial reporting.
- Financial reconciliation.
- Rental charge and payment aggregation.
- Outstanding rental balance reporting.
- Property income and expense reporting.
- Portfolio performance reporting.
- Property and rental unit occupancy reporting.
- Maintenance activity reporting.
- Maintenance performance metrics.
- Agency operational reporting.
- Role-specific operational dashboards.
- Reporting data freshness.
- Reporting consistency and accountability.

The following capabilities are outside the currently
defined reporting scope:

- Predictive financial modelling.
- Automated investment recommendations.
- Automated property valuations.
- Machine learning-based forecasting.
- External market intelligence.
- Regulated trust accounting statements.
- Statutory financial statement certification.
- Custom business intelligence query builders.

### 1.3 Associated Epic

- **Epic:** EP-RPT - Reporting and Analytics
- **Release:** MVP and Post-MVP

### 1.4 Associated Personas

| Persona | Reporting Responsibilities                                                                      |
|---------|-------------------------------------------------------------------------------------------------|
| PER-AGY | Reviews agency-wide operational performance and authorised financial information.               |
| PER-MGR | Reviews assigned portfolio information, occupancy, tenancy activity and maintenance operations. |
| PER-OWN | Reviews authorised information concerning owned properties.                                     |
| PER-TEN | Reviews personal tenancy information, rental balances and maintenance activity.                 |
| PER-CON | Reviews assigned work orders and relevant maintenance responsibilities.                         |
| PER-PLA | Reviews separately authorised platform-level operational information.                           |

Persona association does not independently establish
reporting permissions.

### 1.5 Related Specifications

- [Cross-Domain Business Rules](cross-domain.md)
- [Agency and Organisation Management](agency-management.md)
- [User and Access Management](user-access-management.md)
- [Property and Portfolio Management](property-management.md)
- [Tenancy Management](tenancy-management.md)
- [Financial Management](financial-management.md)
- [Maintenance and Contractor Management](maintenance-management.md)
- [Communication and Notifications](communication-notifications.md)
- [Inspection Management](inspection-management.md)
- [Compliance Management](compliance-management.md)
- [Platform Administration](platform-administration.md)
- [Reporting and Analytics Functional Requirements](../requirements/functional/reporting-analytics.md)
- [Reporting and Analytics Epic and User Stories](../user-stories/reporting-analytics.md)

## 2. Business Rule Catalogue

| Identifier | Business Rule                                   | Category      | Enforcement | Release          |
|------------|-------------------------------------------------|---------------|-------------|------------------|
| BR-RPT-001 | Reporting Organisational Isolation              | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-002 | Reporting Operation Authority                   | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-003 | Reporting Resource Scope                        | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-004 | Reporting Information Disclosure                | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-005 | Authoritative Reporting Data Sources            | Derivation    | Mandatory   | MVP and Post-MVP |
| BR-RPT-006 | Reporting Definition Consistency                | Derivation    | Mandatory   | MVP and Post-MVP |
| BR-RPT-007 | Reporting Period Validity                       | Temporal      | Mandatory   | MVP and Post-MVP |
| BR-RPT-008 | Reporting Temporal Boundaries                   | Temporal      | Mandatory   | MVP and Post-MVP |
| BR-RPT-009 | Reporting Date Attribution                      | Temporal      | Mandatory   | MVP and Post-MVP |
| BR-RPT-010 | Reporting Filter Consistency                    | Operational   | Mandatory   | MVP and Post-MVP |
| BR-RPT-011 | Reporting Evaluation Context                    | Historical    | Mandatory   | MVP and Post-MVP |
| BR-RPT-012 | Reporting Aggregation Uniqueness                | Calculation   | Mandatory   | MVP and Post-MVP |
| BR-RPT-013 | Reporting Missing Information Representation    | Derivation    | Mandatory   | MVP and Post-MVP |
| BR-RPT-014 | Reporting Calculation Precision                 | Calculation   | Mandatory   | MVP and Post-MVP |
| BR-RPT-015 | Reporting Read Consistency                      | Operational   | Mandatory   | MVP and Post-MVP |
| BR-RPT-016 | Historical Reporting Eligibility                | Historical    | Mandatory   | MVP and Post-MVP |
| BR-RPT-017 | Historical Reporting Reproducibility            | Historical    | Mandatory   | MVP and Post-MVP |
| BR-RPT-018 | Reporting Data Freshness                        | Operational   | Mandatory   | MVP and Post-MVP |
| BR-RPT-019 | Financial Reporting Scope                       | Authorisation | Mandatory   | Post-MVP         |
| BR-RPT-020 | Financial Reporting Currency                    | Calculation   | Mandatory   | Post-MVP         |
| BR-RPT-021 | Rental Charge Aggregation                       | Calculation   | Mandatory   | Post-MVP         |
| BR-RPT-022 | Rental Payment Aggregation                      | Calculation   | Mandatory   | Post-MVP         |
| BR-RPT-023 | Payment Allocation Aggregation                  | Calculation   | Mandatory   | Post-MVP         |
| BR-RPT-024 | Outstanding Rental Balance Calculation          | Calculation   | Mandatory   | Post-MVP         |
| BR-RPT-025 | Unallocated Payment Reporting                   | Calculation   | Mandatory   | Post-MVP         |
| BR-RPT-026 | Financial Adjustment Attribution                | Historical    | Mandatory   | Post-MVP         |
| BR-RPT-027 | Property Income Reporting                       | Calculation   | Mandatory   | Post-MVP         |
| BR-RPT-028 | Property Expense Reporting                      | Calculation   | Mandatory   | Post-MVP         |
| BR-RPT-029 | Net Property Income Calculation                 | Calculation   | Mandatory   | Post-MVP         |
| BR-RPT-030 | Financial Reporting Reconciliation              | Calculation   | Mandatory   | Post-MVP         |
| BR-RPT-031 | Financial Reporting Classification Independence | Derivation    | Mandatory   | Post-MVP         |
| BR-RPT-032 | Financial Reporting Period Balance Consistency  | Calculation   | Mandatory   | Post-MVP         |
| BR-RPT-033 | Portfolio Reporting Scope                       | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-034 | Portfolio Property Aggregation                  | Calculation   | Mandatory   | MVP and Post-MVP |
| BR-RPT-035 | Portfolio Rental Unit Aggregation               | Calculation   | Mandatory   | MVP and Post-MVP |
| BR-RPT-036 | Rental Unit Occupancy Classification            | Derivation    | Mandatory   | MVP and Post-MVP |
| BR-RPT-037 | Property Occupancy Classification               | Derivation    | Mandatory   | MVP and Post-MVP |
| BR-RPT-038 | Portfolio Occupancy Rate Calculation            | Calculation   | Mandatory   | MVP and Post-MVP |
| BR-RPT-039 | Historical Occupancy Calculation                | Calculation   | Mandatory   | MVP and Post-MVP |
| BR-RPT-040 | Period-Based Occupancy Calculation              | Calculation   | Conditional | Post-MVP         |
| BR-RPT-041 | Portfolio Performance Metric Eligibility        | Derivation    | Conditional | Post-MVP         |
| BR-RPT-042 | Portfolio Performance Comparison Consistency    | Calculation   | Conditional | Post-MVP         |
| BR-RPT-043 | Maintenance Reporting Scope                     | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-044 | Maintenance Request Aggregation                 | Calculation   | Mandatory   | MVP and Post-MVP |
| BR-RPT-045 | Work Order Aggregation Independence             | Calculation   | Mandatory   | MVP and Post-MVP |
| BR-RPT-046 | Maintenance Status Classification               | Derivation    | Mandatory   | MVP and Post-MVP |
| BR-RPT-047 | Maintenance Priority Classification             | Derivation    | Mandatory   | MVP and Post-MVP |
| BR-RPT-048 | Maintenance Completion Metric Calculation       | Calculation   | Conditional | Post-MVP         |
| BR-RPT-049 | Maintenance Duration Calculation                | Calculation   | Conditional | Post-MVP         |
| BR-RPT-050 | Agency Operational Reporting                    | Derivation    | Mandatory   | Post-MVP         |
| BR-RPT-051 | Agency Operational Metric Independence          | Derivation    | Mandatory   | Post-MVP         |
| BR-RPT-052 | Role-Specific Dashboard Visibility              | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-053 | Agency Administrator Dashboard Scope            | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-054 | Property Manager Dashboard Scope                | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-055 | Property Owner Dashboard Scope                  | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-056 | Tenant Dashboard Scope                          | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-057 | Contractor Dashboard Scope                      | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-058 | Dashboard Metric Consistency                    | Derivation    | Mandatory   | MVP and Post-MVP |
| BR-RPT-059 | Dashboard Operational Independence              | Operational   | Mandatory   | MVP and Post-MVP |
| BR-RPT-060 | Reporting Access Revocation                     | Authorisation | Mandatory   | MVP and Post-MVP |
| BR-RPT-061 | Reporting Failure Representation                | Operational   | Mandatory   | MVP and Post-MVP |
| BR-RPT-062 | Reporting Administrative Accountability         | Historical    | Mandatory   | MVP and Post-MVP |

## 3. Reporting Scope and Authorisation

### BR-RPT-001 - Reporting Organisational Isolation

**Rule Statement**

Agency-scoped reports and dashboard metrics must
only contain information belonging to the applicable
authorised agency.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Agency, Report, Dashboard
- **Requirement References:** FR-AGY-009,
  FR-IAM-009, NFR-SEC-004
- **User Story References:** US-RPT-001,
  US-RPT-002, US-RPT-010–014
- **Related Business Rules:** BR-GLB-001,
  BR-GLB-002, BR-GLB-003

**Conditions**

- Every agency-scoped report must identify its
  applicable agency context.
- Source records must belong to that agency.
- Aggregated values must exclude unrelated
  agency records.
- Organisational isolation must apply to counts,
  totals, averages, percentages and underlying
  record collections.
- Cached reporting information must remain
  organisationally isolated.

**Exceptions**

Separately authorised platform-level operational
reports may aggregate approved platform information.

Such reports must not bypass applicable privacy
and administrative access restrictions.

**Violation Handling**

Reject unauthorised reporting scopes and prevent
disclosure of cross-agency information.

**Verification Criteria**

- Agency reports exclude other agencies' records.
- Dashboard counts exclude unrelated agency data.
- Cross-agency reporting requests are rejected.
- Cached results preserve organisational isolation.

### BR-RPT-002 - Reporting Operation Authority

**Rule Statement**

Reporting operations may only be performed by
authenticated users possessing applicable
reporting permissions.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** User, Agency Membership,
  Report, Dashboard
- **Requirement References:** FR-IAM-007,
  FR-IAM-009
- **User Story References:** US-RPT-001–014
- **Related Business Rules:** BR-GLB-009,
  BR-GLB-010

**Conditions**

Reporting authorisation must evaluate:

- User account eligibility.
- Agency account eligibility.
- Effective membership or stakeholder association.
- Applicable reporting permissions.
- Applicable resource scope.
- Requested information classification.

Access to one report type must not independently
establish access to every report type.

**Exceptions**

Approved automated reporting operations may
operate under explicitly defined service authority.

**Violation Handling**

Deny unauthorised reporting operations.

**Verification Criteria**

- Authorised users can retrieve permitted reports.
- Unauthorised users cannot retrieve reports.
- Reporting permissions remain independently
  enforceable.

### BR-RPT-003 - Reporting Resource Scope

**Rule Statement**

Reporting information must be restricted to
resources that the requesting actor is authorised
to include within the reporting context.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Property, Rental Unit,
  Tenancy, Maintenance Request, User
- **Requirement References:** FR-IAM-009,
  FR-RPT-001–006
- **User Story References:** US-RPT-001–014

**Conditions**

Resource eligibility must be determined before
aggregation.

Reporting filters must not expand the requesting
actor's authorised resource scope.

The absence of an explicit property filter must
not establish unrestricted portfolio access.

**Exceptions**

Explicitly authorised agency-wide reporting may
include the complete eligible agency portfolio.

**Violation Handling**

Reject unauthorised resource selections or exclude
ineligible resources according to the approved
disclosure policy.

**Verification Criteria**

- Property managers receive authorised portfolio
  information.
- Owners cannot include unrelated properties.
- Tenants cannot include unrelated tenancies.
- Aggregation does not disclose inaccessible records.

### BR-RPT-004 - Reporting Information Disclosure

**Rule Statement**

Access to an operational resource must not
independently establish access to every reporting
attribute associated with that resource.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Report, Dashboard,
  Reporting Metric, User
- **Requirement References:** FR-IAM-009,
  NFR-PRV-002
- **User Story References:** US-RPT-001–014
- **Related Business Rules:** BR-GLB-035,
  BR-IAM-037

**Conditions**

Reporting disclosure must evaluate applicable:

- Financial information sensitivity.
- Personal information sensitivity.
- Internal agency information restrictions.
- Stakeholder disclosure permissions.
- Historical information restrictions.

Aggregated information must not be treated as
automatically non-sensitive.

**Exceptions**

Approved anonymised platform analytics may use
separately governed disclosure policies.

**Violation Handling**

Prevent unauthorised information disclosure.

**Verification Criteria**

- Permitted reports exclude restricted attributes.
- Aggregated values do not bypass permissions.
- Stakeholder dashboards exclude confidential
  internal agency information.

## 4. Reporting Data and Calculation Principles

### BR-RPT-005 - Authoritative Reporting Data Sources

**Rule Statement**

Reporting information must be derived from
authoritative business records and approved
calculation definitions.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Report, Reporting Metric,
  Operational Record
- **Requirement References:** FR-RPT-001–006
- **User Story References:** US-RPT-001–014
- **Related Business Rules:** BR-GLB-036,
  BR-GLB-037

**Conditions**

Authoritative reporting sources include applicable:

- Property records.
- Rental unit records.
- Tenancy records.
- Rental obligations.
- Rental charges.
- Recorded payments.
- Payment allocations.
- Financial adjustments.
- Property income and expense records.
- Maintenance requests.
- Work orders.
- Operational lifecycle history.

Reports must not establish independent
authoritative versions of these business records.

**Exceptions**

Approved derived summaries, caches and reporting
snapshots may be used where their relationship
to authoritative information remains identifiable.

**Violation Handling**

Prevent unsupported or inconsistent reporting
values.

**Verification Criteria**

- Reported values reconcile with source records.
- Derived summaries remain traceable.
- Reporting operations do not redefine source
  business information.

### BR-RPT-006 - Reporting Definition Consistency

**Rule Statement**

Equivalent reporting metrics must use consistent
business definitions across reports, dashboards
and application interfaces.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Reporting Metric,
  Report, Dashboard
- **Requirement References:** FR-RPT-001–006
- **User Story References:** US-RPT-001–014

**Conditions**

Every defined metric must identify applicable:

- Business meaning.
- Authoritative data source.
- Eligible record population.
- Temporal attribution.
- Calculation method.
- Inclusion and exclusion conditions.
- Unit of measurement.
- Precision requirements.

Different metrics must not share misleadingly
identical names.

**Exceptions**

Alternative calculation methods may be supported
where explicitly identified and distinguishable.

**Violation Handling**

Prevent ambiguous or inconsistent metric definitions.

**Verification Criteria**

- Equivalent metrics use equivalent calculations.
- Alternative metrics remain clearly identified.
- Dashboard and report values agree under
  equivalent evaluation contexts.

### BR-RPT-007 - Reporting Period Validity

**Rule Statement**

Period-based reports must use valid and explicitly
defined reporting periods.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Report, Reporting Period
- **Requirement References:** FR-RPT-001–005,
  DR-STO-004
- **User Story References:** US-RPT-001–009
- **Related Business Rules:** BR-GLB-013,
  BR-GLB-016

**Conditions**

- Reporting periods must identify their start
  and end boundaries.
- The exclusive end boundary must occur after
  the start boundary.
- Dates must use approved temporal conventions.
- Reporting periods must satisfy supported
  reporting range restrictions.
- Future periods must not be represented as
  completed historical periods.

**Exceptions**

Point-in-time reports may use a single
evaluation date instead of a reporting period.

**Violation Handling**

Reject invalid reporting periods.

**Verification Criteria**

- Valid reporting periods are accepted.
- Reversed periods are rejected.
- Empty internal periods are rejected.
- Point-in-time reports remain independently
  supported.

### BR-RPT-008 - Reporting Temporal Boundaries

**Rule Statement**

Reporting period boundaries must be interpreted
consistently according to approved temporal
conventions.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Reporting Period,
  Operational Record
- **Requirement References:** FR-RPT-001–005,
  DR-STO-004
- **User Story References:** US-RPT-001–009
- **Related Business Rules:** BR-GLB-014,
  BR-GLB-015

**Conditions**

The proposed internal reporting convention uses
half-open intervals:

    Reporting Period = [Start, End)

A record belongs to a reporting period where:

    Start <= Applicable Date < End

User-facing inclusive end dates must be
translated consistently into exclusive
internal boundaries.

Business dates must follow the approved
business timezone.

Timestamp-based periods must account for
applicable timezone transitions.

**Exceptions**

Authoritative external reporting requirements
may establish separately approved boundaries.

**Violation Handling**

Prevent inconsistent period inclusion.

**Verification Criteria**

- Records at the start boundary are included.
- Records at the exclusive end boundary are
  excluded.
- Adjacent reporting periods do not duplicate
  boundary records.
- Timezone conversion preserves business dates.

### BR-RPT-009 - Reporting Date Attribution

**Rule Statement**

Every period-based metric must use an explicitly
defined authoritative business date or timestamp.

**Attributes**

- **Category:** Temporal
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Reporting Metric,
  Operational Record
- **Requirement References:** FR-RPT-001–005
- **User Story References:** US-RPT-001–009

**Conditions**

Reporting date attribution must distinguish
applicable:

- Record creation date.
- Business effective date.
- Transaction occurrence date.
- Payment receipt date.
- Charge due date.
- Maintenance submission date.
- Maintenance completion date.
- Adjustment effective date.
- Historical evaluation date.

A record's creation timestamp must not
automatically replace its business effective date.

**Exceptions**

Record creation timestamps may be authoritative
for metrics specifically measuring creation
activity.

**Violation Handling**

Prevent inconsistent reporting date attribution.

**Verification Criteria**

- Metrics use their defined attribution dates.
- Backdated business records are attributed
  according to approved policy.
- Recording timestamps remain distinguishable
  from effective dates.

### BR-RPT-010 - Reporting Filter Consistency

**Rule Statement**

Reporting filters must be valid, consistently
interpreted and applied to the authorised
reporting population.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Report, Reporting Filter
- **Requirement References:** FR-RPT-001–006
- **User Story References:** US-RPT-001–014

**Conditions**

Supported filters may include:

- Reporting period.
- Evaluation date.
- Property.
- Rental unit.
- Tenancy.
- Property manager.
- Maintenance status.
- Maintenance priority.
- Financial transaction classification.

Filters must not bypass organisational or
resource-level access restrictions.

Combined filters must follow documented
combination semantics.

**Exceptions**

Report-specific filters may be restricted
according to the applicable metric definition.

**Violation Handling**

Reject unsupported or inconsistent filters.

**Verification Criteria**

- Supported filters produce consistent results.
- Invalid filters are rejected.
- Combined filters preserve authorisation.
- Filtered totals reconcile with the filtered
  source population.

### BR-RPT-011 - Reporting Evaluation Context

**Rule Statement**

Reporting results must identify sufficient
evaluation context to support meaningful
interpretation.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Report, Dashboard,
  Reporting Context
- **Requirement References:** FR-RPT-001–006
- **User Story References:** US-RPT-001–014

**Conditions**

Applicable evaluation context must identify:

- Report or metric definition.
- Organisational scope.
- Resource scope.
- Reporting period or evaluation date.
- Applied filters.
- Generation timestamp.
- Applicable currency.
- Data freshness information.
- Relevant calculation definition version.

Not every context attribute must be displayed
prominently, but sufficient information must
remain available to interpret the result.

**Exceptions**

Simple dashboard metrics may inherit clearly
identified dashboard-level context.

**Violation Handling**

Prevent ambiguous reporting results.

**Verification Criteria**

- Report periods remain identifiable.
- Point-in-time metrics identify their
  evaluation date.
- Applied filters remain distinguishable.
- Cached results identify their freshness.

### BR-RPT-012 - Reporting Aggregation Uniqueness

**Rule Statement**

Reporting aggregation must prevent unintended
duplicate counting of authoritative business
records.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Reporting Metric,
  Property, Rental Unit, Tenancy,
  Payment, Maintenance Request
- **Requirement References:** FR-RPT-001–005
- **User Story References:** US-RPT-001–009

**Conditions**

Aggregation must use the logical identity
appropriate to the metric.

Multiple associated records must not
independently multiply the value of an
aggregated parent record.

Examples include:

- Multiple owners associated with one property.
- Multiple tenants associated with one tenancy.
- Multiple allocations associated with one payment.
- Multiple work orders associated with one
  maintenance request.
- Multiple historical transitions associated
  with one operational record.

**Exceptions**

Relationship-count metrics may intentionally
count individual associations where explicitly
defined.

**Violation Handling**

Prevent duplicate or inflated reporting values.

**Verification Criteria**

- Joint ownership does not duplicate properties.
- Multiple tenants do not duplicate rental units.
- Multiple allocations do not duplicate payments.
- Multiple work orders do not duplicate
  maintenance requests.

### BR-RPT-013 - Reporting Missing Information Representation

**Rule Statement**

Reporting results must distinguish zero values,
unknown information, unavailable information
and non-applicable calculations.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Reporting Metric,
  Report, Dashboard
- **Requirement References:** FR-RPT-001–006
- **User Story References:** US-RPT-001–014
- **Related Business Rules:** BR-GLB-038

**Conditions**

| Representation | Meaning                                                        |
|----------------|----------------------------------------------------------------|
| Zero           | A valid calculation establishes a numerical result of zero.    |
| Unknown        | Insufficient information exists to determine the result.       |
| Not Applicable | The calculation does not meaningfully apply to the population. |
| Unavailable    | The result cannot currently be retrieved or calculated.        |

Missing information must not silently become
a numerical zero.

A calculation with a zero denominator must
follow its explicitly defined non-applicable
policy.

**Exceptions**

None.

**Violation Handling**

Prevent misleading numerical representations.

**Verification Criteria**

- Empty valid counts return zero.
- Missing required information remains unknown.
- Undefined ratios remain not applicable.
- Reporting failures do not return misleading
  zero values.

### BR-RPT-014 - Reporting Calculation Precision

**Rule Statement**

Reporting calculations must preserve appropriate
numerical precision and use approved rounding
conventions.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Reporting Metric,
  Financial Summary
- **Requirement References:** FR-RPT-001–005,
  DR-STO-003
- **User Story References:** US-RPT-001–009
- **Related Business Rules:** BR-GLB-018–020

**Conditions**

- Monetary values must preserve exact decimal
  representation.
- Counts must preserve integer representation.
- Intermediate ratio calculations must retain
  sufficient precision.
- Display rounding must not modify authoritative
  source values.
- Aggregate ratios must be calculated from
  their underlying numerators and denominators.

The proposed percentage display precision is
two decimal places.

**Exceptions**

Specific reporting definitions may establish
alternative display precision.

**Violation Handling**

Prevent unsupported rounding or precision loss.

**Verification Criteria**

- Monetary totals reconcile exactly.
- Intermediate rounding does not distort
  aggregate ratios.
- Display precision remains consistent.

### BR-RPT-015 - Reporting Read Consistency

**Rule Statement**

Related values within a reporting result must
be calculated from a sufficiently consistent
view of authoritative information.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Report, Dashboard,
  Operational Record
- **Requirement References:** NFR-REL-002,
  FR-RPT-001–006
- **User Story References:** US-RPT-001–014
- **Related Business Rules:** BR-GLB-022

**Conditions**

Concurrent operational changes must not
establish internally contradictory report
results.

Related totals, breakdowns and reconciliation
values must use compatible evaluation contexts.

Financial reconciliation reports must use
a consistent authoritative data view.

**Exceptions**

Independently refreshed dashboard components
may use different evaluation timestamps where
their freshness and independence are clearly
identified.

**Violation Handling**

Retry, reject or explicitly identify results
that cannot satisfy applicable consistency
requirements.

**Verification Criteria**

- Concurrent payment recording does not produce
  contradictory financial reconciliation totals.
- Related breakdowns reconcile with their totals.
- Independently refreshed metrics identify
  their evaluation context.

### BR-RPT-016 - Historical Reporting Eligibility

**Rule Statement**

Historical reporting must evaluate records
according to their applicable historical
eligibility rather than relying exclusively
on current lifecycle states.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Report, Property,
  Rental Unit, Tenancy, Maintenance Request
- **Requirement References:** FR-RPT-001–005,
  DR-RET-002
- **User Story References:** US-RPT-001–009
- **Related Business Rules:** BR-GLB-026,
  BR-GLB-027

**Conditions**

Historical eligibility must evaluate applicable:

- Resource creation and archival dates.
- Effective relationship periods.
- Historical lifecycle states.
- Transaction effective dates.
- Applicable historical reporting permissions.

Current archival must not automatically remove
previously eligible records from historical
reporting populations.

**Exceptions**

Approved privacy and retention procedures may
limit available historical information.

**Violation Handling**

Prevent misleading historical populations.

**Verification Criteria**

- Archived properties remain eligible for
  applicable historical reports.
- Historical occupancy uses historical
  tenancy periods.
- Current status does not overwrite historical
  reporting eligibility.

### BR-RPT-017 - Historical Reporting Reproducibility

**Rule Statement**

Historical reporting results must remain
reproducible to the extent supported by
retained authoritative information and
approved reporting definitions.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Report,
  Historical Record, Reporting Definition
- **Requirement References:** FR-RPT-001–005,
  DR-RET-002, DR-AUD-002
- **User Story References:** US-RPT-001–009

**Conditions**

Historical reporting must distinguish:

- Recalculation using currently corrected
  historical business information.
- Reproduction of a previously generated
  reporting result.

These are not necessarily equivalent.

Exact reproduction of previously issued reports
requires sufficient retained snapshots,
historical versions or equivalent information.

Historical corrections must remain identifiable.

**Exceptions**

Exact historical reproduction may be unavailable
where required information has been lawfully
disposed of or was not retained under the
approved reporting policy.

**Violation Handling**

Prevent unsupported claims of exact historical
reproduction.

**Verification Criteria**

- Historical calculations use retained
  effective information.
- Historical corrections remain distinguishable.
- Previously issued results are not claimed
  to be exactly reproducible without sufficient
  supporting information.

### BR-RPT-018 - Reporting Data Freshness

**Rule Statement**

Reporting results must accurately represent
the freshness of their underlying information.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Report, Dashboard,
  Reporting Cache
- **Requirement References:** FR-RPT-001–006,
  NFR-PER-005
- **User Story References:** US-RPT-001–014

**Conditions**

- Cached information must identify its
  applicable generation or refresh time.
- Reporting results must not be represented
  as current where they exceed approved
  freshness limits.
- Significant operational changes must follow
  applicable refresh or invalidation policies.
- Cached reporting information must not
  bypass current access restrictions.

**Exceptions**

Historical snapshots may intentionally
represent an earlier evaluation context.

**Violation Handling**

Refresh, suppress or explicitly identify
stale reporting information.

**Verification Criteria**

- Cached results expose freshness information.
- Stale results remain distinguishable.
- Access revocation remains effective
  independently of cache freshness.

## 5. Financial Reporting

### BR-RPT-019 - Financial Reporting Scope

**Rule Statement**

Financial reports must include only authorised
financial records associated with their
applicable reporting scope.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Financial Report,
  Agency, Property, Tenancy
- **Requirement References:** FR-RPT-001,
  FR-IAM-009
- **User Story References:** US-RPT-001–003

**Conditions**

Supported financial reporting scopes may include:

- Individual tenancy.
- Individual property.
- Authorised property portfolio.
- Agency-wide financial activity.

Financial records must be associated with
the applicable scope through authoritative
business relationships.

Property ownership must not independently
establish unrestricted agency financial access.

**Exceptions**

Separately authorised platform administrative
operations may follow approved financial
disclosure policies.

**Violation Handling**

Reject unauthorised financial reporting scopes.

**Verification Criteria**

- Property reports include eligible property
  financial records.
- Agency reports exclude unrelated agencies.
- Owners cannot retrieve unrelated financial
  information.

### BR-RPT-020 - Financial Reporting Currency

**Rule Statement**

Financial reporting calculations must use
consistent and explicitly identified currency.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Financial Report,
  Financial Transaction
- **Requirement References:** FR-RPT-001,
  DR-STO-003
- **User Story References:** US-RPT-001–003
- **Related Business Rules:** BR-GLB-018,
  BR-GLB-019

**Conditions**

- Financial reporting must use AUD under
  the currently defined currency policy.
- Monetary values must use exact decimal
  representation.
- Currency must remain identifiable.
- Unsupported currency values must not be
  silently aggregated.

**Exceptions**

Future multi-currency reporting requires
separately approved conversion policies.

**Violation Handling**

Reject incompatible monetary aggregation.

**Verification Criteria**

- Financial totals preserve AUD representation.
- Unsupported currencies are not silently
  combined.
- Monetary totals reconcile exactly.

### BR-RPT-021 - Rental Charge Aggregation

**Rule Statement**

Rental charge reporting must aggregate eligible
authoritative rental charges and applicable
effective charge adjustments.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Rent Charge,
  Financial Adjustment
- **Requirement References:** FR-RPT-001,
  FR-FIN-001, FR-FIN-002, FR-FIN-007
- **User Story References:** US-RPT-001–003

**Conditions**

    Net Rental Charges =
        Gross Eligible Rental Charges
        + Charge-Increasing Adjustments
        - Charge-Reducing Adjustments

Only adjustments effective within the
applicable evaluation context may be included.

Charge aggregation must not duplicate charges
because of multiple tenants or allocations.

The report must identify whether its charge
metric is attributed by charge effective date,
due date or another approved date.

**Exceptions**

Gross charge reporting may exclude adjustments
where explicitly identified as a gross metric.

**Violation Handling**

Prevent inconsistent rental charge totals.

**Verification Criteria**

- Eligible charges are aggregated once.
- Effective adjustments are included correctly.
- Gross and net charge values remain
  distinguishable.

### BR-RPT-022 - Rental Payment Aggregation

**Rule Statement**

Rental payment reporting must aggregate eligible
recorded payments independently of their
allocation relationships.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Payment,
  Payment Reversal
- **Requirement References:** FR-RPT-001,
  FR-FIN-003, FR-FIN-007
- **User Story References:** US-RPT-001–003

**Conditions**

    Net Recorded Payments =
        Gross Eligible Recorded Payments
        - Effective Payment Reversals

A payment must be counted once regardless
of how many charges it has been allocated to.

Payment recording must remain distinguishable
from verified external settlement.

**Exceptions**

Gross payment metrics may exclude reversals
where explicitly identified.

**Violation Handling**

Prevent duplicated or unsupported payment totals.

**Verification Criteria**

- Payments are aggregated once.
- Effective reversals reduce net payment totals.
- Allocation relationships do not duplicate
  recorded payments.

### BR-RPT-023 - Payment Allocation Aggregation

**Rule Statement**

Payment allocation reporting must aggregate
effective allocation amounts independently
of gross recorded payment amounts.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Payment Allocation,
  Payment, Rent Charge
- **Requirement References:** FR-RPT-001,
  FR-FIN-004, FR-FIN-007
- **User Story References:** US-RPT-001–003

**Conditions**

    Net Allocated Payments =
        Effective Allocation Amounts
        - Effective Allocation Reversals

Allocation aggregation must respect:

- Applicable payment identity.
- Applicable charge identity.
- Tenancy association.
- Organisational ownership.
- Effective allocation dates.
- Applicable reversal information.

Recorded payments and allocated payments
must not be treated as equivalent metrics.

**Exceptions**

None.

**Violation Handling**

Prevent inconsistent allocation totals.

**Verification Criteria**

- Allocation amounts reconcile with source
  allocation records.
- Reversed allocations are accounted for.
- Partial allocations remain distinguishable
  from gross payments.

### BR-RPT-024 - Outstanding Rental Balance Calculation

**Rule Statement**

Outstanding rental balances must be derived
from effective rental charges and effective
payment allocations.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Rent Charge,
  Payment Allocation, Tenancy
- **Requirement References:** FR-RPT-001,
  FR-FIN-005, FR-FIN-006
- **User Story References:** US-RPT-001–003

**Conditions**

For an eligible rental charge:

    Outstanding Charge Balance =
        Net Effective Charge Amount
        - Net Effective Allocations

For an eligible tenancy:

    Outstanding Rental Balance =
        Sum of Outstanding Eligible Charge Balances

Outstanding balances must follow the
authoritative financial management rules.

Unallocated payments must not automatically
reduce outstanding charge balances.

Historical balances must use the applicable
evaluation date.

**Exceptions**

Alternative net account position metrics may
consider unallocated credit where explicitly
defined and separately identified.

**Violation Handling**

Prevent unsupported outstanding balance values.

**Verification Criteria**

- Fully allocated charges have zero outstanding
  balance.
- Partially allocated charges retain their
  remaining balances.
- Unallocated payments do not silently reduce
  outstanding charges.
- Historical balances use effective transactions.

### BR-RPT-025 - Unallocated Payment Reporting

**Rule Statement**

Unallocated payment amounts must be reported
independently of outstanding rental balances.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Payment,
  Payment Allocation
- **Requirement References:** FR-RPT-001,
  FR-FIN-004, FR-FIN-005
- **User Story References:** US-RPT-001–003

**Conditions**

For an eligible payment:

    Unallocated Payment Amount =
        Net Effective Payment Amount
        - Net Effective Allocations

Aggregate unallocated amounts must include
only eligible payment records.

Unallocated payment amounts must not be
represented as agency income solely because
they have been recorded.

**Exceptions**

Approved financial reporting definitions may
present a separate net account position.

**Violation Handling**

Prevent inconsistent unallocated payment values.

**Verification Criteria**

- Fully allocated payments have zero
  unallocated amount.
- Partially allocated payments retain their
  remaining unallocated amount.
- Outstanding charges and unallocated credit
  remain independently visible.

### BR-RPT-026 - Financial Adjustment Attribution

**Rule Statement**

Financial adjustments must be attributed to
reporting periods and evaluation contexts
according to approved financial effective
date policies.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Financial Adjustment,
  Payment Reversal, Allocation Reversal
- **Requirement References:** FR-RPT-001,
  FR-FIN-007, FR-FIN-008
- **User Story References:** US-RPT-001–003

**Conditions**

- Original transaction information must remain
  historically identifiable.
- Adjustment effective dates must remain
  distinguishable from recording timestamps.
- Adjustment values must not be counted
  more than once.
- Historical reports must follow the approved
  correction and restatement policy.

**Exceptions**

Approved restated reports may recalculate
historical results using corrected effective
information.

**Violation Handling**

Prevent inconsistent financial adjustment
attribution.

**Verification Criteria**

- Reversals remain independently identifiable.
- Original transactions remain traceable.
- Historical correction policies are applied
  consistently.

### BR-RPT-027 - Property Income Reporting

**Rule Statement**

Property income reporting must aggregate
eligible income records according to approved
income recognition and attribution policies.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Property Income,
  Payment, Property
- **Requirement References:** FR-RPT-001,
  FR-FIN-009
- **User Story References:** US-RPT-001–003

**Conditions**

- Income records must identify their applicable
  property and reporting scope.
- Income must use an approved recognition basis.
- Rental charges must not automatically be
  treated as received income.
- Recorded payments and separate income records
  must not duplicate the same economic event.
- Effective income adjustments must be included.

The proposed initial reporting approach is
operational cash-basis property reporting
using eligible recorded receipts.

The final recognition policy must be approved
before implementation.

**Exceptions**

Alternative accrual-based reporting requires
separately defined recognition rules.

**Violation Handling**

Prevent duplicated or incorrectly recognised
property income.

**Verification Criteria**

- Eligible income records are aggregated once.
- Rental charges are not automatically treated
  as received income.
- Income adjustments are reflected correctly.
- The recognition basis remains identifiable.

### BR-RPT-028 - Property Expense Reporting

**Rule Statement**

Property expense reporting must aggregate
eligible expense records according to approved
expense recognition and attribution policies.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Property Expense,
  Contractor Invoice, Property
- **Requirement References:** FR-RPT-001,
  FR-FIN-010, FR-FIN-011
- **User Story References:** US-RPT-001–003

**Conditions**

- Expense records must identify their applicable
  property and reporting scope.
- Expenses must use an approved recognition basis.
- Contractor invoices must not automatically
  be treated as paid expenses.
- Invoice records and associated expense records
  must not duplicate the same economic event.
- Effective expense adjustments must be included.

**Exceptions**

Approved accrued expense reporting may include
eligible unpaid expenses where explicitly
identified.

**Violation Handling**

Prevent duplicated or incorrectly recognised
property expenses.

**Verification Criteria**

- Eligible expenses are aggregated once.
- Unpaid invoices are not represented as
  paid expenses.
- Expense adjustments remain consistent.
- The recognition basis remains identifiable.

### BR-RPT-029 - Net Property Income Calculation

**Rule Statement**

Net property income must be calculated from
eligible property income and expense values
using a consistent recognition basis.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Property Income,
  Property Expense, Financial Report
- **Requirement References:** FR-RPT-001,
  FR-RPT-002, FR-FIN-009, FR-FIN-010
- **User Story References:** US-RPT-001,
  US-RPT-002, US-RPT-006

**Conditions**

    Net Property Income =
        Recognised Property Income
        - Recognised Property Expenses

Income and expense values must use compatible:

- Reporting periods.
- Property scopes.
- Currency.
- Recognition policies.
- Adjustment policies.

Net property income must not automatically
be represented as taxable income, investment
return or certified accounting profit.

**Exceptions**

Alternative financial performance metrics
may be defined independently.

**Violation Handling**

Prevent incompatible income and expense
calculations.

**Verification Criteria**

- Net income reconciles with eligible income
  and expense totals.
- Negative net income remains representable.
- Recognition policies remain consistent.

### BR-RPT-030 - Financial Reporting Reconciliation

**Rule Statement**

Financial reporting totals must reconcile
with their authoritative financial source
records and applicable calculation definitions.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Financial Report,
  Rent Charge, Payment, Payment Allocation
- **Requirement References:** FR-RPT-001,
  FR-FIN-005, FR-FIN-008
- **User Story References:** US-RPT-003

**Conditions**

For a common eligible population and
evaluation context:

    Net Charges =
        Net Allocations + Outstanding Charge Balances

    Net Payments =
        Net Allocations + Unallocated Payment Amounts

These identities must use compatible charge,
payment and allocation populations.

Period-specific payment receipts must not
be reconciled directly against period-specific
charge amounts without considering opening
balances and cross-period allocations.

**Exceptions**

Incomplete historical source information
must be explicitly identified as a
reconciliation limitation.

**Violation Handling**

Prevent unreconciled results from being
represented as successfully reconciled.

**Verification Criteria**

- Charge totals reconcile with allocated and
  outstanding amounts.
- Payment totals reconcile with allocated and
  unallocated amounts.
- Cross-period allocations are accounted for.
- Reconciliation discrepancies remain visible.

### BR-RPT-031 - Financial Reporting Classification Independence

**Rule Statement**

Financial reporting must preserve the distinction
between independently governed financial
business concepts.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Financial Report,
  Financial Metric
- **Requirement References:** FR-RPT-001,
  FR-FIN-001–012
- **User Story References:** US-RPT-001–003

**Conditions**

The following concepts must remain independently
identifiable:

- Rental charges.
- Recorded rental payments.
- Allocated payments.
- Outstanding rental balances.
- Overdue rental balances.
- Unallocated payment amounts.
- Recognised property income.
- Recognised property expenses.
- Contractor invoice amounts.
- Net property income.

One financial metric must not be presented
as another merely because their values
happen to coincide.

**Exceptions**

None.

**Violation Handling**

Prevent misleading financial classifications.

**Verification Criteria**

- Financial metrics remain distinguishable.
- Outstanding balances are not represented
  as received income.
- Recorded payments are not represented as
  verified bank settlements.

### BR-RPT-032 - Financial Reporting Period Balance Consistency

**Rule Statement**

Financial balance movement reports must
reconcile opening balances, effective period
movements and closing balances.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Financial Report,
  Rent Charge, Payment Allocation,
  Financial Adjustment
- **Requirement References:** FR-RPT-001,
  FR-FIN-005, FR-FIN-007
- **User Story References:** US-RPT-001–003

**Conditions**

For a consistently defined charge population:

    Closing Outstanding Balance =
        Opening Outstanding Balance
        + Net Charge Movements During Period
        - Net Allocation Movements During Period

Opening balances must reflect transactions
effective before the reporting period.

Closing balances must reflect transactions
effective before the exclusive end boundary.

Charge and allocation movements must include
applicable effective adjustments and reversals.

**Exceptions**

Changes to reporting populations or approved
historical corrections may require separately
identified reconciliation movements.

**Violation Handling**

Prevent unsupported opening and closing
balance relationships.

**Verification Criteria**

- Opening balances reconcile with prior
  effective financial information.
- Period movements are included once.
- Closing balances reconcile with authoritative
  outstanding balances.
- Cross-period payments remain correctly
  attributable.

## 6. Portfolio and Occupancy Reporting

### BR-RPT-033 - Portfolio Reporting Scope

**Rule Statement**

Portfolio reports must include only properties
and rental units eligible within the applicable
authorised reporting context.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Property, Rental Unit,
  Property Ownership, Manager Assignment
- **Requirement References:** FR-RPT-002,
  FR-RPT-003, FR-IAM-009
- **User Story References:** US-RPT-004–006

**Conditions**

Portfolio eligibility must evaluate:

- Organisational ownership.
- Resource-level permissions.
- Applicable property ownership.
- Applicable manager assignments.
- Relevant lifecycle eligibility.
- Reporting evaluation date.

**Exceptions**

Historical reporting may include previously
eligible resources under approved historical
access policies.

**Violation Handling**

Prevent unauthorised portfolio aggregation.

**Verification Criteria**

- Portfolio reports contain eligible properties.
- Unrelated properties are excluded.
- Historical access restrictions remain effective.

### BR-RPT-034 - Portfolio Property Aggregation

**Rule Statement**

Portfolio property counts must aggregate
distinct eligible property identities.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Property, Portfolio
- **Requirement References:** FR-RPT-002,
  FR-RPT-003
- **User Story References:** US-RPT-004–006

**Conditions**

    Total Properties =
        Count of Distinct Eligible Properties

Multiple owners, managers, rental units or
tenancies must not duplicate a property
within the same reporting population.

**Exceptions**

Separately defined relationship metrics may
count ownership or management associations.

**Violation Handling**

Prevent inflated portfolio property counts.

**Verification Criteria**

- A property with multiple owners counts once.
- A property with multiple units counts once.
- Ineligible properties are excluded.

### BR-RPT-035 - Portfolio Rental Unit Aggregation

**Rule Statement**

Portfolio rental unit counts must aggregate
distinct eligible rental unit identities.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Property, Rental Unit
- **Requirement References:** FR-RPT-002,
  FR-RPT-003
- **User Story References:** US-RPT-004–006

**Conditions**

    Total Rental Units =
        Count of Distinct Eligible Rental Units

Rental unit eligibility must consider the
applicable parent property and evaluation date.

A property without eligible rental units
must not contribute an assumed rental unit.

**Exceptions**

None.

**Violation Handling**

Prevent duplicated or fabricated rental unit
counts.

**Verification Criteria**

- Each eligible rental unit is counted once.
- Archived units are excluded from applicable
  current populations.
- Properties without units contribute zero
  rental units.

### BR-RPT-036 - Rental Unit Occupancy Classification

**Rule Statement**

Rental unit occupancy must be derived from
authoritative tenancy information according
to the applicable occupancy definition.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Rental Unit, Tenancy
- **Requirement References:** FR-RPT-003,
  FR-PRP-010
- **User Story References:** US-RPT-004,
  US-RPT-005
- **Related Business Rules:** BR-PRP-047,
  BR-PRP-049

**Conditions**

An eligible rental unit is occupied where
an eligible tenancy establishes contractual
occupancy on the evaluation date.

Draft, cancelled and future tenancies must
not independently establish current occupancy.

Multiple tenants within the same tenancy
must not multiply rental unit occupancy.

Contractual occupancy must remain distinguishable
from verified physical presence.

**Exceptions**

Future alternative occupancy metrics require
separately approved definitions.

**Violation Handling**

Prevent unsupported occupancy classifications.

**Verification Criteria**

- Eligible effective tenancies establish
  contractual occupancy.
- Future tenancies do not establish current
  occupancy.
- Multiple tenants do not duplicate occupancy.

### BR-RPT-037 - Property Occupancy Classification

**Rule Statement**

Property occupancy classifications must be
derived from the occupancy of eligible
associated rental units.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Property, Rental Unit
- **Requirement References:** FR-RPT-003,
  FR-PRP-010
- **User Story References:** US-RPT-004
- **Related Business Rules:** BR-PRP-048

**Conditions**

| Classification     | Condition                                            |
|--------------------|------------------------------------------------------|
| Not Applicable     | No eligible rental units exist.                      |
| Vacant             | Eligible rental units exist and none are occupied.   |
| Partially Occupied | Some but not all eligible rental units are occupied. |
| Fully Occupied     | All eligible rental units are occupied.              |

Property occupancy must not be inferred solely
from the existence of any tenancy record.

**Exceptions**

Insufficient historical information may require
an Unknown classification.

**Violation Handling**

Prevent inconsistent property occupancy
classifications.

**Verification Criteria**

- Properties without units are not applicable.
- Properties with no occupied units are vacant.
- Mixed occupancy is classified as partial.
- All occupied units establish full occupancy.

### BR-RPT-038 - Portfolio Occupancy Rate Calculation

**Rule Statement**

Portfolio occupancy rates must be calculated
using distinct occupied rental units and
distinct eligible rental units.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Portfolio, Property,
  Rental Unit, Tenancy
- **Requirement References:** FR-RPT-003,
  FR-PRP-010
- **User Story References:** US-RPT-004,
  US-RPT-005
- **Related Business Rules:** BR-PRP-050

**Conditions**

Where eligible rental units exist:

    Occupancy Rate =
        Occupied Eligible Rental Units
        / Total Eligible Rental Units
        * 100

Where no eligible rental units exist:

    Occupancy Rate = Not Applicable

Portfolio occupancy must be weighted by
eligible rental unit counts.

Individual property occupancy percentages
must not be averaged without appropriate
weighting.

**Exceptions**

Alternative property-weighted occupancy
metrics may be introduced under separately
identified definitions.

**Violation Handling**

Prevent invalid occupancy calculations.

**Verification Criteria**

- Occupancy rates remain between 0% and 100%.
- Empty portfolios produce Not Applicable.
- Multiple tenants do not inflate occupancy.
- Portfolio occupancy uses aggregate unit counts.

### BR-RPT-039 - Historical Occupancy Calculation

**Rule Statement**

Historical occupancy must be calculated using
rental unit eligibility and tenancy information
effective on the historical evaluation date.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Rental Unit, Tenancy,
  Historical Occupancy
- **Requirement References:** FR-RPT-003,
  DR-RET-002
- **User Story References:** US-RPT-004,
  US-RPT-005
- **Related Business Rules:** BR-PRP-051

**Conditions**

Historical occupancy must consider:

- Rental unit existence.
- Historical rental unit lifecycle eligibility.
- Historical property lifecycle eligibility.
- Effective tenancy periods.
- Applicable tenancy lifecycle history.

Current tenancy status must not independently
determine historical occupancy.

**Exceptions**

Where required historical information is
unavailable, the result must identify its
limitations.

**Violation Handling**

Prevent misleading historical occupancy results.

**Verification Criteria**

- Ended tenancies contribute to eligible
  historical occupancy.
- Units created after the evaluation date
  are excluded.
- Current archival does not erase previous
  eligible occupancy.

### BR-RPT-040 - Period-Based Occupancy Calculation

**Rule Statement**

Where period-based occupancy reporting is
supported, occupancy must account for eligible
rental unit exposure throughout the reporting
period.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Rental Unit, Tenancy,
  Reporting Period
- **Requirement References:** FR-RPT-002,
  FR-RPT-003
- **User Story References:** US-RPT-005,
  US-RPT-006

**Conditions**

The proposed period-based calculation uses
eligible rental unit-days:

    Period Occupancy Rate =
        Occupied Eligible Unit-Days
        / Total Eligible Unit-Days
        * 100

Each eligible rental unit contributes one
eligible unit-day for each applicable
business date.

Each occupied eligible rental unit contributes
one occupied unit-day for each applicable
occupied business date.

A zero denominator produces Not Applicable.

**Exceptions**

Alternative time-weighted occupancy calculations
require separately approved definitions.

**Violation Handling**

Prevent unsupported period occupancy calculations.

**Verification Criteria**

- Mid-period unit creation affects eligible
  exposure correctly.
- Mid-period tenancy commencement affects
  occupied exposure correctly.
- Multiple tenants do not duplicate unit-days.
- Zero eligible exposure produces Not Applicable.

### BR-RPT-041 - Portfolio Performance Metric Eligibility

**Rule Statement**

Portfolio performance metrics may only be
calculated where their required authoritative
information and calculation definitions exist.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Portfolio,
  Reporting Metric
- **Requirement References:** FR-RPT-002
- **User Story References:** US-RPT-006

**Conditions**

Supported portfolio performance metrics may
include approved:

- Property counts.
- Rental unit counts.
- Occupancy rates.
- Rental charge totals.
- Recorded rental payment totals.
- Outstanding rental balances.
- Recognised property income.
- Recognised property expenses.
- Net property income.
- Maintenance activity summaries.

Metrics requiring unsupported source
information must remain unavailable.

Property valuations, rental yield and
investment returns must not be inferred
without appropriate authoritative inputs.

**Exceptions**

Additional metrics may be introduced through
approved scope and definition changes.

**Violation Handling**

Prevent unsupported performance metrics.

**Verification Criteria**

- Supported metrics use authoritative sources.
- Missing required inputs prevent unsupported
  calculations.
- Unavailable metrics are not represented as zero.

### BR-RPT-042 - Portfolio Performance Comparison Consistency

**Rule Statement**

Portfolio performance comparisons must use
compatible metric definitions and explicitly
identified evaluation contexts.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Portfolio,
  Reporting Metric, Reporting Period
- **Requirement References:** FR-RPT-002
- **User Story References:** US-RPT-006

**Conditions**

Comparisons must identify applicable:

- Compared reporting periods.
- Compared resource populations.
- Metric definition.
- Recognition basis.
- Currency.
- Relevant population changes.

Where percentage change is supported:

    Percentage Change =
        (Current Value - Previous Value)
        / Previous Value
        * 100

The proposed standard percentage-change
calculation applies where the previous value
is positive.

Zero or negative comparison bases require
an explicitly defined alternative interpretation
or a Not Applicable result.

**Exceptions**

Comparisons using intentionally different
populations may be supported where those
differences remain clearly identified.

**Violation Handling**

Prevent misleading performance comparisons.

**Verification Criteria**

- Comparable periods use consistent definitions.
- Population changes remain identifiable.
- Zero comparison bases do not cause division
  errors.
- Negative bases follow approved interpretation.

## 7. Maintenance Reporting

### BR-RPT-043 - Maintenance Reporting Scope

**Rule Statement**

Maintenance reporting must include only
maintenance records eligible within the
applicable authorised reporting scope.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, Property, Rental Unit
- **Requirement References:** FR-RPT-004,
  FR-IAM-009
- **User Story References:** US-RPT-007,
  US-RPT-008

**Conditions**

Maintenance reporting must evaluate applicable:

- Agency ownership.
- Property association.
- Rental unit association.
- Tenancy association.
- Manager assignment.
- Contractor assignment.
- Information sensitivity.

**Exceptions**

Historical reporting may include previously
eligible records under approved historical
access policies.

**Violation Handling**

Prevent unauthorised maintenance aggregation.

**Verification Criteria**

- Reports include authorised maintenance records.
- Unrelated property records are excluded.
- Contractors cannot retrieve unrelated
  maintenance activity.

### BR-RPT-044 - Maintenance Request Aggregation

**Rule Statement**

Maintenance request metrics must aggregate
distinct eligible maintenance request identities.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Maintenance Request,
  Work Order
- **Requirement References:** FR-RPT-004
- **User Story References:** US-RPT-007,
  US-RPT-008

**Conditions**

    Maintenance Request Count =
        Count of Distinct Eligible Maintenance Requests

Maintenance requests must not be duplicated
because of multiple:

- Work orders.
- Contractor assignments.
- Comments.
- Supporting documents.
- Status history records.

**Exceptions**

Separate relationship metrics may intentionally
count associated records.

**Violation Handling**

Prevent inflated maintenance request counts.

**Verification Criteria**

- Requests containing multiple work orders
  count once.
- Requests containing multiple comments
  count once.
- Ineligible requests are excluded.

### BR-RPT-045 - Work Order Aggregation Independence

**Rule Statement**

Work order metrics must remain independently
calculated from maintenance request metrics.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Maintenance Request,
  Work Order
- **Requirement References:** FR-RPT-004,
  FR-MNT-005
- **User Story References:** US-RPT-007,
  US-RPT-008

**Conditions**

    Work Order Count =
        Count of Distinct Eligible Work Orders

A maintenance request may contribute multiple
work orders.

Work order completion must not automatically
be counted as maintenance request completion.

**Exceptions**

None.

**Violation Handling**

Prevent ambiguous maintenance aggregation.

**Verification Criteria**

- Work orders are counted independently.
- Multiple work orders do not duplicate
  maintenance requests.
- Work order completion remains distinguishable
  from request completion.

### BR-RPT-046 - Maintenance Status Classification

**Rule Statement**

Maintenance status summaries must use
authoritative maintenance lifecycle information.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, Status History
- **Requirement References:** FR-RPT-004,
  FR-MNT-008
- **User Story References:** US-RPT-008

**Conditions**

- Status classifications must follow the
  maintenance management specification.
- Each record must occupy its applicable
  effective lifecycle state.
- Historical summaries must use historical
  lifecycle information.
- Broader reporting groups must identify
  their included lifecycle states.

Maintenance request and work order status
definitions must remain distinguishable.

**Exceptions**

Approved reporting groups may combine
multiple lifecycle states into broader
operational classifications.

**Violation Handling**

Prevent unsupported maintenance status
classifications.

**Verification Criteria**

- Status breakdowns reconcile with eligible
  maintenance populations.
- Historical status summaries use effective
  historical states.
- Request and work order statuses remain
  independently represented.

### BR-RPT-047 - Maintenance Priority Classification

**Rule Statement**

Maintenance priority summaries must use
authoritative priority assessments effective
within the applicable evaluation context.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Maintenance Request,
  Priority Assessment
- **Requirement References:** FR-RPT-004,
  FR-MNT-003
- **User Story References:** US-RPT-008

**Conditions**

- Priority classifications must follow the
  maintenance management specification.
- Unassessed requests must remain distinguishable.
- Priority changes must follow applicable
  historical reporting policies.
- Reporting must not infer priority solely
  from request age or completion duration.

**Exceptions**

Separately defined escalation metrics may
consider request age and other approved
operational conditions.

**Violation Handling**

Prevent unsupported priority classifications.

**Verification Criteria**

- Priority breakdowns use authoritative
  assessments.
- Unassessed requests remain identifiable.
- Historical priority changes remain traceable.

### BR-RPT-048 - Maintenance Completion Metric Calculation

**Rule Statement**

Where maintenance completion rates are
supported, the numerator and denominator
must use a consistently defined maintenance
population.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, Reporting Period
- **Requirement References:** FR-RPT-004,
  FR-RPT-005
- **User Story References:** US-RPT-007–009

**Conditions**

The proposed cohort-based completion rate is:

    Completion Rate =
        Completed Eligible Cohort Records
        / Total Eligible Cohort Records
        * 100

The cohort must identify:

- Included record type.
- Cohort selection period.
- Completion evaluation date.
- Applicable cancellation treatment.
- Applicable reopening treatment.

Records completed during a period may have
been created before that period.

Consequently, the number completed during
a period must not automatically be divided
by the number created during that period
and represented as a completion rate.

**Exceptions**

Alternative throughput metrics may compare
period arrivals and completions where
explicitly identified.

**Violation Handling**

Prevent misleading completion percentages.

**Verification Criteria**

- Cohort completion rates use compatible
  populations.
- Zero eligible populations produce
  Not Applicable.
- Period completion counts remain distinct
  from cohort completion rates.

### BR-RPT-049 - Maintenance Duration Calculation

**Rule Statement**

Where maintenance duration metrics are
supported, durations must be calculated
from explicitly defined authoritative
lifecycle events.

**Attributes**

- **Category:** Calculation
- **Enforcement:** Conditional
- **Release:** Post-MVP
- **Applicable Entities:** Maintenance Request,
  Work Order, Status History
- **Requirement References:** FR-RPT-004,
  FR-RPT-005
- **User Story References:** US-RPT-007–009

**Conditions**

Potential duration metrics include:

- Time to assessment.
- Time to contractor assignment.
- Time to commencement.
- Time to completion.
- Outstanding request age.

For a supported completed duration:

    Duration =
        Authoritative End Timestamp
        - Authoritative Start Timestamp

For an average duration:

    Average Duration =
        Sum of Eligible Durations
        / Count of Eligible Durations

The proposed default uses elapsed time.

Business-hour calculations require separately
defined calendars and exclusion policies.

Incomplete records must not contribute zero
completion duration.

**Exceptions**

Approved historical records with incomplete
timestamps may be excluded from duration
calculations, with coverage limitations
identified.

**Violation Handling**

Prevent invalid or misleading duration metrics.

**Verification Criteria**

- Durations use authoritative timestamps.
- Negative durations are rejected.
- Incomplete records do not contribute
  fabricated completion durations.
- Empty duration populations produce
  Not Applicable.

## 8. Agency Operational Reporting

### BR-RPT-050 - Agency Operational Reporting

**Rule Statement**

Agency operational reports must aggregate
approved operational metrics from eligible
agency business records.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Agency,
  Operational Report
- **Requirement References:** FR-RPT-005
- **User Story References:** US-RPT-009

**Conditions**

Supported agency operational metrics may
include approved:

- Property portfolio size.
- Rental unit occupancy.
- Current tenancy counts.
- Tenancy commencement activity.
- Tenancy termination activity.
- Outstanding rental balances.
- Maintenance request volumes.
- Outstanding maintenance workloads.
- Completed maintenance activity.

Inspection and compliance metrics may be
included only where those domains are
implemented and their reporting definitions
have been approved.

**Exceptions**

Additional operational metrics require
approved reporting definitions.

**Violation Handling**

Prevent unsupported agency operational metrics.

**Verification Criteria**

- Agency metrics reconcile with source domains.
- Unsupported domains do not produce fabricated
  metrics.
- Organisational isolation remains effective.

### BR-RPT-051 - Agency Operational Metric Independence

**Rule Statement**

Agency operational reporting must preserve
the independent meaning of metrics derived
from different business domains.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** Post-MVP
- **Applicable Entities:** Operational Report,
  Reporting Metric
- **Requirement References:** FR-RPT-005
- **User Story References:** US-RPT-009

**Conditions**

Operational reporting must distinguish:

- Current portfolio size.
- Property registration activity.
- Current occupancy.
- Tenancy commencement activity.
- Current maintenance backlog.
- Maintenance completion activity.
- Outstanding rental balances.
- Recorded financial transaction activity.

Point-in-time metrics must not be presented
as period activity metrics.

Operational performance must not be reduced
to an unsupported composite performance
score.

**Exceptions**

Composite indicators may be introduced
through separately approved calculation
definitions.

**Violation Handling**

Prevent ambiguous or unsupported operational
performance conclusions.

**Verification Criteria**

- Point-in-time and period metrics remain
  distinguishable.
- Cross-domain metrics preserve their
  authoritative meanings.
- Unsupported composite scores are not generated.

## 9. Operational Dashboards

### BR-RPT-052 - Role-Specific Dashboard Visibility

**Rule Statement**

Operational dashboards must present information
appropriate to the requesting actor's effective
permissions and resource relationships.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Dashboard, User,
  Agency Membership, Stakeholder Association
- **Requirement References:** FR-RPT-006,
  FR-IAM-007, FR-IAM-009
- **User Story References:** US-RPT-010–014

**Conditions**

Dashboard eligibility must evaluate:

- Applicable agency context.
- Effective role permissions.
- Resource-level permissions.
- Stakeholder relationships.
- Information disclosure restrictions.
- Implemented feature availability.

Dashboard visibility must not independently
grant access to underlying operational records.

**Exceptions**

Users possessing multiple authorised roles
may access multiple dashboard contexts.

**Violation Handling**

Prevent unauthorised dashboard information.

**Verification Criteria**

- Dashboards reflect effective permissions.
- Multiple roles do not bypass scope restrictions.
- Restricted dashboard components remain
  inaccessible.

### BR-RPT-053 - Agency Administrator Dashboard Scope

**Rule Statement**

Agency administrator dashboards may present
authorised agency-wide operational information.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Agency Administrator,
  Dashboard, Agency
- **Requirement References:** FR-RPT-006
- **User Story References:** US-RPT-010

**Conditions**

Eligible dashboard information may include:

- Agency portfolio summary.
- Property and rental unit counts.
- Occupancy information.
- Current tenancy information.
- Outstanding rental balances.
- Maintenance activity.
- Staff and membership summaries.
- Relevant operational notifications.

Financial and sensitive administrative
information must remain subject to applicable
permissions.

**Exceptions**

Restricted administrative information may
require additional explicit permissions.

**Violation Handling**

Exclude unauthorised agency dashboard information.

**Verification Criteria**

- Eligible agency-wide metrics are available.
- Other agencies' information is excluded.
- Sensitive metrics remain permission-controlled.

### BR-RPT-054 - Property Manager Dashboard Scope

**Rule Statement**

Property manager dashboards must present
operational information within the manager's
authorised portfolio scope.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Property Manager,
  Dashboard, Manager Assignment
- **Requirement References:** FR-RPT-006
- **User Story References:** US-RPT-011

**Conditions**

Eligible dashboard information may include:

- Assigned properties.
- Rental unit occupancy.
- Relevant tenancies.
- Outstanding rental obligations.
- Authorised rental balance information.
- Outstanding maintenance requests.
- Relevant work order progress.
- Operational notifications.

Portfolio visibility must follow effective
permissions and manager assignments.

**Exceptions**

Explicitly authorised broader portfolio
permissions may establish additional visibility.

**Violation Handling**

Exclude unauthorised portfolio information.

**Verification Criteria**

- Managers receive authorised portfolio metrics.
- Unrelated properties are excluded.
- Assignment changes affect applicable visibility.

### BR-RPT-055 - Property Owner Dashboard Scope

**Rule Statement**

Property owner dashboards must present only
authorised information concerning the owner's
applicable property relationships.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Property Owner,
  Dashboard, Property Ownership
- **Requirement References:** FR-RPT-006
- **User Story References:** US-RPT-012

**Conditions**

Eligible dashboard information may include:

- Associated properties.
- Property occupancy.
- Authorised property financial summaries.
- Relevant maintenance activity.
- Permitted property-related communications.

Joint ownership must not automatically
establish entitlement to an entire agency's
financial information.

Property-level financial values must not be
represented as an individual owner's personal
financial entitlement unless an approved
ownership allocation policy supports that
calculation.

**Exceptions**

Approved historical ownership access may
establish limited historical visibility.

**Violation Handling**

Exclude unauthorised owner dashboard information.

**Verification Criteria**

- Owners receive information for eligible
  properties.
- Unrelated properties are excluded.
- Confidential tenant information remains
  protected.
- Property totals are not misrepresented as
  individual owner entitlements.

### BR-RPT-056 - Tenant Dashboard Scope

**Rule Statement**

Tenant dashboards must present information
restricted to the tenant's authorised account
and tenancy relationships.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Tenant, Dashboard,
  Tenancy Association
- **Requirement References:** FR-RPT-006
- **User Story References:** US-RPT-013

**Conditions**

Eligible dashboard information may include:

- Current tenancy information.
- Applicable rental obligations.
- Authorised tenancy rental balances.
- Recorded rental payment information.
- Relevant maintenance requests.
- Permitted communications.
- Operational notifications.

Shared tenancy balances must not automatically
be represented as an individual tenant's
separate financial liability.

**Exceptions**

Approved historical tenancy access may
establish limited historical visibility.

**Violation Handling**

Exclude unauthorised tenant dashboard information.

**Verification Criteria**

- Tenants receive information for eligible
  tenancies.
- Unrelated tenancy information is excluded.
- Shared balances remain correctly identified.
- Confidential information concerning other
  stakeholders remains protected.

### BR-RPT-057 - Contractor Dashboard Scope

**Rule Statement**

Contractor dashboards must present information
restricted to the contractor's authorised
maintenance responsibilities.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Contractor,
  Dashboard, Work Order, Contractor Assignment
- **Requirement References:** FR-RPT-006
- **User Story References:** US-RPT-014

**Conditions**

Eligible dashboard information may include:

- Assigned work orders.
- Applicable work order priorities.
- Scheduled maintenance activities.
- Work order progress.
- Relevant maintenance communications.
- Permitted historical work order information.

Contractor dashboards must not independently
establish access to:

- Unrelated maintenance requests.
- Agency-wide financial information.
- Unrelated tenant information.
- Unrelated property portfolios.

**Exceptions**

Approved historical assignment access may
establish limited historical visibility.

**Violation Handling**

Exclude unauthorised contractor dashboard
information.

**Verification Criteria**

- Contractors receive eligible work order
  information.
- Unrelated assignments are excluded.
- Revoked assignments affect applicable access.

### BR-RPT-058 - Dashboard Metric Consistency

**Rule Statement**

Dashboard metrics must remain consistent with
their authoritative business definitions and
applicable reporting contexts.

**Attributes**

- **Category:** Derivation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Dashboard,
  Reporting Metric
- **Requirement References:** FR-RPT-006
- **User Story References:** US-RPT-010–014

**Conditions**

Dashboard metrics must identify or inherit:

- Applicable metric definition.
- Resource scope.
- Evaluation date or reporting period.
- Relevant filters.
- Freshness information.

Where a dashboard metric provides access to
its underlying records, the corresponding
record population must use compatible
eligibility and filtering rules.

**Exceptions**

Summary metrics may omit detailed supporting
records where disclosure restrictions apply.

**Violation Handling**

Prevent inconsistent dashboard metrics.

**Verification Criteria**

- Dashboard values reconcile with equivalent
  report definitions.
- Supporting record collections use compatible
  filters.
- Restricted underlying information remains
  protected.

### BR-RPT-059 - Dashboard Operational Independence

**Rule Statement**

Dashboard and reporting operations must not
independently modify authoritative operational
business information.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Dashboard, Report,
  Operational Record
- **Requirement References:** FR-RPT-001–006
- **User Story References:** US-RPT-001–014

**Conditions**

Retrieving or refreshing reporting information
must not independently:

- Create rental charges.
- Record rental payments.
- Allocate payments.
- Change tenancy states.
- Change property occupancy source information.
- Complete maintenance requests.
- Complete work orders.
- Complete compliance obligations.

Operational actions initiated through dashboard
interfaces must follow their independently
governed business operations.

**Exceptions**

Reporting infrastructure may update derived
caches, generation metadata and authorised
reporting history.

**Violation Handling**

Prevent unintended operational side effects.

**Verification Criteria**

- Dashboard retrieval does not modify
  operational records.
- Report refresh does not establish financial
  transactions.
- Dashboard-initiated operational actions
  enforce their domain business rules.

## 10. Reporting Access, Reliability and Accountability

### BR-RPT-060 - Reporting Access Revocation

**Rule Statement**

Reporting access must remain subject to
effective account, permission and stakeholder
relationship revocation.

**Attributes**

- **Category:** Authorisation
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** User, Report,
  Dashboard, Reporting Cache
- **Requirement References:** FR-IAM-009,
  NFR-SEC-003
- **User Story References:** US-RPT-001–014
- **Related Business Rules:** BR-GLB-012,
  BR-IAM-040

**Conditions**

Applicable access revocation events include:

- User account suspension.
- Agency account suspension.
- Agency membership removal.
- Permission revocation.
- Manager assignment termination.
- Ownership relationship termination.
- Tenancy association termination.
- Contractor assignment termination.

Previously generated or cached reporting
results must not bypass current retrieval
permissions.

**Exceptions**

Approved historical access and legal disclosure
policies may establish independently authorised
retrieval eligibility.

Previously downloaded information cannot be
assumed to be remotely revocable.

**Violation Handling**

Deny further unauthorised reporting retrieval.

**Verification Criteria**

- Removed members cannot retrieve protected
  reporting results.
- Cached dashboards do not bypass revocation.
- Historical report retrieval re-evaluates
  applicable permissions.

### BR-RPT-061 - Reporting Failure Representation

**Rule Statement**

Reporting failures and incomplete results must
remain distinguishable from successfully
calculated reporting values.

**Attributes**

- **Category:** Operational
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Report, Dashboard,
  Reporting Metric
- **Requirement References:** NFR-REL-004,
  NFR-USA-003
- **User Story References:** US-RPT-001–014

**Conditions**

Reporting failures may include:

- Unavailable authoritative information.
- Calculation failure.
- Infrastructure failure.
- Reporting timeout.
- Incomplete historical information.
- Failed cache refresh.

A failed calculation must not be represented
as a successful zero-valued result.

Partial reporting results must identify their
limitations.

**Exceptions**

A previously generated result may be presented
where approved freshness and disclosure
policies permit it.

**Violation Handling**

Return an appropriate failure or explicitly
identified incomplete result.

**Verification Criteria**

- Failed calculations remain distinguishable.
- Missing financial information is not
  represented as zero.
- Partial dashboard failures do not fabricate
  successful metrics.

### BR-RPT-062 - Reporting Administrative Accountability

**Rule Statement**

Designated significant reporting operations
must establish appropriate accountability
information.

**Attributes**

- **Category:** Historical
- **Enforcement:** Mandatory
- **Release:** MVP and Post-MVP
- **Applicable Entities:** Report, User,
  Audit Event
- **Requirement References:** DR-AUD-001,
  NFR-SEC-008
- **User Story References:** US-RPT-001–003,
  US-RPT-009
- **Related Business Rules:** BR-GLB-033,
  BR-GLB-034

**Conditions**

Designated reporting accountability may
include applicable:

- Report generation actor.
- Agency context.
- Report type.
- Generation timestamp.
- Requested reporting scope.
- Significant access denial events.
- Sensitive report retrieval.
- Reporting definition changes.
- Approved report export activity.

Audit records must not unnecessarily duplicate
sensitive financial or personal information.

**Exceptions**

Routine dashboard retrieval may follow
a less detailed approved audit policy.

Report export accountability applies only
where export functionality has been approved
and implemented.

**Violation Handling**

Prevent designated reporting operations from
bypassing applicable accountability requirements.

**Verification Criteria**

- Significant reporting operations establish
  required accountability information.
- Sensitive information is not unnecessarily
  duplicated in audit records.
- Failed operations remain distinguishable
  from successful operations.

## 11. Reporting Classification Specifications

### 11.1 Reporting Metric Categories

| Category         | Description                                                      | Examples                                                          |
|------------------|------------------------------------------------------------------|-------------------------------------------------------------------|
| Point-in-Time    | Describes an eligible population at a specified evaluation date. | Current occupancy, outstanding balance, open maintenance requests |
| Period Activity  | Describes events occurring within a reporting period.            | Recorded payments, submitted requests, completed work orders      |
| Balance Movement | Describes changes between opening and closing positions.         | Outstanding rental balance movement                               |
| Cohort-Based     | Describes outcomes for a consistently selected population.       | Maintenance completion rate                                       |
| Time-Weighted    | Describes exposure across a reporting period.                    | Period occupancy rate                                             |
| Duration-Based   | Describes elapsed time between defined events.                   | Average maintenance completion duration                           |

Metric categories must remain distinguishable.

### 11.2 Reporting Evaluation Modes

The proposed evaluation modes are:

| Mode                     | Description                                                  |
|--------------------------|--------------------------------------------------------------|
| Current                  | Evaluates the currently effective business context.          |
| Historical Point-in-Time | Evaluates a specified historical business date or timestamp. |
| Historical Period        | Evaluates activity within a specified historical period.     |
| Current Period           | Evaluates activity within an ongoing reporting period.       |

A current period must not be represented as
a completed period.

### 11.3 Proposed Reporting Result States

| State       | Description                                                     |
|-------------|-----------------------------------------------------------------|
| Available   | The result has been successfully calculated or retrieved.       |
| Partial     | The result is available with explicitly identified limitations. |
| Unavailable | The result cannot currently be calculated or retrieved.         |

Freshness remains a separate property of
an available or partial result.

A stale result must not automatically be
represented as unavailable if approved
policies permit its display.

These classifications describe reporting
outcomes rather than operational entity
lifecycles.

## 12. Conceptual Reporting Relationships

### 12.1 Reporting Data Flow

The following diagram represents conceptual
reporting responsibilities rather than a
final system architecture.

```mermaid
flowchart TD
    A[Reporting request] --> B[Validate account and agency context]
    B --> C[Evaluate reporting permissions]
    C --> D[Establish authorised resource population]
    D --> E[Validate evaluation context and filters]

    P[Property and rental unit records] --> F[Select authoritative information]
    T[Tenancy records] --> F
    FIN[Financial records] --> F
    M[Maintenance records] --> F
    H[Historical records] --> F

    E --> F
    F --> G[Apply approved metric definitions]
    G --> I[Calculate and aggregate]
    I --> J[Validate consistency and reconciliation]
    J --> K[Apply information disclosure restrictions]
    K --> L[Present reporting result]
```

Authorisation must constrain the source
population before aggregation.

Information disclosure restrictions must
also be enforced when presenting results.

### 12.2 Reporting Conceptual Relationships

```mermaid
erDiagram
    AGENCY ||--o{ PROPERTY : manages
    PROPERTY ||--o{ RENTAL_UNIT : contains
    RENTAL_UNIT ||--o{ TENANCY : accommodates

    TENANCY ||--o{ RENT_CHARGE : establishes
    TENANCY ||--o{ PAYMENT : receives

    RENT_CHARGE ||--o{ PAYMENT_ALLOCATION : receives
    PAYMENT ||--o{ PAYMENT_ALLOCATION : distributes

    PROPERTY ||--o{ MAINTENANCE_REQUEST : concerns
    MAINTENANCE_REQUEST ||--o{ WORK_ORDER : generates

    REPORT_DEFINITION ||--o{ METRIC_DEFINITION : contains
    REPORT_DEFINITION ||--o{ REPORT_RESULT : produces
    REPORT_RESULT ||--o{ METRIC_RESULT : contains

    METRIC_DEFINITION ||--o{ METRIC_RESULT : defines
    REPORTING_CONTEXT ||--o{ REPORT_RESULT : governs

    DASHBOARD_DEFINITION ||--o{ DASHBOARD_COMPONENT : contains
    METRIC_DEFINITION ||--o{ DASHBOARD_COMPONENT : supports
```

Report definitions, reporting contexts and
metric results represent conceptual reporting
objects.

Their inclusion in this diagram does not
require each concept to become a persistent
database entity.

### 12.3 Authoritative Domain Ownership

| Information                          | Authoritative Domain                  |
|--------------------------------------|---------------------------------------|
| Agency ownership and membership      | Agency and Organisation Management    |
| Effective permissions                | User and Access Management            |
| Property and rental unit information | Property and Portfolio Management     |
| Tenancy periods and relationships    | Tenancy Management                    |
| Charges, payments and allocations    | Financial Management                  |
| Maintenance requests and work orders | Maintenance and Contractor Management |
| Inspection information               | Inspection Management                 |
| Compliance information               | Compliance Management                 |
| Metric definitions and aggregation   | Reporting and Analytics               |

Reporting and analytics must consume
authoritative domain information rather
than duplicate its business ownership.

## 13. Financial Reporting Calculation Policies

### 13.1 Financial Metric Definitions

| Metric                     | Calculation                                               |
|----------------------------|-----------------------------------------------------------|
| Gross Rental Charges       | Sum of eligible original charge amounts                   |
| Net Rental Charges         | Gross charges plus effective net charge adjustments       |
| Gross Recorded Payments    | Sum of eligible original recorded payments                |
| Net Recorded Payments      | Gross payments less effective payment reversals           |
| Net Allocated Payments     | Effective allocations less effective allocation reversals |
| Outstanding Rental Balance | Net effective charges less net effective allocations      |
| Unallocated Payment Amount | Net effective payments less net effective allocations     |
| Net Property Income        | Recognised income less recognised expenses                |

All financial metrics must use compatible
evaluation contexts.

### 13.2 Partial Payment Example

An eligible tenancy contains the following
financial records:

| Record                 |  Amount |
|------------------------|--------:|
| Rental Charge A        | $550.00 |
| Rental Charge B        | $550.00 |
| Recorded Payment       | $700.00 |
| Allocation to Charge A | $550.00 |
| Allocation to Charge B | $150.00 |

The resulting metrics are:

    Net Rental Charges = $1,100.00

    Net Recorded Payments = $700.00

    Net Allocated Payments = $700.00

    Outstanding Rental Balance =
        $1,100.00 - $700.00
        = $400.00

    Unallocated Payment Amount =
        $700.00 - $700.00
        = $0.00

The payment must be counted once despite
its two allocation relationships.

### 13.3 Unallocated Payment Example

| Record               |  Amount |
|----------------------|--------:|
| Rental Charges       | $550.00 |
| Recorded Payment     | $700.00 |
| Effective Allocation | $550.00 |

    Outstanding Rental Balance = $0.00

    Unallocated Payment Amount = $150.00

The tenancy has no outstanding charge balance
and has $150.00 in unallocated recorded
payment value.

The unallocated amount must not be represented
as a negative outstanding charge balance.

### 13.4 Payment Reversal Example

Initial financial position:

| Metric                |  Amount |
|-----------------------|--------:|
| Net Charges           | $550.00 |
| Net Recorded Payments | $400.00 |
| Net Allocations       | $400.00 |
| Outstanding Balance   | $150.00 |

Following an authorised full payment reversal
and corresponding allocation reversal:

| Metric                |  Amount |
|-----------------------|--------:|
| Net Charges           | $550.00 |
| Net Recorded Payments |   $0.00 |
| Net Allocations       |   $0.00 |
| Outstanding Balance   | $550.00 |

The original payment and allocation must
remain historically identifiable.

### 13.5 Opening and Closing Balance Example

| Financial Movement            |    Amount |
|-------------------------------|----------:|
| Opening Outstanding Balance   |   $200.00 |
| Rental Charges During Period  | $2,200.00 |
| Charge-Reducing Adjustments   |   $100.00 |
| Net Allocations During Period | $1,900.00 |

    Closing Outstanding Balance =
        $200.00 + $2,200.00
        - $100.00 - $1,900.00
        = $400.00

The closing balance must reconcile with
authoritative effective charge balances
at the closing evaluation boundary.

### 13.6 Cross-Period Allocation Example

A rental charge of $550.00 becomes effective
during January.

A payment of $550.00 is recorded and allocated
during February.

| Metric                      | January | February |
|-----------------------------|--------:|---------:|
| Opening Outstanding Balance |   $0.00 |  $550.00 |
| Net Charge Movements        | $550.00 |    $0.00 |
| Net Allocation Movements    |   $0.00 |  $550.00 |
| Closing Outstanding Balance | $550.00 |    $0.00 |

February contains payment allocation activity
without corresponding February charge creation.

This is a valid financial outcome.

### 13.7 Property Income Recognition Example

Under an approved cash-basis operational
reporting policy:

| Metric                       |    Amount |
|------------------------------|----------:|
| Recognised Property Receipts | $2,200.00 |
| Recognised Property Expenses |   $450.00 |
| Net Property Income          | $1,750.00 |

Unpaid rental charges and unpaid contractor
invoices must follow the applicable recognition
policy rather than automatically being treated
as received income or paid expenses.

### 13.8 Financial Reporting Limitations

EstateCore financial reports represent
operational information derived from
recorded business transactions.

They must not independently be represented as:

- Certified accounting statements.
- Verified bank account balances.
- Regulated trust account statements.
- Tax assessments.
- Independent financial audits.

## 14. Occupancy Calculation Policies

### 14.1 Point-in-Time Occupancy

The proposed occupancy definition measures
contractual rental unit occupancy.

```mermaid
flowchart TD
    A[Evaluate rental unit] --> B{Eligible on evaluation date?}

    B -->|No| C[Exclude from population]
    B -->|Yes| D{Sufficient tenancy information?}

    D -->|No| E[Unknown occupancy]
    D -->|Yes| F{Eligible effective tenancy?}

    F -->|Yes| G[Occupied]
    F -->|No| H[Vacant]
```

Unknown occupancy must follow an approved
coverage policy rather than automatically
being classified as vacant.

### 14.2 Weighted Portfolio Occupancy Example

| Property   | Eligible Units | Occupied Units | Occupancy Rate |
|------------|---------------:|---------------:|---------------:|
| Property A |              1 |              1 |           100% |
| Property B |              4 |              2 |            50% |
| Property C |              5 |              3 |            60% |
| Total      |             10 |              6 |            60% |

The correct unit-weighted portfolio calculation
is:

    Portfolio Occupancy =
        (1 + 2 + 3) / (1 + 4 + 5) * 100
        = 60%

The arithmetic mean of individual property
occupancy percentages is not the approved
unit-weighted portfolio occupancy rate.

### 14.3 Empty Portfolio Example

    Eligible Rental Units = 0

    Occupied Rental Units = 0

    Occupancy Rate = Not Applicable

A portfolio without eligible rental units
must not be represented as having a 0%
occupancy rate.

### 14.4 Period Occupancy Example

A reporting period contains 30 business dates.

| Rental Unit | Eligible Unit-Days | Occupied Unit-Days |
|-------------|-------------------:|-------------------:|
| Unit A      |                 30 |                 30 |
| Unit B      |                 30 |                 15 |
| Unit C      |                 15 |                 10 |
| Total       |                 75 |                 55 |

    Period Occupancy =
        55 / 75 * 100
        = 73.33%

Unit C becomes eligible partway through the
reporting period.

Its earlier ineligible dates must not be
included in the denominator.

### 14.5 Historical Occupancy Example

A rental unit is occupied from 2027-01-01
until the exclusive tenancy end date of
2027-07-01.

| Evaluation Date | Occupancy                                |
|-----------------|------------------------------------------|
| 2026-12-31      | Vacant, if the unit was eligible         |
| 2027-01-01      | Occupied                                 |
| 2027-06-30      | Occupied                                 |
| 2027-07-01      | Vacant, if no subsequent tenancy applies |

Current tenancy termination does not erase
previous contractual occupancy.

### 14.6 Occupancy and Availability Independence

The following concepts must remain distinct:

- Rental unit lifecycle eligibility.
- Contractual occupancy.
- Physical occupancy.
- Operational rental availability.
- Property condition.
- Temporary unavailability.

An unoccupied rental unit may be temporarily
unavailable for rental.

The proposed default portfolio occupancy
denominator includes eligible active rental
units regardless of temporary availability.

An alternative lettable-unit occupancy metric
requires a separately approved definition.

## 15. Maintenance Reporting Calculation Policies

### 15.1 Maintenance Activity Metrics

| Metric                       | Proposed Definition                                                      |
|------------------------------|--------------------------------------------------------------------------|
| Submitted Requests           | Distinct requests submitted during the reporting period                  |
| Completed Requests           | Distinct requests with an eligible completion event during the period    |
| Current Outstanding Requests | Distinct requests occupying an outstanding state at the evaluation date  |
| Work Orders Created          | Distinct work orders created during the reporting period                 |
| Completed Work Orders        | Distinct work orders with an eligible completion event during the period |
| Priority Breakdown           | Distinct eligible requests grouped by effective priority                 |
| Status Breakdown             | Distinct eligible records grouped by effective lifecycle state           |

Reopened records and repeated completion
events must follow approved event-counting
and distinct-record policies.

### 15.2 Maintenance Request and Work Order Example

| Maintenance Request | Associated Work Orders |
|---------------------|-----------------------:|
| Request A           |                      3 |
| Request B           |                      2 |
| Request C           |                      1 |

    Maintenance Request Count = 3

    Work Order Count = 6

The two metrics describe different operational
populations.

### 15.3 Completion Rate Example

A cohort contains 20 eligible maintenance
requests.

At the evaluation date:

| Classification        | Count |
|-----------------------|------:|
| Completed             |    15 |
| Outstanding           |     5 |
| Total Eligible Cohort |    20 |

    Completion Rate =
        15 / 20 * 100
        = 75%

The completion rate must not use unrelated
requests completed outside the defined
cohort.

### 15.4 Maintenance Throughput Example

During a reporting period:

    Requests Submitted = 10

    Requests Completed = 14

The completion count may exceed the submission
count because some completed requests were
submitted during earlier periods.

This does not establish a cohort completion
rate of 140%.

A separately defined throughput ratio may
represent the relationship between incoming
and completed workloads.

### 15.5 Average Completion Duration Example

| Completed Request | Completion Duration |
|-------------------|--------------------:|
| Request A         |            24 hours |
| Request B         |            48 hours |
| Request C         |            72 hours |

    Average Completion Duration =
        (24 + 48 + 72) / 3
        = 48 hours

An additional outstanding request must not
be included with a fabricated completion
duration of zero.

### 15.6 Outstanding Maintenance Age

Where outstanding request age is supported:

    Outstanding Age =
        Evaluation Timestamp
        - Authoritative Submission Timestamp

Outstanding age must remain distinguishable
from completed request duration.

Reopening and paused-work periods require
approved interpretation policies where
they affect the metric definition.

## 16. Dashboard Information Policies

### 16.1 Proposed Dashboard Metric Catalogue

| Metric                      | Agency Administrator | Property Manager     | Property Owner             | Tenant                        | Contractor              |
|-----------------------------|----------------------|----------------------|----------------------------|-------------------------------|-------------------------|
| Portfolio property count    | Agency scope         | Authorised portfolio | Associated properties      | No                            | No                      |
| Rental unit count           | Agency scope         | Authorised portfolio | Associated properties      | No                            | No                      |
| Occupancy information       | Agency scope         | Authorised portfolio | Associated properties      | Relevant tenancy only         | No                      |
| Current tenancy information | Authorised scope     | Authorised portfolio | Permitted information      | Associated tenancies          | No                      |
| Outstanding rental balances | With permission      | With permission      | Permitted property summary | Associated tenancies          | No                      |
| Rental payment information  | With permission      | With permission      | Permitted property summary | Permitted tenancy information | No                      |
| Maintenance request summary | Agency scope         | Authorised portfolio | Associated properties      | Associated requests           | Assignment-related only |
| Work order summary          | Agency scope         | Authorised portfolio | Permitted information      | Permitted information         | Assigned work orders    |
| Operational notifications   | Eligible scope       | Eligible scope       | Eligible scope             | Eligible scope                | Eligible scope          |

The catalogue establishes proposed business
visibility boundaries.

The final permission matrix must be defined
during security design.

### 16.2 Dashboard Context Selection

Users possessing multiple authorised roles
or agency relationships must operate within
an explicitly established dashboard context.

For example, a user may be:

- A property manager within Agency A.
- A property owner associated with Agency B.
- A tenant associated with Agency C.

The user's relationships must not be silently
combined into an unrestricted cross-agency
dashboard.

### 16.3 Dashboard and Report Consistency

A dashboard metric and detailed report
must reconcile where they share equivalent:

- Metric definitions.
- Agency contexts.
- Resource populations.
- Evaluation dates.
- Reporting periods.
- Filters.
- Authoritative data versions.

Differences caused by legitimate scope or
freshness differences must remain identifiable.

### 16.4 Dashboard Feature Availability

Dashboards must not imply that unimplemented
capabilities are operational.

MVP dashboards must not require:

- Advanced financial reporting.
- Inspection reporting.
- Compliance reporting.
- Automated contractor invoicing.
- Advanced portfolio performance calculations.
- Advanced agency operational reporting.

Unavailable components may be omitted or
explicitly identified according to the
approved user interface policy.

## 17. Reporting Performance and Freshness Policies

### 17.1 Authoritative and Derived Information

Reporting implementations may use:

- Direct authoritative record queries.
- Derived reporting queries.
- Precalculated summaries.
- Cached reporting results.
- Approved historical snapshots.

The selected implementation must preserve
the applicable reporting business rules.

Derived information must not become an
independent authority for operational
business records.

### 17.2 Proposed Freshness Requirements

| Reporting Information           | Proposed Policy                                                                               |
|---------------------------------|-----------------------------------------------------------------------------------------------|
| Current rental balances         | Use current committed authoritative information or an equivalently consistent derived result. |
| Current tenancy information     | Reflect applicable committed tenancy information.                                             |
| Current occupancy               | Reflect applicable effective tenancy and rental unit information.                             |
| Maintenance dashboard summaries | May use bounded caching under an approved freshness policy.                                   |
| Portfolio performance summaries | May use bounded caching with identifiable refresh information.                                |
| Historical report snapshots     | Preserve the original identified evaluation context.                                          |

Exact cache lifetimes and refresh intervals
remain implementation decisions requiring
confirmation against reporting requirements.

### 17.3 Reporting Performance Requirements

Reporting functionality must satisfy applicable
non-functional performance requirements.

The existing reporting response-time target
must be evaluated using its defined baseline
dataset and workload.

Performance optimisation must not bypass:

- Organisational isolation.
- Resource-level authorisation.
- Financial reconciliation.
- Reporting calculation correctness.
- Historical reporting eligibility.

### 17.4 Reporting Cache Invalidation

Where reporting caches are implemented,
applicable invalidation or refresh events
may include:

- Property creation or archival.
- Rental unit creation or archival.
- Tenancy commencement or termination.
- Rental charge generation.
- Payment recording.
- Payment allocation.
- Financial reversal.
- Maintenance lifecycle transition.
- Manager assignment modification.
- Stakeholder relationship modification.
- Permission modification.

Access revocation must remain effective
independently of cache invalidation timing.

## 18. Historical Reporting Policies

### 18.1 Historical Population Eligibility

Historical reporting must distinguish:

- Resources eligible at the historical
  evaluation date.
- Resources currently eligible.
- Resources currently accessible to the
  requesting actor.

Historical eligibility and current disclosure
authority must both be evaluated.

### 18.2 Historical Correction Example

A payment is originally recorded as $500.00.

An authorised correction subsequently establishes
an effective net payment value of $450.00.

A recalculated historical report may show
$450.00 under the approved correction policy.

A previously issued report may have shown
$500.00.

The two results must remain distinguishable
where previously issued reporting information
is retained.

### 18.3 Reporting Definition Changes

Changes to reporting definitions may affect:

- Metric calculations.
- Record eligibility.
- Temporal attribution.
- Aggregation methods.
- Recognition policies.
- Precision.
- Historical comparability.

Significant definition changes must remain
identifiable.

Previously generated results must not be
represented as having used a newer definition
unless they have been recalculated accordingly.

### 18.4 Reporting Retention

Persisted reporting results, where supported,
must follow approved retention and privacy
policies.

Reporting snapshots must not become an
uncontrolled duplicate archive of personal
or financial information.

The retention policy must distinguish:

- Authoritative operational records.
- Temporary reporting caches.
- Persisted reporting snapshots.
- Report generation metadata.
- Reporting audit information.

## 19. Requirement Traceability

### 19.1 Functional Requirement Traceability

| Requirement | Principal Business Rule References                                         |
|-------------|----------------------------------------------------------------------------|
| FR-RPT-001  | BR-RPT-001–032                                                             |
| FR-RPT-002  | BR-RPT-005–018, BR-RPT-029, BR-RPT-033–035, BR-RPT-040–042                 |
| FR-RPT-003  | BR-RPT-005–018, BR-RPT-033–040                                             |
| FR-RPT-004  | BR-RPT-005–018, BR-RPT-043–049                                             |
| FR-RPT-005  | BR-RPT-005–018, BR-RPT-048–051                                             |
| FR-RPT-006  | BR-RPT-001–006, BR-RPT-010–015, BR-RPT-018, BR-RPT-052–062                 |
| FR-AGY-009  | BR-RPT-001                                                                 |
| FR-IAM-007  | BR-RPT-002, BR-RPT-052                                                     |
| FR-IAM-009  | BR-RPT-001–004, BR-RPT-019, BR-RPT-033, BR-RPT-043, BR-RPT-052, BR-RPT-060 |
| FR-PRP-010  | BR-RPT-036–038                                                             |
| FR-FIN-001  | BR-RPT-021                                                                 |
| FR-FIN-002  | BR-RPT-021                                                                 |
| FR-FIN-003  | BR-RPT-022                                                                 |
| FR-FIN-004  | BR-RPT-023, BR-RPT-025                                                     |
| FR-FIN-005  | BR-RPT-024, BR-RPT-025, BR-RPT-030, BR-RPT-032                             |
| FR-FIN-006  | BR-RPT-024                                                                 |
| FR-FIN-007  | BR-RPT-021–023, BR-RPT-026, BR-RPT-032                                     |
| FR-FIN-008  | BR-RPT-026, BR-RPT-030                                                     |
| FR-FIN-009  | BR-RPT-027, BR-RPT-029                                                     |
| FR-FIN-010  | BR-RPT-028, BR-RPT-029                                                     |
| FR-FIN-011  | BR-RPT-028                                                                 |
| FR-MNT-003  | BR-RPT-047                                                                 |
| FR-MNT-005  | BR-RPT-045                                                                 |
| FR-MNT-008  | BR-RPT-046                                                                 |

### 19.2 Cross-Cutting Requirement Traceability

| Requirement | Principal Business Rule References |
|-------------|------------------------------------|
| NFR-PER-005 | BR-RPT-018                         |
| NFR-SEC-003 | BR-RPT-060                         |
| NFR-SEC-004 | BR-RPT-001                         |
| NFR-SEC-008 | BR-RPT-062                         |
| NFR-PRV-002 | BR-RPT-004                         |
| NFR-USA-003 | BR-RPT-061                         |
| NFR-REL-002 | BR-RPT-015                         |
| NFR-REL-004 | BR-RPT-061                         |
| DR-STO-003  | BR-RPT-014, BR-RPT-020             |
| DR-STO-004  | BR-RPT-007, BR-RPT-008             |
| DR-RET-002  | BR-RPT-016, BR-RPT-017, BR-RPT-039 |
| DR-AUD-001  | BR-RPT-062                         |
| DR-AUD-002  | BR-RPT-017                         |

### 19.3 User Story Traceability

| User Story | Principal Business Rule References         |
|------------|--------------------------------------------|
| US-RPT-001 | BR-RPT-001–032                             |
| US-RPT-002 | BR-RPT-001–032                             |
| US-RPT-003 | BR-RPT-012–017, BR-RPT-019–032             |
| US-RPT-004 | BR-RPT-033–039                             |
| US-RPT-005 | BR-RPT-035–040                             |
| US-RPT-006 | BR-RPT-029, BR-RPT-033–035, BR-RPT-040–042 |
| US-RPT-007 | BR-RPT-043–049                             |
| US-RPT-008 | BR-RPT-044–047                             |
| US-RPT-009 | BR-RPT-048–051, BR-RPT-062                 |
| US-RPT-010 | BR-RPT-052, BR-RPT-053, BR-RPT-058–062     |
| US-RPT-011 | BR-RPT-052, BR-RPT-054, BR-RPT-058–062     |
| US-RPT-012 | BR-RPT-052, BR-RPT-055, BR-RPT-058–062     |
| US-RPT-013 | BR-RPT-052, BR-RPT-056, BR-RPT-058–062     |
| US-RPT-014 | BR-RPT-052, BR-RPT-057, BR-RPT-058–062     |

Cross-domain reporting rules remain applicable
to all reporting user stories where their
conditions are satisfied.

## 20. Domain Dependencies

### 20.1 Agency and Organisation Management

Reporting depends on:

- Organisational ownership.
- Agency account eligibility.
- Agency membership.
- Organisational isolation.

### 20.2 User and Access Management

Reporting depends on:

- Authentication.
- Role-based access control.
- Resource-level authorisation.
- Stakeholder relationships.
- Information-level permissions.
- Effective access revocation.

### 20.3 Property and Portfolio Management

Portfolio reporting depends on:

- Property identity.
- Rental unit identity.
- Property lifecycle information.
- Rental unit lifecycle information.
- Ownership relationships.
- Manager assignments.
- Occupancy definitions.

### 20.4 Tenancy Management

Occupancy and tenancy reporting depend on:

- Authoritative tenancy periods.
- Tenancy lifecycle information.
- Rental unit associations.
- Tenant associations.
- Historical tenancy information.

### 20.5 Financial Management

Financial reporting depends on:

- Authoritative rental charges.
- Recorded rental payments.
- Payment allocations.
- Financial adjustments.
- Financial reversals.
- Outstanding balance definitions.
- Income and expense recognition policies.

Advanced financial reporting must not
redefine financial management calculations.

### 20.6 Maintenance and Contractor Management

Maintenance reporting depends on:

- Maintenance request identities.
- Work order identities.
- Lifecycle states.
- Priority assessments.
- Contractor assignments.
- Authoritative lifecycle timestamps.
- Historical maintenance information.

### 20.7 Communication and Notifications

Dashboard notification summaries depend on
implemented communication and notification
functionality.

Dashboard retrieval must not independently
acknowledge or modify notification state.

### 20.8 Inspection Management

Future inspection reporting may consume
approved inspection information.

MVP reporting must not depend on inspection
management.

### 20.9 Compliance Management

Future compliance reporting may consume
approved compliance information.

Compliance summaries must not establish
unsupported legal compliance conclusions.

MVP reporting must not depend on compliance
management.

### 20.10 Platform Administration

Platform-level operational reporting remains
subject to the platform administration
specification.

Agency reporting permissions must not
independently establish platform-wide
reporting authority.

## 21. Release and Enforcement Considerations

### 21.1 MVP Reporting Functionality

The currently defined MVP reporting scope
includes the following Should Have capabilities:

- Property and rental unit occupancy reporting.
- Portfolio occupancy calculations.
- Maintenance activity reporting.
- Maintenance status and priority summaries.
- Agency administrator dashboards.
- Property manager dashboards.
- Property owner dashboards.
- Tenant dashboards.
- Contractor dashboards.

Where these capabilities are implemented,
their applicable mandatory business rules
must be enforced.

Mandatory business rule enforcement does
not change a Should Have requirement into
a Must Have release requirement.

### 21.2 MVP Financial Summary Independence

MVP financial summary retrieval is governed
by the financial management specification.

MVP dashboards may present authorised rental
balances and supported financial summaries
without implementing the complete Post-MVP
financial reporting capability.

Post-MVP financial reporting rules must not
be interpreted as requiring advanced
financial reporting during the MVP.

Existing financial management business rules
remain authoritative for MVP financial
summary calculations.

### 21.3 Post-MVP Mandatory Functionality

Mandatory Post-MVP financial reporting
capabilities include:

- Property-level financial reporting.
- Agency-level financial reporting.
- Financial report reconciliation.

These capabilities depend on the applicable
approved financial management functionality.

### 21.4 Post-MVP Should Have Functionality

Post-MVP Should Have reporting capabilities
include:

- Portfolio performance reporting.
- Agency operational reporting.

Advanced occupancy, maintenance performance
and comparative reporting calculations may
be introduced where supported by approved
scope and metric definitions.

### 21.5 Conditional Reporting Rules

Conditional business rules govern applicable:

- Period-based occupancy calculations.
- Portfolio performance metric eligibility.
- Portfolio performance comparisons.
- Maintenance completion rates.
- Maintenance duration calculations.

Conditional enforcement does not independently
establish a requirement to implement the
associated capability.

### 21.6 Reporting Architecture Independence

The reporting business rules do not require
a separate reporting service, data warehouse
or analytics database.

The final architecture must be determined
according to approved:

- Functional requirements.
- Performance requirements.
- Data consistency requirements.
- Security requirements.
- Maintainability requirements.
- Deployment constraints.

## 22. Unresolved Business Decisions

The following decisions require confirmation
before affected reporting rules are considered
final.

| Identifier | Decision                                         | Related Business Rules | Proposed Direction                                                              | Status     |
|------------|--------------------------------------------------|------------------------|---------------------------------------------------------------------------------|------------|
| BD-RPT-001 | Reporting permission granularity                 | BR-RPT-002–004         | Report-type, resource-level and information-level permissions                   | Unresolved |
| BD-RPT-002 | Reporting period limits                          | BR-RPT-007             | Supported bounded reporting ranges                                              | Unresolved |
| BD-RPT-003 | Reporting timezone                               | BR-RPT-008             | Reuse approved cross-domain business timezone                                   | Proposed   |
| BD-RPT-004 | Reporting date attribution                       | BR-RPT-009             | Explicit date attribution per metric                                            | Unresolved |
| BD-RPT-005 | Supported reporting filters                      | BR-RPT-010             | Report-specific validated filters                                               | Unresolved |
| BD-RPT-006 | Reporting context metadata                       | BR-RPT-011             | Explicit scope, period, evaluation date and freshness                           | Proposed   |
| BD-RPT-007 | Missing information coverage                     | BR-RPT-013             | Distinguish zero, unknown, unavailable and not applicable                       | Proposed   |
| BD-RPT-008 | Percentage display precision                     | BR-RPT-014             | Two decimal places                                                              | Proposed   |
| BD-RPT-009 | Reporting consistency model                      | BR-RPT-015             | Consistent related metrics; independently refreshed components identify context | Unresolved |
| BD-RPT-010 | Historical report reproduction                   | BR-RPT-017             | Distinguish recalculated history from previously issued results                 | Proposed   |
| BD-RPT-011 | Persisted report snapshots                       | BR-RPT-017             | Introduce only where exact reproduction is required                             | Unresolved |
| BD-RPT-012 | Reporting cache freshness limits                 | BR-RPT-018             | Metric-specific bounded freshness                                               | Unresolved |
| BD-RPT-013 | Financial reporting scope                        | BR-RPT-019             | Property, tenancy, portfolio and agency scopes where authorised                 | Proposed   |
| BD-RPT-014 | Rental charge date attribution                   | BR-RPT-021             | Explicit effective-date or due-date metric definitions                          | Unresolved |
| BD-RPT-015 | Payment date attribution                         | BR-RPT-022             | Approved recorded receipt business date                                         | Proposed   |
| BD-RPT-016 | Historical financial adjustment policy           | BR-RPT-026             | Preserve original transactions and distinguish restated results                 | Unresolved |
| BD-RPT-017 | Property income recognition basis                | BR-RPT-027             | Operational cash-basis reporting                                                | Proposed   |
| BD-RPT-018 | Property expense recognition basis               | BR-RPT-028             | Compatible operational cash-basis reporting                                     | Proposed   |
| BD-RPT-019 | Duplicate financial event recognition            | BR-RPT-027, BR-RPT-028 | Authoritative recognition relationships prevent double counting                 | Unresolved |
| BD-RPT-020 | Net property income definition                   | BR-RPT-029             | Recognised income less recognised expenses                                      | Proposed   |
| BD-RPT-021 | Financial reconciliation population              | BR-RPT-030, BR-RPT-032 | Compatible source populations and effective boundaries                          | Proposed   |
| BD-RPT-022 | Historical portfolio access                      | BR-RPT-033             | Current authority evaluated against historical resource eligibility             | Unresolved |
| BD-RPT-023 | Occupancy definition                             | BR-RPT-036             | Contractual rental unit occupancy                                               | Proposed   |
| BD-RPT-024 | Occupancy denominator eligibility                | BR-RPT-035, BR-RPT-038 | Distinct eligible active rental units                                           | Proposed   |
| BD-RPT-025 | Unknown occupancy handling                       | BR-RPT-036–039         | Explicit incomplete-information policy                                          | Unresolved |
| BD-RPT-026 | Period occupancy support                         | BR-RPT-040             | Unit-day weighted occupancy if approved                                         | Proposed   |
| BD-RPT-027 | Portfolio performance metric catalogue           | BR-RPT-041             | Supported authoritative operational and financial metrics                       | Unresolved |
| BD-RPT-028 | Portfolio comparison policies                    | BR-RPT-042             | Compatible definitions and explicit population differences                      | Unresolved |
| BD-RPT-029 | Maintenance status reporting groups              | BR-RPT-046             | Reuse authoritative lifecycle definitions                                       | Unresolved |
| BD-RPT-030 | Historical priority attribution                  | BR-RPT-047             | Effective priority at the applicable evaluation context                         | Unresolved |
| BD-RPT-031 | Maintenance completion cohort definition         | BR-RPT-048             | Consistent selected population and evaluation date                              | Unresolved |
| BD-RPT-032 | Maintenance cancellation and reopening treatment | BR-RPT-048             | Explicit cohort and completion-event policies                                   | Unresolved |
| BD-RPT-033 | Maintenance duration definitions                 | BR-RPT-049             | Authoritative lifecycle event timestamps                                        | Unresolved |
| BD-RPT-034 | Maintenance duration time basis                  | BR-RPT-049             | Elapsed time initially                                                          | Proposed   |
| BD-RPT-035 | Agency operational metric catalogue              | BR-RPT-050             | Supported cross-domain operational summaries                                    | Unresolved |
| BD-RPT-036 | Role-specific dashboard components               | BR-RPT-052–057         | Permission-controlled persona-specific dashboards                               | Unresolved |
| BD-RPT-037 | Joint ownership financial presentation           | BR-RPT-055             | Distinguish property totals from owner entitlements                             | Proposed   |
| BD-RPT-038 | Shared tenancy balance presentation              | BR-RPT-056             | Identify tenancy-level rather than individual liability                         | Proposed   |
| BD-RPT-039 | Dashboard context selection                      | BR-RPT-052             | Explicit agency and authorised role context                                     | Proposed   |
| BD-RPT-040 | Reporting failure presentation                   | BR-RPT-061             | Distinguish partial, unavailable and successful results                         | Proposed   |
| BD-RPT-041 | Reporting audit coverage                         | BR-RPT-062             | Significant sensitive and administrative reporting operations                   | Unresolved |
| BD-RPT-042 | Reporting snapshot retention                     | BR-RPT-017, BR-RPT-062 | Approved retention and privacy policies                                         | Unresolved |

Unresolved decisions must not be silently
resolved through implementation choices.

Decisions affecting approved requirements,
release scope or financial recognition
policies must be reviewed against the
corresponding planning specifications.

## 23. Verification Summary

### 23.1 Reporting Authorisation Verification

Verification must establish that:

- Reports remain organisationally isolated.
- Resource permissions constrain source
  populations before aggregation.
- Sensitive reporting information remains
  protected.
- Cached reporting results preserve access
  restrictions.
- Historical reporting does not bypass
  current disclosure authority.
- Access revocation remains effective.

### 23.2 Reporting Calculation Verification

Verification must establish that:

- Metrics use authoritative information.
- Reporting periods remain valid.
- Temporal boundaries remain consistent.
- Date attribution follows approved definitions.
- Aggregation prevents duplicate counting.
- Missing information remains distinguishable.
- Calculation precision remains appropriate.
- Related reporting values remain consistent.

### 23.3 Financial Reporting Verification

Verification must establish that:

- Financial totals preserve exact decimal
  representation.
- Rental charges are aggregated correctly.
- Payments are counted independently of
  allocations.
- Allocation totals remain consistent.
- Outstanding balances reconcile.
- Unallocated payment amounts remain
  independently identifiable.
- Financial reversals are accounted for.
- Income and expense recognition remains
  consistent.
- Opening and closing balances reconcile.
- Cross-period allocations are represented
  correctly.

### 23.4 Portfolio Reporting Verification

Verification must establish that:

- Properties are counted distinctly.
- Rental units are counted distinctly.
- Occupancy follows authoritative tenancy
  information.
- Multiple tenants do not duplicate occupancy.
- Portfolio occupancy is appropriately weighted.
- Empty populations produce Not Applicable.
- Historical occupancy uses historical
  eligibility.
- Period occupancy accounts for eligible
  unit exposure where implemented.

### 23.5 Maintenance Reporting Verification

Verification must establish that:

- Maintenance requests are counted distinctly.
- Work orders remain independently aggregated.
- Status summaries use authoritative states.
- Priority summaries use authoritative
  assessments.
- Completion rates use compatible populations.
- Duration metrics use authoritative timestamps.
- Incomplete records do not fabricate
  completion durations.

### 23.6 Dashboard Verification

Verification must establish that:

- Dashboard visibility follows effective
  permissions.
- Agency administrators receive authorised
  agency information.
- Property managers receive authorised
  portfolio information.
- Owners receive authorised property
  information.
- Tenants receive authorised tenancy
  information.
- Contractors receive authorised assignment
  information.
- Dashboard values reconcile with equivalent
  reporting definitions.
- Dashboard retrieval does not modify
  authoritative operational records.

### 23.7 Representative Business Scenarios

| Scenario                                                              | Expected Outcome                                                                      |
|-----------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| Agency requests another agency's financial report                     | Access is denied.                                                                     |
| Owner requests unrelated property metrics                             | Access is denied.                                                                     |
| Report aggregates records outside the authorised portfolio            | Unauthorised records are excluded.                                                    |
| Property has multiple owners                                          | Property is counted once.                                                             |
| Tenancy has multiple tenants                                          | Occupied rental unit is counted once.                                                 |
| Payment has multiple allocations                                      | Payment amount is counted once.                                                       |
| Maintenance request has multiple work orders                          | Request is counted once.                                                              |
| Reporting start boundary equals a record's applicable date            | Record is included.                                                                   |
| Record occurs at the exclusive reporting end boundary                 | Record is excluded.                                                                   |
| Reporting period has reversed boundaries                              | Request is rejected.                                                                  |
| Valid reporting population contains no records                        | Applicable count is zero.                                                             |
| Required financial information is unavailable                         | Result is not represented as zero.                                                    |
| Rental charges total $1,100 and allocations total $700                | Outstanding balance is $400.                                                          |
| Payment of $700 is allocated by $550                                  | Unallocated amount is $150.                                                           |
| Fully allocated payment is reversed                                   | Corresponding effective allocations are reversed and balances are recalculated.       |
| Payment is recorded in a later period than its charge                 | Cross-period allocation remains correctly attributable.                               |
| Income and payment records represent the same recognised receipt      | The economic event is not counted twice.                                              |
| Contractor invoice remains unpaid                                     | It is not represented as a paid expense.                                              |
| Opening balance and period movements are calculated                   | Closing balance reconciles with authoritative information.                            |
| Portfolio contains ten eligible units and six occupied units          | Occupancy rate is 60%.                                                                |
| Portfolio contains no eligible rental units                           | Occupancy rate is Not Applicable.                                                     |
| Property contains occupied and vacant units                           | Property is classified as Partially Occupied.                                         |
| Future tenancy has not commenced                                      | It does not establish current occupancy.                                              |
| Historical tenancy has since terminated                               | Eligible historical occupancy remains represented.                                    |
| Rental unit is archived after the historical evaluation date          | Previous eligible occupancy remains represented.                                      |
| Unit becomes eligible partway through a reporting period              | Period occupancy denominator reflects eligible exposure only.                         |
| Ten requests are submitted and fourteen are completed during a period | Separate activity counts are reported without claiming a 140% cohort completion rate. |
| Outstanding request has no completion timestamp                       | It does not contribute a zero completion duration.                                    |
| Contractor requests unrelated work order metrics                      | Access is denied.                                                                     |
| Tenant shares a tenancy with another tenant                           | Shared balance is not misrepresented as separate individual liability.                |
| Owner jointly owns a property                                         | Property financial totals are not automatically presented as individual entitlement.  |
| User has roles in multiple agencies                                   | Dashboard context preserves organisational isolation.                                 |
| Manager assignment is revoked                                         | Further unauthorised dashboard retrieval is prevented.                                |
| Cached report remains after permission revocation                     | Cached information cannot bypass current access restrictions.                         |
| Reporting calculation fails                                           | Result is represented as unavailable or appropriately partial.                        |
| Dashboard is refreshed                                                | Authoritative operational records remain unchanged.                                   |
| Historical financial information is corrected                         | Recalculated results remain distinguishable from previously issued results.           |
| Post-MVP reporting functionality is unavailable during MVP            | Dashboard does not fabricate unsupported metrics.                                     |

## 24. Specification Maintenance

This document must be reviewed whenever changes
affect:

- Reporting authorisation.
- Organisational reporting scope.
- Reporting periods.
- Business timezone conventions.
- Reporting date attribution.
- Authoritative information sources.
- Metric definitions.
- Aggregation rules.
- Financial recognition policies.
- Financial reconciliation.
- Rental balance calculations.
- Portfolio eligibility.
- Occupancy definitions.
- Maintenance lifecycle definitions.
- Maintenance performance metrics.
- Dashboard information visibility.
- Reporting freshness.
- Historical reporting.
- Reporting retention.
- Reporting accountability.
- Relevant cross-domain business rules.

Business rule identifiers must remain stable
throughout the specification lifecycle.

Changes must be evaluated for their impact on:

- System requirements.
- Epics, features and user stories.
- Related business rules.
- Domain models.
- Database relationships and constraints.
- Reporting query definitions.
- Application interfaces.
- Security permission matrices.
- Reporting caches.
- Historical reporting policies.
- Dashboard interfaces.
- Automated verification scenarios.

Approved changes must remain traceable through
the applicable project change management process.
