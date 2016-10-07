This series of tutorials is intended for web professionals who are customizing WP-Property. Familiarity with PHP and CSS, or the willingness to learn, is necessary. Additionally, an understanding of the WordPress API and templating is very useful.

WordPress inherently supports several “single view” PHP templates – for pages it’s page.php, for posts it’s single.php, and for attachments it’s attachment.php. There are a few more rules, and I strongly advise you to check out the Template Hierarchy documentation.

### Singular Listing Page

The default WP-Property single listing page template is stored in plugins/wp-property/templates/property.php. This PHP template is loaded by WP-Property whenever a single listing listing is being viewed on the front-end. By default a visitor will see the description, list of attributes, and an integrated Google map pinpointing the location of the listing.

Depending on your level of customization, you may be able to simply create a custom style sheet.  If your customization can not be handled by CSS alone, you will need to create a custom PHP template and place it to your theme root folder.

### Property Results / Overview Page
coming shortly.