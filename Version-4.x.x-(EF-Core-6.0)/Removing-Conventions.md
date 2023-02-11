# Usage
Use the extension method `RemoveConvention` to remove some default conventions.

``` csharp
services
   .AddDbContext<DemoDbContext>(builder => builder
                                           //.UseSqlite("...")
                                           .UseSqlServer("...")
                                           .RemoveConvention(ConventionType.EntityTypePrimaryKeyChangedConventions,
                                                             typeof(SqlServerValueGenerationConvention))
```
