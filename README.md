# CompanySolution – Backend and Frontend

.NET 10 Minimal API for managing products, backed by Azure SQL (EF Core), and a Razor Pages frontend that uses it. Based on the [06-backend-frontend](https://github.com/icebeam7/oop-tutorials/tree/main/06-backend-frontend) tutorial.

![Demo](docs/demo.gif)

## Part 1 – Backend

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

## Part 2 – Frontend

- Created the `Frontend.Web` Razor Pages project (`frontend/Frontend.Web`) and added it to the solution.
- Set the API address in `appsettings.Development.json` (`BackendApi:BaseUrl`).
- Added `Models/Product` with validation attributes and `Services/ProductApiClient` (typed `HttpClient`).
- PageModels call the API on the server, so no CORS setup and no project reference to `Backend.Api` are needed.
- Pages in `Pages/Products`:

| Page | Feature |
|---|---|
| `Index` | List products, search by name (`?Query=`), links to Details / Edit / Delete |
| `Details` | Show one product (404 if missing) |
| `Create` | Form with validation, redirects to Details |
| `Edit` | Form pre-filled from the API, sends PUT |
| `Delete` | Confirmation page, deletes only on POST |
| `_ProductFields` | Shared form fields for Create and Edit |

## Run

Terminal 1 – backend:

```bash
cd backend/Backend.Api
dotnet user-secrets set "ConnectionStrings:AzureSql" "<your-connection-string>"
dotnet run
```

Open `http://localhost:5150/swagger`.

Terminal 2 – frontend:

```bash
cd frontend/Frontend.Web
dotnet run
```

Open `http://localhost:5080` and click **Products**.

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

frontend/Frontend.Web
├── Models/          Product (validation attributes)
├── Services/        ProductApiClient
├── Pages/Products/  Index, Details, Create, Edit, Delete, _ProductFields
└── Program.cs       Razor Pages, typed HttpClient registration
```
