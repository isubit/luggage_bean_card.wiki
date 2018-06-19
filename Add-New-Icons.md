Luggage_Bean_Card allows card editors to choose an icon for the card label. The module comes with a limited set of icons to choose from, but more can be added in the Block Type UI.

## The Icons

This module is built to use the FontAwesome library (version 4.7.0 https://fontawesome.com/v4.7.0/icons/), and adds icons with `<span class="fa fa-map-marker"></span>`. The library is included with the Suitcase_Interim theme.

## Editing the list of available icons

1. Structure > Block Types > Card > Manage fields

2. Edit the Icon field. 

![Screenshot of the Manage field screen with Edit highlighted](http://i65.tinypic.com/2wrdv0j.png)

3. At the bottom is the Allowed Values list. Each icon is defined with the FontAwesome class name, a vertical pipe `|`, and the icon name that you show to card editors. `fa-icon-name|Display Name`. Get the icon name from the FontAwesome library (https://fontawesome.com/v4.7.0/icons/)

![Screenshot of the allowed values list](http://i66.tinypic.com/14bl5ad.png)

4. Save. Note, this will override the Feature so take care when updating.
