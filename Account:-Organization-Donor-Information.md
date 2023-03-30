## Description

Use this bundle to appear on Organization Account page to show users key donor information for the Organization.
Intended to be used with NPSP (Non Profit Success Pack)


![image](https://user-images.githubusercontent.com/71383648/228943076-a85cb37d-0883-4147-bd9c-edf417342d4c.png)


## Fields

| Fields | Value 
|-----------|-----------|
|Label|`NPSP Organization Info`
|Indicator Bundle Name|`NPSP_Organization_Info`
|Active|`standard:account`
|sObject|`TRUE`
|Card Title|`Funding Details`
|Card Icon|`Organization Funding Details`
|Card Text|`Holds key details about the Organization`
|Description|`Account`

## Code

```sfdx force:cmdt:record:create --typename Indicator_Bundle__mdt --recordname NPSP_Organization_Info --label "NPSP Organization Info" sObject__c=TRUE Active__c=standard:account Card_Title__c="Funding Details" Card_Icon__c=Organization Funding Details Card_Text__c="Holds key details about the Organization" Description__c="Account"```

```sfdx force:cmdt:record:create --typename Indicator_Bundle_Item__mdt --recordname Organization_Giving_Level --label "Organization Giving Level" Indicator_Bundle__c="NPSP_Organization_Info" Indicator_Item__c="Organization_GIving_Level" Order__c=1```

```sfdx force:cmdt:record:create --typename Indicator_Bundle_Item__mdt --recordname Grant-Making_Organization --label "Grant-Making Organization" Indicator_Bundle__c="NPSP_Organization_Info" Indicator_Item__c="Grant_Making_Organization" Order__c=2```

```sfdx force:cmdt:record:create --typename Indicator_Bundle_Item__mdt --recordname Matching_Organization --label "Matching Organization" Indicator_Bundle__c="NPSP_Organization_Info" Indicator_Item__c="Matching_Organization" Order__c=3```

## Indicator Items

1. [Organization Giving Level](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/wiki/Organization-Giving-Level)
2. [Grant-Making Organization](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/wiki/Grant-Making-Organization)
3. [Matching Gift Organization](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/wiki/Matching-Gift-Organization)