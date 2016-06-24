## Property Overview Shortcode

### Property Overview Shortcode

Property Overview shortcode is used to display a list of properties.  In it's most basic form, it will return all the published properties on your site:

`[property_overview]`

More advanced things can be set by combining multiple attributes together.  For instance, to list all properties with either one or three bathrooms and with anywhere from two to four bedrooms:

`[property_overview bathrooms=1,3 bedrooms=2-4]`

You can also specify certain settings in the shortcode, such as the number of results you want to display per page:

`[property_overview bathrooms=1,3 bedrooms=2-4 per_page=10]`