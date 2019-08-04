Required Nuget Package:
[![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.Relational.svg?label=Thinktecture.EntityFrameworkCore.Relational&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/)  

# Usage
Use `RowVersionValueConverter.Instance` to define the conversion from `byte[]` to `long` and vice versa.

``` csharp
modelBuilder.Entity<Customer>()
            .Property(c => c.RowVersion)
            ...
            .HasConversion(RowVersionValueConverter.Instance);
```