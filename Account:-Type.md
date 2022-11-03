# Indicator Items
_Page Heading_ Object: Name - Indicator Name Name eg Account: Account Rating

## Description
> Details of what this Indicator Item does

## Fields

| Fields | Value | Description |
|-----------|-----------|--------------------------|
|Field Name|`Value`|Notes|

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

