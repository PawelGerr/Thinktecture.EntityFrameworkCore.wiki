Required Nuget Package: 
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)

Add support entities or "values" into real tables and temp tables.

* [Configuration](#configuration)
* [Usage](#usage)
  * [Primary Key](#primary-key)
* [Limitations](#limitations)

# Configuration

1) At first we have to add support for bulk insert/temp tables.
``` csharp
var services = new ServiceCollection() 
                       .AddDbContext<DemoDbContext>(builder => builder
                               // SQL Server
                               .UseSqlServer("conn-string", sqlOptions =>
                                                            {
                                                                 sqlOptions.AddTempTableSupport();

                                                                 // alternatively, if no temp-tables are needed
                                                                 // Remarks: "TempTableSupport" includes "BulkOperationSupport" automatically
                                                                 // sqlOptions.AddBulkOperationSupport();
                                                               })
                               // SQLite
                               //.UseSqlite("conn-string", sqlOptions =>
                               //                             {
                               //                                  sqlOptions.AddTempTableSupport();
                               //                             })
```

2) **[For Custom Temp Tables only]** Before using a temp table with EF Core we have to *introduce* it to our `DbContext` using the extension method `ConfigureTempTable` with desired column type(s).
The extension method returns an instance of `EntityTypeBuilder<TEntity>` for further configuration if necessary.

> Remarks: For different column types we have to make multiple calls of `ConfigureTempTable`. For example one temp table with `Guid`, the other with `Guid?` (i.e. nullable `Guid`), the third with a `string`, etc.

The temp-table entities are "key-less" by default, i.e. they have no primary key.

``` csharp
public class DemoDbContext : DbContext
{
   ...

   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      ...

      modelBuilder.ConfigureTempTable<Guid>(isKeyless: true); // introduces a table with 1 column of type Guid
      modelBuilder.ConfigureTempTable<Guid, Guid>();          // intraduces a table with 2 columns
      modelBuilder.ConfigureTempTableEntity<MyTempTable>();   // custom type with N columns
   }
}
```

After introduction of the temp tables we now may use them as often as needed.

# Usage

## a) Bulk insert into a Temp Table
When inserting data into a temp table then the interface `ITempTableQuery<T>` is returned instead of returning the `IQueryable<T>` directly. The only reason for *wrapping* the `IQueryable<T>` is so the caller is able to `Dispose` (i.e. `DROP`) the temp table and to close the previously opened connection.

> Remarks: The `SqlConnection`/`SqliteConnection` is opened before creation of a temp table automatically. The connection must stay open the whole time becase a temp table becomes not accessible after the connection has been closed.

``` csharp
public interface ITempTableQuery<T> : IDisposable
{
      IQueryable<T> Query { get; }
}
```

There are multiple overload methods to create a new temp table.

``` csharp
// 1 column
List<Guid> ids = ...;
await using ITempTableQuery<TempTable<Guid>> tempTableQuery = await ctx.BulkInsertValuesIntoTempTableAsync(ids);

IQueryable<TempTable<Guid>> query = tempTableQuery.Query;


// 2 columns
List<(Guid customerId, Guid productId)> tuples = ...;
await using ITempTableQuery<TempTable<Guid,Guid>> tempTableQuery = await ctx.BulkInsertValuesIntoTempTableAsync(tuples);

IQueryable<TempTable<Guid,Guid>> query = tempTableQuery.Query;


// custom entity
List<Customer> customersToInsert = ...;
await using ITempTableQuery<Customer> tempTableQuery = await ctx.BulkInsertIntoTempTableAsync(customersToInsert);

IQueryable<TempTable<Guid>> query = tempTableQuery.Query;
```
> Remarks: Closing the connection by disposing the `ITempTableQuery<T>` is a good practice especially if the lifetime of the `DbContext` is managed manually. On the other side, if the temp table is being used during a request of an [ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/) application then *forgetting* to dispose the temp table is not critical in most cases because the instances of `DbContexts` (and the `DbConntections` inside them) are very short-lived and will be disposed of automatically at the end of the request. After that, the disposed `DbConnection` is added back to internal connection pool and is being *reset* before reuse so the next request don't have access to the temp tables from the previous one.


### Primary Key

By default, a primary key is created if the corresponding entity has a primary key defined. Use `ITempTableBulkInsertOptions` to change this behavior.

``` csharp
var options = new SqlServerTempTableBulkInsertOptions
{ 
    PrimaryKeyCreation = PrimaryKeyPropertiesProviders.EntityTypeConfiguration // default
};
await ctx.BulkInsertAsync(customersToInsert, options);
```

Alternatives are:
* `PrimaryKeyPropertiesProviders.None`: No primary key is created.
* `PrimaryKeyPropertiesProviders.AdaptiveEntityTypeConfiguration`: Creates a primary key according to the configuration of the entity. Properties are skipped which are not part of the actual temp table.
* `PrimaryKeyPropertiesProviders.AdaptiveForced`: Creates a primary key according to the configuration of the entity. If the entity is keyless then all its properties are used for creation of the primary key. Columns which are not part of the actual temp table are skipped.
* A custom implementation of `IPrimaryKeyPropertiesProvider`.


When using this feature with **MS SQL Server** then you can specify **when** the primary key should be created: `BeforeBulkInsert` or `AfterBulkInsert` (default).

``` csharp
var options = new SqlServerTempTableBulkInsertOptions
{ 
    MomentOfPrimaryKeyCreation = MomentOfSqlServerPrimaryKeyCreation.AfterBulkInsert // default
};
await ctx.BulkInsertAsync(customersToInsert, options);
```

## b) Bulk insert into a "real" Table

Bulk insert of entities into a "real" (i.e. non-temp) table works virtually the same as with temp table.

``` csharp
// entity as a whole
List<Customer> customersToInsert = ...;
await ctx.BulkInsertAsync(customersToInsert);

// only "Id" has to be sent to the DB
// alternative ways to specify the column(s):
// * c => new { c.Id }
// * c => c.Id
// * new SqlBulkInsertOptions { EntityMembersProvider = EntityMembersProvider.From<Customer>(c => new { c.Id })}
await ctx.BulkInsertAsync(customersToInsert, c => new { c.Id });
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

The usual means of Entity Framework Core for inserting entities is able to handle the default values properly because every entity is handled individually. Generating individual SQL statements during *bulk insert* would contradict the whole idea of this feature.

Possible solutions:
* Provide all values explicitly (i.e. don't depend on the database or EF to set default values)
* Don't insert entities as a whole, skip the properties with default values (see section [Bulk insert into a "real" Table](#b\)-bulk-insert-into-a-"real"-table) to know how to specify properties to insert)
* Use the usual means of Entity Framework Core to insert entities with default values

### MS SQL Server

It is not possible to trigger the default value constraint of the SQL Server if the column is `NOT NULL`

* If the corresponding .NET-Property is a reference type (like a `string`) then `SqlBulkCopy` will throw a `InvalidOperationException` with a message `Column 'MyStringColumn' does not allow DBNull.Value.`
* If the corresponding .NET-Property is a (non-Nullable) struct (like an `int`) then the value is written to the database as-is, i.e. if the .NET-value is `0` then `0` is written into database. The same is true for a `Guid`, i.e. an empty `Guid` stays `00000000-0000-0000-0000-000000000000`.

If the column allows `NULL` then .NET-Value `null` will trigger the default value constraint, i.e. we get the expected result.

### SQLite

With SQLite the default value constraint doesn't trigger when trying to send `null / NULL / DBNull.Value` to both `NULL` and `NOT NULL` columns. The only way to trigger the constraint is not to insert the corresponding property alltogether. (see section [Bulk insert into a "real" Table](#b\)-bulk-insert-into-a-"real"-table) to know how to specify properties to insert)

## Shadow Properties

If an entity has [shadow properties](https://docs.microsoft.com/en-us/ef/core/modeling/shadow-properties) then then the entity must be attached to the corresponding `DbContext` to be able to access the properties.

## Owned Entity Types

[Owned entity types](https://docs.microsoft.com/en-us/ef/core/modeling/owned-entities) are not supported.