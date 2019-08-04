Required Nuget Package:
[![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.Relational.svg?label=Thinktecture.EntityFrameworkCore.Relational&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/)  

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