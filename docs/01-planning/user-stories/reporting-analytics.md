# EP-RPT - Reporting and Analytics

[User Stories](README.md) | [User Roles and Personas](personas.md) | [Functional Requirements](../requirements/functional/reporting-analytics.md)

## 1. Epic Overview

### 1.1 Description

The Reporting and Analytics epic establishes the
capabilities required to retrieve, aggregate and
present operational information across EstateCore's
functional domains.

This epic encompasses financial reporting, portfolio
performance reporting, occupancy reporting,
maintenance reporting, agency operational reporting
and operational dashboards.

The associated capabilities enable authorised users
to monitor property portfolios, evaluate operational
performance, review financial information and
identify outstanding operational responsibilities.

Reported information shall reflect authoritative
operational records and remain restricted to each
user's authorised organisational and resource scope.

### 1.2 Business Objectives

- Improve visibility into property portfolio performance.
- Provide accurate financial summaries and reports.
- Support financial reconciliation.
- Monitor rental unit occupancy.
- Identify occupied and vacant rental units.
- Monitor outstanding maintenance activities.
- Evaluate maintenance performance.
- Provide agency-level operational insights.
- Support informed property management decisions.
- Present relevant role-specific operational indicators.
- Reduce reliance on manually compiled reports.
- Maintain consistency between reports and operational records.
- Prevent unauthorised disclosure of aggregated information.
- Support efficient operational oversight.

### 1.3 Associated Personas

| Persona Identifier | Persona              | Relationship                                                                               |
|--------------------|----------------------|--------------------------------------------------------------------------------------------|
| PER-AGY            | Agency Administrator | Reviews agency-level financial, portfolio and operational performance.                     |
| PER-MGR            | Property Manager     | Monitors assigned properties, tenancies, rental balances and maintenance activities.       |
| PER-OWN            | Property Owner       | Reviews authorised financial and operational information associated with owned properties. |
| PER-TEN            | Tenant               | Retrieves relevant tenancy, rental obligation and maintenance summaries.                   |
| PER-CON            | Contractor           | Retrieves operational summaries associated with assigned maintenance activities.           |

Platform administrators may access platform-level
operational monitoring functionality established
within EP-ADM.

Platform-level administrative permissions shall not
automatically grant unrestricted access to agency
financial reports or operational dashboards.

### 1.4 Business Value

This epic enables real estate agencies and relevant
stakeholders to retrieve meaningful operational
information without manually aggregating records
across independent property management activities.

Accurate reports and operational dashboards improve
visibility into rental portfolio performance,
financial responsibilities, occupancy conditions
and maintenance workloads.

The associated capabilities support informed
decision-making, operational accountability and
efficient property management.

### 1.5 Scope

The scope of this epic includes:

- Property financial reporting.
- Agency financial reporting.
- Financial reporting period selection.
- Property income reporting.
- Property expense reporting.
- Outstanding rental balance reporting.
- Financial report reconciliation.
- Portfolio performance reporting.
- Property performance indicators.
- Portfolio report filtering.
- Property occupancy reporting.
- Rental unit occupancy reporting.
- Portfolio occupancy rate calculation.
- Maintenance request reporting.
- Work order reporting.
- Maintenance status reporting.
- Maintenance priority reporting.
- Agency operational reporting.
- Operational performance indicators.
- Role-specific operational dashboards.
- Authorised operational summary retrieval.

Advanced predictive analytics, automated investment
recommendations, external business intelligence
integrations and regulated financial reporting
are outside the currently defined scope.

### 1.6 Requirement References

- FR-RPT-001 - Financial Reporting.
- FR-RPT-002 - Portfolio Performance Reporting.
- FR-RPT-003 - Occupancy Reporting.
- FR-RPT-004 - Maintenance Reporting.
- FR-RPT-005 - Agency Operational Reporting.
- FR-RPT-006 - Operational Dashboards.

### 1.7 Dependencies

- EP-AGY - Agency and Organisation Management.
- EP-IAM - User and Access Management.
- EP-PRP - Property and Portfolio Management.
- EP-TEN - Tenancy Management.
- EP-FIN - Financial Management.
- EP-MNT - Maintenance Management.

Post-MVP financial reporting additionally depends
on the applicable property income and expense
management capabilities established within EP-FIN.

Inspection and compliance information may contribute
to future operational reporting capabilities
following implementation of the corresponding
functional domains.

Reporting functionality shall consume authoritative
operational information rather than independently
manage operational records.

### 1.8 Release Coverage

- **Priority:** Must Have
- **Release:** MVP and Post-MVP

The MVP reporting capabilities include:

- Occupancy reporting.
- Maintenance reporting.
- Basic operational dashboards.

These MVP capabilities are classified as Should Have
functionality.

Post-MVP reporting capabilities include:

- Comprehensive financial reporting.
- Portfolio performance reporting.
- Agency operational reporting.

Financial reporting is classified as Must Have
within its intended Post-MVP release.

Portfolio performance reporting and agency
operational reporting are classified as Should Have
Post-MVP functionality.

The epic-level Must Have classification does not
make its individual Should Have MVP capabilities
mandatory for the initial MVP release.

## 2. Feature Catalogue

| Feature Identifier | Feature                               | Priority    | Release          |
|--------------------|---------------------------------------|-------------|------------------|
| FT-RPT-001         | Financial Reporting                   | Must Have   | Post-MVP         |
| FT-RPT-002         | Portfolio and Occupancy Reporting     | Should Have | MVP and Post-MVP |
| FT-RPT-003         | Maintenance and Operational Reporting | Should Have | MVP and Post-MVP |
| FT-RPT-004         | Operational Dashboards                | Should Have | MVP              |

## 3. Features and User Stories

### 3.1 FT-RPT-001 - Financial Reporting

#### Feature Description

Enables authorised users to generate financial
reports associated with managed properties and
agency portfolios.

This feature supports reporting period selection,
income reporting, expense reporting, outstanding
rental balance reporting and reconciliation with
underlying financial records.

#### Feature Attributes

- **Parent Epic:** EP-RPT
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-RPT-001
  - FR-FIN-005
  - FR-FIN-008
  - FR-FIN-009
  - FR-FIN-010
  - FR-IAM-009
  - FR-AGY-009
  - DR-STO-003
  - DR-INT-005
  - DR-AUD-003
  - NFR-PER-005
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP
  - EP-TEN
  - EP-FIN

#### Business Value

Provides agencies and property owners with
structured financial information associated
with managed rental properties.

The associated capabilities support financial
oversight, operational reconciliation and informed
property management decisions.

#### Associated User Stories

| Identifier | User Story                             | Priority  | Release  |
|------------|----------------------------------------|-----------|----------|
| US-RPT-001 | Generate Property Financial Reports    | Must Have | Post-MVP |
| US-RPT-002 | Generate Agency Financial Reports      | Must Have | Post-MVP |
| US-RPT-003 | Review Financial Report Reconciliation | Must Have | Post-MVP |

#### US-RPT-001 - Generate Property Financial Reports

**User Story**

As a property owner,
I want to generate financial reports associated
with my authorised properties,
so that I can review recorded property income,
expenses and outstanding rental balances.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-001
- **Persona:** PER-OWN, PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-RPT-001
  - FR-FIN-005
  - FR-FIN-009
  - FR-FIN-010
  - FR-PRP-006
  - FR-IAM-009
  - DR-STO-003
  - DR-INT-005
- **Dependencies:**
  - EP-PRP
  - EP-TEN
  - EP-FIN

**Acceptance Criteria**

**Scenario 1: Generate a property financial report**

- **Given** an authorised user and a property
  containing applicable financial records.
- **When** the user requests a financial report
  for a valid reporting period.
- **Then** the report is successfully generated.
- **And** the report identifies the relevant
  property and reporting period.

**Scenario 2: Report property income**

- **Given** a property containing recorded
  income transactions.
- **When** a financial report is generated.
- **Then** applicable property income is
  included according to defined reporting rules.

**Scenario 3: Report property expenses**

- **Given** a property containing recorded
  expense transactions.
- **When** a financial report is generated.
- **Then** applicable property expenses are
  included according to defined reporting rules.

**Scenario 4: Report outstanding rental balances**

- **Given** a property containing tenancies
  with outstanding rental balances.
- **When** a financial report is generated.
- **Then** applicable outstanding rental
  balances are included.
- **And** the effective balance evaluation
  date is identifiable.

**Scenario 5: Generate a report for a selected period**

- **Given** financial records associated with
  different transaction dates.
- **When** an authorised user selects a valid
  reporting period.
- **Then** applicable period-based financial
  values reflect the selected date range.
- **And** balance-based values reflect their
  applicable evaluation date.

**Scenario 6: Report multiple rental units**

- **Given** a property containing multiple
  rental units with financial records.
- **When** an authorised property-level report
  is generated.
- **Then** applicable financial information
  from authorised rental units is included.
- **And** financial transactions are not
  unintentionally counted multiple times.

**Scenario 7: Generate an empty financial report**

- **Given** an authorised property without
  applicable financial activity during the
  selected reporting period.
- **When** a financial report is generated.
- **Then** the report identifies the absence
  of applicable period activity.
- **And** valid outstanding balances are
  represented where applicable.
- **And** unavailable information is not
  incorrectly represented as zero.

**Scenario 8: Invalid reporting period**

- **Given** an authorised user requesting
  a property financial report.
- **When** an invalid reporting date range
  is submitted.
- **Then** the request is rejected.
- **And** no misleading report is generated.

**Scenario 9: Unauthorised property financial report**

- **Given** a user without access to a
  property's financial information.
- **When** the user requests its financial report.
- **Then** access is denied.
- **And** protected financial information
  is not disclosed.

**Scenario 10: Restricted property owner reporting**

- **Given** a property owner associated with
  a subset of an agency's properties.
- **When** the owner requests financial reports.
- **Then** only authorised property financial
  information is accessible.
- **And** unrelated agency financial information
  is not disclosed.

#### US-RPT-002 - Generate Agency Financial Reports

**User Story**

As an agency administrator,
I want to generate consolidated financial reports
for my agency's authorised property portfolio,
so that I can review financial activity across
managed properties.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-001
- **Persona:** PER-AGY
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-RPT-001
  - FR-FIN-009
  - FR-FIN-010
  - FR-AGY-009
  - FR-IAM-009
  - DR-STO-003
  - DR-INT-005
  - NFR-PER-005
- **Dependencies:**
  - US-RPT-001
  - EP-AGY
  - EP-FIN

**Acceptance Criteria**

**Scenario 1: Generate an agency financial report**

- **Given** an authorised agency administrator
  and an agency containing financial records.
- **When** a valid agency financial report
  is requested.
- **Then** the report is successfully generated.
- **And** the applicable agency and reporting
  period are identifiable.

**Scenario 2: Aggregate property income**

- **Given** an agency containing multiple
  properties with recorded income.
- **When** an agency financial report is generated.
- **Then** applicable authorised property
  income is aggregated accurately.

**Scenario 3: Aggregate property expenses**

- **Given** an agency containing multiple
  properties with recorded expenses.
- **When** an agency financial report is generated.
- **Then** applicable authorised property
  expenses are aggregated accurately.

**Scenario 4: Aggregate outstanding rental balances**

- **Given** an agency containing multiple
  tenancies with outstanding rental balances.
- **When** an agency financial report is generated.
- **Then** applicable outstanding balances
  are aggregated according to defined
  financial reporting rules.

**Scenario 5: Generate a period-specific agency report**

- **Given** agency financial records spanning
  multiple reporting periods.
- **When** an authorised administrator selects
  a valid reporting period.
- **Then** applicable financial activity
  reflects the selected period.

**Scenario 6: Filter an agency financial report**

- **Given** an agency containing multiple
  managed properties.
- **When** an authorised administrator applies
  supported property filters.
- **Then** the report reflects only authorised
  financial records matching the selected filters.

**Scenario 7: Prevent duplicate financial aggregation**

- **Given** financial records associated with
  multiple related operational records.
- **When** agency-level financial totals
  are calculated.
- **Then** each applicable financial amount
  contributes according to its defined
  reporting treatment.
- **And** relationship multiplicity does not
  inflate financial totals.

**Scenario 8: Generate a report for an empty portfolio**

- **Given** an agency without applicable
  financial records.
- **When** an authorised administrator generates
  a financial report.
- **Then** a valid empty report is returned.
- **And** no unsupported financial values
  are fabricated.

**Scenario 9: Prevent cross-agency financial aggregation**

- **Given** multiple independent agencies
  containing financial records.
- **When** an administrator generates a report
  for their authorised agency.
- **Then** financial records belonging to
  unauthorised agencies are excluded.

**Scenario 10: Unauthorised agency financial reporting**

- **Given** a user without agency-level
  financial reporting permissions.
- **When** the user attempts to generate
  an agency financial report.
- **Then** access is denied.
- **And** protected financial information
  is not disclosed.

#### US-RPT-003 - Review Financial Report Reconciliation

**User Story**

As an agency administrator,
I want reported financial values to reconcile
with their underlying financial records,
so that financial reports can be reviewed
and relied upon for operational oversight.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-001
- **Persona:** PER-AGY, PER-MGR
- **Priority:** Must Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-RPT-001
  - FR-FIN-004
  - FR-FIN-005
  - FR-FIN-007
  - FR-FIN-008
  - DR-STO-003
  - DR-INT-005
  - DR-AUD-003
  - NFR-REL-002
- **Dependencies:**
  - US-RPT-001
  - US-RPT-002
  - EP-FIN

**Acceptance Criteria**

**Scenario 1: Reconcile reported income**

- **Given** a financial report containing
  aggregated income values.
- **When** the reported income is compared
  with applicable underlying income records.
- **Then** the reported income reconciles
  according to defined reporting rules.

**Scenario 2: Reconcile reported expenses**

- **Given** a financial report containing
  aggregated expense values.
- **When** the reported expenses are compared
  with applicable underlying expense records.
- **Then** the reported expenses reconcile
  according to defined reporting rules.

**Scenario 3: Reconcile outstanding rental balances**

- **Given** a financial report containing
  outstanding rental balances.
- **When** the balances are compared with
  applicable rental charges, payment
  allocations and financial adjustments.
- **Then** the reported balances reconcile
  with authoritative financial records.

**Scenario 4: Reflect financial adjustments**

- **Given** financial records containing
  valid reversals or adjustments.
- **When** a financial report is generated.
- **Then** the applicable adjustments are
  reflected according to financial reporting rules.
- **And** original financial records are not
  incorrectly counted as unaffected transactions.

**Scenario 5: Distinguish allocated and unallocated payments**

- **Given** financial records containing
  allocated and unallocated rental payments.
- **When** applicable financial totals are calculated.
- **Then** allocated and unallocated amounts
  receive their defined reporting treatment.
- **And** unallocated payments do not incorrectly
  reduce unrelated outstanding rental charges.

**Scenario 6: Maintain monetary calculation precision**

- **Given** applicable financial records
  containing fractional monetary amounts.
- **When** financial totals are calculated.
- **Then** the reported values satisfy
  defined monetary precision requirements.
- **And** unintended floating-point rounding
  errors are prevented.

**Scenario 7: Identify report calculation context**

- **Given** a successfully generated financial report.
- **When** an authorised user reviews the report.
- **Then** its reporting period, applicable
  filters and balance evaluation date are identifiable.

**Scenario 8: Retrieve supporting financial information**

- **Given** a reported financial value
  associated with underlying financial records.
- **When** an appropriately authorised user
  reviews its supporting information.
- **Then** applicable contributing financial
  records can be identified through supported
  financial retrieval functionality.

**Scenario 9: Maintain consistency during concurrent updates**

- **Given** financial records undergoing
  concurrent valid modifications.
- **When** a financial report is generated.
- **Then** the report represents a consistent
  committed financial state.
- **And** partially committed financial
  operations are not included.

**Scenario 10: Prevent unauthorised supporting record access**

- **Given** a user permitted to retrieve
  a limited financial summary.
- **When** the user attempts to retrieve
  restricted supporting financial records.
- **Then** applicable resource-level permissions
  remain enforced.

**Scenario 11: Financial report generation failure**

- **Given** an attempted financial report
  generation operation.
- **When** a failure prevents accurate
  report calculation.
- **Then** the operation is not incorrectly
  represented as successful.
- **And** incomplete totals are not presented
  as verified financial results.

### 3.2 FT-RPT-002 - Portfolio and Occupancy Reporting

#### Feature Description

Enables authorised users to retrieve occupancy
reports and generate performance reports
associated with managed property portfolios.

This feature supports rental unit occupancy
classification, portfolio occupancy rate
calculation and supported property performance
indicators.

#### Feature Attributes

- **Parent Epic:** EP-RPT
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
- **Priority:** Should Have
- **Release:** MVP and Post-MVP
- **Requirement References:**
  - FR-RPT-002
  - FR-RPT-003
  - FR-PRP-005
  - FR-PRP-010
  - FR-TEN-008
  - FR-IAM-009
  - FR-AGY-009
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP
  - EP-TEN

#### Business Value

Provides agencies and property owners with
visibility into rental unit occupancy and
supported property performance indicators.

The associated capabilities support portfolio
oversight, vacancy identification and informed
property management decisions.

#### Associated User Stories

| Identifier | User Story                                          | Priority    | Release  |
|------------|-----------------------------------------------------|-------------|----------|
| US-RPT-004 | Retrieve Property and Rental Unit Occupancy Reports | Should Have | MVP      |
| US-RPT-005 | Calculate Portfolio Occupancy Rates                 | Should Have | MVP      |
| US-RPT-006 | Generate Portfolio Performance Reports              | Should Have | Post-MVP |

#### US-RPT-004 - Retrieve Property and Rental Unit Occupancy Reports

**User Story**

As a property manager,
I want to retrieve occupancy reports associated
with managed properties and rental units,
so that occupied and vacant rental units
can be identified.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-002
- **Persona:** PER-MGR, PER-AGY, PER-OWN
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-RPT-003
  - FR-PRP-004
  - FR-PRP-005
  - FR-PRP-010
  - FR-TEN-008
  - FR-IAM-009
  - FR-AGY-009
- **Dependencies:**
  - EP-PRP
  - EP-TEN

**Acceptance Criteria**

**Scenario 1: Retrieve property occupancy information**

- **Given** an authorised property containing
  managed rental units.
- **When** an occupancy report is requested.
- **Then** applicable rental unit occupancy
  information is returned.

**Scenario 2: Identify occupied rental units**

- **Given** a rental unit satisfying defined
  occupancy conditions.
- **When** an occupancy report is generated.
- **Then** the rental unit is identifiable
  as occupied.

**Scenario 3: Identify vacant rental units**

- **Given** an eligible rental unit without
  a tenancy satisfying occupancy conditions.
- **When** an occupancy report is generated.
- **Then** the rental unit is identifiable
  as vacant.

**Scenario 4: Report mixed property occupancy**

- **Given** a property containing both occupied
  and vacant rental units.
- **When** an occupancy report is generated.
- **Then** occupied and vacant rental units
  can be distinguished.

**Scenario 5: Reflect tenancy commencement**

- **Given** a rental unit whose tenancy
  has validly commenced.
- **When** occupancy information is subsequently
  retrieved.
- **Then** the reported occupancy reflects
  the effective tenancy state.

**Scenario 6: Reflect tenancy termination**

- **Given** a rental unit whose occupying
  tenancy has effectively terminated.
- **When** occupancy information is subsequently
  retrieved.
- **Then** the reported occupancy reflects
  applicable remaining tenancy records.

**Scenario 7: Handle future tenancies**

- **Given** a rental unit containing a
  future tenancy that has not yet satisfied
  occupancy conditions.
- **When** current occupancy is evaluated.
- **Then** the future tenancy does not
  incorrectly classify the rental unit
  as currently occupied.

**Scenario 8: Exclude ineligible rental units**

- **Given** rental units excluded from active
  occupancy reporting under applicable
  business rules.
- **When** a current occupancy report is generated.
- **Then** the excluded units do not incorrectly
  contribute to occupied or vacant unit totals.

**Scenario 9: Retrieve an empty occupancy report**

- **Given** an authorised property without
  eligible rental units.
- **When** an occupancy report is requested.
- **Then** a valid empty result is returned.

**Scenario 10: Unauthorised occupancy reporting**

- **Given** a user without access to a
  particular property or rental unit.
- **When** the user requests occupancy information.
- **Then** protected occupancy information
  is not disclosed.

#### US-RPT-005 - Calculate Portfolio Occupancy Rates

**User Story**

As an agency administrator,
I want to retrieve occupancy rates across
my authorised property portfolio,
so that overall rental unit occupancy
can be monitored.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-002
- **Persona:** PER-AGY, PER-MGR, PER-OWN
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-RPT-003
  - FR-PRP-010
  - FR-TEN-008
  - FR-IAM-009
  - FR-AGY-009
- **Dependencies:**
  - US-RPT-004

**Acceptance Criteria**

**Scenario 1: Calculate portfolio occupancy**

- **Given** an authorised portfolio containing
  ten eligible rental units, of which eight
  are occupied.
- **When** the portfolio occupancy rate
  is calculated.
- **Then** the reported occupancy rate is 80%.

**Scenario 2: Calculate full portfolio occupancy**

- **Given** an authorised portfolio in which
  all eligible rental units are occupied.
- **When** the occupancy rate is calculated.
- **Then** the reported occupancy rate is 100%.

**Scenario 3: Calculate zero portfolio occupancy**

- **Given** an authorised portfolio containing
  eligible rental units that are all vacant.
- **When** the occupancy rate is calculated.
- **Then** the reported occupancy rate is 0%.

**Scenario 4: Handle an empty eligible portfolio**

- **Given** an authorised portfolio containing
  no eligible rental units.
- **When** the occupancy rate is requested.
- **Then** the occupancy rate is represented
  as unavailable or not applicable.
- **And** no division-by-zero error occurs.

**Scenario 5: Aggregate occupancy across properties**

- **Given** multiple authorised properties
  containing different numbers of rental units.
- **When** portfolio occupancy is calculated.
- **Then** the calculation uses the applicable
  occupied and eligible rental unit totals.
- **And** individual property percentages
  are not incorrectly averaged without weighting.

**Scenario 6: Prevent duplicate rental unit counting**

- **Given** rental units associated with
  multiple related ownership, tenancy or
  management records.
- **When** portfolio occupancy is calculated.
- **Then** each eligible rental unit contributes
  only once to the applicable unit totals.

**Scenario 7: Reflect portfolio filters**

- **Given** an authorised portfolio containing
  multiple properties.
- **When** supported portfolio filters are applied.
- **Then** the occupancy calculation reflects
  only eligible authorised rental units
  matching the selected criteria.

**Scenario 8: Reflect effective occupancy changes**

- **Given** an authorised portfolio whose
  rental unit occupancy has changed.
- **When** occupancy information is recalculated.
- **Then** the reported occupancy rate reflects
  the applicable committed operational records.

**Scenario 9: Prevent unauthorised occupancy aggregation**

- **Given** a user with access to only
  part of an agency's portfolio.
- **When** the user retrieves a portfolio
  occupancy rate.
- **Then** unauthorised rental units are excluded
  from both the numerator and denominator.

#### US-RPT-006 - Generate Portfolio Performance Reports

**User Story**

As an agency administrator,
I want to generate performance reports
associated with managed property portfolios,
so that supported property performance
indicators can be evaluated.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-002
- **Persona:** PER-AGY, PER-MGR, PER-OWN
- **Priority:** Should Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-RPT-002
  - FR-RPT-003
  - FR-PRP-005
  - FR-IAM-009
  - FR-AGY-009
  - NFR-PER-005
- **Dependencies:**
  - EP-PRP
  - EP-TEN
  - Applicable occupancy calculation capabilities
  - Applicable financial reporting capabilities
    where financial indicators are included

**Acceptance Criteria**

**Scenario 1: Generate a portfolio performance report**

- **Given** an authorised portfolio containing
  applicable property records.
- **When** a portfolio performance report
  is requested.
- **Then** the report is successfully generated.

**Scenario 2: Include supported property indicators**

- **Given** an authorised portfolio containing
  applicable operational information.
- **When** a performance report is generated.
- **Then** supported property performance
  indicators are included.

**Scenario 3: Include occupancy indicators**

- **Given** an authorised portfolio containing
  eligible rental units.
- **When** a performance report includes
  occupancy indicators.
- **Then** the reported occupancy information
  reflects authoritative occupancy calculations.

**Scenario 4: Include applicable financial indicators**

- **Given** an authorised portfolio containing
  supported financial information.
- **When** a performance report includes
  financial indicators.
- **Then** the reported financial values
  reconcile with applicable financial records.

**Scenario 5: Filter portfolio performance reports**

- **Given** a portfolio containing properties
  with different supported classifications.
- **When** an authorised user applies valid filters.
- **Then** the report reflects authorised
  properties matching the selected criteria.

**Scenario 6: Handle unavailable performance indicators**

- **Given** a portfolio without sufficient
  information to calculate a supported indicator.
- **When** a performance report is generated.
- **Then** the unavailable indicator is
  appropriately identified.
- **And** unavailable information is not
  incorrectly represented as zero.

**Scenario 7: Maintain performance indicator consistency**

- **Given** a portfolio containing authoritative
  operational records.
- **When** supported performance indicators
  are calculated.
- **Then** the resulting values reflect
  applicable underlying property records.

**Scenario 8: Identify report evaluation context**

- **Given** a generated portfolio performance report.
- **When** an authorised user reviews the report.
- **Then** applicable filters, reporting periods
  and evaluation dates are identifiable.

**Scenario 9: Unauthorised portfolio performance reporting**

- **Given** a user without access to particular
  property performance information.
- **When** the user requests a performance report.
- **Then** unauthorised property information
  is excluded or access is denied.

### 3.3 FT-RPT-003 - Maintenance and Operational Reporting

#### Feature Description

Enables authorised users to retrieve reports
summarising maintenance activities and
agency-level operational performance.

This feature supports maintenance request
and work order summaries, status and priority
grouping, operational performance indicators
and reporting period selection.

#### Feature Attributes

- **Parent Epic:** EP-RPT
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
- **Priority:** Should Have
- **Release:** MVP and Post-MVP
- **Requirement References:**
  - FR-RPT-004
  - FR-RPT-005
  - FR-MNT-003
  - FR-MNT-005
  - FR-MNT-008
  - FR-MNT-009
  - FR-IAM-009
  - FR-AGY-009
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP
  - EP-MNT
  - Applicable operational domains

#### Business Value

Provides agencies with structured visibility
into maintenance workloads, outstanding
responsibilities and supported operational
performance indicators.

The associated capabilities support resource
allocation, operational oversight and
identification of outstanding activities.

#### Associated User Stories

| Identifier | User Story                                       | Priority    | Release  |
|------------|--------------------------------------------------|-------------|----------|
| US-RPT-007 | Retrieve Maintenance Activity Reports            | Should Have | MVP      |
| US-RPT-008 | Review Maintenance Status and Priority Summaries | Should Have | MVP      |
| US-RPT-009 | Generate Agency Operational Reports              | Should Have | Post-MVP |

#### US-RPT-007 - Retrieve Maintenance Activity Reports

**User Story**

As a property manager,
I want to retrieve reports summarising
maintenance requests and work orders,
so that maintenance activities across
my authorised properties can be monitored.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-003
- **Persona:** PER-MGR, PER-AGY, PER-OWN
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-RPT-004
  - FR-MNT-005
  - FR-MNT-008
  - FR-MNT-009
  - FR-IAM-009
  - FR-AGY-009
- **Dependencies:**
  - EP-PRP
  - EP-MNT

**Acceptance Criteria**

**Scenario 1: Retrieve a maintenance activity report**

- **Given** an authorised property portfolio
  containing maintenance records.
- **When** a maintenance activity report
  is requested.
- **Then** applicable authorised maintenance
  information is returned.

**Scenario 2: Summarise maintenance requests**

- **Given** an authorised portfolio containing
  maintenance requests.
- **When** a maintenance report is generated.
- **Then** applicable maintenance request
  totals are included.

**Scenario 3: Summarise work orders**

- **Given** an authorised portfolio containing
  maintenance work orders.
- **When** a maintenance report is generated.
- **Then** applicable work order totals
  are included.

**Scenario 4: Distinguish maintenance requests and work orders**

- **Given** maintenance requests associated
  with multiple work orders.
- **When** maintenance activity totals
  are calculated.
- **Then** maintenance requests and work orders
  are counted according to their respective
  record types.
- **And** multiple work orders do not incorrectly
  inflate maintenance request totals.

**Scenario 5: Distinguish outstanding and completed activities**

- **Given** maintenance records containing
  outstanding and completed activities.
- **When** a maintenance report is generated.
- **Then** outstanding and completed
  activities can be distinguished.

**Scenario 6: Handle cancelled maintenance activities**

- **Given** maintenance records containing
  cancelled activities.
- **When** maintenance totals are calculated.
- **Then** cancelled activities receive
  their defined reporting treatment.
- **And** they are not incorrectly classified
  as outstanding or successfully completed.

**Scenario 7: Filter maintenance activity reports**

- **Given** maintenance activities associated
  with multiple managed properties.
- **When** an authorised user applies supported
  property filters.
- **Then** only applicable authorised maintenance
  records contribute to the report.

**Scenario 8: Reflect maintenance record changes**

- **Given** maintenance records whose
  operational states have validly changed.
- **When** a maintenance report is subsequently
  generated.
- **Then** reported values reflect the
  applicable committed maintenance records.

**Scenario 9: Retrieve an empty maintenance report**

- **Given** an authorised portfolio without
  applicable maintenance activities.
- **When** a maintenance report is requested.
- **Then** a valid empty report is returned.

**Scenario 10: Unauthorised maintenance reporting**

- **Given** a user without access to particular
  maintenance records.
- **When** the user retrieves a maintenance report.
- **Then** unauthorised maintenance information
  is excluded from report results and totals.

#### US-RPT-008 - Review Maintenance Status and Priority Summaries

**User Story**

As a property manager,
I want to review maintenance activities
grouped by status and priority,
so that outstanding maintenance responsibilities
and urgent operational activities can be identified.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-003
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-RPT-004
  - FR-MNT-003
  - FR-MNT-008
  - FR-IAM-009
  - FR-AGY-009
- **Dependencies:**
  - US-RPT-007

**Acceptance Criteria**

**Scenario 1: Group maintenance requests by status**

- **Given** authorised maintenance requests
  containing different lifecycle statuses.
- **When** a status summary is requested.
- **Then** maintenance requests are grouped
  according to their applicable statuses.

**Scenario 2: Group work orders by status**

- **Given** authorised work orders containing
  different lifecycle statuses.
- **When** a work order status summary
  is requested.
- **Then** work orders are grouped according
  to their applicable statuses.

**Scenario 3: Group maintenance activities by priority**

- **Given** authorised maintenance records
  containing different priority classifications.
- **When** a maintenance priority summary
  is requested.
- **Then** applicable maintenance activities
  are grouped by their recorded priorities.

**Scenario 4: Identify outstanding high-priority activities**

- **Given** outstanding maintenance activities
  containing supported high-priority classifications.
- **When** the applicable summary is retrieved.
- **Then** outstanding high-priority activities
  can be identified.

**Scenario 5: Handle unclassified maintenance activities**

- **Given** maintenance records without an
  applicable priority classification.
- **When** priority summaries are generated.
- **Then** unclassified records receive their
  defined reporting treatment.
- **And** they are not incorrectly assigned
  an unsupported priority.

**Scenario 6: Reconcile grouped maintenance totals**

- **Given** a maintenance report containing
  mutually exclusive status groups.
- **When** grouped record counts are aggregated.
- **Then** the resulting total reconciles
  with the applicable maintenance record total.

**Scenario 7: Reflect maintenance priority changes**

- **Given** a maintenance activity whose
  priority has been validly modified.
- **When** a priority summary is subsequently
  generated.
- **Then** the activity contributes to its
  applicable effective priority classification.

**Scenario 8: Reflect maintenance lifecycle changes**

- **Given** a maintenance activity whose
  lifecycle status has validly changed.
- **When** a status summary is subsequently
  generated.
- **Then** the activity contributes to its
  applicable effective status classification.

**Scenario 9: Prevent unauthorised maintenance aggregation**

- **Given** maintenance records belonging
  to unauthorised properties or agencies.
- **When** an authorised user retrieves
  maintenance status or priority summaries.
- **Then** unauthorised records are excluded
  from the applicable grouped totals.

#### US-RPT-009 - Generate Agency Operational Reports

**User Story**

As an agency administrator,
I want to generate reports summarising
operational activities across my agency,
so that agency performance and outstanding
operational responsibilities can be evaluated.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-003
- **Persona:** PER-AGY
- **Priority:** Should Have
- **Release:** Post-MVP
- **Requirement References:**
  - FR-RPT-005
  - FR-RPT-003
  - FR-RPT-004
  - FR-AGY-009
  - FR-IAM-009
  - NFR-PER-005
- **Dependencies:**
  - EP-AGY
  - EP-PRP
  - EP-TEN
  - EP-MNT
  - Applicable reporting calculation capabilities
  - Additional operational domains where supported

**Acceptance Criteria**

**Scenario 1: Generate an agency operational report**

- **Given** an authorised agency administrator
  and an agency containing operational records.
- **When** a valid operational report is requested.
- **Then** the report is successfully generated.
- **And** the associated agency is identifiable.

**Scenario 2: Include property management indicators**

- **Given** an agency containing managed properties
  and rental units.
- **When** an operational report includes
  property management indicators.
- **Then** applicable property information
  is summarised accurately.

**Scenario 3: Include tenancy indicators**

- **Given** an agency containing applicable
  tenancy records.
- **When** an operational report includes
  tenancy indicators.
- **Then** the reported information reflects
  applicable tenancy records.

**Scenario 4: Include maintenance indicators**

- **Given** an agency containing maintenance
  requests and work orders.
- **When** an operational report includes
  maintenance indicators.
- **Then** applicable maintenance activities
  are summarised accurately.

**Scenario 5: Include supported additional indicators**

- **Given** an agency containing records
  from supported additional operational domains.
- **When** an operational report includes
  indicators from those domains.
- **Then** the indicators reflect applicable
  authoritative operational records.

**Scenario 6: Generate a period-specific operational report**

- **Given** operational records associated
  with different reporting periods.
- **When** an authorised administrator selects
  a valid reporting period.
- **Then** period-based indicators reflect
  the selected reporting period.
- **And** point-in-time indicators identify
  their applicable evaluation date.

**Scenario 7: Distinguish unavailable operational indicators**

- **Given** an agency for which a supported
  operational indicator cannot be calculated.
- **When** an operational report is generated.
- **Then** the unavailable indicator is
  appropriately identified.

**Scenario 8: Maintain operational report consistency**

- **Given** an agency containing authoritative
  operational records.
- **When** operational performance indicators
  are calculated.
- **Then** reported values reflect applicable
  underlying operational records.

**Scenario 9: Invalid operational reporting period**

- **Given** an authorised agency administrator.
- **When** an invalid reporting date range
  is submitted.
- **Then** the report request is rejected.

**Scenario 10: Prevent cross-agency operational reporting**

- **Given** multiple independent agencies
  containing operational records.
- **When** an administrator generates an
  operational report for their agency.
- **Then** unauthorised organisational information
  is excluded from the report.

**Scenario 11: Unauthorised operational reporting**

- **Given** a user without agency-level
  operational reporting permissions.
- **When** the user attempts to generate
  an agency operational report.
- **Then** access is denied.

### 3.4 FT-RPT-004 - Operational Dashboards

#### Feature Description

Enables authorised users to retrieve operational
dashboards presenting relevant property, tenancy,
financial and maintenance information.

Dashboard content shall reflect the user's
applicable roles, organisational memberships,
stakeholder associations and resource-level
permissions.

#### Feature Attributes

- **Parent Epic:** EP-RPT
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
  - PER-TEN
  - PER-CON
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-RPT-006
  - FR-IAM-007
  - FR-IAM-009
  - FR-AGY-009
  - NFR-PER-001
  - NFR-ACC-001
  - NFR-USA-003
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP
  - EP-TEN
  - EP-FIN
  - EP-MNT

#### Business Value

Provides users with a centralised overview
of relevant operational information without
requiring navigation through multiple
independent functional domains.

Role-specific dashboards support efficient
operational oversight and improve access
to relevant outstanding responsibilities.

#### Associated User Stories

| Identifier | User Story                          | Priority    | Release |
|------------|-------------------------------------|-------------|---------|
| US-RPT-010 | View Agency Administrator Dashboard | Should Have | MVP     |
| US-RPT-011 | View Property Manager Dashboard     | Should Have | MVP     |
| US-RPT-012 | View Property Owner Dashboard       | Should Have | MVP     |
| US-RPT-013 | View Tenant Dashboard               | Should Have | MVP     |
| US-RPT-014 | View Contractor Dashboard           | Should Have | MVP     |

#### US-RPT-010 - View Agency Administrator Dashboard

**User Story**

As an agency administrator,
I want to view an operational dashboard
summarising activities within my agency,
so that I can efficiently monitor agency
operations and outstanding responsibilities.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-004
- **Persona:** PER-AGY
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-RPT-006
  - FR-AGY-009
  - FR-IAM-009
  - FR-PRP-005
  - FR-FIN-005
  - NFR-PER-001
  - NFR-ACC-001
- **Dependencies:**
  - EP-AGY
  - EP-IAM
  - EP-PRP
  - EP-TEN
  - EP-FIN
  - EP-MNT

**Acceptance Criteria**

**Scenario 1: Retrieve the agency administrator dashboard**

- **Given** an authenticated agency administrator.
- **When** the administrator accesses their
  operational dashboard.
- **Then** relevant authorised agency
  operational summaries are available.

**Scenario 2: Display property portfolio indicators**

- **Given** an agency containing managed
  properties and rental units.
- **When** the dashboard is retrieved.
- **Then** applicable property portfolio
  indicators are displayed.

**Scenario 3: Display tenancy indicators**

- **Given** an agency containing applicable
  tenancy records.
- **When** the dashboard is retrieved.
- **Then** supported tenancy indicators
  are displayed.

**Scenario 4: Display financial indicators**

- **Given** an agency containing authorised
  rental financial records.
- **When** the dashboard is retrieved.
- **Then** applicable MVP financial indicators
  are displayed.
- **And** unavailable Post-MVP financial
  indicators are not incorrectly represented
  as available.

**Scenario 5: Display maintenance indicators**

- **Given** an agency containing maintenance
  requests and work orders.
- **When** the dashboard is retrieved.
- **Then** applicable maintenance indicators
  are displayed.

**Scenario 6: Maintain dashboard value consistency**

- **Given** an agency containing authoritative
  operational records.
- **When** dashboard indicators are calculated.
- **Then** the reported values reflect
  applicable underlying records.

**Scenario 7: Handle an empty agency environment**

- **Given** an agency without applicable
  operational records.
- **When** its dashboard is retrieved.
- **Then** appropriate empty states are displayed.
- **And** no unsupported operational information
  is fabricated.

**Scenario 8: Maintain agency context**

- **Given** an administrator with authorised
  memberships in multiple agencies.
- **When** the administrator accesses a dashboard
  within a selected agency context.
- **Then** the dashboard reflects the selected
  authorised agency environment.

**Scenario 9: Prevent unauthorised dashboard access**

- **Given** a user without the required
  agency administrator permissions.
- **When** the user attempts to retrieve
  an agency administrator dashboard.
- **Then** access is denied.

#### US-RPT-011 - View Property Manager Dashboard

**User Story**

As a property manager,
I want to view a dashboard summarising
my authorised property management activities,
so that outstanding tenancy, financial
and maintenance responsibilities can
be identified efficiently.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-004
- **Persona:** PER-MGR
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-RPT-006
  - FR-PRP-007
  - FR-IAM-009
  - FR-FIN-005
  - FR-MNT-008
  - NFR-PER-001
- **Dependencies:**
  - EP-IAM
  - EP-PRP
  - EP-TEN
  - EP-FIN
  - EP-MNT

**Acceptance Criteria**

**Scenario 1: Retrieve the property manager dashboard**

- **Given** an authenticated property manager.
- **When** the manager accesses their
  operational dashboard.
- **Then** relevant authorised property
  management summaries are available.

**Scenario 2: Display authorised property indicators**

- **Given** a property manager with authorised
  property management responsibilities.
- **When** the dashboard is retrieved.
- **Then** applicable authorised property
  indicators are displayed.

**Scenario 3: Display tenancy responsibilities**

- **Given** a property manager with authorised
  tenancy management responsibilities.
- **When** the dashboard is retrieved.
- **Then** supported tenancy indicators
  are displayed.

**Scenario 4: Display outstanding rental balances**

- **Given** authorised tenancies containing
  outstanding rental balances.
- **When** the dashboard is retrieved.
- **Then** applicable outstanding rental
  balance information is displayed.

**Scenario 5: Display outstanding maintenance activities**

- **Given** authorised properties containing
  outstanding maintenance activities.
- **When** the dashboard is retrieved.
- **Then** applicable outstanding maintenance
  information is displayed.

**Scenario 6: Reflect property assignment changes**

- **Given** a property manager whose property
  management associations have changed.
- **When** the dashboard is subsequently retrieved.
- **Then** its information reflects the
  manager's effective access permissions.

**Scenario 7: Handle a manager without authorised properties**

- **Given** a property manager without
  applicable authorised properties.
- **When** the dashboard is retrieved.
- **Then** appropriate empty states are displayed.

**Scenario 8: Prevent unauthorised property aggregation**

- **Given** properties outside a manager's
  authorised resource scope.
- **When** the manager retrieves their dashboard.
- **Then** unauthorised property information
  is excluded from dashboard values.

#### US-RPT-012 - View Property Owner Dashboard

**User Story**

As a property owner,
I want to view a dashboard summarising
relevant information about my owned properties,
so that I can monitor property occupancy,
financial activity and maintenance progress.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-004
- **Persona:** PER-OWN
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-RPT-006
  - FR-PRP-006
  - FR-PRP-010
  - FR-IAM-009
  - FR-FIN-005
  - FR-MNT-008
  - NFR-PRV-002
- **Dependencies:**
  - EP-IAM
  - EP-PRP
  - EP-TEN
  - EP-FIN
  - EP-MNT

**Acceptance Criteria**

**Scenario 1: Retrieve the property owner dashboard**

- **Given** an authenticated property owner.
- **When** the owner accesses their dashboard.
- **Then** relevant authorised property
  information is available.

**Scenario 2: Display owned property information**

- **Given** a property owner with applicable
  property ownership associations.
- **When** the dashboard is retrieved.
- **Then** authorised owned property
  information is displayed.

**Scenario 3: Display property occupancy indicators**

- **Given** authorised owned properties
  containing rental units.
- **When** the dashboard is retrieved.
- **Then** applicable occupancy information
  is displayed.

**Scenario 4: Display authorised financial indicators**

- **Given** owned properties containing
  authorised financial information.
- **When** the dashboard is retrieved.
- **Then** applicable permitted financial
  indicators are displayed.

**Scenario 5: Display maintenance information**

- **Given** owned properties containing
  authorised maintenance activities.
- **When** the dashboard is retrieved.
- **Then** applicable permitted maintenance
  information is displayed.

**Scenario 6: Handle multiple ownership associations**

- **Given** a property owner associated
  with multiple authorised properties.
- **When** the dashboard is retrieved.
- **Then** applicable information from the
  authorised property scope is available.
- **And** duplicate property associations
  do not incorrectly inflate summary totals.

**Scenario 7: Reflect ownership association changes**

- **Given** a property owner whose ownership
  associations have validly changed.
- **When** the dashboard is subsequently retrieved.
- **Then** its information reflects the
  owner's effective access permissions.

**Scenario 8: Protect confidential tenant information**

- **Given** owned properties containing
  confidential tenant information.
- **When** the owner retrieves their dashboard.
- **Then** only permitted tenant-related
  operational information is disclosed.

**Scenario 9: Prevent unrelated property access**

- **Given** properties outside the owner's
  authorised resource scope.
- **When** the owner retrieves their dashboard.
- **Then** unrelated property information
  is excluded.

#### US-RPT-013 - View Tenant Dashboard

**User Story**

As a tenant,
I want to view a dashboard summarising
my authorised tenancy information,
so that rental obligations, outstanding
balances and maintenance activities
can be reviewed efficiently.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-004
- **Persona:** PER-TEN
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-RPT-006
  - FR-TEN-008
  - FR-TEN-009
  - FR-FIN-005
  - FR-MNT-008
  - FR-IAM-009
  - NFR-PRV-002
- **Dependencies:**
  - EP-IAM
  - EP-TEN
  - EP-FIN
  - EP-MNT

**Acceptance Criteria**

**Scenario 1: Retrieve the tenant dashboard**

- **Given** an authenticated tenant.
- **When** the tenant accesses their dashboard.
- **Then** relevant authorised tenancy
  information is available.

**Scenario 2: Display tenancy information**

- **Given** a tenant associated with an
  authorised tenancy.
- **When** the dashboard is retrieved.
- **Then** applicable tenancy information
  and status are displayed.

**Scenario 3: Display rental obligation information**

- **Given** a tenant associated with a
  tenancy containing rental obligations.
- **When** the dashboard is retrieved.
- **Then** applicable rental obligation
  information is displayed.

**Scenario 4: Display outstanding rental balances**

- **Given** an authorised tenancy containing
  outstanding rental charges.
- **When** the dashboard is retrieved.
- **Then** applicable outstanding balance
  information is displayed.
- **And** tenancy-level balances are not
  incorrectly represented as individual
  tenant liabilities without supporting rules.

**Scenario 5: Display maintenance information**

- **Given** a tenant associated with authorised
  maintenance requests.
- **When** the dashboard is retrieved.
- **Then** applicable maintenance progress
  information is displayed.

**Scenario 6: Reflect rental payment allocation**

- **Given** an authorised tenancy whose
  rental payment allocations have changed.
- **When** the dashboard is subsequently retrieved.
- **Then** applicable outstanding balances
  reflect authoritative financial records.

**Scenario 7: Handle multiple authorised tenancies**

- **Given** a tenant associated with multiple
  authorised tenancy records.
- **When** the tenant retrieves their dashboard.
- **Then** applicable tenancy information
  remains distinguishable by tenancy context.

**Scenario 8: Handle a tenant without an active tenancy**

- **Given** a tenant without an active
  authorised tenancy.
- **When** the dashboard is retrieved.
- **Then** an appropriate operational state
  is displayed.
- **And** permitted historical information
  remains accessible where applicable.

**Scenario 9: Prevent unrelated tenancy information access**

- **Given** tenancy records outside the
  tenant's authorised resource scope.
- **When** the tenant retrieves their dashboard.
- **Then** unrelated tenancy information
  is excluded.

**Scenario 10: Protect confidential stakeholder information**

- **Given** an authorised tenancy containing
  information about other stakeholders.
- **When** the tenant retrieves their dashboard.
- **Then** only permitted stakeholder information
  is disclosed.

#### US-RPT-014 - View Contractor Dashboard

**User Story**

As a contractor,
I want to view a dashboard summarising
my authorised maintenance assignments,
so that assigned work orders and outstanding
maintenance responsibilities can be monitored.

**Attributes**

- **Parent Epic:** EP-RPT
- **Parent Feature:** FT-RPT-004
- **Persona:** PER-CON
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-RPT-006
  - FR-MNT-005
  - FR-MNT-006
  - FR-MNT-008
  - FR-IAM-009
  - NFR-PRV-002
- **Dependencies:**
  - EP-IAM
  - EP-MNT

**Acceptance Criteria**

**Scenario 1: Retrieve the contractor dashboard**

- **Given** an authenticated contractor.
- **When** the contractor accesses their dashboard.
- **Then** relevant authorised maintenance
  assignment information is available.

**Scenario 2: Display assigned work orders**

- **Given** a contractor associated with
  authorised work orders.
- **When** the dashboard is retrieved.
- **Then** applicable assigned work orders
  are displayed.

**Scenario 3: Display outstanding maintenance responsibilities**

- **Given** a contractor containing outstanding
  assigned maintenance activities.
- **When** the dashboard is retrieved.
- **Then** applicable outstanding maintenance
  responsibilities are identifiable.

**Scenario 4: Display maintenance progress indicators**

- **Given** assigned work orders containing
  different operational statuses.
- **When** the dashboard is retrieved.
- **Then** applicable maintenance progress
  information is displayed.

**Scenario 5: Display applicable scheduling information**

- **Given** assigned work orders containing
  supported scheduling information.
- **When** the dashboard is retrieved.
- **Then** permitted scheduling information
  is displayed.

**Scenario 6: Reflect contractor assignment changes**

- **Given** a contractor whose work order
  assignments have changed.
- **When** the dashboard is subsequently retrieved.
- **Then** its information reflects the
  contractor's effective access permissions.

**Scenario 7: Handle a contractor without assignments**

- **Given** a contractor without applicable
  maintenance assignments.
- **When** the dashboard is retrieved.
- **Then** an appropriate empty state
  is displayed.

**Scenario 8: Prevent unrelated work order access**

- **Given** work orders outside the contractor's
  authorised assignment scope.
- **When** the contractor retrieves their dashboard.
- **Then** unauthorised work order information
  is excluded.

**Scenario 9: Protect unrelated operational information**

- **Given** an agency containing confidential
  financial, tenancy and administrative records.
- **When** a contractor retrieves their dashboard.
- **Then** unrelated protected operational
  information is not disclosed.

## 4. Requirement Traceability

The following table establishes traceability between
reporting and analytics functional requirements,
features and user stories.

| Requirement | Feature    | User Stories                                               | Priority    | Release  |
|-------------|------------|------------------------------------------------------------|-------------|----------|
| FR-RPT-001  | FT-RPT-001 | US-RPT-001, US-RPT-002, US-RPT-003                         | Must Have   | Post-MVP |
| FR-RPT-002  | FT-RPT-002 | US-RPT-006                                                 | Should Have | Post-MVP |
| FR-RPT-003  | FT-RPT-002 | US-RPT-004, US-RPT-005                                     | Should Have | MVP      |
| FR-RPT-004  | FT-RPT-003 | US-RPT-007, US-RPT-008                                     | Should Have | MVP      |
| FR-RPT-005  | FT-RPT-003 | US-RPT-009                                                 | Should Have | Post-MVP |
| FR-RPT-006  | FT-RPT-004 | US-RPT-010, US-RPT-011, US-RPT-012, US-RPT-013, US-RPT-014 | Should Have | MVP      |

Additional non-functional, data and technical
requirements shall be addressed through applicable
acceptance criteria, implementation tasks,
architectural decisions and verification activities.

## 5. Implementation Dependencies

Reporting and analytics functionality depends
on the availability of authoritative operational
records established within the relevant
functional domains.

Reporting functionality shall not become a
mandatory prerequisite for core property,
tenancy, financial or maintenance operations.

Reporting calculations shall reuse applicable
domain-level business rules and authoritative
operational calculations.

### 5.1 Proposed Implementation Sequence

| Sequence | Capability                                     | Backlog Reference | Release  |
|----------|------------------------------------------------|-------------------|----------|
| 1        | Foundational identity and access management    | EP-IAM            | MVP      |
| 2        | Agency management and organisational isolation | EP-AGY            | MVP      |
| 3        | Property and rental unit management            | EP-PRP            | MVP      |
| 4        | Tenancy management                             | EP-TEN            | MVP      |
| 5        | Core rental financial management               | EP-FIN            | MVP      |
| 6        | Maintenance management                         | EP-MNT            | MVP      |
| 7        | Property and rental unit occupancy reporting   | US-RPT-004        | MVP      |
| 8        | Portfolio occupancy rate calculation           | US-RPT-005        | MVP      |
| 9        | Maintenance activity reporting                 | US-RPT-007        | MVP      |
| 10       | Maintenance status and priority summaries      | US-RPT-008        | MVP      |
| 11       | Agency administrator dashboard                 | US-RPT-010        | MVP      |
| 12       | Property manager dashboard                     | US-RPT-011        | MVP      |
| 13       | Property owner dashboard                       | US-RPT-012        | MVP      |
| 14       | Tenant dashboard                               | US-RPT-013        | MVP      |
| 15       | Contractor dashboard                           | US-RPT-014        | MVP      |
| 16       | Property income and expense management         | EP-FIN            | Post-MVP |
| 17       | Property financial reporting                   | US-RPT-001        | Post-MVP |
| 18       | Agency financial reporting                     | US-RPT-002        | Post-MVP |
| 19       | Financial report reconciliation                | US-RPT-003        | Post-MVP |
| 20       | Portfolio performance reporting                | US-RPT-006        | Post-MVP |
| 21       | Agency operational reporting                   | US-RPT-009        | Post-MVP |

This sequence represents an initial implementation
proposal and may be refined during system design
and subsequent development planning.

Reporting accuracy, authorisation and financial
reconciliation shall be established alongside
the relevant reporting capabilities rather than
deferred until subsequent verification activities.

Dashboard functionality may reuse reporting
calculations without requiring all standalone
reporting interfaces to be implemented.

### 5.2 Cross-Epic Dependencies

| Epic   | Relationship                                                                                            |
|--------|---------------------------------------------------------------------------------------------------------|
| EP-AGY | Provides agency environments, organisational memberships and data isolation.                            |
| EP-IAM | Provides authentication, role-based permissions and resource-level authorisation.                       |
| EP-PRP | Provides property portfolios, rental units, ownership associations and property management assignments. |
| EP-TEN | Provides tenancy records, lifecycle statuses and rental obligations.                                    |
| EP-FIN | Provides authoritative rental charges, payments, allocations, balances, income and expense records.     |
| EP-MNT | Provides maintenance requests, work orders, priorities, assignments and completion information.         |
| EP-COM | May provide notification indicators and relevant operational communication summaries.                   |
| EP-INS | May provide inspection-related operational indicators following Post-MVP implementation.                |
| EP-CMP | May provide compliance-related operational indicators following Post-MVP implementation.                |
| EP-ADM | Provides separate platform-level administrative monitoring capabilities.                                |

The Reporting and Analytics epic shall not
duplicate the operational record management
responsibilities of its supporting domains.

### 5.3 Cross-Cutting Constraints

The following constraints shall be addressed
throughout reporting and analytics functionality:

- Organisational data isolation.
- Role-based access control.
- Resource-level authorisation.
- Authorisation-aware data aggregation.
- Financial calculation accuracy.
- Financial report reconciliation.
- Monetary precision.
- Consistent occupancy calculation.
- Maintenance lifecycle consistency.
- Reporting period validation.
- Consistent date boundary evaluation.
- Organisational time zone handling.
- Duplicate record counting prevention.
- Consistent committed data retrieval.
- Appropriate empty result handling.
- Unavailable indicator identification.
- Report calculation context identification.
- Reporting performance.
- Dashboard accessibility.
- Confidential stakeholder information protection.
- Consistency between reports and dashboards.
- Graceful report generation failure handling.

Detailed reporting calculations, indicator
definitions and reporting period semantics
shall be established within the Business
Rules specification.

### 5.4 Reporting Domain Considerations

Reporting and analytics functionality shall
distinguish between:

- Authoritative operational records.
- Reporting queries.
- Report filters.
- Reporting periods.
- Evaluation dates.
- Calculated metrics.
- Aggregated report results.
- Operational dashboard indicators.
- Historical report snapshots, where supported.

These concepts represent distinct reporting
responsibilities and shall not automatically
be treated as independently persisted
database entities.

Operational reports shall derive their
information from authoritative records
maintained by the relevant functional domains.

The detailed reporting architecture and
persistence strategy shall be established
during system design.

### 5.5 Authoritative Data and Reporting Consistency

The reporting domain shall consume authoritative
information from the relevant operational domains.

The following responsibilities shall remain
associated with their originating domains:

| Information                          | Authoritative Domain       |
|--------------------------------------|----------------------------|
| Agency memberships and roles         | Agency Management          |
| User permissions                     | User and Access Management |
| Properties and rental units          | Property Management        |
| Property ownership associations      | Property Management        |
| Property manager assignments         | Property Management        |
| Tenancy statuses                     | Tenancy Management         |
| Rental obligations                   | Tenancy Management         |
| Rental charges and payments          | Financial Management       |
| Payment allocations and reversals    | Financial Management       |
| Outstanding rental balances          | Financial Management       |
| Property income and expenses         | Financial Management       |
| Maintenance requests and work orders | Maintenance Management     |
| Maintenance priorities and statuses  | Maintenance Management     |
| Inspection records                   | Inspection Management      |
| Regulatory obligations               | Compliance Management      |

The reporting domain shall not independently
modify authoritative operational information.

Reports and dashboards shall reuse consistent
business rules when calculating equivalent
operational indicators.

### 5.6 Financial Reporting Considerations

Financial reporting shall distinguish between:

- Rental charges.
- Recorded rental payments.
- Payment allocations.
- Unallocated rental payments.
- Financial reversals and adjustments.
- Property income.
- Property expenses.
- Outstanding rental balances.
- Period-based financial activity.
- Point-in-time financial balances.

These financial concepts shall not be treated
as interchangeable reporting values.

A recorded rental payment shall not automatically
be treated as an allocated payment.

A generated rental charge shall not automatically
be treated as received income.

An outstanding rental balance shall not
automatically be treated as overdue without
evaluation of applicable due dates.

Financial reporting shall prevent duplicate
recognition of the same underlying economic
activity.

For example, a recorded rental payment and
an associated property income representation
shall not both contribute independently to
the same income total where they represent
the same underlying transaction.

The following financial reporting considerations
shall be addressed during business rule definition:

- Financial recognition basis.
- Income classification.
- Expense classification.
- Reporting date selection.
- Payment allocation treatment.
- Unallocated payment treatment.
- Financial reversal treatment.
- Financial adjustment treatment.
- Outstanding balance calculation.
- Overdue balance calculation.
- Historical balance evaluation.
- Monetary rounding.
- Currency representation.
- Duplicate financial recognition prevention.
- Financial reconciliation.

EstateCore financial reports shall support
operational financial oversight.

They shall not be represented as regulated
trust accounting statements, audited financial
statements or certified taxation reports.

### 5.7 Reporting Period and Evaluation Date Considerations

Reporting functionality shall distinguish
between period-based and point-in-time
operational indicators.

Period-based indicators represent operational
activity occurring within a selected
reporting interval.

Examples may include:

- Rental payments recorded during a period.
- Property expenses incurred during a period.
- Maintenance requests submitted during a period.
- Work orders completed during a period.
- Tenancies commenced during a period.

Point-in-time indicators represent an
operational state evaluated at a particular
date or timestamp.

Examples may include:

- Current occupied rental units.
- Current active tenancies.
- Outstanding rental balances.
- Outstanding maintenance requests.
- Active work order assignments.

A report containing both indicator types
shall identify the applicable reporting
period and evaluation date.

Historical point-in-time indicators shall
only be offered where sufficient historical
records exist to reconstruct the applicable
operational state accurately.

The following considerations shall be
addressed during business rule definition:

- Reporting period start boundaries.
- Reporting period end boundaries.
- Inclusive and exclusive date handling.
- Date-only and timestamp-based records.
- Organisational time zones.
- Effective transaction dates.
- Financial recognition dates.
- Historical state reconstruction.
- Report generation timestamps.

### 5.8 Occupancy Reporting Considerations

Occupancy reporting shall derive occupancy
information from applicable property,
rental unit and tenancy records.

The proposed portfolio occupancy rate is:

Occupancy Rate (%) =
(Occupied Eligible Rental Units /
 Total Eligible Rental Units) * 100

The calculation shall exclude rental units
that are outside the applicable authorised
reporting scope.

Each eligible rental unit shall contribute
only once to the applicable unit totals.

The following considerations shall be
addressed during business rule definition:

- Eligible rental unit classifications.
- Occupied rental unit conditions.
- Vacant rental unit conditions.
- Future tenancy treatment.
- Terminated tenancy treatment.
- Archived property treatment.
- Unavailable rental unit treatment.
- Rental units undergoing maintenance.
- Occupancy evaluation dates.
- Multiple tenant associations.
- Portfolio filtering.
- Empty portfolio handling.
- Percentage precision and rounding.

A portfolio containing no eligible rental
units shall not produce a misleading
occupancy percentage.

Portfolio occupancy shall be calculated
using eligible rental unit totals rather
than an unweighted average of individual
property occupancy percentages.

### 5.9 Maintenance Reporting Considerations

Maintenance reporting shall distinguish
between maintenance requests and work orders.

A maintenance request may be associated
with multiple work orders.

Maintenance request counts and work order
counts shall therefore be calculated
independently.

The following maintenance reporting
considerations shall be addressed during
business rule definition:

- Maintenance request classifications.
- Work order classifications.
- Outstanding maintenance conditions.
- Completed maintenance conditions.
- Cancelled maintenance treatment.
- Maintenance priority classifications.
- Maintenance status grouping.
- Unclassified maintenance priorities.
- Contractor assignment reporting.
- Maintenance completion dates.
- Maintenance reporting periods.
- Duplicate record counting prevention.

Potential future maintenance performance
indicators may include:

- Average maintenance resolution time.
- Average work order completion time.
- Maintenance completion rate.
- Outstanding maintenance workload.
- Maintenance activity by property.
- Maintenance activity by contractor.
- Maintenance activity by priority.

Specific calculation definitions and
eligibility rules shall be established
before these indicators are introduced.

### 5.10 Portfolio Performance Indicator Considerations

Portfolio performance reporting may include
supported indicators derived from property,
tenancy, financial and maintenance records.

Potential indicators include:

- Total managed properties.
- Total eligible rental units.
- Occupied rental units.
- Vacant rental units.
- Portfolio occupancy rate.
- Active tenancies.
- Recorded rental income.
- Recorded property expenses.
- Outstanding rental balances.
- Outstanding maintenance requests.
- Completed maintenance activities.

Additional financial performance indicators
shall only be introduced where sufficient
authoritative financial information exists.

The following considerations shall be
addressed during business rule definition:

- Indicator definitions.
- Indicator calculation formulas.
- Applicable data sources.
- Reporting eligibility.
- Indicator evaluation dates.
- Reporting period applicability.
- Missing information handling.
- Indicator rounding.
- Authorised resource scope.
- Indicator interpretation.

Advanced investment performance indicators
and predictive financial analytics are not
mandatory components of the currently
defined reporting functionality.

### 5.11 Operational Dashboard Considerations

Operational dashboards shall present
information relevant to the user's
authorised operational responsibilities.

The following table identifies proposed
dashboard indicators for each supported
persona.

| Persona | Proposed Indicators                                                                                                  |
|---------|----------------------------------------------------------------------------------------------------------------------|
| PER-AGY | Managed properties, rental units, active tenancies, occupancy, outstanding rental balances and maintenance workload. |
| PER-MGR | Authorised properties, tenancy responsibilities, outstanding rental balances and outstanding maintenance activities. |
| PER-OWN | Owned properties, authorised occupancy information, permitted financial summaries and maintenance progress.          |
| PER-TEN | Authorised tenancy information, rental obligations, outstanding balances and maintenance request progress.           |
| PER-CON | Assigned work orders, outstanding assignments, maintenance progress and supported scheduling information.            |

The specific indicators presented within
each dashboard shall depend on:

- Applicable role permissions.
- Organisational context.
- Stakeholder associations.
- Resource-level permissions.
- Available operational capabilities.
- Implemented release functionality.
- Available authoritative data.

Dashboard indicators shall not depend on
unimplemented Post-MVP capabilities.

Dashboard information shall remain consistent
with applicable operational records and
equivalent reporting calculations.

Where optional supporting functionality
has been deferred, unavailable dashboard
indicators shall be omitted or appropriately
identified.

Detailed dashboard layouts and interaction
designs shall be established during UI/UX
design.

### 5.12 Reporting Authorisation Considerations

Reporting functionality shall enforce
authorisation before protected information
contributes to report calculations.

Filtering unauthorised records only after
aggregation is insufficient because
aggregated values may disclose protected
information.

The following reporting operations shall
respect applicable access permissions:

- Report generation.
- Report retrieval.
- Financial aggregation.
- Occupancy calculation.
- Maintenance aggregation.
- Operational indicator calculation.
- Dashboard retrieval.
- Report filtering.
- Supporting record retrieval.
- Historical report retrieval.
- Cached report retrieval, where supported.
- Report exports, where supported.

The following security conditions shall
be maintained:

- Agency-level reports exclude unauthorised
  organisational records.
- Property-level reports exclude unauthorised
  property records.
- Tenant summaries exclude unrelated tenancy
  information.
- Contractor summaries exclude unauthorised
  maintenance assignments.
- Financial reports respect applicable
  financial information permissions.
- Report filters cannot expand the user's
  authorised resource scope.
- Cached reporting results cannot bypass
  effective access permissions.
- Supporting record access remains independently
  authorised.

Access to an aggregated report shall not
automatically grant unrestricted access
to all underlying operational records.

### 5.13 Reporting Performance Considerations

Reporting operations may require aggregation
across large collections of operational records.

The following considerations shall be
evaluated during system design:

- Efficient database queries.
- Appropriate database indexing.
- Database-level aggregation.
- Query execution performance.
- Duplicate join prevention.
- Large dataset retrieval.
- Pagination of detailed report records.
- Report generation time.
- Concurrent reporting workloads.
- Dashboard retrieval performance.
- Reusable reporting calculations.
- Report result caching, where justified.
- Asynchronous report generation, where justified.

Reporting functionality shall satisfy
applicable performance requirements.

Optimisation techniques shall be selected
according to measured performance and
architectural requirements.

Caching, background processing and
precomputed reporting structures shall
not be introduced solely because reporting
functionality exists.

### 5.14 Reporting Consistency and Freshness Considerations

Reported information shall reflect an
appropriate and consistent operational
data state.

The following considerations shall be
addressed during system design:

- Committed operational record visibility.
- Concurrent financial modifications.
- Concurrent tenancy lifecycle changes.
- Concurrent maintenance status changes.
- Consistent report calculation context.
- Dashboard refresh behaviour.
- Cached report invalidation.
- Permission change handling.
- Report generation timestamps.
- Data freshness identification.

Where cached or precomputed reporting
information is introduced, applicable
freshness and invalidation requirements
shall be explicitly defined.

Cached information shall not be represented
as current when it no longer satisfies
applicable freshness requirements.

### 5.15 Report Persistence and Historical Reporting

Generated reports do not necessarily require
independent persistent database records.

Reporting functionality may calculate
results directly from authoritative
operational records when requested.

Persistent report records may be introduced
where justified by requirements such as:

- Historical report preservation.
- Scheduled report generation.
- Report generation history.
- Downloadable report artefacts.
- Long-running report processing.
- Reproducible historical snapshots.
- Auditable report distribution.

The following considerations shall be
addressed before persistent reporting
structures are introduced:

- Report ownership.
- Organisational data isolation.
- Report generation context.
- Source record consistency.
- Report versioning.
- Report retention requirements.
- Historical report access permissions.
- Sensitive information protection.
- Report deletion eligibility.

Persistent report snapshots are not
mandatory components of the currently
defined reporting functionality.

## 6. Release Summary

### 6.1 MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Features     |         0 |           3 |     3 |
| User Stories |         0 |           9 |     9 |

The MVP reporting capabilities include:

- Property and rental unit occupancy reporting.
- Portfolio occupancy rate calculation.
- Maintenance activity reporting.
- Maintenance status and priority summaries.
- Agency administrator dashboards.
- Property manager dashboards.
- Property owner dashboards.
- Tenant dashboards.
- Contractor dashboards.

All MVP reporting user stories are classified
as Should Have functionality.

Deferral of these capabilities shall not
prevent MVP release acceptance where all
applicable mandatory requirements remain
satisfied.

Core rental balance retrieval, property
occupancy tracking and maintenance status
retrieval remain governed by their respective
mandatory operational requirements.

### 6.2 Post-MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Features     |         1 |           2 |     3 |
| User Stories |         3 |           2 |     5 |

Post-MVP reporting capabilities include:

- Property financial reporting.
- Agency financial reporting.
- Financial report reconciliation.
- Portfolio performance reporting.
- Agency operational reporting.

Financial reporting constitutes mandatory
functionality within its intended Post-MVP
release.

Portfolio performance reporting and agency
operational reporting are classified as
Should Have functionality.

### 6.3 Overall Epic Coverage

| Backlog Item    | Must Have | Should Have | Total |
|-----------------|----------:|------------:|------:|
| Epics           |         1 |           0 |     1 |
| Unique Features |         1 |           3 |     4 |
| User Stories    |         3 |          11 |    14 |

Features spanning both MVP and Post-MVP
releases are counted once within the
overall epic totals.

### 6.4 Future Considerations

Potential future reporting and analytics
enhancements may include:

- Historical occupancy trend reporting.
- Advanced portfolio performance indicators.
- Custom report builders.
- Configurable operational dashboards.
- Scheduled report generation.
- Automated report distribution.
- CSV report exports.
- PDF report exports.
- Persistent report snapshots.
- Comparative reporting periods.
- Advanced maintenance performance analytics.
- Contractor performance reporting.
- Inspection reporting.
- Compliance reporting.
- Property financial forecasting.
- Predictive occupancy analytics.
- External business intelligence integrations.
- Configurable reporting alerts.

These enhancements represent potential
future capabilities and are not approved
backlog commitments.

Additional requirements and user stories
shall be established through subsequent
scope refinement before these capabilities
are implemented.

### 6.5 MVP Epic Completion Criteria

Where MVP reporting capabilities are
included in the release:

- Applicable implemented user stories
  have been verified.
- Occupied and vacant rental units can
  be distinguished.
- Portfolio occupancy rates can be
  calculated accurately.
- Empty portfolio calculations are
  handled appropriately.
- Reported occupancy reflects applicable
  tenancy records.
- Maintenance requests and work orders
  can be summarised.
- Outstanding and completed maintenance
  activities can be distinguished.
- Maintenance activities can be grouped
  by supported statuses and priorities.
- Reported maintenance values reflect
  underlying maintenance records.
- Relevant role-specific dashboards
  can be retrieved.
- Dashboard indicators reflect applicable
  operational records.
- Unavailable indicators are appropriately
  handled.
- Unauthorised operational information
  is excluded from reports and dashboards.
- Cross-agency data aggregation is prevented.
- Applicable reporting performance
  requirements have been satisfied.
- Applicable dashboard accessibility
  requirements have been satisfied.
- Relevant documentation and verification
  artefacts have been updated.
- Any deferred Should Have functionality
  has been documented.

### 6.6 Post-MVP Epic Completion Criteria

The intended Post-MVP reporting release
shall be considered complete when:

- All applicable Must Have user stories
  have been implemented.
- All applicable acceptance criteria
  have been satisfied.
- All mandatory reporting requirements
  have been verified.
- Property financial reports can be generated.
- Agency financial reports can be generated.
- Valid financial reporting periods
  can be selected.
- Applicable property income and expenses
  are represented accurately.
- Outstanding rental balances are
  represented accurately.
- Financial report values reconcile
  with authoritative financial records.
- Financial adjustments receive their
  defined reporting treatment.
- Duplicate financial aggregation
  is prevented.
- Applicable monetary precision
  requirements have been satisfied.
- Unauthorised financial information
  is not disclosed.
- Applicable reporting performance
  requirements have been satisfied.
- Relevant documentation and verification
  artefacts have been updated.
- No unresolved defects prevent release
  acceptance.
- Any deferred Should Have functionality
  has been documented.

Where portfolio performance reporting
is included in the release:

- Portfolio performance reports can
  be generated.
- Supported property performance
  indicators are available.
- Supported report filters can be applied.
- Reported information reflects
  underlying property records.

Where agency operational reporting
is included in the release:

- Agency operational reports can
  be generated.
- Supported operational performance
  indicators are available.
- Valid reporting periods can be selected.
- Reported operational information
  reflects authoritative records.
- Unauthorised organisational information
  is excluded.
