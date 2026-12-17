Required Nuget Package:  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.PostgreSQL](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.PostgreSQL.svg?label=Thinktecture.EntityFrameworkCore.PostgreSQL&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.PostgreSQL/)  
[![Thinktecture.EntityFrameworkCore.MySql](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.MySql.svg?label=Thinktecture.EntityFrameworkCore.MySql&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.MySql/)  
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)  

Allows bulk-upsert of entities.

* [Enable bulk-upsert support](#enable-bulk-upsert-support)
* [Usage](#usage)
  * [Return the affected rows](#return-the-affected-rows)
* [Bulk Upsert Options](#bulk-upsert-options)
  * [Upsert subset of properties only](#upsert-subset-of-properties-only)
  * [Table override](#table-override)
  * [Insert-only](#insert-only)
  * [MERGE table hints (SQL Server)](#merge-table-hints-sql-server)
  * [Typical SqlBulkCopy options (SQL Server)](#typical-sqlbulkcopy-options-sql-server)
  * [SQL Server: MERGE statement, result and limits](#sql-server-merge-statement-result-and-limits)
  * [PostgreSQL: Conflict Do Nothing](#postgresql-conflict-do-nothing)
  * [MySQL: statements, result and limits](#mysql-statements-result-and-limits)
* [Limitations](#limitations)

## Enable bulk-upsert support

Enable bulk-upsert support by using the extension method `AddBulkOperationSupport`.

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

# Usage

Use one of the method overloads `BulkInsertOrUpdateAsync` to bulk-upsert entities.

``` csharp
List<Customer> customersToUpsert = ...;

// update entities as a whole
await ctx.BulkInsertOrUpdateAsync(customersToUpsert);

await ctx.BulkInsertOrUpdateAsync(customersToUpsert, propertiesToUpdate: c => new { c.Id });

await ctx.BulkInsertOrUpdateAsync(new[] { newCustomer, customer },
                                  propertiesToInsert: c => new { c.Id, c.FirstName },
                                  propertiesToUpdate: c => c.FirstName,
                                  propertiesToMatchOn: c => c.Id);
```

Nullable complex properties are written in the same way as by the bulk update: a `null` value writes `NULL` into every member column. See [Nullable complex properties](Bulk-Update#nullable-complex-properties) for details.

## Return the affected rows

Pass a projection `output` to return the inserted and the updated rows instead of their number. The result contains one item per affected row, and the database returns only the columns that the projection and the constructor of the entity need. This works on SQL Server, PostgreSQL, MySQL and SQLite.

```csharp
// PostgreSQL: NpgsqlBulkInsertOrUpdateOptions, MySQL: MySqlBulkInsertOrUpdateOptions, SQLite: SqliteBulkInsertOrUpdateOptions
IBulkInsertOrUpdateOptions options = new SqlServerBulkInsertOrUpdateOptions();

var upserted = await ctx.BulkInsertOrUpdateAsync(customersToUpsert, options, row => new { row.New.Id, row.New.FirstName });
```

The order of the result is not defined. Add `row.RowNumber` to the projection to get the zero-based position of the input entity of each result, for example to [assign generated ids to the input entities](Bulk-Operation-Output#assign-generated-values-to-the-input-entities). On PostgreSQL and MySQL, `RowNumber` needs an upsert key that is inserted and not nullable.

On SQL Server, the model must declare the triggers of the table, see [SQL Server: OUTPUT clause and triggers](Bulk-Operation-Output#sql-server-output-clause-and-triggers). Options of the type `SqlServerBulkInsertOrUpdateOptions` select an overload whose projection can also read the row before the operation and the action, for example `row => new { row.New.Id, OldName = row.Old == null ? null : row.Old.FirstName, row.Action }`. On MySQL, the key of an upsert with output must be inserted and must not be generated by the database. The page [Bulk Operation Output](Bulk-Operation-Output) describes the generated SQL and all rules and limits. The bulk update has the same feature, see [Bulk-Update: Return the affected rows](Bulk-Update#return-the-affected-rows).

# Bulk Upsert Options

Use the corresponding implementation of `IBulkInsertOrUpdateOptions` to configure the upsert of entities.

* SQL Server: `SqlServerBulkInsertOrUpdateOptions`
* PostgreSQL: `NpgsqlBulkInsertOrUpdateOptions`
* MySQL: `MySqlBulkInsertOrUpdateOptions`
* SQLite: `SqliteBulkInsertOrUpdateOptions`

## Upsert subset of properties only

By default, all properties of an entity are going to be upserted. You can use the options to specify the columns to insert, to update and to match on.

```csharp
var options = new SqlServerBulkInsertOrUpdateOptions
{
  PropertiesToInsert = IEntityPropertiesProvider.Include<Customer>(c => new { c.Id, c.FirstName }),
  PropertiesToUpdate = IEntityPropertiesProvider.Include<Customer>(c => new { c.FirstName }),
  KeyProperties = IEntityPropertiesProvider.Include<Customer>(c => new { c.Id })
  // use "IEntityPropertiesProvider.Exclude" to exclude properties
};

await ctx.BulkInsertOrUpdateAsync(customersToUpsert, options);
```

## Table override

By default, the target table name and schema are resolved from the EF Core model. `TableNameProvider` overrides them per operation. Bulk upsert writes the table of the root entity only, see [Owned Entity Types](#owned-entity-types).

Use `IBulkOperationTableNameProvider.ForRootEntity(tableName, schema)` for a fixed target table:

```csharp
// SQL Server
var options = new SqlServerBulkInsertOrUpdateOptions
{
   TableNameProvider = IBulkOperationTableNameProvider.ForRootEntity("ArchiveCustomers", "archive")
};

// PostgreSQL
var options = new NpgsqlBulkInsertOrUpdateOptions
{
   TableNameProvider = IBulkOperationTableNameProvider.ForRootEntity("ArchiveCustomers", "archive")
};

// MySQL (no schemas, see below)
var options = new MySqlBulkInsertOrUpdateOptions
{
   TableNameProvider = IBulkOperationTableNameProvider.ForRootEntity("ArchiveCustomers")
};

// SQLite
var options = new SqliteBulkInsertOrUpdateOptions
{
   TableNameProvider = IBulkOperationTableNameProvider.ForRootEntity("ArchiveCustomers")
};

await ctx.BulkInsertOrUpdateAsync(customersToUpsert, options);
```

`schema == null` means that no schema is emitted, so the database uses its default schema. It does not mean the schema of the EF Core model. `IBulkOperationTableNameProvider.Default` resolves the table name and the schema from the EF Core model. `TableNameProvider` defaults to this provider.

MySQL has no schemas. With the provider default `SchemaBehavior` `MySqlSchemaBehavior.Throw`, the operation throws a `NotSupportedException` before the first statement when the resolved table has a schema, also when the schema comes from the EF Core model. Set `SchemaBehavior` in `UseMySql` to `MySqlSchemaBehavior.Ignore` or `MySqlSchemaBehavior.Translate`, or remove the schema.

`ForRootEntityWithDefaultSchema(tableName)` uses the given table name and keeps the schema of the EF Core model (`ToTable(name, schema)` or `HasDefaultSchema`). `ForRootEntityWithDefaultName(schema)` keeps the table name of the EF Core model and uses the given schema. A `null` schema means that no schema is emitted. Both factories throw for owned types in separate tables in the same way as `ForRootEntity`. Both factories throw for temp table entities (`ConfigureTempTableEntity`), because they have no regular table: a temp table entity has no model table name for `ForRootEntityWithDefaultName` and no defined model schema for `ForRootEntityWithDefaultSchema`. Use `ForRootEntity(tableName, schema)` for them.

```csharp
// given table name, schema of the model
TableNameProvider = IBulkOperationTableNameProvider.ForRootEntityWithDefaultSchema("ArchiveCustomers")

// table name of the model, given schema
TableNameProvider = IBulkOperationTableNameProvider.ForRootEntityWithDefaultName("archive")
```

`IBulkOperationTableNameProvider.Create` builds a provider from a delegate. This example appends `_Archive` to the table name of the model:

```csharp
var options = new SqlServerBulkInsertOrUpdateOptions { TableNameProvider = IBulkOperationTableNameProvider.Create(t => new BulkOperationTableName(IBulkOperationTableNameProvider.Default.GetTableName(t).Name + "_Archive")) };
```

The example emits no schema. Pass `t.GetSchema()` as the second argument of `BulkOperationTableName` to keep the schema of the model.

> **Note:** Column resolution still uses the EF Core model. The target table must have compatible columns.

* The options `TableName` and `Schema` are obsolete. They override the table of the root entity only, and a part that is `null` keeps the value of the EF Core model. Setting `TableName` or `Schema` replaces `TableNameProvider`, and setting `TableNameProvider` clears `TableName` and `Schema`. The last assignment wins. Replace `TableName = "X"` by `ForRootEntityWithDefaultSchema("X")`, `Schema = "s"` by `ForRootEntityWithDefaultName("s")`, and both options together by `ForRootEntity("X", "s")`. These replacements keep the behavior of the options, with one exception: `TableName` alone on a temp table entity uses the schema that the EF Core model returns for it (`entityType.GetSchema()`), but `ForRootEntityWithDefaultSchema` throws for it. Use `ForRootEntity(tableName, schema)` for temp table entities. `ForRootEntity("X")` drops the schema of the EF Core model.

## Insert-only

Use the upsert with 0 `PropertiesToUpdate` to insert the rows whose key does not exist yet and to skip the existing rows without an error, like `INSERT ... ON CONFLICT DO NOTHING`. The `UPDATE` part is skipped completely, and the return value is the number of inserted rows. This works on all providers. The plain `BulkInsertAsync` does not skip existing keys.

```csharp
var options = new SqlServerBulkInsertOrUpdateOptions
{
  PropertiesToUpdate = IEntityPropertiesProvider.Empty
};

await ctx.BulkInsertOrUpdateAsync(customersToUpsert, options);
```

The provider decides how the existing rows are skipped:

* SQL Server writes a `MERGE` without `WHEN MATCHED`.
* PostgreSQL and SQLite write `ON CONFLICT (<keys>) DO NOTHING`. The key columns need a unique index or a unique constraint, otherwise PostgreSQL throws error 42P10.
* MySQL skips the `UPDATE` statement.

An update set that contains only key columns counts as empty, because key columns are never updated. Therefore an entity whose columns are all key columns, for example the join entity of a many-to-many relationship, is inserted only. Before version 10.6.0, PostgreSQL rejected an empty update set with error 42601 (`syntax error at end of input`). Use `ConflictDoNothing = true` for older versions.

## MERGE table hints (SQL Server)

The bulk upsert is implemented via `MERGE` command on SQL Server. The table hints can be configured via `MergeTableHints`.

> PostgreSQL uses `INSERT ... ON CONFLICT` instead of MERGE.

```csharp
var options = new SqlServerBulkInsertOrUpdateOptions
{
  // HoldLock is in the list by default
  MergeTableHints = { SqlServerTableHintLimited.RowLock }
};
```

`MergeTableHints` contains `SqlServerTableHintLimited.HoldLock` by default, see [SQL Server: MERGE statement, result and limits](#sql-server-merge-statement-result-and-limits).

## Typical SqlBulkCopy options (SQL Server)

The bulk upsert is implemented via `MERGE` command. The entities are inserted into a temp table before `MERGE`. The creation of the temp table and the bulk insert of entities into temp table can be controlled via `TempTableOptions`.

```csharp
var options = new SqlServerBulkInsertOrUpdateOptions
{
  TempTableOptions =
  {
     BatchSize = 5_000,
     EnableStreaming = true,
     BulkCopyTimeout = TimeSpan.FromSeconds(5)
  }
};
```

The default of `TempTableOptions.SqlBulkCopyOptions` is `SqlBulkCopyOptions.KeepIdentity`. Since 10.6.0 and 11.0.0, the library always adds `SqlBulkCopyOptions.KeepIdentity` to this value. Therefore the temp table keeps the key values of the entities, also when you set other flags, for example `SqlBulkCopyOptions.TableLock`. An older version uses the value as it is. The prerelease versions up to 10.6.0-beta05 and 11.0.0-beta03 use the value as it is as well. With such a version, keep the flag (`SqlBulkCopyOptions.KeepIdentity | SqlBulkCopyOptions.TableLock`), because without it SQL Server generates new values for a key column that is an identity column (for example an `int` key by convention, or `UseIdentityColumn()`), and the `MERGE` then matches other rows or no rows.

## Custom properties provider (SQL Server)

The SQL Server upsert has the following limit for an entity type without a discriminator. The `UPDATE SET` part of the `MERGE` comes from the update list of `PropertiesToUpdate` (`GetPropertiesForUpdate`). The temp table that holds the rows gets its columns from the temp table lists (`GetPropertiesForTempTable`) of `PropertiesToInsert` and of `PropertiesToUpdate`. A custom implementation of `IEntityPropertiesProvider` as `PropertiesToUpdate` can return a column in its update list that neither temp table list contains. When `PropertiesToInsert` is set as well, the `MERGE` then fails with the SQL Server error "Invalid column name", because the column is missing in the temp table. Without `PropertiesToInsert`, the temp table has all columns. Return every column of the update list also in the temp table list and in the insert list (`GetPropertiesForInsert`), which fills the temp table. The built-in providers (`Include`, `Exclude`) always do this. Entity types with a discriminator (TPH) are not affected, because their temp table gets every column of the update list.

## SQL Server: MERGE statement, result and limits

SQL Server writes the entities into a temp table with `SqlBulkCopy` and then changes the target table with one `MERGE` statement:

```sql
MERGE INTO [Customers] WITH (HOLDLOCK) AS d
USING [#Customers_1] AS s ON (d.[Id] = s.[Id])
WHEN MATCHED THEN
	UPDATE SET d.[FirstName] = s.[FirstName], d.[LastName] = s.[LastName]
WHEN NOT MATCHED THEN
	INSERT ([Id], [FirstName], [LastName])
	VALUES (s.[Id], s.[FirstName], s.[LastName]);
```

* The [bulk update](Bulk-Update#merge-table-hints-sql-server) runs the same `MERGE` without the `WHEN NOT MATCHED` branch.
* The return value is the number of updated rows plus the number of inserted rows.
* The operation does not write generated values, for example identity values, back into the entities. The output overloads return them, see [Assign generated values to the input entities](Bulk-Operation-Output#assign-generated-values-to-the-input-entities).
* With `PropertiesToInsert` without the identity column, the key value of an entity is used only to find its row, and a new row gets the identity value that SQL Server generates. The temp table keeps the key values of the entities, see [Typical SqlBulkCopy options (SQL Server)](#typical-sqlbulkcopy-options-sql-server).
* `HOLDLOCK` is the default table hint of `SqlServerBulkInsertOrUpdateOptions` and `SqlServerBulkUpdateOptions`. `MergeTableHints` is a list that already contains it, so add only other hints. `new SqlServerBulkInsertOrUpdateOptions(holdLockDuringMerge: false)` creates the upsert options without it, and `MergeTableHints.Remove(SqlServerTableHintLimited.HoldLock)` removes it from the list. Options of another type that are passed to the SQL Server upsert are converted with `HOLDLOCK`, the same as for the bulk update. Version 10.x converts them for the upsert without `HOLDLOCK`.
* When `HoldLock` is added to the list again, the statement contains the hint twice. SQL Server accepts this, but the entry is not needed.
* The rows are matched by `d.[Key] = s.[Key]` for every key column. For a nullable key property, the condition also matches two `NULL` values (`OR d.[Key] IS NULL AND s.[Key] IS NULL`). Therefore an entity with a `NULL` key updates the rows whose key is `NULL`. When such a row exists, the entity is not inserted as a new row.
* The key columns need no unique index in the target table, because the rows are matched by a join.
* The library starts no transaction on SQL Server. `SqlBulkCopy` and the `MERGE` use the current transaction of the `DbContext`. Without a transaction of the caller, only the single `MERGE` changes the target table, and SQL Server executes it as one atomic statement.
* The bulk insert and the upsert take part in an ambient `TransactionScope` that is created with `TransactionScopeAsyncFlowOption.Enabled`. A scope without `Complete()` rolls them back.
* The upsert is one `MERGE` statement. A bulk update and a following bulk insert are two operations. The caller needs a transaction to make them atomic, and the caller must split the list, because `BulkInsertAsync` does not skip existing keys.

Duplicate keys in the input: the temp table has no primary key by default, so the library does not reject duplicate keys. Deduplicate the input by the key before the call. Otherwise the `MERGE` behaves as follows:

* Two entities that match the same row: the `MERGE` fails with SQL Server error 8672, and the row keeps its values.
* Two new entities with the same primary key: the `MERGE` fails with SQL Server error 2627 at the primary key of the target table, and no row is inserted.
* Two new entities with the same value of a key (`KeyProperties`) that is not unique in the target table: both entities are inserted.
* One entity that matches several rows through a key that is not unique: all matching rows are updated, and nothing is inserted.

When `TempTableOptions.PrimaryKeyCreation` creates a primary key on the key columns, duplicate keys in the input fail before the `MERGE` runs: when the temp table is filled or when its primary key is created. This includes several new entities with Id 0 for an identity key.

Limits:

* With the default column lists, the upsert of an entity whose key is an identity column fails with the `SqlException` "Cannot insert explicit value for identity column in table '...' when IDENTITY_INSERT is set to OFF.", because the `INSERT` part writes the key column. Set `PropertiesToInsert` without the identity column:

```csharp
var options = new SqlServerBulkInsertOrUpdateOptions
{
  PropertiesToInsert = IEntityPropertiesProvider.Include<Customer>(c => new { c.FirstName, c.LastName })
};
```

## PostgreSQL: Conflict Do Nothing

PostgreSQL uses `INSERT ... ON CONFLICT` for upserts. You can set `ConflictDoNothing` to silently skip conflicting rows instead of updating them. The result is the same as with an empty `PropertiesToUpdate` (see [Insert-only](#insert-only)). With `ConflictDoNothing = true`, the operation ignores `PropertiesToUpdate`.

```csharp
var options = new NpgsqlBulkInsertOrUpdateOptions
{
  // Uses ON CONFLICT ... DO NOTHING instead of DO UPDATE SET.
  // Conflicting rows are silently skipped rather than updated.
  ConflictDoNothing = true
};

await ctx.BulkInsertOrUpdateAsync(customersToUpsert, options);
```

## MySQL: statements, result and limits

MySQL stages the entities in a temporary table in the same way as the [bulk update](Bulk-Update#mysql-staging-table-result-and-limits) and then runs three statements:

```sql
-- 1. update the existing rows (skipped when no column is left to update)
UPDATE /*+ SET_VAR(sql_safe_updates = 0) */ `Customers` AS d INNER JOIN `Customers_1` AS s ON d.`Id` = s.`Id` SET d.`FirstName` = s.`FirstName`;
-- 2. remove the matched rows from the staging table
DELETE /*+ SET_VAR(sql_safe_updates = 0) */ s FROM `Customers_1` AS s INNER JOIN `Customers` AS d ON d.`Id` = s.`Id`;
-- 3. insert the remaining rows in input order
INSERT INTO `Customers` (`Id`, `FirstName`) SELECT s.`Id`, s.`FirstName` FROM `Customers_1` AS s ORDER BY s.`__ord`;
```

* The return value is the number of matched rows of the `UPDATE` plus the number of inserted rows.
* `PropertiesToInsert` and `PropertiesToUpdate` are independent. A column to update does not have to be inserted, and the key columns do not have to be inserted.
* When `PropertiesToUpdate` is `null`, all properties except the key properties and the primary key are updated. Key properties are never updated. This is a deliberate difference to PostgreSQL, which sets the primary key column when `KeyProperties` is another key. An explicit `PropertiesToUpdate` may update the primary key when it is not a key property of the operation.
* The `INSERT` keeps the input order, because InnoDB checks foreign keys row by row. Therefore a parent entity can be upserted together with its children when the parent comes first.
* The key columns need no unique index in the target table. The rows are matched by a join, like a `MERGE` on SQL Server.
* Several new entities with a generated key (for example an `AUTO_INCREMENT` id with the value 0) get generated ids. For such a key the staging table has no key index, so duplicate ids in the input are not detected by the staging table. Duplicates of an id that exists in the target update this row only once. Duplicates of a new id other than 0 fail with error 1062 at the primary key of the target.
* Duplicates with a `NULL` key part are not detected either. Duplicates that match an existing row update this row only once. Duplicates that match no row are all inserted, if the indexes of the target allow it.
* When duplicates update the same row, the row gets the values of one of them, and the return value counts the row once. MySQL does not document which duplicate wins.
* A unique violation on another index of the target raises error 1062.
* Without a transaction of the caller, the operation runs in its own transaction.

Limits:

* An existing row that is updated to reference a new row of the same input fails with error 1452, because the `UPDATE` runs before the `INSERT`. Upsert the referenced rows first.
* Another session can insert a row with the same key between the `UPDATE` and the `INSERT`. The `INSERT` then fails with error 1062, like a `MERGE` without `HOLDLOCK` on SQL Server.
* When the `INSERT` fails inside a transaction of the caller, the rows of the `UPDATE` stay changed in that transaction. Roll back the transaction to undo them.
* Duplicate keys in the input, keys wider than 3,072 bytes, XA transactions and the other limits of the staging table are described for the [bulk update](Bulk-Update#mysql-staging-table-result-and-limits). They apply to the upsert in the same way.
* The name of the staging table is set with `MySqlBulkInsertOrUpdateOptions.TempTableOptions.TableNameProvider`, as described for the [bulk update](Bulk-Update#mysql-name-of-the-staging-table).

# Table-per-hierarchy (TPH)

Bulk upsert supports entity types that are mapped with [table-per-hierarchy (TPH)](https://learn.microsoft.com/en-us/ef/core/modeling/inheritance#table-per-hierarchy-and-discriminator-configuration). A collection that is typed as the base type can contain new and existing instances of all types of the hierarchy. The entities do not need to be attached to the `DbContext`. The page [Entity Inheritance (TPH)](Entity-Inheritance-(TPH)) gives an overview of all operations that support inheritance.

```csharp
// "Circle" and "Rectangle" derive from "Shape"
List<Shape> shapes =
[
   new Circle { Id = existingCircleId, Name = "c1", Radius = 5 },
   new Rectangle { Id = Guid.NewGuid(), Name = "r1", Width = 6, Height = 7 }
];

// inserts the new rows with the discriminator and updates the existing rows without it
await ctx.BulkInsertOrUpdateAsync(shapes);

// members of derived types are selected through a cast
await ctx.BulkInsertOrUpdateAsync(shapes,
                                  propertiesToInsert: s => new { s.Id, s.Name, ((Circle)s).Radius, ((Rectangle)s).Width, ((Rectangle)s).Height },
                                  propertiesToUpdate: s => ((Circle)s).Radius);
```

The following rules apply:

* **Insert part:** The insert part follows the rules of [bulk insert](Bulk-Insert#table-per-hierarchy-tph). The default columns are the columns of all types of the hierarchy. The discriminator is always written, also when `PropertiesToInsert` does not name it. Its value is the value that the model configures for the type of the row. The value of a CLR discriminator property is never read.
* **Update part:** The update part follows the rules of [bulk update](Bulk-Update#table-per-hierarchy-tph). The discriminator is never updated. `PropertiesToUpdate` that includes a CLR discriminator property throws an `InvalidOperationException`, and `Exclude` of a CLR discriminator property has no effect for the update part. A column that the type of a row does not have is set to `NULL`.
* **Shared columns:** Two sibling types can map a property to the same column. Such a column appears once in every statement, also when `PropertiesToInsert` selects it through one sibling type and `PropertiesToUpdate` selects it through the other sibling type. Every row writes the property of its own type.
* **Type mismatch:** The library does not check the type of the existing row. When an entity has another type than the existing row with the same key, the discriminator keeps the old type, and the columns are written as described above. The caller is responsible for passing entities of the type of the existing rows.
* **Selecting columns:** `IEntityPropertiesProvider.Include` and `IEntityPropertiesProvider.Exclude` accept a member of a derived type through a cast, for example `s => ((Circle)s).Radius`. The `as` operator works as well. A member in `KeyProperties` (`propertiesToMatchOn`) must be declared on the type of the collection or on one of its base types. Such a member also works through a cast to a derived type, for example `s => ((Circle)s).Id`. A member that is declared on a derived type throws a `NotSupportedException` ("... cannot be used as a key property ..."). A cast to an unmapped subclass selects the member of the nearest mapped base type of the subclass. When that base type is not an entity type of the hierarchy, the selection throws an `InvalidOperationException` ("... is not an entity type of the hierarchy of ...").
* **Invalid rows:** An entity whose type is not a concrete type of the collection type throws an `InvalidOperationException`. The type is checked while the rows are sent. SQL Server, PostgreSQL and MySQL send all rows into a temp table first. Therefore the target table is unchanged when a row is invalid. SQLite updates and inserts the target rows one after another, so the rows before the invalid row are already written. When the operation runs in its own transaction, SQLite rolls them back. A transaction of the caller keeps them until the caller rolls it back.
* **Owned types:** The owned types of the base types of the collection type belong to the operation. Therefore an upsert through a derived type with an owned type on a base type throws a `NotSupportedException` on SQL Server, PostgreSQL and MySQL, as for every other owned type (see [Owned Entity Types](#owned-entity-types)). SQL Server and PostgreSQL throw "Temp tables don't support owned entities." MySQL throws "MySQL bulk update and upsert do not support owned entities mapped to separate tables." for an owned type in a separate table and "Temp tables don't support owned entities." for an inlined owned type. On SQLite, an upsert through a derived type writes the inlined owned type of a base type. An owned type that is declared on a derived type throws a `NotSupportedException` before the first statement on all providers.
* **Shadow properties:** A shadow property other than the discriminator is read through `ctx.Entry(entity)` (see [Shadow Properties](#shadow-properties)).
* **Other inheritance mappings:** Only TPH is supported. The bulk operations have no special handling and no check for table-per-type (TPT) and table-per-concrete-type (TPC) mappings. They handle such an entity type like an entity type without inheritance.

# Limitations

## Default values

Depending on the database you may hit some limitations when using default values. The limitations are applied to both the default values defined using `HasDefaultValueSql` and `HasDefaultValue`.

```csharp
modelBuilder.Entity<Customer>(builder =>
{
    builder.Property(e => e.StringProperyWithSqlDefaultValue).HasDefaultValueSql("'foo'");
    builder.Property(e => e.StringPropertyWithDefaultValue).HasDefaultValue("bar");
});
```

The Entity Framework Core is able to handle default values properly because every entity is handled individually. Generating individual SQL statements during *bulk update* would contradict the whole idea of this feature.

## Shadow Properties

If an entity has [shadow properties](https://docs.microsoft.com/en-us/ef/core/modeling/shadow-properties), the library reads their values through `ctx.Entry(entity)` of the `DbContext` that runs the operation. Set the values with `ctx.Entry(entity).Property("Name").CurrentValue = value` on that `DbContext` before the call. The entity does not have to be added or attached. See [When the library reads the change tracker](DbContext-Lifetime-and-Change-Tracking#when-the-library-reads-the-change-tracker).

## System columns (PostgreSQL)

An entity can map a [system column](https://www.postgresql.org/docs/current/ddl-system-columns.html), for example `xmin` through a `uint` property with `[Timestamp]` or `IsRowVersion()`. The upsert does not write the column and does not use it as a concurrency token. An entity with an outdated value overwrites the row without an exception. Use `SaveChanges` when you need the concurrency check.

## Owned Entity Types

[Owned entity types](https://docs.microsoft.com/en-us/ef/core/modeling/owned-entities) are supported by SQLite only, and only if they are stored in the table of the owner:

| Owned type | SQL Server | PostgreSQL | MySQL | SQLite |
|------------|:----------:|:----------:|:-----:|:------:|
| `OwnsOne` in the table of the owner (inlined) | - | - | - | Y |
| `OwnsOne` mapped to a separate table | - | - | - | - |
| `OwnsMany` (always a separate table) | - | - | - | - |

* SQL Server and PostgreSQL throw a `NotSupportedException` ("Temp tables don't support owned entities.") for entities with owned types. The exception is thrown before the target table is written.
* MySQL throws a `NotSupportedException` before the first statement: "MySQL bulk update and upsert do not support owned entities mapped to separate tables." for an entity with an owned type in a separate table, and "Temp tables don't support owned entities." when a property of an inlined owned type takes part in the operation.
* SQLite throws a `NotSupportedException` ("The owned type property '...' is selected for bulk-insert-or-update but there are no properties for performing the update.") when owned types in separate tables take part in the operation. The exception is thrown before the target table is written.
* [Bulk insert](Bulk-Insert) supports owned types on all providers. To upsert such entities, insert the new entities with bulk insert and update the existing entities separately.
