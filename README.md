# Audion Woods Counter

<!-- audion:release -->
<p align="center">
  <a href="https://audion.dev/downloads/woods-counter"><img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0b6db8?style=flat-square&logo=windows&logoColor=white"></a>
  <a href="https://github.com/Tensionix/woods-counter/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/Tensionix/woods-counter?style=flat-square&label=release&color=2a7488"></a>
  <a href="https://github.com/Tensionix/woods-counter/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/Tensionix/woods-counter/total?style=flat-square&label=downloads&color=5fd08a"></a>
  <a href="https://github.com/Tensionix/woods-counter/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/Tensionix/woods-counter?style=flat-square&color=5fd08a&cacheSeconds=3600"></a>
</p>

**Version 0.3.1** · 2026-12-16 · 68.2 MB

- [Direct download](https://dl.audion.dev/woods-counter/0.3.1/Audion_Woods_Counter_v0.3.1_Full.zip) — unmetered, no rate limits
- [Project page](https://audion.dev/downloads/woods-counter) — every version and how to install
- [GitHub release](https://github.com/Tensionix/woods-counter/releases/tag/v0.3.1)

<p align="center"><img src="Docs/screenshot.png" alt="The program window" width="560"></p>

`SHA-256: 1005e2a83c129be342eb47b50a182888c98228599e84115500d004739db34b9d`

---

An **Audion** tool, published by [Tensionix](https://github.com/Tensionix).
<!-- /audion:release -->


[English README](Docs/README_EN.md) · [User Guide](Docs/USER_GUIDE_EN.md) | [Русский README](Docs/README_RU.md) · [Руководство](Docs/USER_GUIDE_RU.md)

Count visible tree crowns in a park or across several plots. Woods places a point at each detected crown centre, draws approximate outlines and calculates density by plot. Review the marks against the original imagery, then export your corrections to MapInfo and CSV. This experimental Windows x64 release runs locally.

## First count

1. Extract the **Full** release archive to a writable folder and run **Start.exe**. The first run downloads Python 3.12 and PyTorch for NVIDIA CUDA or CPU. The repository alone does not include the built window.
2. In **Pictures**, choose a folder of RGB GeoTIFFs or JPG/PNG files with matching MapInfo raster TAB files. Load plot boundaries or draw an outline.
3. Click **Count all**. Review yellow marks and correct missed or merged crowns. Export the results from the count screen.

## Reading the example

CrownMix 81 detected 254 crowns across 26.22 hectares on four PDOK images. The reference count was 243. Errors can cancel across plots, so check individual plots before using the totals. Trees under the canopy may be hidden. Outlines and diameters are estimates.

The screenshot shows Beeldmateriaal Nederland / PDOK 2024 imagery under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with Audion overlays. The archive includes CrownMix 81 and the four base networks. Bring your own imagery. Training datasets, demo rasters and TreeMatch reports are outside the release.

[User guide](Docs/USER_GUIDE_EN.md) · [Validation tables in Russian](Docs/Validation.md) · [Sources](Docs/Sources.md) · [Русский](Docs/README_RU.md)
