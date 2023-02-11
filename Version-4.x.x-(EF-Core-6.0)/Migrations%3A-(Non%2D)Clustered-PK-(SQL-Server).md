This feature is using **SQL Server** capabilities.

# Usage

``` csharp
migrationBuilder.AddPrimaryKey("PK_Customers", "Customers", "Id")
                .IsClustered(true);
```
