This page goes into detail how the definition of map layers works in spam.js.

A layer is a specific object in the data array that is passed into the constructor of each class. A typical layer definition looks like the following:

```javascript
{
    features: topojson.feature(d, d.objects["provincias"]),
    static: {
        paintfeature: function(parameters, d) {
            parameters.context.fillStyle = "red"
            parameters.context.fill()
        }
    },
    dynamic: {
        postpaint: function(parameters, hover) {
            if (!hover)
                return
            parameters.context.beginPath()
            parameters.context.lineWidth = 1 / parameters.scale
            parameters.path(hover)
            parameters.context.stroke()
        }
    },
    events: {
        click: function(parameters, d) {
            parameters.map.zoom(d)
        }
    }
}
```

You can see how each layer defines the features it wants to render and then uses different functions to draw them. To understand the general purpose of this split, please read the [top-level README](https://github.com/lukasappelhans/spam.js). You can also define different event handlers.

The following paragraph details the different members each layer definition can have.

#### Properties

<a name="features" href="#features">#</a> **features**: topojson.feature(d, d.objects["map"]).

The TopoJSON FeatureCollection you want to paint.

<a name="static" href="#static">#</a> **static**: object (optional)

The static object can have the following functions.

<a name="prepaint" href="#prepaint">#</a> *prepaint*: function(parameters, d) {}

Fires up before `paintfeature` and is useful for creating elements that only need to be painted once, for example [graticules](http://support.esri.com/en/knowledgebase/GISDictionary/term/graticule).

<a name="paintfeature" href="#paintfeature">#</a> *paintfeature*: function(parameters, d) {}

The main painting event. This is where you can use canvas to paint the stroke of your map or fill it with colors to create a choropleth. This function gets called once for every feature in features.

<a name="postpaint" href="#postpaint">#</a> *postpaint*: function(parameters, d) {}

It gets called once after all calls to `paintfeature` are done. You can use this event to create objects on the top of the map like labels, annotations, circles or bubbles.

<a name="dynamic" href="#dynamic">#</a> **dynamic**: object (optional)

The following functions are used for dynamic painting. These functions get called a lot more often than the static ones, be careful when putting performance critical tasks in there.

Both functions get called when the map needs to be repainted, but the constraints are not touched. For example when the mouse moves over a different feature, these functions be called.

<a name="dynamicprepaint" href="#dynamicprepaint">#</a> *prepaint*: function(parameters, hover) {}

This function gets called before the static image gets painted on the map. This makes it the first thing that gets called after the canvas is cleared. It takes `parameters` and `hover`, which contains the properties of the current hovered object.

<a name="dynamicpostpaint" href="#dynamicpostpaint">#</a> *postpaint*: function(parameters, hover) {}

This function gets called after the static image gets painted. It takes `parameters` and `hover`, which contains the properties of the current hovered object. This is also useful for creating tooltips.

<a name="events" href="#events">#</a> **events**: object (optional)

The following objects are useful to handle events/interactions with the map.

<a name="click" href="#click">#</a> *click*: function(parameters, d) {}

This function gets called everytime the user clicks on the canvas. The 'd' parameter will be the clicked feature or null, in case the click was not on any feature.

<a name="hover" href="#hover">#</a> *hover*: function(parameters, d) {}

This function gets called everytime the hovered feature changes. If the mouse is not over any feature, the 'd' parameter will be null.