This feature is using some **SQL Server** capabilities.

Required Nuget Package:
[![Thinktecture.EntityFrameworkCore.SqlServer.Testing](https://img.shields.io/nuget/v/Thinktecture.EntityFrameworkCore.SqlServer.Testing.svg?label=Thinktecture.EntityFrameworkCore.SqlServer.Testing&maxAge=3600)](https://www.nuget.org/packages/Thinktecture.EntityFrameworkCore.SqlServer.Testing/)

# Usage

Derive from `SqlServerDbContextIntegrationTests<T>` and implement the method `CreateContext`.
Set the constructor argument `useSharedTables` to `true` to have the tests be executed in a transaction.
If the code being tested is using a transaction on its own then `useSharedTables` should be set to `false` so new tables are created using randomly generated DB schema to isolate the tests from each other. For this feature the `DbContext` and the migrations must be [schema-aware](/Changing-schema-at-runtime).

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
```

See [tests/.../DbContextExtensionsTests/GetMinActiveRowVersionAsync.cs](https://dev.azure.com/pawelgerr/_git/Thinktecture.EntityFrameworkCore?path=%2Ftests%2FThinktecture.EntityFrameworkCore.SqlServer.Tests%2FExtensions%2FDbContextExtensionsTests%2FGetMinActiveRowVersionAsync.cs&version=GBmaster) have an example.