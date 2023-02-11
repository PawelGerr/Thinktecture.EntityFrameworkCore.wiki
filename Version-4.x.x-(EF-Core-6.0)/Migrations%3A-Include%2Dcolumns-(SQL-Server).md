This feature is using **SQL Server** capabilities.

# Usage

``` csharp
migrationBuilder.CreateIndex("IX_OrderItems_ProductId", "OrderItems", "ProductId")
                .IncludeColumns("OrderId", "Count");
```
