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

The Map object has the following properties:

The Map object supports the following event listeners: