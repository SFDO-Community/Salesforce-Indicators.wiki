# Getting Started with the Indicator Item

* Edit the Settings in CMDT:
  * Navigate to Salesforce **Setup** > **Custom Metadata Types**
  * Scroll to **Indicator Bundles** or **Indicator Items**, and click **Manage Records**
  * Click **Edit** next to the Bundle or Item you want

* Or alternatively:
  * Navigate to the **Indicator Settings** Tab
  * Click the link on the Indicator you want to edit. 
  * Click the link on the Indicator Object to go to the list of Indicators and add new Custom Metadata records. 

## Prerequisites
* Have an [Indicator Bundle](Indicator-Bundle) already set up.

## Create the Indicator Item
|Field|Example Value|Description|Tip|
|---------|----------|-------------------|--------------------------|
|Label||Give it a descriptive name|Include the Object Name
|Indicator Item Name||The API name
|sObject||Choose the Object whose values this Indicator references
|Field||Choose the Field whose values this indicator references
|Advanced Field||To use a field from a record higher in the parent-child relationship, directly enter the spanning fields (up to 5 level away). Example:  `Contact.Account.Owner.FirstName`
|Active|||Leave this unchecked until the item is ready to be added to a bundle
|Description|||Write something useful here
|Show when False or Blank||Should this indicator display anything when the field is false or blank?
|Hover Text||Text to display when the user hovers over the icon
|Inverse Hover Text||The hover text when the indicator is false or blank
|Static Text||Text to display instead of a field value, icon, or image URL (only the first 3 characters or emojis will display)|Copy and paste [Emojis](https://emojipedia.org) here for some fun Indicators
|Inverse Static Text||The static text to use when false or blank
|Empty Static Text Behavior||Choose an option to use in place of static text, when indicator is false or blank
|Icon Value||The Lightning Design System icon when being used instead of Field, Text, or Image URL. Get icons from from https://lightningdesignsystem.com/icons/. Enter the full category and icon name like `custom:custom32`
|Inverse Icon Value||The Lightning Design System icon when being used instead of Field, Text, or Image URL for false or blank values
|Image||The URL to the image of the Indicator when being used instead of Field, Text, or Icon
|Inverse Image||The URL to the image of the Indicator when being used instead of Field, Text, or Icon for false or blank values

