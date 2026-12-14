# 6. Technical Requirements

[System Requirements](README.md)

This section defines the technical requirements
and technological constraints governing the
implementation, deployment, integration and
operation of EstateCore.

Technical requirements establish the application
technologies, database capabilities, interface
standards, infrastructure requirements and
deployment environments necessary to support
the system.

These requirements shall support the functional,
non-functional and data requirements established
in Sections 3, 4 and 5.

Technical requirements establish mandatory
technological constraints without prescribing
detailed implementation decisions that are
addressed within subsequent system architecture,
database design and security design documentation.

Technical requirements are documented in accordance
with the requirement conventions established
in Section 2.

## 6.1 Application Requirements

### TR-APP-001 - Backend Programming Language

The system shall use Python as the primary programming
language for backend application development.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - Backend application logic is implemented in Python.
  - A supported Python version is used.
  - Python runtime requirements are explicitly documented.
  - Backend application dependencies are compatible
    with the selected Python version.
  - The application executes successfully within
    the documented Python runtime environment.

### TR-APP-002 - Backend Application Framework

The system shall use Django as the primary backend
application framework to support application logic,
data persistence, authentication and administrative
capabilities.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - The backend application is implemented using Django.
  - A supported Django version is used.
  - Persistent domain entities are managed through
    Django's object-relational mapping capabilities
    where appropriate.
  - Application functionality is organised into
    clearly defined Django applications and modules.
  - Django configuration supports the applicable
    security and operational requirements.
  - The backend application executes successfully
    within the documented runtime environment.

### TR-APP-003 - REST API Framework

The system shall use Django REST Framework to
implement REST-based application interfaces
for authorised client applications.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - REST API functionality is implemented using
    Django REST Framework.
  - A supported Django REST Framework version is used.
  - API request and response representations are
    managed through appropriate serialisation
    mechanisms.
  - API authentication and authorisation integrate
    with the system's access control mechanisms.
  - API request validation supports applicable
    data validation and business rule requirements.
  - API functionality satisfies the interface
    requirements established in Section 6.3.

### TR-APP-004 - Frontend Application Technologies

The system shall provide a web-based frontend
application implemented using React and TypeScript
to support interaction with EstateCore's
application functionality.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - The frontend application is implemented using React.
  - Frontend application logic is implemented
    primarily using TypeScript.
  - User interfaces are implemented using reusable
    components where appropriate.
  - The frontend communicates with the backend
    through documented application interfaces.
  - Authoritative business rules and access control
    remain enforced by the backend application.
  - The frontend satisfies applicable accessibility,
    usability and compatibility requirements.
  - Frontend runtime and dependency requirements
    are explicitly documented.
  
## 6.2 Database Requirements

### TR-DBS-001 - Relational Database Management System

The system shall use PostgreSQL as its primary
relational database management system for the
persistent storage of structured operational,
financial and administrative information.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - Structured application data is persistently
    stored within PostgreSQL.
  - A supported PostgreSQL version is used.
  - PostgreSQL is compatible with the selected
    Django version and database dependencies.
  - The database supports applicable relational
    data modelling requirements.
  - The database supports applicable monetary
    and temporal data representation requirements.
  - Database configuration supports applicable
    security, performance and reliability requirements.
  - Database runtime and connection requirements
    are explicitly documented.

### TR-DBS-002 - Database Constraints and Transaction Support

The system shall utilise PostgreSQL's constraint
enforcement and transactional capabilities to
preserve data integrity and consistency.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - Primary key constraints enforce entity integrity.
  - Foreign key constraints enforce applicable
    referential integrity requirements.
  - Unique constraints enforce applicable
    data uniqueness requirements.
  - Check constraints enforce applicable
    attribute and domain constraints where feasible.
  - Database transactions support atomic execution
    of related data modification operations.
  - Database concurrency control mechanisms
    support applicable consistency requirements.
  - Critical data integrity constraints are enforced
    at the database level where technically feasible.
  - Failed transactions do not leave partially
    committed or inconsistent data.

### TR-DBS-003 - Database Schema Migration Management

The system shall use Django's database migration
mechanisms to manage database schema creation,
modification and evolution in a controlled and
reproducible manner.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Technology Objectives
- **Verification Criteria:**
  - Database schema changes are represented
    through version-controlled migration files.
  - A new database can be initialised by applying
    the required migration sequence.
  - Existing databases can be migrated to
    supported subsequent schema versions.
  - Migration operations preserve existing data
    unless explicitly authorised changes require
    data modification or removal.
  - Schema and data migrations are verified
    within a non-production environment before
    production deployment.
  - Migration failures are identifiable and
    recoverable through documented procedures.
  - Destructive or irreversible migrations have
    documented recovery procedures.
  - The deployed database schema remains consistent
    with the applicable application version.
  
## 6.3 Interface Requirements

### TR-IFC-001 - REST API Interface

The system shall expose a REST-based application
programming interface to support communication
between the backend and authorised client applications.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Interface Objectives
- **Verification Criteria:**
  - API resources are exposed through documented
    resource-oriented endpoints.
  - HTTP methods are used according to their
    defined semantics.
  - HTTP status codes accurately represent
    operation outcomes.
  - API requests contain the information necessary
    for their independent processing.
  - Protected endpoints enforce applicable
    authentication and authorisation requirements.
  - Collection endpoints support pagination,
    filtering and ordering where applicable.
  - API conventions are consistently applied
    across functional domains.

### TR-IFC-002 - Request and Response Representation

The system shall use standardised request and
response representations to ensure consistent
communication between application components.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Interface Objectives
- **Verification Criteria:**
  - Structured API requests and responses use JSON
    as their primary data representation format.
  - Request and response content types accurately
    identify their corresponding representations.
  - File uploads and downloads use appropriate
    HTTP content types and transfer mechanisms.
  - Date, time and monetary values follow documented
    representation conventions.
  - API error responses follow a consistent
    documented structure.
  - Unsupported or malformed request
    representations are rejected.
  - Response representations do not disclose
    unauthorised or unnecessary information.

### TR-IFC-003 - API Documentation

The system shall maintain a machine-readable
API specification using the OpenAPI standard
to document supported application interfaces.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Interface Objectives
- **Verification Criteria:**
  - A valid OpenAPI specification is maintained
    for the supported REST API.
  - Supported endpoints and HTTP methods are
    documented.
  - Request parameters, request bodies and
    response schemas are documented.
  - Authentication and security requirements
    are documented for applicable endpoints.
  - Supported response status codes and error
    representations are documented.
  - API documentation remains consistent with
    implemented application interfaces.
  - API documentation is accessible to
    authorised developers.

### TR-IFC-004 - API Version Management

The system shall support controlled versioning
and evolution of application interfaces to
maintain predictable integration behaviour.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Interface Objectives
- **Verification Criteria:**
  - The API versioning strategy is explicitly
    documented.
  - Supported API versions are identifiable
    by client applications.
  - Breaking interface changes are introduced
    through a controlled versioning process.
  - Backward-compatible changes preserve
    existing documented interface behaviour.
  - Deprecated interfaces are identified
    within applicable API documentation.
  - Unsupported API versions produce
    documented error responses.
  - Interface compatibility is verified
    through applicable automated tests.

## 6.4 Infrastructure Requirements

### TR-INF-001 - Application Containerisation

The system shall support containerised execution
using Docker to provide consistent and reproducible
application runtime environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Infrastructure Objectives
- **Verification Criteria:**
  - Application container images can be built
    using documented container definitions.
  - Application runtime dependencies are included
    within their applicable container environments.
  - Container definitions are maintained within
    version control.
  - Application containers can be initialised
    using documented procedures.
  - Required application services can communicate
    within the containerised environment.
  - Containerised execution satisfies applicable
    security and operational requirements.
  - Application containers can be recreated without
    unintended loss of persistent information.

### TR-INF-002 - Environment Configuration Management

The system shall support externalised and
environment-specific configuration to enable
consistent application execution across development,
testing and production environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Infrastructure Objectives
- **Verification Criteria:**
  - Environment-specific configuration is separated
    from application source code.
  - Application behaviour can be configured without
    modifying application source code.
  - Required configuration parameters are documented.
  - Missing or invalid mandatory configuration
    values are detected during application
    initialisation or before their required use.
  - Sensitive configuration values are managed
    according to applicable security requirements.
  - Development, testing and production environments
    support independent configuration.
  - Production configuration prevents unintended
    exposure of development-specific functionality.

### TR-INF-003 - Persistent Infrastructure Resources

The system shall utilise persistent infrastructure
resources to preserve application data independently
of application runtime instances.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Infrastructure Objectives
- **Verification Criteria:**
  - Database information is stored independently
    of ephemeral application runtime instances.
  - Uploaded documents and files, where supported,
    are stored using persistent storage resources.
  - Application restarts and container replacement
    do not cause unintended persistent data loss.
  - Persistent infrastructure resources are
    accessible only to authorised application
    components and administrative operations.
  - Persistent storage resources support applicable
    backup and recovery requirements.
  - Infrastructure storage requirements and
    dependencies are explicitly documented.
  - Persistent resource failures can be identified
    through applicable monitoring mechanisms.

## 6.5 Deployment Requirements

### TR-DEP-001 - Continuous Integration

The system shall utilise GitHub Actions to support
continuous integration and automated verification
of application source code changes.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Deployment Objectives
- **Verification Criteria:**
  - Continuous integration workflows are maintained
    within version control.
  - Automated verification workflows execute
    following applicable repository events.
  - Workflows execute applicable automated tests,
    code quality checks and build verification.
  - Failed mandatory verification checks prevent
    changes from being merged into protected branches.
  - Workflow execution results are available
    for developer review.
  - Sensitive workflow configuration is managed
    according to applicable security requirements.

### TR-DEP-002 - Automated Deployment

The system shall support automated and reproducible
deployment of verified application versions
to designated application environments.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Deployment Objectives
- **Verification Criteria:**
  - Deployment workflows and scripts are maintained
    within version control.
  - Application deployment artefacts are associated
    with identifiable source code versions.
  - Deployment operations utilise verified
    application artefacts.
  - Required database migrations are applied
    through controlled deployment procedures.
  - Deployment operations utilise the applicable
    environment-specific configuration.
  - Deployment outcomes are recorded and available
    for authorised review.
  - Failed deployment operations are identifiable
    and subject to documented recovery procedures.

### TR-DEP-003 - Deployment Environment Separation

The system shall maintain separate development,
testing and production environments to support
controlled application development, verification
and release operations.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Deployment Objectives
- **Verification Criteria:**
  - Development, testing and production environments
    are logically separated.
  - Application environments utilise independent
    configuration and credentials.
  - Non-production operations do not unintentionally
    modify production information.
  - Production information is not utilised within
    non-production environments unless appropriately
    authorised and protected.
  - Application versions are verified within
    a non-production environment before release.
  - Production deployment operations are restricted
    to appropriately authorised processes and users.

### TR-DEP-004 - Deployment Verification and Recovery

The system shall support post-deployment verification
and controlled recovery from unsuccessful application
releases.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System Deployment Objectives
- **Verification Criteria:**
  - Deployed application versions are identifiable.
  - Post-deployment verification confirms application
    health and availability of critical functionality.
  - Unsuccessful deployments are detected and recorded.
  - Previously verified application artefacts
    remain available for applicable recovery operations.
  - Documented procedures support application
    rollback or corrective deployment.
  - Recovery procedures account for database schema
    compatibility and migration-related constraints.
  - Deployment recovery preserves applicable
    data integrity and security requirements.
  - Successful recovery is confirmed through
    applicable post-recovery verification.

## 6.6 External Service Requirements

### TR-EXT-001 - Email Delivery Service

The system shall support integration with an
email delivery service to facilitate essential
account-related and operational communications.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System External Service Objectives
- **Verification Criteria:**
  - The system supports email delivery for
    applicable account recovery operations.
  - The system supports email delivery for
    applicable agency staff invitation operations.
  - Email delivery configuration is managed
    independently of application source code.
  - Email service credentials are protected
    according to applicable security requirements.
  - Email delivery failures are identifiable
    through applicable monitoring mechanisms.
  - Email delivery can be simulated within
    non-production environments.
  - Email communications do not unnecessarily
    disclose sensitive information.

### TR-EXT-002 - External Service Integration Management

The system shall manage external service integrations
through documented and appropriately isolated
application interfaces to maintain security,
reliability and maintainability.

- **Priority:** Must Have
- **Release:** MVP
- **Source:** Derived - System External Service Objectives
- **Verification Criteria:**
  - External service dependencies and their
    operational purposes are documented.
  - External service integration logic is separated
    from unrelated domain functionality.
  - External service credentials and configuration
    are managed securely.
  - Communication with external services satisfies
    applicable secure transmission requirements.
  - External service requests use documented
    timeout and failure handling mechanisms.
  - Retry operations do not cause unintended
    duplicate business operations.
  - External service failures do not compromise
    persistent data integrity.
  - External service interactions can be simulated
    or substituted within automated test environments.
  - Information disclosed to external services
    is limited to authorised operational purposes.

### TR-EXT-003 - Stripe Payment Service Integration

The system shall support integration with Stripe
to facilitate electronic rental payment processing
and associated financial transaction management.

- **Priority:** Should Have
- **Release:** Post-MVP
- **Source:** Derived - System External Service Objectives
- **Verification Criteria:**
  - Electronic rental payments can be initiated
    through Stripe.
  - Payment amounts and currencies are determined
    and validated by the backend application.
  - Stripe payment transactions are associated
    with their corresponding internal financial
    records and organisational environments.
  - Payment outcomes are verified through trusted
    server-side communication mechanisms.
  - Incoming Stripe webhook signatures are verified
    before payment events are processed.
  - Payment initiation and webhook processing
    support applicable idempotency requirements.
  - Duplicate payment notifications do not result
    in duplicate financial transactions.
  - Successful, failed, pending and cancelled
    payment outcomes are handled appropriately.
  - Stripe API credentials and webhook secrets
    are managed securely.
  - Sensitive payment card information is not
    directly stored by EstateCore.
  - Stripe payment transactions can be reconciled
    against corresponding internal financial records.
  - Payment integration supports Stripe's testing
    environment without processing real funds.
