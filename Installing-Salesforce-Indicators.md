## Development and Testing Install

For now, you can download the repo into VSCode and deploy from there, or use this Button to deploy a specific branch to your Salesforce org - this is useful for testing un-released features. Be sure to enter main as the branch name or it will deploy the old "master" branch as default. 

<a href="https://githubsfdeploy.herokuapp.com/?owner=SFDO-Community-Sprints&repo=Salesforce-Indicators&ref=main">
  <img alt="Deploy to Salesforce"
       src="https://raw.githubusercontent.com/afawcett/githubsfdeploy/master/deploy.png">
</a>

The Component will be installed as a custom component, which you can modify if needed. If there are any updates, it is up to you to deploy the changes (in other words, it is not a managed package). 

* If deploying to a scratch org, remember to select the "Deploy to Sandbox" option.
* Assign the Permission Set "Indicators Setup Access" to your user.
* Go to the Lead Lightning Page and drag the Indicator bundle onto the page, then choose a Bundle.
* If you need to uninstall, you need to remove the component and code manually. 
