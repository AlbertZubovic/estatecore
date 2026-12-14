# 4. Non-Functional Requirements

[System Requirements](README.md)

Non-functional requirements define the quality attributes,
operational characteristics and constraints that EstateCore
must satisfy to support its intended functionality.

These requirements establish expectations regarding system
performance, security, privacy, accessibility, usability,
reliability, availability, scalability, maintainability,
testability, compatibility, observability and recovery.

All non-functional requirements shall be documented in
accordance with the requirement conventions established
in [Section 2](README.md#2-requirement-conventions)
and shall define measurable and verifiable conditions
wherever applicable.

## 4.1 Performance

### NFR-PER-001 - Read Operation Response Time

The system shall complete at least 95% of standard
read operations within 500 milliseconds under the
defined baseline workload.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Performance Objectives
- **Verification Criteria:**
  - At least 95% of standard read requests complete
    within 500 milliseconds.
  - Measurements are conducted under the defined
    baseline workload.
  - Measurements exclude client-side rendering and
    external network latency.

### NFR-PER-002 - Write Operation Response Time

The system shall complete at least 95% of standard
write operations within 1000 milliseconds under the
defined baseline workload.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Performance Objectives
- **Verification Criteria:**
  - At least 95% of standard write requests complete
    within 1000 milliseconds.
  - Measurements include applicable validation,
    authorisation and database operations.
  - Measurements are conducted under the defined
    baseline workload.

### NFR-PER-003 - Concurrent User Performance

The system shall support at least 50 concurrently
active users distributed across multiple agencies
while maintaining acceptable response times.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Performance Objectives
- **Verification Criteria:**
  - Load testing demonstrates support for at least
    50 concurrently active users.
  - The workload includes representative read and
    write operations across multiple agencies.
  - Response times satisfy NFR-PER-001 and NFR-PER-002.
  - Unexpected request failures remain below 1%.

### NFR-PER-004 - Large Dataset Retrieval

The system shall support efficient retrieval of large
collections of operational records without requiring
the complete collection to be retrieved in a single
request.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Performance Objectives
- **Verification Criteria:**
  - Large collections support paginated retrieval.
  - Individual requests return a bounded number of records.
  - Authorised users can navigate the complete collection.
  - Retrieval of a page containing 50 records satisfies
    NFR-PER-001 under the defined baseline workload.

### NFR-PER-005 - Report Generation Performance

The system shall generate standard operational and
financial summaries within an acceptable response
time under the defined baseline workload.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Performance Objectives
- **Verification Criteria:**
  - At least 95% of standard summary requests complete
    within 3000 milliseconds.
  - Measurements use representative operational datasets.
  - Summary generation is included in the representative
    concurrent workload.
  - Standard read and write operations continue to satisfy
    their respective performance requirements.

### Performance Verification Baseline

Performance requirements shall be evaluated using a
documented and reproducible testing environment containing
representative operational data.

The initial performance testing baseline shall include:

- At least 10 registered agencies.
- At least 500 registered user accounts.
- At least 1000 managed properties.
- At least 2000 rental units.
- At least 2000 current and historical tenancy records.
- At least 100000 financial transaction records.
- At least 10000 maintenance records.
- At least 50 concurrently active users.
- A representative mixture of read and write operations.

Performance testing shall document the hardware resources,
software configuration, dataset characteristics, workload
distribution and measurement methodology used to evaluate
system performance.

Detailed performance testing procedures shall be established
in the system test plan.
  
## 4.2 Security

### NFR-SEC-001 - Authentication Security

The system shall enforce secure authentication mechanisms
to verify user identities and prevent unauthorised access
to protected functionality.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Protected resources require valid authentication.
  - Invalid, expired and revoked authentication credentials
    are rejected.
  - Authentication failures do not disclose sensitive
    account information.
  - Repeated authentication failures are subject to
    rate limiting.

### NFR-SEC-002 - Password Security

The system shall protect user passwords against
unauthorised disclosure and compromise.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Passwords are stored using a secure, salted,
    adaptive password hashing algorithm.
  - Passwords are never stored in plaintext.
  - Passwords contain at least 15 characters.
  - Passwords identified as commonly used or compromised
    are rejected.
  - Passwords are not disclosed through application
    responses, logs or error messages.

### NFR-SEC-003 - Authorisation Enforcement

The system shall enforce applicable access permissions
for all protected resources and operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1, 6.2 and 6.11
- **Verification Criteria:**
  - Authorisation is enforced on the server.
  - Access is denied unless explicitly permitted.
  - Resource-level permissions are evaluated for
    protected operations.
  - Unauthorised privilege escalation is prevented.
  - Client-side permission modifications cannot bypass
    server-side authorisation.

### NFR-SEC-004 - Multi-Tenant Security

The system shall enforce organisational security
boundaries to prevent unauthorised access to data
and functionality across agencies.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Sections 6.1 and 8.2
- **Verification Criteria:**
  - Users cannot retrieve unauthorised agency records.
  - Users cannot create, modify or delete records within
    unauthorised organisational environments.
  - Manipulation of resource identifiers cannot bypass
    organisational access restrictions.
  - Search results, reports and aggregated information
    respect organisational security boundaries.
  - Automated security tests verify cross-agency
    access restrictions.

### NFR-SEC-005 - Secure Data Transmission

The system shall protect sensitive information
transmitted between clients, application services
and external services across untrusted networks.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Production client-server communication uses HTTPS.
  - Unencrypted requests cannot access protected resources.
  - TLS 1.2 or later is used for encrypted communication.
  - Invalid or untrusted certificates are rejected
    when establishing external service connections.

### NFR-SEC-006 - Input Validation and Attack Prevention

The system shall validate externally supplied input
and implement appropriate protections against common
application security vulnerabilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Invalid or malformed input is rejected.
  - Database operations are protected against SQL injection.
  - User-generated content is handled securely to prevent
    cross-site scripting.
  - Applicable state-changing requests are protected
    against cross-site request forgery.
  - Uploaded files are subject to type and size validation.
  - Security testing verifies applicable attack protections.

### NFR-SEC-007 - Session and Credential Management

The system shall securely manage authentication sessions
and credentials throughout their operational lifecycle.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Authentication sessions and credentials have
    defined expiration policies.
  - Logout invalidates the applicable session credentials.
  - Revoked credentials cannot authorise protected requests.
  - Password recovery credentials are time-limited
    and single-use.
  - Account suspension prevents subsequent authenticated
    access to protected resources.

### NFR-SEC-008 - Security Event Auditing

The system shall maintain audit records of significant
security-related and privileged administrative activities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** REF-001, Section 6.11
- **Verification Criteria:**
  - Authentication failures and significant security
    events are recorded.
  - Permission changes and privileged administrative
    operations are recorded.
  - Audit records identify the event, responsible user
    where identifiable, affected resource and timestamp.
  - Unauthorised modification or deletion of audit
    records is prevented.
  - Audit records do not contain passwords or
    authentication credentials.

### NFR-SEC-009 - Secure Configuration and Secret Management

The system shall protect application configuration
and sensitive operational credentials against
unauthorised disclosure.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Sensitive credentials are not committed to
    version-controlled source code.
  - Production debugging functionality is disabled.
  - Application error responses do not disclose
    sensitive internal implementation information.
  - Application services operate using the minimum
    permissions necessary for their responsibilities.
  - Development and production credentials are separated.

### NFR-SEC-010 - Vulnerability Management

The system shall undergo security verification to
identify and address known vulnerabilities within
application code and software dependencies.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Security Objectives
- **Verification Criteria:**
  - Application dependencies are checked for known
    security vulnerabilities.
  - Security-focused automated tests are executed
    before production releases.
  - No unresolved critical or high-severity security
    vulnerabilities remain in production releases.
  - Identified vulnerabilities and remediation
    activities are documented.

### Security Verification Baseline

Security requirements shall be evaluated using a
combination of automated testing, manual verification,
configuration inspection and vulnerability assessment.

Security verification shall include, where applicable:

- Authentication and account recovery testing.
- Authorisation and access control testing.
- Cross-agency data isolation testing.
- Resource-level permission testing.
- Privilege escalation testing.
- Session and credential lifecycle testing.
- Input validation and injection testing.
- File upload security testing.
- Software dependency vulnerability scanning.
- Production configuration inspection.
- Security audit record verification.

Security testing shall be conducted within controlled
and authorised testing environments using representative
non-production data.

Detailed security verification procedures shall be
established in the system test plan, while security
mechanisms and architectural decisions shall be
documented in the system security design.

## 4.3 Privacy

### NFR-PRV-001 - Personal Information Minimisation

The system shall limit the collection and storage of
personal information to information reasonably necessary
to support its intended functionality and operational
responsibilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Privacy Objectives
- **Verification Criteria:**
  - Personal information collection is limited to
    documented operational purposes.
  - Mandatory personal information fields are justified
    by functional or regulatory requirements.
  - Unnecessary sensitive personal information is not
    collected.
  - Personal information collection requirements are
    documented in the data dictionary.

### NFR-PRV-002 - Personal Information Usage and Disclosure

The system shall restrict the use and disclosure of
personal information to authorised purposes consistent
with its intended functionality.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Privacy Objectives
- **Verification Criteria:**
  - Personal information is accessible only where
    required for authorised operational responsibilities.
  - Application responses exclude unnecessary personal
    information.
  - Reports and exported records respect applicable
    privacy and access restrictions.
  - Application logs do not contain unnecessary
    personal information.

### NFR-PRV-003 - Privacy Transparency

The system shall provide users with accessible
information regarding the collection, use, disclosure
and management of their personal information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Privacy Objectives
- **Verification Criteria:**
  - A privacy policy is accessible to users.
  - Users are informed of relevant personal information
    collection purposes.
  - The privacy policy describes applicable information
    handling and retention practices.
  - Privacy-related information is available before
    or at the point of personal information collection.

### NFR-PRV-004 - Personal Information Access and Correction

The system shall support authorised access to and
correction of personal information held about users.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Privacy Objectives
- **Verification Criteria:**
  - Users can retrieve their own personal profile information.
  - Users can correct permitted personal information.
  - Requests concerning information that cannot be directly
    modified can be submitted through a documented process.
  - Identity and authority are verified before restricted
    personal information is disclosed or corrected.
  - Corrections preserve applicable historical and
    regulatory recordkeeping requirements.

### NFR-PRV-005 - Personal Information Retention and Disposal

The system shall retain and dispose of personal
information in accordance with documented operational,
privacy and applicable regulatory requirements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Privacy Objectives
- **Verification Criteria:**
  - Personal information categories have documented
    retention requirements.
  - Personal information is not retained beyond its
    justified retention period unless otherwise required.
  - Eligible personal information can be securely
    deleted or de-identified.
  - Disposal respects applicable legal, financial
    and operational recordkeeping obligations.
  - Unauthorised disposal of personal information
    is prevented.

## 4.4 Accessibility

### NFR-ACC-001 - Accessibility Standards Conformance

The system shall provide web-based user interfaces
that conform to the Web Content Accessibility Guidelines
(WCAG) 2.2 Level AA.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - WCAG 2.2 Level AA
- **Verification Criteria:**
  - User interfaces satisfy applicable WCAG 2.2
    Level A and Level AA success criteria.
  - Automated and manual accessibility assessments
    are conducted.
  - Identified accessibility failures are documented
    and resolved before release.

### NFR-ACC-002 - Keyboard Accessibility

The system shall allow users to navigate and operate
interactive user interface functionality using a
keyboard without requiring a pointing device.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - WCAG 2.2 Level AA
- **Verification Criteria:**
  - Interactive functionality is accessible through
    keyboard navigation.
  - Keyboard navigation follows a logical focus order.
  - Keyboard focus indicators are clearly visible.
  - Keyboard focus is not obscured by other interface
    elements.
  - Users are not prevented from navigating away
    from interactive components.

### NFR-ACC-003 - Assistive Technology Compatibility

The system shall provide user interfaces compatible
with commonly used assistive technologies, including
screen readers.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - WCAG 2.2 Level AA
- **Verification Criteria:**
  - Interactive elements have accessible names,
    roles and states.
  - Form inputs have associated accessible labels.
  - Informative non-text content has appropriate
    text alternatives.
  - Dynamic status messages are communicated to
    assistive technologies.
  - Core user workflows can be completed using
    a supported screen reader.

### NFR-ACC-004 - Visual Accessibility

The system shall present visual information in a
manner that supports users with visual impairments
and varying visual accessibility requirements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - WCAG 2.2 Level AA
- **Verification Criteria:**
  - Normal text maintains a minimum contrast ratio
    of 4.5:1.
  - Large text maintains a minimum contrast ratio
    of 3:1.
  - Applicable interactive components and meaningful
    graphical elements maintain a minimum contrast
    ratio of 3:1.
  - Colour is not the sole means of communicating
    meaningful information.
  - Text can be resized to 200% without loss of
    content or functionality.

### NFR-ACC-005 - Accessible Forms and Error Feedback

The system shall provide accessible forms, validation
feedback and error messages that enable users to
identify and correct input errors.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - WCAG 2.2 Level AA
- **Verification Criteria:**
  - Required form inputs are clearly identified.
  - Input requirements and instructions are accessible.
  - Validation errors identify the affected inputs
    and describe the detected problems.
  - Correction suggestions are provided where applicable.
  - Error messages are accessible to assistive
    technologies.
  - Validation feedback does not rely solely on colour.

## 4.5 Usability

### NFR-USA-001 - User Interface Consistency

The system shall provide a consistent user interface
across its supported functionality and organisational
environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Usability Objectives
- **Verification Criteria:**
  - Common interface components maintain consistent
    appearance and behaviour.
  - Terminology is consistent across application interfaces.
  - Similar operations follow consistent interaction patterns.
  - Interface components adhere to the documented
    UI/UX design guidelines.

### NFR-USA-002 - Navigation and Discoverability

The system shall provide intuitive navigation that
enables users to locate and access functionality
relevant to their operational responsibilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Usability Objectives
- **Verification Criteria:**
  - Navigation elements are clearly labelled.
  - Primary functionality is accessible through
    consistent navigation structures.
  - Navigation reflects the user's authorised roles
    and operational responsibilities.
  - Users can identify their current location within
    the application.
  - Users belonging to multiple agencies can identify
    their currently selected organisational environment.

### NFR-USA-003 - User Feedback and System Status

The system shall provide clear and timely feedback
regarding user actions, operation outcomes and
relevant system states.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Usability Objectives
- **Verification Criteria:**
  - Successful operations provide appropriate confirmation.
  - Failed operations provide understandable error messages.
  - Operations requiring additional processing time
    display an appropriate progress or loading indicator.
  - Empty application states provide meaningful
    information or guidance.
  - Error messages provide corrective guidance
    where applicable.

### NFR-USA-004 - Error Prevention and Recovery

The system shall minimise unintended user errors
and provide appropriate mechanisms for recovering
from unsuccessful or unintended operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Usability Objectives
- **Verification Criteria:**
  - Destructive and irreversible operations require
    explicit user confirmation.
  - Invalid input is identified before an operation
    is successfully completed.
  - Recoverable validation failures preserve valid
    non-sensitive user input.
  - Users can cancel incomplete operations without
    unintentionally modifying persisted records.
  - Consequences of significant operational actions
    are communicated before confirmation.

### NFR-USA-005 - User Task Completion and Learnability

The system shall enable representative users to learn
and complete core operational workflows with minimal
external assistance.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Usability Objectives
- **Verification Criteria:**
  - Usability testing includes at least five
    representative participants.
  - At least 80% of attempted core workflow tasks
    are completed successfully without assistance.
  - Participants provide an average System Usability
    Scale (SUS) score of at least 70.
  - Identified usability issues are documented
    and prioritised for resolution.

## 4.6 Reliability

### NFR-REL-001 - Transaction Atomicity

The system shall ensure that operations involving
multiple dependent data modifications are completed
atomically to prevent partially applied changes.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Successful transactions persist all required changes.
  - Failed transactions revert all associated changes.
  - Interrupted transactions do not leave partially
    persisted operational records.
  - Financial and tenancy operations preserve data
    consistency following transaction failures.

### NFR-REL-002 - Concurrent Operation Consistency

The system shall maintain consistent operational
and financial records when multiple users or
processes perform concurrent operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Concurrent operations do not result in lost updates.
  - Concurrent tenancy creation cannot produce
    conflicting tenancy periods.
  - Concurrent payment allocations cannot exceed
    available payment amounts or outstanding charges.
  - Conflicting operations are handled predictably.
  - Concurrent operations preserve applicable
    business rules and data integrity constraints.

### NFR-REL-003 - Duplicate Operation Prevention

The system shall prevent unintended duplicate
processing of operations resulting from repeated
requests, retries or interrupted communications.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Repeated submissions of the same financial
    operation do not create duplicate transactions.
  - Repeated rental charge generation does not
    create duplicate charges for the same obligation.
  - Retried operations do not produce unintended
    duplicate side effects.
  - Duplicate operation prevention remains effective
    during concurrent request processing.

### NFR-REL-004 - Graceful Failure Handling

The system shall handle unexpected operational
failures without compromising data integrity,
security or unrelated system functionality.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Unexpected failures produce controlled error responses.
  - Failed operations do not corrupt persisted records.
  - Failures affecting individual requests do not
    unnecessarily interrupt unrelated requests.
  - External service failures are handled without
    compromising core operational functionality.
  - Significant operational failures are recorded
    for subsequent investigation.

### NFR-REL-005 - Operation Outcome Consistency

The system shall accurately represent the outcomes
of operational requests and ensure that reported
outcomes correspond to persisted system states.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Operations are reported as successful only after
    required persistent changes have been completed.
  - Failed operations are not reported as successful.
  - Retrieved records accurately reflect committed
    operational changes.
  - Interrupted communications do not prevent users
    from subsequently determining the outcome of
    completed operations.

### NFR-REL-006 - System Restart Resilience

The system shall preserve committed operational
records and maintain consistent system states
following application service interruptions
and restarts.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Reliability Objectives
- **Verification Criteria:**
  - Committed operational records remain available
    following application service restarts.
  - Incomplete transactions do not leave inconsistent
    persistent records.
  - Application services can resume normal operation
    following a controlled restart.
  - Interrupted operations can be safely retried
    where applicable.
  - Application restarts do not cause unintended
    duplicate processing of completed operations.

### Reliability Verification Baseline

Reliability requirements shall be evaluated through
representative operational testing, concurrent
operation testing and controlled failure simulation.

Reliability verification shall include:

- Transaction failure and rollback testing.
- Concurrent data modification testing.
- Concurrent financial allocation testing.
- Conflicting tenancy creation testing.
- Duplicate request and operation retry testing.
- External service failure simulation.
- Interrupted communication testing.
- Application service restart testing.
- Post-failure data consistency verification.

Reliability testing shall verify that applicable
business rules and data integrity constraints remain
satisfied throughout normal operation, concurrent
processing and controlled failure conditions.

Detailed reliability testing procedures shall be
established in the system test plan.

## 4.7 Availability

### NFR-AVL-001 - System Availability

The system shall maintain a minimum monthly service
availability of 99.5%, excluding approved and
communicated planned maintenance periods.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Availability Objectives
- **Verification Criteria:**
  - Production service availability is monitored.
  - Monthly service availability is at least 99.5%,
    excluding approved planned maintenance periods.
  - Unplanned service interruptions are recorded.
  - Availability measurements are retained for
    operational review.

### NFR-AVL-002 - Planned Maintenance Management

The system shall support planned maintenance activities
while minimising disruption to users and operational
responsibilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Availability Objectives
- **Verification Criteria:**
  - Planned maintenance periods are documented.
  - Users are notified at least 24 hours before
    scheduled service interruptions.
  - Maintenance activities preserve committed
    operational records.
  - Normal system functionality is verified following
    maintenance completion.

### NFR-AVL-003 - Service Disruption Handling

The system shall detect and appropriately communicate
service disruptions to minimise uncertainty and
support operational recovery.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Availability Objectives
- **Verification Criteria:**
  - Core application service availability is monitored.
  - Service interruptions generate operational alerts.
  - Unavailable functionality provides an appropriate
    service disruption message where technically feasible.
  - Service interruption and restoration timestamps
    are recorded.
  - Normal service operation is verified following
    restoration.

### Availability Measurement Baseline

System availability shall be measured over monthly
reporting periods using production service monitoring.

Availability shall be calculated using the following
formula:

Availability (%) = ((Eligible Service Time - Unplanned
Downtime) / Eligible Service Time) × 100

Eligible service time shall represent the total duration
of the reporting period excluding approved and
communicated planned maintenance periods.

Unplanned downtime shall represent periods during which
core application functionality is unavailable to
authorised users.

Availability monitoring shall evaluate representative
application functionality and shall not rely solely on
network connectivity or application process availability.

Availability measurements, service interruptions and
planned maintenance periods shall be documented for
operational review.

Detailed availability monitoring procedures shall be
established in the system architecture and operational
documentation.

## 4.8 Scalability

### NFR-SCA-001 - Organisational Scalability

The system shall support growth in the number of
registered agencies and associated users without
requiring agency-specific application deployments
or fundamental architectural changes.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Scalability Objectives
- **Verification Criteria:**
  - Multiple agencies operate within a shared
    application environment.
  - Additional agencies can be registered without
    modifying application source code.
  - Organisational data isolation remains effective
    as the number of agencies increases.
  - Additional agency registration does not require
    interruption of existing agency operations.

### NFR-SCA-002 - Data Volume Scalability

The system shall accommodate increasing volumes of
operational and historical data while maintaining
applicable performance and data integrity requirements.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Scalability Objectives
- **Verification Criteria:**
  - Increasing volumes of property, tenancy, financial
    and maintenance records are supported.
  - Data retrieval remains bounded through appropriate
    retrieval mechanisms.
  - Performance requirements remain satisfied under
    the defined baseline workload.
  - Increased data volumes do not compromise
    organisational isolation or data integrity.
  - Performance degradation under increased data
    volumes is measured and documented.

### NFR-SCA-003 - Application Resource Scalability

The system shall support increases in application
processing capacity through the allocation of additional
computational resources without requiring fundamental
changes to application functionality.

- **Priority:** Should Have
- **Release:** MVP
- **Source:** Derived - System Scalability Objectives
- **Verification Criteria:**
  - Application services support increased allocation
    of computational resources.
  - Application architecture supports deployment
    across multiple application instances.
  - Multiple application instances preserve consistent
    authentication and operational behaviour.
  - Increased processing capacity does not compromise
    data integrity or organisational isolation.

### NFR-SCA-004 - Workload Scalability

The system shall accommodate increasing concurrent
workloads through appropriate resource scaling while
maintaining applicable performance and reliability
requirements.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** Derived - System Scalability Objectives
- **Verification Criteria:**
  - Scalability testing evaluates workloads of at
    least twice the initial performance baseline.
  - Increased workloads include representative
    operations across multiple agencies.
  - Performance requirements can be maintained
    through appropriate resource scaling.
  - Concurrent operations preserve applicable
    reliability and data integrity requirements.
  - Resource utilisation and scalability limitations
    are measured and documented.

### Scalability Verification Baseline

Scalability requirements shall be evaluated using
incrementally increasing workloads and operational
datasets derived from the Performance Verification
Baseline established in Section 4.1.

Scalability testing shall evaluate the effects of
increasing:

- Registered agencies.
- Registered user accounts.
- Concurrently active users.
- Managed properties and rental units.
- Current and historical tenancy records.
- Financial transaction records.
- Maintenance records.
- Application processing demands.

Initial scalability testing shall evaluate workloads
at one and two times the defined performance baseline.

Testing shall document application response times,
request throughput, resource utilisation, request
failure rates and identified scalability limitations.

Detailed scalability testing procedures shall be
established in the system test plan.

## 4.9 Maintainability

### NFR-MNT-001 - Architectural Modularity

The system shall maintain a modular application
architecture that separates distinct business domains
and technical responsibilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Maintainability Objectives
- **Verification Criteria:**
  - Application components have clearly defined
    responsibilities.
  - Business logic is separated from presentation
    and infrastructure concerns.
  - Dependencies between application components
    are explicitly defined.
  - Circular dependencies between application
    modules are prevented.
  - Application structure conforms to the documented
    system architecture.

### NFR-MNT-002 - Source Code Quality

The system shall maintain a consistent, readable
and maintainable source codebase in accordance
with documented development standards.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Maintainability Objectives
- **Verification Criteria:**
  - Source code conforms to documented coding standards.
  - Consistent naming and formatting conventions
    are applied.
  - Automated formatting and static analysis
    checks are performed.
  - No unresolved violations of mandatory code
    quality rules remain before release.
  - Non-obvious business logic and implementation
    decisions are appropriately documented.

### NFR-MNT-003 - Technical Documentation

The system shall maintain accurate technical
documentation sufficient to support development,
deployment, operation and future maintenance.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Maintainability Objectives
- **Verification Criteria:**
  - System architecture and major design decisions
    are documented.
  - Database structures and relationships are documented.
  - Application interfaces are documented.
  - Development environment setup and deployment
    procedures are documented.
  - Documentation is updated when corresponding
    system functionality or architecture changes.

### NFR-MNT-004 - Dependency Maintainability

The system shall manage external software dependencies
in a controlled and reproducible manner to support
ongoing maintenance and compatibility.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Maintainability Objectives
- **Verification Criteria:**
  - External software dependencies are explicitly declared.
  - Dependency versions are recorded and reproducible.
  - Dependency changes are recorded through
    version control.
  - Dependency updates are evaluated for compatibility
    before production deployment.
  - Unused dependencies are removed.

### NFR-MNT-005 - System Extensibility

The system shall support the introduction of additional
business functionality and modifications to existing
functionality without requiring unnecessary changes
to unrelated application components.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Maintainability Objectives
- **Verification Criteria:**
  - Business rules are maintained within their
    designated application components.
  - Shared functionality is reusable across
    applicable application components.
  - Representative functionality extensions can be
    implemented without modifying unrelated
    business domains.
  - Changes preserve existing documented application
    interfaces or follow documented compatibility
    and migration procedures.
  - Existing regression tests remain successful
    following representative functionality extensions.

## 4.10 Testability

### NFR-TST-001 - Automated Testing

The system shall support automated testing of
application functionality, business rules and
interactions between application components.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Testability Objectives
- **Verification Criteria:**
  - Unit tests verify individual application components
    and business rules.
  - Integration tests verify interactions between
    application components and persistent data storage.
  - API tests verify application interface behaviour.
  - End-to-end tests verify representative core
    user workflows.
  - Automated tests can be executed without
    manual intervention.

### NFR-TST-002 - Test Coverage

The system shall maintain sufficient automated test
coverage to verify critical application functionality
and minimise the risk of undetected regressions.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Testability Objectives
- **Verification Criteria:**
  - Application source code achieves at least 80%
    automated statement coverage.
  - Critical business rules have corresponding
    automated test cases.
  - Financial calculations and transaction processing
    are tested against valid, invalid and boundary cases.
  - Authentication, authorisation and organisational
    isolation are comprehensively tested.
  - Test coverage measurements are generated and
    reviewed before production releases.

### NFR-TST-003 - Test Environment Reproducibility

The system shall support isolated and reproducible
testing environments that enable consistent
verification of application behaviour.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Testability Objectives
- **Verification Criteria:**
  - Testing environments can be established using
    documented procedures.
  - Automated tests utilise isolated non-production
    data and resources.
  - Representative test datasets can be generated
    reproducibly.
  - Test cases do not depend on execution order
    unless explicitly required and documented.
  - External service dependencies can be controlled
    or simulated where appropriate.

### NFR-TST-004 - Automated Regression Verification

The system shall support automated regression
verification throughout the development and
release lifecycle.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Testability Objectives
- **Verification Criteria:**
  - Applicable automated tests are executed when
    changes are proposed for integration.
  - Failed mandatory tests prevent affected changes
    from being integrated into the main branch.
  - Identified defects receive corresponding
    regression tests where applicable.
  - All mandatory automated tests pass before
    production releases.
  - Test execution results are recorded and
    accessible for review.

### NFR-TST-005 - Requirement Verification Traceability

The system shall maintain traceability between
documented system requirements and their
corresponding verification activities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Testability Objectives
- **Verification Criteria:**
  - Each system requirement has an identified
    verification method.
  - Test cases reference applicable requirement
    identifiers.
  - Verification activities cover all Must Have
    requirements assigned to the intended release.
  - Verification outcomes are documented.
  - Unverified or failed requirements are identifiable
    before release approval.

## 4.11 Compatibility

### NFR-COM-001 - Web Browser Compatibility

The system shall operate consistently across
supported modern web browsers without requiring
browser-specific extensions or additional software.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Compatibility Objectives
- **Verification Criteria:**
  - The system supports Google Chrome, Mozilla Firefox,
    Microsoft Edge and Apple Safari.
  - The current and previous major stable versions
    of supported browsers are supported at release.
  - Core user workflows operate correctly across
    supported browsers.
  - Browser-specific differences do not prevent
    access to core functionality.
  - Supported browser requirements are documented.

### NFR-COM-002 - Device and Display Compatibility

The system shall provide responsive web-based user
interfaces that accommodate supported device types,
screen sizes and display resolutions.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Compatibility Objectives
- **Verification Criteria:**
  - User interfaces support desktop, laptop, tablet
    and mobile devices.
  - User interfaces accommodate viewport widths
    ranging from 320 to 1920 CSS pixels.
  - Core functionality remains accessible across
    supported viewport sizes.
  - Interface elements adapt appropriately to
    available display dimensions.
  - Touch-based and pointer-based interactions
    are supported where applicable.

### NFR-COM-003 - Application Interface Compatibility

The system shall maintain consistent and documented
application interfaces to support communication
between application components and authorised clients.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Compatibility Objectives
- **Verification Criteria:**
  - Application interfaces conform to their
    documented specifications.
  - Supported request and response formats are
    consistently implemented.
  - Interface changes preserve compatibility with
    supported clients or follow documented versioning
    and migration procedures.
  - Breaking interface changes are identified
    and documented before release.
  - Automated interface tests verify conformance
    with documented interface contracts.

### NFR-COM-004 - Operating Environment Compatibility

The system shall operate consistently within its
documented and supported development, testing
and production environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Compatibility Objectives
- **Verification Criteria:**
  - Supported runtime environments and software
    dependencies are documented.
  - Application functionality operates correctly
    within supported environments.
  - Environment-specific configuration does not
    require modifications to application source code.
  - Environment and dependency incompatibilities
    are identified before production deployment.
  - Automated verification is performed within
    a representative production-like environment.

## 4.12 Observability

### NFR-OBS-001 - Structured Application Logging

The system shall generate structured application logs
that provide sufficient information to investigate
operational behaviour, failures and significant
application events.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Observability Objectives
- **Verification Criteria:**
  - Application logs follow a consistent structured format.
  - Log records include timestamps, severity levels
    and relevant application context.
  - Significant operational events and failures
    are recorded.
  - Logging supports configurable severity levels.
  - Sensitive information is excluded or appropriately
    redacted from application logs.

### NFR-OBS-002 - Request Correlation

The system shall support correlation of application
requests and associated operational events to facilitate
investigation of system behaviour and failures.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Observability Objectives
- **Verification Criteria:**
  - Incoming application requests are associated with
    unique request identifiers.
  - Related application log records contain the
    corresponding request identifier.
  - Request identifiers are propagated across applicable
    application components.
  - Individual request processing can be reconstructed
    from associated operational records.
  - Request correlation does not expose sensitive
    information.

### NFR-OBS-003 - Operational Metrics

The system shall collect operational metrics sufficient
to evaluate application performance, resource utilisation
and workload characteristics.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Observability Objectives
- **Verification Criteria:**
  - Application request throughput is measurable.
  - Application response time distributions are measurable.
  - Request failure rates are measurable.
  - Application resource utilisation is measurable.
  - Operational metrics are accessible to authorised
    operational personnel.
  - Metrics do not expose sensitive personal or
    organisational information.

### NFR-OBS-004 - Error Monitoring and Alerting

The system shall support detection, recording and
notification of significant application errors
and operational failures.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Observability Objectives
- **Verification Criteria:**
  - Unhandled application exceptions are recorded.
  - Error records contain sufficient diagnostic context
    to support investigation.
  - Critical operational failures generate alerts.
  - Alert conditions and severity levels are documented.
  - Error monitoring information is restricted to
    authorised operational personnel.
  - Sensitive diagnostic information is not exposed
    to unauthorised users.

### NFR-OBS-005 - System Health Monitoring

The system shall expose appropriate health information
to support monitoring of application services and
critical operational dependencies.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Observability Objectives
- **Verification Criteria:**
  - Application service health can be determined.
  - Critical dependency availability can be evaluated.
  - Health monitoring distinguishes between operational
    and degraded service states.
  - Simulated critical dependency failures produce
    appropriate health status changes.
  - Health information does not disclose sensitive
    configuration or implementation details.

## 4.13 Backup and Recovery

### NFR-BKR-001 - Automated Data Backups

The system shall perform automated backups of
persistent operational data and other information
necessary for system recovery.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Backup and Recovery Objectives
- **Verification Criteria:**
  - Automated backups are performed at least once
    every 24 hours.
  - Backups include persistent database records,
    uploaded documents and other required recovery data.
  - Backup execution outcomes are recorded.
  - Failed backup operations generate operational alerts.
  - Backup completeness and integrity are verified.

### NFR-BKR-002 - Backup Storage and Protection

The system shall store and protect backup data against
unauthorised access, modification, deletion and
infrastructure failures.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Backup and Recovery Objectives
- **Verification Criteria:**
  - Backups are encrypted during transmission
    and storage.
  - Backup access is restricted to authorised
    operational personnel.
  - Backup copies are maintained independently
    of primary production storage.
  - Daily backups are retained for at least 30 days,
    subject to applicable data retention obligations.
  - Expired backups are securely disposed of in
    accordance with documented retention policies.

### NFR-BKR-003 - Recovery Point Objective

The system shall support recovery of persistent
operational data with a maximum acceptable data
loss period of 24 hours following a recoverable
data loss incident.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Backup and Recovery Objectives
- **Verification Criteria:**
  - Recoverable backup data is no more than
    24 hours old during normal operation.
  - Recovery testing verifies that the defined
    Recovery Point Objective is achievable.
  - Backup failures that threaten the Recovery
    Point Objective generate operational alerts.
  - Actual data loss during recovery testing
    is measured and documented.

### NFR-BKR-004 - Recovery Time Objective

The system shall support restoration of core
application functionality within four hours
following a recoverable service or data loss incident.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Backup and Recovery Objectives
- **Verification Criteria:**
  - System recovery procedures are documented.
  - Required application services and persistent
    operational data can be restored.
  - Recovery testing demonstrates restoration of
    core functionality within four hours.
  - Recovery duration is measured from incident
    occurrence to verified service restoration.
  - Restored functionality satisfies applicable
    security and data integrity requirements.

### NFR-BKR-005 - Backup Restoration Verification

The system shall support periodic verification
of backup restoration procedures to ensure
that backed-up information remains recoverable
and operationally consistent.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Backup and Recovery Objectives
- **Verification Criteria:**
  - Backup restoration is tested before the initial
    production release.
  - Backup restoration testing is performed at least
    once every three months during production operation.
  - Restoration testing is conducted within an
    isolated and controlled environment.
  - Restored records satisfy applicable data
    integrity constraints.
  - Restored financial records and balances
    reconcile with the recovered transaction history.
  - Organisational data isolation and access
    permissions remain effective following restoration.
  - Restoration outcomes and identified deficiencies
    are documented.

### Backup and Recovery Verification Baseline

Backup and recovery requirements shall be evaluated
through automated backup verification, controlled
restoration testing and simulated recovery scenarios.

Recovery verification shall include:

- Automated backup execution testing.
- Backup completeness and integrity verification.
- Backup access control verification.
- Backup retention and disposal verification.
- Database restoration testing.
- Uploaded document restoration testing.
- Application service restoration testing.
- Recovery Point Objective measurement.
- Recovery Time Objective measurement.
- Post-restoration data integrity verification.
- Post-restoration financial reconciliation.
- Post-restoration organisational isolation testing.

Recovery testing shall utilise representative
operational datasets and documented infrastructure
configurations.

Recovery activities shall be conducted within
isolated environments where appropriate to prevent
unintended disruption to production operations.

Detailed backup, restoration and disaster recovery
procedures shall be established in the system
test plan and operational documentation.
