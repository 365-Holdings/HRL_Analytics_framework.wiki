## Requirements
>In order to implement the pixel, you will need:

* access to your website's code base
* your pixel's base code or its ID
* access to the Facebook Ads Manager

## Installing Pixel
* As of August, 2021, our server side FB CAPI Token has been set up by [Elevar](https://knowledge.getelevar.com/).
* To install the pixel, we highly recommend that you add its base code between the opening and closing head tags on every page where you will be tracking website visitor actions. Most developers add it to their website's persistent header, so it can be used on all pages.

* Placing the code within your head tags reduces the chances of browsers or third-party code blocking the pixel's execution. It also executes the code sooner, increasing the chance that your visitors are tracked before they leave your page.

* Once you have added it to your website, load a page that has the pixel. This should call fbq('track', 'PageView'), which will be tracked as a PageView event in the Events Manager.

## Installing Using a Tag Manager
* Although we recommend adding the pixel directly to your website's <head> tags, the pixel will work in most tag management and tag container solutions. For specific advice on implementing the pixel using your tag manager, please refer to your tag manager's documentation.
> The step above is currently the setup inside of GTM.

***

Primary Knowledge Sources:

1. Chris@365-Holdings.com
2. Derek@365-Holdings.com
3. Brad@getelevar.com
