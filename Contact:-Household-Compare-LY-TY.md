## Description
> Show different icons depending on a comparison of the contact’s household’s last two years of giving.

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

| Fields | Value 
|-----------|-----------|
|Priority|`1`
|Indicator Item|`Contact_HH_Compare_LY_TY`
|Active|`true`
|Containst Text|`Zero-Zero`
|Hover Text|`Both Last and This Year Zero`
|Static Text|`💤`

| Fields | Value 
|-----------|-----------|
|Priority|`2`
|Indicator Item|`Contact_HH_Compare_LY_TY`
|Active|`true`
|Containst Text|`LYBUNT`
|Hover Text|`Last Year but not This Year`
|Static Text|`🔻`

| Fields | Value 
|-----------|-----------|
|Priority|`3`
|Indicator Item|`Contact_HH_Compare_LY_TY`
|Active|`true`
|Containst Text|`TYNLY`
|Hover Text|`This Year but not Last Year`
|Static Text|`🐣`

| Fields | Value 
|-----------|-----------|
|Priority|`4`
|Indicator Item|`Contact_HH_Compare_LY_TY`
|Active|`true`
|Containst Text|`Increase`
|Hover Text|`Increased from Last Year`
|Static Text|`💹`

| Fields | Value 
|-----------|-----------|
|Priority|`5`
|Indicator Item|`Contact_HH_Compare_LY_TY`
|Active|`true`
|Containst Text|`Decrease`
|Hover Text|`Decreased from Last Year`
|Static Text|`📉`

| Fields | Value 
|-----------|-----------|
|Priority|`6`
|Indicator Item|`Contact_HH_Compare_LY_TY`
|Active|`true`
|Containst Text|`Same`
|Hover Text|`Same Last and This Year`
|Static Text|`↔`

## Preparation
Create Field `Compare_LY_TY__c` on the Contact to return the values
 * Zero-Zero
 * Decrease
 * Increase
 * LYBUNT
 * Same
 * TYNLY
Based on the fields npo02__OppAmountThisYearHH__c and npo02__OppAmountLastYearHH__c

### Custom Formula Field

| Field | Value 
|-----------|-----------|				
|Field Label	|Compare LY TY	|
|Object Name	|Contact|
|Field Name 	|Compare_LY_TY	| 	 
|API Name	|Compare_LY_TY__c	| 	 
|Description 	|Results in one of six values, based on comparing Contact's Household- Total Amount Last Year vs. Total Amount This Year. Resulting values can be (Zero-Zero, LYBUNT, TYNLY, Increase, Decrease, Same)|

```IF( npo02__OppAmountThisYearHH__c = 0, IF( npo02__OppAmountLastYearHH__c = 0, "Zero-Zero", "LYBUNT"), 
IF( npo02__OppAmountLastYearHH__c = 0, "TYNLY", IF ( npo02__OppAmountThisYearHH__c > npo02__OppAmountLastYearHH__c, "Increase", IF ( npo02__OppAmountThisYearHH__c < npo02__OppAmountLastYearHH__c, "Decrease", "Same" ) ) ))```

## CMDT Code

```sf cmdt generate record --type-name Indicator_Item__mdt --record-name Contact_HH_Compare_LY_TY --label "Contact HH Compare LY TY" sObject__c=Contact Field__c=Compare_LY_TY__c Active__c=TRUE Description__c="Compares npo02__OppAmountThisYearHH__c, npo02__OppAmountLastYearHH__c" Static_Text__c="" Empty_Static_Text_Behavior__c="Use Icon Only" Show_False_or_Blank__c=FALSE``` 

```sf cmdt generate record --type-name Indicator_Item_Extension__mdt --record-name Compare_00 --label "Compare 00" Indicator_Item__c="Contact_HH_Compare_LY_TY" Active__c=TRUE Contains_Text__c="Zero-Zero" Priority__c=1 Hover_Text__c="Both Last and This Year Zero" Static_Text__c="💤"```

```sf cmdt generate record --type-name Indicator_Item_Extension__mdt --record-name Compare_LYBUNT --label "Compare LYBUNT" Indicator_Item__c="Contact_HH_Compare_LY_TY" Active__c=TRUE  Contains_Text__c="LYBUNT" Priority__c=2 Hover_Text__c="Last Year but not This Year" Static_Text__c="🔻" ```

```sf cmdt generate record --type-name Indicator_Item_Extension__mdt --record-name Compare_TYNLY --label "Compare TYNLY" Indicator_Item__c="Contact_HH_Compare_LY_TY" Active__c=TRUE Contains_Text__c="TYNLY" Priority__c=3 Hover_Text__c="This Year but not Last Year" Static_Text__c="🐣"``` 

```sf cmdt generate record --type-name Indicator_Item_Extension__mdt --record-name Compare_Increase --label "Compare Increase" Indicator_Item__c="Contact_HH_Compare_LY_TY" Active__c=TRUE Contains_Text__c="Increase" Priority__c=4 Hover_Text__c="Increased from Last Year" Static_Text__c="💹"``` 

```sf cmdt generate record --type-name Indicator_Item_Extension__mdt --record-name Compare_Decrease --label "Compare Decrease" Indicator_Item__c="Contact_HH_Compare_LY_TY" Active__c=TRUE Contains_Text__c="Decrease" Priority__c=5 Hover_Text__c="Decreased from Last Year" Static_Text__c="📉" ```

```sf cmdt generate record --type-name Indicator_Item_Extension__mdt --record-name Compare_Same --label "Compare Same" Indicator_Item__c="Contact_HH_Compare_LY_TY" Active__c=TRUE Contains_Text__c="Same" Priority__c=6 Hover_Text__c="Same Last and This Year" Static_Text__c="↔"``` 


## Contributed By
Name, Link
