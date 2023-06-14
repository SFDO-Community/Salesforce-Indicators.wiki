# Component Name

* **Link:** [Appexchange or blog post](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000FMpajUAD&tab=d) 
* **Cost:** Free
* **Type:** Lightning App with Aura Components
* **Level of Effort:** High
* **Look and Feel rating:** Good

## Summary

This is a pretty amazing app. It can do so much. Built by Mihir Gohel who is an Indian national living in Germany. 
It's main feature is to replace Buttons on the page with nice looking customizable buttons, that have colored icons, hover text, and can navigate to Records, Flows, and externally to Salesforce. 

But then it adds to that with highly customizable messages that can be displayed on the page... The Messages are similar to our Indicators. 

**Strengths:**
- Free
- Highly configurable
- Action buttons AND messages
- Excellent language translation options
- Can use on App Home Pages, and Record Pages
- Nice looking documentation 
- The complex Labels functionality looks overly complex, but it needs to be to allow for the amazing features of merge fields in the labels!
- Being able to have conditions that reference other fields is amazing = eg show the Action or Message when Payment Amount < Amount

**Weaknesses:**
- High learning curve
- Documentation missing a few things
- Can only use on core CRM Objects and User so that is very very limiting
- The focus on Translations makes it unnecessarily hard to set it up simply at first
- The documentation for the Apex Validation is not easy to follow
- There is no documentation for how to navigate to a Component

**Weird Things and Missteps:**
- When you just set up Messages, there are a few fields visible that only relate to Actions. 
- No tooltip on Messages other than the tooltip for the Severity Icon
- Why have severity icon as a required field?
- It would be great to have the icons colored for the severity - eg I can use standard:email but with a severity of warning and it colors it orange
- The green font is weird, and it doesn't look like Salesforce
- I would like an Icon on the Message Group
- It's weird to crate a Page Message as "Lightning Action"


### Setup Notes

**Link to Documentation:** https://appexchange.salesforce.com/partners/servlet/servlet.FileDownload?file=00P4V00000wFztmUAC

1. Follow the documentation carefully
1. Then play with a use case that you want to achieve
1. Add the Objects you will use with Actions and Messages to the Righteous Lightning Actions App so you don't have to go back and forth
1. Set up one icon or message, make sure it looks and behaves like you want, then clone from there. 

**Gotchas and things to note:**
- Remember to add a Label Name and Label Value - or the Label won't display

## Examples Done for Testing and Evaluation

Add Images and other notes about how you tested. Bullet points only

### Use

Any notes about ongoing use of the Component