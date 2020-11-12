# Motivation
Enables the usage of function `COUNT( DISTINCT column)` in Entity Framework Core queries.

# Usage
## 1. Activate the Count-Distinct support

``` csharp
var services = new ServiceCollection() 
                       .AddDbContext<DemoDbContext>(builder => builder
                               .UseSqlServer("conn-string", 
                                             options => options.AddCountDistinctSupport());
```

## 2. Use extension method `CountDistinct`

The extension method is implemented for `IGrouping<T,TKey>`

``` csharp
DbContext.Orders.GroupBy(o => o.Date)
                .Select(g => new
                 {
                    Count = g.CountDistinct(o => o.CustomerId)
                 })
```