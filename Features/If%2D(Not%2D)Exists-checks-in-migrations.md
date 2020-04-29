This feature is using **SQL Server** capabilities.

Required Nuget Package:
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  

# Usage

Register `ThinktectureSqlServerMigrationsSqlGenerator` with EF.

``` csharp
var services = new ServiceCollection()
   .AddDbContext<DemoDbContext>(builder => builder
                                           ...
                                           .UseSqlServer("conn-string", sqlOptions =>
                                                                                    {
                                                                                       sqlOptions.UseThinktectureSqlServerMigrationsSqlGenerator();
                                                                                    })
```

Use `IfExists` or `IfNotExists` to add checks to operations.

``` csharp
migrationBuilder.CreateIndex("IX_OrderItems_ProductId", "OrderItems", "ProductId").IfNotExists();
```


# Supported operations

* `CreateTable` - `IfNotExists`
* `DropTable` - `IfExists`
* `AddColumn` - `IfNotExists`
* `DropColumn` - `IfExists`
* `CreateIndex` - `IfNotExists`
* `DropIndex` - `IfExists`
* `AddUniqueConstraint` - `IfNotExists`
* `DropUniqueConstraint` - `IfExists`

# Remarks
The implementation of `IMigrationsSqlGenerator` will be replaced by `ThinktectureSqlServerMigrationsSqlGenerator` (derives from `SqlServerMigrationsSqlGenerator`)