Required Nuget Package: 
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)

Adds support to delete multiple entities matching specified condition.

# Configuration

Add support for bulk delete.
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
                               //                             {
                               //                                  sqlOptions.AddBulkOperationSupport();
                               //                             })
```

# Usage

``` csharp
// delete customers with specific condition
var affectedRows = await ctx.Customers
                            .Where(c => c.FirstName == "Customer To Delete")
                            .BulkDeleteAsync();

// delete customers with specified Ids
List<Guid> customerIds = ...;

await using var tempTable = await ctx.BulkInsertValuesIntoTempTableAsync(customerIds);
IQueryable<Guid> customerIdsQuery = tempTable.Query;

var affectedRows = await ctx.Customers
                            .Where(c => customerIdsQuery.Contains(c.Id))
                            .BulkDeleteAsync();
```
