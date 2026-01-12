# Privilege
A **Privilege** represents the most granular unit of authorization in the system.  
It defines a single allowed action on a specific resource.

Examples:
- Create an object
- Read an object
- Update an object
- Delete an object

Privileges are **not assigned directly to users**; they are grouped into roles.

---

# Role
A **Role** is a named collection of privileges that represents a job function or responsibility.

Roles simplify authorization management by allowing privileges to be assigned as a group.

Examples:
- ADMIN
- EDITOR
- VIEWER

A role can be assigned to one or more users.

---

# User
A **User** is a logical entity representing an individual or system actor that can authenticate and interact with the system.

Users are granted access by being assigned one or more roles, which in turn provide the required privileges.

---

# ERD
```mermaid
%% Common columns for all entities:
%% UUID created_by
%% UUID updated_by
%% UUID deleted_by
%% datetime created_at
%% datetime updated_at
%% datetime deleted_at
%% boolean enabled

erDiagram
    USER {
        UUID id PK
        string username
        string email
        string password_hash
    }

    ROLE {
        UUID id PK
        string name
        string description
    }

    PRIVILEGE {
        UUID id PK
        string name
        string description
    }

    USER_ROLE {
        UUID user_id FK
        UUID role_id FK
    }

    ROLE_PRIVILEGE {
        UUID role_id FK
        UUID privilege_id FK
    }


    USER ||--o{ USER_ROLE : has
    ROLE ||--o{ USER_ROLE : assigned_to

    ROLE ||--o{ ROLE_PRIVILEGE: grants
    PRIVILEGE ||--o{ ROLE_PRIVILEGE: included_in

```