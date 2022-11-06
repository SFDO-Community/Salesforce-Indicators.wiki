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

## Indicator Item settings

  * **Label** - Give it a descriptive name
  * **Indicator Item Name** - The API name
  * **sObject** - The object whose values this indicator references
  * **Field** - The field whose values this indicator references
  * **Active** - Leave this unchecked until the item is ready to be added to a bundle
  * **Description** - Write something useful here
  * **Advanced Field** - To use a field from a record higher in the parent-child relationship, directly enter the spanning fields (up to 5 level away). Example:  Contact.Account.Owner.FirstName
  * **Show when False or Blank** - Should this indicator display anything when the field is false or blank?
  * **Hover Text** - Text to display when the user hovers over the icon
  * **Inverse Hover Text** - The hover text when the indicator is false or blank
  * **Static Text** - Text to display instead of a field value, icon, or image URL (only the first 3 characters or emojiis will display)
  * **Inverse Static Text** - The static text to use when false or blank
  * **Empty Static Text Behavior** - Choose an option to use in place of static text, when indicator is false or blank
  * **Inverse Icon Value** - The Lightning Design System icon from https://lightningdesignsystem.com/icons/ when being used instead of Field, Text, or Image URL for false or blank values
  * **Icon Value** - The Lightning Design System icon from https://lightningdesignsystem.com/icons/  when being used instead of Field, Text, or Image URL
  * **Inverse Image** - The URL to the image of the Indicator when being used instead of Field, Text, or Icon for false or blank values
  * **Image** - The URL to the image of the Indicator when being used instead of Field, Text, or Icon
  * **Protected Component** - 
  * **Namespace Prefix** - 
