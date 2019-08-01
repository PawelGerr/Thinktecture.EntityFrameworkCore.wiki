This feature is using some **SQL Server** capabilities.

Required Nuget Package:
[![Thinktecture.EntityFrameworkCore.SqlServer.Testing](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.SqlServer.Testing.svg?label=Thinktecture.EntityFrameworkCore.SqlServer.Testing&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer.Testing/)

# Usage

Derive from `SqlServerDbContextIntegrationTests<T>` and implement the method `CreateContext`.
Set the constructor argument `useSharedTables` to `true` to have the tests be executed in a transaction.
If the code being tested is using a transaction on its own then `useSharedTables` should be set to `false` so new tables are created using randomly generated DB schema to isolate the tests from each other. For this feature the `DbContext` and the migrations must be [schema-aware](/Features/Changing-schema-at-runtime).

The base class `SqlServerDbContextIntegrationTests` provides 3 instances of the `DbContext`: `ArrangeDbContext` for setup up the database, `ActDbContext` for actual test and `AssertDbContext` for making assertions. All instances are equal, are using the same `DbConntection` and `DbTransaction`and are created *lazily* on the first access of the corresponding property.

```
public class MyIntegrationTests : SqlServerDbContextIntegrationTests<DemoDbContext>
{
   public MyIntegrationTests()
      : base(useSharedTables: true)
   {
   }

   protected override TestDbContext CreateContext(DbContextOptions<TestDbContext> options, IDbContextSchema schema)
   {
      return new TestDbContext(options, schema);
   }

   // Use "ArrangeDbContext", "ActDbContext" and/or "AssertDbContext" in your tests
```

> It is recommended to redirect EF logs to the test runner output. (see [IntegrationTestsBase.cs](https://dev.azure.com/pawelgerr/_git/Thinktecture.EntityFrameworkCore?path=%2Ftests%2FThinktecture.EntityFrameworkCore.SqlServer.Tests%2FIntegrationTestsBase.cs&version=GBmaster) to get an example)

All integration tests for `Thinktecture.EntityFrameworkCore.SqlServer` are using the class `SqlServerDbContextIntegrationTests<TDbContext>`. 
Examples:
* [tests/../BulkInsertIntoTempTableAsync.cs](https://dev.azure.com/pawelgerr/_git/Thinktecture.EntityFrameworkCore?path=%2Ftests%2FThinktecture.EntityFrameworkCore.SqlServer.Tests%2FExtensions%2FDbContextExtensionsTests%2FBulkInsertIntoTempTableAsync.cs&version=GBmaster)
* [tests/../RowNumber.cs](https://dev.azure.com/pawelgerr/_git/Thinktecture.EntityFrameworkCore?path=%2Ftests%2FThinktecture.EntityFrameworkCore.SqlServer.Tests%2FExtensions%2FDbFunctionsExtensionsTests%2FRowNumber.cs&version=GBmaster)