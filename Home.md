[![Build Status](https://dev.azure.com/pawelgerr/Thinktecture.EntityFrameworkCore/_apis/build/status/Thinktecture.EntityFrameworkCore/Thinktecture.EntityFrameworkCore%20CI?branchName=master)](https://dev.azure.com/pawelgerr/Thinktecture.EntityFrameworkCore/_build/latest?definitionId=4&branchName=master)
  
[![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Relational.svg?label=Thinktecture.EntityFrameworkCore.Relational&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/)  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.SqlServer.Testing](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.Testing.svg?label=Thinktecture.EntityFrameworkCore.SqlServer.Testing&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer.Testing/)  
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)  
[![Thinktecture.EntityFrameworkCore.Sqlite.Testing](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.Testing.svg?label=Thinktecture.EntityFrameworkCore.Sqlite.Testing&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite.Testing/)

These libraries extend [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/) by a few features to make it easier to work with EF and for easier integration testing or to get more performance in some special cases.

## Performance
* [Temp-Tables](Temp-Tables)
* [Bulk-Insert](Bulk-Insert)
* [Bulk-Update](Bulk-Update)
* [Bulk-Upsert (Insert-or-Update)](Bulk-Upsert-(Insert-or-Update))
* [Truncate Tables](Truncate-Tables)

## Features
* [Collection Parameters (temp-tables *light*)](Collection-Parameters-(temp-tables-light)) (SQL Server)
* [Window Functions Support (RowNumber, Sum, Average, Min, Max)](Window-Functions-Support-(RowNumber,-Sum,-Average,-Min,-Max))
* [Nested (virtual) Transactions](Nested-(virtual)-Transactions)
* [Table Hints](Table-Hints-(SQL-Server)) (SQL Server)
* [Queries accross multiple databases](Queries-accross-multiple-databases) (SQL Server)
* [Changing default schema at runtime](Changing-default-schema-at-runtime)
* [If-Exists / If-Not-Exists checks in migrations](If-(Not-)Exists-checks-in-migrations-(SQL-Server)) (SQL Server)

## Convenience
* [Migrations: include-columns](Migrations-Include-columns-(SQL-Server)) (SQL Server)
* [Migrations: identity column](Migrations-Identity-column-(SQL-Server)) (SQL Server)
* [Migrations: (non-)clustered PK](Migrations-(Non-)Clustered-PK-(SQL-Server)) (SQL Server)

## Integration Testing
* [Isolation of tests](Isolation-of-tests)

## Extensibility
* [Adding custom IRelationalTypeMappingSourcePlugin](Adding-custom-IRelationalTypeMappingSourcePlugin)
* [Adding custom IEvaluatableExpressionFilter](Adding-custom-IEvaluatableExpressionFilter)
