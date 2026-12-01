---
erp.type: business-rule
erp.entity: Logistics.Wms.WarehouseOrders
---
# R102129 WarehouseOrder - Line Zone Warehouse

| Name | Value |
| ---- | ----- |
| Code | R102129 |
| Entity | Logistics.Wms.WarehouseOrders |
| Name | LineZoneWarehouse |
| Attribute | Warehouse, Line.WarehouseZone |
| Layer | Back-End |
| Events | Planning |
| Priority | Normal |
| Modify | NO |
| Applicable Legislations | ALL // no condition needed |
| Action | Validate for all lines that: <br/> If WarehouseZone != null, then WarehouseZone.Warehouse == WarehouseOrder.Warehouse |
| Description | When document state is changed to Planned, the rules validates that the lines does not contain Warehouse Zones from another Warehouse. |
| Message | The Warehouse Zone field in line number "{LineNo}" in document "{DocumentText}" contains an invalid value. <br> Warehouse zone "{Line.WarehouseZone}" is from warehouse " Line.WarehouseZone.Warehouse}" and the warehouse of the current document is "{Warehouse}". <br> Please make sure that the selected zone is from the same warehouse. |
| Introduced In Version | Introduced: 27.1<br/>Updated: - |
| Revocable | NO |

* For more information about the Business Rules Documentation Template and a short explanation of each column, see topic [System Business Rules](../templates/template-description-system-business-rules.md).