<!-- README.md is generated from README.Rmd. Please edit README.Rmd -->

<p align="center">
  <img src="man/figures/logo.png" alt="ggmapcn" width="112">
</p>

<div align="center">

# ggmapcn

[简体中文](./README.zh-CN.md) · **English**

**Draw maps of China and the world in R with ggplot2.** Start with a provincial map. Change its projection, add a coastline or draw a buffer using the same layer syntax.

[First map](#1-basic-map-of-china) · [More examples](#usage-examples) · [Data sources](#data-sources) · [Package guide](https://rimagination.github.io/ggmapcn/)

</div>

The provincial dataset ships with the package. Larger layers, including the world map and elevation rasters, may require a download. Check the [data repository](https://github.com/Rimagination/ggmapcn-data) before working offline.

## Installation

Install the released version from CRAN:

``` r
install.packages("ggmapcn")
```

The development version is also available from GitHub:

``` r
# install.packages("devtools")
devtools::install_github("Rimagination/ggmapcn", force = TRUE)
```

## 1. Basic Map of China

``` r
library(ggplot2)
library(ggmapcn)

ggplot() +
  geom_mapcn() +
  geom_boundary_cn() +
  theme_minimal()
```

<img src="man/figures/README-example-cn-basic-1.png" alt="Figure" width="100%" />

You should see provincial boundaries over the base map. Keep both packages loaded for the next examples.

## Usage Examples

### 2. Custom Projection (Albers)

``` r
ggplot() +
  geom_mapcn(
    crs = "+proj=aea +lat_1=25 +lat_2=47 +lat_0=0 +lon_0=105 +datum=WGS84",
    fill = "white",
    color = "black",
    size = 0.7
  ) +
  geom_boundary_cn() +
  theme_bw()
```

<img src="man/figures/README-example-cn-albers-1.png" alt="Figure" width="100%" />

Compare the outline with the first map. The projection is set in `geom_mapcn()`.

### 3. Adding Mainland Borders and Coastlines

``` r
ggplot() +
  geom_mapcn(fill = NA) +
  geom_boundary_cn(
    mainland_color = "black",
    mainland_size = 0.5,
    coastline_color = "skyblue",
    coastline_size = 0.5
  ) +
  theme_bw()
```

<img src="man/figures/README-example-cn-boundaries-1.png" alt="Figure" width="100%" />

Look for the blue coastline and the black land boundary.

### 4. Buffer Zones

``` r
ggplot() +
  geom_buffer_cn(mainland_dist = 40000) +
  geom_buffer_cn(mainland_dist = 20000, fill = "#BBB3D8") +
  geom_mapcn(fill = "white") +
  geom_boundary_cn() +
  theme_bw()
#> Warning: attribute variables are assumed to be spatially constant throughout
#> all geometries
#> Warning: attribute variables are assumed to be spatially constant throughout
#> all geometries
```

<img src="man/figures/README-example-cn-buffer-1.png" alt="Figure" width="100%" />

The wider buffer is drawn first so the narrower band stays visible.

### 5. World Map (WGS84)

Run `check_geodata()` if required world layers are missing.

``` r
ggplot() +
  geom_world(show_ocean = FALSE) +
  theme_bw()
```

<img src="man/figures/README-example-world-1.png" alt="Figure" width="100%" />

Check the country and coastline layers. Missing data may require network access.

## Data Management with `check_geodata()`

The package's default datasets include `China_sheng.rda`,
`world_countries.rda`, and `gebco_2024_China.tif`. `China_sheng.rda` is
distributed in the installed package. The larger world map and raster files
are supplied through the companion data repository and retrieved as needed.

The provincial dataset uses `name` for English names, `name_cn` for Chinese
names, and `gb` for the source administrative codes. In older versions,
`name` contained Chinese names and the English field was called `name_en`.
Update filters and joins accordingly; city- and county-level fields may differ.

After loading `ggmapcn`, `check_geodata()` automatically:

- searches for existing files in:
  - user-specified `local_dirs`
  - explicitly refreshed copies in the user cache, while their bundled files remain unchanged
  - the package `extdata` directory
  - the user cache and the legacy data directory
- downloads missing files from mirrors (jsDelivr and GitHub) to
  `tools::R_user_dir("ggmapcn", "cache")`, without writing to the installed package
- verifies checksums when available
- retries on failure and supports resume capability
- returns `NA` instead of errors when mirrors cannot be reached

To check and retrieve the provincial dataset:

``` r
check_geodata("China_sheng.rda")
```

To retrieve explicitly the datasets used by `geom_world()`:

``` r
check_geodata(c(
  "world_countries.rda",
  "world_coastlines.rda",
  "world_boundaries.rda"
))
```

If your network cannot access `cdn.jsdelivr.net` or
`raw.githubusercontent.com`, you may manually download the files and
place them in a directory passed to `local_dirs`.

## Data Sources

### China administrative boundaries

Provided by **Tianditu**  
<https://cloudcenter.tianditu.gov.cn/administrativeDivision/>

Province-, prefecture-, and county-level boundaries are prepared for use in
`ggplot2`.

The accompanying manuscript identifies these administrative division vectors
as sharing their source with the Tianditu map GS(2024)0650. Land borders,
coastlines, and maritime boundaries are managed as separate layers.

### World map data

The accompanying manuscript identifies the world vectors as originating from
the data used by Di et al. (2025), *Sustainable dynamics and driving factors of
the global virtual water trade in crops*, *Arid Zone Research*, 42(6), 993–1003,
and sharing their source with world map GS(2025)0904. The package provides
country, coastline, and boundary layers with projection and antimeridian support.

These map identifiers refer to the source maps, rather than approval of the
software or of maps generated with it.

### Elevation and vegetation

The default China elevation layer uses GEBCO_2024 (GEBCO Compilation Group,
2024). The vegetation layer is a 1 km raster representation of *Vegetation Map
of the People's Republic of China 1:1000000* (The Editorial Committee of
Vegetation Map of China, Chinese Academy of Sciences, 2007). Its default colors
follow Su et al. (2020), *An updated vegetation map of China (1:1000000)*,
*Science Bulletin*, 65(13), 1125–1136.

## Learn More

Browse the [package articles](https://rimagination.github.io/ggmapcn/) for tutorials on:

- global projections and antimeridian handling  
- elevation and raster overlays  
- vegetation and environmental data  
- styling world and China maps  
- regional vs. global map workflows

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fggmapcn&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fggmapcn&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fggmapcn&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/ggmapcn">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fggmapcn&type=date&legend=top-left)
