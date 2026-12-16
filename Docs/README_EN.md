# Audion Woods Counter

[English README](README_EN.md) · [User Guide](USER_GUIDE_EN.md) | [Русский README](README_RU.md) · [Руководство](USER_GUIDE_RU.md)

Count visible tree crowns in a park or across several plots. Woods places a point at each detected crown centre, draws approximate outlines and calculates density by plot. Review the marks against the original imagery, then export your corrections to MapInfo and CSV. This experimental Windows x64 release runs locally.

## First count

1. Extract the **Full** release archive to a writable folder and run **Start.exe**. The first run downloads Python 3.12 and PyTorch for NVIDIA CUDA or CPU. The repository alone does not include the built window.
2. In **Pictures**, choose a folder of RGB GeoTIFFs or JPG/PNG files with matching MapInfo raster TAB files. Load plot boundaries or draw an outline.
3. Click **Count all**. Review yellow marks and correct missed or merged crowns. Export the results from the count screen.

## Reading the example

CrownMix 81 detected 254 crowns across 26.22 hectares on four PDOK images. The reference count was 243. Errors can cancel across plots, so check individual plots before using the totals. Trees under the canopy may be hidden. Outlines and diameters are estimates.

The screenshot shows Beeldmateriaal Nederland / PDOK 2024 imagery under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with Audion overlays. The archive includes CrownMix 81 and the four base networks. Bring your own imagery. Training datasets, demo rasters and TreeMatch reports are outside the release.

[User guide](USER_GUIDE_EN.md) · [Validation tables in Russian](Validation.md) · [Sources](Sources.md) · [Русский](README_RU.md)
