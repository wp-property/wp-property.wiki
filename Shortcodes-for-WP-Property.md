## WP-Property Premium Features Shortcode Cheatsheet

This page is a summary of the shortcodes available in the WP-Property Premium Features. Shortcodes are a WordPress technique which makes it easy to insert advanced content into your website. A shortcode placed in the back-end will display related content on the front-end. For example, with WP-Property installed, simply placing this Property Search shortcode **[property_search]** into your page will draw a Property Search Form on the front-end of the website! It's that easy! Developers can [learn more about WordPress shortcodes here](http://codex.wordpress.org/Shortcode_API).

## About Attributes

Attributes describe specific characteristics of your properties, such as price or address. Attributes can be accessed and manipulated with shortcode. On the [WP-Property Developer tab]([To learn more about Developer Tab, click here](http://www.usabilitydynamics.com/tutorials/wp-property-help/wp-property-settings-developer-tab)), you are able to edit default property attributes or create any attribute you can think of.
* * *

## PDF Flyer Shortcode (Premium)

The PDF flyer is an add-on that generates PDF version of your property. Links to the PDF flyer can be inserted into a post content, property content, or a text widget. The plugin will automatically link to the PDF flyer of the property that is currently being displayed.

_Example: Returns html link to the PDF Flyer you can use:_

**`[property_flyer]`**

_Example: Returns html link to the PDF Flyer with a custom title:_

**`[property_flyer title='PDF Flyer']`**

_Example: Returns the raw URL to the PDF Flyer (for use in custom html):_

**`[property_flyer urlonly='yes']`**

_Example: For the use with a custom CSS class:_

****`[property_flyer class='custom_css_class']`****

_Example: Returns url_to_custom_image with a link to the PDF Flyer:_

****`[property_flyer image='url_to_custom_image']`****

| Shortcode | Type | Default | Description |
| --- | --- | --- | --- |
| title | string | PDF Flyer | Returns html link to the PDF Flyer with a custom title. |
| urlonly | yes/no | yes | Returns the raw URL to the PDF FLyer (for use in custom html). |
| class | string | custom_css_class | For use with a custom CSS class |
| image | string | url_to_custom_image | Returns url_to_custom_image with a link to the PDF Flyer |

Settings can be found under Properties/PDF Lists page, which can be enabled on Properties/Settings PDF page.

**`[wpp_pdf_list]`**

_Example: Returns a formatted HTML link to the PDF List:_

**`[wpp_pdf_list name='list_name']`**

_Example: Returns html link to the PDF List with custom title:_

**`[wpp_pdf_list name='list_name' title='PDF Flyer']`**

_Example: Returns raw URL to the PDF List (for use in custom html):_

**`[wpp_pdf_list name='list_name' urlonly='yes']`**

_Example: For use with a custom CSS class:_

**`[wpp_pdf_list name='list_name' class='custom_css_class']`**

_Example: Returns url_to_custom_image with a link to the PDF List:_

**`[wpp_pdf_list name='list_name' image='url_to_custom_image']`**

## Super Map Shortcodes (add-on)

Super Map is an “overview” map of either all your properties. They follow the same rules as [property_overview] shortcodes.  You can [see the supermap in action here](http://denali.usabilitydynamics.com). Or you can see a [few example of the supermap here](http://denali.usabilitydynamics.com/supermap).

The most basic configuration for the supermap is to simply show all the properties:

**`[supermap]`**

If you want to display the filter, and narrow the listings down to properties with over 2 bathrooms, do the following:

**`[supermap bedrooms=all bathrooms=2+]`**

Or, don’t filter down any properties initially, but allow the user to filter down by bathrooms, price, bedrooms and area.

**`[supermap bedrooms=all bathrooms=all price=all area=all]`**

| Shortcode | Type | Default | Description |
| --- | --- | --- | --- |
| hide_sidebar | true/false | false | Toggles the sidebar that displays a list of returned properties and a search filter. |
| map_width | number | 450px | Map width, in pixels. |
| map_height | number | 450px | Map height in pixels. |
| zoom | number | calculated automatically based on results | Sets map zoom. |
| center_on |  | calculated automatically based on results | Sets center coordinates. |
| show_areas | string | all | Slug of area which you can add on Supermap tab (Settings). Just add to shortcode attribute show_areas=all to draw all areas on the map. Also You can use area's slugs to show them on the map, like as show_areas=new_york,washington |
| per_page | number | 10 | Property quantity per page. |
| starting_row | number | 0 | Sets starting row. |
| pagination | on/off | on | Switches pagination. |
| sort_by | string | menu_order | Sets sorting by any of your property attributes. |
| sort_order | ASC/DESC | ASC | Sets sort order. |

## Slideshow Shortcode (Premium)

The Slideshow Premium Feature comes with two types of slideshows; the Global and the Property Slideshows. Each type of slideshow is initiated by a distinct shortcode (as seen in the tabs at left), but they otherwise use the same shortcodes, as found in Code Table 8.

Global Slideshow shortcode is typically  used on the home page, but could be used anywhere.  The images displayed here are taken from the selection you have made on the Properties -> Slideshow page.

**`[global_slideshow]`**

Typically to be used on a property page, as it displays all the images that have been dragged over into the property-specific slideshow selection pane.  However, the shortcode could be used virtually anywhere as long as you pass the id attribute into it specifying a particular property.

**`[property_slideshow]`**

**`[property_slideshow class='my_custom_class']`**

| Shortcode | Type | Default | Description |
| --- | --- | --- | --- |
| effect | string(sliceDown, sliceDownLeft, sliceUp, sliceUpLeft, sliceUpDown, sliceUpDownLeft, fold, fade, random, slideInRight, slideInLeft, boxRamdom, boxRain, boxRainReverse, boxRainGrow, boxRainGrowReverse) | fade | To get a full list of available effects, check out the [Nivo Slider Usage page](http://nivo.dev7studios.com/#usage). |
| slices | number | 5 | Sets slices number. |
| animation_speed | number in milliseconds | 500 | Sets animation speed. |
| pause_time | number in milliseconds | 5000 | Sets pause time. |
| show_side_
navigation | true/false | true | Switches side navigation. |
| show_side_
navigation_on_
hover_only | true/false | false | Sets side navigation to display only on hover. |
| show_pagination_
buttons | true/false | true | Switches pagination buttons. |
| image_size | string | As it is set on Properties/Settings/Slideshow tab | Sets image size. You can use size names from Properties/Settings/Display tab. |
| caption_opacity | number, 0 - 1 | 1 | Sets caption opacity. |

## Property Gallery Shortcode (Premium)

This shortcode is used to modify the Property Gallery.

**`[property_gallery]`**

| Shortcode | Type | Default | Description |
| --- | --- | --- | --- |
| width | number | auto | Sets image width. |
| height | number | auto | Sets image height. |
| autoplay | true/false | false | Switches autoplay. |
| transition | string | fade | Switches transition. |
| enforce_
minimum_
image_width | true/false | true | Enforces minimum image width. |
| debug | true/false | false | Sets debug. |
| thumb_size | string | Property Settings configuration (thumbnail) | Sets thumbnail size. |
| image_size | string | Property Settings configuration (medium) | Sets image size. |
| hide_if_
no_images | true/false | false | Switches gallery off if there is no images. |
| large_size | string | Property Settings configuration (large) | Sets large image size. |
| show_info | true/false | true | Switches info displaying. |
| carousel | true/false | true | Switches carousel displaying. |
| image_crop | true/false | true | Switches image crop. |
| image_pan | true/false | true | Switches image pan. |
| theme | string | classic/galleria.classic.min.js | Sets theme. |
| element | string | 'wpp_gallery_' . rand(1000,9999) | Sets element. |

## Front-End Property Submission (FEPS) Shortcode (Premium)

If you want to display a property submission form for homes in a certain neighborhood, you can place the FEPS form into the content of the parent (neighborhood) property like so:
**`[wpp_feps_form form=name_of_form detect_parent=true map_height=300]`**

On a pending property a body class is added for styling, which is: feps-pending  wpp_[post_status]
Pending pages use the same front-end templates as regular properties, and will load conditional property-type templates if they exist.  Below is the the load order of templates based on specificity:

*   your_theme/property-pending.php
*   your_theme/property-pending-[property-type].php
*   your_theme/property-[property-type].php
*   your_theme/property.php

So if your property type is called "Single Family Home", then the property type slug is single_familly_home, and the template would be: property-single-family-home.php

**Notifications:**

Using the WP-CRM plugin you can create custom notifications for all sorts of events, to include FEPS actions.
Additional Trigger Actions in CRM -> Settings -> Notifications will appear if WP-Property FEPS, and WP-CRM, are installed. They can be used to set up FEPS action user notifications.

| Shortcode | Type | Default | Description |
| --- | --- | --- | --- |
| form | string | none
(required) | The slug of the FEPS form, this is required to identify which form must be displayed. |
| parent_id | number | none | Use to set the parent ID of all the submitted properties. This works well if you want to group all the submitted properties under a parent. For example, if you want to allow visitors to submit condos that below to a certain neighborhood, you would create the neighborhood properties, then place FEPS forms into their content. |
| detect_parent | true/false | true | If set to “true”, the form will automatically detect if it is displayed on a property page, and use the current property as parent for newly added properties. If parent_id is set, detect parent does not do anything. |
| map_height | number | 450px | Sets the height of the address map, in pixels. |
| template | string | none | If you would like to use your own template for displaying the property form, you may do so by passing a template name. For example, if you pass ‘my_layout’ the actual PHP template would need to be named feps_my_layout.php, and be located in your theme, or child theme, folder. |
| not_found_text | string | Requested FEPS form not found. | This is the text to display when the form is not found, this is only needed if a form has been deleted, but shortcodes still reference it throughout your site. |

| Actions | Shortcodes | Description |
| --- | --- | --- |
| Pending Property Approve
 | [user_email] | Email where to send notification |
|  | [display_name] | User's name |
|  | [url] | Property url |
|  | [title] | Property title |
| Pending Property Added | [user_email] | Email where to send notification |
|  | [pending_url] | Pending Property url |
|  | [title] | Property title |
| Pending Account Approved | [user_email] | Email where to send notification |
|  | [user_login] | User's login |
|  | [site_url] | Current site url |

## Agent Module Shortcode (Premium)

Agent module is a premium feature that lets you create agents and associate them with various properties. Once an associate is made, you can also display agent-specific properties.  To view an agent's properties, pass the **wpp_agents** argument into property_overview with the ID of the agent. Example:

**`[property_overview wpp_agents='1']`**

Although agent information is typically displayed using the Agent Widget you can also insert it into page content using a shortcode:

**`[agent_card agent_id=1]`**

If you create custom agent fields in the Agent tab, you can use the **fields** argument to display them:

**`[agent_card agent_id=1 fields="agent_image,phone_number"]`**

**`[agent_card agent_id=1 fields=agent_image,display_name,user_email,widget_bio,full_bio,flyer_content,phone_number,email]`**

Of no **user_id** or **agent_id** are passed into shortcode, the program will attempt to load the agents attached to the currently viewed property.

| Attribute | Description |
| --- | --- |
| agent_id | Sets agent. |
| agent_image | Switches Agent Image displaying. |
| display_name | Switches agent's name displaying. |
| user_email | Switches user's email displaying. |
| widget_bio | Switches widget bio text displaying. |
| full_bio | Switches full bio text displaying. |
| flyer_content | Switches flyer writeup text displaying. |
| phone_number | Switches phone number displaying. |
| email | Switches agent's email displaying. |