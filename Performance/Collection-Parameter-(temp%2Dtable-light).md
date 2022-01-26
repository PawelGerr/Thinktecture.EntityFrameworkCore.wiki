Required Nuget Package: 
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)

Converts a collection of values or complex objects to an `IQueryable<T>`.

# Configuration

## Enable support for collection parameters

``` csharp
var services = new ServiceCollection() 
                       .AddDbContext<DemoDbContext>(builder => builder
                               // SQL Server
                               .UseSqlServer("conn-string", sqlOptions =>
                                                            {
                                                                 sqlOptions.AddCollectionParameterSupport();
                                                            })
```

## Introduce Types to convert

```csharp
public class DemoDbContext : DbContext
{
   ...

   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      ...

      /* Registrations without further configuration */
      modelBuilder.ConfigureScalarCollectionParameter<Guid>(); // scalar values

      modelBuilder.ConfigureComplexCollectionParameter<MyParameter>(); // complex objects

      /* Registrations with further configuration */

      modelBuilder.ConfigureScalarCollectionParameter<decimal>(builder =>
                                                               {
                                                                  builder.Property(e => e.Value).HasPrecision(10, 5);
                                                               });

      modelBuilder.ConfigureComplexCollectionParameter<MyParameter>(builder =>
                                                                    {
                                                                       // ...
                                                                    });
   }
}
```