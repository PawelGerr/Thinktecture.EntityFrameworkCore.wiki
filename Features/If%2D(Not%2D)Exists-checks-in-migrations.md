Required Nuget Package:
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  

# Usage

Register `ThinktectureSqlServerMigrationsSqlGenerator` with EF.

```
var services = new ServiceCollection()
   .AddDbContext<DemoDbContext>(builder => builder
                                           ...
                                           .ReplaceService<IMigrationsSqlGenerator, ThinktectureSqlServerMigrationsSqlGenerator>());
```

Use `IfExists` or `IfNotExists` to add checks to operations.

```
migrationBuilder.CreateIndex("IX_OrderItems_ProductId", "OrderItems", "ProductId").IfNotExists();
```


# Supported operations

* `CreateTable` - `IfNotExists`
* `AddColumn` - `IfNotExists`
* `DropColumn` - `IfExists`
* `CreateIndex` - `IfNotExists`
* `DropIndex` - `IfExists`
