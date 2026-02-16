Required Nuget Package:  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.PostgreSQL](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.PostgreSQL.svg?label=Thinktecture.EntityFrameworkCore.PostgreSQL&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.PostgreSQL/) [EXPERIMENTAL]  

Adds support for covering indexes with `INCLUDE` columns in migrations. Available on both **SQL Server** and **PostgreSQL**.

# Usage

``` csharp
migrationBuilder.CreateIndex("IX_OrderItems_ProductId", "OrderItems", "ProductId")
                .IncludeColumns("OrderId", "Count");
```
