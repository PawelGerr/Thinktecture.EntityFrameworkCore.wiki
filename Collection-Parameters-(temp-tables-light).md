Required Nuget Package:  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.PostgreSQL](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.PostgreSQL.svg?label=Thinktecture.EntityFrameworkCore.PostgreSQL&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.PostgreSQL/)  
[![Thinktecture.EntityFrameworkCore.MySql](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.MySql.svg?label=Thinktecture.EntityFrameworkCore.MySql&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.MySql/)  

**SQL Server** requires JSON support (SQL Server 2016 or later, Azure SQL Database). **MySQL** requires `JSON_TABLE` (MySQL 8.0.4 or later). When the configured server version is older, the first use of the `DbContext` throws an `InvalidOperationException`.

Converts a collection of values or complex objects to an `IQueryable<T>`.

* [Configuration](#configuration)
* [Usage](#usage)
* [Behind the scenes](#behind-the-scenes)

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
                               // PostgreSQL
                               //.UseNpgsql("conn-string", npgsqlOptions =>
                               //                          {
                               //                                npgsqlOptions.AddCollectionParameterSupport();
                               //                          })
                               // MySQL
                               //.UseMySql("conn-string", serverVersion, mySqlOptions =>
                               //                          {
                               //                                mySqlOptions.AddCollectionParameterSupport();
                               //                          })
```

`AddCollectionParameterSupport` (same signature on SQL Server and PostgreSQL) accepts a few optional arguments. The MySQL method has the first three arguments only; it has no `useDeferredSerialization`.

```csharp
AddCollectionParameterSupport(
   JsonSerializerOptions? jsonSerializerOptions = null,         // custom JSON serialization options
   bool addCollectionParameterSupport = true,                  // set to false to disable the feature
   bool configureCollectionParametersForPrimitiveTypes = true, // auto-register primitives (int, Guid, string, ...)
   bool useDeferredSerialization = false)                      // see below
```

| Parameter | Default | Effect |
|---|---|---|
| `jsonSerializerOptions` | `null` | Custom `System.Text.Json` options used to serialize the collection. |
| `addCollectionParameterSupport` | `true` | Enables/disables the feature. |
| `configureCollectionParametersForPrimitiveTypes` | `true` | When `true`, primitive types (`int`, `Guid`, `bool`, `decimal`, `string`, ...) are registered automatically. |
| `useDeferredSerialization` | `false` | When `false`, the collection is serialized **when the parameter is created** (i.e. in `CreateScalarCollectionParameter`/`CreateComplexCollectionParameter`). When `true`, serialization is deferred **until the query is executed**. |

## Introduce Types to be convertible

The types have to be introduced to EF before using them.
Use `ConfigureScalarCollectionParameter` for introduction and configuration of primitive values like `Guid`, `string`, etc.
Use `ConfigureComplexCollectionParameter` for introduction and configuration of (complex) objects.

> Remarks: Collection parameters for primitive types like `int`, `Guid`, `bool`, `decimal`, `string`, etc. are registered automatically.

```csharp
public record MyParameter(Guid Column1, int Column2); // A complex object with 2 properties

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
      modelBuilder.ConfigureScalarCollectionParameter<decimal>(builder =>   // scalar values
                               {
                                  builder.Property(e => e.Value).HasPrecision(10, 5);
                               });

      modelBuilder.ConfigureComplexCollectionParameter<MyParameter>(builder => // complex object
                               {
                                  // ...
                               });
   }
}
```

# Usage

Use `CreateScalarCollectionParameter` or `CreateComplexCollectionParameter` to convert a collection into an `IQueryable`.

An example with a collection of `Guids`, which is scalar (primitive) value.

```csharp
List<Guid> customerIds = ...;

IQueryable<Guid> customerIdsQuery = ctx.CreateScalarCollectionParameter(customerIds);

// Use the "IQueryable<Guid>" as you need to
var customers = await ctx.Customers.Where(c => customerIdsQuery.Contains(c.Id)).ToListAsync();
```

> Both `CreateScalarCollectionParameter` and `CreateComplexCollectionParameter` take an optional `applyDistinct` parameter (default `true`), which applies `DISTINCT` on the provided values. Keeping it `true` is **highly recommended** — duplicate-free input produces better execution plans. Set it to `false` only if you need duplicates preserved:
> ```csharp
> ctx.CreateScalarCollectionParameter(customerIds, applyDistinct: false);
> ```

An example with a collection of complex objects having 2 properties.

```csharp
var parameters = new[] { new MyParameter(customerId, 42) };

IQueryable<MyParameter> parametersQuery = ctx.CreateComplexCollectionParameter(parameters);

// Use the "IQueryable<MyParameter>" as you need to
var customers = await ctx.Customers
                         .Join(parametersQuery,
                               c => c.Id,
                               t => t.Column1,
                               (c, t) => new { Customer = c, Number = t.Column2 })
                         .ToListAsync();
```

# Behind the scenes

The provided values to `CreateScalarCollectionParameter` and objects to `CreateComplexCollectionParameter` are serialized to JSON using the library `System.Text.Json`. On **SQL Server** the JSON string is sent as a `SqlParameter` and processed using `OPENJSON`. On **PostgreSQL** the JSON string is processed using PostgreSQL's JSON functions. On **MySQL** the JSON string is processed using `JSON_TABLE`, see [MySQL specifics](#mysql-specifics).

This approach usually don't require any adjustments on anything when working with **scalar values**.

When working with **complex objects** then the JSON properties must match the property names of the .NET type. Here is an example.
Given is a `record` with 2 properties:

```csharp
public record MyParameter(Guid Column1, int Column2);
```

Default JSON serialization is:

```json
{ "Column1": "...", "Column2": 42 }
```

As we can see the JSON properties `Column1` and `Column2` match the .NET property names `Column1` and `Column2`. With default configurations of `System.Text.Json` the names should match automatically.

If not (for some reason), then you can adjust the names with `JsonPropertyNameAttribute`.

``` csharp
public record MyParameter(
   [property: JsonPropertyName("Column1")] Guid Column1,
   int Column2);
```

Alternatively, you can control virtually the whole JSON serialization by passing in your `JsonSerializerOptions` with custom `JsonConverters`.

```csharp
var services = new ServiceCollection()
                       .AddDbContext<DemoDbContext>(builder => builder
                               // SQL Server
                               .UseSqlServer("conn-string", sqlOptions =>
                                                            {
                                                                 var jsonSerializerOptions = new JsonSerializerOptions();

                                                                 sqlOptions.AddCollectionParameterSupport(jsonSerializerOptions);
                                                            })
                               // PostgreSQL
                               //.UseNpgsql("conn-string", npgsqlOptions =>
                               //                          {
                               //                                var jsonSerializerOptions = new JsonSerializerOptions();
                               //
                               //                                npgsqlOptions.AddCollectionParameterSupport(jsonSerializerOptions);
                               //                          })
```

# MySQL specifics

MySQL reads the JSON string with `JSON_TABLE`:

```sql
SELECT `Value` FROM JSON_TABLE(@json, '$[*]' COLUMNS (`Value` int PATH '$' ERROR ON ERROR)) AS `collection` LIMIT @count
```

* `ERROR ON ERROR`: a value that does not fit the column type raises an error (for example error 3156, 3666 or 3669) instead of a `NULL`. A JSON `null` stays `NULL`. A missing property of a complex object becomes `NULL`, so a `JsonSerializerOptions` that omits `null` properties works.
* `decimal`, `TimeSpan`, `DateTime` and `DateTimeOffset` values are serialized as strings that MySQL can parse, because `JSON_TABLE` reads JSON numbers as `DOUBLE` and does not accept the .NET formats of `TimeSpan`, `DateTime` and `DateTimeOffset`.
* A `DateTimeOffset` value is sent as its UTC date and time (`yyyy-MM-dd HH:mm:ss.ffffff`), the form in which the provider stores a `DateTimeOffset`. A comparison with a `DateTimeOffset` column therefore works in every session time zone. Fractions below one microsecond are truncated.
* `byte[]` values are not supported in collection parameters. The JSON contains the Base64 text, which never equals a binary column.
* The JSON paths of complex objects use `PropertyNamingPolicy` and `[JsonPropertyName]` of the `JsonSerializerOptions`.
* The string columns of `JSON_TABLE` get the charset and the collation of the EF Core model, like [temp tables](Temp-Tables#mysql-specifics). If the database tables use another collation than the model, a comparison with a table column fails with error 1267. A parameter with a `_bin` collation compares case-sensitively with a `_ci` column and cannot use the index of that column.
* A `Guid` collection with the connection setting `GuidFormat=Binary16` raises error 3669.
* On MySQL, `EF.Parameter(list)` needs `EnablePrimitiveCollectionsSupport()` of the provider Microting.EntityFrameworkCore.MySql, also in a query without this library. Without it, the query fails with "... Primitive collections support has not been enabled.".
