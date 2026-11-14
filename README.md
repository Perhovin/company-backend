# CompanySolution – Backend (Part 1)

.NET 10 Minimal API for managing products, backed by Azure SQL (EF Core). Based on the [06-backend-frontend](https://github.com/icebeam7/oop-tutorials/tree/main/06-backend-frontend) tutorial.

![Demo](docs/demo.gif)

## What was done

- Created the `CompanySolution` solution and the `Backend.Api` Minimal API project (`backend/Backend.Api`).
- Added Swagger UI (`Swashbuckle.AspNetCore`) for testing endpoints in the browser.
- Stored the Azure SQL connection string in .NET Secret Manager (`ConnectionStrings:AzureSql`); nothing sensitive is in the repo.
- Configured EF Core (`Microsoft.EntityFrameworkCore.SqlServer`) with `AppDbContext`.
- Built the layers: `Models/Product`, `Services/IProductService` + `ProductService`, `Endpoints/ProductEndpoints`.
- Exposed CRUD and search endpoints:

| Method | Route | Result |
|---|---|---|
| GET | `/api/products` | 200 list of products |
| GET | `/api/products/{id}` | 200 / 404 |
| POST | `/api/products` | 201 |
| PUT | `/api/products/{id}` | 200 / 404 |
| DELETE | `/api/products/{id}` | 204 / 404 |
| GET | `/api/products/search?query=` | 200 / 400 if empty |

## Run

```bash
cd backend/Backend.Api
dotnet user-secrets set "ConnectionStrings:AzureSql" "<your-connection-string>"
dotnet run
```

Open `https://localhost:<port>/swagger`.

## Screenshots (Swagger UI)

| | |
|---|---|
| ![Overview](docs/screenshots/01-swagger-overview.png) **Endpoints overview** | ![GET all](docs/screenshots/02-get-all-products.png) **GET /api/products - 200** |
| ![POST](docs/screenshots/03-post-create-201.png) **POST /api/products - 201 Created** | ![DELETE](docs/screenshots/04-delete-204.png) **DELETE /api/products/{id} - 204** |
| ![404](docs/screenshots/05-get-after-delete-404.png) **GET after delete - 404** | ![Search](docs/screenshots/06-search.png) **GET /api/products/search - 200** |
| ![PUT](docs/screenshots/07-put-update-200.png) **PUT /api/products/{id} - 200** | |

## Structure

```
backend/Backend.Api
├── Data/        AppDbContext
├── Models/      Product
├── Services/    IProductService, ProductService
├── Endpoints/   ProductEndpoints
└── Program.cs   DI, Swagger, endpoint registration
```
