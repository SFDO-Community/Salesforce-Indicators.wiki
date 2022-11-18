**Description**
> Use this bundle as a default bundle to appear on the Account Page to show users some key details about the Account

**Fields**

| Fields | Value | Description |
|-----------|-----------|--------------------------|
|Label|`Account Default`|
|Indicator Bundle Name|`Account_Default`
|Active|`true`
|sObject|`Account`
|Card Title|`Account Default`
|Card Icon|`standard:account`
|Card Text|`Key Details about this Account`
|Description|`A Bundle to show as default on an Account to show Key Indicators`

**Code**

```sfdx force:cmdt:record:create --typename Indicator_Bundle__mdt --recordname Account_Default --label "Account Default" sObject__c=Account   Active__c=TRUE Card_Title__c="Account Default" Card_Icon__c=standard:account Card_Text__c="Key Details about this Account" Description__c="A Bundle to show as default on an Account to show Key Indicators"```


**Indicator Items**

1. [[Account: Account Type]]
1. [[Account: Account Industry]]