# Usage
Use the extension method `AddExpressionFragmentTranslator` to add a custom implementation of `IExpressionFragmentTranslator`.

``` csharp
services
   .AddDbContext<DemoDbContext>(builder => builder
                                           // adding IExpressionFragmentTranslator 
                                           .AddExpressionFragmentTranslator<MyTranslator>()

                                           // adding IExpressionFragmentTranslatorPlugin
                                           .AddExpressionFragmentTranslatorPlugin<MyPlugin>()
```