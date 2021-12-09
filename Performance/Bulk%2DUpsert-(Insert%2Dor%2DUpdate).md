Required Nuget Package: 
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)

Allows bulk-upsert of entities.

* [Enable bulk-upsert support](#enable-bulk-upsert-support)
* [Usage](#usage)
* [Limitations](#limitations)

## Enable bulk-upsert support

Enable bulk-upsert support using extension method `AddBulkOperationSupport`.

``` csharp
var services = new ServiceCollection() 
                       .AddDbContext<DemoDbContext>(builder => builder
                               // SQL Server
                               .UseSqlServer("conn-string", sqlOptions =>
                                                            {
                                                                 sqlOptions.AddBulkOperationSupport();
                                                            })
                               // SQLite
                               //.UseSqlite("conn-string", sqlOptions =>
                               //                          {
                               //                                sqlOptions.AddBulkOperationSupport();
                               //                          })
```

# Usage

Use one of the method overloads `BulkInsertOrUpdateAsync` to bulk-upsert entities.

Use the corresponding implementation of `IBulkInsertOrUpdateOptions` to configure the update of entities.

* SQL Server: `SqlServerBulkInsertOrUpdateOptions`
* SQLite: `SqliteBulkInsertOrUpdateOptions`

``` csharp
List<Customer> customersToUpsert = ...;

// update entities as a whole
await ctx.BulkUpdateAsync(customersToUpsert);

await ctx.BulkInsertOrUpdateAsync(customersToUpsert, propertiesToUpdate: c => new { c.Id });

var options = new SqlServerBulkInsertOrUpdateOptions
              {
                  PropertiesToInsert = EntityPropertiesProvider.From<Customer>(c => new { c.Id, c.FirstName })
                  PropertiesToUpdate = EntityPropertiesProvider.From<Customer>(c => new { c.FirstName })
                  KeyProperties = EntityPropertiesProvider.From<Customer>(c => new { c.Id })
              };
await ctx.BulkInsertOrUpdateAsync(customersToUpsert, options);

await ctx.BulkInsertOrUpdateAsync(new[] { newCustomer, customer },
                                  propertiesToInsert: c => new { c.Id, c.FirstName },
                                  propertiesToUpdate: c => c.FirstName,
                                  propertiesToMatchOn: c => c.Id);
```

## Feature: Insert-only

By providing 0 `PropertiesToUpdate ` the `UPDATE` part is skipped completely.

```csharp
var options = new SqlServerBulkInsertOrUpdateOptions
              {
                  PropertiesToUpdate = EntityPropertiesProvider.Empty
              };
await ctx.BulkInsertOrUpdateAsync(customersToUpsert, options);

await ctx.BulkInsertOrUpdateAsync(new[] { newCustomer, customer },
                                  propertiesToUpdate: x => new { });
```

# Limitations

## Default values

Dependeding on the database you may hit some limitations when using default values. The limitations are applied to both the default values defined using `HasDefaultValueSql` and `HasDefaultValue`.

```csharp
modelBuilder.Entity<Customer>(builder =>
{
    builder.Property(e => e.StringProperyWithSqlDefaultValue).HasDefaultValueSql("'foo'");
    builder.Property(e => e.StringPropertyWithDefaultValue).HasDefaultValue("bar");
});
```

The Entity Framework Core is able to handle default values properly because every entity is handled individually. Generating individual SQL statements during *bulk update* would contradict the whole idea of this feature.

## Shadow Properties

If an entity has [shadow properties](https://docs.microsoft.com/en-us/ef/core/modeling/shadow-properties) then the entity must be attached to the corresponding `DbContext` to be able to access the properties.

## Owned Entity Types

[Owned entity types](https://docs.microsoft.com/en-us/ef/core/modeling/owned-entities) are not supported.