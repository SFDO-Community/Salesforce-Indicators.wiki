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
  * **Field** - The object whose values this indicator references
  * **Active** - Leave this unchecked until the item is ready to be added to a bundle
  * **Description** - Write something useful here
  * **Hide Section - AdvancedAdvanced** - 
  * **Advanced Field** - 
  
  * **Show when False or Blank** - 
  * **Hover Text** - 
  * **Inverse Hover Text** - 
  * **Static Text** - 
  * **Inverse Static Text** - 
  * **Empty Static Text Behavior** - 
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