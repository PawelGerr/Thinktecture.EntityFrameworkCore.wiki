Required Nuget Package:
[![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.Relational.svg?label=Thinktecture.EntityFrameworkCore.Relational&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/)  

# Usage

## 1. Implement `IDbContextSchema`

The `DbContext` has to implement the interface `IDbContextSchema`. The interface provides a new property `Schema` of type `string`. 

```
public class DemoDbContext : DbContext, IDbContextSchema
{
   public string Schema { get; }

   ...

   public DemoDbContext(DbContextOptions<DemoDbContext> options, IDbContextSchema schema = null)
      : base(options)
   {
      Schema = schema?.Schema;
   }
```
> Remarks: Setting the `Schema` in constructor by injecting an instance of `IDbContextSchema` is just an example. You can set the `Schema` in any way you want.

## 2. Register Components

Use extension method `AddSchemaAwareComponents` to register some components so EF "knows" about `IDbContextSchema`.

```
var services = new ServiceCollection()
                         .AddDbContext<DemoDbContext>(builder => builder
                                                                   ...
                                                                   .AddSchemaAwareComponents());
```

## 3. Making Migrations "schema-aware"

Derive from `DbSchemaAwareMigration` and provide a constructor with `IDbContextSchema` as an argument to get the schema injected into migration.

```
public partial class MyMigration : DbSchemaAwareMigration
{
   public MyMigration(IDbContextSchema schema)
      : base(schema)
   {
   }

   ...
}
```

Optional: The `IDbContextSchema` has no effect on the migration history table. Use the EF method `MigrationsHistoryTable` to change the table name and schema.

```
var services = new ServiceCollection() 
                       .AddDbContext<DemoDbContext>(builder => builder
                               .UseSqlServer("conn-string", sqlOptions =>
                                                               {
                                                                   if (schema != null)
                                                                         sqlOptions.MigrationsHistoryTable("__EFMigrationsHistory", schema);
                                                               })
                               ...
```

# Remarks

For the change of the schema at runtime we have to replace some standard EF Core components. The replacement of the components is done in `AddSchemaAwareComponents`.
Following components are replaced:
* `IModelCustomizer` by `DbSchemaAwareModelCustomizer` (derives from `RelationalModelCustomizer`)
* `IModelCacheKeyFactory` by `DbSchemaAwareModelCacheKeyFactory`
* `IMigrationsAssembly` by `DbSchemaAwareMigrationAssembly` (derives from `MigrationsAssembly`)