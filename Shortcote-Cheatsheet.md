
This page is a summary of the shortcodes available in WP-Property. Shortcodes are a WordPress technique which makes it easy to insert advanced content into your website. A shortcode placed in the back-end will display related content on the front-end. For example, with WP-Property installed, simply placing this Property Search shortcode **[property_search]** into your page will draw a Property Search Form on the front-end of the website! It's that easy! WP-Property **Premium Feature shortcodes** can be found on the [WP-Property Premium Features Shortcode Cheatsheet](https://www.usabilitydynamics.com/?tutorials=wp-property-help/wp-property-premium-features-shortcode-cheat-sheet). Developers can [learn more about WordPress shortcodes here](http://codex.wordpress.org/Shortcode_API).

## About Attributes

Attributes describe specific characteristics of your properties, such as price or address. Attributes can be accessed and manipulated with shortcode. On the [WP-Property Developer tab](https://usabilitydynamics.com/tutorials/wp-property-help/wp-property-settings-developer-tab//), you are able to edit default property attributes, plus create any custom attribute you would like.

* * *

Property Overview shortcode is used to display a list of properties.  In it's most basic form, it will return all the published properties on your site:

`[property_overview]`

More advanced things can be set by combining multiple attributes together.  For instance, to list all properties with either one or three bathrooms and with anywhere from two to four bedrooms:

`[property_overview bathrooms=1,3 bedrooms=2-4]`

You can also specify certain settings in the shortcode, such as the number of results you want to display per page:

`[property_overview bathrooms=1,3 bedrooms=2-4 per_page=10]`

## Featured Overview

To display list of featured properties on your site you can use following shortcode</div>

`[property_overview featured=true]`


## Sorting

By default "Menu Order" is used to sort properties.  However, you can also sort by using almost any other attribute.  The first step is to turn the sorter on, like so: `[property_overview sorter=on]` To set the order, use the **sort_by** option, the two possible options are ASC and DESC, which stand for ascending and descending, respectively.  In the following example we sort by price, with the highest price on top. `[property_overview sorter=on sort_by=price sort_order=DESC]`

You can sort your properties overview by:

*   `date ( post_date ). Date when property was added.`
*   `property title (post_title). Title of the property.`
*   `modified date ( post_modified ). Date of last update.`
*   `random ( random ). Random order.`
*   `menu order ( menu_order ). Sort your properties manually. See option on Edit Property page.`
*   `property attribute ( price, bedrooms, bathrooms, area, etc ).`


## Address Attributes

Address-related attributes deserve a special mention. When you save or update a property, Google validates the address, and loads the country, country_code, state, state_code, city, county, route, street_number, postal_code into their own attributes. These attributes can be used to filter or "query" your properties. For example, the following shortcode will load all properties in the state of New York, if you add that attribute to Property Attributes tab on Properties/Settings/Developer page.

`[property_overview state_code=NY]`


## Dynamic Attributes

Certain values will be dynamically replaced by WP-Property. Specifically, 'post_id', ‘post_parent’ and ‘property_type’ are replaceable.

A practical example would be if you want to list all the listings that are a child of the current property:

`[property_overview post_parent=post_id]`

Or, if you want to list all listings that are children of the same parent (i.e. siblings) of the current property:

`[property_overview post_parent=post_parent]`

In other words, the Dynamic Attributes will automatically adjust your query based on the currently viewed property.

### Custom Templates

You can use the **template** option to load a particular layout template for results.  Typically you, or your developer, would create a custom template using PHP, a grid layout for instance, and save it into your theme directory.  So if your custom template is called property-overview-andys-awesome-template.php you would use it like so:

`[property_overview template=andys-awesome-template]`

Alternatively, the property gallery can also be called as a template from [property_overview] shortcode. Example:

`[property_overview template=property_gallery featured=true]`


If you use ‘property_gallery’ as a template, you can pass new options to into the shortcode to configure the template. See [Property Gallery shortcode](https://www.usabilitydynamics.com/tutorials/wp-property-help/wp-property-premium-features-shortcode-cheat-sheet) for a full list of options.

| Shortcode | Type | Default | Description |
| --- | --- | --- | --- |
| show_children | boolean | Property Settings configuration | Switches children property displaying. |
| child_properties_title | string | Floor plans at location | Renames child properties tittle. |
| fancybox_preview | boolean | Property Settings configuration | Switches fancybox preview. |
| bottom_pagination_flag | boolean | Property Settings configuration | Switches bottom pagination flag. |
| thumbnail_size | string | Settings configuration | Sets thumbnail size. |
| sort_by_text | string | “Sort By:” | Renames “Sort By:” text. |
| sort_by | attribute string | menu_order | Sets sorting by attribute. |
| sort_order | ASC/DESC | ASC | Sets sort order. |
| template | string | PHP template name | Sets layout using template. |
| sorter_type | buttons, dropdown, none | buttons | Sets sorter type. |
| pagination | on/off | on | Switches on pagination. |
| pagination_type | string | 'slider' or 'numeric'
Depends which of them set in Settings/Display tab. | New installation will have enabled 'numeric' pagination by default. |
| per_page | number | 10 | Property quantity per page. |
| starting_row | number | 0 | Sets starting row. |
| detail_button | string | none | Names detail button. |
| hide_count | boolean | false | Will hide the “10 found.” text. |
| in_new_window | boolean | false | Will open result in new window. |
| strict_search | boolean | false | Provides strict search |
| property_id or ID | number | none | Will show particular property, which id is set |
