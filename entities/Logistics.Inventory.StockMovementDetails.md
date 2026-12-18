---
uid: Logistics.Inventory.StockMovementDetails
---
# Logistics.Inventory.StockMovementDetails (View)


Provides detailed inventory movements for a specified reporting period by enterprise company, store, product, product variant and lot. Contains opening balance records and individual inventory movement records, including quantities, adjusted costs, contributions to closing balances and running balances.

## General
Namespace: [Logistics.Inventory](Logistics.Inventory.md)  
Repository: Logistics.Inventory.StockMovementDetails  
Introduced In Version: 27.1.2.35  
API access:  ReadWrite  

## Visualization
Display Format: {FromDate}: {ToDate}  
Search Members:   
Category:  Views  
Show in UI:  ShownByDefault  

## Aggregate
An [aggregate](https://docs.erp.net/tech/advanced/concepts/aggregates.html) is a cluster of domain objects that can be treated as a single unit.  

Aggregate Tree  
* [Logistics.Inventory.StockMovementDetails](Logistics.Inventory.StockMovementDetails.md)  

## Attributes

| Name | Type | Description |
| ---- | ---- | --- |
| [ClosingBalanceBaseCost](Logistics.Inventory.StockMovementDetails.md#closingbalancebasecost) | decimal (38, 2) | The original inventory cost at the end of the month, expressed in the base currency of the enterprise company. Calculated as the opening base cost plus the receipt base cost minus the issue base cost. Does not include subsequent cost corrections.`Required` `Filter(ge;le)` |
| [ClosingBalanceQuantityBase](Logistics.Inventory.StockMovementDetails.md#closingbalancequantitybase) | decimal (38, 3) | The inventory balance at the end of the month, after all movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.`Required` `Filter(ge;le)` |
| [ClosingBaseCost](Logistics.Inventory.StockMovementDetails.md#closingbasecost) | decimal (38, 2) | The contribution of the record to the inventory cost at the end of the reporting period, expressed in the base currency of the enterprise company. Calculated as the opening base cost plus the receipt base cost minus the issue base cost.`Required` |
| [ClosingIssueBaseCost](Logistics.Inventory.StockMovementDetails.md#closingissuebasecost) | decimal (38, 2) | The closing total original cost of issues, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` |
| [ClosingIssueProductCost](Logistics.Inventory.StockMovementDetails.md#closingissueproductcost) | decimal (38, 2) | The closing total original cost of issues, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` |
| [ClosingIssueQuantityBase](Logistics.Inventory.StockMovementDetails.md#closingissuequantitybase) | decimal (38, 3) | The closing total quantity issued, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required` |
| [ClosingIssueStoreCost](Logistics.Inventory.StockMovementDetails.md#closingissuestorecost) | decimal (38, 2) | The closing total original cost of issues, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` |
| [ClosingProductCost](Logistics.Inventory.StockMovementDetails.md#closingproductcost) | decimal (38, 2) | The contribution of the record to the inventory cost at the end of the reporting period, expressed in the costing currency of the product. Calculated as the opening product cost plus the receipt product cost minus the issue product cost.`Required` |
| [ClosingQuantityBase](Logistics.Inventory.StockMovementDetails.md#closingquantitybase) | decimal (38, 3) | The contribution of the record to the closing inventory quantity for the reporting period, expressed in the base measurement unit of the product. Calculated as the opening quantity plus the receipt quantity minus the issue quantity.`Required` |
| [ClosingReceiptBaseCost](Logistics.Inventory.StockMovementDetails.md#closingreceiptbasecost) | decimal (38, 2) | The closing total original cost of receipts, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` |
| [ClosingReceiptProductCost](Logistics.Inventory.StockMovementDetails.md#closingreceiptproductcost) | decimal (38, 2) | The closing total original cost of receipts, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` |
| [ClosingReceiptQuantityBase](Logistics.Inventory.StockMovementDetails.md#closingreceiptquantitybase) | decimal (38, 3) | The closing total quantity received, expressed in the base measurement unit of the product.`Required` |
| [ClosingReceiptStoreCost](Logistics.Inventory.StockMovementDetails.md#closingreceiptstorecost) | decimal (38, 2) | The closing total original cost of receipts, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` |
| [ClosingStoreCost](Logistics.Inventory.StockMovementDetails.md#closingstorecost) | decimal (38, 2) | The contribution of the record to the inventory cost at the end of the reporting period, expressed in the currency of the store. Calculated as the opening store cost plus the receipt store cost minus the issue store cost.`Required` |
| [DocumentDate](Logistics.Inventory.StockMovementDetails.md#documentdate) | date | The document date of the store transaction. NULL for opening balance records.`Required` `Filter(ge;le)` |
| [FromDate](Logistics.Inventory.StockMovementDetails.md#fromdate) | date | The first date of the reporting period, inclusive. Must be the first day of a calendar month. The opening balance includes all inventory movements preceding this date.`Required` `Filter(eq)` |
| [IssueBaseCost](Logistics.Inventory.StockMovementDetails.md#issuebasecost) | decimal (38, 3) | The total original cost of issues during the reporting period, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [IssueProductCost](Logistics.Inventory.StockMovementDetails.md#issueproductcost) | decimal (38, 3) | The total original cost of issues during the reporting period, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [IssueQuantityBase](Logistics.Inventory.StockMovementDetails.md#issuequantitybase) | decimal (38, 3) | The total quantity issued during the reporting period, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required` `Filter(ge;le)` |
| [IssueStoreCost](Logistics.Inventory.StockMovementDetails.md#issuestorecost) | decimal (38, 3) | The total original cost of issues during the reporting period, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [MovementType](Logistics.Inventory.StockMovementDetails.md#movementtype) | [MovementType](Logistics.Inventory.StockMovementDetails.md#movementtype) | The direction of the inventory movement. NULL for opening balance records.`Required` `Default(&quot;R&quot;)` `Filter(multi eq)` `Inherited from Inv_Transactions_Table.Movement_Type` |
| [OpeningBalanceBaseCost](Logistics.Inventory.StockMovementDetails.md#openingbalancebasecost) | decimal (38, 2) | The original inventory cost at the beginning of the month, expressed in the base currency of the enterprise company. Does not include subsequent cost corrections.`Required` `Filter(ge;le)` |
| [OpeningBalanceQuantityBase](Logistics.Inventory.StockMovementDetails.md#openingbalancequantitybase) | decimal (38, 3) | The inventory balance at the beginning of the month, before any movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.`Required` `Filter(ge;le)` |
| [OpeningBaseCost](Logistics.Inventory.StockMovementDetails.md#openingbasecost) | decimal (38, 2) | The contribution of the record to the inventory cost at the beginning of the reporting period, expressed in the base currency of the enterprise company.`Required` |
| [OpeningIssueBaseCost](Logistics.Inventory.StockMovementDetails.md#openingissuebasecost) | decimal (38, 2) | The opening total original cost of issues, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` |
| [OpeningIssueProductCost](Logistics.Inventory.StockMovementDetails.md#openingissueproductcost) | decimal (38, 2) | The opening total original cost of issues, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` |
| [OpeningIssueQuantityBase](Logistics.Inventory.StockMovementDetails.md#openingissuequantitybase) | decimal (38, 3) | The opening total quantity issued, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.`Required` |
| [OpeningIssueStoreCost](Logistics.Inventory.StockMovementDetails.md#openingissuestorecost) | decimal (38, 2) | The opening total original cost of issues, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` |
| [OpeningProductCost](Logistics.Inventory.StockMovementDetails.md#openingproductcost) | decimal (38, 2) | The contribution of the record to the inventory cost at the beginning of the reporting period, expressed in the costing currency of the product.`Required` |
| [OpeningQuantityBase](Logistics.Inventory.StockMovementDetails.md#openingquantitybase) | decimal (38, 3) | The contribution of the record to the opening inventory quantity for the reporting period, expressed in the base measurement unit of the product.`Required` |
| [OpeningReceiptBaseCost](Logistics.Inventory.StockMovementDetails.md#openingreceiptbasecost) | decimal (38, 2) | The opening total original cost of receipts, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` |
| [OpeningReceiptProductCost](Logistics.Inventory.StockMovementDetails.md#openingreceiptproductcost) | decimal (38, 2) | The opening total original cost of receipts, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` |
| [OpeningReceiptQuantityBase](Logistics.Inventory.StockMovementDetails.md#openingreceiptquantitybase) | decimal (38, 3) | The opening total quantity received, expressed in the base measurement unit of the product.`Required` |
| [OpeningReceiptStoreCost](Logistics.Inventory.StockMovementDetails.md#openingreceiptstorecost) | decimal (38, 2) | The opening total original cost of receipts, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` |
| [OpeningStoreCost](Logistics.Inventory.StockMovementDetails.md#openingstorecost) | decimal (38, 2) | The contribution of the record to the inventory cost at the beginning of the reporting period, expressed in the currency of the store.`Required` |
| [ReceiptBaseCost](Logistics.Inventory.StockMovementDetails.md#receiptbasecost) | decimal (38, 3) | The total original cost of receipts during the reporting period, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [ReceiptProductCost](Logistics.Inventory.StockMovementDetails.md#receiptproductcost) | decimal (38, 3) | The total original cost of receipts during the reporting period, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [ReceiptQuantityBase](Logistics.Inventory.StockMovementDetails.md#receiptquantitybase) | decimal (38, 3) | The total quantity received during the reporting period, expressed in the base measurement unit of the product.`Required` `Filter(ge;le)` |
| [ReceiptStoreCost](Logistics.Inventory.StockMovementDetails.md#receiptstorecost) | decimal (38, 3) | The total original cost of receipts during the reporting period, expressed in the currency of the store. Excludes subsequent cost corrections.`Required` `Filter(ge;le)` |
| [RowType](Logistics.Inventory.StockMovementDetails.md#rowtype) | [RowType](Logistics.Inventory.StockMovementDetails.md#rowtype) | Specifies whether the record represents an opening inventory balance or an individual inventory movement.`Required` |
| [RunningBalance<br />AdjustedBaseCost](Logistics.Inventory.StockMovementDetails.md#runningbalanceadjustedbasecost) | decimal (18, 2) | The inventory cost for the inventory reporting key immediately after the current movement, expressed in the base currency of the enterprise company. For opening balance records, contains the opening inventory cost. This measure is not additive.`Required` |
| [RunningBalance<br />AdjustedProduct<br />Cost](Logistics.Inventory.StockMovementDetails.md#runningbalanceadjustedproductcost) | decimal (18, 2) | The inventory cost for the inventory reporting key immediately after the current movement, expressed in the costing currency of the product. For opening balance records, contains the opening inventory cost. This measure is not additive.`Required` |
| [RunningBalance<br />AdjustedStoreCost](Logistics.Inventory.StockMovementDetails.md#runningbalanceadjustedstorecost) | decimal (18, 2) | The inventory cost for the inventory reporting key immediately after the current movement, expressed in the currency of the store. For opening balance records, contains the opening inventory cost. This measure is not additive.`Required` |
| [RunningBalanceQuantityBase](Logistics.Inventory.StockMovementDetails.md#runningbalancequantitybase) | decimal (18, 3) | The inventory quantity for the inventory reporting key immediately after the current movement, expressed in the base measurement unit of the product. For opening balance records, contains the opening inventory quantity. This measure is not additive.`Required` |
| [ToDate](Logistics.Inventory.StockMovementDetails.md#todate) | date | The last date of the reporting period, inclusive. Must be greater than or equal to From_Date. The closing balance includes all inventory movements through this date.`Required` `Filter(eq)` |
| [TransactionTimestamp](Logistics.Inventory.StockMovementDetails.md#transactiontimestamp) | datetime | The timestamp of the inventory movement. NULL for opening balance records.`Required` `Filter(ge;le)` |

## References

| Name | Type | Description |
| ---- | ---- | --- |
| [EnterpriseCompany](Logistics.Inventory.StockMovementDetails.md#enterprisecompany) | [EnterpriseCompanies](General.EnterpriseCompanies.md) | Enterprise Company |
| [Lot](Logistics.Inventory.StockMovementDetails.md#lot) | [Lots](Logistics.Inventory.Lots.md) | The lot of the product. NULL when no lot is specified. |
| [Product](Logistics.Inventory.StockMovementDetails.md#product) | [Products](General.Products.Products.md) | The product for which the inventory movements are shown. |
| [ProductVariant](Logistics.Inventory.StockMovementDetails.md#productvariant) | [ProductVariants](General.Products.ProductVariants.md) | The specific variant of the product. NULL when no product variant is specified. |
| [Store](Logistics.Inventory.StockMovementDetails.md#store) | [Stores](Logistics.Inventory.Stores.md) | The store into or out of which the products were moved. |
| [TransactionLine](Logistics.Inventory.StockMovementDetails.md#transactionline) | [StoreTransactionLines](Logistics.Inventory.StoreTransactionLines.md) | The store transaction line associated with the inventory movement. NULL for opening balance records. |
| [TransactionObj](Logistics.Inventory.StockMovementDetails.md#transactionobj) | [StoreTransactions](Logistics.Inventory.StoreTransactions.md) | The store transaction associated with the inventory movement. null for opening balance records. `Required` `Default(New Guid)` `Filter(multi eq)` `Inherited from Inv_Transactions_Table.Transaction_Id` |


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

### ClosingBaseCost

The contribution of the record to the inventory cost at the end of the reporting period, expressed in the base currency of the enterprise company. Calculated as the opening base cost plus the receipt base cost minus the issue base cost.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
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

### ClosingProductCost

The contribution of the record to the inventory cost at the end of the reporting period, expressed in the costing currency of the product. Calculated as the opening product cost plus the receipt product cost minus the issue product cost.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ClosingQuantityBase

The contribution of the record to the closing inventory quantity for the reporting period, expressed in the base measurement unit of the product. Calculated as the opening quantity plus the receipt quantity minus the issue quantity.`Required`

Type: **decimal (38, 3)**  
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

### ClosingStoreCost

The contribution of the record to the inventory cost at the end of the reporting period, expressed in the currency of the store. Calculated as the opening store cost plus the receipt store cost minus the issue store cost.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### DocumentDate

The document date of the store transaction. NULL for opening balance records.`Required` `Filter(ge;le)`

Type: **date**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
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

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### IssueProductCost

The total original cost of issues during the reporting period, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 3)**  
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

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### MovementType

The direction of the inventory movement. NULL for opening balance records.`Required` `Default(&quot;R&quot;)` `Filter(multi eq)` `Inherited from Inv_Transactions_Table.Movement_Type`

Type: **[MovementType](Logistics.Inventory.StockMovementDetails.md#movementtype)**  
Category: **System**  
Specifies the movement type (direction) of a warehouse document.  
Allowed Values (Logistics.Inventory.MovementType Enum Members)  

| Value | Description |
| ---- | --- |
| Issue | Goods issue <br /> Database Value: 'I' <br /> Model Value: 0 <br /> Domain API Value: 'Issue' |
| Receipt | Goods receive <br /> Database Value: 'R' <br /> Model Value: 1 <br /> Domain API Value: 'Receipt' |

Inherited From: **Inv_Transactions_Table.Movement_Type**  
Supported Filters: **Equals, EqualsIn**  
Supports Order By: **False**  
Default Value: **Receipt**  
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

### OpeningBaseCost

The contribution of the record to the inventory cost at the beginning of the reporting period, expressed in the base currency of the enterprise company.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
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

### OpeningProductCost

The contribution of the record to the inventory cost at the beginning of the reporting period, expressed in the costing currency of the product.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### OpeningQuantityBase

The contribution of the record to the opening inventory quantity for the reporting period, expressed in the base measurement unit of the product.`Required`

Type: **decimal (38, 3)**  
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

### OpeningStoreCost

The contribution of the record to the inventory cost at the beginning of the reporting period, expressed in the currency of the store.`Required`

Type: **decimal (38, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptBaseCost

The total original cost of receipts during the reporting period, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ReceiptProductCost

The total original cost of receipts during the reporting period, expressed in the costing currency of the product. Excludes subsequent cost corrections.`Required` `Filter(ge;le)`

Type: **decimal (38, 3)**  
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

Type: **decimal (38, 3)**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### RowType

Specifies whether the record represents an opening inventory balance or an individual inventory movement.`Required`

Type: **[RowType](Logistics.Inventory.StockMovementDetails.md#rowtype)**  
Category: **System**  
Allowed values for the `RowType`(Logistics.Inventory.StockMovementDetails.md#rowtype) data attribute  
Allowed Values (Logistics.Inventory.StockMovementDetailsRepository.RowType Enum Members)  

| Value | Description |
| ---- | --- |
| OpeningBalance | Represents the inventory balance at the beginning of the reporting period.. Stored as 'О'. <br /> Database Value: 'О' <br /> Model Value: 0 <br /> Domain API Value: 'OpeningBalance' |
| Movement | Represents an individual inventory movement within the reporting period.. Stored as 'М'. <br /> Database Value: 'М' <br /> Model Value: 1 <br /> Domain API Value: 'Movement' |

Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### RunningBalanceAdjustedBaseCost

The inventory cost for the inventory reporting key immediately after the current movement, expressed in the base currency of the enterprise company. For opening balance records, contains the opening inventory cost. This measure is not additive.`Required`

Type: **decimal (18, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### RunningBalanceAdjustedProductCost

The inventory cost for the inventory reporting key immediately after the current movement, expressed in the costing currency of the product. For opening balance records, contains the opening inventory cost. This measure is not additive.`Required`

Type: **decimal (18, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### RunningBalanceAdjustedStoreCost

The inventory cost for the inventory reporting key immediately after the current movement, expressed in the currency of the store. For opening balance records, contains the opening inventory cost. This measure is not additive.`Required`

Type: **decimal (18, 2)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### RunningBalanceQuantityBase

The inventory quantity for the inventory reporting key immediately after the current movement, expressed in the base measurement unit of the product. For opening balance records, contains the opening inventory quantity. This measure is not additive.`Required`

Type: **decimal (18, 3)**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### ToDate

The last date of the reporting period, inclusive. Must be greater than or equal to From_Date. The closing balance includes all inventory movements through this date.`Required` `Filter(eq)`

Type: **date**  
Category: **System**  
Supported Filters: **Equals**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### TransactionTimestamp

The timestamp of the inventory movement. NULL for opening balance records.`Required` `Filter(ge;le)`

Type: **datetime**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  


## Reference Details

### EnterpriseCompany

Enterprise Company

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

The product for which the inventory movements are shown.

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

### TransactionLine

The store transaction line associated with the inventory movement. NULL for opening balance records.

Type: **[StoreTransactionLines](Logistics.Inventory.StoreTransactionLines.md)**  
Category: **System**  
Inherited From: **Inv_Transaction_Lines_Table.Transaction_Line_Id**  
Supported Filters: **Equals, EqualsIn**  
Default Value: **NewGuid**  
Show in UI: **ShownByDefault**  

### TransactionObj

The store transaction associated with the inventory movement. null for opening balance records. `Required` `Default(New Guid)` `Filter(multi eq)` `Inherited from Inv_Transactions_Table.Transaction_Id`

Type: **[StoreTransactions](Logistics.Inventory.StoreTransactions.md)**  
Category: **System**  
Inherited From: **Inv_Transactions_Table.Transaction_Id**  
Supported Filters: **Equals, EqualsIn**  
Default Value: **NewGuid**  
Show in UI: **ShownByDefault**  


## API

Domain API Entity Set: 
Logistics_Inventory_StockMovementDetails

Domain API Entity Type: 
Logistics_Inventory_StockMovementDetailsEntry

Domain API Query:
<https://testdb.my.erp.net/api/domain/odata/Logistics_Inventory_StockMovementDetails?$top=10>

Domain API Query Builder:
<https://testdb.my.erp.net/api/domain/querybuilder#Logistics_Inventory_StockMovementDetails?$top=10>

