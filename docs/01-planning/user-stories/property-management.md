# EP-PRP - Property and Portfolio Management

[User Stories](README.md) | [User Roles and Personas](personas.md) | [Functional Requirements](../requirements/functional/property-management.md)

## 1. Epic Overview

### 1.1 Description

The Property and Portfolio Management epic establishes the
capabilities required for real estate agencies to register,
organise and manage residential rental portfolios within
EstateCore.

This epic encompasses property lifecycle management, rental
unit management, portfolio retrieval, property ownership,
property manager assignments, property documentation,
condition tracking and occupancy monitoring.

### 1.2 Business Objectives

- Centralise residential property and rental unit information.
- Enable effective management of residential rental portfolios.
- Support properties containing multiple rental units.
- Establish and maintain property ownership relationships.
- Enable assignment of property management responsibilities.
- Maintain accurate property documentation and condition records.
- Provide visibility into property and rental unit occupancy.
- Preserve historical property information.
- Establish the property-related foundation for subsequent
  operational capabilities.

### 1.3 Associated Personas

| Persona Identifier | Persona              | Relationship                                                                             |
|--------------------|----------------------|------------------------------------------------------------------------------------------|
| PER-AGY            | Agency Administrator | Oversees agency portfolios and property manager assignments.                             |
| PER-MGR            | Property Manager     | Primary operational persona responsible for managing properties and rental units.        |
| PER-OWN            | Property Owner       | Requires visibility into authorised ownership-associated property information.           |
| PER-TEN            | Tenant               | Benefits from accurate information relating to their associated rental unit.             |
| PER-CON            | Contractor           | Benefits from accurate property information relevant to assigned maintenance activities. |

### 1.4 Business Value

This epic provides agencies with a centralised and structured
representation of their residential rental portfolios.

The associated capabilities improve property information
accuracy, operational visibility, management accountability
and coordination between relevant stakeholders.

Property and rental unit records establish the foundation
for tenancy management, financial management, maintenance
management, inspections and reporting.

### 1.5 Scope

The scope of this epic includes:

- Residential property registration.
- Property information retrieval and modification.
- Property archival.
- Rental unit creation and management.
- Property portfolio retrieval, searching and filtering.
- Property ownership association management.
- Property manager assignment and reassignment.
- Property documentation management.
- Property and rental unit condition tracking.
- Property and rental unit occupancy tracking.

### 1.6 Requirement References

- FR-PRP-001 - Property Registration.
- FR-PRP-002 - Property Information Management.
- FR-PRP-003 - Property Archival.
- FR-PRP-004 - Rental Unit Management.
- FR-PRP-005 - Property Portfolio Management.
- FR-PRP-006 - Property Ownership Management.
- FR-PRP-007 - Property Manager Assignment.
- FR-PRP-008 - Property Documentation Management.
- FR-PRP-009 - Property Condition Tracking.
- FR-PRP-010 - Property Occupancy Tracking.

### 1.7 Dependencies

- US-AGY-001 - Register an Agency.
- US-AGY-007 - Manage Agency Staff Roles.
- US-AGY-009 - Maintain Independent Agency Data.
- US-IAM-001 - Register a User Account.
- US-IAM-002 - Authenticate a User Account.
- US-IAM-007 - Access Role-Authorised Functionality.
- US-IAM-008 - Manage Stakeholder Associations.
- US-IAM-009 - Access Authorised Resources.

Property archival and occupancy tracking shall be developed
in coordination with the Tenancy Management epic.

Foundational property and rental unit management shall not
depend on the prior completion of tenancy functionality.

### 1.8 Release Coverage

- **Priority:** Must Have
- **Release:** MVP

## 2. Feature Catalogue

| Feature Identifier | Feature                                    | Priority  | Release |
|--------------------|--------------------------------------------|-----------|---------|
| FT-PRP-001         | Property Lifecycle Management              | Must Have | MVP     |
| FT-PRP-002         | Rental Unit Management                     | Must Have | MVP     |
| FT-PRP-003         | Portfolio Management                       | Must Have | MVP     |
| FT-PRP-004         | Ownership and Manager Assignment           | Must Have | MVP     |
| FT-PRP-005         | Property Documentation and Status Tracking | Must Have | MVP     |

## 3. Features and User Stories

### 3.1 FT-PRP-001 - Property Lifecycle Management

#### Feature Description

Enables authorised agency staff to register residential
properties, maintain property information and archive
properties that are no longer under active agency management.

#### Feature Attributes

- **Parent Epic:** EP-PRP
- **Associated Personas:** PER-AGY, PER-MGR
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-001
  - FR-PRP-002
  - FR-PRP-003
- **Dependencies:**
  - US-AGY-001
  - US-AGY-009
  - US-IAM-007
  - US-IAM-009

#### Business Value

Provides agencies with accurate and maintainable property
records throughout the property management lifecycle while
preserving historical operational information.

#### Associated User Stories

| Identifier | User Story                  | Priority  | Release |
|------------|-----------------------------|-----------|---------|
| US-PRP-001 | Register a Property         | Must Have | MVP     |
| US-PRP-002 | Manage Property Information | Must Have | MVP     |
| US-PRP-003 | Archive a Property          | Must Have | MVP     |

#### US-PRP-001 - Register a Property

**User Story**

As a property manager,
I want to register a residential property within my agency's
portfolio,
so that the property can be managed through EstateCore.

**Attributes**

- **Parent Epic:** EP-PRP
- **Parent Feature:** FT-PRP-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-001
  - FR-AGY-009
  - FR-IAM-007
- **Dependencies:**
  - US-AGY-001
  - US-IAM-007
  - US-AGY-009

**Acceptance Criteria**

**Scenario 1: Successful property registration**

- **Given** an authorised agency staff member.
- **When** the staff member submits valid property registration
  information.
- **Then** a new residential property record is created.
- **And** the property is associated with the relevant agency.
- **And** the property becomes available to authorised users
  within that agency.

**Scenario 2: Invalid property registration**

- **Given** an authorised agency staff member.
- **When** the staff member submits incomplete or invalid
  property registration information.
- **Then** the registration is rejected.
- **And** appropriate validation feedback is provided.
- **And** no property record is created.

**Scenario 3: Unauthorised property registration**

- **Given** a user without property registration permissions.
- **When** the user attempts to register a property.
- **Then** the operation is rejected.
- **And** no property record is created.

**Scenario 4: Cross-agency property registration**

- **Given** a staff member authorised to register properties
  within one agency.
- **When** the staff member attempts to register a property
  within an unauthorised agency.
- **Then** the operation is rejected.
- **And** no property record is created within the
  unauthorised agency.

#### US-PRP-002 - Manage Property Information

**User Story**

As a property manager,
I want to view and update information relating to properties
within my authorised portfolio,
so that property records remain accurate and current.

**Attributes**

- **Parent Epic:** EP-PRP
- **Parent Feature:** FT-PRP-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-002
  - FR-IAM-009
- **Dependencies:**
  - US-PRP-001
  - US-IAM-009

**Acceptance Criteria**

**Scenario 1: Retrieve property information**

- **Given** an existing property within the user's authorised
  portfolio.
- **When** the user retrieves the property information.
- **Then** the existing property information permitted by
  the user's access scope is displayed.

**Scenario 2: Update property information**

- **Given** an authorised agency staff member and an existing
  property.
- **When** the staff member submits valid changes to permitted
  property attributes.
- **Then** the changes are persisted.
- **And** subsequent retrieval reflects the updated property
  information.

**Scenario 3: Invalid property information**

- **Given** an authorised agency staff member.
- **When** the staff member submits invalid property information.
- **Then** the changes are rejected.
- **And** appropriate validation feedback is provided.
- **And** the existing property information remains unchanged.

**Scenario 4: Unauthorised property modification**

- **Given** a user without modification permissions for a
  particular property.
- **When** the user attempts to modify that property.
- **Then** the operation is rejected.
- **And** the existing property information remains unchanged.

**Scenario 5: Unauthorised property retrieval**

- **Given** a user without access to a particular property.
- **When** the user attempts to retrieve the property information.
- **Then** access is denied.
- **And** protected property information is not disclosed.

#### US-PRP-003 - Archive a Property

**User Story**

As a property manager,
I want to archive properties that are no longer under active
agency management,
so that my active portfolio remains accurate while historical
property information is preserved.

**Attributes**

- **Parent Epic:** EP-PRP
- **Parent Feature:** FT-PRP-001
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-003
  - DR-RET-002
  - DR-ARC-001
- **Dependencies:**
  - US-PRP-001
  - US-IAM-009
  - Applicable tenancy lifecycle functionality.

**Acceptance Criteria**

**Scenario 1: Successful property archival**

- **Given** an authorised agency staff member and an eligible
  property without active tenancies.
- **When** the staff member archives the property.
- **Then** the property is marked as archived.
- **And** the property is excluded from active portfolio
  results.

**Scenario 2: Property with active tenancies**

- **Given** a property containing a rental unit with an active
  tenancy.
- **When** an authorised staff member attempts to archive
  the property.
- **Then** the archival operation is rejected.
- **And** the property remains active.
- **And** the existing tenancy remains unaffected.

**Scenario 3: Historical property information**

- **Given** an archived property containing historical
  operational information.
- **When** an authorised user retrieves the archived property.
- **Then** the retained historical property information
  remains accessible.

**Scenario 4: Unauthorised property archival**

- **Given** a user without property archival permissions.
- **When** the user attempts to archive a property.
- **Then** the operation is rejected.
- **And** the property's existing status remains unchanged.

**Scenario 5: Concurrent archival and tenancy activation**

- **Given** an eligible property for which archival and tenancy
  activation operations are attempted concurrently.
- **When** the operations are processed.
- **Then** the resulting system state does not contain an
  archived property with an active tenancy.
- **And** any operation violating this constraint is rejected.

### 3.2 FT-PRP-002 - Rental Unit Management

#### Feature Description

Enables authorised agency staff to establish and maintain
individual rental units associated with residential properties.

The feature supports properties containing one or multiple
independently managed rental units.

#### Feature Attributes

- **Parent Epic:** EP-PRP
- **Associated Personas:** PER-AGY, PER-MGR
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-004
  - DR-INT-002
  - DR-INT-004
  - DR-ISO-002
- **Dependencies:**
  - US-PRP-001
  - US-IAM-009

#### Business Value

Enables agencies to manage rental units independently within
a property, supporting accurate tenancy associations,
occupancy tracking and maintenance coordination.

#### Associated User Stories

| Identifier | User Story          | Priority  | Release |
|------------|---------------------|-----------|---------|
| US-PRP-004 | Manage Rental Units | Must Have | MVP     |

#### US-PRP-004 - Manage Rental Units

**User Story**

As a property manager,
I want to create, view and update rental units associated
with residential properties,
so that individual rentable spaces can be managed
independently.

**Attributes**

- **Parent Epic:** EP-PRP
- **Parent Feature:** FT-PRP-002
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-004
  - DR-INT-002
  - DR-INT-004
  - DR-ISO-002
- **Dependencies:**
  - US-PRP-001
  - US-IAM-009

**Acceptance Criteria**

**Scenario 1: Create a rental unit**

- **Given** an authorised agency staff member and an existing
  residential property.
- **When** the staff member submits valid rental unit information.
- **Then** a rental unit is created.
- **And** the rental unit is associated with the relevant
  property.

**Scenario 2: Multiple rental units**

- **Given** a residential property containing an existing
  rental unit.
- **When** an authorised staff member registers another valid
  rental unit for that property.
- **Then** the additional rental unit is created.
- **And** both rental units remain independently identifiable.
- **And** both rental units are associated with the same
  property.

**Scenario 3: Retrieve rental unit information**

- **Given** an existing rental unit within an authorised
  property.
- **When** an authorised user retrieves the rental unit.
- **Then** the applicable rental unit information is displayed.

**Scenario 4: Update rental unit information**

- **Given** an authorised agency staff member and an existing
  rental unit.
- **When** the staff member submits valid rental unit changes.
- **Then** the changes are persisted.
- **And** subsequent retrieval reflects the updated information.

**Scenario 5: Invalid rental unit information**

- **Given** an authorised agency staff member.
- **When** the staff member submits invalid rental unit
  information.
- **Then** the operation is rejected.
- **And** no invalid rental unit information is persisted.

**Scenario 6: Invalid property association**

- **Given** a rental unit creation request.
- **When** the request references a nonexistent or unauthorised
  property.
- **Then** the operation is rejected.
- **And** no invalid rental unit association is established.

**Scenario 7: Unauthorised rental unit management**

- **Given** a user without the required rental unit management
  permissions.
- **When** the user attempts to create or modify a rental unit.
- **Then** the operation is rejected.
- **And** existing rental unit information remains unchanged.

### 3.3 FT-PRP-003 - Portfolio Management

#### Feature Description

Enables authorised agency staff to retrieve, search and
filter properties within their authorised property portfolios.

#### Feature Attributes

- **Parent Epic:** EP-PRP
- **Associated Personas:** PER-AGY, PER-MGR
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-005
  - FR-IAM-009
  - FR-AGY-009
  - NFR-PER-004
- **Dependencies:**
  - FT-PRP-001
  - US-IAM-009
  - US-AGY-009

#### Business Value

Improves operational efficiency by enabling agency staff
to locate relevant properties and maintain visibility over
their authorised residential rental portfolios.

#### Associated User Stories

| Identifier | User Story                         | Priority  | Release |
|------------|------------------------------------|-----------|---------|
| US-PRP-005 | View and Search Property Portfolio | Must Have | MVP     |

#### US-PRP-005 - View and Search Property Portfolio

**User Story**

As a property manager,
I want to view, search and filter properties within my
authorised portfolio,
so that I can efficiently locate properties and manage
my operational responsibilities.

**Attributes**

- **Parent Epic:** EP-PRP
- **Parent Feature:** FT-PRP-003
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-005
  - FR-IAM-009
  - FR-AGY-009
  - NFR-PER-004
- **Dependencies:**
  - US-PRP-001
  - US-IAM-009
  - US-AGY-009

**Acceptance Criteria**

**Scenario 1: Retrieve property portfolio**

- **Given** an authorised agency staff member and existing
  properties within their authorised portfolio.
- **When** the staff member retrieves the active portfolio.
- **Then** authorised active properties are displayed.

**Scenario 2: Search properties**

- **Given** an authorised portfolio containing multiple
  properties.
- **When** the user submits a search using supported property
  information.
- **Then** properties matching the search criteria are returned.
- **And** non-matching properties are excluded.

**Scenario 3: Filter properties**

- **Given** an authorised portfolio containing properties
  with different attributes.
- **When** the user applies supported filter criteria.
- **Then** only authorised properties satisfying the applied
  criteria are returned.

**Scenario 4: Empty search results**

- **Given** an authorised property portfolio.
- **When** the user submits valid search or filter criteria
  that match no properties.
- **Then** an empty result is returned.
- **And** the operation completes without an unexpected error.

**Scenario 5: Archived property exclusion**

- **Given** an authorised portfolio containing active and
  archived properties.
- **When** the user retrieves the active property portfolio.
- **Then** archived properties are excluded from the results.

**Scenario 6: Unauthorised property exclusion**

- **Given** properties belonging to multiple independent
  agencies.
- **When** a user retrieves, searches or filters their
  authorised portfolio.
- **Then** only properties within the user's authorised
  access scope are returned.
- **And** unauthorised property information is not disclosed.

**Scenario 7: Large portfolio retrieval**

- **Given** an authorised portfolio containing more properties
  than the configured page size.
- **When** the user retrieves the portfolio.
- **Then** results are returned using the supported pagination
  mechanism.
- **And** pagination remains consistent with applicable
  search, filter and access restrictions.

### 3.4 FT-PRP-004 - Ownership and Manager Assignment

#### Feature Description

Enables authorised agency staff to establish and maintain
property ownership associations and enables agency
administrators to assign property management responsibilities.

#### Feature Attributes

- **Parent Epic:** EP-PRP
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-006
  - FR-PRP-007
  - FR-IAM-008
  - FR-IAM-009
- **Dependencies:**
  - FT-PRP-001
  - US-AGY-007
  - US-IAM-008
  - US-IAM-009

#### Business Value

Establishes clear ownership relationships and operational
responsibilities while enabling stakeholders to access
property information according to their legitimate
associations.

#### Associated User Stories

| Identifier | User Story                | Priority  | Release |
|------------|---------------------------|-----------|---------|
| US-PRP-006 | Manage Property Ownership | Must Have | MVP     |
| US-PRP-007 | Assign Property Managers  | Must Have | MVP     |

#### US-PRP-006 - Manage Property Ownership

**User Story**

As a property manager,
I want to establish and maintain ownership associations
between property owners and residential properties,
so that ownership relationships are accurately represented
within the agency's portfolio.

**Attributes**

- **Parent Epic:** EP-PRP
- **Parent Feature:** FT-PRP-004
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-006
  - FR-IAM-008
  - FR-IAM-009
  - DR-RET-002
- **Dependencies:**
  - US-PRP-001
  - US-IAM-008
  - US-IAM-009

**Acceptance Criteria**

**Scenario 1: Establish a property ownership association**

- **Given** an authorised agency staff member, an existing
  property and an eligible property owner.
- **When** the staff member establishes a valid ownership
  association.
- **Then** the ownership association is created.
- **And** the association references the relevant property
  and property owner.

**Scenario 2: Multiple owners of a property**

- **Given** a property with an existing ownership association.
- **When** an authorised staff member establishes another
  valid ownership association for the property.
- **Then** the additional ownership association is created.
- **And** the property can be associated with multiple owners.

**Scenario 3: Owner associated with multiple properties**

- **Given** a property owner associated with an existing
  residential property.
- **When** an authorised staff member establishes another
  valid ownership association for a different property.
- **Then** the additional ownership association is created.
- **And** the owner remains associated with both properties.

**Scenario 4: Retrieve property ownership information**

- **Given** a property with existing ownership associations.
- **When** an authorised user retrieves the ownership
  information.
- **Then** the applicable ownership associations are returned.

**Scenario 5: Update ownership information**

- **Given** an existing ownership association.
- **When** an authorised staff member submits a valid
  ownership modification.
- **Then** the changes are persisted.
- **And** historical ownership information is preserved
  where applicable.

**Scenario 6: End an ownership association**

- **Given** an existing ownership association that is no
  longer applicable.
- **When** an authorised staff member ends the association.
- **Then** the association no longer represents active
  property ownership.
- **And** the historical ownership association is retained.
- **And** access granted solely by that association is revoked.

**Scenario 7: Invalid ownership association**

- **Given** an authorised agency staff member.
- **When** the staff member submits an ownership association
  that violates applicable relationship constraints.
- **Then** the operation is rejected.
- **And** no invalid ownership association is established.

**Scenario 8: Unauthorised ownership management**

- **Given** a user without the required ownership management
  permissions.
- **When** the user attempts to establish, modify or end
  an ownership association.
- **Then** the operation is rejected.
- **And** existing ownership information remains unchanged.

#### US-PRP-007 - Assign Property Managers

**User Story**

As an agency administrator,
I want to assign and reassign property managers to properties
within my agency's portfolio,
so that property management responsibilities are clearly
established and appropriately distributed.

**Attributes**

- **Parent Epic:** EP-PRP
- **Parent Feature:** FT-PRP-004
- **Persona:** PER-AGY
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-007
  - FR-IAM-008
  - FR-IAM-009
  - FR-AGY-009
- **Dependencies:**
  - US-PRP-001
  - US-AGY-007
  - US-IAM-008
  - US-IAM-009

**Acceptance Criteria**

**Scenario 1: Assign a property manager**

- **Given** an authorised agency administrator, an existing
  property and an eligible property manager.
- **When** the administrator establishes a valid property
  manager assignment.
- **Then** the assignment is created.
- **And** the property manager becomes associated with the
  relevant property.

**Scenario 2: Reassign property management responsibilities**

- **Given** a property with an existing property manager
  assignment.
- **When** an authorised administrator submits a valid
  reassignment.
- **Then** the assignment is updated.
- **And** the resulting management responsibilities are
  reflected in subsequent retrieval.

**Scenario 3: Access following assignment**

- **Given** a property manager who has received a valid
  property assignment.
- **When** the property manager attempts to access the
  assigned property.
- **Then** access is evaluated according to the manager's
  role and property assignment.

**Scenario 4: Access following reassignment**

- **Given** a property manager whose property assignment
  has been removed or replaced.
- **When** the former property manager attempts to access
  the property.
- **Then** the removed assignment no longer grants access.
- **And** any remaining access is determined by other valid
  permissions and relationships.

**Scenario 5: Cross-agency manager assignment**

- **Given** a property belonging to one agency and a property
  manager without an eligible membership in that agency.
- **When** an administrator attempts to assign the property
  manager to the property.
- **Then** the operation is rejected.
- **And** no unauthorised property manager assignment is
  established.

**Scenario 6: Ineligible property manager**

- **Given** a user who does not satisfy the applicable
  property manager eligibility requirements.
- **When** an administrator attempts to assign that user
  to a property.
- **Then** the operation is rejected.

**Scenario 7: Unauthorised property manager assignment**

- **Given** a user without property manager assignment
  permissions.
- **When** the user attempts to assign or reassign a
  property manager.
- **Then** the operation is rejected.
- **And** existing property manager assignments remain
  unchanged.

### 3.5 FT-PRP-005 - Property Documentation and Status Tracking

#### Feature Description

Enables authorised users to maintain property documentation,
record and review property condition information and determine
the occupancy status of residential properties and their
associated rental units.

#### Feature Attributes

- **Parent Epic:** EP-PRP
- **Associated Personas:**
  - PER-AGY
  - PER-MGR
  - PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-008
  - FR-PRP-009
  - FR-PRP-010
  - DR-STO-002
  - DR-RET-002
- **Dependencies:**
  - FT-PRP-001
  - FT-PRP-002
  - US-IAM-009
  - Applicable tenancy lifecycle functionality.

#### Business Value

Provides agencies and authorised stakeholders with accurate
property documentation, historical condition information
and visibility into rental unit occupancy.

#### Associated User Stories

| Identifier | User Story                | Priority    | Release |
|------------|---------------------------|-------------|---------|
| US-PRP-008 | Manage Property Documents | Should Have | MVP     |
| US-PRP-009 | Track Property Condition  | Should Have | MVP     |
| US-PRP-010 | View Property Occupancy   | Must Have   | MVP     |

#### US-PRP-008 - Manage Property Documents

**User Story**

As a property manager,
I want to upload, retrieve and manage documents associated
with residential properties,
so that relevant property documentation can be maintained
within a centralised location.

**Attributes**

- **Parent Epic:** EP-PRP
- **Parent Feature:** FT-PRP-005
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-008
  - DR-STO-002
  - FR-IAM-009
  - NFR-SEC-006
- **Dependencies:**
  - US-PRP-001
  - US-IAM-009
  - DR-STO-002

**Acceptance Criteria**

**Scenario 1: Upload a property document**

- **Given** an authorised user and an existing residential
  property.
- **When** the user uploads a valid supported document.
- **Then** the document is successfully stored.
- **And** the document is associated with the relevant
  property.

**Scenario 2: Retrieve property documents**

- **Given** an existing property containing uploaded documents.
- **When** an authorised user retrieves the property
  documentation.
- **Then** the documents permitted by the user's access
  scope are available for retrieval.

**Scenario 3: Remove a property document**

- **Given** an existing property document eligible for removal.
- **When** an authorised user removes the document.
- **Then** the document is no longer available through
  active property documentation.
- **And** applicable retention and disposal requirements
  are respected.

**Scenario 4: Unsupported document upload**

- **Given** an authorised user attempting to upload a document.
- **When** the user submits an unsupported file type.
- **Then** the upload is rejected.
- **And** no unsupported document is made available through
  the property record.

**Scenario 5: Invalid document upload**

- **Given** an authorised user attempting to upload a document.
- **When** the submitted document violates applicable file
  validation requirements.
- **Then** the upload is rejected.
- **And** appropriate validation feedback is provided.

**Scenario 6: Unauthorised document retrieval**

- **Given** a property document outside the user's authorised
  access scope.
- **When** the user attempts to retrieve the document.
- **Then** access is denied.
- **And** protected document information is not disclosed.

**Scenario 7: Unauthorised document modification**

- **Given** a user without property document management
  permissions.
- **When** the user attempts to upload or remove a property
  document.
- **Then** the operation is rejected.
- **And** existing property documentation remains unchanged.

#### US-PRP-009 - Track Property Condition

**User Story**

As a property manager,
I want to record and review the condition of properties
and their associated rental units,
so that changes in property condition can be monitored
throughout the property management lifecycle.

**Attributes**

- **Parent Epic:** EP-PRP
- **Parent Feature:** FT-PRP-005
- **Persona:** PER-MGR, PER-AGY
- **Priority:** Should Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-009
  - DR-RET-002
  - DR-AUD-002
- **Dependencies:**
  - US-PRP-001
  - US-PRP-004
  - US-IAM-009

**Acceptance Criteria**

**Scenario 1: Record property condition**

- **Given** an authorised agency staff member and an existing
  residential property.
- **When** the staff member submits valid property condition
  information.
- **Then** the condition information is recorded.
- **And** the information is associated with the relevant
  property.

**Scenario 2: Record rental unit condition**

- **Given** an authorised agency staff member and an existing
  rental unit.
- **When** the staff member submits valid rental unit condition
  information.
- **Then** the condition information is recorded.
- **And** the information is associated with the relevant
  rental unit.

**Scenario 3: Retrieve condition information**

- **Given** a property or rental unit containing existing
  condition records.
- **When** an authorised user retrieves the condition
  information.
- **Then** the applicable condition information is displayed.

**Scenario 4: Update condition information**

- **Given** an existing property or rental unit condition
  record.
- **When** an authorised staff member records a valid
  condition update.
- **Then** the updated condition information is persisted.
- **And** the latest condition information is available
  upon subsequent retrieval.

**Scenario 5: Historical condition preservation**

- **Given** a property or rental unit with previously
  recorded condition information.
- **When** new condition information is recorded.
- **Then** the previous condition information is retained.
- **And** authorised users can retrieve historical condition
  records.

**Scenario 6: Invalid condition information**

- **Given** an authorised agency staff member.
- **When** the staff member submits invalid condition
  information.
- **Then** the operation is rejected.
- **And** no invalid condition record is persisted.

**Scenario 7: Unauthorised condition management**

- **Given** a user without the required condition management
  permissions.
- **When** the user attempts to record or modify property
  condition information.
- **Then** the operation is rejected.
- **And** existing condition information remains unchanged.

#### US-PRP-010 - View Property Occupancy

**User Story**

As a property manager,
I want to determine the current occupancy status of
properties and their associated rental units,
so that I can identify occupied and vacant rental units
and make informed operational decisions.

**Attributes**

- **Parent Epic:** EP-PRP
- **Parent Feature:** FT-PRP-005
- **Persona:** PER-MGR, PER-AGY, PER-OWN
- **Priority:** Must Have
- **Release:** MVP
- **Requirement References:**
  - FR-PRP-010
  - FR-TEN-005
  - FR-TEN-006
  - FR-TEN-007
  - FR-TEN-008
  - FR-IAM-009
- **Dependencies:**
  - US-PRP-001
  - US-PRP-004
  - US-IAM-009
  - Applicable tenancy lifecycle functionality.

**Acceptance Criteria**

**Scenario 1: Occupied rental unit**

- **Given** a rental unit associated with a tenancy that
  satisfies the applicable occupancy conditions.
- **When** an authorised user retrieves the rental unit's
  occupancy status.
- **Then** the rental unit is identified as occupied.

**Scenario 2: Vacant rental unit**

- **Given** a rental unit without a tenancy satisfying the
  applicable occupancy conditions.
- **When** an authorised user retrieves the rental unit's
  occupancy status.
- **Then** the rental unit is identified as vacant.

**Scenario 3: Occupancy following tenancy commencement**

- **Given** a vacant rental unit with a tenancy eligible
  for commencement.
- **When** the tenancy commences and satisfies the applicable
  occupancy conditions.
- **Then** the rental unit's occupancy status reflects
  the commenced tenancy.

**Scenario 4: Occupancy following tenancy termination**

- **Given** an occupied rental unit with an active tenancy.
- **When** the tenancy terminates and no other tenancy
  satisfies the applicable occupancy conditions.
- **Then** the rental unit's occupancy status reflects
  its vacancy.

**Scenario 5: Occupancy following tenancy renewal**

- **Given** an occupied rental unit associated with a tenancy.
- **When** the tenancy is validly renewed without an
  interruption to occupancy.
- **Then** the rental unit continues to be identified as
  occupied.

**Scenario 6: Fully occupied property**

- **Given** a residential property containing one or more
  rental units.
- **And** all applicable rental units are occupied.
- **When** an authorised user retrieves the property's
  occupancy information.
- **Then** the property is identified as fully occupied.

**Scenario 7: Partially occupied property**

- **Given** a residential property containing multiple
  rental units.
- **And** at least one rental unit is occupied and at
  least one rental unit is vacant.
- **When** an authorised user retrieves the property's
  occupancy information.
- **Then** the property is identified as partially occupied.

**Scenario 8: Vacant property**

- **Given** a residential property containing one or more
  rental units.
- **And** none of the applicable rental units are occupied.
- **When** an authorised user retrieves the property's
  occupancy information.
- **Then** the property is identified as vacant.

**Scenario 9: Unauthorised occupancy retrieval**

- **Given** a user without access to a particular property
  or rental unit.
- **When** the user attempts to retrieve its occupancy
  information.
- **Then** access is denied.
- **And** protected occupancy information is not disclosed.

**Scenario 10: Occupancy consistency**

- **Given** a property containing rental units with applicable
  tenancy records.
- **When** occupancy information is retrieved.
- **Then** the rental unit occupancy information remains
  consistent with the applicable tenancy records.
- **And** property-level occupancy remains consistent with
  the occupancy of its associated rental units.

## 4. Requirement Traceability

The following table establishes traceability between property
and portfolio management functional requirements, features
and user stories.

| Requirement | Feature    | User Story | Priority    | Release |
|-------------|------------|------------|-------------|---------|
| FR-PRP-001  | FT-PRP-001 | US-PRP-001 | Must Have   | MVP     |
| FR-PRP-002  | FT-PRP-001 | US-PRP-002 | Must Have   | MVP     |
| FR-PRP-003  | FT-PRP-001 | US-PRP-003 | Must Have   | MVP     |
| FR-PRP-004  | FT-PRP-002 | US-PRP-004 | Must Have   | MVP     |
| FR-PRP-005  | FT-PRP-003 | US-PRP-005 | Must Have   | MVP     |
| FR-PRP-006  | FT-PRP-004 | US-PRP-006 | Must Have   | MVP     |
| FR-PRP-007  | FT-PRP-004 | US-PRP-007 | Must Have   | MVP     |
| FR-PRP-008  | FT-PRP-005 | US-PRP-008 | Should Have | MVP     |
| FR-PRP-009  | FT-PRP-005 | US-PRP-009 | Should Have | MVP     |
| FR-PRP-010  | FT-PRP-005 | US-PRP-010 | Must Have   | MVP     |

Additional non-functional, data and technical requirements
shall be addressed through applicable acceptance criteria,
implementation tasks, architectural decisions and verification
activities.

## 5. Implementation Dependencies

Property and portfolio management establishes foundational
operational resources required by subsequent EstateCore
epics.

### 5.1 Proposed Implementation Sequence

| Sequence | Capability                                        | Backlog Reference      |
|----------|---------------------------------------------------|------------------------|
| 1        | Foundational identity and access management       | EP-IAM                 |
| 2        | Foundational agency management and data isolation | EP-AGY                 |
| 3        | Property registration and information management  | US-PRP-001, US-PRP-002 |
| 4        | Rental unit management                            | US-PRP-004             |
| 5        | Property ownership and manager assignments        | FT-PRP-004             |
| 6        | Portfolio retrieval, searching and filtering      | US-PRP-005             |
| 7        | Foundational tenancy lifecycle management         | EP-TEN                 |
| 8        | Property archival and tenancy-related safeguards  | US-PRP-003             |
| 9        | Property and rental unit occupancy tracking       | US-PRP-010             |
| 10       | Property documentation and condition tracking     | US-PRP-008, US-PRP-009 |

This sequence represents an initial implementation proposal
and may be refined during system design and development
planning.

Property registration, rental unit management and foundational
property access controls shall be established before tenancy
creation functionality is introduced.

Property archival safeguards and occupancy tracking shall
be completed in coordination with applicable tenancy
lifecycle functionality.

### 5.2 Downstream Epic Dependencies

| Epic   | Dependency                                                                     |
|--------|--------------------------------------------------------------------------------|
| EP-TEN | Requires properties and rental units for tenancy establishment.                |
| EP-FIN | Requires property and ownership associations for applicable financial records. |
| EP-MNT | Requires properties and rental units for maintenance activities.               |
| EP-COM | Requires property and stakeholder associations for contextual communication.   |
| EP-INS | Requires properties and rental units for inspection activities.                |
| EP-CMP | Requires property records for applicable compliance obligations.               |
| EP-RPT | Requires property portfolio and occupancy information for reporting.           |

Organisational isolation, resource-level authorisation and
relationship integrity shall be enforced throughout property
management functionality.

## 6. Release Summary

### 6.1 MVP Coverage

| Backlog Item | Must Have | Should Have | Total |
|--------------|----------:|------------:|------:|
| Epics        |         1 |           0 |     1 |
| Features     |         5 |           0 |     5 |
| User Stories |         8 |           2 |    10 |

### 6.2 Post-MVP Coverage

No Post-MVP user stories are currently defined within this
epic.

Additional property and portfolio management capabilities
may be introduced through subsequent backlog refinement
and approved scope changes.

Comprehensive inspection management and advanced portfolio
reporting are addressed through their respective epics.

### 6.3 Epic Completion Criteria

The epic shall be considered complete for the MVP release
when:

- All Must Have user stories have been implemented.
- All applicable acceptance criteria have been satisfied.
- All mandatory property and portfolio management requirements
  have been verified.
- Property registration and information management operate
  correctly.
- Eligible properties can be archived without compromising
  historical information.
- Properties with active tenancies cannot be archived.
- Properties can contain multiple independently managed
  rental units.
- Property portfolios can be retrieved, searched and filtered.
- Multiple property ownership associations are supported.
- Historical ownership information is retained.
- Property manager assignments are correctly maintained.
- Assignment changes are reflected in applicable access
  permissions.
- Property and rental unit occupancy information remains
  consistent with applicable tenancy records.
- Unauthorised property access and modification are prevented.
- Applicable security and data integrity requirements have
  been satisfied.
- Relevant documentation and verification artefacts have
  been updated.
- No unresolved defects prevent release acceptance.
- Any deferred Should Have functionality has been documented.
