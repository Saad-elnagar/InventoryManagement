# Inventory Management System

A web-based inventory management application built with **C#**, **ASP.NET Core MVC**, **Entity Framework Core**, and **SQL Server**. The project helps businesses manage inventory operations in one place, from product and supplier records to purchases, sales, stock movements, and reporting.

> **Project focus:** backend development, layered architecture, relational data modeling, and practical inventory workflows.

## Overview

Inventory data is connected to day-to-day business operations. This application brings core inventory workflows together so users can maintain catalog data, record purchases and sales, monitor stock levels, and review operational reports.

## Key Features

- **Product and category management** — organize inventory items and their categories.
- **Supplier and customer management** — maintain business partner records.
- **Purchasing and sales workflows** — record purchases and sales with their associated line items.
- **Stock tracking** — track inventory quantities and record stock movements.
- **Low-stock monitoring** — identify products that need replenishment.
- **Search and pagination** — navigate product data more efficiently.
- **Reports and dashboard** — review inventory and business activity.
- **AI-assisted inventory queries** — an optional read-only chat assistant answers natural-language questions about inventory data using Google Gemini.
- **Role-based access** — Admin, Manager and Employee roles restrict management features.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Language and framework | C#, ASP.NET Core MVC |
| Data access | EF Core, LINQ, Repository and Unit of Work |
| Database | Microsoft SQL Server |
| Architecture | Layered architecture (Web, Business Logic, Data Access) |
| Authentication | ASP.NET Core Identity, JWT bearer tokens in an HTTP-only cookie |
| UI | Razor Views, HTML, CSS, JavaScript |
| AI assistant | Google Gemini API (optional) |
| Containerization | Docker |
| Tests | xUnit, Moq, 31 unit tests over the business logic layer |

## Architecture

The solution separates presentation, business logic, and data access. Dependencies point inward: the web project depends on the BLL, and the BLL depends on the DAL.

```mermaid
flowchart TD
  WEB["InventoryManagementSystem<br/>ASP.NET Core MVC<br/>controllers, Razor views, JWT auth"] --> BLL["InventoryManagementSystem.BLL<br/>services, DTOs, validation, AI assistant"]
  BLL --> DAL["InventoryManagementSystem.DAL<br/>EF Core entities, DbContexts, repositories, Unit of Work"]
  DAL --> DB[("SQL Server<br/>ApplicationDbContext + AuthDbContext")]
  WEB -.-> AI["Google Gemini API<br/>read-only inventory questions"]
  TESTS["InventoryManagementSystem.Tests<br/>xUnit + Moq"] --> BLL
```

- **Web layer:** MVC controllers, views, application configuration, JWT issuing and validation, and user-facing workflows.
- **Business Logic Layer (BLL):** application services, DTOs, business rules such as stock validation and rollback, report generation, and the AI assistant.
- **Data Access Layer (DAL):** EF Core entities, `ApplicationDbContext`, `AuthDbContext`, repositories, and Unit of Work.
- **Tests:** unit tests for the BLL services with mocked repositories.

### Purchase and sales flow

Purchases increase stock, sales decrease it, and every movement is recorded in `StockMovements` inside the same transaction, so the stock ledger and the quantity on the product never disagree.

```mermaid
sequenceDiagram
  actor User
  participant Web as MVC controller
  participant Service as PurchaseService / SaleService
  participant UoW as Unit of Work
  participant DB as SQL Server

  User->>Web: Submit purchase or sale
  Web->>Service: CreateAsync(dto)
  Service->>Service: Validate supplier/customer and items
  Service->>Service: Check stock (sale only)
  Service->>UoW: Begin transaction
  Service->>DB: Insert document and line items
  Service->>DB: Update Product.StockQuantity
  Service->>DB: Insert StockMovement
  alt validation fails
    Service->>UoW: Rollback
    UoW-->>Web: BusinessRuleException
    Web-->>User: Error message, nothing saved
  else success
    Service->>UoW: Commit
    UoW-->>Web: Saved document
    Web-->>User: Confirmation and updated stock
  end
```

## Project structure

```text
InventoryManagement/
├── InventoryManagementSystem/          # ASP.NET Core MVC application
├── InventoryManagementSystem.BLL/      # Business logic, services, DTOs, AI assistant
├── InventoryManagementSystem.DAL/      # EF Core entities, DbContexts, repositories, migrations
├── InventoryManagementSystem.Tests/    # xUnit test project
├── InventoryManagement.sln
└── INVENTORY_AI_SETUP.md               # Gemini assistant setup
```

## AI Inventory Assistant

The application includes an optional, **read-only** AI chat assistant for questions about inventory and business activity. With a Gemini API key configured, it can answer questions such as low-stock products, product stock, sales and purchase summaries, recent stock movements, suppliers, customers, and categories.

The assistant is designed to query application data; its tools do not create, update, or delete inventory records. It is available to users in the Admin and Manager roles at `/InventoryAi`.

See [INVENTORY_AI_SETUP.md](INVENTORY_AI_SETUP.md) for setup and configuration.

## Getting Started

### Prerequisites

- .NET 10 SDK
- Microsoft SQL Server (local instance, container, or SQL Server Express)
- `dotnet-ef` tool for database migrations:

```bash
dotnet tool install --global dotnet-ef
```

### 1. Clone the repository

```bash
git clone https://github.com/Saad-elnagar/InventoryManagement.git
cd InventoryManagement
```

### 2. Configure the database connection

`InventoryManagementSystem/appsettings.json` ships with a placeholder connection string. Override it locally instead of editing the committed file:

```bash
dotnet user-secrets init --project InventoryManagementSystem/InventoryManagementSystem.csproj
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost,1433;Database=InventoryManagementDB;User Id=sa;Password=YOUR_PASSWORD;TrustServerCertificate=True" --project InventoryManagementSystem/InventoryManagementSystem.csproj
```

### 3. Create the database schema

The schema is defined by EF Core migrations in `InventoryManagementSystem.DAL/Migrations`. Apply both contexts:

```bash
dotnet ef database update --context ApplicationDbContext --project InventoryManagementSystem.DAL --startup-project InventoryManagementSystem
dotnet ef database update --context AuthDbContext --project InventoryManagementSystem.DAL --startup-project InventoryManagementSystem
```

The first command creates the inventory tables. The second creates the identity tables (in their own migrations history table) and the application seeds the Admin, Manager and Employee roles on startup.

### 4. Set the JWT signing key

The application reads `Jwt:Key` at startup and refuses to start when it is missing. The committed value is a placeholder, so set a real key of at least 32 bytes:

```bash
dotnet user-secrets set "Jwt:Key" "YOUR_LONG_RANDOM_SIGNING_KEY_AT_LEAST_32_BYTES" --project InventoryManagementSystem/InventoryManagementSystem.csproj
```

### 5. (Optional) Configure the AI assistant

Set a Gemini API key if you want the inventory assistant to answer questions:

```bash
dotnet user-secrets set "Gemini:ApiKey" "YOUR_GEMINI_API_KEY" --project InventoryManagementSystem/InventoryManagementSystem.csproj
```

Without a key the assistant reports that it is not configured; the rest of the application works normally.

### 6. Run the application

```bash
dotnet run --project InventoryManagementSystem/InventoryManagementSystem.csproj
```

Then open the HTTPS URL printed in the console. The first page you get is the login page.

### 7. Create the first user

Registration is open at `/Account/Register`. A new account is created with the **Employee** role, which covers the day-to-day inventory screens. Admin-only screens (user management, role changes) need an Admin, and the application seeds roles but not a user, so promote the first account once with SQL:

```sql
INSERT INTO AspNetUserRoles (UserId, RoleId)
SELECT u.Id, r.Id
FROM AspNetUsers u CROSS JOIN AspNetRoles r
WHERE u.Email = 'you@example.com' AND r.Name = 'Admin';
```

## Running with Docker

`compose.yaml` builds the application image and expects three values from the environment. None of them are stored in the repository:

```bash
export INVENTORY_DB_CONNECTION="Server=host.docker.internal,1433;Database=InventoryManagementDB;User Id=sa;Password=YOUR_PASSWORD;TrustServerCertificate=True"
export INVENTORY_JWT_KEY="YOUR_LONG_RANDOM_SIGNING_KEY_AT_LEAST_32_BYTES"
export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"   # optional

docker compose up --build
```

The application is then available on `http://localhost:8080`. The container does not include SQL Server, so the database must be reachable from the container and the migrations from step 3 must already be applied.

## Tests

```bash
dotnet test InventoryManagement.sln
```

The test project covers the business logic layer with mocked repositories: purchase and sale stock changes, transaction rollback on invalid input, stock movement rules, product and category validation, supplier and customer deletion rules, and the daily report totals. The same command runs in CI on every push (`.github/workflows/tests.yml`).

## What This Project Demonstrates

- Building an ASP.NET Core MVC application in C#.
- Separating UI, business logic, and data access responsibilities.
- Working with SQL Server, EF Core migrations, and relational modeling.
- Organizing data access with Repository and Unit of Work patterns.
- Enforcing business rules in a service layer with explicit transactions and rollback.
- Writing unit tests for business rules with xUnit and Moq.
- Implementing search, pagination, reporting, role-based access, and an optional AI integration.

## Future Improvements

Potential next steps include controller-level and integration tests, coverage reporting in CI, and deployment documentation for a hosted environment.

## Author

**Saad Elnagar**

- GitHub: [Saad-elnagar](https://github.com/Saad-elnagar)
- Project repository: [InventoryManagement](https://github.com/Saad-elnagar/InventoryManagement)
