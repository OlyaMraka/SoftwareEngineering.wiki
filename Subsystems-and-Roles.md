## Roles

In the system, different roles define the level of access and permissions each user has. Roles are designed to provide flexibility in managing the shared environment while ensuring security and accountability. By assigning specific roles, the system controls who can create, edit, or delete content, manage other users, and access sensitive information. The table below summarizes the roles available within the application and their corresponding privileges.

| **Role**   | **Description**                                                                                          |
|--------|------------------------------------------------------------------------------------------------------|
| **Owner**  | The owner of a specific “Shared” group can add, change, delete passwords, add and remove members, add admins and remove admins, and destroy the group |
| **Admin**  | Assistant to the owner of a specific “Shared” group, who can add, change, delete passwords, add and remove members |
| **Member** | A subscriber to a specific “Shared” group who can retrieve passwords from that group                  |
| **User**   | A user who can save their own passwords, edit passwords and create a group where they will become the Owner |

```mermaid
flowchart LR
    User((User)) -->|"Can become any of these roles in the group"| Owner

    subgraph Owner
        subgraph Admin
            subgraph Member
            end
        end
    end
```

## Subsystems

The system is organized into several logical subsystems, each responsible for a specific set of functionalities. This modular structure ensures that the application is easy to maintain, scalable, and allows for efficient management of features. By separating responsibilities into distinct subsystems, developers can focus on individual components without affecting the entire system, while users benefit from a clear and intuitive interface. The following table describes the main subsystems of the application and their core functions.

|           **Subsystem**            |                                               **Description**                                               |
|------------------------------------|-------------------------------------------------------------------------------------------------------------|
| **Creating Subsystem**             | Responsible for creating the family account and assigning the role owner.                                   |
| **Accounts Subsystem**             | Responsible for adding and managing family members.                                                         |
| **Roles Edit Subsystem**           | Responsible for assigning roles admin and member.                                                           |
| **Passwords Edit Subsystem**       | Provides adding, editing, searching, and deleting passwords, as well as convenient access to them.          |
| **Passwords Access Subsystem**     | Provides access to the passwords.                                                                           |
| **Passwords Categories Subsystem** | Allows grouping passwords into categories (banking, social networks, education, etc.) for user convenience. |
| **Security Subsystem**             | Implements data encryption, user authentication, and access control to passwords.                           |

## Roles and subsystems correlation table

| **№** |  **Role**  |         **Subsystem**          |             **Description**               |
|-------|------------|--------------------------------|-------------------------------------------|
| **1** | **Member** | Passwords Access Subsystem     | Provides access to the passwords.         |
| **1** | **Admin**  | Accounts Subsystem             | Adding and managing family members.       |
| **2** |            | Passwords Edit Subsystem       | Edit passwords and do operations on them. |
| **3** |            | Passwords Access Subsystem     | Provides access to the passwords.         |
| **4** |            | Passwords Categories Subsystem | Grouping passwords into categories.       |
| **1** | **Owner**  | Accounts Subsystem             | Adding and managing family members.       |
| **2** |            | Roles Edit Subsystem           | Assigning roles admin and member.         |
| **3** |            | Passwords Edit Subsystem       | Edit passwords and do operations on them. | 
| **4** |            | Passwords Access Subsystem     | Provides access to the passwords.         | 
| **5** |            | Passwords Categories Subsystem | Grouping passwords into categories.       |
| **1** | **User**   | Creating Subsystem             | Creating the family account.              |
| **2** |            | Passwords Edit Subsystem       | Edit passwords and do operations on them. |
| **3** |            | Passwords Access Subsystem     | Provides access to the passwords.         |
| **4** |            | Passwords Categories Subsystem | Grouping passwords into categories.       |
| **5** |            | Security Subsystem             | Protects and encrypts information.        |