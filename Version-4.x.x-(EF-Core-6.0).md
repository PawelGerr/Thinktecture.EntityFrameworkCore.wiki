[![Build Status](https://dev.azure.com/pawelgerr/Thinktecture.EntityFrameworkCore/_apis/build/status/Thinktecture.EntityFrameworkCore/Thinktecture.EntityFrameworkCore%20CI?branchName=master)](https://dev.azure.com/pawelgerr/Thinktecture.EntityFrameworkCore/_build/latest?definitionId=4&branchName=master)
  
[![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Relational.svg?label=Thinktecture.EntityFrameworkCore.Relational&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/)
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)
[![Thinktecture.EntityFrameworkCore.SqlServer.Testing](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.Testing.svg?label=Thinktecture.EntityFrameworkCore.SqlServer.Testing&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer.Testing/)
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)  
[![Thinktecture.EntityFrameworkCore.Sqlite.Testing](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.Testing.svg?label=Thinktecture.EntityFrameworkCore.Sqlite.Testing&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite.Testing/)

> **
> THIS DOCUMENTATION IS CURRENTLY BEING UPDATED FOR VERSION 4.x.x (EF Core 6.0)
> **

These libraries extend [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/) by a few features to make it easier to work with EF and for easier integration testing or to get more performance in some special cases.

## Performance
* [Temp-Tables](/Performance/Temp%2DTables)
* [Bulk-Insert](/Performance/Bulk%2DInsert)
* [Bulk-Update](/Performance/Bulk%2DUpdate)
* [Bulk-Upsert (Insert-or-Update)](/Performance/Bulk%2DUpsert-\(Insert%2Dor%2DUpdate\))
* [Bulk-Delete](/Performance/Bulk%2DDelete)
* [Truncate Tables](/Performance/Truncate-Tables)

## Features
* [Collection Parameters (temp-tables *light*)](/Features/Collection-Parameters-\(temp%2Dtables-light\)) (SQL Server)
* [RowNumber Support](/Features/RowNumber-Support)
* [Nested (virtual) Transactions](/Features/Nested-\(virtual\)-Transactions)
* [Table Hints](/Features/Table-Hints-\(SQL-Server\)) (SQL Server)
* [Queries accross multiple databases](/Features/Queries-accross-multiple-databases) (SQL Server)
* [Changing default schema at runtime](/Features/Changing-default-schema-at-runtime)
* [If-Exists / If-Not-Exists checks in migrations](/Features/If%2D\(Not%2D\)Exists-checks-in-migrations-\(SQL-Server\)) (SQL Server)

## Convenience
* [Extension method LeftJoin](/Convenience/Extension-method-LeftJoin)
* [Migrations: include-columns](/Convenience/Migrations:-Include%2Dcolumns-\(SQL-Server\)) (SQL Server)
* [Migrations: identity column](/Convenience/Migrations:-Identity-column-\(SQL-Server\)) (SQL Server)
* [Migrations: (non-)clustered PK](/Convenience/Migrations:-\(Non%2D\)Clustered-PK-\(SQL-Server\)) (SQL Server)

## Integration Testing
* [Isolation of tests](/Integration-Testing/Isolation-of-tests)

## Extensibility
* [Removing Conventions](/Extensibility/Removing-Conventions)
* [Adding custom IRelationalTypeMappingSourcePlugin](/Extensibility/Adding-custom-IRelationalTypeMappingSourcePlugin)
* [Adding custom IEvaluatableExpressionFilter](/Extensibility/Adding-custom-IEvaluatableExpressionFilter)
