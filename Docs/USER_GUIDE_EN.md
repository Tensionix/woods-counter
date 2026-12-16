# Audion Woods Counter 0.3.1 · User guide

[Русский](USER_GUIDE_RU.md) · [Overview](README_EN.md)

## Set up the engine

Extract the Full archive to a short, writable path on Windows x64. Open **Start.exe** and confirm the suggested PyTorch build. Use CPU if CUDA is unavailable. The first download is about 0.9 GB for CPU or 3.7 GB for CUDA. Allow about 5 GB or 20 GB of free space respectively. The installer uses python.org, PyPI and download.pytorch.org. Image processing runs locally.

The **Setup** screen can check or repair the environment. The installer may request the Microsoft Visual C++ x64 runtime. If CUDA fails, switch to CPU or check the NVIDIA driver. Keep your work and reports when reinstalling. The default data folder is `Audion Counters Data/Woods Counter` beside the program folder.

## Count the first plot

1. In **Pictures**, select a folder with 8-bit RGB GeoTIFFs or JPG/PNG rasters accompanied by a matching TAB file with a coordinate system. Use one survey per folder. A plain screenshot does not provide ground coordinates.
2. Open a picture and choose **Draw site**. Click the corners, right-click to undo the last vertex and apply the outline. For multiple plots, load polygons from TAB, GeoJSON, GPKG or SHP in **Count**. Check their coordinate system.
3. Choose **Count all**. Woods processes overlapping tiles at approximately 25 cm per pixel. The program reuses completed results. After changing imagery, check the boundary and elevation selections.
4. Review the marked crowns. Yellow marks flag uncertain, touching or edge detections. Green marks also need checking. In **Edit**, left-click to add a centre and right-click to remove the nearest one. To split a merged crown, remove its point and place the correct centres. Manual points without outlines have HasShape=0.
5. Check image coverage and export to MapInfo. Each export creates a new report directory. Keep its files together.

## Read the counts

A centre inside two overlapping plots counts in both rows and once in the unique total. Across images, Woods treats centres closer than 2 m as possible duplicates, favouring manual points, then higher responses. Check closely spaced trees along image seams. Coverage measures raster footprints and does not subtract clouds or internal gaps.

Diameter is the diameter of a circle with the estimated crown area. Size bands default to 4 m and 8 m. A crown centre is not a surveyed trunk position. A tall shrub may produce a false detection. Validate individual plots against local reference counts. See the [validation tables](Validation.md) and [imagery credits](Sources.md).

## Use the map layers

- Open Review.wor for standard symbols or Woods65.wor for the specialised map style. Keep each table's TAB, DAT, MAP and ID files together. TreeID links Trees and Crowns. The tables use EPSG:3857 and include geographic coordinates for the points.
- Plots contains area, coverage and density. Scenes records image footprints. Summary.csv gives plot totals. The checks in audit.json cover table readback, not surveying accuracy.
- Optional elevation rasters use the image stem with _dtm.tif and _dsm.tif suffixes. Heights require aligned surface and terrain data in metres. A value of −9999 means missing data. Height cannot be recovered from RGB alone.

## Models and research

Use CrownMix 81 with your own images. Profiles 82–84 and the ensemble need separate training outputs and ranking.json. The Statistics view reads optional TreeMatch reports. Research datasets and demo photographs are outside this archive. The screenshot uses Beeldmateriaal Nederland / PDOK 2024 imagery under CC BY 4.0 with Audion overlays.
