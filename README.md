# pixframe

Pick an exact pixel frame (say 1920 x 1080) in any CRS, interactively, and get
the grid that puts every source on it: CRS + extent + dimension.

Live page: https://mdsumner.github.io/pixframe/ (once Pages is enabled)

## What it does

- Pan and zoom imagery under a fixed-aspect frame drawn in the target CRS.
  Type or lock the pixel size; snap the corner to whole pixels.
- Copy the recipe (`gdalwarp`, `gdal raster reproject`, R terra, Python
  rioxarray, or a JSON spec with geotransform and world file) and run it on
  each source. All outputs share one grid, so they stack pixel for pixel.
- Add COG URLs or drop local GeoTIFFs to preview them warped into the frame,
  with opacity sliders for checking registration.
- Export what you see as a GeoTIFF or PNG + world file at exactly the frame
  size.

Single static page, no build step. Serve `index.html` from GitHub Pages or any
web server. It loads OpenLayers, geotiff.js and proj4 from jsDelivr.

## Why

A recurring need in imagery work: several sources, from different sensors at
different resolutions, have to land on one slide or one figure in perfect
register. The output is fixed in pixels (a 1920 x 1080 slide, a 4K panel, a
figure at a set size) and the area of interest is fixed on the ground, but the
tools that crop interactively tend not to think in output pixels, and the
tools that think in output pixels are not interactive.

The observation behind pixframe is that the answer is not an image, it is a
grid:

    crs + extent (xmin, ymin, xmax, ymax) + dimension (ncol, nrow)

Those few numbers are a complete recipe. Any warper can render any source onto
them, at any time, and the results align exactly because they are the same
grid, not because anything was nudged into place afterwards. GDAL has always
worked this way (`-t_srs`, `-te`, `-ts`); what was missing is a comfortable way
to choose the numbers by eye. That is all this page does: the frame is the
device, the pixel size is the cell size, and where you leave the map is the
extent.

The same idea, without the interactive part, is "plot native": size the window
from the device so one cell is one device pixel, and keep the grid that was
drawn. See https://www.hypertidy.org/posts/2024-12-04_plot_native/

### Pixels, then physical size

A frame in pixels becomes a map at a scale once you know how big a pixel is on
the output: scale = pixel size on the ground / pixel size on the device. The
page shows this for a nominal ppi (96 by default). Nominal ppi is rarely the
truth for a real screen or printer, so for work where physical size matters
(wall maps, a touchscreen at true scale) the device needs calibrating:
measure a drawn length, derive real pixels per mm, and feed that back in.

TODO: link the calibration notes and the mostly-headless QGIS render workflow
here once that repo is public.

## Related tools

The grid as an object, without pixels:

- [vaster](https://github.com/hypertidy/vaster) - grid logic from extent and
  dimension alone (R).
- [grout](https://github.com/hypertidy/grout) - tiling schemes over an
  abstract grid (R).
- [odc-geo GeoBox](https://github.com/opendatacube/odc-geo) - the same triple
  as a Python object, used as the load target in odc-stac.
- [geobox-plan](https://github.com/mdsumner/geobox-plan) - a GeoBox-style plan
  table in R.

Warpers that take the grid as given:

- [gdalwarp](https://gdal.org/en/stable/programs/gdalwarp.html) and
  [gdal raster reproject](https://gdal.org/en/stable/programs/gdal_raster_reproject.html)
- terra `project()` with a template raster; rioxarray `rio.reproject()` with
  `shape` and `transform`.

Interactive, in the browser, CRS-aware:

- [ortho-cog-viewer](https://github.com/mdsumner/ortho-cog-viewer) - WebGL2
  COG viewer that reprojects on the fly in any CRS.
- [wgis](https://github.com/mdsumner/wgis) - web GIS where each layer keeps
  its own CRS.
- [lunamap](https://github.com/mdsumner/lunamap) - field mapping with drawing,
  measuring and export.

Desktop routes to a similar result:

- QGIS: Project > Import/Export > Export Map to Image writes a world file and
  lets you set extent and resolution, and print layouts can be scripted for
  fixed-size renders. It is the right tool when cartography (labels, vectors,
  styling) is part of the frame.

## Limits

- Exports from the page are 8-bit RGBA renders of what is on screen. For full
  bit depth, run the recipe on the source data.
- When a layer is warped into a different CRS for preview, zero is treated as
  empty so the corners outside its footprint stay transparent.
- Remote GeoTIFFs need a host that allows CORS and range requests.
- Check a basemap provider's terms before reusing its imagery.

## Licence

MIT
