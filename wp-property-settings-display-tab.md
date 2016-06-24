## WP-Property Settings: The Display Tab

This tutorial explains the Display tab in WP-Property Settings. This tab allows you to do many things. Make custom picture sizes that will let you to make posting pictures easier. Change the way you view property photos with the use of Fancy Box, Choose  to use pagination on the bottom of property pages and whether or not to show child properties.Manage Google map attributes and map thumbnail sizes. Select here which attributes you want to show once a property is pin pointed on your map.Change your currency and placement of symbols.![](//storage.googleapis.com/media.usabilitydynamics.com/2012/02/a9caa366-displaytab.png)

* * *

You can mark checkboxes:

*   Load default CSS.
*   Load WP-Property scripts on all front-end pages.
*   Do not load theme-specific stylesheet.

Sets image sizes used throughout the plugin. You can use default values or create your own.

These are the settings for the **[property_overview]** shortcode. The shortcode displays a list of all building / root properties. The display settings may be edited further by customizing the **plugins/wp-property/static/views/property-overview.php** file. To avoid losing your changes during updates, create a property-overview.php file in your template directory, which will be automatically loaded.

*   Thumbnail size.
*   Show children properties.
*   Show larger image of property when image is clicked using fancybox.
*   Show pagination on bottom of results.

![](//storage.googleapis.com/media.usabilitydynamics.com/2012/02/d2cd51ed-display-tab2.png)

These are the settings for Single Property Page.

The display settings may be edited further by customizing the **plugins/wp-property/static/views/property.php** file. To avoid losing your changes during updates, create a property.php file in your template directory, which will be automatically loaded.

*   Sort property stats by groups.

*   Show Checkboxed Image instead of "true" and hide "false" for true/false values.
*   Format phone number.

You can set:

*   Map Thumbnail Size      

*   Map Zoom Level

*   Show Checkboxed Image instead of "true" and hide "false" for true/false values attributes to display in popup after a property on a map is clicked.

*   Any property attributes from Properties/Settings/Developer tab to display in popup after a property on a map is clicked.

![](//storage.googleapis.com/media.usabilitydynamics.com/2012/02/a2bd1b2e-display-tab3.png)

You can set what attributes to show in property address field on Single Property Page, Property Listing Page, etc.

Default - **[city], [state]**

Available tags:**[street_number] [street_name], [city], [state], [state_code], [county], [country], [zip_code].**

Sets:

*   Currency symbol(default - **$**).

*   Thousands separator symbol(**.** (period) or **,** (comma)) - The character separating the 1 and the 5: **$1,500**.

*   Currency symbol placement(before or after number).

You can set:

*   Thumbnail size for property images displayed on Properties page.
*   Completely hide hidden attributes when editing properties.

Sets:

*   Labels. Use this menu to rename WP-Property components, for example if you are listing "Real Estate", or "Vehicles"(Singular Property: Default is "Property" and Plural Property: Default is "Properties", will change the label in the navigation menus).

*   Contextual menus item setting - are displayed when a user clicks the "Help" tab in the top right corner of a page. Overview Page Contextual Help: i.e. "Properties"