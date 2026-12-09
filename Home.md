# Thinktecture.EntityFrameworkCore

![Build](https://github.com/PawelGerr/Thinktecture.EntityFrameworkCore/workflows/CI/badge.svg)
![NuGet Downloads](https://img.shields.io/nuget/dt/Thinktecture.EntityFrameworkCore.Relational)
![TestResults](https://gist.githubusercontent.com/PawelGerr/2311eb236eb4a66e7c422005bd498060/raw/badge.svg)

[![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Relational.svg?label=Thinktecture.EntityFrameworkCore.Relational&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/)  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.PostgreSQL](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.PostgreSQL.svg?label=Thinktecture.EntityFrameworkCore.PostgreSQL&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.PostgreSQL/)  
[![Thinktecture.EntityFrameworkCore.MySql](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.MySql.svg?label=Thinktecture.EntityFrameworkCore.MySql&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.MySql/)  
[![Thinktecture.EntityFrameworkCore.Sqlite.Core](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.Core.svg?label=Thinktecture.EntityFrameworkCore.Sqlite.Core&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite.Core/)  
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)  

Thinktecture.EntityFrameworkCore is a set of NuGet packages that extend [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/) for relational databases. The features are bulk insert, bulk update and bulk upsert of entities, bulk insert and bulk update from a query, temp tables, collection parameters, window functions, bitwise aggregates (PostgreSQL, MySQL), table hints, nested transactions, truncate, queries across databases (tenant databases), the change of the default schema at runtime, and migration helpers. There is no CLI tool and no dotnet tool. The extension methods for application code are in the namespace `Thinktecture`.

## Packages

| Package | Purpose | Depends on | Install it directly? |
|---------|---------|------------|----------------------|
| `Thinktecture.EntityFrameworkCore.SqlServer` | Features for SQL Server | `Thinktecture.EntityFrameworkCore.BulkOperations`, `Microsoft.EntityFrameworkCore.SqlServer` | Yes |
| `Thinktecture.EntityFrameworkCore.PostgreSQL` | Features for PostgreSQL (Npgsql) | `Thinktecture.EntityFrameworkCore.BulkOperations`, `Npgsql.EntityFrameworkCore.PostgreSQL` | Yes |
| `Thinktecture.EntityFrameworkCore.MySql` | Features for MySQL (MariaDB is not tested) | `Thinktecture.EntityFrameworkCore.BulkOperations`, `Microting.EntityFrameworkCore.MySql` (MySqlConnector) | Yes |
| `Thinktecture.EntityFrameworkCore.Sqlite` | Features for SQLite, with the native SQLite library | `Thinktecture.EntityFrameworkCore.Sqlite.Core`, `Microsoft.EntityFrameworkCore.Sqlite` (brings the native SQLite library) | Yes |
| `Thinktecture.EntityFrameworkCore.Sqlite.Core` | The SQLite implementation, without a native SQLite library | `Thinktecture.EntityFrameworkCore.BulkOperations`, `Microsoft.EntityFrameworkCore.Sqlite.Core` | Only for an application that brings its own SQLite build |
| `Thinktecture.EntityFrameworkCore.BulkOperations` | Provider-independent contracts of the bulk operations, temp tables and collection parameters | `Thinktecture.EntityFrameworkCore.Relational` | No, the provider packages reference it |
| `Thinktecture.EntityFrameworkCore.Relational` | Foundation of all packages | `Microsoft.EntityFrameworkCore.Relational` | No, the provider packages reference it |

Install one provider package per database provider. The packages `SqlServer`, `PostgreSQL` and `MySql` reference `BulkOperations`, which references `Relational`. The package `Sqlite` references `Sqlite.Core`, which references `BulkOperations`.

## Getting started

Install the package of your database provider:

```bash
dotnet add package Thinktecture.EntityFrameworkCore.SqlServer
```

Enable the features that you use when you register the `DbContext`:

```csharp
using Thinktecture; // required for every extension below

services.AddDbContext<MyDbContext>(builder => builder
   .UseSqlServer(connectionString, sql => sql
      .AddBulkOperationSupport()       // bulk insert/update/upsert, temp tables, truncate
      .AddWindowFunctionsSupport()     // RowNumber, NTile, windowed aggregates
      .AddCollectionParameterSupport() // pass a collection as a query parameter
      .AddTableHintSupport())          // WithTableHints(...), SQL Server only
   .AddNestedTransactionSupport());    // provider-independent, on the outer builder
```

Then call the feature, for example a bulk insert:

```csharp
await ctx.BulkInsertAsync(products);
```

Most features are opt-in and are enabled by a registration method such as `AddBulkOperationSupport`. The feature pages name the registration of each feature. PostgreSQL, MySQL and SQLite have the same methods on their options builders where the feature exists, see the feature lists in [Performance](#performance) and [Features](#features).

## Versions and EF Core compatibility

Since version 7.0, the major version of the packages equals the major version of EF Core. Versions 1.x, 2.x, 3.x and 4.x target EF Core 2.2, 3.1, 5 and 6. The column "Provider packages" names the packages without the prefix `Thinktecture.EntityFrameworkCore.`.

| Version | EF Core | Target framework | Provider packages | Notes |
|---------|---------|------------------|-------------------|-------|
| 9.x | EF Core 9 | `net8.0`, since 9.1.0 also `net9.0` | `SqlServer`, `Sqlite` | |
| 10.x | EF Core 10 | `net10.0` | `SqlServer`, `Sqlite`, `Sqlite.Core` since 10.0.1, `PostgreSQL` since 10.1.0, `MySql` since 10.6.0 | TPH support and bulk operation output since 10.6.0 |
| 11.x | EF Core 11 | `net11.0` | `SqlServer`, `PostgreSQL`, `MySql`, `Sqlite`, `Sqlite.Core` | `AddRowNumberSupport` and the `*.Testing` packages are removed |

From version 7.3 to 10.x, `AddRowNumberSupport` is an obsolete alias of `AddWindowFunctionsSupport`. The packages `Thinktecture.EntityFrameworkCore.Testing`, `.SqlServer.Testing` and `.Sqlite.Testing` exist up to version 10.x. Version 11.0 removed the alias and these packages. This wiki describes the newest version. A difference of an older version is named where it exists.

## Choosing the right approach

### Writing many rows

* The rows are in memory, for example in a `List<T>` or an array:
  * Insert only: `ctx.BulkInsertAsync(entities)`, see [Bulk-Insert](Bulk-Insert).
  * Update only: `ctx.BulkUpdateAsync(entities)`, see [Bulk-Update](Bulk-Update).
  * Insert or update: `ctx.BulkInsertOrUpdateAsync(entities)`, see [Bulk-Upsert (Insert-or-Update)](Bulk-Upsert-(Insert-or-Update)).
  * A list with base and derived entities of a table-per-hierarchy mapping: the same methods with one call for the whole list, see [Entity Inheritance (TPH)](Entity-Inheritance-(TPH)).
  * Update or upsert, and the changed rows are needed back: `ctx.BulkUpdateAsync(entities, options, output)` or `ctx.BulkInsertOrUpdateAsync(entities, options, output)`, see [Bulk Operation Output](Bulk-Operation-Output).
* The rows are the result of a LINQ query, and they stay on the database server:
  * Insert: `dbSet.BulkInsertAsync(sourceQuery, ...)`, see [Bulk Insert from Query](Bulk-Insert#bulk-insert-from-query).
  * Update: `dbSet.BulkUpdateAsync(sourceQuery, ...)`, see [Bulk Update from Query](Bulk-Update#bulk-update-from-query).
* Upsert, or a bulk update followed by a bulk insert: see [SQL Server: MERGE statement, result and limits](Bulk-Upsert-(Insert-or-Update)#sql-server-merge-statement-result-and-limits).

### Passing a list into a query

* A list of primitive values in one query: use EF Core's `Contains`, for example `.Where(e => ids.Contains(e.Id))`.
* A join against a list, or a list of objects with several columns: use a [collection parameter](Collection-Parameters-(temp-tables-light)). It needs no DDL, and it has no index.
* A primary key or an index is needed, or the set is used in several queries: use a [temp table](Temp-Tables).

The section [Collection parameters, table-valued parameters and temp tables](Collection-Parameters-(temp-tables-light)#collection-parameters-table-valued-parameters-and-temp-tables) compares the three ways.

## Performance
* [Temp-Tables](Temp-Tables) (SQL Server, PostgreSQL, MySQL, SQLite)
* [Bulk-Insert](Bulk-Insert) (SQL Server, PostgreSQL, MySQL, SQLite)
* [Bulk-Update](Bulk-Update) (SQL Server, PostgreSQL, MySQL, SQLite)
* [Bulk-Upsert (Insert-or-Update)](Bulk-Upsert-(Insert-or-Update)) (SQL Server, PostgreSQL, MySQL, SQLite)
* [Entity Inheritance (TPH) in bulk operations and temp tables](Entity-Inheritance-(TPH)) (SQL Server, PostgreSQL, MySQL, SQLite)
* [Bulk Operation Output: return the affected rows of bulk update and upsert](Bulk-Operation-Output) (SQL Server, PostgreSQL, MySQL, SQLite)
* [Truncate Tables](Truncate-Tables) (SQL Server, PostgreSQL, MySQL, SQLite)
* [Bulk Update from Query](Bulk-Update#bulk-update-from-query) (SQL Server, PostgreSQL, MySQL, SQLite)
* [Bulk Insert from Query](Bulk-Insert#bulk-insert-from-query) (SQL Server, PostgreSQL, MySQL, SQLite)

> **Bulk Delete**: EF Core natively supports bulk delete via [`ExecuteDeleteAsync()`](https://learn.microsoft.com/en-us/ef/core/saving/execute-insert-update-delete). No additional library is needed for this operation.

## Features
* [Collection Parameters (temp-tables *light*)](Collection-Parameters-(temp-tables-light)) (SQL Server, PostgreSQL, MySQL)
* [Window Functions Support (RowNumber, Sum, Average, Min, Max)](Window-Functions-Support-(RowNumber,-Sum,-Average,-Min,-Max)) (SQL Server, PostgreSQL, MySQL, SQLite*)
* [Bitwise Aggregates (BitOr, BitAnd, BitXor)](Bitwise-Aggregates-(PostgreSQL)) (PostgreSQL, MySQL)
* [Nested (virtual) Transactions](Nested-(virtual)-Transactions)
* [Table Hints](Table-Hints-(SQL-Server)) (SQL Server)
* [Queries across multiple databases](Queries-accross-multiple-databases-(SQL-Server)) (SQL Server)
* [Changing default schema at runtime](Changing-default-schema-at-runtime)
* [If-Exists / If-Not-Exists checks in migrations](If-(Not-)Exists-checks-in-migrations) (SQL Server, PostgreSQL)

> \* SQLite supports RowNumber and NTile; Sum, Average, Min, Max are available on SQL Server, PostgreSQL and MySQL.

## Convenience
* [Migrations: include-columns](Migrations-Include-columns) (SQL Server, PostgreSQL)
* [Migrations: identity column](Migrations-Identity-column) (SQL Server, PostgreSQL)
* [Migrations: (non-)clustered PK](Migrations-(Non-)Clustered-PK-(SQL-Server)) (SQL Server)

## Best Practices
* [DbContext Lifetime and Change-Tracking](DbContext-Lifetime-and-Change-Tracking)

## Extensibility
* [Adding custom IRelationalTypeMappingSourcePlugin](Adding-custom-IRelationalTypeMappingSourcePlugin)
* [Adding custom IEvaluatableExpressionFilter](Adding-custom-IEvaluatableExpressionFilter)

## AI Coding Assistants
* [AI Coding Assistants (Skill, Context7)](AI-Coding-Assistants)
