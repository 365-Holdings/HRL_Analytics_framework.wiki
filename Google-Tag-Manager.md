### Container Setup

* [HRL Shopify](https://www.hairlossdhtshampoo.com) & [HRL Webflow](https://hairrestorelabs.com) instances have two separate containers to track each accordingly. 

* Each Site is setup with two containers, a client and a Server container. The Server containers initial setup is handled by [Elevar](https://www.getelevar.com/).

* Each Client Container reports to two Google Analytics properties.

* Elevar provides the template for the web based container. Link to Elevar doc. 

## Importing & Exporting Containers

### Export a container
1. In the top navigation, click Admin.
2. In the Container section, click Export Container.
3. Click Choose a version or workspace.
4. Select the desired container or workspace version.
5. Click Download.

### Import a container
1. In the top navigation, click Admin.
2. In the Container section, click Import Container.
3. Click Choose container file and select the file that you would like to import.
4. Select if you would like to add the imported file to a new or existing workspace.
> To add the file to a new workspace:
* Under Choose workspace, click New.
* Enter a title and description for your workspace.
* Click Save.
> To add the file to an existing workspace:
* Under Choose workspace, click Existing.
* Select the desired workspace.
5. Select Overwrite or Merge.
* Overwrite will remove all your existing tags, triggers and variables, and will replace them with those in the imported container. A new container version will be created before the import.
* To Merge, select whether you want to overwrite or rename conflicting variables, triggers and tags.
* Overwrite conflicting tags, triggers, and variables: If a variable, tag, or trigger in the new container has the same name but the contents are different, overwrite the old one with the new one. (If the contents are the same, there is no conflict.)
* Rename conflicting tags, triggers, and variables: if a variable, tag, or trigger in the new container has the same name but the contents are different, rename the new one. (If the contents are the same, there is no conflict.)
6. Click Continue. The preview dialog shows how many tags, triggers and variables will be added, modified, or deleted. Click View Detailed Changes to see a list of all the items that will be affected.
7. Once you are satisfied with the changes that will be made, click Confirm.

### GTM Tags 

### GTM Triggers 

### GTM Variables 


### Shopify scripts
1. Go to your Shopify admin site.
2. Click on “Customize”
3. Click on “Edit code”
4. Click on “{/} theme. liquid”
5. Find </body> section.
6. Save and refresh your site to see the results.

### Webflow scripts
* For better understanding on where to place custum scripts inside of webflow, please visit the [Webflow Documentation](https://university.webflow.com/lesson/custom-code-in-the-head-and-body-tags) on placing script tags. 

***



Primary Knowledge Sources:
1. Chris@365-Holdings.com
2. Derek@365-Holdings.com
3. Brad@getelevar.com

