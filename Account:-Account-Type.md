**Description**

> Show different icons depending on the Type of Account

**Fields**

| Fields | Value | Description |
|-----------|-----------|--------------------------|
|Label|`Account Type`
|Indicator Item Name|`Account_Type`
|Active|`True`
|sObject|`Account`
|Field|`Account Type`|
|Description|`Shows Icons for Customer and Partner`


**Extensions**

| Fields | Value | Description |
|-----------|-----------|--------------------------|
|Label|`Account Type Customer`|
|Indicator Item Extension Name|`Account_Type_Customer`
|Active|`True`
|Indicator Item|`Account Type`
|Priority|`1`
|Contains Text|`Customer`
|Description|`The Account Type is Customer`
|Hover Text|`This is a Customer`
|Icon Value|`standard:buyer_account`

| Fields | Value | Description |
|-----------|-----------|--------------------------|
|Label|`Account Type Partner`|
|Indicator Item Extension Name|`Account_Type_Partner`
|Active|`True`
|Indicator Item|`Account Type`
|Priority|`2`
|Contains Text|`Partner`
|Description|`The Account Type is Partner`
|Hover Text|`This is a Partner`
|Icon Value|`standard:partner_fund_request`

**Screenshots**

![image](https://user-images.githubusercontent.com/2966583/199822064-08c9d9e5-5cd5-4bfe-9def-4c20b740273a.png)
![image](https://user-images.githubusercontent.com/2966583/199822088-3ff61af4-c8cc-4993-9600-fe80413167cd.png)

**Links**

In Bundles:
* [[Account: Account Default]]

**Contributed By** @JodieM

