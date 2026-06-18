# Thinktecture.EntityFrameworkCore

![Build](https://github.com/PawelGerr/Thinktecture.EntityFrameworkCore/workflows/CI/badge.svg)
![NuGet Downloads](https://img.shields.io/nuget/dt/Thinktecture.EntityFrameworkCore.Relational)
![TestResults](https://gist.githubusercontent.com/PawelGerr/2311eb236eb4a66e7c422005bd498060/raw/badge.svg)

[![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Relational.svg?label=Thinktecture.EntityFrameworkCore.Relational&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/)  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.SqlServer.Testing](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.Testing.svg?label=Thinktecture.EntityFrameworkCore.SqlServer.Testing&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer.Testing/) [DEPRECATED]  
[![Thinktecture.EntityFrameworkCore.PostgreSQL](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.PostgreSQL.svg?label=Thinktecture.EntityFrameworkCore.PostgreSQL&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.PostgreSQL/)  
[![Thinktecture.EntityFrameworkCore.Sqlite.Core](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.Core.svg?label=Thinktecture.EntityFrameworkCore.Sqlite.Core&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite.Core/)  
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)  
[![Thinktecture.EntityFrameworkCore.Sqlite.Testing](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.Testing.svg?label=Thinktecture.EntityFrameworkCore.Sqlite.Testing&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite.Testing/) [DEPRECATED]  

These libraries extend [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/) by a few features to make it easier to work with EF and for easier integration testing or to get more performance in some special cases.

## Supported Providers

| Provider | Package                                        |
|----------|------------------------------------------------|
| SQL Server | `Thinktecture.EntityFrameworkCore.SqlServer`   |
| PostgreSQL (Npgsql) | `Thinktecture.EntityFrameworkCore.PostgreSQL` |
| SQLite | `Thinktecture.EntityFrameworkCore.Sqlite`      |

## Performance
* [Temp-Tables](Temp-Tables) (SQL Server, PostgreSQL, SQLite)
* [Bulk-Insert](Bulk-Insert) (SQL Server, PostgreSQL, SQLite)
* [Bulk-Update](Bulk-Update) (SQL Server, PostgreSQL, SQLite)
* [Bulk-Upsert (Insert-or-Update)](Bulk-Upsert-(Insert-or-Update)) (SQL Server, PostgreSQL, SQLite)
* [Truncate Tables](Truncate-Tables) (SQL Server, PostgreSQL, SQLite)
* [Bulk Update from Query](Bulk-Update#bulk-update-from-query) (SQL Server, PostgreSQL, SQLite)
* [Bulk Insert from Query](Bulk-Insert#bulk-insert-from-query) (SQL Server, PostgreSQL, SQLite)

> **Bulk Delete**: EF Core natively supports bulk delete via [`ExecuteDeleteAsync()`](https://learn.microsoft.com/en-us/ef/core/saving/execute-insert-update-delete). No additional library is needed for this operation.

## Features
* [Collection Parameters (temp-tables *light*)](Collection-Parameters-(temp-tables-light)) (SQL Server, PostgreSQL)
* [Window Functions Support (RowNumber, Sum, Average, Min, Max)](Window-Functions-Support-(RowNumber,-Sum,-Average,-Min,-Max)) (SQL Server, PostgreSQL, SQLite*)
* [Nested (virtual) Transactions](Nested-(virtual)-Transactions)
* [Table Hints](Table-Hints-(SQL-Server)) (SQL Server)
* [Queries across multiple databases](Queries-accross-multiple-databases-(SQL-Server)) (SQL Server)
* [Changing default schema at runtime](Changing-default-schema-at-runtime)
* [If-Exists / If-Not-Exists checks in migrations](If-(Not-)Exists-checks-in-migrations) (SQL Server, PostgreSQL)

> \* SQLite supports RowNumber and NTile; Sum, Average, Min, Max are available on SQL Server and PostgreSQL.

## Convenience
* [Migrations: include-columns](Migrations-Include-columns) (SQL Server, PostgreSQL)
* [Migrations: identity column](Migrations-Identity-column) (SQL Server, PostgreSQL)
* [Migrations: (non-)clustered PK](Migrations-(Non-)Clustered-PK-(SQL-Server)) (SQL Server)

## Integration Testing
* [Isolation of tests](Isolation-of-tests) (SQL Server, SQLite) [DEPRECATED]

## Extensibility
* [Adding custom IRelationalTypeMappingSourcePlugin](Adding-custom-IRelationalTypeMappingSourcePlugin)
* [Adding custom IEvaluatableExpressionFilter](Adding-custom-IEvaluatableExpressionFilter)
