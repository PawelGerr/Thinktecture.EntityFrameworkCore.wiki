# Usage
Use the extension method `AddRelationalTypeMappingSourcePlugin<T>` to add a custom implementation of `IRelationalTypeMappingSourcePlugin`.

``` csharp
services
   .AddDbContext<DemoDbContext>(builder => builder
                                           .AddRelationalTypeMappingSourcePlugin<MyPlugin>()
```