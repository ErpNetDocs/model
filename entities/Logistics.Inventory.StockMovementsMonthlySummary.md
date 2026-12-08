---
uid: Logistics.Inventory.StockMovementsMonthlySummary
---
# Logistics.Inventory.StockMovementsMonthlySummary (View)


Provides a monthly summary of inventory movements and balances, grouped by enterprise company, store, product, product variant and lot, without distinguishing serial numbers and store bins. Includes receipt and issue quantities and original costs, as well as cumulative opening and closing balances for each month. Costs do not include subsequent cost corrections. Movement measures are additive across months, while opening and closing balance measures are semi-additive and represent the inventory position at the respective month boundaries. Records are returned only for months in which inventory movements occurred for the respective combination of inventory dimensions. Opening and closing balances include all preceding relevant movements, including those outside the selected reporting period.

## General
Namespace: [Logistics.Inventory](Logistics.Inventory.md)  
Repository: Logistics.Inventory.StockMovementsMonthlySummary  
Introduced In Version: 27.1.2.18  
API access:  ReadOnly  

## Visualization
Display Format: {EnterpriseCompanyId}: {StoreId}  
Search Members:   
Category:  Views  
Show in UI:  ShownByDefault  

## Aggregate
An [aggregate](https://docs.erp.net/tech/advanced/concepts/aggregates.html) is a cluster of domain objects that can be treated as a single unit.  

Aggregate Tree  
* [Logistics.Inventory.StockMovementsMonthlySummary](Logistics.Inventory.StockMovementsMonthlySummary.md)  

## Attributes

| Name | Type | Description |
| ---- | ---- | --- |
| [ClosingBalanceBaseCost](Logistics.Inventory.StockMovementsMonthlySummary.md#closingbalancebasecost) | decimal (38, 2) | The original inventory cost at the end of the month, expressed in the base currency of the enterprise company. Calculated as the opening base cost plus the receipt base cost minus the issue base cost. Does not include subsequent cost corrections.`Required` `Filter(ge;le)` |
| [ClosingBalanceQuantityBase](Logistics.Inventory.StockMovementsMonthlySummary.md#closingbalancequantitybase) | decimal (38, 3) | The inventory balance at the end of the month, after all movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.`Required` `Filter(ge;le)` |
| [IssueBaseCost](Logistics.Inventory.StockMovementsMonthlySummary.md#issuebasecost) | decimal (38, 2) | The total original cost of issues during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [IssueProductCost](Logistics.Inventory.StockMovementsMonthlySummary.md#issueproductcost) | decimal (38, 2) | The total original cost of issues during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [IssueQuantityBase](Logistics.Inventory.StockMovementsMonthlySummary.md#issuequantitybase) | decimal (38, 3) | The total quantity issued during the month, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required` `Filter(ge;le)` |
| [IssueStoreCost](Logistics.Inventory.StockMovementsMonthlySummary.md#issuestorecost) | decimal (38, 2) | The total original cost of issues during the month, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [MonthStartDate](Logistics.Inventory.StockMovementsMonthlySummary.md#monthstartdate) | date | The first day of the calendar month in which the inventory movements occurred.`Required` `Filter(ge;le)` `Introduced in version 27.1.2.23` |
| [OpeningBalanceBaseCost](Logistics.Inventory.StockMovementsMonthlySummary.md#openingbalancebasecost) | decimal (38, 2) | The original inventory cost at the beginning of the month, expressed in the base currency of the enterprise company. Does not include subsequent cost corrections.`Required` `Filter(ge;le)` |
| [OpeningBalanceQuantityBase](Logistics.Inventory.StockMovementsMonthlySummary.md#openingbalancequantitybase) | decimal (38, 3) | The inventory balance at the beginning of the month, before any movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.`Required` `Filter(ge;le)` |
| [ReceiptBaseCost](Logistics.Inventory.StockMovementsMonthlySummary.md#receiptbasecost) | decimal (38, 2) | The total original cost of receipts during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [ReceiptProductCost](Logistics.Inventory.StockMovementsMonthlySummary.md#receiptproductcost) | decimal (38, 2) | The total original cost of receipts during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [ReceiptQuantityBase](Logistics.Inventory.StockMovementsMonthlySummary.md#receiptquantitybase) | decimal (38, 3) | The total quantity received during the month, expressed in the base measurement unit of the product.`Required` `Filter(ge;le)` |
| [ReceiptStoreCost](Logistics.Inventory.StockMovementsMonthlySummary.md#receiptstorecost) | decimal (38, 2) | The total original cost of receipts during the month, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |

## References

| Name | Type | Description |
| ---- | ---- | --- |
| [EnterpriseCompany](Logistics.Inventory.StockMovementsMonthlySummary.md#enterprisecompany) | [EnterpriseCompanies](General.EnterpriseCompanies.md) | The enterprise company to which the inventory movements belong. |
| [Lot](Logistics.Inventory.StockMovementsMonthlySummary.md#lot) | [Lots](Logistics.Inventory.Lots.md) | The lot of the product. NULL when no lot is specified. |
| [Product](Logistics.Inventory.StockMovementsMonthlySummary.md#product) | [Products](General.Products.Products.md) | The product for which the inventory movements are aggregated. |
| [ProductVariant](Logistics.Inventory.StockMovementsMonthlySummary.md#productvariant) | [ProductVariants](General.Products.ProductVariants.md) | The specific variant of the product. NULL when no product variant is specified. |
| [Store](Logistics.Inventory.StockMovementsMonthlySummary.md#store) | [Stores](Logistics.Inventory.Stores.md) | The store into or out of which the products were moved. |


## Attribute Details

### ClosingBalanceBaseCost

The original inventory cost at the end of the month, expressed in the base currency of the enterprise company. Calculated as the opening base cost plus the receipt base cost minus the issue base cost. Does not include subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ClosingBalanceQuantityBase

The inventory balance at the end of the month, after all movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.`Required` `Filter(ge;le)`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueBaseCost

The total original cost of issues during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueProductCost

The total original cost of issues during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueQuantityBase

The total quantity issued during the month, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required` `Filter(ge;le)`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueStoreCost

The total original cost of issues during the month, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### MonthStartDate

The first day of the calendar month in which the inventory movements occurred.`Required` `Filter(ge;le)` `Introduced in version 27.1.2.23`

Type: **date**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### OpeningBalanceBaseCost

The original inventory cost at the beginning of the month, expressed in the base currency of the enterprise company. Does not include subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### OpeningBalanceQuantityBase

The inventory balance at the beginning of the month, before any movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.`Required` `Filter(ge;le)`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptBaseCost

The total original cost of receipts during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptProductCost

The total original cost of receipts during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptQuantityBase

The total quantity received during the month, expressed in the base measurement unit of the product.`Required` `Filter(ge;le)`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptStoreCost

The total original cost of receipts during the month, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  


## Reference Details

### EnterpriseCompany

The enterprise company to which the inventory movements belong.

Type: **[EnterpriseCompanies](General.EnterpriseCompanies.md)**  
Category: **System**  
Inherited From: **Gen_Enterprise_Companies_Table.Enterprise_Company_Id**  
Supported Filters: **Equals, EqualsIn**  
Default Value: **NewGuid**  
Show in UI: **ShownByDefault**  

### Lot

The lot of the product. NULL when no lot is specified.

Type: **[Lots](Logistics.Inventory.Lots.md)**  
Category: **System**  
Inherited From: **Inv_Lots_Table.Lot_Id**  
Supported Filters: **Equals, EqualsIn**  
Default Value: **NewGuid**  
Show in UI: **ShownByDefault**  

### Product

The product for which the inventory movements are aggregated.

Type: **[Products](General.Products.Products.md)**  
Category: **System**  
Inherited From: **Gen_Products_Table.Id**  
Supported Filters: **Equals, EqualsIn**  
Default Value: **NewGuid**  
Show in UI: **ShownByDefault**  

### ProductVariant

The specific variant of the product. NULL when no product variant is specified.

Type: **[ProductVariants](General.Products.ProductVariants.md)**  
Category: **System**  
Inherited From: **Gen_Product_Variants_Table.Product_Variant_Id**  
Supported Filters: **Equals, EqualsIn**  
Default Value: **NewGuid**  
Show in UI: **ShownByDefault**  

### Store

The store into or out of which the products were moved.

Type: **[Stores](Logistics.Inventory.Stores.md)**  
Category: **System**  
Inherited From: **Inv_Stores_Table.Id**  
Supported Filters: **Equals, EqualsIn**  
Default Value: **NewGuid**  
Show in UI: **ShownByDefault**  


## API

Domain API Entity Set: 
Logistics_Inventory_StockMovementsMonthlySummary

Domain API Entity Type: 
Logistics_Inventory_StockMovementsMonthlySummaryEntry

Domain API Query:
<https://testdb.my.erp.net/api/domain/odata/Logistics_Inventory_StockMovementsMonthlySummary?$top=10>

Domain API Query Builder:
<https://testdb.my.erp.net/api/domain/querybuilder#Logistics_Inventory_StockMovementsMonthlySummary?$top=10>

