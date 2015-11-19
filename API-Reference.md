# API Reference

1. [Introduction](https://github.com/jrgeerdes/osm_webgl/wiki/API-Reference#1-introduction)
2. [Getting Started](https://github.com/jrgeerdes/osm_webgl/wiki/API-Reference#2-getting-started)
3. [Classes](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#3-classes)
    1. [Map](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#31-map)
    2. [RasterMapType](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#32-rastermaptype)
    3. [Point](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#33-point)
    4. [LatLng](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#34-latlng)
    5. [Overlay](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#35-overlay)
    6. [Marker](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#36-marker)
    7. [InfoWindow](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#37-infowindow)
    8. [Line](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#38-line)
    9. [Polygon](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#39-polygon)
    10. [LatLngBounds](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#310-latlngbounds)
4. [Event Handling](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#4-event-handling)
    1. [addEvent](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#41-addevent)
    2. [removeEvent](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#42-removeevent)
    3. [trigger](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#43-trigger)
    4. [addDOMEvent](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#44-adddomevent)
    5. [removeDOMEvent](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#45-removedomevent)
5. [Geometric Utility Methods](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#5-geometric-utility-methods)
    1. [getAngle](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#51-getangle)
    2. [getBearing](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#52-getbearing)
6. [General Utility Methods](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#6-general-utility-methods)
    1. [extendClass](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#61-extendclass)
    2. [createMethodClosure](https://github.com/jrgeerdes/LivingstoneJS/wiki/API-Reference#62-createmethodclosure)

## 1 Introduction

LivingstoneJS is a JavaScript library designed to display OpenStreetMap.org data in a web browser with a programmatic interface reminiscent of - but simpler than - the Google Maps API. It differs from other JavaScript-OSM mashups (e.g., Leaflet) in that it draws the map in a single HTML5 canvas element. Ultimately, our goal is to render the maps utilizing WebGL so as to leverage hardware acceleration on the client.

## 2 Getting Started

To utilize LivingstoneJS on your site, first obtain the source files and host them on your server. Then include the files on your page(s) like so:

```html
<link rel="stylesheet" href="/path/to/css/LivingstoneJS.css" />
<script type="text/javascript" src="/path/to/js/LivingstoneJS.min.js"></script>
```

Alternatively, you may choose to host the human-friendly version of the JavaScript library, which is LivingstoneJS.js.

Once you've included the library and CSS, the following classes and methods are available to you. All public classes and methods are in the window._osm namespace.

## 3 Classes

### 3.1 Map

Example Code:

```javascript
var map = new window._osm.Map('map_el', {
    viewport: {
        center : new window._osm.LatLng(45, -90),
        zoom : 13
    },
    map_type : window._osm.MapType.STREET_MAP
});
```

The Map class is the basic constructor for a map. It accepts two arguments: an HTML element id (or element itself) and an options object. The options object supports the following properties:

| Option Name | Possible Value(s) | Description |
| ----------- | ----------------- | ----------- |
| map_type | valid map type object OR an array of valid map type objects | (required) Sets the map type. In the event that the map_type argument is an array, the various tile layers will be stacked in the order they appear in the array. Default: window._osm.MapType.STREET_MAP |
| viewport | Viewport object | (required) Sets the initial center and zoom. Possible properties: center (LatLng) and zoom (Number) |
| disable_webgl | Boolean | (optional) If set to true or 1, WebGL will not be used. |
| canvas_x_resolution | Number | (optional) Set the horizontal resolution of the canvas element. If not provided, the map will default to screen resolution. |
| canvas_y_resolution | Number | (optional) Set the vertical resolution of the canvas element. If not provided, the map will default to screen resolution. |
| no_zoom_control | Boolean | (optional) If set to true or 1, disables the standard zoom control. |
| background_color | String: Hex or RGB color code | (optional) Sets the color of the map canvas. |
| min_zoom/max_zoom | Number | (optional) Determines the minimum or maximum zoom for the map. |

The constructed Map object has the following methods:

| Method Name | Arguments | Returns | Description |
| ----------- | --------- | ------- | ----------- |
| setMapType | valid map type object/array of valid map type objects | Set the map type to the given type(s). |
| setViewport | viewport object | Set the viewport. Properties of a viewport object include center (LatLng) and zoom (Number). |
| getZoom | N/A | Number | Returns the current zoom level. |
| zoomIn/zoomOut | N/A | N/A | Zooms in or out one level. |
| getMapType | N/A | map type object | Returns the current map type. |
| getCanvas | N/A | canvas element | Returns the HTML canvas element. |
| getContext | N/A | drawing context | Returns the canvas' drawing context, either 2d or webgl. |
| getOffset | N/A | Point | Returns a point containing the map's x and y offset, which is important for drawing stuff on the canvas. |

Although a Map object has numerous properties, most of them are not public. That is, when using the minimized version, they may or may not be exposed. The developer should therefore not rely on their availability.

The Map object supports the following event listeners:

| Event Name | Description |
| ---------- | ----------- |
| click | Fires when a mouse click event fires on the map. |
| map_loaded | Fires when map environment is initialized and the map is open for business. NOTE: This may fire before all of the map tiles have loaded. |
| map_type_changed | Fires when the map type changes. |
| viewport_changed | Fires when the map viewport changes (e.g., zoom, center). |
| map_render | Fires whenever the map is redrawn on the canvas. |
| overlay_added | Fires after an overlay (e.g., marker) is added to the map. |
| overlay_removed | Fires after an overlay (e.g., marker) is removed from the map. |
| drag_start | Fires when a mouse or touch drag begins. |
| drag_end | Fires when a mouse drag ends. |
| mousemove | Fire every time the mouse moves over the map. |
| drag | Fires as the mouse or touch drags. |
| resize | Fires whenever the map is resized. |
| touch_start | Fires when a touch event begins. |
| touch_end | Fires when a touch event ends. |
| zoom_changed | Fires whenever the zoom level changes. |

### 3.2 RasterMapType

RasterMapType is a constructor used to provide basic functionality for any rasterized (i.e., pixel-based) image map type.

Example Code:

```javascript
var map_type = new m['MapType']({
     'max_zoom' : 5,
     'name' : img['fn'],
     'attribution' : 'Copyright 2015, MyDomain.com.'
});
map_type['resolveTileUrl'] = function (x, y, zoom){
     return 'http://mydomain.com/path/to/tile_library/' + x + '_' + y + '_' + z + '.png';
};
```

By utilizing the RasterMapType base class, your map type will automatically inherit the following public methods:

| Method Name | Arguments | Returns | Description |
| ----------- | --------- | ------- | ----------- |
| fromLatLngToPoint | LatLng | Point | When passed a LatLng object, fromLatLngToPoint will convert it to a Point at the current zoom level. |
| fromPointToLatLng | Point | LatLng | When passed a Point object at the current zoom level, fromPointToLatLng will convert it to a LatLng. |
| resolveTileUrl | x (Number), y (Number), zoom (Number) | N/A | resolveTileUrl receives the x and y coordinates of the desired tile, along with the current zoom level, and generates the url for the tile image. |
| setOptions | object | N/A | setOptions allows for the re-setting of options on the fly. For instance, if you wanted to change the min_zoom of the map type, you can pass a new min_zoom value to setOptions. setOptions will recognize any of the options you can pass to the constructor, which are detailed below. |

Your custom map type may override any of these. It MUST override resolveTileUrl if you intend to utilize tiles other than the standard street map. fromLatLngToPoint and fromPointToLatLng must be overridden if your map type utilizes a projection other than the standard Web Mercator.

Take special note of the options object in the example code above. The RasterMapType will recognize the following properties of this object:

| Option Name | Possible Value(s) | Description |
| ----------- | ----------------- | ----------- |
| max_zoom/min_zoom | Number | Sets the maximum or minimum zoom level for the map type. |
| tileHeight | Number | Sets the height in pixels of map tiles. DEFAULT: 256 |
| tileWidth | Number | Sets the width in pixels of map tiles. DEFAULT: 256 |
| attribution | String/HTML Node | Sets the attribution blurb that will be displayed in the lower-right corner of the map. |

In addition to the inherited methods, the following rasterized map types are made available as static properties of the RasterMapType.

| Map Type | Description |
| -------- | ----------- |
| STREET_MAP | OpenStreetMap.org street map |
| TERRAIN | OpenStreetMap.org Hillshading shading* |
| WATERCOLOR | Stamen Watercolor artistic map |
| SATELLITE | Satellite imagery from MapQuest |

* Note that TERRAIN is designed to be a map overlay. I.e., it is really only the terrain shading. So if you want to use this, you'll probably want to use a base map under it such as STREET_MAP. To do this, simply pass an array with the desired tile sets to the map's .setMapType method or via the map constructor's map_type option.

### 3.3 Point

Example Code:

``` javascript
var point = new window._osm.Point(123, 456);
```

Point represents a location in pixel-based coordinates. On the map, these coordinates originate in the upper-left corner of the global map. A Point has two public properties:

| Property Name | Description |
| ------------- | ----------- |
| x | X (horizontal) coordinate. |
| y | Y (vertical) coordinate. |

### 3.4 LatLng

Example Code:

```javascript
var latlng = new window._osm.LatLng(45, -90);
```

LatLng represents a location using latitude and longitude. The constructor accepts two arguments (in the order they're expected):

| Argument | Type | Description |
| -------- | ---- | ----------- |
| lat | Number | (required) Latitudinal coordinate in decimal format. NOTE: Southern latitudes will be represented by negative numbers. |
| lng | Number | (required) Longitudinal coordinate in decimal format. NOTE: Western latitudes will be represented by negative numbers. |

The LatLng object offers two methods which:

| Method Name | Arguments | Returns | Description |
| ----------- | --------- | ------- | ----------- |
| equals | LatLng | Boolean | Returns true if the given LatLng object is has the same coordinates. |
| distanceFrom | LatLng | Number | Returns the distance to the given LatLng object in meters. |

Similarly, the LatLng object will have two properties:

| Property Name | Description |
| ------------- | ----------- |
| lat | Latitudinal coordinate in decimal format. |
| lng | Longitudinal coordinate in decimal format. |

### 3.5 Overlay

Overlay is a base class used for the construction of just about anything that needs to be overlaid on top of the map. It is NOT a constructor in the traditional sense. Rather, to build a custom overlay, use the window._osm.extendClass utility method to build a new class based on the base, as below:

```javascript
function MyCustomOverlay(bounds, opt_options){
    this.bounds = bounds;
    this.setOptions(opt_options);
    this.listeners = {
        'click' : [],
        'mouseover' : [],
        'mouseout' : []
    };
}
window._osm.extendClass(MyCustomOverlay, window._osm.Overlay);
MyCustomOverlay.prototype['draw'] = function(position){
    var context = this.options.map.getContext(),
    center = map.getMapType()[0].fromLatLngToPoint(this.bounds.getCenter()),
    sw = map.getMapType()[0].fromLatLngToPoint(this.bounds.sw),
    radius = Math.abs(center.x - sw.x),
    x = position.x - this.options.map.offsetLeft,
    y = position.y - this.options.map.offsetTop;

    context.save(); // save the current context so we don't mess it up
    
    context.lineWidth = 4;
    context.strokeStyle = 'rgb(0, 200, 0)';
    
    context.beginPath();
    context.arc(x, y, radius / 4, 0, 2 * Math.PI);
    context.stroke();
    
    context.lineWidth = 2;
    context.beginPath();
    context.arc(x, y, radius / 2, 0, 2 * Math.PI);
    context.stroke();
    
    context.lineWidth = 1;
    context.beginPath();
    context.arc(x, y, radius, 0, 2 * Math.PI);
    context.stroke();
    
    context.restore(); // restore the original context so all is well in the world
}

var custom_overlay = new MyCustomOverlay(
    new window._osm.LatLngBounds(
        new window._osm.LatLng(31.6340891, -83.6641644),
        new window._osm.LatLng(51.6340891, -103.6641644)
    ), {
        'map' : map
});
```

By utilizing the Overlay base class, your custom overlay will automatically inherit the following public method:

| Method Name | Arguments | Returns | Description |
| ----------- | --------- | ------- | ----------- |
| setOptions | opt_options (Object) | N/A | Set the overlay's options. The method will iterate through the properties of the supplied opt_options object and set its options accordingly. |

You may choose to override the setOptions method. In either case, your custom overlays will need to include the following methods:

| Method Name | Arguments | Returns | Description |
| ----------- | --------- | ------- | ----------- |
| draw | position (Point) | N/A | (required) draw is a public method which determines where and how to draw the overlay on the map. Assuming that the overlay has a position property (either a single LatLng or an array of LatLng objects), draw will receive the position argument, which will be a Point object providing the pixel coordinates of that position (or the first LatLng in an array). |
| check_for_mousover | MouseEvent | Boolean | (optional) Determines whether the mouse pointer is presently over an overlay. The MouseEvent received as an argument has two properties: e (the DOM mouse event) and latlng (the current LatLng of the mouse pointer). |

When defining a custom overlay, you may also enable event listeners corresponding to any of the events recognized by the Map class. To do this, simply define a listeners object for the overlay, as in the example code above. As the example code indicates, each listener you wish to enable must be represented by an array. This allows for each listener to trigger multiple methods.

### 3.6 Marker

Example Code:

```javascript
var marker = new window._osm.Marker({
    'map' : map,
    'position' : new LatLng(45, -90)
});
```

Marker is a built-in overlay used to indicate locations on the map. The constructor accepts a single options argument which may have the following properties:

| Option Name | Possible Value(s) | Description |
| ----------- | ----------------- | ----------- |
| map | Map | (required) Indicates the map on which the marker shall be placed. |
| position | LatLng | (required) Sets the position of the marker on the map. |
| icon | String/Function | (optional) Sets the icon which will be utilized for this marker. If set to a string, icon will be interpreted as the URL for an image. If set to a function, icon will be called during the marker's draw cycle. In this case, the provided method will be executed in the marker's context (i.e., you will be able to utilize "this" to refer to the marker and so access any of the marker's properties and methods) and passed a Point representing the position of the marker on the map. If the icon option is not provided, the default icon will be used. |
| shape | Array | (optional) In the event of a custom icon, the developer may desire to define a custom shape to determine whether the mouse is over the icon. This shape may be provided in the form of an array of Point objects, each identifying a vertex of the icon shape relative to the marker's position. I.e., points north and west of the marker's position are represented with negative numbers. |
| label | String | (optional) Defines a label to be used on the default marker flag. |
| label_font | String | (optional) Defines the font to be used for the label on the default marker flag. EXAMPLE: '14px Arial' |
| color | String | (optional) With the default marker, defines the color of the flag. May be a hex code or RGB value. |
| flag_stroke_color | String | (optional) With the default marker, defines the color of the stroke outlining the flag. May be a hex code or RGB value. |

In addition to these options, if you define a custom icon, you may include support for your own options.

Markers expose the same basic methods and properties as the base Overlay class.

### 3.7 InfoWindow

Example Code:

```javascript
var infowindow = new window._osm.InfoWindow({
   'overlay' : marker,
   'content' : infowindow_content
});
```

InfoWindow is essentially a callout box designed to provide extended information. The constructor accepts a single options argument which supports the following properties:

| Option Name | Possible Value(s) | Description |
| ----------- | ----------------- | ----------- |
| map | Map | (optional) Sets the map on which the InfoWindow is to be displayed. |
| content | HTML Node | (optional) If provided, this HTML node will be added to the the InfoWindow to display content. |
| position | LatLng | (optional) This sets the position of the InfoWindow on the map. |
| overlay | Overlay | (optional) Sets an overlay to which the InfoWindow will be bound. The position of the overlay will thus determine the map and position of the InfoWindow, and clicks on the overlay will trigger the InfoWindow to open. |

It should be noted that, if the overlay option is provided, map and position will be ignored as both properties will be determined by the overlay to which the InfoWindow is attached.

In addition to the typical Overlay methods, InfoWindow exposes the following public methods:

| Method Name | Argument(s) | Returns | Description |
| ----------- | ----------- | ------- | ----------- |
| open | opt_options (Object) | N/A | Triggers the InfoWindow to appear on the map. opt_options will be passed to the .setOptions() method. |
| close | N/A | N/A | Triggers the InfoWindow to disappear from the map. |
| isOpen | N/A | Boolean | Returns true if the InfoWindow is open. |

The InfoWindow also exposes the following public properties:
| Property Name | Description |
| ------------- | ----------- |
| container | The HTML node containing the InfoWindow. Use DOM methods to access descendants. |

InfoWindow is a special type of overlay in that it is not drawn on the map canvas. Rather, it is comprised of HTML elements superimposed over the canvas at the appropriate coordinates. As such, you can use CSS to determine the appearance of the InfoWindow. The following HTML classes are used to to identify the basic elements of the InfoWindow:

| Class Name | Description |
| ---------- | ----------- |
| LivingstoneJS-infowindow | The entire InfoWindow object, including the base, content, controls, etc. |
| LivingstoneJS-infowindow-base | The stem of the InfoWindow object. |
| LivingstoneJS-infowindow-content | The main portion of the InfoWindow, in which all content will be placed. |
| LivingstoneJS-infowindow-controls | The InfoWindow's control bar, in which the close button is located. |
| LivingstoneJS-infowindow-close | The InfoWindow's close button. |

Because the InfoWindow is comprised of HTML elements, any DOM event is available to it. Use DOM methods to attach 

### 3.8 Line

Example Code:

```javascript
var line = new window._osm.Line({
    'map' : map,
    'position' : [
        new LatLng(44, -89),
        new LatLng(46, -89),
        new LatLng(46, -91),
        new LatLng(44, -91)
    ],
    'stroke_color' : '#00FF00'
});
```

As its name suggests, Line is a line to be drawn on the map. The constructor accepts a single options argument which supports the following properties:

| Option Name | Possible Value(s) | Description |
| ----------- | ----------------- | ----------- |
| map | Map | (required) Sets the map on which the Line will be drawn. |
| position | Array | (required) An array of LatLng objects representing the vertices of the line. NOTE: If the first and last elements in this array are equal, the Line will be considered closed. |
| stroke_width | Number | (optional) The width, in pixels, of the Line's stroke. DEFAULT: 4 |
| stroke_color | String | (optional) The color to be used when drawing the stroke. Acceptable values include hexadecimal codes or RGB values. DEFAULT: RGB(0, 200, 200) |
| stroke_opacity | Number | (optional) The opacity of the line. Acceptable values are 0 - 1. DEFAULT: 1 |
| corner_style | String | (optional) How will the line's vertices be drawn? Acceptable values include miter, round, or bevel. |

In addition to the methods exposed by the Overlay base class, the Line class will expose these additional methods:

| Method Name | Argument(s) | Return Values | Description |
| ----------- | ----------- | ------------- | ----------- |
| extend | LatLng | N/A | Use this to add points to the end of the line, thus extending it. |
| isClosed | N/A | Boolean | Returns true if the start point of the line is equivalent to the end point. |
| contains | LatLng or Point | Boolean | Returns true if the given LatLng or Point is located within the stroke of the line. |

Lines support the following event listeners:

| Event Name | Description |
| ---------- | ----------- |
| click | Fires when the user clicks on the line. |
| mouseover | Fires when the user moves the mouse over the line. |
| mouseout | Fires when the user moves the mouse out of the line. |


### 3.9 Polygon
```javascript
var line = new window._osm.Line({
    'map' : map,
    'position' : [
        new LatLng(44, -89),
        new LatLng(46, -89),
        new LatLng(46, -91),
        new LatLng(44, -91)
    ],
    'stroke_color' : '#00FF00'
});
```

Polygon is an extension of the Line class which can be used to draw filled polygons on the map. The constructor accepts a single options object as an argument. Although the Polygon constructor supports the same basic options as the Line constructor, there are some notable differences and additions:

| Option Name | Possible Value(s) | Description |
| ----------- | ----------------- | ----------- |
| position | Array | The position option may be an array of LatLng objects representing the perimeter of the polygon. Alternatively, it can be an array of arrays of LatLng objects. In this case, the first nested array will be interpreted as the perimeter of the polygon, and all subsequent nested arrays will be interpreted as exclusion zones (i.e., holes within the polygon). |
| fill_color | String | (optional) Sets the color with which the polygon will be filled. Acceptable values include hex color code or RGB value. DEFAULT: RGB(150, 200, 150) |
| fill_opacity | Number | (optional) Sets the opacity of the polygon fill. Acceptable values are 0 - 1. DEFAULT: 1 |

The Polygon class implements all of the methods of the Line class, with one notable difference in functionality:

| Method Name | Argument(s) | Return Values | Description |
| ----------- | ----------- | ------------- | ----------- |
| contains | LatLng or Point | Boolean | In the Polygon class, contains returns true if the given LatLng or Point is contained within the bounds of the polygon or within the stroke of the surrounding line. |

In addition to this change, the Polygon class adds one method:

| Method Name | Argument(s) | Return Values | Description |
| ----------- | ----------- | ------------- | ----------- |
| getArea | N/A | Number | Returns the area of the polygon in square meters. |

### 3.10 LatLngBounds

```javascript
var bounds = new window._osm.LatLngBounds(
    new window._osm.LatLng(44, -89),
    new window._osm.LatLng(46, 91)
);
```

LatLngBounds defines a geographic area of the map defined by southwest-most and northeast-most points. The constructor accepts an arbitrary number of LatLng objects, each of which will be passed in turn to the .extend() method.

An object of the LatLngBounds class exposes the following public methods:

| Method Name | Argument(s) | Return Values | Description |
| ----------- | ----------- | ------------- | ----------- |
| extend | LatLng | N/A | Use the extend method to expand the LatLngBounds object to include the provided LatLng point. |
| contains | LatLng | Boolean | Returns true if the given LatLng object is within the bounds. |

In addition to these methods, LatLngBounds objects have the following properties:

| Property Name | Description |
| ------------- | ----------- |
| sw | LatLng designating the southwest corner of the LatLngBounds. I.e., the lat and lng values of this LatLng will correspond to the minimum lat and lng values of the bounds. |
| ne | LatLng designating the northeast corner of the LatLngBounds. I.e., the lat and lng values of this LatLng will correspond to the maximum lat and lng values of the bounds. |

## 4 Event Handling

Events are key to user interaction. As such, many elements on the map support a variety of event listeners which can be leveraged to implement a wide variety of user interactions. To utilize event listeners, you can use the window._osm.events namespace, which includes a number of methods to add, remove, and manipulate event listeners on the map.

PLEASE NOTE: As stated above, the InfoWindow class is an exception to this rule because it utilizes HTML elements. To assign event listeners to the InfoWindow, please use standard DOM methods and listeners.

The events namespace offers three main methods for dealing with events.

### 4.1 addEvent

Example Code:

```javascript
var click_listener = window._osm.events.addEvent(
    map,
    'click',
    function(){
        alert('You clicked the map!');
    }
);
```

The addEvent method is used to bind an event listener to an object within the mapping environment. It requires three arguments:

| Argument Name | Description |
| ------------- | ----------- |
| context (Object) | Reference to a Map or Overlay object to which the event will be bound. |
| listener (String) | String representing the listener to respond to. E.g., 'click' |
| method (Function) | Function that will be called when the event is fired. |

The addEvent method returns a ListenerReference object which can be used later with the removeEvent method.

### 4.2 removeEvent

Example code:

```javascript
window._osm.events.removeEvent(click_listener);
```

The removeEvent method can be used to unbind an event listener from an object. It receives as its one argument a ListenerReference object as received from the addEvent method. It does not return anything.


### 4.3 trigger

Example Code:

```javascript
window._osm.events.trigger(map, 'click');
```

The trigger method is used to programmatically fire a map event. It requires two arguments:

| Argument Name | Description |
| ------------- | ----------- |
| context (Object) | Reference to a Map or Overlay object on which to trigger the event. |
| listener (String) | The listener to trigger (e.g., click). |

trigger does not return anything.

### 4.4 addDOMEvent

Example Code:

```javascript
var dom_event_listener = window._osm.events.addDOMEvent(
    'click',
    function(){
        alert('You clicked on the page!');
    }
);
```

The addDOMEvent method is utilized to bind a standard DOM event to an HTML node. It accepts the following arguments:

| Argument Name | Description |
| ------------- | ----------- |
| listener (String) | (required) This string designates the type of listener to be added. Please note that it follows W3C standards; therefore, do not provide an "on" prefix. E.g., click. |
| method (Function) | (required) This is a reference to the function which should be called when the event fires. |
| target (HTML node) | (optional) The HTML element to which the listener is to be bound. DEFAULT: window |
| use_capture (Boolean) | (optional) If true, all events of the specified listener will be dispatched to method before being dispatched to any EventTarget. For more information about this behavior, [see the EventTarget.addEventListener documentation on MDN.](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener) DEFAULT: false |

the addDOMEvent method returns a DOMListenerReference object which can later be used with the removeDOMListener method to remove the DOM listener.

### 4.5 removeDOMEvent

Example Code:

```javascript
window._osm.events.removeDOMEvent(dom_event_listener);
```

The removeDOMEvent method removes a DOM event listener. It accepts a single argument: the DOMListenerReference returned by the addDOMEvent method. It does not return anything.

## 5 Geometric Utility Methods

To assist with some basic map-related tasks, the API offers some basic geometric utilities in the window._osm.geometry namespace.

### 5.1 getAngle

```javascript
window._osm.geometry.getAngle(latlng1, latlng2, latlng3);
```

Calculates and returns the angle (in degrees) formed by two line segments intersecting originating at latlng1 and latlng3, respectively, and intersecting at latlng2. The method requires three arguments:

| Argument Name | Description |
| ------------- | ----------- |
| latlng1 (LatLng) | The originating point of segment 1. |
| latlng2 (LatLng) | The point at which both segments intersect. |
| latlng3 (LatLng) | The originating point of segment 2. |

### 5.2 getBearing

```javascript
window._osm.geometry.getBearing(latlng1, latlng2);
```

Calculates and returns the bearing (in degrees) from latlng1 to latlng2. The method requires two arguments:

| Argument Name | Description |
| ------------- | ----------- |
| latlng1 (LatLng) | Originating point. |
| latlng2 (LatLng) | Destination point. |

## 6 General Utility Methods

In addition to the basic map and events functionality, the API offers two utility methods that may be generally helpful.

### 6.1 extendClass

```javascript
function child_class(){
}
window._osm.extendClass(child_class, parent_class);
```

extendClass is used to extend a pre-existing class. For instance, to create a custom Overlay type, you could use this method to inherit the basic functionality of the Overlay class. The method requires two arguments:

| Argument name | Description |
| ------------- | ----------- |
| child_class (Function) | (required) This is a reference to the child class constructor. |
| parent_class (Function) | (required) This is a reference to the parent class constructor. |

### 6.2 createMethodClosure

```javascript
window._osm.createMethodClosure(context, method, args);
```

createMethodClosure creates and returns a method closure which can preserve a snapshot of the current state of a variable. This is especially useful, for example, when dealing with loops. The method accepts three arguments:

| Argument Name | Description |
| ------------- | ----------- |
| context (Object) | (required) The object in which context the method should be executed. (I.e., "this" in the method will apply to context.) |
| method (Function) | (required) The function to be executed. |
| args (Array) | (optional) An array of values which will be passed at runtime as arguments to the method. |

It should be noted that elements of the args array will be passed to method in the order that they were received, and then any additional arguments supplied at execution will be appended to the array.

createMethodClosure returns a method closure, which is essentially a function that encapsulates a "snapshot" of whatever arguments were passed to it.

For more information about method closures and their various uses, [see the Closures documentation on MDN.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)