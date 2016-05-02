spam.js exports two classes: [StaticCanvasMap](StaticCanvasMap) and [ZoomableCanvasMap](ZoomableCanvasMap). The only difference between them is that the latter provides a *zoom*-function which takes a feature as parameter.

For example, this is how a typical static spam.js map looks:

```javascript
d3.json("world-50m.json", function(error, d) {
    topojson.presimplify(d)

    var map = new StaticCanvasMap({
        element: "body",
        width: 960,
        projection: d3.geo.robinson(),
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