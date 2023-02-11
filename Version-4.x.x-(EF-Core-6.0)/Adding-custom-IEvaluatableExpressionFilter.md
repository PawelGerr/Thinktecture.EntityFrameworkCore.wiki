# Usage
Use the extension method `AddEvaluatableExpressionFilterPlugin<T>` to add a custom implementation of `IEvaluatableExpressionFilterPlugin`.

``` csharp
services
   .AddDbContext<DemoDbContext>(builder => builder
                                           //.UseSqlite("...")
                                           .UseSqlServer("...")
                                           .AddEvaluatableExpressionFilterPlugin<MyPlugin>()
```
