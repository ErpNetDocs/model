---
uid: Systems.Security.UserCredentials
---
# Systems.Security.UserCredentials


Stores credentials registered for authenticating users. Each record represents an individual credential, such as a passkey (WebAuthn), a TOTP enrollment or a recovery code. A user can have multiple credentials of the same or different types.

## General
Namespace: [Systems.Security](Systems.Security.md)  
Repository: Systems.Security.UserCredentials  
Base Table: Sec_User_Credentials  
Introduced In Version: 27.1.2.32  
API access:  ReadWrite  

## Visualization
Display Format: {Name}  
Search Members: Name  
Name Member: Name  
Category:  SystemData  
Show in UI:  CannotBeShown  

## Track Changes  
Min level:  1 - Track last changes only  
Max level:  4 - Track object attribute and blob changes  

## Aggregate
An [aggregate](https://docs.erp.net/tech/advanced/concepts/aggregates.html) is a cluster of domain objects that can be treated as a single unit.  

Aggregate Parent:  
[Systems.Security.Users](Systems.Security.Users.md)  
Aggregate Root:  
[Systems.Security.Users](Systems.Security.Users.md)  

## Attributes

| Name | Type | Description |
| ---- | ---- | --- |
| [Active](Systems.Security.UserCredentials.md#active) | boolean | Indicates whether the credential can be used for authentication. Recovery codes are automatically deactivated upon successful use.`Required` `Default(true)` `Filter(eq)` `ReadOnly` |
| [CreationTimeUtc](Systems.Security.UserCredentials.md#creationtimeutc) | datetime | The date and time (in UTC) when the credential was created.`Required` `Default(NowUtc)` `Filter(ge;le)` `ReadOnly` |
| [CredentialType](Systems.Security.UserCredentials.md#credentialtype) | [CredentialType](Systems.Security.UserCredentials.md#credentialtype) | Specifies the type of credential and determines how its data is stored and used for authentication.`Required` `Filter(multi eq)` `ORD` `ReadOnly` |
| [LastUsedTimeUtc](Systems.Security.UserCredentials.md#lastusedtimeutc) | datetime __nullable__ | The date and time (in UTC) when the credential was last successfully used for authentication. Empty if the credential has never been used.`Filter(ge;le)` `ReadOnly` |
| [Name](Systems.Security.UserCredentials.md#name) | string (100) __nullable__ | A descriptive name assigned by the user to distinguish between registered credentials, e.g. "Personal iPhone" or "Office YubiKey".`Filter(eq;like)` |

## References

| Name | Type | Description |
| ---- | ---- | --- |
| [User](Systems.Security.UserCredentials.md#user) | [Users](Systems.Security.Users.md) | The user who owns the credential. |


## System Attributes

| Name | Type | Description |
| ---- | ---- | --- |
| [Id](Systems.Security.UserCredentials.md#id) | guid |  |
| [ObjectVersion](Systems.Security.UserCredentials.md#objectversion) | int32 | The latest version of the extensible data object for the aggregate root for the time the object is loaded from the database. Can be used for optimistic locking. |
| [DisplayText](Systems.Security.UserCredentials.md#displaytext) | string | Uses the repository DisplayTextFormat to build the display text from the attributes and references of current object. |


## Attribute Details

### Active

Indicates whether the credential can be used for authentication. Recovery codes are automatically deactivated upon successful use.`Required` `Default(true)` `Filter(eq)` `ReadOnly`

Type: **boolean**  
Category: **System**  
Supported Filters: **Equals**  
Supports Order By: **False**  
Default Value: **True**  
Show in UI: **ShownByDefault**  

### CreationTimeUtc

The date and time (in UTC) when the credential was created.`Required` `Default(NowUtc)` `Filter(ge;le)` `ReadOnly`

Type: **datetime**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Default Value: **CurrentDateTimeUtc**  
Show in UI: **ShownByDefault**  

### CredentialType

Specifies the type of credential and determines how its data is stored and used for authentication.`Required` `Filter(multi eq)` `ORD` `ReadOnly`

Type: **[CredentialType](Systems.Security.UserCredentials.md#credentialtype)**  
Indexed: **True**  
Category: **System**  
Allowed values for the `CredentialType`(Systems.Security.UserCredentials.md#credentialtype) data attribute  
Allowed Values (Systems.Security.UserCredentialsRepository.CredentialType Enum Members)  

| Value | Description |
| ---- | --- |
| Passkey | Passkey (WebAuthn). Stored as 'PKY'. <br /> Database Value: 'PKY' <br /> Model Value: 0 <br /> Domain API Value: 'Passkey' |
| TOTP | Authenticator App (TOTP). Stored as 'TOT'. <br /> Database Value: 'TOT' <br /> Model Value: 1 <br /> Domain API Value: 'TOTP' |
| RecoveryCode | RecoveryCode value. Stored as 'REC'. <br /> Database Value: 'REC' <br /> Model Value: 2 <br /> Domain API Value: 'RecoveryCode' |

Supported Filters: **Equals, EqualsIn**  
Supports Order By: **True**  
Show in UI: **ShownByDefault**  

### LastUsedTimeUtc

The date and time (in UTC) when the credential was last successfully used for authentication. Empty if the credential has never been used.`Filter(ge;le)` `ReadOnly`

Type: **datetime __nullable__**  
Category: **System**  
Supported Filters: **GreaterThanOrLessThan**  
Supports Order By: **False**  
Show in UI: **ShownByDefault**  

### Name

A descriptive name assigned by the user to distinguish between registered credentials, e.g. "Personal iPhone" or "Office YubiKey".`Filter(eq;like)`

Type: **string (100) __nullable__**  
Category: **System**  
Supported Filters: **Equals, Like**  
Supports Order By: **False**  
Maximum Length: **100**  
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

### User

The user who owns the credential.

Type: **[Users](Systems.Security.Users.md)**  
Indexed: **True**  
Category: **System**  
Supported Filters: **Equals, EqualsIn**  
[Filterable Reference](https://docs.erp.net/dev/domain-api/filterable-references.html): **True**  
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

[!list limit=1000 erp.entity=Systems.Security.UserCredentials erp.type=business-rule default-text="None"]

## Front-End Business Rules

[!list limit=1000 erp.entity=Systems.Security.UserCredentials erp.type=front-end-business-rule default-text="None"]

## API

Domain API Entity Set: 
Systems_Security_UserCredentials

Domain API Entity Type: 
Systems_Security_UserCredential

Domain API Query:
<https://testdb.my.erp.net/api/domain/odata/Systems_Security_UserCredentials?$top=10>

Domain API Query Builder:
<https://testdb.my.erp.net/api/domain/querybuilder#Systems_Security_UserCredentials?$top=10>

