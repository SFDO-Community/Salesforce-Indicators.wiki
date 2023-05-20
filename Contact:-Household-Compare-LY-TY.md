## Description
> Compares last year and this year for the Household Donation amount for the Household this Contact is in.

## In Bundle
* [[Contact: Household]]

## Images 

## Fields

| Fields | Value 
|-----------|-----------|
|sObject|`Contact`
|Field|`Compare_LY_TY__c`
|Active|`true`
|Description|`Compares npo02__OppAmountThisYearHH__c, npo02__OppAmountLastYearHH__c`
|Empty Static Text Behavior|`Use Icon Only`
|Show False or Blank|`false`

## Extensions

| Fields | Value | Description |
|-----------|-----------|--------------------------|
|Field Name|`Value`|Notes|

## Preparation
Create Field `Compare_LY_TY__c` on the Contact to return the values
 * Zero-Zero
 * Decrease
 * Increase
 * LYBUNT
 * Same
 * TYNLY
Based on the fields npo02__OppAmountThisYearHH__c and npo02__OppAmountLastYearHH__c

## CMDT Code
```sf cmdt generate record --type-name Indicator_Item__mdt --record-name Contact_HH_Compare_LY_TY --label "Contact HH Compare LY TY" sObject__c=Contact Field__c=Compare_LY_TY__c Active__c=TRUE Description__c="Compares npo02__OppAmountThisYearHH__c, npo02__OppAmountLastYearHH__c" Static_Text__c="" Empty_Static_Text_Behavior__c="Use Icon Only" Show_False_or_Blank__c=FALSE``` 

## Contributed By
Name, Link
