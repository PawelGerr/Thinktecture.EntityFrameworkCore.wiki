Required Nuget Package:  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.PostgreSQL](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.PostgreSQL.svg?label=Thinktecture.EntityFrameworkCore.PostgreSQL&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.PostgreSQL/)  
[![Thinktecture.EntityFrameworkCore.MySql](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.MySql.svg?label=Thinktecture.EntityFrameworkCore.MySql&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.MySql/)  
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)  

Allows creation and bulk insert of values and complex objects into temp tables.

* [Configuration](#configuration)
* [Usage](#usage)
  * [All-in-one: create and insert](#all-in-one-create-and-insert)
  * [Two-step: create then insert separately](#two-step-create-then-insert-separately)
  * [Complex types](#complex-types)
* [Bulk Insert Options](#bulk-insert-options)
  * [Temp tables with a subset of properties](#temp-tables-with-a-subset-of-properties)
  * [Primary key creation](#primary-key-creation)
  * [Typical SqlBulkCopy options (SQL Server)](#typical-sqlbulkcopy-options-sql-server)
  * [Reuse of the temp table within the same connection](#reuse-of-the-temp-table-within-the-same-connection)
  * [Collation handling (PostgreSQL)](#collation-handling-postgresql)
  * [MySQL specifics](#mysql-specifics)
* [Temp Table Creation Options](#temp-table-creation-options)
* [Recommendations](#recommendations)
* [Limitations](#limitations)

# Configuration

## Enable temp table support

Enable temp table support using the extension method `AddBulkOperationSupport`.

> If you are using Lazy Loading then disable the registration of temp tables for primites types `sqlOptions.AddBulkOperationSupport(configureTempTablesForPrimitiveTypes: false)`.

``` csharp
var services = new ServiceCollection()
                       .AddDbContext<DemoDbContext>(builder => builder
                               // SQL Server
                               .UseSqlServer("conn-string", sqlOptions =>
                                                            {
                                                                 sqlOptions.AddBulkOperationSupport();
                                                            })
                               // PostgreSQL
                               //.UseNpgsql("conn-string", npgsqlOptions =>
                               //                          {
                               //                                npgsqlOptions.AddBulkOperationSupport();
                               //                          })
                               // MySQL
                               //.UseMySql("conn-string", serverVersion, mySqlOptions =>
                               //                          {
                               //                                mySqlOptions.AddBulkOperationSupport();
                               //                          })
                               // SQLite
                               //.UseSqlite("conn-string", sqliteOptions =>
                               //                          {
                               //                                sqliteOptions.AddBulkOperationSupport();
                               //                          })
```

## Configure Temp Tables

Before using a temp table with EF Core, we have to *introduce* it to our `DbContext` using the extension method `ConfigureTempTable` with desired column type(s). The extension method returns an instance of `EntityTypeBuilder<TEntity>` for further configuration if necessary.

> Remarks: For different column types we have to make multiple calls of `ConfigureTempTable`. For example one temp table with `Guid`, the other with `Guid?` (i.e. nullable `Guid`), the third with a `string`, etc. Btw, temp tables for primitive types like `int`, `Guid`, `bool`, `decimal`, `string`, etc. are registered automatically.

The temp-table entities are "keyless" by default, i.e. they have no primary key.

To get a keyed temp table (e.g. so the database can use the key when joining against it), pass `isKeyless: false`. The built-in `ConfigureTempTable<...>` overloads then automatically create a primary key over `Column1` (and `Column2` for the two-column overload), configured as `ValueGeneratedNever()`:

```csharp
modelBuilder.ConfigureTempTable<Guid>(isKeyless: false);          // PK on Column1
modelBuilder.ConfigureTempTable<Guid, Guid>(isKeyless: false);    // composite PK on Column1, Column2

// combine with further configuration:
modelBuilder.ConfigureTempTable<decimal>(isKeyless: false, builder =>
                                     {
                                        builder.Property(e => e.Column1).HasPrecision(10, 5);
                                     });
```

For custom temp-table types, `ConfigureTempTableEntity<MyTempTable>(isKeyless: false)` removes the keyless marker but does **not** infer a key for you — define it yourself via the `buildAction` (e.g. `builder.HasKey(e => e.Id)`).

```csharp
public class DemoDbContext : DbContext
{
   ...

   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      ...

      /* Registrations without further configuration */

      modelBuilder.ConfigureTempTable<Guid>();                // introduces a table with 1 column of type Guid
      modelBuilder.ConfigureTempTable<Guid, Guid>();          // introduces a table with 2 columns
      modelBuilder.ConfigureTempTableEntity<MyTempTable>();   // custom type with N columns

      /* Registrations with further configuration */

      modelBuilder.ConfigureTempTable<decimal>(builder =>
                                           {
                                              builder.Property(e => e.Column1).HasPrecision(10, 5);
                                           });
      modelBuilder.ConfigureTempTableEntity<MyTempTable>(builder =>
                                           {
                                              builder.Property(e => e.MyDecimalProperty).HasPrecision(10, 5);
                                              builder.Property(e => e.MyStringProperty).HasMaxLength(200);
                                           });
   }
}
```


A value converter configured on the column (for example `builder.Property(e => e.Column1).HasConversion<MyConverter>()`) is applied when the values are inserted with `BulkInsertValuesIntoTempTableAsync` and when they are read through `Query`, in the same way as for the properties of an entity.

# Usage

> Remarks: The database connection is opened before creation of a temp table automatically. The connection must stay open the whole time because a temp table becomes inaccessible after the connection is closed.

## All-in-one: create and insert

Use one of the extension methods overloads of `BulkInsertValuesIntoTempTableAsync`/`BulkInsertIntoTempTableAsync` to create a temp table and to insert data into it in a single call.

Bulk insert of value and complex objects into temp tables with default settings:

``` csharp
// 1 column
List<Guid> ids = ...;
await using var tempTable = await ctx.BulkInsertValuesIntoTempTableAsync(ids);

IQueryable<Guid> query = tempTable.Query;


// 2 columns
List<(Guid customerId, Guid productId)> tuples = ...;
await using var tempTable = await ctx.BulkInsertValuesIntoTempTableAsync(tuples);

IQueryable<TempTable<Guid, Guid>> query = tempTable.Query;


// custom entity
List<Customer> customersToInsert = ...;
await using var tempTable = await ctx.BulkInsertIntoTempTableAsync(customersToInsert);

IQueryable<Customer> query = tempTable.Query;
```

The returned object `tempTable` is of type `ITempTableQuery<T>`. The `ITempTableQuery<T>` is an `IAsyncDisposable/IDisposable` so the caller can `Dispose` (i.e. `DROP`) the temp table and close the previously opened connection.

The `ITempTableQuery<T>` also exposes `NumberOfInsertedRows` which reports how many rows were inserted into the temp table:

```csharp
List<Customer> customersToInsert = ...;
await using var tempTable = await ctx.BulkInsertIntoTempTableAsync(customersToInsert);

int insertedCount = tempTable.NumberOfInsertedRows;
```

> **Remarks**: Closing the connection by disposing the `ITempTableQuery<T>` is a good practice, especially if the lifetime of the `DbContext` is managed manually and not by DI.
But, if the temp table is being used during a request of an [ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/) application then *forgetting* to dispose the temp table is not critical in most cases because the instances of `DbContexts` (and the `DbConntection` inside them) are very short-lived and will be disposed of automatically at the end of the request. After that, the disposed `DbConnection` is added back to internal connection pool and is being *reset* before reuse so the next request don't have access to the temp tables from the previous one.

## Two-step: create then insert separately

Use `CreateTempTableAsync` to create an empty temp table first, and then insert data into it separately using one of the `BulkInsertIntoTempTableAsync`/`BulkInsertValuesIntoTempTableAsync` overloads that accept an `ITempTableReference`. This approach is useful when you need more control over the table lifecycle, for example if you want to insert data in multiple batches.

### Creating an empty temp table

```csharp
// Generic overload (recommended)
var options = new TempTableCreationOptions();
await using var tempTable = await ctx.CreateTempTableAsync<Customer>(options);

string tableName = tempTable.Name; // the actual name of the temp table in the database
```

The returned object `tempTable` is of type `ITempTableReference`. Like `ITempTableQuery<T>`, it implements `IAsyncDisposable/IDisposable` to drop the temp table and close the previously opened connection on dispose. However, unlike `ITempTableQuery<T>`, it does **not** provide a `Query` or `NumberOfInsertedRows` property.

Use the corresponding provider-specific options for provider-specific settings:

```csharp
// SQL Server: adds "COLLATE database_default" to string columns
var options = new SqlServerTempTableCreationOptions
{
   UseDefaultDatabaseCollation = true
};

await using var tempTable = await ctx.CreateTempTableAsync<Customer>(options);
```

```csharp
// PostgreSQL: collation handling
var options = new NpgsqlTempTableCreationOptions
{
   SplitCollationComponents = false
};

await using var tempTable = await ctx.CreateTempTableAsync<Customer>(options);
```

```csharp
// SQLite: uses the base TempTableCreationOptions
var options = new TempTableCreationOptions();

await using var tempTable = await ctx.CreateTempTableAsync<Customer>(options);
```

### Creating a temp table with a subset of columns

Use `PropertiesToInclude` to create a temp table containing only specific columns:

```csharp
var options = new TempTableCreationOptions
{
   PropertiesToInclude = IEntityPropertiesProvider.Include<Customer>(c => new { c.Id, c.FirstName })
};

await using var tempTable = await ctx.CreateTempTableAsync<Customer>(options);
```

### Inserting data into an existing temp table

Once you have an `ITempTableReference`, use the overloads that accept a `tempTable` parameter to insert data:

```csharp
var options = new TempTableCreationOptions();
await using var tempTable = await ctx.CreateTempTableAsync<Customer>(options);

// Insert data (returns Task, not ITempTableQuery<T>)
List<Customer> batch1 = ...;
await ctx.BulkInsertIntoTempTableAsync(batch1, tempTable);

// Insert more data into the same temp table
List<Customer> batch2 = ...;
await ctx.BulkInsertIntoTempTableAsync(batch2, tempTable);

// For values (primitives / tuples)
List<Guid> ids = ...;
await using var valueTable = await ctx.CreateTempTableAsync<TempTable<Guid>>(new TempTableCreationOptions());
await ctx.BulkInsertValuesIntoTempTableAsync(ids, valueTable);
```

> **Remarks**: The overloads that insert into an existing temp table return `Task` (not `Task<ITempTableQuery<T>>`), since the table already exists and the caller already holds a reference to it.

## Complex types

A temp table entity can contain [complex types](https://learn.microsoft.com/en-us/ef/core/modeling/complex-types) that are mapped with `ComplexProperty`. The complex type can be a class or a struct, and complex types can be nested. Each member of a complex type becomes a column of the temp table. The columns use the configured column names, for example `EffectiveMessage_ReceivedAt` by EF Core convention or the name from `HasColumnName`. `tempTable.Query` reads the columns back into the complex type.

A nullable (optional) complex property is supported as well. Its member columns are created as `NULL` columns, also when the type of a member is not nullable. A `null` value is inserted as `NULL` into every member column, and `tempTable.Query` reads such a row back as `null`. When the complex type is configured with `HasDiscriminator()`, the temp table gets the discriminator column. The bulk insert writes the discriminator value of the complex type for a non-null value and `NULL` for a `null` value. A required (non-nullable) complex property of a class type that is `null` on the entity is inserted as `NULL` into every member column, and the database rejects the value for a `NOT NULL` column.

On SQL Server, PostgreSQL and MySQL, a string member of a complex type gets the collation that is configured with `UseCollation`, in the same way as a string property of the entity itself.

```csharp
public readonly record struct TextPair(string WithCollation, string WithoutCollation);

public class MyTempTable
{
   public Guid Id { get; set; }
   public TextPair Texts { get; set; }
}

modelBuilder.ConfigureTempTableEntity<MyTempTable>(builder =>
   builder.ComplexProperty(e => e.Texts, c => c.Property(t => t.WithCollation).UseCollation("C")));

// PostgreSQL
List<MyTempTable> rows = ...;
await using var tempTable = await ctx.BulkInsertIntoTempTableAsync(rows, new NpgsqlTempTableBulkInsertOptions());

// columns: "Id", "Texts_WithCollation" COLLATE "C", "Texts_WithoutCollation"
var texts = await tempTable.Query.Select(e => e.Texts.WithCollation).ToListAsync();
```

# Bulk Insert Options

Use the corresponding implementation of `ITempTableBulkInsertOptions` to configure the creation of the temp tables and the insertion of values/entities into temp table.

* SQL Server: `SqlServerTempTableBulkInsertOptions`
* PostgreSQL: `NpgsqlTempTableBulkInsertOptions`
* MySQL: `MySqlTempTableBulkInsertOptions`
* SQLite: `SqliteTempTableBulkInsertOptions`

## Temp tables with a subset of properties

By default, the temp table is created for all properties of an entity. You can use `PropertiesToInsert` to specify which columns to insert.

When inserting only a subset of properties, you should also set `UsePropertiesToInsertForTempTableCreation` to `true` so that the temp table is created with only the selected columns:

```csharp
var options = new SqlServerTempTableBulkInsertOptions
{
   PropertiesToInsert = IEntityPropertiesProvider.Include<Customer>(c => new { c.Id, c.FirstName, c.LastName }),
   // use "IEntityPropertiesProvider.Exclude" to exclude properties

   // required so the temp table is created with selected properties only
   Advanced = { UsePropertiesToInsertForTempTableCreation = true }
};

await using var tempTable = await ctx.BulkInsertIntoTempTableAsync(customersToInsert, options);

// we may access included properties only
var query = await tempTable.Query.Select(c => new { c.Id, c.FirstName, c.LastName });
```

### UsePropertiesToInsertForTempTableCreation

The `Advanced.UsePropertiesToInsertForTempTableCreation` setting controls whether the temp table structure matches the selected properties or the full entity:

* **`true`** (recommended when using `PropertiesToInsert`): The temp table is created with **only the selected columns**. Excluded columns do not exist in the temp table, so there are no NOT NULL constraint issues.
* **`false`** (default): The temp table is created with **all columns** from the entity, but only the selected columns are populated during the bulk insert. Excluded columns receive `NULL` values. If any excluded column has a `NOT NULL` constraint (e.g., a non-nullable value type like `int` or a required `string` property), the database will throw a constraint violation error.

For example, given an entity with a required `Count` column (type `int`, which is always `NOT NULL` in the database), using `PropertiesToInsert` to insert only the `Id` column with `UsePropertiesToInsertForTempTableCreation = false` will fail:

```csharp
// This will FAIL with a NOT NULL constraint violation because the temp table
// has all columns (including the NOT NULL "Count" column) but only "Id" is inserted.
var options = new SqlServerTempTableBulkInsertOptions
{
   PropertiesToInsert = IEntityPropertiesProvider.Include<Customer>(c => c.Id),
   Advanced = { UsePropertiesToInsertForTempTableCreation = false } // default
};

// Throws: "Cannot insert the value NULL into column 'Count'..." (SQL Server)
//         "NOT NULL constraint failed..." (SQLite)
//         "null value in column ... violates not-null constraint" (PostgreSQL)
await ctx.BulkInsertIntoTempTableAsync(customers, options);
```

To avoid this, set `UsePropertiesToInsertForTempTableCreation = true` so the temp table only contains the columns you are inserting:

```csharp
// This works because the temp table only has the "Id" column.
var options = new SqlServerTempTableBulkInsertOptions
{
   PropertiesToInsert = IEntityPropertiesProvider.Include<Customer>(c => c.Id),
   Advanced = { UsePropertiesToInsertForTempTableCreation = true }
};

await using var tempTable = await ctx.BulkInsertIntoTempTableAsync(customers, options);
```

## Primary Key Creation

By default, a primary key is created if the corresponding entity has a primary key defined. Use the options to change this behavior.

``` csharp
var options = new SqlServerTempTableBulkInsertOptions
{
   PrimaryKeyCreation = IPrimaryKeyPropertiesProvider.EntityTypeConfiguration // default
};

await ctx.BulkInsertIntoTempTableAsync(customersToInsert, options);
```

Alternatives are:
* `None`: No primary key is created.
* `EntityTypeConfiguration`: The primary key is created according the entity configuration.
* `AdaptiveEntityTypeConfiguration`: Creates a primary key according to the configuration of the entity. Properties are skipped which are not part of the actual temp table.
* `AdaptiveForced`: Creates a primary key according to the configuration of the entity. If the entity is keyless then all its properties are used for creation of the primary key. Columns which are not part of the actual temp table are skipped.
* A custom implementation of `IPrimaryKeyPropertiesProvider`.


When using this feature with **MS SQL Server** then you can specify **when** the primary key should be created: `BeforeBulkInsert` or `AfterBulkInsert` (default).

``` csharp
var options = new SqlServerTempTableBulkInsertOptions
{
    MomentOfPrimaryKeyCreation = MomentOfSqlServerPrimaryKeyCreation.AfterBulkInsert // default
};

await ctx.BulkInsertIntoTempTableAsync(customersToInsert, options);
```

## Typical SqlBulkCopy options (SQL Server)

```csharp
var options = new SqlServerTempTableBulkInsertOptions
{
  BatchSize = 5_000,
  EnableStreaming = true,
  BulkCopyTimeout = TimeSpan.FromSeconds(5),
  SqlBulkCopyOptions = SqlBulkCopyOptions.Default // default
};
```

With the default `SqlBulkCopyOptions.Default`, SQL Server generates the value of an identity column of the temp table and ignores the value of the entity. A column of the temp table is an identity column when it is one in the EF Core model, for example an `int` key by convention, or `UseIdentityColumn()`. Set `SqlBulkCopyOptions.KeepIdentity` to write the value of the entity, for example when a query joins the temp table by this column.

## Reuse of the temp table within the same connection

```csharp
var options = new SqlServerTempTableBulkInsertOptions
{
  DropTableOnDispose = false,
  TruncateTableIfExists = true
};
```

## Collation handling (PostgreSQL)

When creating temp tables for string columns that have a custom collation, the collation is included in the column definition. By default, collation strings containing a `.` are interpreted as `schema.collation_name` and each component is escaped separately (e.g., `myschema.ci` becomes `COLLATE "myschema"."ci"`).

If your collation name itself contains a dot and should not be split, set `SplitCollationComponents` to `false`. In that case the entire collation string is escaped as a single identifier (e.g., `myschema.ci` becomes `COLLATE "myschema.ci"`).

```csharp
// Via NpgsqlTempTableCreationOptions (when creating temp tables directly)
var creationOptions = new NpgsqlTempTableCreationOptions
{
   SplitCollationComponents = false // default is true
};

await using var tempTable = await tempTableCreator.CreateTempTableAsync(entityType, creationOptions);

// Via NpgsqlTempTableBulkInsertOptions (when using bulk insert into temp tables)
var bulkInsertOptions = new NpgsqlTempTableBulkInsertOptions
{
   SplitCollationComponents = false // default is true
};

await using var tempTable = await ctx.BulkInsertIntoTempTableAsync(entities, bulkInsertOptions);

// Via NpgsqlBulkOperationTempTableOptions (when using bulk update/upsert operations)
var updateOptions = new NpgsqlBulkUpdateOptions
{
   TempTableOptions = { SplitCollationComponents = false }
};

await ctx.BulkUpdateAsync(entities, updateOptions);
```

## MySQL specifics

MySQL creates a temp table with `CREATE TEMPORARY TABLE`. The table belongs to the connection and is dropped with `DROP TEMPORARY TABLE IF EXISTS`.

* **Charset and collation**: the string columns get the charset and the collation of the EF Core model, in the same way as the migrations of the MySQL provider write them. The model value comes from the property, the complex type member, the entity type or the model. Without a configuration, the provider default applies: charset `utf8mb4` with its default collation `utf8mb4_0900_ai_ci`. If the database tables were created manually with another collation, configure the same collation in the model (`modelBuilder.UseCollation(...)`, or on the entity or the property). Otherwise a join or a comparison between a temp table and a regular table fails with error 1267 ("Illegal mix of collations").
* **Insert path**: the rows are inserted with the insert path of the registration (multi-row `INSERT` or `MySqlBulkCopy`), see [MySQL-specific options](Bulk-Insert#mysql-specific-options). `MySqlTempTableBulkInsertOptions` has `MaxParametersPerStatement` and `CommandTimeout`.
* **`Advanced.UsePropertiesToInsertForTempTableCreation`** behaves as on the other providers. The default is `false`.
* **Defaults**: a literal default value of a `TEXT`, `BLOB` or `JSON` column is written as `DEFAULT (literal)`, because MySQL accepts only an expression as default for these types. A string default value with a line break is written as a quoted literal that contains the line break. A `TimeSpan` default value is written as the quoted text `'[-]HH:mm:ss.ffffff'` with the total hours. Therefore a negative value and a value of 24 hours or more keep their value. MySQL rounds the fraction to the precision of the column and rejects a value outside `-838:59:59` to `838:59:59`.
* **AUTO_INCREMENT**: a temp table entity (`ConfigureTempTableEntity`) with an auto-increment property gets an `AUTO_INCREMENT` column. MySQL requires this column to be part of the primary key, otherwise the creation throws a `NotSupportedException`. A temp table of a regular entity keeps the inserted ids.
* **One reference per statement**: MySQL cannot reference the same temp table twice in one statement. A self-join, an `EXISTS` subquery or a `UNION` over the same temp table fails with error 1137 ("Can't reopen table").
* **XA transactions**: inside a `TransactionScope` with `UseXaTransactions=true` (the default of MySqlConnector), MySQL rejects `CREATE TEMPORARY TABLE` with error 4091 as long as the server setting `xa_detach_on_prepare` is `ON` (the default). With `UseXaTransactions=false`, temp tables work inside a `TransactionScope`.
* **Name of a model table**: a MySQL temporary table hides the regular table with the same name for the connection. Queries and `SaveChanges` would then use the temporary table, and its rows are lost when it is dropped. Therefore `CreateTempTableAsync` and `BulkInsertIntoTempTableAsync` throw a `NotSupportedException` before the first statement when the temp table name equals the name of a table of the model, for example with `DefaultTempTableNameProvider` for a regular entity. The names are compared case-insensitively. Only tables are checked, not views. Use `ReusingTempTableNameProvider` (the default), a temp table entity (`ConfigureTempTableEntity<T>()`), or another `ITempTableNameProvider` that returns a name that is not a table of the model.
* **`sql_require_primary_key`**: with `sql_require_primary_key=ON`, which is common on managed MySQL services, a temp table without a primary key fails with error 3750. This affects `BulkInsertValuesIntoTempTableAsync` and keyless entities with the default `PrimaryKeyCreation`. Set `PrimaryKeyCreation = IPrimaryKeyPropertiesProvider.AdaptiveForced`, which makes all columns the primary key. The columns must be NOT NULL (error 1171 otherwise), a `string` column needs `HasMaxLength` (error 1170 otherwise), and the rows must be distinct (error 1062 otherwise). If one of these conditions cannot be met, use a temp table entity with a key.
* **Schema**: MySQL has no schemas. A temp table is always created in the current database.

# Temp Table Creation Options

When using `CreateTempTableAsync` (the two-step approach), use `ITempTableCreationOptions` / `TempTableCreationOptions` to configure how the temp table is created. These options are separate from `ITempTableBulkInsertOptions`, which combines both creation and insertion settings for the all-in-one approach.

| Property | Default | Description |
|----------|---------|-------------|
| `TruncateTableIfExists` | `false` | Truncates/drops the temp table if it exists already. If `false`, no EXISTS check is performed (the table is assumed to be new). |
| `TableNameProvider` | `ReusingTempTableNameProvider` | Controls temp table naming. `ReusingTempTableNameProvider` (the default) names the table `<table name>_<n>` and reuses the number after the temp table is disposed. `DefaultTempTableNameProvider` uses the table name of the entity without a suffix. |
| `PrimaryKeyCreation` | `EntityTypeConfiguration` | Controls whether and how a primary key is created. See [Primary key creation](#primary-key-creation). |
| `PropertiesToInclude` | `null` (all properties) | Create the temp table with only a subset of the entity's columns. |
| `DropTableOnDispose` | `true` | Whether to drop the temp table when the returned `ITempTableReference` is disposed. |

Provider-specific additions:

* **SQL Server** (`SqlServerTempTableCreationOptions`): `UseDefaultDatabaseCollation` — adds `COLLATE database_default` to string columns.
* **PostgreSQL** (`NpgsqlTempTableCreationOptions`): `SplitCollationComponents` — controls collation string escaping (see [Collation handling](#collation-handling-postgresql)).

# Table-per-hierarchy (TPH)

`BulkInsertIntoTempTableAsync` and `CreateTempTableAsync` support regular entity types that are mapped with [table-per-hierarchy (TPH)](https://learn.microsoft.com/en-us/ef/core/modeling/inheritance#table-per-hierarchy-and-discriminator-configuration). A collection that is typed as the base type can contain instances of all types of the hierarchy, and `tempTable.Query` reads every row back as its own type. The page [Entity Inheritance (TPH)](Entity-Inheritance-(TPH)) gives an overview of all operations that support inheritance.

```csharp
// "Circle" and "Rectangle" derive from "Shape"
List<Shape> shapes =
[
   new Circle { Id = Guid.NewGuid(), Name = "c1", Radius = 3 },
   new Rectangle { Id = Guid.NewGuid(), Name = "r1", Width = 4, Height = 5 }
];

await using var tempTable = await ctx.BulkInsertIntoTempTableAsync(shapes);

// returns a "Circle" and a "Rectangle"
List<Shape> loaded = await tempTable.Query.ToListAsync();
```

The following rules apply:

* **Columns:** The temp table has the columns of the type of the collection, of its base types and of its derived types, and the discriminator. Two sibling types can map a property to the same column. Such a shared column appears once, and every row writes the property of its own type. A column that the type of a row does not have gets `NULL`. For a collection that is typed as a derived type, `tempTable.Query` filters on the discriminator, as every EF Core query does.
* **Discriminator:** The discriminator is always part of the temp table and is always written, also when `PropertiesToInsert` does not name it and with `UsePropertiesToInsertForTempTableCreation = true`. Its value is the value that the model configures for the type of the row. The value of a CLR discriminator property is never read. `Exclude` of a CLR discriminator property throws an `InvalidOperationException`.
* **Subset of columns:** With `UsePropertiesToInsertForTempTableCreation = true`, the temp table has the selected columns and the discriminator. `tempTable.Query` then has the same limits as for every other subset of columns.
* **Selecting columns:** `IEntityPropertiesProvider.Include` and `IEntityPropertiesProvider.Exclude` accept a member of a derived type through a cast, for example `s => ((Circle)s).Radius`. A member of the primary key of the temp table (`IPrimaryKeyPropertiesProvider`) must be declared on the type of the collection or on one of its base types. Such a member also works through a cast to a derived type, for example `IPrimaryKeyPropertiesProvider.From<Shape>(s => ((Circle)s).Id)`. A member that is declared on a derived type throws a `NotSupportedException` ("... cannot be used as a key property ..."). A cast to an unmapped subclass selects the member of the nearest mapped base type of the subclass. When that base type is not an entity type of the hierarchy, the selection throws an `InvalidOperationException` ("... is not an entity type of the hierarchy of ...").
* **Names:** All types of one hierarchy share one sequence of temp table names. Therefore two temp tables of two types of one hierarchy get different names on one connection.
* **Invalid rows:** An entity whose type is not a concrete type of the collection type throws an `InvalidOperationException`. The type is checked while the rows are sent. Therefore an invalid row in the middle of the input fails after the earlier rows were sent, with the atomicity of every other exception of the source.
* **Owned types:** Temp tables do not support owned types (see [Owned Entity Types](#owned-entity-types)). The owned types of the base types of the collection type count as well, so a temp table of a derived type with an owned type on a base type throws a `NotSupportedException`. An owned type that is declared on a derived type throws a `NotSupportedException` as well.
* **Shadow properties:** A shadow property other than the discriminator is read through `ctx.Entry(entity)` (see [Shadow Properties](#shadow-properties)).
* **Other inheritance mappings:** Only TPH is supported. Temp tables have no special handling and no check for table-per-type (TPT) and table-per-concrete-type (TPC) mappings.

# Recommendations

* Use keyless entities for temp tables, otherwise EF enables change tracking. To prevent unexpected behavior, the temp table query (i.e. `IQueryable<T>`) will come with `AsNoTracking()`.
* Use new classes specifically made for temp tables instead of (re)using the real entities.
* When the query only needs a list of values or of objects with several columns and no index, a collection parameter is the lighter alternative. See [Collection parameters, table-valued parameters and temp tables](Collection-Parameters-(temp-tables-light)#collection-parameters-table-valued-parameters-and-temp-tables).

For broader guidance on how temp tables and the other bulk features interact with the change tracker, see [DbContext Lifetime and Change-Tracking](DbContext-Lifetime-and-Change-Tracking#temp-tables-and-change-tracking).

# Limitations

## Default values

Dependeding on the database you may hit some limitations when using default values. The limitations are applied to both, the default values defined using `HasDefaultValueSql` and `HasDefaultValue`.

```csharp
modelBuilder.Entity<Customer>(builder =>
{
    builder.Property(e => e.StringProperyWithSqlDefaultValue).HasDefaultValueSql("'foo'");
    builder.Property(e => e.StringPropertyWithDefaultValue).HasDefaultValue("bar");
});
```

The Entity Framework Core is able to handle default values properly because every entity is handled individually. Generating individual SQL statements during *bulk insert* would contradict the whole idea of this feature.

Possible solutions:
* Provide all values explicitly (i.e. don't depend on the database or EF to set default values)
* Don't insert entities as a whole, skip the properties with default values

### MS SQL Server

It is not possible to trigger the default value constraint of the SQL Server if the column is `NOT NULL`

* If the corresponding .NET-Property is a reference type (like a `string`) then `SqlBulkCopy` will throw a `InvalidOperationException` with a message `Column 'MyStringColumn' does not allow DBNull.Value.`
* If the corresponding .NET-Property is a not-nullable struct (like an `int`) then the value is written to the database as-is, i.e. if the .NET-value is `0` then `0` is written into database. The same is true for a `Guid`, i.e. an empty `Guid` stays `00000000-0000-0000-0000-000000000000`.

If the column allows `NULL` then .NET-Value `null` will trigger the default value constraint, i.e. we get the expected result.

### SQLite

With SQLite the default value constraint doesn't trigger when trying to send `null / NULL / DBNull.Value` to both `NULL` and `NOT NULL` columns. The only way to trigger the constraint is not to insert the corresponding property alltogether.

## Shadow Properties

If an entity has [shadow properties](https://docs.microsoft.com/en-us/ef/core/modeling/shadow-properties), the library reads their values through `ctx.Entry(entity)` of the `DbContext` that runs the operation. Set the values with `ctx.Entry(entity).Property("Name").CurrentValue = value` on that `DbContext` before the call. The entity does not have to be added or attached. See [When the library reads the change tracker](DbContext-Lifetime-and-Change-Tracking#when-the-library-reads-the-change-tracker).

## System columns (PostgreSQL)

An entity can map a [system column](https://www.postgresql.org/docs/current/ddl-system-columns.html), for example `xmin` through a `uint` property with `[Timestamp]` or `IsRowVersion()`, or `tableoid`. The temp table is created without such a column, because PostgreSQL adds the system columns to every table.

Therefore `tempTable.Query` returns the system columns of the temp table and not the values of the inserted entities. Do not use such a property in a join or in a comparison with another table, because the result is wrong and no exception is thrown. To compare the original value, store it in an ordinary column of a separate temp table entity.

## Owned Entity Types

[Owned entity types](https://docs.microsoft.com/en-us/ef/core/modeling/owned-entities) are not supported.

## SplitQuery

The temp tables cannot be used in queries with `QuerySplittingBehavior.SplitQuery`.
