# Setting up the Indicator Item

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
|Label|`Contact Mobile`|Give it a descriptive name|Include the Object Name
|Indicator Item Name|`Contact_Mobile`|The API name
|sObject|`Contact`|Choose the Object whose values this Indicator references
|Field|`Mobile Phone`|Choose the Field whose values this indicator references
|Advanced Field||To use a field from a record higher in the parent-child relationship, directly enter the spanning fields (up to 5 level away). Example:  `Contact.Account.Owner.FirstName`
|Active|`true`||Leave this unchecked until the Indicator is ready to be added to a Bundle
|Description|`If the Contact's Mobile is Entered the icon will show`||Write something useful here, your future self will thank you
|Show when False or Blank|`false`|Should this indicator display anything when the field is false or blank?
|Hover Text|`The Contact has a Mobile Phone No. entered`|Text to display when the user hovers over the icon|Leaving the Hover Text blank will show the field value as the hover text
|Inverse Hover Text||The hover text when the indicator is false or blank
|Static Text||Text to display instead of a field value, icon, or image URL (only the first 3 characters or emojis will display)|Copy and paste [Emojis](https://emojipedia.org) here for some fun Indicators
|Inverse Static Text||The static text to use when false or blank
|Empty Static Text Behavior||Choose an option to use in place of static text, when indicator is false or blank|Default is `Use Icon Only` which will show the Icon if there is no Static Text entered. This field controls both regular and Inverse selections. Note: When using an Image this field is not used
|Icon Value|`custom:custom28`|The Lightning Design System icon when being used instead of Field, Text, or Image URL. Get Icons from from https://lightningdesignsystem.com/icons/. Enter the full category and icon name like `custom:custom32`|If Static text is entered, the Icon color will be used, with the static text in white
|Inverse Icon Value||The Lightning Design System icon when being used instead of Field, Text, or Image URL for false or blank values
|Image||The URL to the image of the Indicator when being used instead of Field, Text, or Icon|eg link to a Static Resource, File, or Document in your Org|The use of an Image overrides any Icon settings
|Inverse Image||The URL to the image of the Indicator when being used instead of Field, Text, or Icon for false or blank values
|Zero Value Handling||How to treat Zeros (as blank or number)|Use in conjunction with Show when False or Blank

## Configuration Matrix
* See [[Indicator Item Configuration Matrix]] for how each field contributes to the end result. This is for advanced troubleshooting. Try using an example from a Recipe for simple settings. 

## Tips

* See the Examples and Recipes in this wiki for ideas on how to use these settings
* Zero Value Handling with the setting of `Treat Zeros as Blanks` works great for DLRS or NPSP Rollup fields where the field value will always be 0 or more. eg Count of Open Opportunities for an Account used in an Indicator to show that the Account has Open Opportunities. 
* For Icons you could choose an icon from [Icons8](https://icons8.com) and link directly to it, or download the Icon from there and upload it as a File or Document or Static Resource in your org. 
* Go to https://login.salesforce.com/logos for more icons and logos that you can use - enter Logo URL in the Image field 
* When using [Extensions](Extensions) the Configuration section can be left blank

## Design Tips
* Don't use Icons that are in use in your Salesforce org elsewhere. Eg if you have Field Service installed, then don't use the standard:service_crew or standard:service_crew_member on Contact, as that will be confusing
* Don't be too literal - just pick an icon that looks good, or use a few characters instead of the Icon. Your users will get used to which icons mean what, and they have the hover text to help them know what the icon means
* Don't get too colorful - you can really make a mess. But use specific brand icons or colors for different brands in your company for example
* See [[Icon Tips]] for more Icon ideas and tips

## Known Issues
* SLDS Action Icons eg `action:check` do not render in the Indicator Component correctly. Action Icons are not designed for usage in Salesforce Avatar which is what the Indicators are based on. 

## Next Steps
* Add Optional [Extensions](Extensions)
* Add the Indicator to a Bundle using [[Indicator Bundle Items]]
