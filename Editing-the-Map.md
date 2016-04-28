# Google Maps
This project uses JavaScript and SVG images. The application itself uses the [Google Maps JavaScript API v3](https://developers.google.com/maps/documentation/javascript/) with an SVG image file containing all layers (lots and icons). [Inkscape](https://inkscape.org/) is recommended as a visual interface to the SVG file, make sure to save as **Optimized SVG** when using it.

### Stylesheets
* **map.css** - Default css loaded on most browsers
* **map-mobile.css** - Used when a mobile browser is detected, make sure to update both of these since there is no inheritance
* **map-print.css** - Used when printing a map (hides buttons and things)

### Layers
* Open [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg)
* **Add a layer**
  * Create a new \<g> tag inside of the \<svg> tag for the layer, give this \<g> tag the class **layer** and an id to use within the **googlemap.html** file
  * Place all of the layer content inside of this \<g> tag
  * In **googlemap.html** add an \<input> element to correspond to this new layer, give it the same id as the one you gave to the **layer** \<g> tag, and give it the attribute **onclick="updateLayer(this);"**
* **Remove a layer**
  * Delete the **layer** \<g> tag that corresponds to the layer you want to remove
  * In **googlemap.html** delete the \<input> element that corresponds to the layer
* **Make a layer unusable but keep its data**
  * In **googlemap.html** delete the \<input> element that corresponds to the layer only
    * Since all layers are hidden on page load, this layer will not be usable until you want it to be

### Icons
* Open [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg)
* **Add a new icon type**
  * Within the **defs** \<g> tag, add a shape or group of shapes for the icon
  * Give the topmost shape or \<g> tag the class **icon**, and give it an id to use for its later instances
    * Make sure that the topmost element of the icon contains no transformations
  * Create a new \<g> tag outside of the **defs** \<g> tag, but still within the \<svg> tag, to hold the instances of this icon. Give this \<g> tag the class **layer** and an id to use within the **googlemap.html** file
  * In **googlemap.html** add an \<input> element to correspond to this new icon layer, give it the same id as the one you gave to the **layer** \<g> tag, and give it the attribute **onclick="updateLayer(this);"**
* **Add a new instance of an icon**
  * Locate the \<g> tag you wish to add an icon instance to
  * Within this \<g> tag, create a \<use> element for each instance of the icon you need, and use the **xlink:href='#id'** attribute (replacing 'id' with your id) to link it to the proper icon
* **Remove an icon type**
  * Within the **defs** \<g> tag, remove the shape or group which correspond to the icon
  * Outside of the **defs** \<g> tag, remove the **layer** \<g> tag containing all **use** elements that reference this icon
  * In **googlemap.html** remove the \<input> element corresponding to this icon
* **Remove an instance of an icon**
  * Locate the **layer** \<g> tag which holds all instances of the icon
  * Delete the \<use> element corresponding to the icon instance you want deleted

### Lots
* Open [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg)
* Locate the **layer** \<g> tag you wish to edit (red, yellow, metered, etc)
* **Add a lot**
  * Add an SVG shape or group with shapes that represent the lot to the **layer** \<g> tag
  * Give the topmost element of the lot (single shape, or \<g> tag) an id of **lot#** where # is the number of the lot if it has one (this way it will be usable in the direction drop down menus)
  * Within the **map.js initialize()** method, add the lot to the **lots** array with all relevant info
    * Current format: **lots['lot#'] = {name: 'lot name', metered: bool, twentyFour: bool, handicapped: bool, motorcycle: bool, color: 'lot color', zoom: zoom_value}**
    * This functionality should be moved into either the SVG file itself, or into a database table, at a later date
* **Remove a lot**
  * Delete the SVG shape or group of shapes that represents the lot from the **layer** \<g> tag
  * Delete the entry for this lot from the **lots** array in the **map.js initialize()** method

### Buildings
* Open [map.js](https://github.com/umts/ParkingMap/blob/gh-pages/javascripts/map.js)
* **Add a new building**
  * Within the **initialize()** method, add the building to the **buildings** array with its name and latitude-longitude location
    * Current format: **buildings.push({name: "building name", location: new google.maps.LatLng(lat_val, long_val)})**
  * If you do not have the latitude-longitude values of a building:
    * Add the building to the **unkownBuildings** array
      * Current format: **unkownBuildings.push({name: "building name", location: "address, city, state"}**
    * Run the **fullGeocodeByName()** or **fullGeocodeByAddress** method to let google parse the building names (if it has them) or addresses into latitude-longitude locations
    * Once this has completed, run the **writeArray()** method to print to the console a preformatted list of the buildings to be added to the **buildings** array
      * This is done to limit the amount of calls to Googles geolocation webservice since that has hard limits on calls/second and calls/day, and we don't want that to break in production
    * Double check that all latitude-longitude values given are correct, if any are incorrect you can try running the other **fullGeocode** method
* **Remove a building**
  * Within the **initialize()** method, remove the entry in the **buildings** array corresponding to the building you wish to remove