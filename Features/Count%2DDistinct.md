Required Nuget Package: 
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)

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