This library extends [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/) by a few features to make easier to work with, for easier integration testing or to get more performance in some special cases.

Performance:
* [Bulk-Insert (into real- and  temp-tables)](/Performance/Bulk%2DInsert-\(into-real%2D-and--temp%2Dtables\)) (SQL Server)

Features:
* [RowNumber Support](/Features/RowNumber-Support) (SQL Server)
* [Changing schema at runtime](/Features/Changing-schema-at-runtime)
* [If-Exists / If-Not-Exists checks in migrations](/Features/If%2D\(Not%2D\)Exists-checks-in-migrations) (SQL Server)

Convenience:
* [Extension method LeftJoin](/Convenience/Extension-method-LeftJoin)
* [Definition of include-column of an index](/Convenience/Include%2Dcolumns-of-an-index) (SQL Server)

Stability:
* [Value converter for RowVersion columns](/Stability/RowVersion-value-converter) 

Integration Testing:
* [Base class for isolation of tests](/Integration-Testing/Base-class-for-isolation-of-tests) (SQL Server)

Extensibility:
* [Adding custom IRelationalTypeMappingSourcePlugin](/Extensibility/Adding-custom-IRelationalTypeMappingSourcePlugin)
* [Adding custom IExpressionFragmentTranslator](/Extensibility/Adding-custom-IExpressionFragmentTranslator-and-IExpressionFragmentTranslatorPlugin)
