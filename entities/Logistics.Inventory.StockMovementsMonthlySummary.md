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
Display Format: {FromDate}: {ToDate}  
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
| [ClosingBalanceBaseCost](Logistics.Inventory.StockMovementsMonthlySummary.md#closingbalancebasecost) | decimal (38, 2) | The original inventory cost at the end of the month, expressed in the base currency of the enterprise company. Calculated as the opening base cost plus the receipt base cost minus the issue base cost. Does not include subsequent cost corrections.`Required` |
| [ClosingBalanceQuantityBase](Logistics.Inventory.StockMovementsMonthlySummary.md#closingbalancequantitybase) | decimal (38, 3) | The inventory balance at the end of the month, after all movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.`Required` |
| [EnterpriseCompanyId](Logistics.Inventory.StockMovementsMonthlySummary.md#enterprisecompanyid) | guid | The enterprise company to which the inventory movements belong. `Required` `Filter(multi eq)` |
| [FromDate](Logistics.Inventory.StockMovementsMonthlySummary.md#fromdate) | date | The first date of the reporting period, inclusive. Must be the first day of a calendar month. The opening balance includes all inventory movements preceding this date.`Required` `Filter(eq)` |
| [IssueBaseCost](Logistics.Inventory.StockMovementsMonthlySummary.md#issuebasecost) | decimal (38, 2) | The total original cost of issues during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` |
| [IssueProductCost](Logistics.Inventory.StockMovementsMonthlySummary.md#issueproductcost) | decimal (38, 2) | The total original cost of issues during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` |
| [IssueQuantityBase](Logistics.Inventory.StockMovementsMonthlySummary.md#issuequantitybase) | decimal (38, 3) | The total quantity issued during the month, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required` |
| [IssueStoreCost](Logistics.Inventory.StockMovementsMonthlySummary.md#issuestorecost) | decimal (38, 2) | The total original cost of issues during the month, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` |
| [LotId](Logistics.Inventory.StockMovementsMonthlySummary.md#lotid) | guid | The lot of the product. null when no lot is specified. `Required` `Filter(multi eq)` |
| [OpeningBalanceBaseCost](Logistics.Inventory.StockMovementsMonthlySummary.md#openingbalancebasecost) | decimal (38, 2) | The original inventory cost at the beginning of the month, expressed in the base currency of the enterprise company. Does not include subsequent cost corrections.`Required` `Filter(ge;le)` |
| [OpeningBalanceQuantityBase](Logistics.Inventory.StockMovementsMonthlySummary.md#openingbalancequantitybase) | decimal (38, 3) | The inventory balance at the beginning of the month, before any movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.`Required` `Filter(ge;le)` |
| [ProductId](Logistics.Inventory.StockMovementsMonthlySummary.md#productid) | guid | The product for which the inventory movements are aggregated. `Required` `Filter(multi eq)` |
| [ProductVariantId](Logistics.Inventory.StockMovementsMonthlySummary.md#productvariantid) | guid | The specific variant of the product. null when no product variant is specified. `Required` `Filter(multi eq)` |
| [ReceiptBaseCost](Logistics.Inventory.StockMovementsMonthlySummary.md#receiptbasecost) | decimal (38, 2) | The total original cost of receipts during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` |
| [ReceiptProductCost](Logistics.Inventory.StockMovementsMonthlySummary.md#receiptproductcost) | decimal (38, 2) | The total original cost of receipts during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` |
| [ReceiptQuantityBase](Logistics.Inventory.StockMovementsMonthlySummary.md#receiptquantitybase) | decimal (38, 3) | The total quantity received during the month, expressed in the base measurement unit of the product.`Required` |
| [ReceiptStoreCost](Logistics.Inventory.StockMovementsMonthlySummary.md#receiptstorecost) | decimal (38, 2) | The total original cost of receipts during the month, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` |
| [StoreId](Logistics.Inventory.StockMovementsMonthlySummary.md#storeid) | guid | The store into or out of which the products were moved. `Required` `Filter(multi eq)` |
| [ToDate](Logistics.Inventory.StockMovementsMonthlySummary.md#todate) | date | The last date of the reporting period, inclusive. Must be greater than or equal to From_Date. The closing balance includes all inventory movements through this date.`Required` `Filter(eq)` |


## Attribute Details

### ClosingBalanceBaseCost

The original inventory cost at the end of the month, expressed in the base currency of the enterprise company. Calculated as the opening base cost plus the receipt base cost minus the issue base cost. Does not include subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ClosingBalanceQuantityBase

The inventory balance at the end of the month, after all movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.`Required`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### EnterpriseCompanyId

The enterprise company to which the inventory movements belong. `Required` `Filter(multi eq)`

Type: **guid**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
Show in UI: **ShownByDefault**  

### FromDate

The first date of the reporting period, inclusive. Must be the first day of a calendar month. The opening balance includes all inventory movements preceding this date.`Required` `Filter(eq)`

Type: **date**  
Category: **System**  
Supported Filters: **Equals**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueBaseCost

The total original cost of issues during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueProductCost

The total original cost of issues during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueQuantityBase

The total quantity issued during the month, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueStoreCost

The total original cost of issues during the month, expressed in the currency of the store. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### LotId

The lot of the product. null when no lot is specified. `Required` `Filter(multi eq)`

Type: **guid**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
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

### ProductId

The product for which the inventory movements are aggregated. `Required` `Filter(multi eq)`

Type: **guid**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
Show in UI: **ShownByDefault**  

### ProductVariantId

The specific variant of the product. null when no product variant is specified. `Required` `Filter(multi eq)`

Type: **guid**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
Show in UI: **ShownByDefault**  

### ReceiptBaseCost

The total original cost of receipts during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptProductCost

The total original cost of receipts during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptQuantityBase

The total quantity received during the month, expressed in the base measurement unit of the product.`Required`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptStoreCost

The total original cost of receipts during the month, expressed in the currency of the store. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### StoreId

The store into or out of which the products were moved. `Required` `Filter(multi eq)`

Type: **guid**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
Show in UI: **ShownByDefault**  

### ToDate

The last date of the reporting period, inclusive. Must be greater than or equal to From_Date. The closing balance includes all inventory movements through this date.`Required` `Filter(eq)`

Type: **date**  
Category: **System**  
Supported Filters: **Equals**  
Supports Order By: **False**  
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

