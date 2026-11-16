Required Nuget Package:  
[![Thinktecture.EntityFrameworkCore.SqlServer](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.SqlServer.svg?label=Thinktecture.EntityFrameworkCore.SqlServer&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer/)  
[![Thinktecture.EntityFrameworkCore.PostgreSQL](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.PostgreSQL.svg?label=Thinktecture.EntityFrameworkCore.PostgreSQL&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.PostgreSQL/)  
[![Thinktecture.EntityFrameworkCore.MySql](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.MySql.svg?label=Thinktecture.EntityFrameworkCore.MySql&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.MySql/)  
[![Thinktecture.EntityFrameworkCore.Sqlite](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Sqlite.svg?label=Thinktecture.EntityFrameworkCore.Sqlite&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Sqlite/)  

Adds support for `TRUNCATE TABLE`.

> **Looking for conditional bulk delete?** EF Core natively supports deleting entities matching a condition via [`ExecuteDeleteAsync()`](https://learn.microsoft.com/en-us/ef/core/saving/execute-insert-update-delete). `TRUNCATE TABLE` removes *all* rows from a table without conditions.

# Configuration

Add support for truncating tables.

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

``` csharp
await ctx.TruncateTableAsync<Customer>();
```

## PostgreSQL: CASCADE

PostgreSQL does not allow truncating tables that have foreign key references from other tables unless `CASCADE` is specified. Use the `cascade` parameter to also truncate dependent tables.

``` csharp
await ctx.TruncateTableAsync<Customer>(cascade: true);
```

## MySQL: transactions

MySQL always executes `TRUNCATE TABLE`. The statement commits the current transaction implicitly, also when the table is a temporary table. Therefore `ctx.TruncateTableAsync<Customer>()` throws an `InvalidOperationException` when a transaction is active.

Use the MySQL overload with `throwOnTransaction: false` to truncate inside a transaction anyway. MySQL then commits the transaction implicitly.

``` csharp
// throws InvalidOperationException if a transaction is active
await ctx.TruncateTableAsync<Customer>();

// truncates and commits an active transaction implicitly
await ctx.TruncateTableAsync<Customer>(throwOnTransaction: false);
```

The overload `TruncateTableAsync(Type type, bool throwOnTransaction)` exists as well. The parameter `throwOnTransaction` has no default value. A project that references the PostgreSQL package as well passes the argument by name (`throwOnTransaction: false`), because the call `TruncateTableAsync<Customer>(false)` is ambiguous with the PostgreSQL method `TruncateTableAsync<Customer>(bool cascade)` (error CS0121).

The library detects the transaction of the `DbContext`, an ambient `TransactionScope` (`Transaction.Current`) and a transaction that the connection is enlisted in. It cannot detect the following transactions, and `TRUNCATE TABLE` commits them without an error:

* A transaction that was started with a raw `START TRANSACTION` or with `autocommit=0`.
* A connection that was enlisted with `DbConnection.EnlistTransaction` directly while `UseXaTransactions=false`.
* A `TransactionScope` without `TransactionScopeAsyncFlowOption.Enabled` after the code continues on another thread.

MySQL errors:

* A table that a foreign key of another table references cannot be truncated (error 1701), also when the referencing table is empty. The owner of an owned type in a separate table is such a table. MySQL has no `CASCADE` option for `TRUNCATE TABLE`.
* Inside an XA transaction (a `TransactionScope` with `UseXaTransactions=true`, the default of MySqlConnector), MySQL rejects `TRUNCATE TABLE` with error 1399.

A table with a schema throws a `NotSupportedException` with the provider default `SchemaBehavior` `MySqlSchemaBehavior.Throw`, because MySQL has no schemas. See [Table override](Bulk-Insert#table-override).

The overloads with `throwOnTransaction` call the MySQL executor directly. A custom `ITruncateTableExecutor` registration is used by `ctx.TruncateTableAsync<Customer>()` only.
