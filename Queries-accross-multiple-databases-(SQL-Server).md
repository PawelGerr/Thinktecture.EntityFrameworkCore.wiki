Required Nuget Package: 
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)

# Motivation
Enables executing queries across multiple databases.

# Activate the feature

Implement the interfaces `ITenantDatabaseProviderFactory` and `ITenantDatabaseProvider` which provide the current **tenant** (a `string`) and the database names for provided `table name` and `schema`.

> Please note: the database names must not change for the same tenant! The implementation of the `ITenantDatabaseProviderFactory` must be designed so it can be registered as a singleton.

``` csharp
var services = new ServiceCollection() 
                       .AddDbContext<DemoDbContext>(builder => builder
                               .UseSqlServer("conn-string", 
                                             options => options.AddTenantDatabaseSupport<DemoTenantDatabaseProviderFactory>()));
```
