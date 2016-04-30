### Constructor

ZoomableCanvasMap takes one parameter object with the same properties as [StaticCanvasMap](StaticCanvasMap). Additionally you can define the following property.

<a name="zoomscale" href="#zoomscale">#</a> **zoomScale**: number (optional)

This should be a number between 0 and 1, it defines how much the map zooms into a polygon. This defaults to 0.5.

```javascript
zoomScale: 0.7
```

### Class members

ZoomableCanvasMap supports the [init](StaticCanvasMap#init) and [paint](StaticCanvasMap#paint) functions of [StaticCanvasMap](StaticCanvasMap). Additionally there is the following function.

<a name="zoom" href="#zoom">#</a> **zoom**: function(feature) {}

This function zooms into the map using the bounds of the given feature. The [zoomScale](#zoomScale) property defines how much.

```javascript
map.zoom(feature)
```