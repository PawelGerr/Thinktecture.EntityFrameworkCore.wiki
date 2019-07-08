This feature is using some **SQL Server** capabilities.

Required Nuget Package: 
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)

# Motivation
This section is about searching for entities having a collection of values.

## Use case 1
The first use case is a simple `Contains` check, i.e. something like ...

```
List<Guid> ids = ...;

var customers = dbContext.Customers.Where(c => ids.Contains(c.Id));
```

In the example above EF Core is translating the `Contains` check to `IN` clause: `WHERE Id IN ('id_1', 'id_2', ...)`. 
Most of the time using an `IN` clause is not a problem but when having a big collection then the transmission of a huge SQL statement and parsing of it will have negative impact on the performance.

What if we could *Bulk Insert* the IDs into a temp table to be able to `JOIN` with it!?

## Use case 2

In the second use case we have a collection of tuples, say a collection of `(customerId, productId)`. In this case the method `Contains` can't help us, we have to use a `JOIN` but joining a query with an in-memory-collection (like a `List<>`) will lead to *downloading* all data from database because the `JOIN` will be done in memory.

```
List<(Guid customerId, Guid productId)> tuples = ...;

// can cause performance issues
var orderItems = ctx.OrderItems.Join(tuples,
                                     i => new { i.Order.CustomerId, i.ProductId },
                                     t => new { CustomerId = t.customerId, ProductId = t.productId },
                                     (i, t) => i);
```

Yet again, it would be better to have the tuples in the database to `JOIN` the `OrderItems` with it.

# Usage

The solution for both use cases mentioned above is to *bulk insert* the collection into a temp tables and then perform a `JOIN` with our tables, view or other queries.

At first we have to add support for temp tables.
```
var services = new ServiceCollection() 
                       .AddDbContext<DemoDbContext>(builder => builder
                               .UseSqlServer("conn-string", sqlOptions =>
                                                               {
                                                                   sqlOptions.AddTempTableSupport();
                                                               })
```

Before using a temp table with EF Core we have to *introduce* it to our `DbContext` using the extension method `ConfigureTempTable` with desired column type(s).
The extension method returns an instance of `QueryTypeBuilder` for further configuration but most of the time there is no need for that.

> Remarks: For different column types we have to make multiple calls of `ConfigureTempTable`. For example one temp table with `Guid`, the other with `Guid?` (i.e. nullable `Guid`), the third with a `string`, etc.

```
public class DemoDbContext : DbContext
{
   ...

   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      ...

      modelBuilder.ConfigureTempTable<Guid>();        // for use case 1
      modelBuilder.ConfigureTempTable<Guid, Guid>();  // for use case 2
   }
}
```

After introduction of the temp tables we now may use them as often as needed.

## Solution for *use case 1*

```
List<Guid> ids = ...;

var tempTableQuery = await ctx.BulkInsertTempTableAsync(ids);
var customers = await ctx.Customers
                         .Join(tempTableQuery, c => c.Id, t => t.Column1, (c, t) => c)
                         .ToListAsync();
```


> Remarks: Each call of `BulkInsertTempTableAsync` is using a different temp table name by default so there are no conflicts when using this method multiple times. For more control over temp table creation and the *bulk insert* via `SqlBulkCopy` provide an instance of type `SqlBulkInsertOptions` as the 2nd parameter.

> Hint: Usally, I use `Contains` if the collection has less than 50 values otherwise I use a `JOIN` with a temp table.

## Solution for *use case 2*

```
List<(Guid customerId, Guid productId)> tuples = ...;

var tempTableQuery = await ctx.BulkInsertTempTableAsync(tuples);
var orderItems = await ctx.OrderItems.Join(tempTableQuery,
                                           i => new { i.Order.CustomerId, i.ProductId },
                                           t => new { CustomerId = t.Column1, ProductId = t.Column2 },
                                           (i, t) => i)
                          .ToListAsync();
```
