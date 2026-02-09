Required Nuget Package:
[![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Relational.svg?label=Thinktecture.EntityFrameworkCore.Relational&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/)

# Usage
Use the extension method `AddRelationalTypeMappingSourcePlugin<T>` to add a custom implementation of `IRelationalTypeMappingSourcePlugin`.

``` csharp
services
   .AddDbContext<DemoDbContext>(builder => builder
                                           //.UseSqlite("...")
                                           .UseSqlServer("...")
                                           //.UseNpgsql("...")
                                           .AddRelationalTypeMappingSourcePlugin<MyPlugin>()
```
