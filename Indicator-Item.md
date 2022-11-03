# Getting Started with the Indicator Item

* Edit the Settings in CMDT:
  * Navigate to Salesforce **Setup** --> **Custom Metadata Types**
  * Scroll to **Indicator Bundles** or **Indicator Items**, and click **Manage Records**
  * Click **Edit **next to the Bundle or Item you want

* Indicator Item settings:

  * **Label** - 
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
  * **Inverse Icon Value** - 
  * **Icon Value** - 
  * **Inverse Image** - 
  * **Image** - 
  * **Protected Component** - 
  * **Namespace Prefix** - 