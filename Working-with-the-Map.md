This project uses JavaScript and SVG images. The application itself uses the [Google Maps JavaScript API v3](https://developers.google.com/maps/documentation/javascript/) with an SVG image file containing all layers (lots and icons).
* In [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg) there is an extra `<g>` tag which links to a screencap from google maps that you can use when positioning items.  It should stay disabled when accessing the page itself, while being visible when editing. There are 3 levels of detail, if you need a higher resolution file change it to realmap2.png or realmap.png, but make sure it is either not present or set to realmap3.png before merging into the umts repo
* [Inkscape](https://inkscape.org/) is recommended as a visual interface to the SVG file
  * Make sure to save as **Optimized SVG** when using it
  * Double check that all image links are still relative `<image id="iconmotorcycle" width="36" xlink:href="iconmotorcycle.svg" height="36" y="-18" x="-18" class="icon"/>`. Inkscape likes to convert these to absolute paths when saving

### Stylesheets
* **map.css** - Default css loaded on most browsers
* **map-mobile.css** - Used when a mobile browser is detected, make sure to update both of these since there is no inheritance
* **map-print.css** - Used when printing a map (hides buttons and things)

### Layers
* **Add a layer**
  * In [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg)
    * Create a new `<g>` tag inside of the `<svg` tag and after the `<g id="defs"` to hold the layer
    * Give this `<g>` tag the class **layer** and a unique and useful id (coloredlayer, numberlayer, etc)
    * Place all of the required layer content inside of this `<g>` tag
  * In [index.html](https://github.com/umts/ParkingMap/blob/gh-pages/index.html#L75)
    * Add an `<li>` element to correspond to this new layer, based off of the existing inputs and nested appropriately
    * Make sure to give the `<li>` element the **parentCheckBox** class if it has children inputs, and the **childCheckBox** class if it is a child of a parent input
    * Give the `<li>` the same id as the one you gave to the **layer** `<g>` tag previously
    * Set **onclick="updateLayer(this);"** in the `<li>` element
* **Remove a layer**
  * In [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg)
    * Delete the **layer** `<g>` tag that corresponds to the layer you want to remove
  * In [index.html](https://github.com/umts/ParkingMap/blob/gh-pages/index.html#L75)
    * Delete the `<li>` element that corresponds to the layer
* **Make a layer unusable but keep its data**
  * In [index.html](https://github.com/umts/ParkingMap/blob/gh-pages/index.html#L75)
    * Delete the `<li>` element that corresponds to the layer only (Since all layers are hidden on page load, this layer will not be usable until you want it to be)

### Icons
* **Add a new icon type**
  * In [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg)
    * Within the `<g id="defs">` tag, add a shape, group of shapes, or image for the icon
      * If using an image, follow the format of the other images and place the linked file in the root folder
    * Ensure the topmost tag for your icon has the class **icon** and give it a unique and useful id (iconmotorcycle, iconhandicapped, etc)
    * Make sure that the topmost element of the icon contains no transformations and is centered on the top left corner (ex: `width="36" height="36" y="-18" x="-18"`)
    * Create a new layer as above to hold instances of this icon
* **Add a new instance of an icon**
  * In [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg)
    * Locate the `<g>` tag for the layer you wish to add an icon instance to
    * Within this `<g>` tag, create a `<use>` tag for each instance of the icon you need, and use the **xlink:href='#id'** attribute (replacing 'id' with your id) to link it to the proper icon
    * If using inkscape, you can easily clone an existing instance of the icon and move it to the correct location, just make sure it stayed in the correct `<g>` tag
* **Remove an icon type**
  * In [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg)
    * Within the `<g id="defs">` tag, remove the shape, group, or image which corresponds to the icon
    * Remove the layer corresponding to this icon as above
* **Remove an instance of an icon**
  * In [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg)
    * Locate the **layer** `<g>` tag which holds all instances of the icon
    * Delete the `<use>` element corresponding to the icon instance you want deleted
    * If using inkscape this can easily be done by selecting the appropriate instance and just hitting delete

### Lots
* **Add a lot**
  * In [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg)
    * Locate the **layer** `<g>` tag you wish to edit (redlayer, yellowlayer, etc)
    * Add an SVG shape or group with shapes that represent the lot to the **layer** `<g>` tag
    * Give the topmost element of the lot (single shape, or `<g>` tag) an id of **lot#** where # is the number of the lot if it has one (this way it will be usable in the direction drop down menus)
  * In [map.js initialize()](https://github.com/umts/ParkingMap/blob/gh-pages/javascripts/map.js#L113)
    * Add the lot to the **lots** array with all relevant info
    * Format: `lots['lot#'] = {name: 'lot name', metered: bool, handicapped: bool, motorcycle: bool, color: 'color', zoom: zoom_value}`
    * Zoom affects how far the map will zoom when the lot is clicked or selected from the directions tab, 16 is recommened for most lots
      * This functionality should be moved into either the SVG file itself, or into a database table, at a later date
* **Centering a lot**
  * By default, when selecting a lot from the directions tab the map will use the center of the shape or group
  * This can be changed by adding a path in the lots `<g>` tag with the class **center**. Doing so will cause the center of this path to be used, generally you want to place this inside one of the sublots to treat it as the main lot
  * Ex:
```
    <g id="lot32" class="lot">
      <path id="path278" d="m1724.5,3155.7,133.7-38.784,36.876,112.41-132.93,42.644z"/>
      <path id="path280" d="m1681.5,3166.7,43.31,133.26-37.647,13.659-89.62-51.973-20.323-64.299z"/>
      <path id="path282" class="center" fill="#e9afaf" transform="translate(-4,-6)" d="m1820.5,3184.4a12.486,12.486,0,1,1,-24.971,0,12.486,12.486,0,1,1,24.971,0z"/>
     </g>
```
* **Remove a lot**
  * In [all.svg](https://github.com/umts/ParkingMap/blob/gh-pages/all.svg)
    * Locate the **layer** `<g>` tag you wish to edit (red, yellow, metered, etc)
    * Delete the SVG shape or group of shapes that represents the lot from the **layer** `<g>` tag
  * In [map.js initialize()](https://github.com/umts/ParkingMap/blob/gh-pages/javascripts/map.js#L113)
    * Delete the entry for this lot from the **lots** array

### Buildings
* **Add a new building**
  * In [map.js initialize()](https://github.com/umts/ParkingMap/blob/gh-pages/javascripts/map.js#L276)
    * Add the building to the **buildings** array with its name and latitude-longitude location
    * Format: `buildings.push({name: "building name", location: new google.maps.LatLng(lat_val, long_val)})`
    * If you do not have the latitude-longitude values of a building:
      * Add the building to the **unknownBuildings** array
      * Format: `unknownBuildings.push({name: "building name", location: "address, city, state"}`
      * Run the `fullGeocodeByName()` or `fullGeocodeByAddress` method to let google parse the building names (if it has them) or addresses into latitude-longitude locations
      * Once this has completed, run the `writeArray()` method to print to the console a preformatted list of the buildings to be added to the **buildings** array
        * This is done to limit the amount of calls to Googles geolocation webservice since that has hard limits on calls/second and calls/day, and we don't want that to break in production
      * Double check that all latitude-longitude values given are correct, if any are incorrect you can try running the other `fullGeocode` method
      * Remove the building from the **unknownBuildings** array after you are done
* **Remove a building**
  * In [map.js initialize()](https://github.com/umts/ParkingMap/blob/gh-pages/javascripts/map.js#L276)
    * Remove the entry in the **buildings** array corresponding to the building you wish to remove