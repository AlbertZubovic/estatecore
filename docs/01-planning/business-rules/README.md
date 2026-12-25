# EstateCore - Business Rules Specification

[Project Scope](../scope.md) | [System Requirements](../requirements/README.md) | [Epics, Features and User Stories](../user-stories/README.md)

## 1. Introduction

### 1.1 Purpose

This document establishes the Business Rules Specification for EstateCore.

The purpose of this specification is to define the business policies, constraints, conditions, calculations, relationships and operational rules that govern EstateCore's functional domains.

Business rules establish the conditions under which business operations are considered valid and ensure that operational behaviour remains consistent with established business objectives, system requirements and stakeholder expectations.

This specification provides a foundation for:

- Domain modelling.
- Database schema design.
- Entity relationship modelling.
- Data integrity enforcement.
- Application architecture.
- Business logic implementation.
- Application programming interface design.
- Authentication and authorisation design.
- Lifecycle and state management.
- Financial calculations.
- Automated testing.
- Requirement verification.
- Operational consistency.
- Future system maintenance and extension.

Business rules shall remain traceable to applicable system requirements, epics, features and user stories.

### 1.2 Scope

This specification covers business rules applicable to all EstateCore functional domains:

- Agency and Organisation Management.
- User and Access Management.
- Property and Portfolio Management.
- Tenancy Management.
- Financial Management.
- Maintenance and Contractor Management.
- Communication and Notifications.
- Inspection Management.
- Compliance Management.
- Reporting and Analytics.
- Platform Administration.

The specification also establishes cross-domain business rules applicable to multiple functional domains.

Business rules address both Minimum Viable Product (MVP) and Post-MVP functionality in accordance with the established project scope and system requirements.

This specification defines required business behaviour rather than prescribing specific implementation mechanisms.

Detailed database structures, application architecture, application programming interfaces and implementation mechanisms shall be established through subsequent design activities.

### 1.3 Definitions and Terminology

| Term                 | Definition                                                                                      |
|----------------------|-------------------------------------------------------------------------------------------------|
| Business Rule        | A statement defining or constraining an aspect of business behaviour.                           |
| Business Policy      | An established organisational principle governing business operations.                          |
| Business Constraint  | A restriction defining permitted business conditions or operations.                             |
| Business Invariant   | A condition that must remain satisfied across all applicable valid business states.             |
| Domain               | A distinct area of business functionality and responsibility.                                   |
| Entity               | A distinguishable business object possessing an identity and associated information.            |
| Relationship         | An association between business entities.                                                       |
| Cardinality          | The permitted number of entities participating in a relationship.                               |
| Lifecycle            | The sequence of states through which a business entity may progress.                            |
| State                | A defined operational condition of a business entity.                                           |
| State Transition     | A permitted change from one lifecycle state to another.                                         |
| Precondition         | A condition that must be satisfied before an operation may occur.                               |
| Postcondition        | A condition that must be satisfied following successful completion of an operation.             |
| Derivation Rule      | A rule defining how information is determined from other authoritative information.             |
| Calculation Rule     | A rule defining how a numerical business value is calculated.                                   |
| Effective Date       | The date from which a business condition, relationship or contractual term applies.             |
| Effective Period     | The period during which a business condition, relationship or contractual term applies.         |
| Authoritative Record | A designated source of truth for a particular business fact or operational value.               |
| Rule Violation       | A condition or operation that fails to satisfy an applicable business rule.                     |
| Exception            | An explicitly defined circumstance under which a business rule permits alternative behaviour.   |
| Cross-Domain Rule    | A business rule applicable to multiple functional domains.                                      |
| Rule Dependency      | A relationship in which the interpretation or enforcement of one rule depends on another rule.  |
| Rule Precedence      | The explicitly established order of applicability between related business rules.               |
| Traceability         | The ability to establish relationships between business rules and associated project artefacts. |
| MVP                  | Minimum Viable Product.                                                                         |
| Post-MVP             | Functionality intended for delivery beyond the Minimum Viable Product.                          |

### 1.4 References

| Identifier | Reference                                                        | Description                                                                            |
|------------|------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| REF-BR-001 | [Project Scope](../scope.md)                                     | Establishes project objectives, boundaries and functional scope.                       |
| REF-BR-002 | [System Requirements](../requirements/README.md)                 | Establishes functional, non-functional, data and technical requirements.               |
| REF-BR-003 | [Functional Requirements](../requirements/functional/README.md)  | Establishes required functional behaviour across EstateCore's business domains.        |
| REF-BR-004 | [Non-Functional Requirements](../requirements/non-functional.md) | Establishes applicable system quality and operational requirements.                    |
| REF-BR-005 | [Data Requirements](../requirements/data.md)                     | Establishes applicable data integrity, storage, retention and management requirements. |
| REF-BR-006 | [Technical Requirements](../requirements/technical.md)           | Establishes applicable technical constraints.                                          |
| REF-BR-007 | [Epics, Features and User Stories](../user-stories/README.md)    | Establishes the product backlog and associated acceptance criteria.                    |
| REF-BR-008 | [User Roles and Personas](../user-stories/personas.md)           | Establishes stakeholder responsibilities, objectives and access boundaries.            |
| REF-BR-009 | [Requirement Verification](../requirements/verification.md)      | Establishes requirement verification conventions.                                      |
| REF-BR-010 | [Requirement Traceability](../requirements/traceability.md)      | Establishes requirement traceability conventions.                                      |

Applicable external regulatory, contractual and industry references shall be identified within the relevant domain-specific business rule documents where required.

## 2. Business Rule Conventions

### 2.1 Business Rule Identifiers

Each business rule shall be assigned a unique and stable identifier.

Business rule identifiers shall follow the format:

`BR-<DOMAIN>-<NUMBER>`

Where:

- `BR` identifies the statement as a business rule.
- `<DOMAIN>` identifies the applicable business domain.
- `<NUMBER>` identifies the sequential business rule number within that domain.

Business rule numbers shall contain three digits, including leading zeros where required.

The following domain identifiers shall be used:

| Domain Identifier | Business Domain                       |
|-------------------|---------------------------------------|
| GLB               | Cross-Domain                          |
| AGY               | Agency and Organisation Management    |
| IAM               | User and Access Management            |
| PRP               | Property and Portfolio Management     |
| TEN               | Tenancy Management                    |
| FIN               | Financial Management                  |
| MNT               | Maintenance and Contractor Management |
| COM               | Communication and Notifications       |
| INS               | Inspection Management                 |
| CMP               | Compliance Management                 |
| RPT               | Reporting and Analytics               |
| ADM               | Platform Administration               |

Examples:

- `BR-GLB-001`
- `BR-AGY-001`
- `BR-IAM-001`
- `BR-TEN-001`
- `BR-FIN-001`

Business rule identifiers shall:

- Be unique within the Business Rules Specification.
- Remain stable throughout the business rule lifecycle.
- Be independent of document section numbering.
- Be independent of requirement and user story numbering.
- Support traceability across project artefacts.
- Not be reassigned to unrelated business rules.

Retired business rule identifiers shall not be reused.

### 2.2 Business Rule Categories

Business rules shall be classified according to their primary purpose.

| Category      | Description                                                                      |
|---------------|----------------------------------------------------------------------------------|
| Structural    | Defines valid business entities, relationships and cardinalities.                |
| Constraint    | Defines conditions that must remain satisfied within applicable business states. |
| Lifecycle     | Defines permitted business states and lifecycle transitions.                     |
| Temporal      | Defines date boundaries, effective periods and time-dependent behaviour.         |
| Calculation   | Defines numerical calculations, formulas and rounding behaviour.                 |
| Derivation    | Defines business information determined from authoritative source information.   |
| Authorisation | Defines permitted business operations and resource access conditions.            |
| Operational   | Defines business operation prerequisites, responsibilities and consequences.     |
| Historical    | Defines historical information preservation, retention and accessibility.        |

A business rule may relate to multiple categories.

Where multiple categories apply, the primary category shall be identified according to the principal purpose of the rule.

Additional applicable categories may be documented where necessary.

### 2.3 Enforcement Classification

Business rules shall be classified according to their conditions of applicability.

| Classification | Description                                                                          |
|----------------|--------------------------------------------------------------------------------------|
| Mandatory      | The rule must be satisfied whenever its defined business scope applies.              |
| Conditional    | The rule must be satisfied when explicitly defined applicability conditions are met. |

Mandatory business rules shall not be bypassed through ordinary business operations.

Conditional business rules shall explicitly identify the conditions under which they apply.

Conditional classification does not indicate that enforcement is optional once the applicable conditions are satisfied.

Exceptions shall be explicitly documented and shall not be inferred from enforcement classification.

Business rule enforcement classification is independent of MoSCoW requirement and user story prioritisation.

For example, a business rule associated with a Should Have capability remains mandatory whenever that capability is implemented and the rule applies.

### 2.4 Release Classification

Business rules shall be associated with an intended release classification.

| Classification   | Description                                                                                |
|------------------|--------------------------------------------------------------------------------------------|
| MVP              | The rule applies to functionality intended for the Minimum Viable Product.                 |
| Post-MVP         | The rule applies to functionality intended for delivery beyond the Minimum Viable Product. |
| MVP and Post-MVP | The rule applies to functionality spanning both release classifications.                   |

Release classifications shall remain consistent with the established system requirements and product backlog.

Business rules associated exclusively with deferred functionality shall not introduce mandatory implementation dependencies into the MVP.

Cross-domain business rules may apply progressively as additional functionality is introduced.

Deferral of a capability shall not permit violation of business rules applicable to functionality already implemented.

### 2.5 Business Rule Documentation Format

Business rules shall follow a consistent documentation structure.

The following format shall be used where applicable:

#### Business Rule Template

    ### BR-<DOMAIN>-<NUMBER> - <Business Rule Title>

    **Rule Statement**

    <Define the business rule.>

    **Attributes**

    - **Category:**
    - **Enforcement:**
    - **Release:**
    - **Applicable Entities:**
    - **Requirement References:**
    - **User Story References:**
    - **Related Business Rules:**

    **Rationale**

    <Explain the business purpose of the rule.>

    **Conditions**

    <Define the conditions under which the rule applies.>

    **Exceptions**

    <Define explicitly permitted exceptions, if applicable.>

    **Violation Handling**

    <Define the required outcome when the rule is violated.>

    **Examples**

    <Provide representative valid and invalid scenarios.>

    **Verification Criteria**

    - <Define measurable verification criteria.>

#### Business Rule Documentation Attributes

| Attribute              | Description                                                 |
|------------------------|-------------------------------------------------------------|
| Identifier             | Unique and stable business rule identifier.                 |
| Title                  | Concise description of the business rule.                   |
| Rule Statement         | Explicit statement defining required business behaviour.    |
| Category               | Primary business rule classification.                       |
| Enforcement            | Mandatory or Conditional applicability classification.      |
| Release                | Applicable release classification.                          |
| Applicable Entities    | Business entities or concepts governed by the rule.         |
| Requirement References | Applicable system requirement identifiers.                  |
| User Story References  | Applicable user story identifiers.                          |
| Related Business Rules | Associated or dependent business rule identifiers.          |
| Rationale              | Business justification for the rule.                        |
| Conditions             | Circumstances under which the rule applies.                 |
| Exceptions             | Explicitly permitted alternative conditions or behaviour.   |
| Violation Handling     | Required behaviour when the rule is not satisfied.          |
| Examples               | Representative scenarios demonstrating rule interpretation. |
| Verification Criteria  | Measurable conditions used to verify rule satisfaction.     |

Documentation depth shall be proportionate to the complexity and significance of the business rule.

Conditions, exceptions and examples shall be included where they improve rule clarity or are necessary for correct interpretation.

Where no exceptions are permitted, this shall be explicitly stated where relevant.

Applicable entities represent conceptual business entities and shall not be interpreted as final database tables or application model definitions.

### 2.6 Business Rule Quality Criteria

Business rules shall satisfy the following quality criteria:

| Criterion                  | Description                                                                                      |
|----------------------------|--------------------------------------------------------------------------------------------------|
| Necessary                  | The rule addresses a legitimate business objective or constraint.                                |
| Unambiguous                | The rule supports a consistent interpretation.                                                   |
| Atomic                     | The rule expresses a single independently identifiable business policy or constraint.            |
| Consistent                 | The rule does not conflict with applicable requirements or other business rules.                 |
| Complete                   | Applicable conditions, boundaries and exceptions are sufficiently defined.                       |
| Feasible                   | The rule can reasonably be enforced within the established project scope.                        |
| Verifiable                 | Rule satisfaction can be objectively evaluated.                                                  |
| Traceable                  | The rule can be associated with relevant project artefacts.                                      |
| Implementation-Independent | The rule defines business behaviour without unnecessarily prescribing implementation mechanisms. |
| Maintainable               | The rule can be reviewed and modified without introducing unnecessary duplication.               |

Business rules shall use consistent terminology throughout the specification.

Subjective or ambiguous expressions shall be avoided unless supported by explicitly defined evaluation criteria.

Business rules shall not unnecessarily duplicate existing requirements or user stories.

Where an existing requirement already establishes a sufficiently precise business constraint, the applicable requirement may be referenced rather than restated extensively.

Unresolved business decisions shall be explicitly identified rather than represented as confirmed business rules.

## 3. Business Rule Catalogue

The Business Rules Specification is organised into cross-domain and domain-specific documents.

| Domain                                | Description                                                                                              | Specification                                                      |
|---------------------------------------|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| Cross-Domain                          | Shared business policies, constraints and operational conventions.                                       | [Cross-Domain Business Rules](cross-domain.md)                     |
| Agency and Organisation Management    | Agency registration, organisational membership, invitations, role management and agency isolation.       | [Agency and Organisation Management](agency-management.md)         |
| User and Access Management            | User identity, authentication, account security, authorisation and stakeholder access.                   | [User and Access Management](user-access-management.md)            |
| Property and Portfolio Management     | Property relationships, rental units, ownership, manager assignments, occupancy and archival.            | [Property and Portfolio Management](property-management.md)        |
| Tenancy Management                    | Tenancy periods, lifecycle transitions, tenant associations, contractual terms and rental obligations.   | [Tenancy Management](tenancy-management.md)                        |
| Financial Management                  | Rental charges, payments, allocations, outstanding balances, financial adjustments and reconciliation.   | [Financial Management](financial-management.md)                    |
| Maintenance and Contractor Management | Maintenance requests, prioritisation, contractor eligibility, work orders and completion.                | [Maintenance and Contractor Management](maintenance-management.md) |
| Communication and Notifications       | Communication participants, contextual associations, notifications and reminders.                        | [Communication and Notifications](communication-notifications.md)  |
| Inspection Management                 | Inspection scheduling, lifecycle management, findings and follow-up actions.                             | [Inspection Management](inspection-management.md)                  |
| Compliance Management                 | Compliance documentation, regulatory obligations, deadlines and supporting evidence.                     | [Compliance Management](compliance-management.md)                  |
| Reporting and Analytics               | Reporting eligibility, aggregation, calculations, reconciliation and dashboard visibility.               | [Reporting and Analytics](reporting-analytics.md)                  |
| Platform Administration               | Administrative permissions, account administration, suspension, configuration and operational oversight. | [Platform Administration](platform-administration.md)              |

Each domain-specific document shall contain the applicable business rules, supporting lifecycle definitions, calculation definitions, rule relationships and verification criteria.

The catalogue shall be maintained as business rule documentation is introduced, modified or retired.

## 4. Business Rule Relationships

### 4.1 Rule Dependencies

Business rules may depend on other business rules within the same functional domain or across multiple functional domains.

Rule dependencies shall be explicitly documented where necessary to support consistent interpretation and enforcement.

Dependencies may include:

- Structural dependencies.
- Lifecycle dependencies.
- Temporal dependencies.
- Calculation dependencies.
- Authorisation dependencies.
- Operational dependencies.
- Historical preservation dependencies.

A dependent business rule shall not be interpreted independently of the conditions established by its prerequisite rules.

Rule dependencies shall be reviewed to identify:

- Missing prerequisite rules.
- Conflicting business conditions.
- Unnecessary duplication.
- Circular rule dependencies.
- Inconsistent release classifications.
- Unintended cross-domain dependencies.

Circular dependencies shall be resolved or explicitly justified where related rules collectively establish a consistent business invariant.

### 4.2 Rule Precedence

Business rules shall be interpreted collectively within their applicable business context.

The following principles shall govern rule precedence:

- Applicable legal and regulatory obligations shall not be overridden by internal business policies.
- Established project scope and approved system requirements shall govern intended system capabilities.
- Cross-domain business rules shall apply across their defined scope.
- Domain-specific business rules may refine cross-domain rules where explicitly permitted.
- Specific business conditions shall take precedence over general conditions only where the relationship is explicitly documented.
- Exceptions shall apply only within their defined scope.
- Authorisation rules shall not override applicable business constraints.
- Business operation eligibility shall not override applicable access restrictions.
- Administrative privileges shall not automatically permit violation of business invariants.

Where multiple applicable rules establish independent constraints, all applicable constraints shall be satisfied.

Rule precedence shall not be used to silently resolve contradictory requirements.

Identified conflicts shall be reviewed and resolved through the applicable change management process.

### 4.3 Rule Conflicts

A business rule conflict occurs when multiple applicable rules establish incompatible business conditions or required outcomes.

Business rule conflicts may arise from:

- Contradictory lifecycle transitions.
- Incompatible relationship constraints.
- Inconsistent effective-date conditions.
- Conflicting authorisation policies.
- Inconsistent calculation definitions.
- Contradictory historical preservation requirements.
- Inconsistent requirement interpretations.
- Incompatible release dependencies.

Identified business rule conflicts shall be documented and assessed before the affected rules are approved for implementation.

Conflict resolution shall consider:

- Established business objectives.
- Project scope.
- Applicable system requirements.
- Stakeholder responsibilities.
- Security and privacy requirements.
- Data integrity requirements.
- Applicable legal and regulatory obligations.
- Operational consequences.
- Implementation dependencies.

Where conflict resolution requires modification of an established requirement or project scope boundary, the affected project artefacts shall be updated accordingly.

Unresolved conflicts shall not be treated as approved business behaviour.

### 4.4 Cross-Domain Rules

Cross-domain business rules establish shared business policies and constraints applicable across multiple functional domains.

Cross-domain rules may govern:

- Organisational data ownership.
- Agency data isolation.
- Resource access boundaries.
- Business entity identity.
- Relationship integrity.
- Monetary representation.
- Temporal representation.
- Historical record preservation.
- Archival and deletion eligibility.
- Audit accountability.
- Operational consistency.

Cross-domain business rules shall be documented within the [Cross-Domain Business Rules](cross-domain.md) specification.

Domain-specific documents shall reference applicable cross-domain business rules rather than unnecessarily duplicate their definitions.

Domain-specific rules shall remain consistent with applicable cross-domain rules.

Any permitted refinement or exception shall be explicitly documented.

## 5. Lifecycle and State Management

### 5.1 Lifecycle States

Business entities exhibiting lifecycle-dependent behaviour shall have explicitly defined lifecycle states.

Each lifecycle state shall establish a distinguishable business condition.

Lifecycle definitions shall identify where applicable:

- Initial states.
- Intermediate states.
- Active operational states.
- Suspended states.
- Completed states.
- Cancelled states.
- Terminal states.
- Derived states.

Lifecycle states shall use consistent and unambiguous terminology.

States representing distinct business concepts shall not be unnecessarily combined.

Where multiple independent lifecycle dimensions exist, those dimensions shall be distinguished.

For example, a financial transaction's processing state may be independent of the settlement state of an associated rental charge.

Lifecycle definitions shall identify whether a state is explicitly maintained or derived from authoritative business information.

### 5.2 State Transitions

Permitted lifecycle transitions shall be explicitly documented.

A state transition definition shall identify:

- The originating state.
- The operation or event initiating the transition.
- The resulting state.
- Applicable preconditions.
- Applicable authorisation requirements.
- Applicable business rules.
- Required transition consequences.

Transitions not explicitly permitted by the applicable lifecycle definition shall be rejected unless an explicitly defined transition rule permits them.

Lifecycle transition tables shall follow a consistent structure.

| Current State     | Operation or Event   | Resulting State | Preconditions       | Business Rule References    |
|-------------------|----------------------|-----------------|---------------------|-----------------------------|
| Originating state | Applicable operation | Resulting state | Required conditions | Applicable rule identifiers |

State diagrams may be included where they improve understanding of lifecycle behaviour.

State diagrams and transition tables shall remain consistent with one another.

### 5.3 Transition Preconditions

Lifecycle transitions shall occur only when all applicable preconditions are satisfied.

Transition preconditions may include:

- Valid originating lifecycle state.
- Applicable user authorisation.
- Valid organisational context.
- Required business information.
- Valid entity relationships.
- Applicable effective-date conditions.
- Required contractual conditions.
- Required financial conditions.
- Completion of prerequisite operations.
- Satisfaction of applicable business invariants.

Failure to satisfy a required transition precondition shall prevent the transition from occurring.

Failed transitions shall not leave business entities in inconsistent or partially updated states.

### 5.4 Transition Consequences

Successful lifecycle transitions shall produce their explicitly defined business consequences.

Transition consequences may include:

- Lifecycle state changes.
- Effective-date changes.
- Associated relationship changes.
- Derived operational value changes.
- Access permission changes.
- Historical event recording.
- Financial obligation changes.
- Notification generation.
- Audit information recording.

Transition consequences shall remain consistent with applicable cross-domain and domain-specific business rules.

Where a transition requires multiple related business changes to preserve an invariant, those changes shall succeed or fail as a consistent operation.

Repeated or concurrent transition attempts shall not introduce invalid business states or unintended duplicate consequences.

External side effects, including notifications, shall not represent unsuccessful business operations as successfully completed.

## 6. Calculation and Derivation Rules

### 6.1 Calculation Definitions

Business calculations shall be explicitly defined where numerical values influence business operations or reported information.

Calculation definitions shall identify:

- Calculation purpose.
- Authoritative source information.
- Required inputs.
- Input eligibility conditions.
- Applicable formulas.
- Applicable units of measurement.
- Monetary or numerical precision.
- Rounding behaviour.
- Effective dates or reporting periods.
- Boundary conditions.
- Exceptional conditions.
- Expected calculation results.

Calculation definitions shall be sufficiently precise to support consistent implementation and independent verification.

### 6.2 Derived Business Information

Derived business information shall be determined from explicitly identified authoritative source information.

Derived information may include:

- Property occupancy.
- Rental unit occupancy.
- Outstanding rental balances.
- Rental charge settlement status.
- Overdue financial obligations.
- Maintenance activity summaries.
- Compliance deadline status.
- Portfolio occupancy rates.
- Financial reporting totals.
- Operational performance indicators.

Derivation rules shall identify the conditions under which derived information is considered valid.

Derived business information shall remain consistent with its authoritative source information.

Where derived information is persisted for operational or performance purposes, applicable consistency requirements shall remain satisfied.

The decision to calculate derived information dynamically or persist derived values shall be established during subsequent system design activities.

### 6.3 Monetary Calculations

Monetary calculations shall satisfy applicable financial and data integrity requirements.

Monetary calculation rules shall establish where applicable:

- Supported currencies.
- Monetary precision.
- Rounding conventions.
- Rounding boundaries.
- Rental payment frequencies.
- Rental period calculations.
- Partial period calculations.
- Rental charge amounts.
- Payment allocation amounts.
- Outstanding balance calculations.
- Financial adjustment treatment.
- Financial reconciliation conditions.

Monetary calculations shall not introduce unintended rounding discrepancies or duplicate financial recognition.

The applicable domain-specific rules shall establish the precise calculation behaviour.

### 6.4 Temporal Calculations

Temporal calculations shall establish consistent interpretation of dates, times and effective periods.

Temporal calculation rules shall identify where applicable:

- Applicable time zones.
- Date-only and timestamp distinctions.
- Effective start dates.
- Effective end dates.
- Inclusive and exclusive boundaries.
- Open-ended periods.
- Period overlap conditions.
- Period adjacency conditions.
- Deadline evaluation conditions.
- Future-effective changes.
- Historical evaluation dates.

Temporal rules shall remain consistent across tenancy management, financial management, maintenance management, inspection management, compliance management and reporting.

### 6.5 Boundary and Exceptional Conditions

Calculation and derivation rules shall explicitly address relevant boundary and exceptional conditions.

These may include:

- Zero values.
- Negative values.
- Empty datasets.
- Missing information.
- Unavailable information.
- Invalid date ranges.
- Open-ended effective periods.
- Division-by-zero conditions.
- Duplicate source records.
- Cancelled or reversed transactions.
- Archived business entities.
- Concurrent source information changes.

Unavailable or undefined business values shall not be represented as valid zero values unless explicitly permitted by the applicable business rule.

Invalid calculations shall not produce misleading operational or financial results.

## 7. Business Rule Enforcement

### 7.1 Enforcement Principles

Applicable business rules shall be consistently enforced across all supported business operations.

Enforcement shall not depend exclusively on user interface validation.

Business rule enforcement shall apply to relevant operations initiated through:

- User interfaces.
- Application programming interfaces.
- Administrative interfaces.
- Automated processes.
- Scheduled operations.
- Background processing.
- External integrations.
- Data import mechanisms, where supported.

Alternative operation entry points shall not bypass applicable business constraints.

### 7.2 Enforcement Responsibilities

Business rule enforcement responsibilities shall be established during subsequent domain, data and system design activities.

Enforcement mechanisms may include:

- Application input validation.
- Domain-level validation.
- Business service validation.
- Authorisation policies.
- Database integrity constraints.
- Transaction management.
- Concurrency control.
- Lifecycle transition validation.
- Scheduled business operations.
- Automated consistency verification.

The selection of enforcement mechanisms shall consider:

- Business rule significance.
- Data integrity requirements.
- Security requirements.
- Transactional consistency.
- Concurrent operation behaviour.
- Performance requirements.
- Maintainability.
- Verification requirements.

Critical business invariants shall receive enforcement mechanisms appropriate to their significance and failure consequences.

### 7.3 Concurrent Operation Consistency

Business rules shall remain satisfied when applicable business operations execute concurrently.

Concurrent operations shall not introduce:

- Prohibited duplicate business records.
- Conflicting effective periods.
- Invalid entity relationships.
- Invalid lifecycle states.
- Excessive financial allocations.
- Duplicate financial transactions.
- Unauthorised resource access.
- Inconsistent historical records.

Business operations shall preserve applicable invariants regardless of operation execution order where those operations are permitted to occur concurrently.

The technical mechanisms required to achieve concurrent operation consistency shall be established during subsequent design activities.

### 7.4 Rule Violation Handling

Operations violating applicable business rules shall be rejected or otherwise handled according to explicitly defined business behaviour.

Rule violation handling shall establish where applicable:

- Operation rejection conditions.
- Required preservation of existing valid information.
- Appropriate user feedback.
- Permitted corrective actions.
- Applicable audit information.
- Applicable security event recording.
- Retry eligibility.
- Required recovery behaviour.

Rejected operations shall not introduce inconsistent or partially completed business changes.

Rule violation responses shall not disclose confidential information or unauthorised resource details.

### 7.5 Exceptions and Overrides

Exceptions to business rules shall be explicitly defined.

An exception shall identify:

- The applicable business rule.
- The conditions permitting the exception.
- Applicable authorisation requirements.
- The permitted alternative behaviour.
- Required historical or audit information.
- Applicable limitations.

Administrative privileges shall not constitute an implicit exception to a business rule.

Overrides shall not permit violation of applicable legal obligations, security requirements or business invariants.

Where an override mechanism is permitted, its scope and consequences shall be explicitly established.

Undocumented exceptions and overrides shall not be supported.

## 8. Business Rule Verification

### 8.1 Verification Objectives

Business rule verification shall establish whether implemented system behaviour satisfies the applicable business rules.

Verification shall demonstrate that:

- Valid business operations are permitted.
- Invalid business operations are prevented.
- Business invariants remain satisfied.
- Lifecycle transitions remain consistent.
- Calculations produce correct results.
- Temporal conditions are correctly interpreted.
- Authorisation restrictions are enforced.
- Historical information is preserved.
- Exceptions are applied only under permitted conditions.
- Concurrent operations maintain business consistency.

### 8.2 Verification Methods

Business rules may be verified through one or more applicable verification methods.

| Method        | Description                                                                                   |
|---------------|-----------------------------------------------------------------------------------------------|
| Inspection    | Examination of relevant documentation, configuration, implementation or database definitions. |
| Analysis      | Evaluation of business conditions, calculations, relationships or logical behaviour.          |
| Demonstration | Observation of implemented business behaviour through representative scenarios.               |
| Testing       | Execution of defined test cases to verify expected business outcomes.                         |

Verification methods shall remain consistent with the established [Requirement Verification](../requirements/verification.md) conventions.

The selected verification methods shall be appropriate to the nature and significance of the business rule.

### 8.3 Verification Criteria

Each business rule shall establish measurable verification criteria.

Verification criteria shall address where applicable:

- Valid business scenarios.
- Invalid business scenarios.
- Boundary conditions.
- Exceptional conditions.
- Lifecycle transition conditions.
- Temporal conditions.
- Calculation accuracy.
- Authorisation restrictions.
- Cross-agency access restrictions.
- Concurrent operations.
- Duplicate operation prevention.
- Failure handling.
- Historical record preservation.

Verification criteria shall be sufficiently precise to support reproducible verification.

### 8.4 Automated Verification

Business rules shall be supported by automated verification where reasonably practicable.

Automated verification may include:

- Unit tests.
- Integration tests.
- Database constraint tests.
- Application programming interface tests.
- Authorisation tests.
- Lifecycle transition tests.
- Financial calculation tests.
- Concurrency tests.
- Regression tests.

Business rules governing security, financial integrity, organisational data isolation and critical operational invariants shall receive appropriate automated verification coverage.

Detailed test cases and test implementation strategies shall be established through subsequent testing activities.

### 8.5 Verification Status

Business rule verification shall use the following status classifications.

| Status         | Description                                                                     |
|----------------|---------------------------------------------------------------------------------|
| Not Verified   | Applicable verification activities have not been completed.                     |
| Passed         | All applicable verification criteria have been satisfied.                       |
| Failed         | One or more applicable verification criteria have not been satisfied.           |
| Blocked        | Verification cannot proceed due to an unresolved dependency or limitation.      |
| Not Applicable | The rule does not apply within the evaluated implementation or release context. |

A Not Applicable classification shall include an appropriate justification.

A business rule shall not be classified as Passed until sufficient verification evidence establishes satisfaction of all applicable verification criteria.

Verification results shall be maintained within the applicable verification and traceability artefacts.

## 9. Business Rule Traceability

### 9.1 Traceability Objectives

Business rule traceability shall establish relationships between business rules and associated project artefacts.

Traceability supports:

- Business rule justification.
- Requirement coverage analysis.
- User story coverage analysis.
- Design consistency.
- Implementation accountability.
- Verification coverage.
- Change impact analysis.
- Release readiness assessment.
- Future system maintenance.

### 9.2 Traceability Relationships

Business rules may be associated with the following project artefacts.

| Artefact               | Traceability Purpose                                                          |
|------------------------|-------------------------------------------------------------------------------|
| Project Scope          | Establishes the business objectives and boundaries supporting the rule.       |
| System Requirements    | Identifies requirements governed or refined by the rule.                      |
| Epics                  | Identifies associated business capabilities.                                  |
| Features               | Identifies associated functional capabilities.                                |
| User Stories           | Identifies user-facing behaviour governed by the rule.                        |
| Related Business Rules | Identifies dependent or associated business constraints.                      |
| Domain Model           | Identifies entities, relationships and domain behaviour governed by the rule. |
| Database Schema        | Identifies applicable data structures and integrity constraints.              |
| Data Dictionary        | Identifies applicable data definitions and attribute constraints.             |
| System Architecture    | Identifies applicable architectural responsibilities.                         |
| API Design             | Identifies operations governed by the rule.                                   |
| Security Design        | Identifies applicable authorisation and security policies.                    |
| Implementation         | Identifies implementation artefacts enforcing the rule.                       |
| Test Cases             | Identifies verification activities evaluating rule satisfaction.              |
| Verification Evidence  | Establishes evidence of rule satisfaction.                                    |

Traceability relationships may be many-to-many.

A single business rule may support multiple requirements and user stories.

A single requirement or user story may depend on multiple business rules.

### 9.3 Domain-Level Traceability

Each domain-specific business rule document shall establish traceability to applicable requirements and user stories.

The following traceability structure shall be used where appropriate:

| Business Rule            | Requirement References             | User Story References             | Release                |
|--------------------------|------------------------------------|-----------------------------------|------------------------|
| Business rule identifier | Applicable requirement identifiers | Applicable user story identifiers | Release classification |

Domain-level traceability shall identify relevant cross-domain business rules where applicable.

Traceability shall be maintained without unnecessarily duplicating detailed requirement or user story definitions.

### 9.4 Traceability Maintenance

Business rule traceability shall be maintained throughout the project lifecycle.

Traceability relationships shall be updated when:

- Business rules are introduced.
- Business rules are modified.
- Business rules are retired.
- System requirements are modified.
- User stories are modified.
- Domain models are established or modified.
- Database structures are established or modified.
- Application interfaces are established or modified.
- Implementation artefacts are introduced or modified.
- Verification activities are introduced or modified.

Traceability shall remain consistent with the established [Requirement Traceability](../requirements/traceability.md) conventions.

Detailed forward traceability to design, implementation and verification artefacts shall be established progressively as those artefacts become available.

## 10. Business Rule Change Management

### 10.1 Business Rule Lifecycle

Business rules shall be reviewed and maintained throughout the EstateCore project lifecycle.

The following lifecycle classifications shall be used where appropriate.

| Status     | Description                                                                                            |
|------------|--------------------------------------------------------------------------------------------------------|
| Proposed   | The business rule has been identified but requires further assessment.                                 |
| Approved   | The business rule has been reviewed and accepted as part of the specification.                         |
| Superseded | The business rule has been replaced by an explicitly identified alternative rule.                      |
| Retired    | The business rule is no longer applicable to the established project scope or supported functionality. |

Business rule approval status shall remain independent of implementation and verification status.

An approved business rule does not imply that the corresponding functionality has been implemented or verified.

### 10.2 Business Rule Changes

Business rule changes may arise from:

- Requirement refinement.
- Business policy changes.
- Stakeholder feedback.
- Domain modelling activities.
- Database design activities.
- System design activities.
- Implementation findings.
- Verification findings.
- Identified rule conflicts.
- Security assessments.
- Regulatory changes.
- Project scope changes.

Proposed changes shall be assessed before being incorporated into the approved specification.

Business rule changes shall preserve identifier stability where the underlying rule remains conceptually unchanged.

Substantially different business rules shall receive new identifiers where necessary to preserve historical traceability.

### 10.3 Change Impact Analysis

Business rule changes shall be assessed for their impact on associated project artefacts.

Change impact analysis shall consider:

- Project scope.
- Functional requirements.
- Non-functional requirements.
- Data requirements.
- Technical requirements.
- Epics and features.
- User stories.
- Related business rules.
- Domain models.
- Database schemas.
- Existing operational records.
- Historical information.
- Application architecture.
- Application interfaces.
- Security policies.
- Implementation artefacts.
- Automated tests.
- Verification evidence.
- Release classifications.

Changes affecting existing business records shall consider applicable migration, compatibility and historical preservation requirements.

Changes shall not silently invalidate previously established business information.

### 10.4 Unresolved Business Decisions

Unresolved business decisions shall be explicitly documented.

An unresolved business decision should identify:

- The affected business domain.
- The business question requiring resolution.
- Applicable requirement references.
- Applicable user story references.
- Related business rules.
- Available alternatives.
- Potential operational consequences.
- Applicable release implications.
- Required resolution activities.

Unresolved decisions shall not be represented as approved business rules.

Decisions required to implement mandatory functionality shall be resolved before the affected functionality is accepted for release.

### 10.5 Regulatory and Contractual Considerations

EstateCore operates within a business domain involving residential tenancy arrangements, personal information, financial records and regulatory obligations.

Applicable legal, regulatory and contractual requirements shall be considered when establishing business rules.

Jurisdiction-specific obligations shall be distinguished from internal application policies.

Where business rules depend on external obligations, the applicable source, jurisdiction and effective date shall be identified.

Business rules shall not imply legal or regulatory compliance unless the applicable obligations have been appropriately identified and verified.

EstateCore's compliance management functionality shall support operational record management and obligation tracking without independently determining or certifying legal compliance.

Financial management functionality shall remain within the established project scope and shall not imply support for regulated trust accounting services.

### 10.6 Specification Maintenance

The Business Rules Specification shall be maintained within the EstateCore project repository.

Changes shall follow the established repository contribution and review processes.

Business rule documentation shall remain consistent with associated project artefacts.

Documentation maintenance shall include:

- Reviewing rule statements for accuracy.
- Reviewing rule dependencies.
- Reviewing applicable conditions and exceptions.
- Reviewing requirement and user story references.
- Reviewing release classifications.
- Reviewing lifecycle definitions.
- Reviewing calculation definitions.
- Reviewing verification criteria.
- Resolving identified inconsistencies.
- Maintaining historical traceability.

The specification shall evolve progressively as EstateCore advances through planning, design, implementation and verification activities.
