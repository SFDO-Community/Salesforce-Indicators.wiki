# Getting Started with the Indicator Bundle

* Edit your Lightning Record Page, and add the **Indicator Bundle** Component by dragging it to the desired location. 
  * Don't forget to Save, Activate, and Assign to all users (or whatever level is appropriate).

* Edit the Settings in CMDT:
  * Navigate to Salesforce **Setup** --> **Custom Metadata Types**
  * Scroll to **Indicator Bundles** or **Indicator Items**, and click **Manage Records**
  * Click **Edit **next to the Bundle or Item you want

* Indicator Bundle settings:
  * **Label** - 
  * ***Indicator Bundle Name** - The API name
  * **Card Title** - Shows at top of card (not Required, but looks best if it is defined)
  * **sObject** - The record page on which this bundle will be displayed
  * **Card Icon** - The icon name from [SLDS Icons](https://www.lightningdesignsystem.com/icons/) or default icons such as standard:account, standard:opportunity
  * **Card Text** - The text to display above the icons (but below the Card Title)
  * **Active** - Leave this unchecked until the bundle is ready to be shown in the components list when editing a page layout
  * **Descripton** - Be an angel and write something useful here, _especially_ if you have more than one bundle for the same Object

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


# Features of the Indicator Bundle
* Setup via CMDT so the Component setup can be deployed from Sandboxes along with your other Metadata
* Bundles, Bundle Items, and Indicator Items
  * Bundle Items is a junction object that allows you to reuse Indicator Items in one or more Bundles
  * Activate or Deactivate Bundles, or Indicator Items so they can be set up and activated when you are ready. 
* Extensions
  * Different Indicators for ranges of Numeric Values
  * Different Indicators for different "contains" text - useful for Picklist fields
* Handle Blanks, Zeros, Nulls
* 