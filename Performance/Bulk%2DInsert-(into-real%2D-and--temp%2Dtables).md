This feature is using some **SQL Server** capabilities.

Required Nuget Package: 
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)

Add support entities or "values" into real tables and temp tables.

# Usage

1) At first we have to add support for bulk insert/temp tables.
``` csharp
var services = new ServiceCollection() 
                       .AddDbContext<DemoDbContext>(builder => builder
                               .UseSqlServer("conn-string", sqlOptions =>
                                                               {
                                                                   sqlOptions.AddTempTableSupport();

                                                                   // alternatively, if no temp-tables are needed
                                                                   // Remarks: "TempTableSupport" includes "BulkOperationSupport" automatically
                                                                   // sqlOptions.AddBulkOperationSupport()
                                                               })
```

2) **[For Custom Temp Tables only]** Before using a temp table with EF Core we have to *introduce* it to our `DbContext` using the extension method `ConfigureTempTable` with desired column type(s).
The extension method returns an instance of `QueryTypeBuilder` for further configuration but most of the time there is no need for that.

> Remarks: For different column types we have to make multiple calls of `ConfigureTempTable`. For example one temp table with `Guid`, the other with `Guid?` (i.e. nullable `Guid`), the third with a `string`, etc.

``` csharp
public class DemoDbContext : DbContext
{
   ...

   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      ...

      modelBuilder.ConfigureTempTable<Guid>();        // introduces a table with 1 column of type Guid
      modelBuilder.ConfigureTempTable<Guid, Guid>();  // intraduces a table with 2 columns
   }
}
```

After introduction of the temp tables we now may use them as often as needed.

3) a) Bulk insert into temp table
When inserting data into a temp table then the interface `ITempTableQuery<T>` is returned instead of returning the `IQueryable<T>` directly. The only reason for *wrapping* the `IQueryable<T>` is so the caller is able to `Dispose` (i.e. `DROP`) the temp table and to close the previously opened connection.

> The `SqlConnection` must be/stay open when working with temp tables. The temp table will be not accessible after the connection has been closed.

``` csharp
public interface ITempTableQuery<T> : IDisposable
{
      IQueryable<T> Query { get; }
}
```

> Remarks: Closing the connection by disposing the `ITempTableQuery<T>` is a good practice especially if the lifetime of the `DbContext` is managed manually. For example, if the temp table is being used during a request of an [ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/) application then *forgetting* to dispose the temp table is not critical in most of the time because the instances of `DbContext` (and the `DbConntection` inside them) are very short-lived and will be disposed of automatically at the end of the request. The disposed `SqlConnection` is added back to internal connection pool and is being *reset* before reuse so the next request don't have access to the temp tables from the previous one.

``` csharp
// 1 column
List<Guid> ids = ...;
using(ITempTableQuery<TempTable<Guid>> tempTableQuery = await ctx.BulkInsertValuesIntoTempTableAsync(ids))
{
    IQueryable<TempTable<Guid>> query = tempTableQuery.Query;
}

// 2 columns
List<(Guid customerId, Guid productId)> tuples = ...;
using(ITempTableQuery<TempTable<Guid,Guid>> tempTableQuery = await ctx.BulkInsertValuesIntoTempTableAsync(tuples))
{
    IQueryable<TempTable<Guid,Guid>> query = tempTableQuery.Query;
}

// entity
List<Customer> customersToInsert = ...;
using(ITempTableQuery<Customer> tempTableQuery = await ctx.BulkInsertIntoTempTableAsync(customersToInsert))
{
    IQueryable<TempTable<Guid>> query = tempTableQuery.Query;
}
```

3) b) Bulk insert into real table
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

# Remarks
* [Shadow Properties](https://docs.microsoft.com/en-us/ef/core/modeling/shadow-properties) are skipped because they are not defined on .NET objects.