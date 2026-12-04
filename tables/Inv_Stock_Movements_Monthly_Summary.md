# View Inv_Stock_Movements_Monthly_Summary


## Entity

Entity: [Logistics.Inventory.StockMovementsMonthlySummary](~/entities/Logistics.Inventory.StockMovementsMonthlySummary.md)

Provides a monthly summary of inventory movements and balances, grouped by enterprise company, store, product, product variant and lot, without distinguishing serial numbers and store bins. Includes receipt and issue quantities and original costs, as well as cumulative opening and closing balances for each month. . Entity: Inv_Stock_Movements_Monthly_Summary (Introduced in version 27.1.2.18)

## Summary

| Name | Type | Description |
| - | - | --- |
|[Closing_Balance_Base_Cost](#closing_balance_base_cost)|`decimal(38, 2)` |The original inventory cost at the end of the month, expressed in the base currency of the enterprise company. Calculated as the opening base cost plus the receipt base cost minus the issue base cost. Does not include subsequent cost corrections.|
|[Closing_Balance_Quantity_Base](#closing_balance_quantity_base)|`decimal(38, 3)` |The inventory balance at the end of the month, after all movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.|
|[Closing_Issue_Base_Cost](#closing_issue_base_cost)|`decimal(38, 2)` |The closing total original cost of issues, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.|
|[Closing_Issue_Product_Cost](#closing_issue_product_cost)|`decimal(38, 2)` |The closing total original cost of issues, expressed in the costing currency of the product. Excludes subsequent cost corrections.|
|[Closing_Issue_Quantity_Base](#closing_issue_quantity_base)|`decimal(38, 3)` |The closing total quantity issued, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.|
|[Closing_Issue_Store_Cost](#closing_issue_store_cost)|`decimal(38, 2)` |The closing total original cost of issues, expressed in the currency of the store. Excludes subsequent cost corrections.|
|[Closing_Receipt_Base_Cost](#closing_receipt_base_cost)|`decimal(38, 2)` |The closing total original cost of receipts, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.|
|[Closing_Receipt_Product_Cost](#closing_receipt_product_cost)|`decimal(38, 2)` |The closing total original cost of receipts, expressed in the costing currency of the product. Excludes subsequent cost corrections.|
|[Closing_Receipt_Quantity_Base](#closing_receipt_quantity_base)|`decimal(38, 3)` |The closing total quantity received, expressed in the base measurement unit of the product.|
|[Closing_Receipt_Store_Cost](#closing_receipt_store_cost)|`decimal(38, 2)` |The closing total original cost of receipts, expressed in the currency of the store. Excludes subsequent cost corrections.|
|[Enterprise_Company_Id](#enterprise_company_id)|`uniqueidentifier` |The enterprise company to which the inventory movements belong.|
|[From_Date](#from_date)|`date` |The first date of the reporting period, inclusive. Must be the first day of a calendar month. The opening balance includes all inventory movements preceding this date.|
|[Issue_Base_Cost](#issue_base_cost)|`decimal(38, 2)` |The total original cost of issues during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.|
|[Issue_Product_Cost](#issue_product_cost)|`decimal(38, 2)` |The total original cost of issues during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.|
|[Issue_Quantity_Base](#issue_quantity_base)|`decimal(38, 3)` |The total quantity issued during the month, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.|
|[Issue_Store_Cost](#issue_store_cost)|`decimal(38, 2)` |The total original cost of issues during the month, expressed in the currency of the store. Excludes subsequent cost corrections.|
|[Lot_Id](#lot_id)|`uniqueidentifier` |The lot of the product. NULL when no lot is specified.|
|[Opening_Balance_Base_Cost](#opening_balance_base_cost)|`decimal(38, 2)` |The original inventory cost at the beginning of the month, expressed in the base currency of the enterprise company. Does not include subsequent cost corrections.|
|[Opening_Balance_Quantity_Base](#opening_balance_quantity_base)|`decimal(38, 3)` |The inventory balance at the beginning of the month, before any movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.|
|[Opening_Issue_Base_Cost](#opening_issue_base_cost)|`decimal(38, 2)` |The opening total original cost of issues, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.|
|[Opening_Issue_Product_Cost](#opening_issue_product_cost)|`decimal(38, 2)` |The opening total original cost of issues, expressed in the costing currency of the product. Excludes subsequent cost corrections.|
|[Opening_Issue_Quantity_Base](#opening_issue_quantity_base)|`decimal(38, 3)` |The opening total quantity issued, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.|
|[Opening_Issue_Store_Cost](#opening_issue_store_cost)|`decimal(38, 2)` |The opening total original cost of issues, expressed in the currency of the store. Excludes subsequent cost corrections.|
|[Opening_Receipt_Base_Cost](#opening_receipt_base_cost)|`decimal(38, 2)` |The opening total original cost of receipts, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.|
|[Opening_Receipt_Product_Cost](#opening_receipt_product_cost)|`decimal(38, 2)` |The opening total original cost of receipts, expressed in the costing currency of the product. Excludes subsequent cost corrections.|
|[Opening_Receipt_Quantity_Base](#opening_receipt_quantity_base)|`decimal(38, 3)` |The opening total quantity received, expressed in the base measurement unit of the product.|
|[Opening_Receipt_Store_Cost](#opening_receipt_store_cost)|`decimal(38, 2)` |The opening total original cost of receipts, expressed in the currency of the store. Excludes subsequent cost corrections.|
|[Product_Id](#product_id)|`uniqueidentifier` |The product for which the inventory movements are aggregated.|
|[Product_Variant_Id](#product_variant_id)|`uniqueidentifier` |The specific variant of the product. NULL when no product variant is specified.|
|[Receipt_Base_Cost](#receipt_base_cost)|`decimal(38, 2)` |The total original cost of receipts during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.|
|[Receipt_Product_Cost](#receipt_product_cost)|`decimal(38, 2)` |The total original cost of receipts during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.|
|[Receipt_Quantity_Base](#receipt_quantity_base)|`decimal(38, 3)` |The total quantity received during the month, expressed in the base measurement unit of the product.|
|[Receipt_Store_Cost](#receipt_store_cost)|`decimal(38, 2)` |The total original cost of receipts during the month, expressed in the currency of the store. Excludes subsequent cost corrections.|
|[Store_Id](#store_id)|`uniqueidentifier` |The store into or out of which the products were moved.|
|[To_Date](#to_date)|`date` |The last date of the reporting period, inclusive. Must be greater than or equal to From_Date. The closing balance includes all inventory movements through this date.|

## Columns

### Closing_Balance_Base_Cost


The original inventory cost at the end of the month, expressed in the base currency of the enterprise company. Calculated as the opening base cost plus the receipt base cost minus the issue base cost. Does not include subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Closing_Balance_Base_Cost - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Closing_Balance_Quantity_Base


The inventory balance at the end of the month, after all movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 3)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Closing_Balance_Quantity_Base - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Closing_Issue_Base_Cost


The closing total original cost of issues, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Closing_Issue_Product_Cost


The closing total original cost of issues, expressed in the costing currency of the product. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Closing_Issue_Quantity_Base


The closing total quantity issued, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 3)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Closing_Issue_Store_Cost


The closing total original cost of issues, expressed in the currency of the store. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Closing_Receipt_Base_Cost


The closing total original cost of receipts, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Closing_Receipt_Product_Cost


The closing total original cost of receipts, expressed in the costing currency of the product. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Closing_Receipt_Quantity_Base


The closing total quantity received, expressed in the base measurement unit of the product.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 3)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Closing_Receipt_Store_Cost


The closing total original cost of receipts, expressed in the currency of the store. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Enterprise_Company_Id


The enterprise company to which the inventory movements belong.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|yes|
|Type|uniqueidentifier|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Enterprise_Company_Id - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|Equals|`NULL`|no|no|

### From_Date


The first date of the reporting period, inclusive. Must be the first day of a calendar month. The opening balance includes all inventory movements preceding this date.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|date|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### From_Date - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|Equals|`NULL`|no|no|

### Issue_Base_Cost


The total original cost of issues during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Issue_Base_Cost - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Issue_Product_Cost


The total original cost of issues during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Issue_Product_Cost - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Issue_Quantity_Base


The total quantity issued during the month, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 3)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Issue_Quantity_Base - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Issue_Store_Cost


The total original cost of issues during the month, expressed in the currency of the store. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Issue_Store_Cost - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Lot_Id


The lot of the product. NULL when no lot is specified.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|yes|
|Type|uniqueidentifier|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Lot_Id - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|Equals|`NULL`|no|no|

### Opening_Balance_Base_Cost


The original inventory cost at the beginning of the month, expressed in the base currency of the enterprise company. Does not include subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Opening_Balance_Base_Cost - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Opening_Balance_Quantity_Base


The inventory balance at the beginning of the month, before any movements within the month, expressed in the base measurement unit of the product. This measure is semi-additive: it can be aggregated across compatible inventory dimensions but not across months.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 3)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Opening_Balance_Quantity_Base - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Opening_Issue_Base_Cost


The opening total original cost of issues, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Opening_Issue_Product_Cost


The opening total original cost of issues, expressed in the costing currency of the product. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Opening_Issue_Quantity_Base


The opening total quantity issued, expressed in the base measurement unit of the product. Ordinary issues are represented as positive values.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 3)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Opening_Issue_Store_Cost


The opening total original cost of issues, expressed in the currency of the store. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Opening_Receipt_Base_Cost


The opening total original cost of receipts, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Opening_Receipt_Product_Cost


The opening total original cost of receipts, expressed in the costing currency of the product. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Opening_Receipt_Quantity_Base


The opening total quantity received, expressed in the base measurement unit of the product.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 3)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Opening_Receipt_Store_Cost


The opening total original cost of receipts, expressed in the currency of the store. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

### Product_Id


The product for which the inventory movements are aggregated.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|yes|
|Type|uniqueidentifier|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Product_Id - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|Equals|`NULL`|no|no|

### Product_Variant_Id


The specific variant of the product. NULL when no product variant is specified.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|yes|
|Type|uniqueidentifier|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Product_Variant_Id - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|Equals|`NULL`|no|no|

### Receipt_Base_Cost


The total original cost of receipts during the month, expressed in the base currency of the enterprise company. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Receipt_Base_Cost - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Receipt_Product_Cost


The total original cost of receipts during the month, expressed in the costing currency of the product. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Receipt_Product_Cost - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Receipt_Quantity_Base


The total quantity received during the month, expressed in the base measurement unit of the product.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 3)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Receipt_Quantity_Base - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Receipt_Store_Cost


The total original cost of receipts during the month, expressed in the currency of the store. Excludes subsequent cost corrections.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|decimal(38, 2)|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Receipt_Store_Cost - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|GreaterThanOrLessThan|None|no|no|

### Store_Id


The store into or out of which the products were moved.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|yes|
|Type|uniqueidentifier|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### Store_Id - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|Equals|`NULL`|no|no|

### To_Date


The last date of the reporting period, inclusive. Must be greater than or equal to From_Date. The closing balance includes all inventory movements through this date.

| Property | Value |
| - | - |
|Auto Complete|no|
|Data Filter|no|
|Default Value|None|
|Enter Stop|yes|
|Ignore for Insert Order|no|
|Is Entity Name|no|
|Max Length|-1|
|Order|2147483647|
|Ownership Reference|no|
|Pasword|no|
|Picture|no|
|Primary Key|no|
|Readonly|no|
|RTF|no|
|Sortable|no|
|Summary Type|None|
|Supports EQUALS_IN|no|
|Type|date|
|UI Memo Editor|no|
|UI Width|Medium|
|User Login|no|
|Visible|yes|

#### To_Date - Supported Filters

| Filter Type | Default | Include Nulls | Hidden by Default |
| - | - | - | - |
|Equals|`NULL`|no|no|


