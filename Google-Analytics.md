## User Story

### Views
* Hair Restoration Labs - Shopify property carries two views, one called MAIN and one called TEST, while all other views are deprecated. One named "[CHRIS SAYS WE NEED THIS] Default Google Ads Profile" needs further investigation before deprecating.
> As of November 1st, 2021, in order to make changes to Google Analytics, **a test environment should be created** and all changes should be made inside of the test environment. Once these changes are verified and approved, they may be added to the Main view and the test environment should be deprecated. 

> Any and all updates should be tested in a test environment for at least one business week. 

### eCommerce Events
* product detail view
> This event comes from the elevar enhanced ecommerce event category which is automatically defined by elevar.
* add to cart
> This event comes from the elevar enhanced ecommerce event category which is automatically defined by elevar.
* checkout step - dl_begin_checkout
> This event comes from the elevar enhanced ecommerce event category which is automatically defined by elevar.
* purchase
> This event comes from the elevar enhanced ecommerce event category which is automatically defined by elevar.

### Lead Capture Events
* Targeted Overlay
> This event is lives inside the Justuno Event category, and is automatically created via app
* Engagement - Incentivized Form
> This event is lives inside the Justuno Event category, and is automatically created via app

### Other Events
* Scroll Report (10 percent, 25 percent, 50 percent, 75 percent, 90 percent)
> These events were created manually in GTM inside of the Scroll Report event category
* Enquire Survey Shown Placeholder
> These events were created automatically via the enquire app
* Enquire Survey Submitted Placeholder
> These events were created automatically via the enquire app

### eCommerce Goals
* Viewed Product
> * Goal Setup = Custom
> * Goal Description
>> * Name = Viewed Product
>> * Goal Type = Event
> * Goal Detail
>> * Category = product page
>> * Action = Viewed Product
>> * Label = BLANK
>> * Value = BLANK
>> * Use event value as the goal value for the conversion = YES

* Add to Cart
> * Goal Setup = Custom
> * Goal Description
>> * Name = Add to Cart
>> * Goal Type = Event
> * Goal Detail
>> * Category = elevar enhanced ecommerce
>> * Action = add to cart
>> * Label = BLANK
>> * Value = BLANK
>> * Use event value as the goal value for the conversion = YES

* Start Checkout
> * Goal Setup = Custom
> * Goal Description
>> * Name = Start Checkout
>> * Goal Type = Event
> * Goal Detail
>> * Category = BLANK
>> * Action = checkout step - dl_begin_checkout
>> * Label = BLANK
>> * Value = BLANK
>> * Use event value as the goal value for the conversion = yes

* Completed Checkout
> * Goal Setup = Custom
> * Goal Description
>> * Name = Complete Checkout
>> * Goal Type = Event
> * Goal Detail
>> * Category = elevar enhanced ecommerce
>> * Action = purchase
>> * Label = BLANK
>> * Value = BLANK
>> * Use event value as the goal value for the conversion = YES

### Lead Capture Goals
* Lead Capture Shown
> * Goal Setup = Custom
> * Goal Description
>> * Name = Lead Capture Shown
>> * Goal Type = Event
> * Goal Detail
>> * Category = Justuno
>> * Action = Targeted Overlay
>> * Label = BLANK
>> * Value = BLANK
>> * Use event value as the goal value for the conversion = YES

* Lead Capture Submitted
> * Goal Setup = Custom
> * Goal Description
>> * Name = Lead Capture Submitted
>> * Goal Type = Event
> * Goal Detail
>> * Category = Justuno
>> * Action = Targeted Overlay
>> * Label = BLANK
>> * Value = BLANK
>> * Use event value as the goal value for the conversion = YES

### Other Goals
* Scroll Depth
> * Goal Setup = Custom
> * Goal Description
>> * Name = Behavior > 50% Scroll Depth
>> * Goal Type = Event
> * Goal Detail
>> * Category = Scroll Report
>> * Action = begins with 50
>> * Label = BLANK
>> * Value = BLANK
>> * Use event value as the goal value for the conversion = YES

* Behavior > 3 Pageviews
> * Goal Setup = Custom
> * Goal Description
>> * Name = Behavior > 3 Pageviews
>> * Goal Type = Pages/Screens per session
> * Goal Detail
>> * Pages/Screens per session > 2
>> * Assign a monetary value to conversion = OFF

* Behavior > 90 Seconds
> * Goal Setup = Custom
> * Goal Description
>> * Name = Behavior > 90 Seconds
>> * Goal Type = Duration
> * Goal Detail
>> * Duration greater than 0 hours 1 minute and 29 seconds
>> * Assign a monetary value to conversion = OFF

* Enquire Survey Shown
>> * NOT DONE!!!!!!
* Enquire Survey Completed
>> * NOT DONE!!!!!!

### Channel Mapping
|Channel Grouping |Rules |
|-----------------|------|
|Paid Social     | _source_ _contains_ facebook _and_ _medium_ _contains_ CPM |
|Other Social |_source_ _contains_ facebook _or_ tiktok _or_ pinterest _or_ twitter |
|Paid Branded Search |_source_ _contains_ google _or_ bing _and_ _campaign_ _contains_ brand |
|Paid Generic Search |_source_ _contains_ google _or_ bing _and_ _campaign_ _does not contain_ brand |
|Organic Search |_System Defined Channel_ matches _Organic Search_|
|Affiliate |_source_ _contains_ avantlink _or_ pepperjam _or_ addshoppers _or_ _Medium_ _contains_ affiliate or _Landing Page URL_ _contains_ ?AFID or ?AFFID |
|Broadcast Email |_Medium_ _contains_ campaign-email |
|Flow Email |_medium_ _contains_ flow-email |
|SMS |_source_ _contains_ postscript _or_ _Medium_ _contains_ SMS |
|direct/none |_System Defined Channel_ matches _Direct_ |

### View Settings
|Setting|Value|
|-|-|
|View ID|25917032|
|View Name|All Website Data - MAIN|
|Website's URL|https://www.hairrestorelabs.com/|
|User-ID Reports|Disabled|
|Time zone country or territory|United States - GMT-04:00 - New York Time|
|Default Page|Not Set|
|Exclude URL Query Parameters|wickedsource, wickedid, _ke, wtm, avad, fbclid, glcid, wtm_term,  MSCLKID, wtm_campaign, WTM,  WickedSource, WickedID, WV, Currency, Variant, wv, wbraid, ad_id, utm_creative, linkingParam, redirect, discount|
|Currency displayed as|USD|
|Bot Filtering|On|
|Google Ads Account Linked|True|
|Site Search Tracking|On|
|Query Parameter|q|
|Strip Query Parameters out of url|Off|
|Site Search Categories|Off|

***

Primary Knowledge Sources:
1. Ex
2. Ex
3. Ex 