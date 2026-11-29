# Buy&Go · Backend (purchasing system API)

The REST API behind **Buy&Go**, a purchasing system that runs from supplier to purchase order to accounting entry. It also sends those entries to a separate accounting service. This was a team project at Universidad APEC (2025). The React client lives in [BuyAndGo_Frontend](https://github.com/ElpidioG/BuyAndGo_Frontend).

![Purchase orders in the Buy&Go client](docs/purchase-orders.png)

**Stack:** C# · ASP.NET Core 8 Web API · Entity Framework Core · SQL Server (Azure SQL) · Swagger · GitHub Actions · Azure App Service

## What it does

- CRUD endpoints for every purchasing entity: suppliers, departments, items, units of measure, purchase orders and their line items
- Builds accounting entries from purchase orders, validates them on the server, groups them by order and posts them to the external accounting service
- Interactive API documentation with Swagger UI
- CORS set up for the React frontend, locally and on Azure

## My part

- Set up CI/CD: the GitHub Actions workflow that builds the API and deploys it to Azure
- Configured the API: CORS, Swagger, and moving the database to the cloud
- Built purchase orders end to end: controller, models and the React page
- Built the accounting-entries integration: validation, grouping and posting to the accounting service

## API

| Resource | Controller |
| --- | --- |
| Suppliers | `ProveedoresController` |
| Departments | `DepartamentosController` |
| Items | `ArticulosController` |
| Units of measure | `UnidadesMedidasController` |
| Purchase orders | `OrdenComprasController` |
| Purchase order lines | `DetalleOrdenComprasController` |
| Accounting entries | `AsientosContablesController` |

37 endpoints in total. Run the project and open `/swagger` to try them.

## Run locally

Requires the .NET 8 SDK and a SQL Server database.

1. Clone the repo.
2. Set the connection string. Don't put a real password in `appsettings.json`; keep it in .NET user secrets instead:
   ```bash
   dotnet user-secrets init
   dotnet user-secrets set "ConnectionStrings:ConexionSql" "Server=...;Database=BuyAndGo;User ID=...;Password=..."
   ```
3. Start the API:
   ```bash
   dotnet run
   ```
4. Open `https://localhost:<port>/swagger`.

## Project structure

```
Controllers/   one controller per entity
Models/        EF Core entities
DTOs/          data sent to the accounting service
Contexts/      ConexionDB (DbContext)
Program.cs     services, CORS, Swagger
```

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
