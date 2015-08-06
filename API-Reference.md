# API Reference

## 1. Introduction

OSM_WebGL is a JavaScript library designed to display OpenStreetMap.org data in a web browser with a programmatic interface reminiscent of - but simpler than - the Google Maps API. It differs from other JavaScript-OSM mashups (e.g., Leaflet) in that it draws the map in a single HTML5 canvas element. Ultimately, our goal is to render the maps utilizing WebGL so as to leverage hardware acceleration on the client.

## 2. Getting Started

To utilize OSM_WebGL on your site, first obtain the source files and host them on your server. Then include the files on your page(s) like so:

```html
<link rel="stylesheet" href="/path/to/css/osm_webgl.css" />
<script type="text/javascript" src="/path/to/js/osm_webgl.min.js"></script>
```

Alternatively, you may choose to host the human-friendly version of the JavaScript library, which is osm_webgl.js.

Once you've included the library and CSS, the following classes and methods are available to you. All public classes and methods are in the window._osm namespace.

## 3. Classes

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
| map_type | valid map type object | (required) Sets the map type. Default: window._osm.MapType.STREET_MAP |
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
| setMapType | valid map type object | Set the map type to the given type. |
| setViewport | viewport object | Set the viewport. Properties of a viewport object include center (LatLng) and zoom (Number). |
| getZoom | N/A | Number | Returns the current zoom level. |
| zoomIn/zoomOut | N/A | N/A | Zooms in or out one level. |
| getMapType | N/A | map type object | Returns the current map type. |
| getCanvas | N/A | canvas element | Returns the HTML canvas element. |
| getContext | N/A | drawing context | Returns the canvas' drawing context, either 2d or webgl. |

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

### 3.2 MapType

### 3.3 Point

### 3.4 LatLng

### 3.5 Overlay

### 3.6 Marker

### 3.7 InfoWindow

### 3.8 Line

### 3.9 Polygon

### 3.10 events

## 4. Utility Methods

### 4.1 addDOMListener

### 4.2 removeDOMListener

