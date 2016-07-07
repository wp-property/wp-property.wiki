This is showcase and some notes of the ‘Main’ tab located in WP-Property Settings.

[<img src="https://storage.googleapis.com/media.usabilitydynamics.com/2012/02/ef830e27-property-main-tab.png" class="so-widget-image" width="972" height="570" />]![](https://storage.googleapis.com/media.usabilitydynamics.com/2016/07/property-main-tab.jpg)

### Default Property Page

The page you want to use as the base of all your properties’ URLs, as well as the page to display the property search results.  For example, if the URL of your property page is http://usabilitydynamics.com/**real\_estate/**, then you properties will have the URLs of http://usabilitydynamics.com/real\_estate/**property\_name**/

WP-Property will work without a selected page, and will create a dynamic “property” page.  However, we recommend selecting a real page since using the default setting can cause issues with certain themes because WP-Property has to attempt to guess what the page template should look like.

### Address Attribute

Tells WP-Property which attribute you use for addresses, and uses the values stored in that attribute to get geographical information, such as coordinates, via Google Maps API, when a property is saved or updated.  If you notice that maps are not displaying on your site, it is likely that you have the wrong attribute, or no attribute, selected for the Address Attribute setting.

This is how address attribute will looks on editing single property page

[<img src="https://storage.googleapis.com/media.usabilitydynamics.com/2012/02/690d5fdc-address-attribute.png" class="so-widget-image" width="825" height="511" />]

-   After update of the property or after the property is being published address is validating.  You can also revalidate all addresses in Settings/Help tab
-   There is also smart Manual Coordinates option. So you can set coordinates directly on map by dragging the map marker to the required place.

### Localize address in any custom language

You can add any custom language via “wpp\_google\_maps\_localizations” filter. For example:

`add_filter( "wpp_google_maps_localizations", function( $data ) { $data[ 'zh-TW' ] = 'Chinese';return $data; } );`

### Default Phone number

In order to show default Phone number you will need to add attribute with phone\_number slug in Settings/Developer tab. Value which you set up on this page will be populated in all properties.

[<img src="https://storage.googleapis.com/media.usabilitydynamics.com/2012/02/ef830e27-property-main-tab.png" class="so-widget-image" width="972" height="570" />]: //storage.googleapis.com/media.usabilitydynamics.com/2012/02/ef830e27-property-main-tab.png
[<img src="https://storage.googleapis.com/media.usabilitydynamics.com/2012/02/690d5fdc-address-attribute.png" class="so-widget-image" width="825" height="511" />]: //storage.googleapis.com/media.usabilitydynamics.com/2012/02/690d5fdc-address-attribute.png

**Advanced Options**
*  Enable Legacy Features. If checked deprecated features will be enabled. E.g.: Child Properties and Featured Properties Widgets, etc
*  Enable 'Falls Under' deep depth. Allows to set child Property as parent.
*  Disable WordPress update_post_caches() function. This may solve Out of Memory issues if you have a lot of Properties.
*  Enable developer mode - some extra information displayed via Firebug console. 
*  Disable "on-the-fly" image regeneration. Enabling this option may cause performance issues.

