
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
<img width="305" alt="image" src="https://user-images.githubusercontent.com/122455058/228901815-26d83a05-677a-4a69-9d8a-20e27c68e69c.png">


### Indicator Items
* [[Contact: Household Total Gifts]]
* [[Contact: Total Gifts]]
* [[Contact: Donation Recency]]
* [[Contact: Donation Frequency]]
* [[Contact: Regular Donor Status]]
* [[Contact: Membership Status]]