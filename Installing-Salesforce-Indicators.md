## Pre-Release Install

Install the pre-release component into your Salesforce org. 

Sandbox & Scratch Orgs:
https://test.salesforce.com/packaging/installPackage.apexp?p0=04t3x000001VXQRAA4

Production & Developer Edition Orgs:
https://login.salesforce.com/packaging/installPackage.apexp?p0=04t3x000001VXQRAA4

* This installs the Managed Package
* Ensure that your org has My Domain available to use the Component. 
* Grant access to System Admins only
* Add the Component to the Lightning Page (There is a Bundle created for Leads as a demo)
* Grant access to the [[Permission Set: Indicators Setup Access]] for access to the Indicators Tab and extra features on [[The Key]].

See [Releases](https://github.com/SFDO-Community-Sprints/Salesforce-Indicators/releases) for what's in the latest release.

### Next Steps

* Go to [Indicator Bundle](Indicator-Bundle) to see how to get started with setting up the Bundle

## Development and Testing Install

Or alternatively use this Button to deploy as specific branch to your Salesforce org - this is useful for testing un-released features. Be sure to enter main as the branch name or it will deploy the old "master" branch as default. 

<a href="https://githubsfdeploy.herokuapp.com?owner=SFDO-Community-Sprints&repo=Salesforce-Indicators">
  <img alt="Deploy to Salesforce"
       src="https://raw.githubusercontent.com/afawcett/githubsfdeploy/master/deploy.png">
</a>

The Component will be installed as a custom component, which you can modify if needed. If there are any updates, it is up to you to deploy the changes (in other words, it is not a managed package). 

* If deploying to a scratch org, remember to select the "Deploy to Sandbox" option.
* If you need to uninstall, you need to remove the component and code manually. 