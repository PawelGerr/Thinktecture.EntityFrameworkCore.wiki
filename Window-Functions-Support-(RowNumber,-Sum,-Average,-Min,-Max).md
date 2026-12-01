Required Nuget Package:  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.PostgreSQL](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.PostgreSQL.svg?label=Thinktecture.EntityFrameworkCore.PostgreSQL&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.PostgreSQL/)  
[![Thinktecture.EntityFrameworkCore.MySql](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.MySql.svg?label=Thinktecture.EntityFrameworkCore.MySql&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.MySql/)  
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)  

# Motivation
Enables the usage of window functions in Entity Framework Core queries.

| Function | SQL Server | PostgreSQL | MySQL | SQLite |
|----------|-----------|-----------|-------|--------|
| `ROW_NUMBER` | Yes | Yes | Yes | Yes |
| `NTILE` | Yes | Yes | Yes | Yes |
| `SUM` | Yes | Yes | Yes | No |
| `AVG` | Yes | Yes | Yes | No |
| `MIN` | Yes | Yes | Yes | No |
| `MAX` | Yes | Yes | Yes | No |

MySQL supports window functions from version 8.0 on. When the configured server version is older, the first use of the `DbContext` throws an `InvalidOperationException`.

# Usage
## 1. Activate the window functions support

``` csharp
var services = new ServiceCollection()
                       .AddDbContext<DemoDbContext>(builder => builder
                               .UseSqlServer("conn-string",
                                             options => options.AddWindowFunctionsSupport())
                               // or PostgreSQL
                               //.UseNpgsql("conn-string",
                               //           options => options.AddWindowFunctionsSupport())
                               // or MySQL
                               //.UseMySql("conn-string", serverVersion,
                               //          options => options.AddWindowFunctionsSupport())
                               // or SQLite (RowNumber and NTile)
                               //.UseSqlite("conn-string",
                               //           options => options.AddWindowFunctionsSupport())
```

### Relation to AddBulkOperationSupport

The registrations `AddWindowFunctionsSupport` and `AddBulkOperationSupport` are independent of each other. `EF.Functions.RowNumber` and the other window functions are translated only when `AddWindowFunctionsSupport` is registered. `AddBulkOperationSupport` does not enable the window functions, and the window functions do not require it. You can combine both registrations on one options builder.

``` csharp
builder.UseSqlServer("conn-string",
                     sqlOptions => sqlOptions.AddBulkOperationSupport().AddWindowFunctionsSupport());
```

`AsSubQuery()` works with either registration.

### Skip and Take

`AddWindowFunctionsSupport` does not change the translation of `Skip` and `Take`. The library adds no `ROW_NUMBER` to them. On SQL Server, EF Core still generates `OFFSET ... FETCH NEXT` for a query with `OrderBy`, `Skip` and `Take`. The library emits `ROW_NUMBER` only for `EF.Functions.RowNumber`. Use `RowNumber` when you need an explicit row number, for example for paging per partition.

### AddRowNumberSupport (versions up to 10.x)

From version 7.3 to 10.x, `AddRowNumberSupport` on the options builder of SQL Server and SQLite is an obsolete alias that enables the same feature. Version 11.0 removed it. Call `AddWindowFunctionsSupport` instead. See [Versions and EF Core compatibility](Home#versions-and-ef-core-compatibility).

## 2. Use Extension methods `RowNumber`, `Sum`, `Average`, `Min`, `Max`

### 2.1 RowNumber with `ORDER BY` only

1 column only

``` csharp
DbContext.OrderItems.Select(o => new
                     {
                        RowNumber = EF.Functions.RowNumber(EF.Functions.OrderBy(o.ProductId))
                     })
```

Use `AsSubQuery` before using the `RowNumber` in `Where`

``` csharp
DbContext.OrderItems.Select(o => new
                     {
                        RowNumber = EF.Functions.RowNumber(EF.Functions.OrderBy(o.ProductId))
                     })
                     .AsSubQuery()
                     .Where(i => i.RowNumber == 1)
```

`ORDER BY ... DESC`

``` csharp
DbContext.OrderItems.Select(o => new
                     {
                        RowNumber = EF.Functions.RowNumber(EF.Functions.OrderByDescending(o.ProductId))
                     })
```

Order by multiple columns

``` csharp
DbContext.OrderItems.Select(o => new
                     {
                        RowNumber = EF.Functions.RowNumber(EF.Functions.OrderBy(o.ProductId)
                                                                       .ThenByDescending(o.OrderId))
                     })
```

### 2.2 RowNumber with `PARTITION BY` and `ORDER BY`

First parameter defines the `PARTITION BY` part and the second the `ORDER BY` part.

``` csharp
// partition by "ProductId"
// order by "OrderId" and "Count"
DbContext.OrderItems.Select(o => new
                     {
                        RowNumber = EF.Functions.RowNumber(o.ProductId,
                                                           EF.Functions.OrderBy(o.OrderId)
                                                                       .ThenBy(o.Count))
                      })

// partition by "ProductId" and "OrderId"
// order by "Count"
DbContext.OrderItems.Select(o => new
                     {
                        RowNumber = EF.Functions.RowNumber(o.ProductId, o.OrderId,
                                                           EF.Functions.OrderBy(o.Count))
                      })
```

> Supports up to 16 PARTITION BY columns.

### 2.3 NTILE bucketing

Available on **SQL Server**, **PostgreSQL**, **MySQL**, and **SQLite**.

`NTILE(n)` distributes ordered rows across `n` buckets and returns the bucket number for each row. The return type is **provider-specific**: **SQL Server** returns `long` (T-SQL `NTILE` yields `bigint`), while **PostgreSQL**, **MySQL** and **SQLite** return `int`. Make sure the receiving DTO property uses the matching type.

```csharp
// SQL Server: NTILE([n]) OVER (ORDER BY [o].[Price])
DbContext.OrderItems.Select(o => new
                     {
                        Bucket = EF.Functions.NTile(4, EF.Functions.OrderBy(o.Price))
                     })

// with PARTITION BY
DbContext.OrderItems.Select(o => new
                     {
                        Bucket = EF.Functions.NTile(4, o.ProductId, EF.Functions.OrderBy(o.Price))
                     })
```

The bucket count can be a constant or a captured variable; it is emitted as a SQL parameter.

> **SQL Server** requires `ORDER BY` (per T-SQL spec) — the API enforces this; every overload takes a `WindowFunctionOrderByClause` as the last argument.
>
> **PostgreSQL**, **MySQL** and **SQLite** allow omitting `ORDER BY`. Overloads exist with and without it.
>
> Up to 5 PARTITION BY columns are supported.

### 2.4 Functions `Sum`, `Average`, `Min` and `Max` with and without `ORDER BY`

Available on **SQL Server**, **PostgreSQL** and **MySQL**. On MySQL, the methods support 1 to 5 PARTITION BY columns.

The first parameter is a column or mathematical expression to aggregate. Afterwards we specify the columns to `PARTITION BY`.
As the last (optional) parameter we can define an `ORDER BY` clause.

```csharp
DbContext.OrderItems.Select(e => new
                     {
                        // SUM([o].[Count] * 2) OVER (PARTITION BY [o].[Name]) AS [Sum]
                        Sum = EF.Functions.Sum(e.Count * 2,
                                               e.Name)
                     })

DbContext.OrderItems.Select(e => new
                     {
                        // SUM([o].[Count] * 2) OVER (PARTITION BY [o].[Name] ORDER BY [o].[Id])
                        Sum = EF.Functions.Sum(e.Count * 2,
                                               e.Name,
                                               EF.Functions.OrderBy(e.Id))
                     })
```

> **PostgreSQL note (`Guid`/`uuid` columns):** PostgreSQL has no native `max(uuid)`/`min(uuid)`
> aggregate. The provider handles this transparently — **both** the windowed `Min`/`Max`
> (`EF.Functions.Min`/`Max`) **and** the regular `GroupBy().Min`/`Max` over a `Guid`-mapped `uuid`
> column are rewritten to `min(col::text)::uuid` / `max(col::text)::uuid` (text ordering of canonical
> uuid strings matches uuid byte ordering, so the result is identical). No configuration or workaround
> is required. **SQL Server** (`uniqueidentifier`) and **SQLite** (`Guid` as text/blob) support
> `Min`/`Max` over `Guid` natively and are unaffected. **MySQL** stores a `Guid` as `char(36)` by
> default and compares it as text, so `Min`/`Max` need no rewrite.
>
> **MySQL note (`ROW_NUMBER`):** MySQL returns `ROW_NUMBER()` as `BIGINT UNSIGNED`. The library
> wraps it in `CAST(ROW_NUMBER() OVER (...) AS signed)`, so the result can be read as `long`.

# Examples

## [RowNumber] Fetch correct translation according to specific priority

This example is provided by the community. For more info see [github issue 34](https://github.com/PawelGerr/Thinktecture.EntityFrameworkCore/issues/34).

Use case: Given is an entity `Product`. A product can have multiple translations. We need to fetch products with correct translations according to following rules:
* First, try to get the translation in the user's language
* If there is none, then try to get the application default language
* otherwise, get any available translation

There are multiple ways to write the query.

**Approach 1**: with inlined ternary

```csharp
var userLanguage = 2; //Portuguese
var applicationLanguage = 1; //English

var productList = await ctx.ProductTranslations
                            .Where(pt=> pt.Field == ProductTranslation.FieldEnum.Name)
                            .Select(pt=> new
                            {
                               pt.ProductId,
                               pt.Product,
                               Name = pt.Text,
                               LangOrder = EF.Functions.RowNumber(
                                   pt.ProductId,
                                   EF.Functions.OrderBy(
                                       pt.LanguageId == userLanguage ? 0 //user's language has priority 0
                                       : pt.LanguageId == applicationLanguage ? 1 //application language has priority 1
                                       : 2 )) //Any other language has priority 2
                            })
                            .AsSubQuery()
                            .Where(i => i.LangOrder == 1)
                            .OrderBy(l => l.Name)
                            .ToListAsync();
```

**Approach 2**: definition of the ternary in a separate `Select`

```csharp
var productList = await ctx.ProductTranslations
                            .Where(pt=> pt.Field == ProductTranslation.FieldEnum.Name)
                            .Select(pt=> new
                            {
                                Translation = pt,
                                Priority =  pt.LanguageId == userLanguage ? 0 //user's language has priority 0
                                            : pt.LanguageId == applicationLanguage ? 1 //application language has priority 1
                                            : 2 //Any other language has priority 2
                            })
                            .Select(i=> new
                            {
                                i.Translation.ProductId,
                                i.Translation.Product,
                                Name = i.Translation.Text,
                                LangOrder = EF.Functions.RowNumber(
                                    i.Translation.ProductId, // partition by ProductId
                                    EF.Functions.OrderBy(i.Priority)) // order the partition by Priority
                            })
                            .AsSubQuery()
                            .Where(i => i.LangOrder == 1)
                            .OrderBy(l => l.Name)
                            .ToListAsync();
```

Generated SQL (SQL Server):

```sql
SELECT [t].[ProductId], [t].[Id], [t].[Name], [t].[LangOrder]
FROM (
    SELECT [p].[ProductId], [p0].[Id], [p].[Text] AS [Name], ROW_NUMBER() OVER(PARTITION BY [p].[ProductId] ORDER BY CASE
        WHEN [p].[LanguageId] = @__userLanguage_2 THEN 0
        WHEN [p].[LanguageId] = @__applicationLanguage_3 THEN 1
        ELSE 2
    END) AS [LangOrder]
    FROM [demo].[ProductTranslations] AS [p]
    INNER JOIN [demo].[Products] AS [p0] ON [p].[ProductId] = [p0].[Id]
    WHERE [p].[Field] = N'Name'
) AS [t]
WHERE [t].[LangOrder] = 1
ORDER BY [t].[Name]
```
