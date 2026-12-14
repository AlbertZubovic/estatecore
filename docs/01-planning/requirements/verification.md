# 7. Requirement Verification

[System Requirements](README.md)

Requirement verification establishes the processes
and criteria used to determine whether EstateCore
satisfies its documented system requirements.

All functional, non-functional, data and technical
requirements shall be subject to appropriate
verification activities throughout the system
development lifecycle.

Verification activities shall provide objective
evidence that implemented system functionality,
quality attributes, data characteristics and
technical capabilities satisfy their corresponding
requirements.

The detailed verification procedures, test cases,
testing environments and supporting tools shall
be established within the system test plan.

## 7.1 Verification Methods

Each requirement shall be verified using one or
more appropriate verification methods according
to its nature, complexity and associated risk.

### 7.1.1 Verification Method Classification

The following verification methods shall be used
to evaluate system requirements.

| Method        | Description                                                                                                                                                       |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Inspection    | Examination of source code, documentation, configuration, system artefacts or other relevant information to determine compliance with specified requirements.     |
| Analysis      | Evaluation of system characteristics, measurements, calculations or collected information to determine whether specified requirements have been satisfied.        |
| Demonstration | Execution of system functionality under defined conditions to demonstrate that expected capabilities and behaviours are available.                                |
| Testing       | Controlled execution of system operations using defined inputs, conditions and expected outcomes to determine whether specified requirements have been satisfied. |

### 7.1.2 Verification Method Selection

Verification methods shall be selected according
to the following considerations:

- Requirement type and characteristics.
- Defined requirement verification criteria.
- Business importance and requirement priority.
- Associated operational and technical risks.
- Security, privacy and data integrity implications.
- Availability of appropriate verification tools
  and environments.
- Reproducibility of verification outcomes.
- Required verification evidence.

Multiple verification methods may be applied to
an individual requirement where necessary to
provide sufficient evidence of compliance.

### 7.1.3 Automated and Manual Verification

Verification activities may be performed using
automated or manual procedures.

Automated verification shall be utilised where
practical to support consistent, repeatable and
efficient evaluation of system requirements.

Manual verification shall be utilised where
human judgement, observation or evaluation is
necessary to determine requirement satisfaction.

Requirements associated with critical business
rules, financial integrity, access control and
organisational data isolation shall be supported
by appropriate automated verification wherever
technically feasible.

### 7.1.4 Verification Evidence

Verification activities shall produce appropriate
evidence to support their recorded outcomes.

Verification evidence may include:

- Automated test execution results.
- Manual verification records.
- Source code and configuration inspection records.
- Performance and scalability measurement results.
- Security assessment results.
- Accessibility and usability evaluation results.
- Database integrity verification results.
- Deployment and recovery verification records.
- Supporting documentation and system artefacts.

Verification evidence shall be identifiable,
reviewable and traceable to its corresponding
requirement identifiers.

## 7.2 Verification Criteria

Each requirement shall define specific verification
criteria that establish the conditions necessary
to demonstrate that the requirement has been
satisfied.

Verification criteria shall provide an objective
basis for evaluating requirement implementation
and determining requirement verification outcomes.

### 7.2.1 Verification Criteria Characteristics

Verification criteria shall be:

- Specific - clearly identify the condition or
  behaviour being evaluated.
- Measurable - support objective assessment
  wherever applicable.
- Unambiguous - permit consistent interpretation
  of expected outcomes.
- Relevant - directly relate to the corresponding
  requirement.
- Reproducible - support consistent evaluation
  under equivalent verification conditions.
- Achievable - permit verification using appropriate
  tools, environments and procedures.
- Traceable - maintain an identifiable relationship
  with the corresponding requirement.

### 7.2.2 Verification Coverage

Verification activities shall address applicable
requirement verification criteria, including:

- Expected system behaviour under valid conditions.
- System behaviour under invalid conditions.
- Boundary values and constraint violations.
- Authentication and authorisation conditions.
- Organisational data isolation conditions.
- Concurrent operation conditions.
- Failure and recovery conditions.
- Applicable performance and operational thresholds.
- Applicable security and data integrity constraints.

The extent of verification coverage shall be
determined according to the characteristics and
associated risks of each requirement.

### 7.2.3 Verification Status Classification

Each requirement shall be assigned a verification
status reflecting its current verification outcome.

| Status         | Description                                                                                                                |
|----------------|----------------------------------------------------------------------------------------------------------------------------|
| Not Verified   | Required verification activities have not yet been completed.                                                              |
| Passed         | All applicable verification criteria have been satisfied and supported by sufficient evidence.                             |
| Failed         | One or more applicable verification criteria have not been satisfied.                                                      |
| Blocked        | Verification cannot be completed due to an unresolved dependency, environmental limitation or other identified impediment. |
| Not Applicable | Verification is not applicable to the evaluated release or configuration, with documented justification.                   |

Verification statuses shall be updated following
applicable verification activities.

Failed and blocked verification outcomes shall
be documented and associated with appropriate
corrective actions or unresolved dependencies.

Requirements classified as Not Applicable shall
include documented justification and shall not
be considered successfully verified.

### 7.2.4 Requirement Satisfaction

A requirement shall be considered satisfied when:

- All applicable verification criteria have
  been successfully evaluated.
- Appropriate verification methods have
  been completed.
- Sufficient verification evidence is available.
- Verification outcomes are documented.
- No unresolved verification failures remain
  against the requirement.

A requirement shall not be considered satisfied
solely because its associated implementation
activities have been completed.

### 7.2.5 Release Verification Criteria

An application release shall be evaluated against
the requirements assigned to its corresponding
release classification.

The following conditions shall be satisfied
before a release is considered complete:

- All applicable Must Have requirements assigned
  to the release have achieved a Passed
  verification status.
- Implemented Should Have and Could Have
  requirements have been appropriately verified.
- Deferred or unimplemented requirements are
  explicitly documented.
- No unresolved critical security, financial
  integrity or organisational data isolation
  failures remain.
- Applicable regression verification activities
  have been successfully completed.
- Applicable deployment and recovery verification
  activities have been completed.
- Requirement verification outcomes and supporting
  evidence are documented and reviewable.

Requirements assigned to subsequent releases
shall not prevent completion of an earlier
release unless they represent an unresolved
dependency of that release.

### 7.2.6 Requirement Reverification

Previously verified requirements shall be subject
to reverification where changes may affect their
continued satisfaction.

Reverification may be required following:

- Requirement modifications.
- Business rule modifications.
- Application functionality changes.
- Database schema changes.
- Application interface changes.
- Security configuration changes.
- Infrastructure or deployment changes.
- External service integration changes.
- Defect resolution.

Reverification activities shall evaluate affected
requirements and applicable dependent requirements
to ensure that previously established system
behaviour remains consistent with the documented
requirements.

Detailed reverification and regression testing
procedures shall be established within the
system test plan.
