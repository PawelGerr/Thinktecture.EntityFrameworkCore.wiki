[![Build Status](https://dev.azure.com/pawelgerr/Thinktecture.EntityFrameworkCore/_apis/build/status/Thinktecture.EntityFrameworkCore/Thinktecture.EntityFrameworkCore%20CI?branchName=master)](https://dev.azure.com/pawelgerr/Thinktecture.EntityFrameworkCore/_build/latest?definitionId=4&branchName=master)
  
[![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.Relational.svg?label=Thinktecture.EntityFrameworkCore.Relational&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/) [![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Relational.svg?label=&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/)  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/) [![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.SqlServer.Testing](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.SqlServer.Testing.svg?label=Thinktecture.EntityFrameworkCore.SqlServer.Testing&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer.Testing/) [![Thinktecture.EntityFrameworkCore.SqlServer.Testing](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.Testing.svg?label=&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer.Testing/)
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/) [![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)  
[![Thinktecture.EntityFrameworkCore.Sqlite.Testing](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.Sqlite.Testing.svg?label=Thinktecture.EntityFrameworkCore.Sqlite.Testing&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite.Testing/) [![Thinktecture.EntityFrameworkCore.Sqlite.Testing](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.Testing.svg?label=&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite.Testing/)


These libraries extend [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/) by a few features to make it easier to work with EF and for easier integration testing or to get more performance in some special cases.

# Version 2.x.x (EF Core 3.1)

## Performance
* [Temp-Tables and Bulk-Insert (into real- and temp-tables)](/Performance/Temp%2DTables-and-Bulk%2DInsert-\(into-real%2D-and--temp%2Dtables\)) (SQL Server, SQLite)

## Features
* [RowNumber Support](/Features/RowNumber-Support)
* [Nested (virtual) Transactions](/Features/Nested-\(virtual\)-Transactions)
* [Changing default schema at runtime](/Features/Changing-default-schema-at-runtime)
* [If-Exists / If-Not-Exists checks in migrations](/Features/If%2D\(Not%2D\)Exists-checks-in-migrations) (SQL Server)

## Convenience
* [Extension method LeftJoin](/Convenience/Extension-method-LeftJoin)
* [Migrations: include-columns](/Convenience/Migrations:-Include%2Dcolumns) (SQL Server)
* [Migrations: identity column](/Convenience/Migrations:-Identity-column) (SQL Server)
* [Migrations: (non-)clustered PK](/Convenience/Migrations:-\(Non%2D\)Clustered-PK) (SQL Server)

## Integration Testing
* [Base class for isolation of tests](/Integration-Testing/Base-class-for-isolation-of-tests) (SQL Server, SQLite)

## Extensibility
* [Adding custom IRelationalTypeMappingSourcePlugin](/Extensibility/Adding-custom-IRelationalTypeMappingSourcePlugin)
* [Adding custom IEvaluatableExpressionFilter](/Extensibility/Adding-custom-IEvaluatableExpressionFilter)

# Version 1.x.x (EF Core 2)

## Features
* [RowNumber Support](/Version-1.x.x-\(EF-Core-2\)/RowNumber-Support-\(EF-Core-2\)) (SQL Server)
* [Nested (virtual) Transactions](/Version-1.x.x-\(EF-Core-2\)/Nested-\(virtual\)-Transactions)

## Stability
* [Value converter for RowVersion columns](/Version-1.x.x-\(EF-Core-2\)/RowVersion-value-converter) (SQL Server)


## Extensibility
* [Adding custom IExpressionFragmentTranslator](/Version-1.x.x-\(EF-Core-2\)/Adding-custom-IExpressionFragmentTranslator-and-IExpressionFragmentTranslatorPlugin)

