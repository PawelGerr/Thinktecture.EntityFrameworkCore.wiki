Required Nuget Package: 
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)

# Usage
## 1. Activate the support for table hints

``` csharp
var services = new ServiceCollection() 
                       .AddDbContext<DemoDbContext>(builder => builder
                               .UseSqlServer("conn-string", 
                                             options => options.AddTableHintSupport());
```

## 2. Use extension method `WithTableHints`

``` csharp
// starts a database transaction
using var rootTx = myDbContext.Database.BeginTransaction();

var product = myDbContext.Products
                         .WithTableHints(SqlServerTableHint.RowLock, SqlServerTableHint.UpdLock)
                         .FirstOrDefaultAsync(p => p.Id == id);
```