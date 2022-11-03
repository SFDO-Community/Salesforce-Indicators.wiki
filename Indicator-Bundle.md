# Getting Started with the Indicator Bundle

* Edit your Lightning Record Page, and add the **Indicator Bundle** Component by dragging it to the desired location. 
  * Don't forget to Save, Activate, and Assign to all users (or whatever level is appropriate).

* Edit the Settings in CMDT:
  * Navigate to Salesforce **Setup** --> **Custom Metadata Types**
  * Scroll to **Indicator Bundles** or **Indicator Items**, and click **Manage Records**
  * Click **Edit **next to the Bundle or Item you want

* Indicator Bundle settings:
  * **Label** - 
  * **Card Title** - Not Required, but looks best if it is defined
  * **Card Icon** - The icon name from [SLDS Icons](https://www.lightningdesignsystem.com/icons/) or default icons such as standard:account, standard:opportunity
  * **sObject** - 
  * **Card Text** - The text to display above the icons
  * ***Indicator Bundle Name** - 
  * **Active** - 

# Features of the Indicator Bundle
* Setup via CMDT so the Component setup can be deployed from Sandboxes along with your other Metadata
* Bundles, Bundle Items, and Indicator Items
  * Allows you to reuse Indicator Items in one or more Bundles
  * Activate or Deactivate Bundles, or Indicator Items so they can be set up and activated when you are ready. 
* Extensions
  * Different Indicators for ranges of Numeric Values
  * Different Indicators for different "contains" text - useful for Picklist fields
* Handle Blanks, Zeros, Nulls
* 