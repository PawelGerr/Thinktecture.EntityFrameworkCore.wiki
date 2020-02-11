Required Nuget Package:
[![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Relational.svg?label=Thinktecture.EntityFrameworkCore.Relational&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/)  

Convenience method for performing `LEFT JOINs`.

``` csharp
var customerOrder = await ctx.Customers
                             .LeftJoin(ctx.Orders,
                                       c => c.Id,
                                       o => o.CustomerId,
                                       result => new { Customer = result.Left, Order = result.Right })
                             .ToListAsync();
```