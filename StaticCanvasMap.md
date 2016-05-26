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

<a name="projection" href="#projection">#</a> **projection**: [d3.geo.projection](https://github.com/mbostock/d3/wiki/Geo-Projections) (optional)

You can specify a projection to override the default (mercator). Declare it the same way as you would in D3, as it supports the usual stuff (`translate`, `center`, `scale`).

It supports custom projections, so you are able to use a projection from [`d3.geo.projection`](https://github.com/d3/d3-geo-projection/) or [`d3-composite-projections`](https://github.com/rveciana/d3-composite-projections) if you load them before ([live example](http://bl.ocks.org/martgnz/d8bc3d6c29e712e3255f095671a51967)): 

```javascript
projection: d3.geo.robinson()
    .translate([960 / 2, 500 / 2])
    .scale(1000)
```

You can get the projection inside the painting methods with `parameters.projection`. This is useful to paint projection borders ([example](http://bl.ocks.org/martgnz/42a335b8b01f5f7e8dc35f0eef9365a6)).

<a name="data" href="#data">#</a> **data**: array

This is an array of objects that define what will be rendered by spam.js. spam.js can render multiple layers, the first element in the array gets painted first. The only mandatory property is *features* which takes a [FeatureCollection](https://github.com/mbostock/topojson/wiki/API-Reference#feature).

```javascript
data: [{
    property: input,
    property: input
}]
```

You can also nest different objects if you need to paint multiple maps ([live example](http://bl.ocks.org/martgnz/77b3b5a94e3146e92425636e66776ab7)):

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

You can get into more detail about the definition [here](Layers).

### Class members

<a name="init" href="#init">#</a> **init**: function() {}

Initializes canvas and paints the initial map. If this function is not called, the canvas will stay empty.

<a name="paint" href="#paint">#</a> **paint**: function() {}

Repaints the map. This will not call the static functions of the [layer](Layers) definition, but instead will render the static part from a saved image.

