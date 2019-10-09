This feature is using **SQL Server** capabilities.

Required Nuget Package: 
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)

# Motivation
Enables the usage of T-SQL function [ROW_NUMBER](https://docs.microsoft.com/en-us/sql/t-sql/functions/row-number-transact-sql) in Entity Framework Core queries.

# Usage
## 1. Activate the RowNumber support

``` csharp
var services = new ServiceCollection() 
                       .AddDbContext<DemoDbContext>(builder => builder
                               .UseSqlServer("conn-string", sqlOptions =>
                                                               {
                                                                   sqlOptions.AddRowNumberSupport();
                                                               })
                               ...
```

## 2. Use Extension method `RowNumber`

### 2.1 RowNumber with `ORDER BY` only

1 column only

``` csharp
DbContext.OrderItems.Select(o => new 
                     { 
                        RowNumber = EF.Functions.RowNumber(o.ProductId)
                     })
```

Use `AsSubQuery` before using the `RowNumber` in `Where`

``` csharp
DbContext.OrderItems.Select(o => new 
                     { 
                        RowNumber = EF.Functions.RowNumber(o.ProductId)
                     })
                     .AsSubQuery()
                     .Where(i => i.RowNumber == 1)
```

`ORDER BY ... DESC`

``` csharp
DbContext.OrderItems.Select(o => new 
                     { 
                        RowNumber = EF.Functions.RowNumber(EF.Functions.Descending(o.ProductId))
                     })
```

Order by multiple columns

``` csharp
DbContext.OrderItems.Select(o => new 
                     { 
                        RowNumber = EF.Functions.RowNumber(new 
                                                           { 
                                                              o.ProductId, 
                                                              _ = EF.Functions.Descending(o.OrderId) 
                                                           })
                     })
```

### 2.1 RowNumber with `PARTITION BY` and `ORDER BY`

First parameter defines the `PARTITION BY` part and the second the `ORDER BY` part.

``` csharp
// partition by "ProductId"
// order by "OrderId" and "Count"
DbContext.OrderItems.Select(o => new 
                     { 
                        RowNumber = EF.Functions.RowNumber(o.ProductId,
                                                           new 
                                                           { 
                                                               o.OrderId,
                                                               o.Count
                                                           })
                      })

// partition by "ProductId" and "OrderId"
// order by "Count"
DbContext.OrderItems.Select(o => new 
                     { 
                        RowNumber = EF.Functions.RowNumber(new 
                                                           { 
                                                              o.ProductId, 
                                                              o.OrderId 
                                                           },
                                                           o.Count)
                      })
```