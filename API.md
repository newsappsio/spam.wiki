spam.js exports two classes: [StaticCanvasMap](StaticCanvasMap) and [ZoomableCanvasMap](ZoomableCanvasMap). The only difference between them is that the latter provides a *zoom*-function which takes a feature as parameter.

For example, this is how a typical static spam.js map looks:

```javascript
d3.json("world-50m.json", function(error, d) {
    topojson.presimplify(d)

    var map = new StaticCanvasMap({
        element: "body",
        data: [
            {
                features: topojson.feature(d, d.objects["countries"]),
                static: {
                    prepaint: function(parameters) {
                       // prepaint code (graticules, legends...)
                    },
                    paintfeature: function(parameters, d) {
                        // painting code (fill and map stroke)
                    },
                    postpaint: function(parameters, d) {
                        // postpaint code (labels and data visualization: bubbles, circles, etc)
                    }
                },
                dynamic: {
                    postpaint: function(parameters, hover) {
                        // dynamic code (tooltips, etc)
                    }
                }
            }
        ]
    })
    map.init()
})
```

And this is how you define a zoomable map:

```javascript
d3.json("world-50m.json", function(error, d) {
    topojson.presimplify(d)

    var map = new ZoomableCanvasMap({
        element: "body",
        data: [
            {
                features: topojson.feature(d, d.objects["countries"]),
                static: {
                    prepaint: function(parameters) {
                       // prepaint code (graticules, legends...)
                    },
                    paintfeature: function(parameters, d) {
                        // painting code (fill and map stroke)
                    },
                    postpaint: function(parameters, d) {
                        // postpaint code (labels and data visualization: bubbles, circles, etc)
                    }
                },
                dynamic: {
                    postpaint: function(parameters, hover) {
                        // dynamic code (tooltips, etc)
                    }
                },
                click: function(parameters, d) {
                    // click code here (zoom)
                }
            }
        ]
    })
    map.init()
})
```

spam.js is mostly an abstraction layer for painting and event handling, so you're free to customise your maps. For example, having multiple objects in the `data` definition allows to paint multiple features on the same canvas. Or firing a click event on a static map for creating [extravagant interactions](http://bl.ocks.org/martgnz/1b731e38bd106c0c4028819cf812da5e).