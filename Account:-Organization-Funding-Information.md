## Description

> Use this bundle to appear on Organization Account page to show users key donor information for the Organization.
Intended to be used with NPSP (Non Profit Success Pack)


![image](https://user-images.githubusercontent.com/71383648/228943076-a85cb37d-0883-4147-bd9c-edf417342d4c.png)

See a [video of this Recipe in action](https://www.loom.com/share/b400497c454c447e81c89d98b63d86e8?sid=a61b0786-70bf-4833-a871-2a87959ac8f9)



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

```sf cmdt generate record --type-name Indicator_Bundle__mdt --record-name NPSP_Organization_Info --label "NPSP Organization Info" sObject__c=Account Active__c=TRUE Card_Title__c="Organization Funding Details" Card_Icon__c=standard:account Card_Text__c="Funding Details" Description__c="Holds key details about the Organization"```

```sf cmdt generate record --type-name Indicator_Bundle_Item__mdt --record-name NPSP_Organization_Info_GIving_Level_TY --label "NPSP Organization Info GIving Level TY" Indicator_Bundle__c="NPSP_Organization_Info" Indicator_Item__c="Organization_GIving_Level" Order__c=1```

```sf cmdt generate record --type-name Indicator_Bundle_Item__mdt --record-name NPSP_Organization_Info_Grant_Making --label "NPSP Organization Info Grant Making" Indicator_Bundle__c="NPSP_Organization_Info" Indicator_Item__c="Grant_Making_Organization" Order__c=2```

```sf cmdt generate record --type-name Indicator_Bundle_Item__mdt --record-name NPSP_Organization_Info_Matching --label "NPSP Organization Info Matching" Indicator_Bundle__c="NPSP_Organization_Info" Indicator_Item__c="Matching_Organization" Order__c=3```

## Indicator Items

1. [Organization Giving Level](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/wiki/Account:-Organization-Giving-Level)
2. [Grant-Making Organization](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/wiki/Account:-Grant-Making-Organization)
3. [Matching Gift Organization](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/wiki/Account:-Matching-Gift-Organization)

## Contributed By
Jenn Carniero, [jenncarneiro](https://github.com/jenncarneiro)