### Constructor

The constructor takes one parameter with the following members.

<a name="element" href="#element">#</a> **element**: string

This can be any term that works with d3.select() and is used to lookup the element that is used as the parent of the DOM-elements the spam.js code will create.

```javascript
element: ".container"
```

<a name="width" href="#width">#</a> **width**: number (optional)

Takes a value with the desired width of the map. If width is not specified, spam.js will use the width of the parent element.

```javascript
width: 960
```

<a name="height" href="#height">#</a> **height**: number (optional)

Takes a value with the desired height of the map. If height is not specified, spam.js will automagically define it by using the minimum height needed for the map.

```javascript
height: 500
```

<a name="zoomscale" href="#zoomscale">#</a> **zoomScale**: number (optional)

Takes a value between `0` and `1` which sets the zooming factor of the map. The default value is 0.5.

```javascript
zoomScaleFactor: 0.5
```

<a name="projection" href="#projection">#</a> **projection**: [`d3.geo.projection`](https://github.com/mbostock/d3/wiki/Geo-Projections) (optional)

You can specify a projection to override the default (mercator). Declare it the same way as you would in D3, as it supports the usual stuff (`translate`, `center`, `scale`).

It supports custom projections, so you are able to use a projection from [`d3.geo.projection`](https://github.com/d3/d3-geo-projection/) or [`d3-composite-projections`](https://github.com/rveciana/d3-composite-projections) if you load them before:

```javascript
projection: d3.geo.robinson()
    .translate([960 / 2, 500 / 2])
    .scale(1000)
```

<a name="data" href="#data">#</a> **data**: array

This is an array of objects that define what will be rendered by spam.js. spam.js can render multiple datasets, the first element in the array gets painted first. The only mandatory property is *features* which takes a [FeatureCollection](https://github.com/mbostock/topojson/wiki/API-Reference#feature).

```javascript
data: [{
    property: input,
    property: input
}]
```

You can also nest different objects if you need to paint multiple maps.

```javascript
data: [{
        property: input,
        property: input
    },
    {
        property: input,
        property: input
    }
]
```

##### Properties

TODO Put an example first, to see this in-action.

<a name="features" href="#features">#</a> **features**: topojson.feature(d, d.objects["map"]).

The TopoJSON FeatureCollection you want to paint.

###### static

The following functions are used to construct the static part of the map.

<a name="prepaint" href="#prepaint">#</a> **prepaint**: function(parameters, d) {}

Fires up before `paintfeature` and is useful for creating elements that only need to be painted once, for example [graticules](http://support.esri.com/en/knowledgebase/GISDictionary/term/graticule).

<a name="paintfeature" href="#paintfeature">#</a> **paintfeature**: function(parameters, d) {}

The main painting event. This is where you can use canvas to paint the stroke of your map or fill it with colors to create a choropleth. This function gets called once for every feature in features.

<a name="postpaint" href="#postpaint">#</a> **postpaint**: function(parameters, d) {}

It gets called once after all calls to `paintfeature` are done. You can use this event to create objects on the top of the map like labels, annotations, circles or bubbles.

###### dynamic

The following functions are used for dynamic painting. These functions get called a lot more often than the static ones, be careful when putting performance critical tasks in there.

Both functions get called when the map needs to be repainted, but the constraints are not touched. For example when the mouse moves over a different feature, these functions be called.

<a name="dynamicprepaint" href="#dynamicprepaint">#</a> **prepaint**: function(parameters, hover) {}

This function gets called before the static image gets painted on the map. This makes it the first thing that gets called after the canvas is cleared. It takes `parameters` and `hover`, which contains the properties of the current hovered object.

<a name="dynamicpostpaint" href="#dynamicpostpaint">#</a> **postpaint**: function(parameters, hover) {}

This function gets called after the static image gets painted. It takes `parameters` and `hover`, which contains the properties of the current hovered object. This is also useful for creating tooltips.

<a name="click" href="#click">#</a> **click**: function(parameters, d) {}

This function gets called everytime the user clicks on the canvas. The 'd' parameter will be the clicked feature or null, in case the click was not on any feature.

*test*
**test**
***test***


### Class members

<a name="init" href="#init">#</a> **init**: function() {}

Initializes canvas and paints the initial map. If this function is not called, the canvas will stay empty.

