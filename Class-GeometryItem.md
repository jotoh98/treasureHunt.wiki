The [GeometryItem](https://github.com/jotoh98/treasureHunt/blob/master/src/main/java/com/treasure/hunt/strategy/geom/GeometryItem.java) class is the rendering and analysis wrapper for an object. It holds 
- a Shapeable or Geometry, 
- the additional information used for analysis (name, description, etc.) as the GeometryType and
- the style for rendering (color, width, etc.) as a GeometryStyle.

To get a new GeometryItem you can construct new instances of GeometryTypes or -Styles.

`new GeometryItem<>(new Geometry(), GeometryType.STANDARD, new GeometryStyle(visible, filled, outlineColor, fillColor, zIndex);`

But for most use cases its sufficient to register a default style for a GeometryType and simply pass the GeometryType.

`
GeometryStyle.registerDefault(GeometryType.BRAND_NEW, new GeometryStyle(...));
new GeometryItem(new Geometry(), GeometryType.BRAND_NEW);
`