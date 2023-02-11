Convenience method for performing `LEFT JOINs`.

``` csharp
var customerOrder = await ctx.Customers
                             .LeftJoin(ctx.Orders,
                                       c => c.Id,
                                       o => o.CustomerId,
                                       result => new { Customer = result.Left, Order = result.Right })
                             .ToListAsync();
```
