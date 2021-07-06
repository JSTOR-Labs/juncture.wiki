## Text Formatting with Markdown

TODO

## Visual Essay Meta Tags

- **[Config](Visual-Essay-Config-Tag)** - A **Config** tag (`ve-config`) is added to an essay to define essay-specific attributes, metadata, and behaviors. For example, this tag is often used to define a title and banner image for an essay.
- **[Entity](Visual-Essay-Entity-Tag)** - TODO

## Visual Essay Component Tags

- **[Image](Visual-Essay-Image-Tag)** - The **Image** tag (`ve-image`) is used to display an image file (.jpg or .png) in an [International Image Interoperability Framework (IIIF)](https://iiif.io/) viewer.
- **[Map](Visual-Essay-Map-Tag)** - The **Map** tag (`ve-map`) tag can be used to add an interactive map (using the [Leaflet](https://leafletjs.com/) library) to the essay with multiple options provided for custom overlays, including [GeoJSON](https://en.wikipedia.org/wiki/GeoJSON) feature layers and [georeferenced](https://en.wikipedia.org/wiki/Georeferencing) images.  Map overlays are added using the `ve-map-layer` tag.
- **[Map Layer](Visual-Essay-Map-Layer-Tag)** - The **Map Layer** tag (`ve-map-layer`) is used to add an overlay (layer) to an interactive map that is added using the `ve-map` tag.
- **[Plant Specimen](Visual-Essay-Plant-Specimen-Tag)** - The Plant specimen component is used to display a high resolution image for a plant type specimen retrieved from the [Global Plants](https://https://plants.jstor.org) database
