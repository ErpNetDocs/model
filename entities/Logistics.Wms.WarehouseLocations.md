---
uid: Logistics.Wms.WarehouseLocations
---
# Logistics.Wms.WarehouseLocations


One physical location within a warehouse. Locations are the leaf elements of the rack structure of the warehouse.

## General
Namespace: [Logistics.Wms](Logistics.Wms.md)  
Repository: Logistics.Wms.WarehouseLocations  
Base Table: Wms_Warehouse_Locations  
Introduced In Version: 20.1  
API access:  ReadWrite  

## Visualization
Display Format: {LocationAddress}  
Search Members: Warehouse.Name  
Name Member: Warehouse.Name  
Category:  Definitions  
Show in UI:  ShownByDefault  

## Track Changes  
Min level:  1 - Track last changes only  
Max level:  4 - Track object attribute and blob changes  

## Aggregate
An [aggregate](https://docs.erp.net/tech/advanced/concepts/aggregates.html) is a cluster of domain objects that can be treated as a single unit.  

Aggregate Parent:  
[Logistics.Wms.Warehouses](Logistics.Wms.Warehouses.md)  
Aggregate Root:  
[Logistics.Wms.Warehouses](Logistics.Wms.Warehouses.md)  

## Attributes

| Name | Type | Description |
| ---- | ---- | --- |
| [LocationAddress](Logistics.Wms.WarehouseLocations.md#locationaddress) | string (32) | The address of the location. Should be unique within the warehouse.`Required` `Filter(eq;like)` |
| [LocationKind](Logistics.Wms.WarehouseLocations.md#locationkind) | [LocationKind](Logistics.Wms.WarehouseLocations.md#locationkind) __nullable__ | Specifies the functional kind of the warehouse location. The value can be used to determine how the location is handled within warehouse processes and operations.`Filter(multi eq)` `Introduced in version 27.1.1.70` |
| [Notes](Logistics.Wms.WarehouseLocations.md#notes) | string (max) __nullable__ | Notes for this WarehouseLocation. |

## References

| Name | Type | Description |
| ---- | ---- | --- |
| [EnterpriseCompany](Logistics.Wms.WarehouseLocations.md#enterprisecompany) | [EnterpriseCompanies](General.EnterpriseCompanies.md) (nullable) | Specifies the enterprise company associated with the warehouse location. Used when a single Managed Warehouse holds inventory for multiple enterprise companies, including for allocating counted quantities and reconciliation results to the appropriate company. |
| [RelatedDocument](Logistics.Wms.WarehouseLocations.md#relateddocument) | [Documents](General.Documents.Documents.md) (nullable) | Specifies the document for which the current contents of the warehouse location are being collected or temporarily held. The value is populated during warehouse order execution using the related source or parent document associated with the operation. |
| [RelatedParty](Logistics.Wms.WarehouseLocations.md#relatedparty) | [Parties](General.Contacts.Parties.md) (nullable) | Specifies the party associated with the current contents of the warehouse location. The value is populated during warehouse order execution based on the party related to the processed document. |
| [Store](Logistics.Wms.WarehouseLocations.md#store) | [Stores](Logistics.Inventory.Stores.md) (nullable) | Specifies the accounting store associated with the warehouse location. Used when a single Managed Warehouse serves multiple accounting stores, including for allocating counted quantities and reconciliation results to the appropriate store. |
| [Warehouse](Logistics.Wms.WarehouseLocations.md#warehouse) | [Warehouses](Logistics.Wms.Warehouses.md) | The warehouse containing the location. |
| [WarehouseZone](Logistics.Wms.WarehouseLocations.md#warehousezone) | [WarehouseZones](Logistics.Wms.WarehouseZones.md) | The zone, which contains the location. |


## System Attributes

| Name | Type | Description |
| ---- | ---- | --- |
| [Id](Logistics.Wms.WarehouseLocations.md#id) | guid |  |
| [ObjectVersion](Logistics.Wms.WarehouseLocations.md#objectversion) | int32 | The latest version of the extensible data object for the aggregate root for the time the object is loaded from the database. Can be used for optimistic locking. |
| [DisplayText](Logistics.Wms.WarehouseLocations.md#displaytext) | string | Uses the repository DisplayTextFormat to build the display text from the attributes and references of current object. |


## Attribute Details

### LocationAddress

The address of the location. Should be unique within the warehouse.`Required` `Filter(eq;like)`

Type: **string (32)**  
Category: **System**  
Supported Filters: **Equals, Like**  
Supports Order By: **False**  
Maximum Length: **32**  
Show in UI: **ShownByDefault**  

### LocationKind

Specifies the functional kind of the warehouse location. The value can be used to determine how the location is handled within warehouse processes and operations.`Filter(multi eq)` `Introduced in version 27.1.1.70`

Type: **[LocationKind](Logistics.Wms.WarehouseLocations.md#locationkind) __nullable__**  
Category: **System**  
Allowed values for the `LocationKind`(Logistics.Wms.WarehouseLocations.md#locationkind) data attribute  
Allowed Values (Logistics.Wms.WarehouseLocationsRepository.LocationKind Enum Members)  

| Value | Description |
| ---- | --- |
| MovableContainer | A warehouse location that represents a movable container. Its parent zone can be changed, and the availability in the location moves together with the container.. Stored as 'MovableContainer'. <br /> Database Value: 'MovableContainer' <br /> Model Value: 0 <br /> Domain API Value: 'MovableContainer' |
| Other | A warehouse location that does not use any of the specifically defined location kinds.. Stored as 'Other'. <br /> Database Value: 'Other' <br /> Model Value: 1 <br /> Domain API Value: 'Other' |
| AttachedContainer | A warehouse location representing a container that is fixed to a cart, forklift, or other mobile warehouse equipment and is used as one of its storage positions.. Stored as 'AttachedContainer'. <br /> Database Value: 'AttachedContainer' <br /> Model Value: 2 <br /> Domain API Value: 'AttachedContainer' |

Supported Filters: **Equals, EqualsIn**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### Notes

Notes for this WarehouseLocation.

Type: **string (max) __nullable__**  
Category: **System**  
Supported Filters: **NotFilterable**  
Supports Order By: **False**  
Maximum Length: **2147483647**  
Show in UI: **ShownByDefault**  

### Id

Type: **guid**  
Indexed: **True**  
Category: **System**  
Supported Filters: **Equals, GreaterThanOrLessThan, EqualsIn**  
Default Value: **NewGuid**  
Show in UI: **HiddenByDefault**  

### ObjectVersion

The latest version of the extensible data object for the aggregate root for the time the object is loaded from the database. Can be used for optimistic locking.

Type: **int32**  
Category: **Extensible Data Object**  
Supported Filters: **NotFilterable**  
Supports Order By: ****  
Show in UI: **HiddenByDefault**  

### DisplayText

Uses the repository DisplayTextFormat to build the display text from the attributes and references of current object.

Type: **string**  
Category: **Calculated Attributes**  
Supported Filters: **NotFilterable**  
Supports Order By: ****  
Show in UI: **HiddenByDefault**  


## Reference Details

### EnterpriseCompany

Specifies the enterprise company associated with the warehouse location. Used when a single Managed Warehouse holds inventory for multiple enterprise companies, including for allocating counted quantities and reconciliation results to the appropriate company.

Type: **[EnterpriseCompanies](General.EnterpriseCompanies.md) (nullable)**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
Show in UI: **ShownByDefault**  

### RelatedDocument

Specifies the document for which the current contents of the warehouse location are being collected or temporarily held. The value is populated during warehouse order execution using the related source or parent document associated with the operation.

Type: **[Documents](General.Documents.Documents.md) (nullable)**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
Show in UI: **ShownByDefault**  

### RelatedParty

Specifies the party associated with the current contents of the warehouse location. The value is populated during warehouse order execution based on the party related to the processed document.

Type: **[Parties](General.Contacts.Parties.md) (nullable)**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
Show in UI: **ShownByDefault**  

### Store

Specifies the accounting store associated with the warehouse location. Used when a single Managed Warehouse serves multiple accounting stores, including for allocating counted quantities and reconciliation results to the appropriate store.

Type: **[Stores](Logistics.Inventory.Stores.md) (nullable)**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
Show in UI: **ShownByDefault**  

### Warehouse

The warehouse containing the location.

Type: **[Warehouses](Logistics.Wms.Warehouses.md)**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
[Filterable Reference](https://docs.erp.net/dev/domain-api/filterable-references.html): **True**  
Show in UI: **ShownByDefault**  

### WarehouseZone

The zone, which contains the location.

Type: **[WarehouseZones](Logistics.Wms.WarehouseZones.md)**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
Show in UI: **ShownByDefault**  


## API Methods

Methods that can be invoked in public APIs.

### CreateCopy

Duplicates the object and its child objects belonging to the same aggregate.              The duplicated objects are not saved to the data source but remain in the same transaction as the original object.  
Return Type: **EntityObject**  
Declaring Type: **EntityObject**  
Domain API Request: **POST**  

### CreateNotification

Create a notification immediately in a separate transaction, and send a real-time event to the user.  
Return Type: **void**  
Declaring Type: **EntityObject**  
Domain API Request: **POST**  

**Parameters**  
  * **user**  
    The user.  
    Type: [Users](Systems.Security.Users.md)  

  * **notificationClass**  
    The notification class.  
    Type: string  

  * **subject**  
    The notification subject.  
    Type: string  

  * **priority**  
    The notification priority.  
    Type: Systems.Core.NotificationsRepository.Priority  
    Allowed values for the `Priority`(Systems.Core.Notifications.md#priority) data attribute  
    Allowed Values (Systems.Core.NotificationsRepository.Priority Enum Members)  

    | Value | Description |
    | ---- | --- |
    | Background | Background value. Stored as 1. <br /> Model Value: 1 <br /> Domain API Value: 'Background' |
    | Low | Low value. Stored as 2. <br /> Model Value: 2 <br /> Domain API Value: 'Low' |
    | Normal | Normal value. Stored as 3. <br /> Model Value: 3 <br /> Domain API Value: 'Normal' |
    | High | High value. Stored as 4. <br /> Model Value: 4 <br /> Domain API Value: 'High' |
    | Urgent | Urgent value. Stored as 5. <br /> Model Value: 5 <br /> Domain API Value: 'Urgent' |

    Optional: True  
    Default Value: Normal  


### GetAllowedCustomPropertyValues

Gets the allowed values for the specified custom property for this entity object.              If supported the result is ordered by property value. Some property value sources do not support ordering - in that case the result is not ordered.  
Return Type: **Collection Of [CustomPropertyValue](../data-types.md#systems.bpm.custompropertyvalue)**  
Declaring Type: **EntityObject**  
Domain API Request: **GET**  

**Parameters**  
  * **customPropertyCode**  
    The code of the custom property  
    Type: string  

  * **search**  
    The search text - searches by value or description. Can contain wildcard character %.  
    Type: string  
    Optional: True  
    Default Value: null  

  * **exactMatch**  
    If true the search text should be equal to the property value  
    Type: boolean  
    Optional: True  
    Default Value: False  

  * **orderByDescription**  
    If true the result is ordered by Description instead of Value. Note that ordering is not always possible.  
    Type: boolean  
    Optional: True  
    Default Value: False  

  * **top**  
    The top clause - default is 10  
    Type: int32  
    Optional: True  
    Default Value: 10  

  * **skip**  
    The skip clause - default is 0  
    Type: int32  
    Optional: True  
    Default Value: 0  


### GetOrCreateExtensibleDataObject

Gets an existing extensible data object associated with the specified entity, or creates a new one if none exists. The newly created extensible data object is immediately commited to the database.  
Return Type: **[ExtensibleDataObjects](Systems.Core.ExtensibleDataObjects.md)**  
Declaring Type: **EntityObject**  
Domain API Request: **GET**  

### GetPropertyAllowedValues

Gets the allowed values for the specified property for this entity object.  
Return Type: **Collection Of ErpNet.Model.OData.ValueTextPair**  
Declaring Type: **EntityObject**  
Domain API Request: **GET**  

**Parameters**  
  * **propertyName**  
    The name of the attribute or reference  
    Type: string  

  * **search**  
    The search text - searches by display text. Can contain wildcard character %.  
    Type: string  
    Optional: True  
    Default Value: null  

  * **top**  
    The top clause - default is 10  
    Type: int32  
    Optional: True  
    Default Value: 10  

  * **skip**  
    The skip clause - default is 0  
    Type: int32  
    Optional: True  
    Default Value: 0  



## Business Rules

[!list limit=1000 erp.entity=Logistics.Wms.WarehouseLocations erp.type=business-rule default-text="None"]

## Front-End Business Rules

[!list limit=1000 erp.entity=Logistics.Wms.WarehouseLocations erp.type=front-end-business-rule default-text="None"]

## API

Domain API Entity Set: 
Logistics_Wms_WarehouseLocations

Domain API Entity Type: 
Logistics_Wms_WarehouseLocation

Domain API Query:
<https://testdb.my.erp.net/api/domain/odata/Logistics_Wms_WarehouseLocations?$top=10>

Domain API Query Builder:
<https://testdb.my.erp.net/api/domain/querybuilder#Logistics_Wms_WarehouseLocations?$top=10>

