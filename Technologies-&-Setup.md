# Technologies & Setup

## Technologies

The Simple Password Manager is built using a modern, robust, and maintainable technology stack for both the desktop interface and the backend logic. The technologies are grouped by their roles:

### User Interface
* _**Windows Presentation Foundation (WPF)**_ – a UI framework for creating desktop applications on Windows. Provides tools for building rich, interactive, and responsive user interfaces.
### Backend
* _**.NET**_ – the primary framework for the application’s business logic and backend services.

* _**Three-layer (N-tier) architecture**_ – separates the application into Presentation, Business Logic, and Data Access layers for better maintainability and scalability.

* _**Mediator pattern (MediatR)**_ – simplifies communication between components and reduces direct dependencies.

* _**FluentValidation**_ – a library for implementing robust and expressive validation rules.

* _**AutoMapper**_ – used for mapping objects between layers efficiently.

* _**REST API**_ – backend exposes endpoints for internal communication and potential future extensions.
### Database
* _**PostgreSQL**_ – relational database management system for storing encrypted password data.

* _**Repository pattern**_ – abstracts data access logic, providing a clean separation between business logic and data storage.

* _**Entity Framework Core**_ – ORM for interacting with the PostgreSQL database using .NET objects.
### Testing
* _**xUnit**_ – unit testing framework for writing and running automated tests to ensure application correctness and reliability.

* _**MoQ**_ – a popular mocking library for .NET used to create mock objects for interfaces and dependencies. It simplifies testing by allowing you to simulate behavior of components and verify interactions. Ideal for typical unit testing scenarios with public interfaces and classes.

## Architecture Overview

### WPF Client (Frontend Layer)

The WPF project serves as the frontend of the application, providing a desktop user interface for managing stored passwords. It communicates with the backend through HTTP requests to the Web API, while all business logic and database operations remain on the backend side.

### Backend Architecture Overview

The backend of the Simple Password Manager is built using a three-layer (N-tier) architecture to ensure maintainability, scalability, and separation of concerns. The backend is divided into three main layers: the Presentation Layer (Web API project), the Business Logic Layer (BLL) (application services and rules), and the Data Access Layer (DAL) (database operations and persistence). Each layer has clearly defined responsibilities, allowing the backend to be more modular, testable, and easier to extend in the future.

_**1. Web API Project (Backend Presentation Layer)**_

The Web API Project serves as the presentation layer of the backend. It acts as the main entry point for all requests from client applications. Its primary role is to receive requests, forward them to the Business Logic Layer (BLL), and return responses.

**Key Folders:**

| Folder        | Description                                                                 |
|---------------|-----------------------------------------------------------------------------|
| Controllers/  | Contains API controllers that handle incoming HTTP requests and route them to BLL services. |
| Middleware/   | Contains custom middleware components for cross-cutting concerns such as logging, error handling, and authentication. |
| Extensions/   | Contains helper and extension methods used across the API.                 |

_**2. Business Logic Layer (BLL)**_

The BLL contains the core business logic of the application. It processes requests from the Web API, applies application rules, and coordinates interactions with the Data Access Layer (DAL). The BLL implements the Mediator pattern (MediatR) to handle commands and queries, uses FluentValidation for data validation, and AutoMapper for mapping between objects.

**Key Folders:**

| Folder       | Description                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Constants/   | Contains constant values used across the business logic.                    |
| Commands/    | Contains MediatR command handlers for operations that change state.         |
| Queries/     | Contains MediatR query handlers for read-only operations.                   |
| DTOs/        | Data Transfer Objects used to pass data between layers.                     |
| Interfaces/  | Contains service interfaces defining contracts for BLL components.          |
| Mapping/     | Contains AutoMapper profiles for object mapping.                            |
| Validators/  | Contains FluentValidation validators for input data.                        |
| Services/    | Contains core business services used by commands and queries.               |

_**3. Data Access Layer (DAL)**_

The DAL handles all database operations and data persistence. It uses Entity Framework Core and the Repository pattern to abstract direct database access from the Business Logic Layer (BLL). DAL is responsible for CRUD operations, secure storage of sensitive data, and database migrations.

**Key Folders:**

| Folder       | Description                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Entities/    | Contains entity classes representing database tables.                       |
| Enums/       | Contains enumeration types used in the database and BLL.                    |
| Data/        | Contains the DbContext class and database configuration.                    |
| Repositories/| Contains repository classes for interacting with the database.             |
| Migrations/  | Contains EF Core migration files for database schema changes.               |

```mermaid
sequenceDiagram
    User->>WPF Layer: Interacts with UI
    WPF Layer->>Web API: Sends request
    Web API->>BLL: Forward to Command/Query
    BLL->>DAL: Request data
    DAL->>Database: Query
    Database-->>DAL: Data
    DAL-->>BLL: Data
    BLL-->>Web API: Processed result
    Web API-->>WPF Layer: Response
    WPF Layer-->>User: Display result