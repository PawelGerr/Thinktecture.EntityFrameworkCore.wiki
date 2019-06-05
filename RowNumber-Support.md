This feature is using **SQL Server** capabilities.

Required Nuget Package: 
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)

# Motivation
Enables the usage of T-SQL function [ROW_NUMBER](https://docs.microsoft.com/en-us/sql/t-sql/functions/row-number-transact-sql) in Entity Framework Core queries.

# Usage
## 1. Activate the RowNumber support

```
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

```
DbContext.OrderItems
         .Select(o => new 
                      { 
                            RowNumber = EF.Functions.RowNumber(o.ProductId),
                            ...
                      })
         ...
```

`ORDER BY ... DESC`

```
DbContext.OrderItems
         .Select(o => new 
                      { 
                            RowNumber = EF.Functions.RowNumber(EF.Functions.Descending(o.ProductId)),
                            ...
                      })
         ...
```

Order by multiple columns

```
DbContext.OrderItems
         .Select(o => new 
                      { 
                            RowNumber = EF.Functions.RowNumber(new 
                                                               { 
                                                                     o.ProductId, 
                                                                     _ = EF.Functions.Descending(o.OrderId) 
                                                               }),
                            ...
                      })
         ...
```

### 2.1 RowNumber with `PARTITION BY` and `ORDER BY`

First parameter defines the `PARTITION BY` part and the second the `ORDER BY` part.

```
DbContext.OrderItems
         .Select(o => new 
                      { 
                            RowNumber = EF.Functions.RowNumber(o.ProductId,
                                                              new 
                                                               { 
                                                                     o.OrderId,
                                                                     o.Count
                                                               }),
                            ...
                      })
         ...

// OR

DbContext.OrderItems
         .Select(o => new 
                      { 
                            RowNumber = EF.Functions.RowNumber(new 
                                                               { 
                                                                     o.ProductId, 
                                                                     o.OrderId 
                                                               },
                                                               o.Count),
                            ...
                      })
         ...
```