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
| **User Managment**                 | Responsible for creating new users, editing users, assigning roles                                          |
| **Passwords Edit Subsystem**       | Provides adding, editing, searching, and deleting passwords, as well as convenient access to them.          |
| **Passwords Categories Subsystem** | Allows grouping passwords into categories (banking, social networks, education, etc.) for user convenience. |
| **Security Subsystem**             | Implements data encryption, user authentication, and access control to passwords.                           |

## Roles and subsystems correlation table

| **№** |  **Role**  |         **Subsystem**             |             **Description**               |
|-------|------------|-----------------------------------|-------------------------------------------|
| **1** | **User**   | _Accounts Managment Subsystem_    | Log in                                    |
|       |            |                                   | Log out                                   |
|       |            |                                   | Create Personal Account                   |
|       |            |                                   | Create Community Account                  |
| **2** | **Admin**  | _Accounts Managment Subsystem_    | Log in                                    |
|       |            |                                   | Log out                                   |
|       |            | _User Managment Subsystem_        | Update User: set role                     |
|       |            |                                   | View Users: view users and details about them|
|       |            | _Passwords Managment Subsystem_   | Create Password in Private Category: set email, phone number, password, username|
|       |            |                                   | Create Password in Public Category: set email, phone number, password, username|
|       |            |                                   | Update Password in Private Category: set email, phone number, password, username|
|       |            |                                   | Update Password in Public Category: set email, phone number, password, username|
|       |            |                                   | Delete Password in Private Category       |
|       |            |                                   | Delete Password in Public Category        |
|       |            |                                   | View credentials in private and public categories|
|       |            |_Password Category Managment System_| Create Private Category: set title        |
|       |            |                                   | Create Public Category: set title         |
|       |            |                                   | Update Public Category: set title         |
|       |            |                                   | Update Private Category: set title        |
|       |            |                                   | Delete Public Category                    |
|       |            |                                   | Delete Private Category                   |
|       |            |                                   | View categories (private and public)      |
| **3** | **Owner**  | _Accounts Managment Subsystem_    | Log in                                    |
|       |            |                                   | Log out                                   |
|       |            |                                   | Create account                            |
|       |            | _User Managment Subsystem_        | Delete User                               |
|       |            |                                   | Create User: set name, surname, email,    | 
|       |            |                                   | Update User: set role                     |
|       |            |                                   | View users: Allows the owner of the community to view the list of registered users within the community.|
|       |            | _Passwords Managment Subsystem_   | Create Password in Private Category: set email, phone number, password, username|
|       |            |                                   | Create Password in Public Category: set email, phone number, password, username|
|       |            |                                   | Update Password in Private Category: set email, phone number, password, username|
|       |            |                                   | Update Password in Public Category: set email, phone number, password, username|
|       |            |                                   | Delete Password in Private Category       |
|       |            |                                   | Delete Password in Public Category        |
|       |            |                                   | View in Private and Public Categories     |
|       |            |_Password Category Managment System_| Create Public Category: set title         |
|       |            |                                   | Create Private Category: set title        |
|       |            |                                   | Update Public Category: set title         |
|       |            |                                   | Update Private Category: set title        |
|       |            |                                   | Delete Public Category                    |
|       |            |                                   | Delete Private Category                   |
|       |            |                                   | View categories (private and public)      |
| **4** | **Member** | _Passwords Managment Subsystem_   | Create Password in Private Category: set email, phone number, password, username|
|       |            |                                   | Update Password in Private Category: set email, phone number, password, username|
|       |            |                                   | Delete Password in Private Category       |
|       |            |                                   | View passwords in Private and Public Categories|
|       |            | _Accounts Managment Subsystem_    | Log in                                    |
|       |            |                                   | Log out                                   |
|       |            |_Password Category Managment System_| View categories                           |
|       |            |                                   | Create Private Category: set title        |