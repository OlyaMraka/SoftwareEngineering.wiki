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
| **Account Managment Subsystem**    | Responsible for sign up, log in, log out, update user information.                                          |
| **Community Managment Subsystem**  | Responsible for creating, updating, deleting community.                                                     |
| **Join Requests Managment Subsystem**| Responsible for creating, deleting, accepting, declining requests to join community                       | 
| **Community User Managment Subsystem**| Responsible for adding new users, assigning roles.                                                       |
| **Private Passwords Managment Subsystem**| Provides adding, editing, searching, and deleting private passwords, as well as convenient access to them.|
| **Community Passwords Managment Subsystem**| Provides adding, editing, searching, and deleting private passwords into communities, as well as convenient access to them.|
| **Private Passwords Categories Subsystem** | Allows grouping passwords into categories (banking, social networks, education, etc.) for user convenience.|
| **Community Passwords Categories Subsystem** | Allows grouping passwords into categories (banking, social networks, education, etc.) for community convenience.|
| **Security Subsystem**             | Implements data encryption, user authentication, and access control to passwords.                           |

## Roles and subsystems correlation table

| **№** |  **Role**  |         **Subsystem**             |             **Description**               | Implemented? |
|-------|------------|-----------------------------------|-------------------------------------------|--------------|
| **1** | **User**   | _Accounts Managment Subsystem_    | Log in                                    | ☑           |
|       |            |                                   | Log out                                   | ☑           |
|       |            |                                   | Create Personal Account                   | ☑           |
|       |            |                                   | Update Personal Information               | ☑           |
|       |            | _Join Request Managment Subsystem_| Accept/Decline Join Request               | ☑           |
|       |            |                                   | View Join Request                         | ☑           |
|       |            | _Private Passwords Managment Subsystem_| Create Password: set email, phone number, password, username| ☑ |
|       |            |                                   | Update Password: set email, phone number, password, username| ☑ |
|       |            |                                   | Delete Password                           | ☑           |
|       |            |                                   | View Passwords                            | ☑           |
|       |            |_Private Password Category Managment System_| Create Category: set title       | ☑           |
|       |            |                                   | Update Category: set title                | ☑           |
|       |            |                                   | Delete Category                           | ☑           |
|       |            |                                   | View categories                           | ☑           |
|       |            | _Community Managment Subsystem_     | Create Community                        | ☑           |
| **2** | **Admin**  | _Community User Managment Subsystem_| View Users: view users and details about them| ☒      |
|       |            | _Community Passwords Managment Subsystem_| Create Password: set email, phone number, password, username| ☒ |
|       |            |                                   | Update Password: set email, phone number, password, username| ☒ |
|       |            |                                   | Delete Password                           | ☒ |
|       |            |                                   | View Passwords                            | ☒ |
|       |            | _Join Request Managment Subsystem_| Create Join Request                       | ☑ |
|       |            |                                   | View Join Request                         | ☒ |
|       |            |                                   | Delete Join Request                       | ☒ |
|       |            |_Community Password Category Managment System_| Create Category: set title     | ☒ |
|       |            |                                   | Update Category: set title                | ☒ |
|       |            |                                   | Delete Category                           | ☒ |
|       |            |                                   | View categories                           | ☒ |
|       |            | _Accounts Managment Subsystem_    | Search existing user                      | ☑ |
|       |            | _Community Managment Subsystem_     | View Community                          | ☑ |
|       |            |                                     | Update Community                        | ☑ |
|       |            |                                     | Delete Community                        | ☑ |
| **3** | **Owner**  | _Community User Managment Subsystem_| View Users: view users and details about them| ☒ |
|       |            |                                     | Update Community Users: set role | ☒ |
|       |            |                                     | Delete Community Users           | ☒ |
|       |            | _Community Passwords Managment Subsystem_| Create Password: set email, phone number, password, username| ☒ |
|       |            |                                   | Update Password: set email, phone number, password, username| ☒ |
|       |            |                                   | Delete Password                           | ☒ |
|       |            |                                   | View Passwords                            | ☒ |
|       |            | _Join Request Managment Subsystem_| Create Join Request                       | ☑ |
|       |            |                                   | View Join Request                         | ☒ |
|       |            |                                   | Delete Join Request                       | ☒ |
|       |            |_Community Password Category Managment System_| Create Category: set title     | ☒ |
|       |            |                                   | Update Category: set title                | ☒ |
|       |            |                                   | Delete Category                           | ☒ |
|       |            |                                   | View categories                           | ☒ |
|       |            | _Accounts Managment Subsystem_    | Search existing user                      | ☑ |
|       |            | _Community Managment Subsystem_     | View Community                          | ☑ |
|       |            |                                     | Update Community                        | ☑ |
|       |            |                                     | Delete Community                        | ☑ |
| **4** | **Member** | _Community Passwords Managment Subsystem_   |View passwords in Categories     | ☒ |
|       |            |_Community Password Category Managment System_| View categories                | ☒ |
|       |            | _Community Managment Subsystem_     | View Community                          | ☑ |