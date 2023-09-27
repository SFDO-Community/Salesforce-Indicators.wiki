# Set up your Custom Metadata records

* Assign the Permission Set "Indicators Setup Access" to your user and any Admins that are going to be creating Custom Metadata recordds.
* Go to the Tab **Indicators Setup** 
* Use the New button to add a new [Indicator Bundle](Indicator-Bundle)
* Use the New button to add a new [Indicator Item](Indicator-Item), and continue to add more Items
* Use the New button to add a new [Indicator Bundle](Indicator-Bundle-Items) Item to link the Bundle to the Item
* Optionally use the New button to add a new [Indicator Item Extension](Extensions) to an existing Item

# Getting Started with the Indicator Bundle

* Edit your Lightning Record Page (eg Lead), and add the **Indicator Bundle** Component by dragging it to the desired location
* Choose the Indicator Bundle to show on the Page (eg Lead Company Details). Ensure it is the correct Bundle to display for that Object
* Choose the Icon Size and Shape to display for this Bundle

_Don't forget to Save and Activate the Lightning Page_


<!--* Edit the Settings in CMDT:
  * Navigate to Salesforce **Setup** > **Custom Metadata Types**
  * Scroll to **Indicator Bundles** and click **Manage Records**
  * Click **Edit** next to the Bundle you want

* Or alternatively:
  * Navigate to the **Indicator Settings** Tab
  * Click the link on the Bundle or Indicator you want to edit
  * Click the link on the Object Name to go to the list of Objects and add new Custom Metadata records

_Tip! If you don't see the **Indicator Settings** Tab, then ensure you have granted your user the `Indicators` Permission Set_.-->

## Create an Indicator Bundle
|Field|Example Value|Description|Tip|
|---------|----------|-------------------|--------------------------|
|Label|`Account Bundle`||Include the Object Name in the Label
|Indicator Bundle Name|`Account_Bundle`|The API name|Make the API Name the same as the Label, but include underscores instead of spaces
|Card Title|`Account Inddicators`|Shows at top of card|
|sObject|`Account`|Choose the Object that this Bundle will be for|
|Card Icon|`standard:account`|The Icon name from [SLDS Icons](https://www.lightningdesignsystem.com/icons/)|Use default icons such as `standard:account`, `standard:opportunity`
|Card Text|`Key Indicators for Account`|The text to display below the Card Title
|Active|`true`||Uncheck Active if you need to quickly remove the Bundle from being visible on the page
|Description|`Shown on the Account page for standard Business Accounts`||Be an angel and write something useful here, _especially_ if you have more than one bundle for the same Object. Your future self will thank you

## Setup Tips

* When adding the Indicator Bundle to the Lightning Record Page, check the *Show Refresh Button* Checkbox. That way, as you are building your Indicators, you can quickly refresh the Bundle to see how the changes to the settings will appear on your page. 

## Design Tips:

* Titles and Icons are not required on Bundles, but they look best when the Large Icons are shown. a Bundle of small Icons used in a strip (see Examples) can look good with no Title and Icon. 
* If in doubt, just use the standard icon matching that record (eg `standard:account`)
* Don't use too many colors or icon styles. Try to stick with the [SLDS color pallette](https://www.lightningdesignsystem.com/design-tokens/) 

## Next Steps

* Watch the [Setup Video](https://www.youtube.com/watch?v=f76BGw0H2kg) for way more details on how to setup the Indicators Component.
* Set up the [Indicator Items](Indicator-Item)
