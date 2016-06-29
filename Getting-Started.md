The idea is to have an MVVM friendly, but not mandated map to work with.  To that end, we have some basic concepts:

The `Discarta:Map` hosts the background map tiling and the individual `Discarta:MapLayer`s.  The idea is that what we consider a map is hosted from the `Discarta:Map` class, but application specific data would be hosted from the `Discarta:MapLayer`.  `Discarta:Map` also controls the current field of view, the displayed geographic extent, and zoom levels.

Items can be placed by `GeoPoint` or `GeoArea`.  Adding a geographically bound image from code behind would be done like this:

    var image = new Image(myImageStream);
    GeoArea area = new GeoArea(90, 180, -90, -180); // north, east, south, west
    Geo.SetArea(image, area);
    // NOTE: Panel.ZIndex is also supported!
    Panel.SetZIndex(image, ImageZOrder);

    Shapes.Add(image);

Your XAML would bind your `IEnumerable` of shapes to it's `ItemSource` property.