## Description

> Use this bundle to appear on Organization Account page to show users key donor information for the Organization.
Intended to be used with NPSP (Non Profit Success Pack)


![image](https://user-images.githubusercontent.com/71383648/228943076-a85cb37d-0883-4147-bd9c-edf417342d4c.png)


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

```sf cmdt generate record --type-name Indicator_Bundle_Item__mdt --record-name NPSP_Organization_Info_Organization_GIving_Level_TY --label "NPSP Organization Info Organization GIving Level TY" Indicator_Bundle__c="NPSP Organization Info" Indicator_Item__c="Organization GIving Level TY" Order__c=1```

```sf cmdt generate record --type-name Indicator_Bundle_Item__mdt --record-name NPSP_Organization_Info_Grant-Making_Organization --label "NPSP Organization Info Grant-Making Organization" Indicator_Bundle__c="NPSP Organization Info" Indicator_Item__c="Grant-Making Organization" Order__c=2```

```sf cmdt generate record --type-name Indicator_Bundle_Item__mdt --record-name NPSP_Organization_Info_Matching_Organization --label "NPSP Organization Info Matching Organization" Indicator_Bundle__c="NPSP Organization Info" Indicator_Item__c="Matching Organization" Order__c=3```

## Indicator Items

1. [Organization Giving Level](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/wiki/Account:-Organization-Giving-Level)
2. [Grant-Making Organization](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/wiki/Account:-Grant-Making-Organization)
3. [Matching Gift Organization](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/wiki/Account:-Matching-Gift-Organization)

## Contributed By
Jenn Carniero, [jenncarneiro](https://github.com/jenncarneiro)