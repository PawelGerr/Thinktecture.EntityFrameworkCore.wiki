Required Nuget Package:
[![Thinktecture.EntityFrameworkCore.Relational](https://img.shields.io/nuget/vpre/Thinktecture.EntityFrameworkCore.Relational.svg?label=Thinktecture.EntityFrameworkCore.Relational&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.Relational/)

# Motivation
Enables calling `BeginTransaction` multiple times. On first call a database transaction is started, this transaction is considered to be a *root translation*. All further calls to `BeginTransation` are creating *virtual child transactions*. **If and only if** all transactions are completed by calling the method `Commit` then the underlying database transaction is going to be committed as well. In all other cases the database transaction is going to be rolled back if the *root transaction* is completed (i.e. committed/rolled back/disposed).
If `BeginTransaction` is called with an `IsolationLevel` to create a *child transaction* then the provided level is checked for compatibility with the level of the *root transaction*.

> **MySQL:** a root transaction that is started without an isolation level runs with `REPEATABLE READ`, the default of MySQL. MySqlConnector reports its level as `Unspecified`, so the library treats `Unspecified` as `RepeatableRead` when it checks the level of a child transaction. A child transaction with `ReadCommitted` or `RepeatableRead` is therefore allowed under such a root.

> On **all providers** (SQL Server, PostgreSQL, MySQL, SQLite) child transactions are *virtual*: they are tracked in-memory only and are **not** mapped to database `SAVEPOINT`s. Just the *root transaction* maps to a real database transaction, so a child cannot be independently rolled back at the database level — completing any child with anything other than `Commit` causes the whole root transaction to be rolled back. If you need true partial rollback, use EF Core's manual savepoint API (`CreateSavepoint`/`RollbackToSavepoint`) explicitly.

# Usage
## 1. Activate the support for nested transactions

``` csharp
services
   .AddDbContext<DemoDbContext>(builder => builder
                                           //.UseSqlite("...")
                                           .UseSqlServer("...")
                                           //.UseNpgsql("...")
                                           //.UseMySql("...", serverVersion)
                                           .AddNestedTransactionSupport()
```

## 2. Use transactions the usual way

``` csharp
// starts a database transaction
using var rootTx = myDbContext.Database.BeginTransaction();
...
// creates a virtual child transaction
using var childTx = myDbContext.Database.BeginTransaction();

// case 1: both transactions are committed
childTx.Commit();
rootTx.Commit(); // commits the database transaction

// case 2: outer transaction is rolled back
childTx.Commit();
rootTx.Rollback(); // the database transaction is rolled back

// case 3: both transactions are rolled back
childTx.Rollback();
rootTx.Rollback(); // the database transaction is rolled back

// case 4: inner transactions is rolled back
childTx.Rollback();
rootTx.Commit(); // throws TransactionAbortedException, later, e.g. on Dispose the database transaction is rolled back
```
