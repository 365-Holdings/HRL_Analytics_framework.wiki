## Placing GTM Scripts

### Shopify scripts
1. Go to your Shopify admin site.
2. Click on “Customize”
3. Click on “Edit code”
4. Click on “{/} theme. liquid”
5. Find body section.
6. Save and refresh your site to see the results.

### Webflow scripts
* For better understanding on where to place custum scripts inside of webflow, please visit the [Webflow Documentation](https://university.webflow.com/lesson/custom-code-in-the-head-and-body-tags) on placing script tags. 

***

## GTM Components

### Tags | Triggers | Variables
* **Tag:** A tag is code that send data to a system such as Google Analytics.
* **Trigger:** A trigger listens for certain events, such as clicks, form submissions, or page loads. When an event is detected that matches the trigger definition, any tags that reference that trigger will fire.
* **Variable:** A variable is a named placeholder for a value that will change, such as a product name, a price value, or a date.


### Data Layer
* **Data layer:** Tag manager implements a data layer to temporarily hold values in the client so that they can be used by tags, triggers, and variables.
* As of August, 2021, Elevar has setup the Data Layer.

> For more information on GTM Components, visit the [Google Support Docs](https://support.google.com/tagmanager/answer/6103657?hl=en)

Primary Knowledge Sources:
1. Chris@365-Holdings.com
2. Derek@365-Holdings.com
3. Brad@getelevar.com