Required Nuget Package:  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.PostgreSQL](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.PostgreSQL.svg?label=Thinktecture.EntityFrameworkCore.PostgreSQL&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.PostgreSQL/) [EXPERIMENTAL]  

# Usage

## SQL Server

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

## PostgreSQL

Register `ThinktectureNpgsqlMigrationsSqlGenerator` with EF.

``` csharp
var services = new ServiceCollection()
   .AddDbContext<DemoDbContext>(builder => builder
                                           ...
                                           .UseNpgsql("conn-string", npgsqlOptions =>
                                                                                    {
                                                                                       npgsqlOptions.UseThinktectureNpgsqlMigrationsSqlGenerator();
                                                                                    })
```

## Use IfExists / IfNotExists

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

On **SQL Server**, the implementation of `IMigrationsSqlGenerator` will be replaced by `ThinktectureSqlServerMigrationsSqlGenerator` (derives from `SqlServerMigrationsSqlGenerator`).

On **PostgreSQL**, the implementation uses `ThinktectureNpgsqlMigrationsSqlGenerator` (derives from `NpgsqlMigrationsSqlGenerator`) and leverages PostgreSQL's native `IF EXISTS` / `IF NOT EXISTS` syntax.
