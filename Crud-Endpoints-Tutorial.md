## Creating Product CRUD Endpoints

You can create backend crud endpoints using `dotnet efn crud` command but you need to create entity then add it to `AppDbContext` and add new migration then run the command.
For frontend you need to create RTK Query endpoints and crud pages.


### Backend

#### Entity

Create a new entity class in the `Source/Data/Entities` folder. For example, `Product.cs`:

```csharp
public class Product : AuditableEntity<Guid>
{
    public string Name { get; set; } = null!;
    public string Description { get; set; } = null!;
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public bool IsActive { get; set; }
}
```

#### AppDbContext

Add Products property to `AppDbContext` class:

```csharp
public DbSet<Product> Products { get; set; }
```

#### Add New Migration

Go to `Source` directory and run the following command to add a new migration:

```bash
dotnet ef migrations add AddProduct
```

#### Generate Crud Endpoints

In `Source` directory, run the following command to generate CRUD endpoints:

```bash
dotnet efn crud -n Product -pn Products -e Product -dc AppDbContext -auth true
```
Command Explanation:

- `-n Product`: Specifies the name used for endpoint classes (e.g., ProductCreateEndpoint, ProductUpdateEndpoint, etc.)
- `-pn Products`: Matches the DbSet property name defined in AppDbContext (public DbSet<Product> Products { get; set; })
- `-e Product`: Specifies the entity class name that was created in Data/Entities folder
- `-dc AppDbContext`: Specifies the DbContext class name that contains the entity DbSet
- `-auth true`: Enables permission-based authorization for all generated endpoints

The command will generate the following group and endpoints files in the Features/Products folder and add permissions to Allow and PermissionDefinitionProvider classes:

- `ProductsGroup.cs`: Defines the group for all product endpoints
- `ProductCreateEndpoint.cs`: POST /api/v1/products 
- `ProductUpdateEndpoint.cs`: PUT /api/v1/products/{id}
- `ProductGetEndpoint.cs`: GET /api/v1/products/{id}
- `ProductListEndpoint.cs`: GET /api/v1/products
- `ProductDeleteEndpoint.cs`: DELETE /api/v1/products/{id}
- `Modify Allow.cs`: Adds permissions to Allow class
- `Modify PermissionDefinitionProvider.cs`: Define permissions in PermissionDefinitionProvider.Define method

Each endpoint will include:
- Request/response DTOs
- Validation class
- Entity mapping
- Database operations
- Permission-based authorization

Now you can run the project with `dotnet run` and test the endpoints.

Default credentials:
- Username: admin
- Password: Admin#123

### Frontend

#### Create RTK Query Endpoints

Create a products directory in the `frontend/web/store/api`, under products directory create dto folder and products-api.ts file.
For reference, check the `frontend/web/store/api/users` directory.

#### Create Crud Pages

Create crud pages in the `frontend/web/app/(defaults)/products` directory.
For reference, check the `frontend/web/app/(defaults)/users` directory.


