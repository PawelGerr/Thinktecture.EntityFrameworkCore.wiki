Required Nuget Package:  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.PostgreSQL](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.PostgreSQL.svg?label=Thinktecture.EntityFrameworkCore.PostgreSQL&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.PostgreSQL/)  
[![Thinktecture.EntityFrameworkCore.MySql](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.MySql.svg?label=Thinktecture.EntityFrameworkCore.MySql&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.MySql/)  
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)  

The entity-based [bulk update](Bulk-Update) and [bulk upsert](Bulk-Upsert-(Insert-or-Update)) can return the rows that they changed. Pass a projection `output` to `BulkUpdateAsync` or `BulkInsertOrUpdateAsync`. The method then returns a `List<TResult>` with one result per affected row instead of the number of affected rows. This works on SQL Server, PostgreSQL, MySQL and SQLite.

The feature exists since version 10.6.0 (EF Core 10) and 11.0.0 (EF Core 11), see [Versions and EF Core compatibility](Home#versions-and-ef-core-compatibility).

Use this feature when you need values that the database produced or changed, for example an identity value of an inserted row, a value of a computed column or a `rowversion`. On SQL Server, the result can also contain the values before the operation and the action (`Insert` or `Update`) of every row. The result can also contain the position of the input entity that wrote the row (`RowNumber`), so you can assign the returned values to your entities. The overloads without `output` have no additional cost.

* [Enable the support](#enable-the-support)
* [Usage](#usage)
  * [Model of the examples](#model-of-the-examples)
  * [Bulk update](#bulk-update)
  * [Bulk upsert](#bulk-upsert)
  * [Assign generated values to the input entities](#assign-generated-values-to-the-input-entities)
  * [Generated SQL by provider](#generated-sql-by-provider)
* [SQL Server: values before the operation and action](#sql-server-values-before-the-operation-and-action)
* [The projection](#the-projection)
* [Result](#result)
* [Whole entity](#whole-entity)
  * [Creation of the entity](#creation-of-the-entity)
* [Table-per-hierarchy (TPH)](#table-per-hierarchy-tph)
* [MySQL: select after the write](#mysql-select-after-the-write)
* [SQL Server: OUTPUT clause and triggers](#sql-server-output-clause-and-triggers)
* [Triggers](#triggers)
* [Duplicate keys in the input](#duplicate-keys-in-the-input)
* [Errors and transactions](#errors-and-transactions)
* [Not supported](#not-supported)

## Enable the support

The feature needs the bulk operation support. Enable it with the extension method `AddBulkOperationSupport`, as described in [Bulk-Update](Bulk-Update#enable-bulk-update-support).

> If you are using Lazy Loading then disable the registration of temp tables for primitive types `sqlOptions.AddBulkOperationSupport(configureTempTablesForPrimitiveTypes: false)`.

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

Without `AddBulkOperationSupport`, EF Core throws an `InvalidOperationException`, because the executor of the operation is not registered.

# Usage

The output overloads are extension methods of `DbContext` in the namespace `Thinktecture`. They take the entities, the options of the operation (required), the projection `output` and an optional `CancellationToken`:

```csharp
Task<List<TResult>> BulkUpdateAsync<T, TResult>(
   this DbContext ctx,
   IEnumerable<T> entities,
   IBulkUpdateOptions options,
   Expression<Func<BulkOperationOutput<T>, TResult>> output,
   CancellationToken cancellationToken = default) where T : class;

Task<List<TResult>> BulkInsertOrUpdateAsync<T, TResult>(
   this DbContext ctx,
   IEnumerable<T> entities,
   IBulkInsertOrUpdateOptions options,
   Expression<Func<BulkOperationOutput<T>, TResult>> output,
   CancellationToken cancellationToken = default) where T : class;
```

The parameter of the projection is a `BulkOperationOutput<T>`. It has two properties:

* `New` is the row after the operation.
* `RowNumber` is the zero-based position of the input entity that wrote the row. The position counts the entities in the order in which the operation enumerates `entities`.

The projection selects the columns to return, for example `row => new { row.New.Id, row.New.Name }`. The database returns only the columns that the projection reads and the columns of the properties that are bound to constructor parameters, see [Creation of the entity](#creation-of-the-entity).

## Model of the examples

```csharp
public class Customer
{
   public Guid Id { get; set; }
   public string Name { get; set; }
}
```

The entity type `Customer` is mapped to the table `Customers`.

## Bulk update

```csharp
List<Customer> customersToUpdate = ...;

// PostgreSQL: new NpgsqlBulkUpdateOptions(), MySQL: new MySqlBulkUpdateOptions(), SQLite: new SqliteBulkUpdateOptions()
IBulkUpdateOptions options = new SqlServerBulkUpdateOptions();

var updated = await ctx.BulkUpdateAsync(customersToUpdate,
                                        options,
                                        row => new { row.New.Id, row.New.Name });
```

The options decide the columns to update and the key to match on, as described in [Bulk Update Options](Bulk-Update#bulk-update-options). An entity whose key has no row in the table gives no result.

## Bulk upsert

```csharp
List<Customer> customersToUpsert = ...;

// PostgreSQL: new NpgsqlBulkInsertOrUpdateOptions(), MySQL: new MySqlBulkInsertOrUpdateOptions(), SQLite: new SqliteBulkInsertOrUpdateOptions()
IBulkInsertOrUpdateOptions options = new SqlServerBulkInsertOrUpdateOptions();

var upserted = await ctx.BulkInsertOrUpdateAsync(customersToUpsert,
                                                 options,
                                                 row => new { row.New.Id, row.New.Name });
```

The result contains the inserted rows and the updated rows. The options are described in [Bulk Upsert Options](Bulk-Upsert-(Insert-or-Update)#bulk-upsert-options).

On SQL Server, the type of the options decides the overload. Options of the type `SqlServerBulkUpdateOptions` or `SqlServerBulkInsertOrUpdateOptions` select the SQL Server overload, whose projection receives a `SqlServerMergeOutput<T>` (see [SQL Server: values before the operation and action](#sql-server-values-before-the-operation-and-action)). Options that are typed as `IBulkUpdateOptions` or `IBulkInsertOrUpdateOptions`, as in the examples above, select the provider-independent overload.

## Assign generated values to the input entities

The operation does not write generated values back into the input entities. Read `RowNumber` to find the input entity of a result, and assign the values yourself. The following example sets the generated ids of the inserted products:

```csharp
public class Product
{
   public int Id { get; set; }               // generated by the database
   public required string Name { get; set; } // has a maximum length and a unique index
   public decimal Price { get; set; }
}
```

```csharp
List<Product> products = ...;

// PostgreSQL: new NpgsqlBulkInsertOrUpdateOptions, MySQL: new MySqlBulkInsertOrUpdateOptions, SQLite: new SqliteBulkInsertOrUpdateOptions
IBulkInsertOrUpdateOptions options = new SqlServerBulkInsertOrUpdateOptions
{
   PropertiesToInsert = IEntityPropertiesProvider.Exclude<Product>(p => p.Id),
   PropertiesToUpdate = IEntityPropertiesProvider.Include<Product>(p => p.Price),
   KeyProperties = IEntityPropertiesProvider.Include<Product>(p => p.Name)
};

var results = await ctx.BulkInsertOrUpdateAsync(products, options, row => new { row.RowNumber, row.New.Id });

foreach (var result in results)
{
   products[result.RowNumber].Id = result.Id;
}
```

This example works on all four providers, because the upsert matches on `Name`. The key of the upsert decides whether `RowNumber` is available:

* **SQL Server and SQLite:** `RowNumber` works with every key. The upsert can also match on the generated id itself.
* **PostgreSQL and MySQL:** `RowNumber` works in an upsert that matches on a key that is inserted and not nullable, for example an alternate key such as `Name`. An upsert whose key is not inserted or is nullable throws a `NotSupportedException` before the first statement, see [Not supported](#not-supported). Therefore the generated id cannot be the key of such an upsert.
* **Bulk update:** `RowNumber` works with every key on all providers.

## Generated SQL by provider

The following statements belong to the examples in [Bulk update](#bulk-update) and [Bulk upsert](#bulk-upsert). The statements with `RowNumber` belong to the projection `row => new { row.RowNumber, row.New.Id, row.New.Name }`. The statements that create and fill the temp table are not shown. Without `RowNumber`, they are the same as without `output`.

**SQL Server** adds an `OUTPUT` clause to the `MERGE`:

```sql
-- bulk update
MERGE INTO [Customers] WITH (HOLDLOCK) AS d
USING [#Customers_1] AS s ON (d.[Id] = s.[Id])
WHEN MATCHED THEN
	UPDATE SET d.[Name] = s.[Name]
OUTPUT inserted.[Id], inserted.[Name];

-- bulk upsert
MERGE INTO [Customers] WITH (HOLDLOCK) AS d
USING [#Customers_1] AS s ON (d.[Id] = s.[Id])
WHEN MATCHED THEN
	UPDATE SET d.[Name] = s.[Name]
WHEN NOT MATCHED THEN
	INSERT ([Id], [Name])
	VALUES (s.[Id], s.[Name])
OUTPUT inserted.[Id], inserted.[Name];
```

When the model declares a trigger for the table, the `MERGE` writes the rows into a table variable, and a `SELECT` in the same batch returns them (see [SQL Server: OUTPUT clause and triggers](#sql-server-output-clause-and-triggers)):

```sql
-- bulk upsert, the model declares a trigger
DECLARE @MergeOutput TABLE ([i1] uniqueidentifier NULL, [i2] nvarchar(max) NULL);
MERGE INTO [Customers] WITH (HOLDLOCK) AS d
USING [#Customers_1] AS s ON (d.[Id] = s.[Id])
WHEN MATCHED THEN
	UPDATE SET d.[Name] = s.[Name]
WHEN NOT MATCHED THEN
	INSERT ([Id], [Name])
	VALUES (s.[Id], s.[Name])
OUTPUT inserted.[Id], inserted.[Name] INTO @MergeOutput ([i1], [i2]);
SELECT [i1], [i2] FROM @MergeOutput;
```

With `RowNumber`, the temp table has the additional column `[__ThinktectureRowNumber] int NULL`. The bulk copy fills it with the position of each entity, and the `MERGE` returns it:

```sql
-- bulk upsert with RowNumber
MERGE INTO [Customers] WITH (HOLDLOCK) AS d
USING [#Customers_1] AS s ON (d.[Id] = s.[Id])
WHEN MATCHED THEN
	UPDATE SET d.[Name] = s.[Name]
WHEN NOT MATCHED THEN
	INSERT ([Id], [Name])
	VALUES (s.[Id], s.[Name])
OUTPUT inserted.[Id], inserted.[Name], s.[__ThinktectureRowNumber];
```

**PostgreSQL** adds `RETURNING` to the statement. The bulk update qualifies the returned columns, because the temp table has the same column names:

```sql
-- bulk update
UPDATE "Customers" AS d
SET "Name" = s."Name"
FROM "Customers_1" AS s
WHERE (d."Id" = s."Id")
RETURNING d."Id", d."Name";

-- bulk upsert
INSERT INTO "Customers" ("Id", "Name")
SELECT "Id", "Name" FROM "Customers_1"
ON CONFLICT ("Id") DO UPDATE SET "Name" = EXCLUDED."Name"
RETURNING "Id", "Name";
```

With `RowNumber`, the temp table has the additional identity column `"__ThinktectureRowNumber"`, which numbers the rows in input order. The bulk update returns this column. The `RETURNING` clause of an `INSERT` cannot read the temp table. Therefore the upsert joins the returned rows with the temp table by the key:

```sql
-- bulk update with RowNumber
UPDATE "Customers" AS d
SET "Name" = s."Name"
FROM "Customers_1" AS s
WHERE (d."Id" = s."Id")
RETURNING d."Id", d."Name", s."__ThinktectureRowNumber";

-- bulk upsert with RowNumber
WITH "__ThinktectureBulkOperationOutput" ("r0", "r1", "k0") AS (
INSERT INTO "Customers" ("Id", "Name")
SELECT "Id", "Name" FROM "Customers_1"
ON CONFLICT ("Id") DO UPDATE SET "Name" = EXCLUDED."Name"
RETURNING "Id", "Name", "Id"
)
SELECT o."r0", o."r1", s."__ThinktectureRowNumber" FROM "__ThinktectureBulkOperationOutput" AS o LEFT JOIN "Customers_1" AS s ON (o."k0" = s."Id");
```

The identity column needs PostgreSQL 10 or newer.

**MySQL** has no `RETURNING` and no `OUTPUT`. It reads the affected rows with a `SELECT` in the same transaction (see [MySQL: select after the write](#mysql-select-after-the-write)):

```sql
-- bulk update
UPDATE /*+ SET_VAR(sql_safe_updates = 0) */ `Customers` AS d INNER JOIN `Customers_1` AS s ON d.`Id` = s.`Id` SET d.`Name` = s.`Name`;
SELECT d.`Id`, d.`Name` FROM `Customers` AS d WHERE EXISTS (SELECT 1 FROM `Customers_1` AS s WHERE d.`Id` = s.`Id`) FOR SHARE OF d;

-- bulk upsert
UPDATE /*+ SET_VAR(sql_safe_updates = 0) */ `Customers` AS d INNER JOIN `Customers_1` AS s ON d.`Id` = s.`Id` SET d.`Name` = s.`Name`;
SELECT d.`Id`, d.`Name` FROM `Customers` AS d WHERE EXISTS (SELECT 1 FROM `Customers_1` AS s WHERE d.`Id` = s.`Id`) FOR SHARE OF d;
DELETE /*+ SET_VAR(sql_safe_updates = 0) */ s FROM `Customers_1` AS s INNER JOIN `Customers` AS d ON d.`Id` = s.`Id`;
INSERT INTO `Customers` (`Id`, `Name`) SELECT s.`Id`, s.`Name` FROM `Customers_1` AS s ORDER BY s.`__ord`;
SELECT d.`Id`, d.`Name` FROM `Customers` AS d WHERE EXISTS (SELECT 1 FROM `Customers_1` AS s WHERE d.`Id` = s.`Id`) FOR SHARE OF d;
```

In the upsert, the first `SELECT` returns the updated rows. It runs before the `DELETE`, because the `DELETE` removes the staging rows of the updated rows. The second `SELECT` returns the inserted rows. When no column is left to update, the `UPDATE` and the first `SELECT` are skipped.

With `RowNumber`, MySQL reads the order values of the staging table before the first write, and the `SELECT` statements join the staging table (see [MySQL: select after the write](#mysql-select-after-the-write)):

```sql
-- bulk update with RowNumber
SELECT `__ord` FROM `Customers_1` ORDER BY `__ord`;
UPDATE /*+ SET_VAR(sql_safe_updates = 0) */ `Customers` AS d INNER JOIN `Customers_1` AS s ON d.`Id` = s.`Id` SET d.`Name` = s.`Name`;
SELECT d.`Id`, d.`Name`, s.`__ord` FROM `Customers` AS d INNER JOIN `Customers_1` AS s ON d.`Id` = s.`Id` FOR SHARE OF d;
```

**SQLite** adds `RETURNING` to the statement of each entity:

```sql
-- bulk update, one statement per entity
UPDATE "Customers"
SET "Name" = $p1 WHERE ("Id" = $p0)
RETURNING "Id", "Name";

-- bulk upsert, one statement per entity
INSERT INTO "Customers"("Id", "Name")
VALUES ($p0, $p1)
	ON CONFLICT("Id") DO
	UPDATE SET "Name" = $p1 WHERE ("Id" = $p0)
RETURNING "Id", "Name";
```

`RowNumber` does not change the statements of SQLite, because the library knows the entity of each statement.

# SQL Server: values before the operation and action

The SQL Server overloads of `BulkUpdateAsync` and `BulkInsertOrUpdateAsync` (class `SqlServerBulkOperationsDbContextExtensions`) take the options `SqlServerBulkUpdateOptions` or `SqlServerBulkInsertOrUpdateOptions`. Their projection receives a `SqlServerMergeOutput<T>`, which has four properties:

* `New` is the row after the operation (`inserted.*`).
* `Old` is the row before the operation (`deleted.*`). It is `null` for an inserted row. For `BulkUpdateAsync` it is never `null`, because every returned row was updated.
* `Action` is the action of the `MERGE` for the row (`$action`): `SqlServerMergeAction.Insert` or `SqlServerMergeAction.Update`.
* `RowNumber` is the position of the input entity, as in the provider-independent overload.

```csharp
var result = await ctx.BulkInsertOrUpdateAsync(customersToUpsert,
                                               new SqlServerBulkInsertOrUpdateOptions(),
                                               row => new { row.New.Id, OldName = row.Old == null ? null : row.Old.Name, row.Action });
```

```sql
MERGE INTO [Customers] WITH (HOLDLOCK) AS d
USING [#Customers_1] AS s ON (d.[Id] = s.[Id])
WHEN MATCHED THEN
	UPDATE SET d.[Name] = s.[Name]
WHEN NOT MATCHED THEN
	INSERT ([Id], [Name])
	VALUES (s.[Id], s.[Name])
OUTPUT $action, inserted.[Id], deleted.[Name];
```

The SQL Server overloads always return `$action`, because the action decides whether `Old` is `null`. The provider-independent overload returns no `$action` and no `deleted.*` columns. Its projection receives a plain `BulkOperationOutput<T>`, so a cast of the row to `SqlServerMergeOutput<T>` fails.

Rules for `Old`:

* Use `row.Old == null` or `row.Old != null` to check for an inserted row. Such a check alone loads only the properties of `Old` that are bound to constructor parameters.
* Guard every member of `Old` with such a check in an upsert: `row.Old == null ? null : row.Old.Name`. The operators `?.` and `is null` cannot be used, because C# does not allow them in an expression tree (compiler errors CS8072 and CS8122).
* `row.Old.Name` without a check throws a `NullReferenceException` for an inserted row. The exception is thrown after the write, see [Errors and transactions](#errors-and-transactions).
* `row.Old is Customer`, `row.Old ?? x` and `ReferenceEquals(row.Old, null)` count as a use of the whole entity `Old`, so all columns of `deleted` are returned.

# The projection

* **Columns:** The library analyzes the projection before the operation starts. A member of `New` (and on SQL Server of `Old`) that the projection reads, for example `row.New.Name`, becomes a returned column. The properties that are bound to constructor parameters of the entity are loaded as well. Every other property is not loaded and has the default value of its type, see [Creation of the entity](#creation-of-the-entity).
* **Position:** `RowNumber` is loaded only when the projection reads it or uses the row itself.
* **Client code:** After the columns are selected, the projection is compiled and runs on the client for every returned row. It can contain any code that an expression tree allows, for example a method call, a constructor call or a string operation. It is not translated to SQL.
* **Whole entity:** When the projection uses `row.New` itself (for example `row => row.New`, a cast `(VipCustomer)row.New`, or `row => Map(row.New)`) or the row itself (`row => row`, `row => Map(row)`), the library cannot see which members the code reads. Therefore it loads all columns of the entity, see [Whole entity](#whole-entity).
* **Whole row:** A projection that uses the row itself (`row => row`, `row => Map(row)`) also loads `RowNumber`. Therefore it has the costs and the limits of `RowNumber`. Use `row => Map(row.New)` when the code does not need the position.
* **No member:** A projection that reads no member of `New`, for example `_ => 1` or `row => row.RowNumber`, still returns one result per affected row. The database returns the first column of the primary key, because a statement needs at least one returned column. The properties that are bound to constructor parameters are returned as well. An entity type without a key returns its first mapped property. A shadow key column is read, and its value is discarded. On SQL Server, this rule applies to the provider-independent overload. The SQL Server-specific overloads (`SqlServerMergeOutput<T>`) return only `$action`, and the position when the projection reads `RowNumber`.
* **Allowed members:** Only scalar properties that are mapped to a column of the table can be selected. A navigation or another member throws a `NotSupportedException` ("'...' is not a scalar property of the entity '...' that is mapped to a column of table '...'. Only such properties can be selected from the returned row.") before the first statement, so nothing is written. This rule also applies when the projection uses the whole entity at the same time.
* **No `DbContext`:** The projection must not use the `DbContext`, on every provider. On SQL Server, PostgreSQL and MySQL, the projection runs while EF Core treats the context as busy, so a use of the context throws an `InvalidOperationException` when the thread safety checks are enabled. With the thread safety checks disabled, the projection must not use the context either, because the data reader of the statement is still open on the connection. On SQLite, the data reader of the command of the operation is open while the projection runs. The SQLite case is not tested. Return plain values from the projection and use the context after the call.

# Result

* **One result per affected row:** The result contains one item per row that the operation inserted or updated, not one item per input entity. An entity that matches no row in a bulk update gives no result.
* **Order:** The order of the results is undefined on every provider. It is not the order of the input. Sort the results by `RowNumber` when you need the order of the input.
* **Input entity:** `RowNumber` is the zero-based position of the input entity that wrote the row, see [Assign generated values to the input entities](#assign-generated-values-to-the-input-entities). Without `RowNumber`, a result has no reference to its input entity.
* **Values after the operation:** `New` holds the values of the row after the operation, including values that the database generated, for example an identity value. See [Triggers](#triggers) for the effect of triggers.
* **Owned entities:** The rows of owned entities are not returned. The overloads without `output` count them in their return value.
* **Insert-only upsert:** When the upsert updates no column (`PropertiesToUpdate = IEntityPropertiesProvider.Empty`, an update set with key columns only, or `ConflictDoNothing = true` on PostgreSQL), the result contains only the inserted rows. This is the way to insert new rows with output and to skip the existing rows, see [Insert-only](Bulk-Upsert-(Insert-or-Update)#insert-only).
* **Upsert as insert with output:** An upsert with the default options overwrites the existing rows. Do not use it as an insert with output when the existing rows must keep their values. Use the insert-only upsert instead.
* **Empty input:** An empty collection returns an empty list.

# Whole entity

A projection that uses the whole entity (`row => row.New`, `row => row`, `row => Map(row.New)`, `row => Map(row)`) loads all columns and creates the entity on the client:

* The entity contains the scalar properties of `T`, of its base types and of its derived types that are mapped to a column of the table. Indexer properties are included.
* Separately mapped owned types, shadow properties and navigations are not loaded. A shadow property that is bound to a constructor parameter is the exception: the constructor receives its value.
* An entity type with a complex property, or with an owned type that is stored in the same table, cannot be returned as a whole entity. The operation throws a `NotSupportedException` before the first statement. Select scalar properties of the entity instead. Members of a complex property or of an owned type cannot be selected.
* The returned entities are new instances. The `DbContext` does not track them, and the operation does not change the state of tracked entities.

## Creation of the entity

EF Core creates the returned entities in the same way as in a query without tracking. This applies to the whole entity and to a projection that reads members:

* **Constructor:** The constructor that EF Core uses for the entity type runs. The properties that are bound to its parameters are always loaded, also when the projection does not read them. The same rule applies to the constructors of the required complex properties.
* **Properties that are not loaded:** A property that the projection does not read has the default value of its type. The value of a field initializer is replaced. An optional complex property is `null`, and a required complex property has default member values.
* **`NULL` values:** A database `NULL` gives `null` or the default value of the type.
* **Value converters:** The value converters of the properties are applied.
* **Interceptors and proxies:** An `IMaterializationInterceptor` is called for every returned entity. With lazy-loading proxies, the entity is a proxy that the context does not track. The proxy case is not tested.

In the following cases, creating the entity can throw an exception after the write (see [Errors and transactions](#errors-and-transactions)):

* **A setter rejects the default value:** EF Core writes the default value also into a property that is not loaded. By default it writes the backing field. It calls the setter when the access mode is `PropertyAccessMode.Property` or when the property has no backing field that EF Core knows. A setter that rejects the default value, for example `null`, then throws.
* **A constructor rejects a missing value:** A constructor that validates its arguments throws when a row has no value for a parameter. This case can occur in a [TPH](#table-per-hierarchy-tph) hierarchy when the created type differs from the type of the row, because the row then has `NULL` in the columns of the created type. A projection that reads members creates `T`, or the first concrete derived type of an abstract `T`. A projection that uses the whole entity creates `T` for a row of a sibling type and for an unknown discriminator value.
* **Entity splitting:** A property that is bound to a constructor parameter but is stored in another table is not loaded. The constructor receives the default value of its type.

# Table-per-hierarchy (TPH)

The output overloads support entity types with a [table-per-hierarchy (TPH)](Entity-Inheritance-(TPH)) mapping on all providers:

* **Member projection:** A projection that reads members, for example `row => row.New.Name`, reads no discriminator. The entity is created as `T`. When `T` is abstract, it is created as the first concrete derived type of `T`, so the projection must not depend on the type of `row.New`.
* **Whole entity:** A projection that uses the whole entity of a type with derived types also returns the discriminator column. Its value selects the type of the entity, for example `Circle` or `Rectangle`. A column of a property that this type does not have is not set.
* **Cast to a derived type:** A cast such as `row => ((Circle)row.New).Radius` counts as a use of the whole entity. Therefore the discriminator decides the type, and all columns are returned.
* **Unknown discriminator:** A discriminator value that is `NULL` or that belongs to no concrete type of the hierarchy of `T` creates an entity of the type `T`. An example is a row of a sibling type that matched by its key. When `T` is abstract, no entity can be created, and the operation throws an `InvalidOperationException` after the write.

```csharp
// "Circle" and "Rectangle" derive from "Shape"
List<Shape> shapes = ...;

// returns a "Circle" or a "Rectangle" per row
List<Shape> result = await ctx.BulkInsertOrUpdateAsync(shapes, options, row => row.New);
```

# MySQL: select after the write

MySQL reads the affected rows with an additional statement in the same transaction: `SELECT d.<columns> FROM <target> AS d WHERE EXISTS (SELECT 1 FROM <staging table> AS s WHERE <keys>) FOR SHARE OF d`. With `RowNumber`, the statement is a join: `SELECT d.<columns>, s.__ord FROM <target> AS d INNER JOIN <staging table> AS s ON <keys> FOR SHARE OF d`. Without a transaction of the caller, the operation runs in its own transaction, as without `output`.

* **Position (`RowNumber`):** The staging table numbers its rows in the column `__ord`. The values rise in input order, but they can have gaps. Therefore the operation reads the sorted values once before the first write: ``SELECT `__ord` FROM <staging table> ORDER BY `__ord` ``. The position of a returned row is the rank of its `__ord` value in this list. The settings `auto_increment_increment` and `auto_increment_offset` have no effect on the position.
* **Cost of `RowNumber`:** The operation runs one additional statement. The server sends one `BIGINT` value per input entity to the client, and the list needs 8 bytes per input entity in memory.
* **Locking read:** `FOR SHARE OF d` makes the `SELECT` a locking read. It returns the latest committed version of the rows instead of the snapshot of a `REPEATABLE READ` transaction. The rows of the operation are already locked by its `UPDATE` or `INSERT`.
* **Rows of other transactions:** The `SELECT` finds the rows by the staged key. Under `READ COMMITTED`, a row that another transaction inserted with a staged key between the statements can be returned.
* **Scanned rows:** When MySQL scans the target table for the `SELECT`, for example because the key columns of the target have no index, `FOR SHARE OF d` locks every scanned row. Under `REPEATABLE READ`, these locks stay until the transaction ends. This case is not tested.
* **Key of an upsert:** The second `SELECT` of the upsert finds the inserted rows by the staged key. Therefore every key column must be inserted, and the database must not generate it. Otherwise the upsert with output throws a `NotSupportedException` ("MySQL cannot return the rows of an upsert whose key column ... is generated by the database (AUTO_INCREMENT) or is not inserted, ...") before the first statement. The reason for an `AUTO_INCREMENT` key is that `LAST_INSERT_ID()` cannot identify the ids of a multi-row `INSERT ... SELECT`, because MySQL does not guarantee consecutive ids with the default `innodb_autoinc_lock_mode = 2`.
* **Generated id through another key:** An upsert that matches on another key works and returns the generated id. Set `KeyProperties` to a key that the upsert inserts and that the database does not generate, for example a unique name. The `AUTO_INCREMENT` primary key is then no key of the operation.
* **Nullable key with `RowNumber`:** An upsert that uses `RowNumber` cannot match on a nullable property, see [Not supported](#not-supported).
* **Duplicate keys with `RowNumber`:** The join returns one result per matching staging row. Duplicate `TEXT`, `BLOB` or `JSON` keys in the input can therefore give more results than affected rows, see [Duplicate keys in the input](#duplicate-keys-in-the-input).
* **Trigger on a key column:** A `BEFORE INSERT` or `BEFORE UPDATE` trigger that changes a key column hides the written row from the `SELECT` after the write, so this row is not returned.
* **Server version:** `FOR SHARE OF` needs MySQL 8.0.1 or newer. MariaDB supports only `LOCK IN SHARE MODE`, so the output overloads fail on MariaDB with a syntax error. MariaDB is not tested.

```csharp
// "Id" is an AUTO_INCREMENT column, "Name" has a unique index
var options = new MySqlBulkInsertOrUpdateOptions
{
   KeyProperties = IEntityPropertiesProvider.Include<Product>(p => p.Name)
};

// returns the generated ids of the inserted rows
var result = await ctx.BulkInsertOrUpdateAsync(products, options, row => new { row.New.Id, row.New.Name });
```

The bulk update has no limit for its key, because it inserts no rows.

# SQL Server: OUTPUT clause and triggers

SQL Server rejects an `OUTPUT` clause without `INTO` when the target table has an enabled trigger. Therefore the EF Core model must declare the trigger, as for `SaveChanges`:

```csharp
modelBuilder.Entity<Customer>()
            .ToTable(table => table.HasTrigger("TR_Customers_Audit"));
```

The `MERGE` then writes the rows into a table variable with `OUTPUT ... INTO`, and a `SELECT` returns them. You can also select this form without the name of a trigger: `ToTable(table => table.UseSqlOutputClause(false))`.

* **Trigger without a declaration:** The operation fails with SQL Server error 334 before a row is written.
* **Affected overloads:** The rule applies to the SQL Server overloads and to the provider-independent overloads. The overloads without `output` need no declaration.
* **Table of the declaration:** The declaration for the table of the entity in the model decides, also when `TableNameProvider` points to another table. In a TPH hierarchy, the declaration can be on any entity type of the table.
* **Locks:** Without a table variable, the `MERGE` of a large result runs until the client has read the rows, and the projection runs while the rows are read. The `MERGE` holds its locks during this time. Therefore a slow projection blocks other connections for a longer time. Keep the projection fast, or select the form with the table variable through `UseSqlOutputClause(false)`. With a table variable, the `MERGE` is complete before the client reads the first row. A transaction of the caller holds the locks until it ends, in both forms. This behavior was observed on SQL Server 2022.
* **Cancellation:** The two forms differ when the `CancellationToken` is cancelled while the rows are read. With a table variable, the `MERGE` is already complete, and the rows stay written. Without a table variable, the outcome depends on the size of the result. While the `MERGE` still sends rows, the cancellation stops it, and no row is written. A small result fits into the network buffers. The `MERGE` is then complete before the client reads the rows, so the rows stay written. Use a transaction when you need a defined result, and roll it back after a cancellation. This case is not tested.
* **Computed columns:** SQL Server cannot return a computed column that uses a function without `SCHEMABINDING`. The `MERGE` then fails with the error "Column 'inserted.X' cannot be referenced in the OUTPUT clause because the column definition contains a subquery or references a function that performs user or system data access". This applies to a projection that reads the column and to a projection that uses the whole entity. Leave such a column out of the projection and select the other members. This does not help when the property is bound to a constructor parameter, because such a property is always loaded. This case is not tested.
* **Parallel plans:** SQL Server runs a `MERGE` with an `OUTPUT` clause without a parallel plan, with and without a table variable. A large `MERGE` with output can therefore run serially where the overload without `output` runs in parallel. Only the output overloads have this cost. This behavior was observed on SQL Server 2022.

The following rules apply only to the form with the table variable:

* **Collation:** A table variable uses the collation of the current database. Therefore the table variable declares the collation of each string column (`COLLATE`), which it takes from the EF Core model only. When `TableNameProvider` points to a table whose collation the model does not know, this collation is not applied.
* **`rowversion`:** A `rowversion` column is declared as `binary(8)` in the table variable and is returned.

# Triggers

The returned row is not guaranteed to be the final row when triggers change the rows. The SQL Server `OUTPUT` values are taken before `AFTER` triggers run and do not reflect `INSTEAD OF` triggers. `RETURNING` of PostgreSQL contains only the changes of `BEFORE` triggers. `RETURNING` of SQLite does not reflect `AFTER` triggers. The MySQL `SELECT` reads the final row, because it runs after the write. These cases are not tested.

On SQL Server, a table with a trigger needs a declaration in the model, see [SQL Server: OUTPUT clause and triggers](#sql-server-output-clause-and-triggers). A trigger can return a result set when the server option `disallow results from triggers` is 0. This result set arrives before the `SELECT` from `@MergeOutput`, so reading the rows fails or maps the values of the trigger result set, after the write. This case is not tested.

On PostgreSQL, an upsert with `RowNumber` finds the input entity of a returned row by the key. When a `BEFORE INSERT` trigger changes a key column, the stored key differs from the key of the input entity. The operation then throws an `InvalidOperationException` ("PostgreSQL returned a row of the upsert that matches no input entity by its key, ...") after the write. The same exception occurs when the column type of the target table changes the key value, for example through another precision.

# Duplicate keys in the input

The behavior for two input entities with the same key differs per provider:

* **SQL Server:** The `MERGE` fails with SQL Server error 8672 when two entities match the same row, and nothing is returned. The row keeps its values. The other cases are described in "Duplicate keys in the input" of [SQL Server: MERGE statement, result and limits](Bulk-Upsert-(Insert-or-Update)#sql-server-merge-statement-result-and-limits).
* **PostgreSQL:** The upsert fails with error 21000, because `ON CONFLICT DO UPDATE` cannot change a row twice in one statement. Nothing is written and nothing is returned. The bulk update updates the row once with the values of one of the entities and returns the row once. PostgreSQL does not define which entity this is, and `RowNumber` is the position of this entity.
* **PostgreSQL with `ConflictDoNothing`:** The upsert writes the row of one of the entities and skips the other one. Without `RowNumber`, the written row is returned once. With `RowNumber`, every entity with this key gets a result. The skipped entity gets a result with the row that the other entity wrote.
* **MySQL:** The staging table rejects most duplicates with error 1062, see "Duplicate keys in the input" of [MySQL: staging table, result and limits](Bulk-Update#mysql-staging-table-result-and-limits). The staging table accepts duplicates when the key has a `NULL` part or a `TEXT`, `BLOB` or `JSON` column. The result then depends on `RowNumber`:
  * **Without `RowNumber`:** Each affected row is returned once.
  * **Bulk update with `RowNumber`:** Each duplicate gives one result with its own position.
  * **Upsert with `RowNumber`:** A nullable key is rejected, so only `TEXT`, `BLOB` and `JSON` keys are affected. When the duplicates match an existing row, each duplicate gives one result. When the key is new and no unique index of the target table rejects the duplicates, all of them are inserted. The result then contains one item per pair of inserted row and input entity, which are four results for two entities.
* **SQLite:** SQLite runs one statement per entity in input order. Therefore it returns one result per entity, and each result holds the values and the position of its own statement.

# Errors and transactions

The projection runs on the client while the returned rows are read. At this time the write is complete, except on SQL Server without a table variable, where the `MERGE` of a large result can still send rows (see [SQL Server: OUTPUT clause and triggers](#sql-server-output-clause-and-triggers)). When the projection throws, for example with a `NullReferenceException` for `row.Old.Name`, the exception reaches the caller, and the written rows depend on the transaction:

* **SQL Server and PostgreSQL:** The library starts no transaction. The writing statement (`MERGE`, `UPDATE`, `INSERT ... ON CONFLICT`) is committed on its own, so the rows stay written. On SQL Server, this applies with and without a table variable, because the library lets the `MERGE` complete.
* **MySQL and SQLite:** Without a transaction of the caller, the operation runs in its own transaction. This transaction is rolled back, so the rows are not written.
* **Transaction of the caller:** On every provider, the rows stay written in the transaction of the caller until the caller commits or rolls it back.

# Not supported

* **Bulk insert:** `BulkInsertAsync` has no output overload, because it writes with `SqlBulkCopy` (SQL Server), the COPY protocol (PostgreSQL), multi-row `INSERT` statements or `MySqlBulkCopy` (MySQL) and `INSERT` statements (SQLite) without returned rows. Use the [insert-only upsert](Bulk-Upsert-(Insert-or-Update)#insert-only) with output to insert rows and to read them back.
* **Write-back:** The operation does not write generated values back into the input entities. Return them through the projection and assign them with `RowNumber`, see [Assign generated values to the input entities](#assign-generated-values-to-the-input-entities).
* **`RowNumber` with a nullable key (PostgreSQL, MySQL):** An upsert whose key contains a nullable property throws a `NotSupportedException` ("The position of the input entity ('RowNumber') cannot be returned for an upsert whose key property '...' is nullable, ...") before the first statement. Rows with a `NULL` key cannot be assigned to their input entities. The bulk update accepts a nullable key.
* **`RowNumber` with a key column that is not inserted (PostgreSQL):** The upsert throws a `NotSupportedException` ("PostgreSQL cannot return 'RowNumber' for an upsert whose key column '...' is not inserted, ...") before the first statement. An example is an identity column that the database generates. Without `RowNumber`, PostgreSQL returns the rows of such an upsert. On MySQL, an upsert with output never accepts such a key, see [MySQL: select after the write](#mysql-select-after-the-write).
* **Reserved column name (SQL Server, PostgreSQL):** `RowNumber` uses the column name `__ThinktectureRowNumber` in the temp table. When a property of the entity is mapped to a column with this name, the operation throws a `NotSupportedException` before the first statement. Map the property to another column, or do not read `RowNumber`.
* **`RowNumber` with a reused temp table (SQL Server, PostgreSQL):** The options `DropTableOnDispose = false` and `TruncateTableIfExists = true` of `TempTableOptions` keep the temp table on an open connection, and later operations reuse it. When an operation without `RowNumber` created the table, the table has no column for the position. A later operation with `RowNumber` then fails before it writes to the target table. SQL Server throws an `InvalidOperationException` ("The given ColumnName '__ThinktectureRowNumber' does not match up with any column in data source."). PostgreSQL throws a `PostgresException` with error 42703. Give the operations with `RowNumber` their own temp table name through `TempTableOptions.TableNameProvider`, or drop the temp table before the operation. A temp table that an operation with `RowNumber` created also works for later operations without `RowNumber`.
* **`RowNumber` with a custom temp table creator (SQL Server, PostgreSQL):** A custom `ISqlServerTempTableCreator` or `INpgsqlTempTableCreator` that builds the temp table itself does not create the column for the position. An operation with `RowNumber` then fails with the same exceptions before it writes to the target table. Use the temp table creator of the library, or do not read `RowNumber`.
* **Complex properties and owned types in a whole entity:** An entity type with a complex property, or with an owned type that is stored in the same table, cannot be returned as a whole entity, see [Whole entity](#whole-entity).
* **Custom executors:** A custom `IBulkUpdateExecutor` or `IBulkInsertOrUpdateExecutor` that does not implement the output overload throws a `NotSupportedException` ("The registered '...' of type '...' cannot return the rows of a bulk update."). The executors of SQL Server, PostgreSQL, MySQL and SQLite implement both overloads. The SQL Server-specific overloads (`SqlServerMergeOutput<T>`) resolve `SqlServerBulkOperationExecutor` directly, so they do not use a replaced or decorated `IBulkUpdateExecutor` or `IBulkInsertOrUpdateExecutor`.
