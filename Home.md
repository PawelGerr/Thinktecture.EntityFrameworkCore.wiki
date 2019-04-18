These libraries extend [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/) by a few features to make easier to work with and for easier integration testing or get more performance in some special cases.

Performance:
* [Contains-check having big collections](CollectionContainsCheck) (SQL Server)

Convenience
* [Extension method LeftJoin](LeftJoin)
* [Changing schema at runtime](ChangingSchemaAtRuntime)
* [If-Exists / If-Not-Exists checks in migrations](ExistsCheckInMigrations) (SQL Server)
* [Definition of include-column of an index](IncludeColumns) (SQL Server)

Stability:
* [Value converter for RowVersion columns](RowVersionValueConverter) 

Integration Testing:
* [Base class for isolation of tests](IntegrationTestsIsolation) (SQL Server)