## Roles:

| Role   | Description                                                                                          |
|--------|------------------------------------------------------------------------------------------------------|
| Owner  | The owner of a specific “Shared” group can add, change, delete passwords, add and remove members, add admins and remove admins, and destroy the group |
| Admin  | Assistant to the owner of a specific “Shared” group, who can add, change, delete passwords, add and remove members |
| Member | A subscriber to a specific “Shared” group who can retrieve passwords from that group                  |
| User   | A user who can save their own passwords, edit passwords and create a group where they will become the Owner |

```mermaid
flowchart LR
    User((User)) -->|"Can become any of these roles in the group"| Owner

    subgraph Owner
        subgraph Admin
            subgraph Member
            end
        end
    end