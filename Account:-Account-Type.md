## Description
> Show different icons depending on the Type of Account

## Fields

| Fields | Value | Description |
|-----------|-----------|--------------------------|
|Label|`Account Type`
|Indicator Item Name|`Account_Type`
|Active|`True`
|sObject|`Account`
|Field|`Type`|
|Advanced Field
|Description|`Shows Icons for Customer and Reseller`



## Extensions

| Fields | Value | Description |
|-----------|-----------|--------------------------|
|Field Name|`Value`|Notes|

## Preparation
Details of any formula fields needed for this Indicator. 

**IsActive**
```OR(ISPICKVAL(Status,"Active"),ISPICVAL(Status,"Expiring"))```

_Hint Create a DLRS Recipe or link to a DLRS recipe if using a DLRS rollup. OR just note something like ```Rollup Count of Case.ID to Contact.NumCases__c```_

## CMDT Code
Link to the CMDT Code in the Repo

## Contributed By
Name, Link

