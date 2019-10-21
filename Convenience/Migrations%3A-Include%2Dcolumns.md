This feature is using **SQL Server** capabilities.

Required Nuget Package:
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  

# Usage

``` csharp
migrationBuilder.CreateIndex("IX_OrderItems_ProductId", "OrderItems", "ProductId")
                .IncludeColumns("OrderId", "Count");
```