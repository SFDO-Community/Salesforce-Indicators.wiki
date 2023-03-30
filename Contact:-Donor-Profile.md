
### Description

Use this bundle when using NPSP to appear on the Contact Page to show users some key donation information

### Fields

| Fields | Value | 
|-----------|-----------|
|Label|`Contact Donor Profile`|
|Indicator Bundle Name|`Contact_Donor_Profile`
|Active|`true`
|sObject|`Contact`
|Card Title|`Donor Profile`
|Card Icon|`action:action:new_opportunity`
|Card Text|`Details of this contact's donation history`
|Description|`A Bundle to show on a Contact when using NPSP to show key donation information`


### Code

```sfdx force:cmdt:record:create --typename Indicator_Bundle__mdt --recordname Contact_Donor_Profile --label "Contact Donor Profile" sObject__c=Contact   Active__c=TRUE Card_Title__c="Donor Profile" Card_Icon__c="action:action:new_opportunity" Card_Text__c="Details of this contact's donation history" Description__c="A Bundle to show on a Contact when using NPSP to show key donation information"```


### Screenshots
![Contact Donor Profile](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/commit/2dd143ac737be58272de51ee93daf24d6e063cc3#diff-4191f164576c0ed74b18f96cf56a79206fe6f7866c61c200d92ab6482e50bcbc)

### Indicator Items
* [[Contact: Household Total Gifts]]
