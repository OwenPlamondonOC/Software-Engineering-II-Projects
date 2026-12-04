# Feature: Maintain Warehouses
**Feature ID:** MW
**Branch pattern:** `feature/MW-maintain-warehouses`
**Status:** Draft
**Created:** 2026-12-03

---
## User Stories
### US-N.1: Add Warehouse
**As a** Warehouse manager
**I want to** input the information of a new warehouse
**So that** the database adds this information to the database
**Priority:** P1
**Independent test:** add a new warehouse and display their information
**Acceptance scenarios:** see ### US-N.1 under Acceptance Criteria

### US-N.2: Remove Warehouse
**As a** Warehouse manager
**I want to** select an existing warehouse for removal
**So that** the database removes this warehouse's information from the database
**Priority:** P1
**Independent test:** remove a warehouse and see that it no longer exists where it was in the database
**Acceptance scenarios:** see ### US-N.2 under Acceptance Criteria

### US-N.3: Edit Warehouse
**As a** Warehouse manager
**I want to** input new information for an existing warehouse
**So that** the information for that warehouse is updated in the database
**Priority:** P1
**Independent test:** edit an existing warehouse in the database and have the new information displayed to the user
**Acceptance scenarios:** see ### US-N.3 under Acceptance Criteria

---
## Requirements
### Functional Requirements
- **FR-001**: System MUST allow users to add, remove, and edit warehouses
- **FR-002**: System MUST store information of warehouses in a database

---
## Key Entities
- **User**: warehouse manager; maintains warehouses
- **Database**: information storage; tracks information including warehouses and their information

---
## Acceptance Criteria
### US-N.1 - Add Warehouse
#### Scenario: Admin adds a new warehouse to the system
* **Given** I am prompted to enter information for the new warehouse
* **When** I enter the warehouse's information
* **And** The warehouse does not already exist in the system
* **Then** The warehouse's information is added to the system
#### Scenario: Admin attempts to add an existing warehouse to the system
* **Given** I am prompted to enter information for the new warehouse
* **When** I enter the warehouse's information
* **And** The warehouse already exists in the system
* **Then** I am informed that the warehouse already exists and am prompted to either edit the warehouse's information or cancel the operation

### US-N.2 - Remove Warehouse
#### Scenario: Admin removes an existing warehouse from the system
* **Given** I am prompted to enter an warehouse to delete from the system
* **When** I enter the warehouse I wish to delete
* **And** The warehouse exists in the system
* **Then** The warehouse's information is removed from the system
#### Scenario: Admin attempts to remove a nonexistent warehouse from the system
* **Given** I am prompted to enter an warehouse to delete from the system
* **When** I enter the warehouse I wish to delete
* **And** The warehouse does not exist in the system
* **Then** I am informed that the warehouse does not exist and the database remains unchanged

### US-N.3 - Edit Warehouse
#### Scenario: Admin changes an existing warehouse's information
* **Given** I am prompted to enter a warehouse and their information
* **When** I enter a warehouse and new information regarding the warehouse
* **And** The warehouse exists in the system
* **Then** The warehouse's information is updated in the database
#### Scenario:Admin attempts to change the information of a nonexistent warehouse
* **Given** I am prompted to enter a warehouse and their information
* **When** I enter a warehouse and new information regarding the warehouse
* **And** The warehouse does not exist in the system
* **Then** I am informed that the warehouse does not exist and the database remains unchanged

## Data Ownership & Isolation
Warehouse data is shared between users
| Rule | Requirement |
|------|-------------|
| **Read scope** | Only logged in Warehouse Managers can see warehouse information  |
| **Write scope** | Only logged in Warehouse Admins can edit or remove warehouses if they exist `id` and `req.user.id` |
| **Create scope** | Only logged in Warehouse Admins can add new warehouses |
| **Cross-user access** | Accessing data without sufficient permission levels returns a `404` |
| **UI scope** | UI shows only data returned for the signed-in user |
| **Implementation** | Shared helper in `app/authorization/` — do not duplicate scope in every controller |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `POST` | `/warehouses/read` | Yes | Read a warehouse's information |
| `POST` | `/warehouses/edit` | Yes | Change an existing warehouse's information |
| `POST` | `/warehouses/add` | Yes | Add a new warehouse |

**Create / edit success response** (flat JSON, no envelope):
```json
{
  "warehouseid": 1,
  "warehouseName": "Example",
  "warehouseAddress": "ExAddress",
  "warehousePhone": "(111)111-1111"
}
```

**Error response:** `{ "message": "Human-readable explanation." }` with appropriate HTTP status.

---

## Screen Requirements

### [View: Read Page] — route name `read`
*   Uses a `MenuBar` to quickly leave page.
*   No text fields
*   Displays warehouse information

### [View: Edit Page] — route name `edit`
*   Fields: fields for all data of the warehouse.
*   Primary action: **Edit Warehouse**.
*   Buttons to save or cancel editing of warehouse
*   Verify pressing of save or cancel button

### [View: Add Page] — route name `add`
*   Fields: fields for all data of the warehouse.
*   Primary action: **Add Warehouse**.
*   Buttons to save or cancel addition of warehouse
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

### `warehouse` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `name` | STRING | Required |
| `address` | STRING | Required |
| `phone` | STRING | Required, unique |

### `locations` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `aisle` | INTEGER | Required |
| `slot` | INTEGER | Required |
| `Bin` | INTEGER | Required |
| `Type` | String | Required |

---

## Out of Scope

*   User Authorization
*   Anything specified in another feature file