Adds support for `TRUNCATE TABLE`.

# Configuration

Add support for truncating tables.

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
await ctx.TruncateTableAsync<Customer>();
```
