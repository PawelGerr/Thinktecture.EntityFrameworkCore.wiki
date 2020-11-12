# Usage
Use `RowVersionValueConverter.Instance` to define the conversion from `byte[]` to `long` and vice versa.

``` csharp
modelBuilder.Entity<Customer>()
            .Property(c => c.RowVersion)
            ...
            .HasConversion(RowVersionValueConverter.Instance);
```