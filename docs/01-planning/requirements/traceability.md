# 8. Requirement Traceability

[System Requirements](README.md)

Requirement traceability establishes and maintains
identifiable relationships between system requirements
and their associated project sources, business rules,
design artefacts, implementation activities and
verification evidence.

Traceability shall support consistent alignment
between the approved project scope, documented
system requirements and implemented system
functionality throughout the development lifecycle.

Each requirement shall be identifiable and traceable
through its unique requirement identifier established
in Section 2.1.

## 8.1 Traceability Objectives

Requirement traceability shall support the following
objectives:

- Ensure system requirements remain aligned with
  approved project objectives and scope.
- Establish identifiable relationships between
  requirements and their originating sources.
- Support identification of requirement dependencies.
- Maintain alignment between requirements and
  applicable business rules.
- Establish relationships between requirements
  and system design artefacts.
- Support planning and tracking of implementation
  activities.
- Ensure requirements are supported by appropriate
  verification activities and evidence.
- Support evaluation of requirement coverage.
- Facilitate requirement change impact analysis.
- Support identification of missing, duplicated
  or unsupported functionality.
- Maintain accountability throughout the system
  development lifecycle.

## 8.2 Traceability Relationships

Requirement traceability shall support identifiable
relationships between requirements and applicable
project artefacts.

### 8.2.1 Traceability Artefacts

The following project artefacts may participate
in requirement traceability relationships.

| Artefact              | Traceability Purpose                                                                                      |
|-----------------------|-----------------------------------------------------------------------------------------------------------|
| Project Scope         | Establishes the originating project objectives, functional boundaries and constraints.                    |
| System Requirements   | Defines expected system capabilities, quality attributes, data characteristics and technical constraints. |
| Business Rules        | Defines applicable domain policies, operational constraints and business logic.                           |
| Epics                 | Groups related requirements and development activities into major business capabilities.                  |
| Features              | Represents identifiable system capabilities associated with one or more requirements.                     |
| User Stories          | Represents stakeholder needs and expected outcomes associated with system functionality.                  |
| Domain Model          | Represents domain entities, relationships and conceptual business structures.                             |
| Database Schema       | Represents persistent data structures, relationships and integrity constraints.                           |
| System Architecture   | Represents application components, responsibilities and technical design decisions.                       |
| API Design            | Represents application interfaces and communication contracts.                                            |
| Security Design       | Represents security mechanisms, access control and protective measures.                                   |
| UI/UX Design          | Represents user interfaces, interactions and user experience considerations.                              |
| Implementation Tasks  | Represents development activities necessary to implement system requirements.                             |
| Pull Requests         | Represents identifiable changes associated with implementation activities.                                |
| Test Cases            | Defines procedures and expected outcomes used to verify system requirements.                              |
| Verification Evidence | Provides evidence of requirement verification outcomes.                                                   |

### 8.2.2 Backward Traceability

Backward traceability shall establish relationships
between system requirements and their originating
sources.

Backward traceability shall support identification of:

- Associated project objectives and scope provisions.
- Applicable stakeholder needs.
- Applicable business rules.
- Referenced standards and external constraints.
- Derived system quality and technical objectives.
- Supporting design decisions where applicable.

Each requirement shall identify its originating
source through the Source attribute established
in Section 2.4.

Derived requirements shall identify their originating
objective, constraint or rationale where applicable.

### 8.2.3 Forward Traceability

Forward traceability shall establish relationships
between system requirements and the artefacts
associated with their design, implementation
and verification.

Forward traceability shall support identification of:

- Associated epics, features and user stories.
- Applicable system design artefacts.
- Associated implementation tasks.
- Associated source code changes and pull requests.
- Applicable verification methods and test cases.
- Recorded verification outcomes and evidence.

Forward traceability relationships shall be
established progressively as corresponding
project artefacts are developed.

### 8.2.4 Bidirectional Traceability

Traceability relationships shall support navigation
from requirements to their associated project
artefacts and from project artefacts to their
corresponding requirements.

Traceability relationships may represent
one-to-one, one-to-many or many-to-many
associations according to the characteristics
of the related artefacts.

A requirement may be associated with multiple
design artefacts, implementation activities
and verification procedures.

Similarly, an individual project artefact may
support multiple system requirements.

## 8.3 Requirement Traceability Matrix

A Requirement Traceability Matrix (RTM) shall
be maintained to record and manage identifiable
relationships between system requirements and
their associated project artefacts.

The Requirement Traceability Matrix shall support
evaluation of requirement coverage, implementation
progress and verification status.

### 8.3.1 Traceability Matrix Attributes

The Requirement Traceability Matrix shall support
the following attributes where applicable.

| Attribute                 | Description                                                             |
|---------------------------|-------------------------------------------------------------------------|
| Requirement Identifier    | Unique identifier of the corresponding system requirement.              |
| Requirement Title         | Descriptive title of the corresponding requirement.                     |
| Source Reference          | Originating project scope provision, objective, standard or constraint. |
| Priority                  | Assigned requirement priority classification.                           |
| Release                   | Assigned requirement release classification.                            |
| Business Rule References  | Identifiers of associated business rules.                               |
| Epic References           | Identifiers of associated epics.                                        |
| Feature References        | Identifiers of associated features.                                     |
| User Story References     | Identifiers of associated user stories.                                 |
| Design References         | References to applicable system design artefacts.                       |
| Implementation References | References to associated implementation activities.                     |
| Verification Method       | Method or methods used to verify the requirement.                       |
| Test Case References      | Identifiers of associated test cases where applicable.                  |
| Verification Status       | Current requirement verification outcome.                               |
| Evidence References       | References to supporting verification evidence.                         |

Traceability attributes shall be populated
progressively as corresponding project artefacts
become available.

Attributes that are not applicable shall be
identified accordingly where necessary.

### 8.3.2 Traceability Matrix Management

The Requirement Traceability Matrix shall be
maintained as a separate project artefact.

Traceability information may be maintained
through structured documentation, project
management records or other appropriate
traceability mechanisms.

References to project artefacts shall utilise
stable identifiers or identifiable references
where available.

Traceability information shall remain consistent
with the current approved system requirements
and associated project artefacts.

## 8.4 Traceability Maintenance

Requirement traceability shall be maintained
throughout the system development lifecycle.

Traceability relationships shall be established
or reviewed following applicable project
activities, including:

- Creation or modification of system requirements.
- Definition or modification of business rules.
- Creation or modification of epics, features
  and user stories.
- Development or modification of system design
  artefacts.
- Creation or completion of implementation
  activities.
- Development or modification of test cases.
- Execution of requirement verification activities.
- Resolution of identified defects.
- Modification of project scope or release
  classifications.

Requirement identifiers shall remain consistent
throughout associated project artefacts.

Traceability relationships shall be reviewed
periodically to identify:

- Requirements without identifiable sources.
- Requirements without applicable design references.
- Requirements without associated implementation
  activities where required.
- Requirements without appropriate verification
  coverage.
- Project artefacts without identifiable
  requirement associations where required.
- Obsolete or inconsistent traceability references.
- Requirements affected by unresolved dependencies.

Traceability reviews shall consider the current
development stage and release classification
of each requirement.

Incomplete traceability relationships shall not
automatically indicate a defect where the
corresponding project artefacts have not yet
been developed.

## 8.5 Requirement Change Impact Analysis

Proposed requirement modifications shall be
evaluated to determine their potential impact
on associated system requirements and project
artefacts.

Requirement change impact analysis shall consider
applicable impacts on:

- Project objectives and scope.
- Stakeholder needs and operational processes.
- Requirement priorities and release classifications.
- Related and dependent requirements.
- Business rules and domain relationships.
- Database structures and data integrity.
- Application architecture and interfaces.
- Security and privacy controls.
- User interfaces and interactions.
- Implementation activities and project milestones.
- Verification criteria and test cases.
- Previously recorded verification outcomes.
- Infrastructure and deployment requirements.
- External service integrations.

Identified impacts shall be reviewed before
proposed requirement changes are approved
and incorporated into the system requirements
specification.

Affected project artefacts and traceability
relationships shall be updated following
approved requirement changes.

Previously verified requirements shall be
subject to applicable reverification in
accordance with Section 7.2.6.

Requirement changes shall preserve historical
traceability and identifier consistency in
accordance with Section 2.1.
