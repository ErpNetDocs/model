---
uid: Logistics.Inventory.StockMovementSummary
---
# Logistics.Inventory.StockMovementSummary (View)


Provides a reporting period summary of inventory movements and balances, grouped by enterprise company, store, product, product variant and lot, without distinguishing serial numbers and store bins. Includes receipt and issue quantities and original costs, as well as cumulative opening and closing balances for each month.

## General
Namespace: [Logistics.Inventory](Logistics.Inventory.md)  
Repository: Logistics.Inventory.StockMovementSummary  
Introduced In Version: 27.1.2.23  
API access:  ReadOnly  

## Visualization
Display Format: {FromDate}: {ToDate}  
Search Members:   
Category:  Views  
Show in UI:  ShownByDefault  

## Aggregate
An [aggregate](https://docs.erp.net/tech/advanced/concepts/aggregates.html) is a cluster of domain objects that can be treated as a single unit.  

Aggregate Tree  
* [Logistics.Inventory.StockMovementSummary](Logistics.Inventory.StockMovementSummary.md)  

## Attributes

| Name | Type | Description |
| ---- | ---- | --- |
| [ClosingBalanceBaseCost](Logistics.Inventory.StockMovementSummary.md#closingbalancebasecost) | decimal (38, 2) | The original inventory cost at the end of the month, expressed in the base currency of the enterprise company. Calculated as the opening base cost plus the receipt base cost minus the issue base cost. Does not include subsequent cost corrections.`Required` `Filter(ge;le)` |
| [ClosingBalanceQuantityBase](Logistics.Inventory.StockMovementSummary.md#closingbalancequantitybase) | decimal (38, 3) | The inventory balance at the end of the month, after all movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.`Required` `Filter(ge;le)` |
| [ClosingIssueBaseCost](Logistics.Inventory.StockMovementSummary.md#closingissuebasecost) | decimal (38, 2) | The closing total original cost of issues, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` |
| [ClosingIssueProductCost](Logistics.Inventory.StockMovementSummary.md#closingissueproductcost) | decimal (38, 2) | The closing total original cost of issues, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` |
| [ClosingIssueQuantityBase](Logistics.Inventory.StockMovementSummary.md#closingissuequantitybase) | decimal (38, 3) | The closing total quantity issued, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required` |
| [ClosingIssueStoreCost](Logistics.Inventory.StockMovementSummary.md#closingissuestorecost) | decimal (38, 2) | The closing total original cost of issues, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` |
| [ClosingReceiptBaseCost](Logistics.Inventory.StockMovementSummary.md#closingreceiptbasecost) | decimal (38, 2) | The closing total original cost of receipts, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` |
| [ClosingReceiptProductCost](Logistics.Inventory.StockMovementSummary.md#closingreceiptproductcost) | decimal (38, 2) | The closing total original cost of receipts, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` |
| [ClosingReceiptQuantityBase](Logistics.Inventory.StockMovementSummary.md#closingreceiptquantitybase) | decimal (38, 3) | The closing total quantity received, expressed in the base measurement unit of the product.`Required` |
| [ClosingReceiptStoreCost](Logistics.Inventory.StockMovementSummary.md#closingreceiptstorecost) | decimal (38, 2) | The closing total original cost of receipts, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` |
| [FromDate](Logistics.Inventory.StockMovementSummary.md#fromdate) | date | The first date of the reporting period, inclusive. Must be the first day of a calendar month. The opening balance includes all inventory movements preceding this date.`Required` `Filter(eq)` |
| [IssueBaseCost](Logistics.Inventory.StockMovementSummary.md#issuebasecost) | decimal (38, 2) | The total original cost of issues during the reporting period, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [IssueProductCost](Logistics.Inventory.StockMovementSummary.md#issueproductcost) | decimal (38, 2) | The total original cost of issues during the reporting period, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [IssueQuantityBase](Logistics.Inventory.StockMovementSummary.md#issuequantitybase) | decimal (38, 3) | The total quantity issued during the reporting period, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required` `Filter(ge;le)` |
| [IssueStoreCost](Logistics.Inventory.StockMovementSummary.md#issuestorecost) | decimal (38, 2) | The total original cost of issues during the reporting period, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [OpeningBalanceBaseCost](Logistics.Inventory.StockMovementSummary.md#openingbalancebasecost) | decimal (38, 2) | The original inventory cost at the beginning of the month, expressed in the base currency of the enterprise company. Does not include subsequent cost corrections.`Required` `Filter(ge;le)` |
| [OpeningBalanceQuantityBase](Logistics.Inventory.StockMovementSummary.md#openingbalancequantitybase) | decimal (38, 3) | The inventory balance at the beginning of the month, before any movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.`Required` `Filter(ge;le)` |
| [OpeningIssueBaseCost](Logistics.Inventory.StockMovementSummary.md#openingissuebasecost) | decimal (38, 2) | The opening total original cost of issues, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` |
| [OpeningIssueProductCost](Logistics.Inventory.StockMovementSummary.md#openingissueproductcost) | decimal (38, 2) | The opening total original cost of issues, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` |
| [OpeningIssueQuantityBase](Logistics.Inventory.StockMovementSummary.md#openingissuequantitybase) | decimal (38, 3) | The opening total quantity issued, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required` |
| [OpeningIssueStoreCost](Logistics.Inventory.StockMovementSummary.md#openingissuestorecost) | decimal (38, 2) | The opening total original cost of issues, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` |
| [OpeningReceiptBaseCost](Logistics.Inventory.StockMovementSummary.md#openingreceiptbasecost) | decimal (38, 2) | The opening total original cost of receipts, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` |
| [OpeningReceiptProductCost](Logistics.Inventory.StockMovementSummary.md#openingreceiptproductcost) | decimal (38, 2) | The opening total original cost of receipts, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` |
| [OpeningReceiptQuantityBase](Logistics.Inventory.StockMovementSummary.md#openingreceiptquantitybase) | decimal (38, 3) | The opening total quantity received, expressed in the base measurement unit of the product.`Required` |
| [OpeningReceiptStoreCost](Logistics.Inventory.StockMovementSummary.md#openingreceiptstorecost) | decimal (38, 2) | The opening total original cost of receipts, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` |
| [ReceiptBaseCost](Logistics.Inventory.StockMovementSummary.md#receiptbasecost) | decimal (38, 2) | The total original cost of receipts during the reporting period, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [ReceiptProductCost](Logistics.Inventory.StockMovementSummary.md#receiptproductcost) | decimal (38, 2) | The total original cost of receipts during the reporting period, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [ReceiptQuantityBase](Logistics.Inventory.StockMovementSummary.md#receiptquantitybase) | decimal (38, 3) | The total quantity received during the reporting period, expressed in the base measurement unit of the product.`Required` `Filter(ge;le)` |
| [ReceiptStoreCost](Logistics.Inventory.StockMovementSummary.md#receiptstorecost) | decimal (38, 2) | The total original cost of receipts during the reporting period, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [ToDate](Logistics.Inventory.StockMovementSummary.md#todate) | date | The last date of the reporting period, inclusive. Must be greater than or equal to From_Date. The closing balance includes all inventory movements through this date.`Required` `Filter(eq)` |

## References

| Name | Type | Description |
| ---- | ---- | --- |
| [EnterpriseCompany](Logistics.Inventory.StockMovementSummary.md#enterprisecompany) | [EnterpriseCompanies](General.EnterpriseCompanies.md) | The enterprise company to which the inventory movements belong. |
| [Lot](Logistics.Inventory.StockMovementSummary.md#lot) | [Lots](Logistics.Inventory.Lots.md) | The lot of the product. NULL when no lot is specified. |
| [Product](Logistics.Inventory.StockMovementSummary.md#product) | [Products](General.Products.Products.md) | The product for which the inventory movements are aggregated. |
| [ProductVariant](Logistics.Inventory.StockMovementSummary.md#productvariant) | [ProductVariants](General.Products.ProductVariants.md) | The specific variant of the product. NULL when no product variant is specified. |
| [Store](Logistics.Inventory.StockMovementSummary.md#store) | [Stores](Logistics.Inventory.Stores.md) | The store into or out of which the products were moved. |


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

### ClosingIssueBaseCost

The closing total original cost of issues, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ClosingIssueProductCost

The closing total original cost of issues, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ClosingIssueQuantityBase

The closing total quantity issued, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ClosingIssueStoreCost

The closing total original cost of issues, expressed in the currency of the store. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ClosingReceiptBaseCost

The closing total original cost of receipts, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ClosingReceiptProductCost

The closing total original cost of receipts, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ClosingReceiptQuantityBase

The closing total quantity received, expressed in the base measurement unit of the product.`Required`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ClosingReceiptStoreCost

The closing total original cost of receipts, expressed in the currency of the store. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### FromDate

The first date of the reporting period, inclusive. Must be the first day of a calendar month. The opening balance includes all inventory movements preceding this date.`Required` `Filter(eq)`

Type: **date**  
Category: **System**  
Supported Filters: **Equals**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueBaseCost

The total original cost of issues during the reporting period, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueProductCost

The total original cost of issues during the reporting period, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueQuantityBase

The total quantity issued during the reporting period, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required` `Filter(ge;le)`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueStoreCost

The total original cost of issues during the reporting period, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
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

### OpeningIssueBaseCost

The opening total original cost of issues, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### OpeningIssueProductCost

The opening total original cost of issues, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### OpeningIssueQuantityBase

The opening total quantity issued, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### OpeningIssueStoreCost

The opening total original cost of issues, expressed in the currency of the store. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### OpeningReceiptBaseCost

The opening total original cost of receipts, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### OpeningReceiptProductCost

The opening total original cost of receipts, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### OpeningReceiptQuantityBase

The opening total quantity received, expressed in the base measurement unit of the product.`Required`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### OpeningReceiptStoreCost

The opening total original cost of receipts, expressed in the currency of the store. Excludes subsequent cost corrections.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptBaseCost

The total original cost of receipts during the reporting period, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptProductCost

The total original cost of receipts during the reporting period, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptQuantityBase

The total quantity received during the reporting period, expressed in the base measurement unit of the product.`Required` `Filter(ge;le)`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptStoreCost

The total original cost of receipts during the reporting period, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ToDate

The last date of the reporting period, inclusive. Must be greater than or equal to From_Date. The closing balance includes all inventory movements through this date.`Required` `Filter(eq)`

Type: **date**  
Category: **System**  
Supported Filters: **Equals**  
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
Logistics_Inventory_StockMovementSummary

Domain API Entity Type: 
Logistics_Inventory_StockMovementSummaryEntry

Domain API Query:
<https://testdb.my.erp.net/api/domain/odata/Logistics_Inventory_StockMovementSummary?$top=10>

Domain API Query Builder:
<https://testdb.my.erp.net/api/domain/querybuilder#Logistics_Inventory_StockMovementSummary?$top=10>

