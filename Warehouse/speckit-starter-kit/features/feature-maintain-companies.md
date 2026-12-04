# Feature: Maintain Companies
**Feature ID:** MW
**Branch pattern:** `feature/MW-maintain-companies`
**Status:** Draft
**Created:** 2026-12-03

---
## User Stories
### US-N.1: Add Company
**As a** System manager
**I want to** input the information of a new company
**So that** the database adds this information to the database
**Priority:** P1
**Independent test:** add a new company and display their information
**Acceptance scenarios:** see ### US-N.1 under Acceptance Criteria

### US-N.2: Remove Company
**As a** System manager
**I want to** select an existing company for removal
**So that** the database removes this company's information from the database
**Priority:** P1
**Independent test:** remove a company and see that it no longer exists where it was in the database
**Acceptance scenarios:** see ### US-N.2 under Acceptance Criteria

### US-N.3: Edit Company
**As a** System manager
**I want to** input new information for an existing company
**So that** the information for that company is updated in the database
**Priority:** P1
**Independent test:** edit an existing company in the database and have the new information displayed to the user
**Acceptance scenarios:** see ### US-N.3 under Acceptance Criteria

---
## Requirements
### Functional Requirements
- **FR-001**: System MUST allow users to add, remove, and edit companies
- **FR-002**: System MUST store information of companies in a database

---
## Key Entities
- **User**: system manager; maintains companies
- **Database**: information storage; tracks information including companies and their information

---
## Acceptance Criteria
### US-N.1 - Add Company
#### Scenario: System Admin adds a new company to the system
* **Given** I am prompted to enter information for the new company
* **When** I enter the company's information
* **And** The company does not already exist in the system
* **Then** The company's information is added to the system
#### Scenario: System Admin attempts to add an existing company to the system
* **Given** I am prompted to enter information for the new company
* **When** I enter the company's information
* **And** The company already exists in the system
* **Then** I am informed that the company already exists and am prompted to either edit the company's information or cancel the operation

### US-N.2 - Remove Company
#### Scenario: System Admin removes an existing company from the system
* **Given** I am prompted to enter an company to delete from the system
* **When** I enter the company I wish to delete
* **And** The company exists in the system
* **Then** The company's information is removed from the system
#### Scenario: System Admin attempts to remove a nonexistent company from the system
* **Given** I am prompted to enter an company to delete from the system
* **When** I enter the company I wish to delete
* **And** The company does not exist in the system
* **Then** I am informed that the company does not exist and the database remains unchanged

### US-N.3 - Edit Company
#### Scenario: System Admin changes an existing company's information
* **Given** I am prompted to enter a company and their information
* **When** I enter a company and new information regarding the company
* **And** The company exists in the system
* **Then** The company's information is updated in the database
#### Scenario: System Admin attempts to change the information of a nonexistent company
* **Given** I am prompted to enter a company and their information
* **When** I enter a company and new information regarding the company
* **And** The company does not exist in the system
* **Then** I am informed that the company does not exist and the database remains unchanged

## Data Ownership & Isolation
Company data is shared between users
| Rule | Requirement |
|------|-------------|
| **Read scope** | Only logged in System Admins can see company information  |
| **Write scope** | Only logged in System Admins can edit or remove companies if they exist `id` and `req.user.id` |
| **Create scope** | Only logged in System Admins can add new companies |
| **Cross-user access** | Accessing data without sufficient permission levels returns a `404` |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every controller |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `POST` | `/companies/read` | Yes | Read a company's information |
| `POST` | `/companies/edit` | Yes | Change an existing company's information |
| `POST` | `/companies/add` | Yes | Add a new company |

**Create / edit success response** (flat JSON, no envelope):
```json
{
  "companyid": 1,
  "companyName": "Example",
  "companyAddress": "ExAddress",
  "companyPhone": "(111)111-1111"
}
```

**Error response:** `{ "message": "Human-readable explanation." }` with appropriate HTTP status.

---

## Screen Requirements

### [View: Read Page] — route name `read`
*   Uses a `MenuBar` to quickly leave page.
*   No text fields
*   Displays company information

### [View: Edit Page] — route name `edit`
*   Fields: fields for all data of the company.
*   Primary action: **Edit Company**.
*   Buttons to save or cancel editing of company
*   Verify pressing of save or cancel button

### [View: Add Page] — route name `add`
*   Fields: fields for all data of the company.
*   Primary action: **Add Company**.
*   Buttons to save or cancel addition of company
*   Verify pressing of save or cancel button

---

## Definition of Done

*   [ ] Backend and frontend implemented per this spec (**FR-00N** satisfied)
*   [ ] **Success Criteria (SC-00N)** met
*   [ ] `features/reference/data-model.md` updated (if schema changed)
*   [ ] `features/reference/api.md` updated (if API changed)
*   [ ] `features/reference/behavior.md` updated (if product rules changed)

---

## Data Model Requirements

### `company` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `name` | STRING | Required |
| `address` | STRING | Required |
| `phone` | STRING | Required, unique |

---

## Out of Scope

*   User Authorization
*   Anything specified in another feature file