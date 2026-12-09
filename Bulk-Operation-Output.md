Required Nuget Package:  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.PostgreSQL](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.PostgreSQL.svg?label=Thinktecture.EntityFrameworkCore.PostgreSQL&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.PostgreSQL/)  
[![Thinktecture.EntityFrameworkCore.MySql](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.MySql.svg?label=Thinktecture.EntityFrameworkCore.MySql&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.MySql/)  
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)  

The entity-based [bulk update](Bulk-Update) and [bulk upsert](Bulk-Upsert-(Insert-or-Update)) can return the rows that they changed. Pass a projection `output` to `BulkUpdateAsync` or `BulkInsertOrUpdateAsync`. The method then returns a `List<TResult>` with one result per affected row instead of the number of affected rows. This works on SQL Server, PostgreSQL, MySQL and SQLite.

The feature exists since version 10.6.0 (EF Core 10) and 11.0.0 (EF Core 11), see [Versions and EF Core compatibility](Home#versions-and-ef-core-compatibility).

Use this feature when you need values that the database produced or changed, for example an identity value of an inserted row, a value of a computed column or a `rowversion`. On SQL Server, the result can also contain the values before the operation and the action (`Insert` or `Update`) of every row. The overloads without `output` have no additional cost.

* [Enable the support](#enable-the-support)
* [Usage](#usage)
  * [Model of the examples](#model-of-the-examples)
  * [Bulk update](#bulk-update)
  * [Bulk upsert](#bulk-upsert)
  * [Generated SQL by provider](#generated-sql-by-provider)
* [SQL Server: values before the operation and action](#sql-server-values-before-the-operation-and-action)
* [The projection](#the-projection)
* [Result](#result)
* [Whole entity](#whole-entity)
* [Table-per-hierarchy (TPH)](#table-per-hierarchy-tph)
* [MySQL: select after the write](#mysql-select-after-the-write)
* [SQL Server: table variable](#sql-server-table-variable)
* [Triggers](#triggers)
* [Duplicate keys in the input](#duplicate-keys-in-the-input)
* [Errors and transactions](#errors-and-transactions)
* [Not supported](#not-supported)

## Enable the support

The feature needs the bulk operation support. Enable it with the extension method `AddBulkOperationSupport`, as described in [Bulk-Update](Bulk-Update#enable-bulk-update-support).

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

The parameter of the projection is a `BulkOperationOutput<T>`. Its property `New` is the row after the operation. The projection selects the columns to return, for example `row => new { row.New.Id, row.New.Name }`. The database returns only the columns that the projection reads.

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

## Generated SQL by provider

The following statements belong to the examples above. The statements that fill the temp table are the same as without `output` and are not shown.

**SQL Server** writes the rows into a table variable with `OUTPUT ... INTO` and selects them after the `MERGE`, in one batch:

```sql
-- bulk update
DECLARE @MergeOutput TABLE ([i1] uniqueidentifier NULL, [i2] nvarchar(max) NULL);
MERGE INTO [Customers] WITH (HOLDLOCK) AS d
USING [#Customers_1] AS s ON (d.[Id] = s.[Id])
WHEN MATCHED THEN
	UPDATE SET d.[Name] = s.[Name]
OUTPUT inserted.[Id], inserted.[Name] INTO @MergeOutput ([i1], [i2]);
SELECT [i1], [i2] FROM @MergeOutput;

-- bulk upsert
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

# SQL Server: values before the operation and action

The SQL Server overloads of `BulkUpdateAsync` and `BulkInsertOrUpdateAsync` (class `SqlServerBulkOperationsDbContextExtensions`) take the options `SqlServerBulkUpdateOptions` or `SqlServerBulkInsertOrUpdateOptions`. Their projection receives a `SqlServerMergeOutput<T>`, which has three properties:

* `New` is the row after the operation (`inserted.*`).
* `Old` is the row before the operation (`deleted.*`). It is `null` for an inserted row. For `BulkUpdateAsync` it is never `null`, because every returned row was updated.
* `Action` is the action of the `MERGE` for the row (`$action`): `SqlServerMergeAction.Insert` or `SqlServerMergeAction.Update`.

```csharp
var result = await ctx.BulkInsertOrUpdateAsync(customersToUpsert,
                                               new SqlServerBulkInsertOrUpdateOptions(),
                                               row => new { row.New.Id, OldName = row.Old == null ? null : row.Old.Name, row.Action });
```

```sql
DECLARE @MergeOutput TABLE ([Action] nvarchar(10) NOT NULL, [i1] uniqueidentifier NULL, [d2] nvarchar(max) NULL);
MERGE INTO [Customers] WITH (HOLDLOCK) AS d
USING [#Customers_1] AS s ON (d.[Id] = s.[Id])
WHEN MATCHED THEN
	UPDATE SET d.[Name] = s.[Name]
WHEN NOT MATCHED THEN
	INSERT ([Id], [Name])
	VALUES (s.[Id], s.[Name])
OUTPUT $action, inserted.[Id], deleted.[Name] INTO @MergeOutput ([Action], [i1], [d2]);
SELECT [Action], [i1], [d2] FROM @MergeOutput;
```

The SQL Server overloads always return `$action`, because the action decides whether `Old` is `null`. The provider-independent overload returns no `$action` and no `deleted.*` columns. Its projection receives a plain `BulkOperationOutput<T>`, so a cast of the row to `SqlServerMergeOutput<T>` fails.

Rules for `Old`:

* Use `row.Old == null` or `row.Old != null` to check for an inserted row. Such a check reads no column of `Old`.
* Guard every member of `Old` with such a check in an upsert: `row.Old == null ? null : row.Old.Name`. The operators `?.` and `is null` cannot be used, because C# does not allow them in an expression tree (compiler errors CS8072 and CS8122).
* `row.Old.Name` without a check throws a `NullReferenceException` for an inserted row. The exception is thrown after the write, see [Errors and transactions](#errors-and-transactions).
* `row.Old is Customer`, `row.Old ?? x` and `ReferenceEquals(row.Old, null)` count as a use of the whole entity `Old`, so all columns of `deleted` are returned.

# The projection

* **Columns:** The library analyzes the projection before the operation starts. A member of `New` (and on SQL Server of `Old`) that the projection reads, for example `row.New.Name`, becomes a returned column. The other properties of the entity are not loaded and keep their default values.
* **Client code:** After the columns are selected, the projection is compiled and runs on the client for every returned row. It can contain any code that an expression tree allows, for example a method call, a constructor call or a string operation. It is not translated to SQL.
* **Whole entity:** When the projection uses `row.New` itself (for example `row => row.New`, a cast `(VipCustomer)row.New`, or `row => Map(row.New)`) or the row itself (`row => row`, `row => Map(row)`), the library cannot see which members the code reads. Therefore it loads all columns of the entity, see [Whole entity](#whole-entity).
* **No member:** A projection that reads no member, for example `_ => 1`, still returns one result per affected row. The database returns the first column of the primary key, because a statement needs at least one returned column. An entity type without a key returns its first mapped property. A shadow key column is read, and its value is discarded. On SQL Server, this rule applies to the provider-independent overload. The SQL Server-specific overloads (`SqlServerMergeOutput<T>`) return only `$action`.
* **Allowed members:** Only scalar properties that are mapped to a column of the table can be selected. A navigation or another member throws a `NotSupportedException` ("'...' is not a scalar property of the entity '...' that is mapped to a column of table '...'. Only such properties can be selected from the returned row.") before the first statement, so nothing is written. This rule also applies when the projection uses the whole entity at the same time.
* **No `DbContext`:** The projection must not use the `DbContext`, on every provider. On SQL Server, PostgreSQL and MySQL, the projection runs while EF Core treats the context as busy, so a use of the context throws an `InvalidOperationException` when the thread safety checks are enabled. With the thread safety checks disabled, the projection must not use the context either, because the data reader of the statement is still open on the connection. On SQLite, the data reader of the command of the operation is open while the projection runs. The SQLite case is not tested. Return plain values from the projection and use the context after the call.

# Result

* **One result per affected row:** The result contains one item per row that the operation inserted or updated, not one item per input entity. An entity that matches no row in a bulk update gives no result.
* **Order:** The order of the results is undefined on every provider. It is not the order of the input.
* **No correlation:** A result has no reference to the input entity that changed the row. Project the properties that the operation matches on (the primary key or `KeyProperties`) to find the input entity of a result.
* **Values after the operation:** `New` holds the values of the row after the operation, including values that the database generated, for example an identity value. See [Triggers](#triggers) for the effect of triggers.
* **Owned entities:** The rows of owned entities are not returned. The overloads without `output` count them in their return value.
* **Insert-only upsert:** When the upsert updates no column (`PropertiesToUpdate = IEntityPropertiesProvider.Empty`, an update set with key columns only, or `ConflictDoNothing = true` on PostgreSQL), the result contains only the inserted rows. This is the way to insert new rows with output and to skip the existing rows, see [Insert-only](Bulk-Upsert-(Insert-or-Update)#insert-only).
* **Upsert as insert with output:** An upsert with the default options overwrites the existing rows. Do not use it as an insert with output when the existing rows must keep their values. Use the insert-only upsert instead.
* **Empty input:** An empty collection returns an empty list.

# Whole entity

A projection that uses the whole entity (`row => row.New`, `row => row`, `row => Map(row)`) loads all columns and creates the entity on the client:

* The entity contains the scalar properties of `T`, of its base types and of its derived types that are mapped to a column of the table.
* Separately mapped owned types, shadow properties and navigations are not loaded.
* An entity type with a complex property, or with an owned type that is stored in the same table, cannot be returned as a whole entity. The operation throws a `NotSupportedException` before the first statement. Select scalar properties of the entity instead. Members of a complex property or of an owned type cannot be selected.
* The entity is created with its parameterless constructor, which can have any visibility. Without such a constructor, the entity is created without a constructor call, so field initializers do not run.
* A property is written like EF Core writes it during a query: the default access mode `PreferField` writes the backing field when EF Core knows one, otherwise the setter is called. A database `NULL` resets the property to `null` or to the default value of its type.
* Value converters of the properties are applied.
* The returned entities are new instances. The `DbContext` does not track them, and the operation does not change the state of tracked entities.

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

MySQL reads the affected rows with an additional statement in the same transaction: `SELECT d.<columns> FROM <target> AS d WHERE EXISTS (SELECT 1 FROM <staging table> AS s WHERE <keys>) FOR SHARE OF d`. Without a transaction of the caller, the operation runs in its own transaction, as without `output`.

* **Locking read:** `FOR SHARE OF d` makes the `SELECT` a locking read. It returns the latest committed version of the rows instead of the snapshot of a `REPEATABLE READ` transaction. The rows of the operation are already locked by its `UPDATE` or `INSERT`.
* **Rows of other transactions:** The `SELECT` finds the rows by the staged key. Under `READ COMMITTED`, a row that another transaction inserted with a staged key between the statements can be returned.
* **Scanned rows:** When MySQL scans the target table for the `SELECT`, for example because the key columns of the target have no index, `FOR SHARE OF d` locks every scanned row. Under `REPEATABLE READ`, these locks stay until the transaction ends. This case is not tested.
* **Key of an upsert:** The second `SELECT` of the upsert finds the inserted rows by the staged key. Therefore every key column must be inserted, and the database must not generate it. Otherwise the upsert with output throws a `NotSupportedException` ("MySQL cannot return the rows of an upsert whose key column ... is generated by the database (AUTO_INCREMENT) or is not inserted, ...") before the first statement. The reason for an `AUTO_INCREMENT` key is that `LAST_INSERT_ID()` cannot identify the ids of a multi-row `INSERT ... SELECT`, because MySQL does not guarantee consecutive ids with the default `innodb_autoinc_lock_mode = 2`.
* **Generated id through another key:** An upsert that matches on another key works and returns the generated id. Set `KeyProperties` to a key that the upsert inserts and that the database does not generate, for example a unique name. The `AUTO_INCREMENT` primary key is then no key of the operation.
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

The bulk update has no such limit, because it inserts no rows.

# SQL Server: table variable

* **Triggers:** The `MERGE` writes the rows into the table variable `@MergeOutput` with `OUTPUT ... INTO`, because SQL Server rejects an `OUTPUT` clause without `INTO` when the target table has an enabled trigger.
* **Collation:** A table variable uses the collation of the current database. Therefore the table variable declares the collation of each string column (`COLLATE`), which it takes from the EF Core model only. When `TableNameProvider` points to a table whose collation the model does not know, this collation is not applied.
* **Computed columns:** SQL Server cannot return a computed column that uses a function without `SCHEMABINDING`. The `MERGE` then fails with the error "Column 'inserted.X' cannot be referenced in the OUTPUT clause because the column definition contains a subquery or references a function that performs user or system data access". This applies to a projection that reads the column and to a projection that uses the whole entity. Leave such a column out of the projection and select the other members. This case is not tested.
* **Parallel plans:** SQL Server runs a statement that writes into a table variable without a parallel plan. A large `MERGE` with output can therefore run serially where the overload without `output` runs in parallel. Only the output overloads have this cost. This case is not tested.
* **`rowversion`:** A `rowversion` column is declared as `binary(8)` in the table variable and is returned.

# Triggers

The returned row is not guaranteed to be the final row when triggers change the rows. The SQL Server `OUTPUT` values are taken before `AFTER` triggers run and do not reflect `INSTEAD OF` triggers. `RETURNING` of PostgreSQL contains only the changes of `BEFORE` triggers. `RETURNING` of SQLite does not reflect `AFTER` triggers. The MySQL `SELECT` reads the final row, because it runs after the write. On SQL Server, a trigger can return a result set when the server option `disallow results from triggers` is 0. This result set arrives before the `SELECT` from `@MergeOutput`, so reading the rows fails or maps the values of the trigger result set, after the write. These cases are not tested.

# Duplicate keys in the input

The behavior for two input entities with the same key differs per provider:

* **SQL Server:** The `MERGE` fails with SQL Server error 8672 when two entities match the same row, and nothing is returned. The row keeps its values. The other cases are described in "Duplicate keys in the input" of [SQL Server: MERGE statement, result and limits](Bulk-Upsert-(Insert-or-Update)#sql-server-merge-statement-result-and-limits).
* **PostgreSQL:** The upsert fails with error 21000, because `ON CONFLICT DO UPDATE` cannot change a row twice in one statement. Nothing is written and nothing is returned. The bulk update updates the row once with the values of one of the entities and returns the row once.
* **MySQL:** The staging table rejects most duplicates with error 1062, see "Duplicate keys in the input" of [MySQL: staging table, result and limits](Bulk-Update#mysql-staging-table-result-and-limits). For duplicates that the staging table accepts, each affected row is returned once.
* **SQLite:** SQLite runs one statement per entity in input order. Therefore it returns one result per entity, and each result holds the values of its own statement.

# Errors and transactions

The projection runs on the client after the write. When it throws, for example with a `NullReferenceException` for `row.Old.Name`, the exception reaches the caller, and the written rows depend on the transaction:

* **SQL Server and PostgreSQL:** The library starts no transaction. The writing statement (`MERGE`, `UPDATE`, `INSERT ... ON CONFLICT`) is committed on its own, so the rows stay written.
* **MySQL and SQLite:** Without a transaction of the caller, the operation runs in its own transaction. This transaction is rolled back, so the rows are not written.
* **Transaction of the caller:** On every provider, the rows stay written in the transaction of the caller until the caller commits or rolls it back.

# Not supported

* **Bulk insert:** `BulkInsertAsync` has no output overload, because it writes with `SqlBulkCopy` (SQL Server), the COPY protocol (PostgreSQL), multi-row `INSERT` statements or `MySqlBulkCopy` (MySQL) and `INSERT` statements (SQLite) without returned rows. Use the [insert-only upsert](Bulk-Upsert-(Insert-or-Update)#insert-only) with output to insert rows and to read them back.
* **Write-back:** The operation does not write generated values back into the input entities. Return them through the projection instead.
* **Correlation to the input:** A result does not reference its input entity. Project the properties that the operation matches on, and join the results with the input by these properties.
* **Custom executors:** A custom `IBulkUpdateExecutor` or `IBulkInsertOrUpdateExecutor` that does not implement the output overload throws a `NotSupportedException` ("The registered '...' of type '...' cannot return the rows of a bulk update."). The executors of SQL Server, PostgreSQL, MySQL and SQLite implement both overloads. The SQL Server-specific overloads (`SqlServerMergeOutput<T>`) resolve `SqlServerBulkOperationExecutor` directly, so they do not use a replaced or decorated `IBulkUpdateExecutor` or `IBulkInsertOrUpdateExecutor`.
