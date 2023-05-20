## Description
> Use this Bundle on an NPSP Organization Page to show details about the funding status of the Organization. 

![image](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/assets/2966583/2efb0383-86f5-40c0-a5da-6cdce548e5c5)


## Fields

| Fields | Value 
|-----------|-----------|
|Label|`NPSP Organization Info`
|Indicator Bundle Name|`NPSP_Organization_Info`
|Active|`true`
|sObject|`Account`
|Card Title|`Organization Funding Details`
|Card Icon|`standard:account`
|Card Text|`Funding Details`
|Description|`Holds key details about the Organization`

## CMDT Code
```sfdx force:cmdt:record:create --typename Indicator_Bundle__mdt --recordname NPSP_Organization_Info --label "NPSP Organization Info" sObject__c=Account Active__c=TRUE Card_Title__c="Organization Funding Details" Card_Icon__c=standard:account Card_Text__c="Funding Details" Description__c="Holds key details about the Organization"```

## Indicator Items
1. Links to Indicator Items

## Contributed By
Jenn Carniero, [jenncarneiro](https://github.com/jenncarneiro)
































































