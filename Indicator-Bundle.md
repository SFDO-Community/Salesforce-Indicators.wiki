# Getting Started with the Indicator Bundle

* Edit your Lightning Record Page, and add the **Indicator Bundle** Component by dragging it to the desired location
* Choose the Indicator Bundle to show on the Page. Ensure it is the correct Bundle to display for that Object
* Choose the Icon Size and Shape to display for this Bundle
  * _Don't forget to Save and Activate the Lightning Page_

* Edit the Settings in CMDT:
  * Navigate to Salesforce **Setup** > **Custom Metadata Types**
  * Scroll to **Indicator Bundles** or **Indicator Items** and click **Manage Records**
  * Click **Edit **next to the Bundle or Item you want

* Or alternatively:
  * Navigate to the **Indicator Settings** Tab
  * Click the link on the Bundle or Indicator you want to edit. 
  * Click the link on the Object Name to go to the list of Objects and add new Custom Metadata records. 

* Indicator Bundle settings:
  * **Label** - Tip: _Include the Object Name_
  * **Indicator Bundle Name** - The API name. Tip: _Make the API Name the same as the Label, but include underscores instead of spaces_
  * **Card Title** - Shows at top of card. 
  * **sObject** - Choose the Object that this Bundle will be for
  * **Card Icon** - The Icon name from [SLDS Icons](https://www.lightningdesignsystem.com/icons/). Tip: _Use default icons such as `standard:account`, `standard:opportunity`_
  * **Card Text** - The text to display below the Card Title
  * **Active** - Leave this unchecked until the bundle is ready to be shown in the components list when editing a page layout
  * **Description** - Be an angel and write something useful here, _especially_ if you have more than one bundle for the same Object. Your future self will thank you. 

Design Tips:

* Titles and Icons are not required on Bundles, but they look best when the Large Icons are shown. a Bundle of small Icons used in a strip (see Examples) can look good with no Title and Icon. 
* If in doubt, just use the standard icon matching that record (eg `standard:account`)
* Don't use too many colors or icon styles. Try to stick with the [SLDS color pallette](https://www.lightningdesignsystem.com/design-tokens/) 

# Features of Indicators

* Setup via CMDT so the Component setup can be deployed from Sandboxes along with your other Metadata
* Bundles, Bundle Items, and Indicator Items
  * Bundle Items is a junction object that allows you to reuse Indicator Items in one or more Bundles
  * Activate or Deactivate Bundles, or Indicator Items so they can be set up and activated when you are ready. 
* Extensions
  * Different Indicators for ranges of Numeric Values
  * Different Indicators for different "contains" text - useful for Picklist fields
* Handle Blanks, Zeros, Nulls
