The core version of WP-Property does not include a user interface for customizing which attributes are displayed when the `[property_overview]` shortcode is used. However, a fairly simple templating system is available to let you customize the templates with some basic knowledge of PHP, CSS & WordPress. This tutorial explains how to correctly use a custom template and manipulate the displayed attributes.

<img src="https://storage.googleapis.com/media.usabilitydynamics.com/2012/03/wp-property-customizing-attributes1.jpg" class="so-widget-image" />

WP-Property’s uses a number of templates to determine how things are displayed on the front-end of your website. The templates are located in `plugins/wp-property/static/views` directory. All the templates available in this directory can be copied into your theme folder, and then modified.

*Be aware, WP-Property always checks your theme directory when looking for a template, so to customize any template, simply create a file with the same name in your theme, and it will be loaded instead.*

In this tutorial we will focus on `property-overview.php`, but making a mental note of the other available templates may be useful later.

### How are templates used?

When using the `[property_overview]` shortcode, the format used to display the property listing on the front-end, is defined in the `property-overview`.

tbc
