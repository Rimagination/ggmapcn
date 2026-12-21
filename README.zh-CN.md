<p align="center">
  <img src="man/figures/logo.png" alt="ggmapcn" width="112">
</p>

<div align="center">

# ggmapcn

**简体中文** · [English](./README.md)

**用 R 和 ggplot2 绘制中国地图与世界地图。** 从省级底图开始，沿用同一套图层语法更换投影、叠加海岸线或绘制缓冲区。

[画第一张地图](#画第一张地图) · [绘图案例](#绘图案例) · [数据来源](#数据来源) · [绘图指南](https://rimagination.github.io/ggmapcn/)

</div>

省级底图随包提供。世界地图、地形等较大文件可能需要联网下载。离线使用前请核对[配套数据仓库](https://github.com/Rimagination/ggmapcn-data)。

## 安装

推荐从 CRAN 安装稳定版。

``` r
install.packages("ggmapcn")
```

需要开发版时，改用 GitHub 安装。

``` r
# install.packages("devtools")
devtools::install_github("Rimagination/ggmapcn", force = TRUE)
```

## 画第一张地图

``` r
library(ggplot2)
library(ggmapcn)

ggplot() +
  geom_mapcn() +
  geom_boundary_cn() +
  theme_minimal()
```

<img src="man/figures/README-example-cn-basic-1.png" alt="画第一张地图" width="100%" />

检查省级边界是否叠加在底图上。后续示例沿用这两个已加载的包。

## 绘图案例

### 切换为 Albers 投影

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

<img src="man/figures/README-example-cn-albers-1.png" alt="切换为 Albers 投影" width="100%" />

对比上一张图的轮廓。投影参数由 `geom_mapcn()` 指定。

### 设置陆地边界与海岸线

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

<img src="man/figures/README-example-cn-boundaries-1.png" alt="设置陆地边界与海岸线" width="100%" />

图中应能分辨蓝色海岸线和黑色陆地边界。

### 叠加两层缓冲区

``` r
ggplot() +
  geom_buffer_cn(mainland_dist = 40000) +
  geom_buffer_cn(mainland_dist = 20000, fill = "#BBB3D8") +
  geom_mapcn(fill = "white") +
  geom_boundary_cn() +
  theme_bw()
```

<img src="man/figures/README-example-cn-buffer-1.png" alt="叠加两层缓冲区" width="100%" />

先画较宽的缓冲区，再叠加较窄的色带。

### 绘制世界地图

如缺世界地图图层，先运行 `check_geodata()`。

``` r
ggplot() +
  geom_world(show_ocean = FALSE) +
  theme_bw()
```

<img src="man/figures/README-example-world-1.png" alt="绘制世界地图" width="100%" />

核对国家和海岸线图层。缺少数据时可能需要联网。

## 检查本地数据与字段

`China_sheng.rda` 随包提供，世界地图与地形栅格等大文件通过配套数据仓库按需获取。省级数据中的 `name` 是英文名，`name_cn` 是中文名，`gb` 是来源行政区划代码。旧版本的 `name` 为中文，英文名用 `name_en`。更新脚本时请核对连接字段，市县图层也可能不同。

`check_geodata()` 会在用户指定的 `local_dirs`、更新过的缓存、包内 `extdata` 和旧版数据目录中查找文件。缺失文件可从 jsDelivr 或 GitHub 下载到 `tools::R_user_dir("ggmapcn", "cache")`。函数在有校验值时核验数据，支持失败重试和断点续传。

加载 `ggmapcn` 后，先检查省级文件。

``` r
check_geodata("China_sheng.rda")
```

使用 `geom_world()` 前，可以一次检查需要的三个图层。

``` r
check_geodata(c(
  "world_countries.rda",
  "world_coastlines.rda",
  "world_boundaries.rda"
))
```

若返回 `NA`，先定位缺失文件。无法访问 `cdn.jsdelivr.net` 或 `raw.githubusercontent.com` 时，可手动下载到同一目录并通过 `local_dirs` 指定。

## 数据来源

### 中国行政区划

省、市、县级矢量边界来自[天地图](https://cloudcenter.tianditu.gov.cn/administrativeDivision/)。配套文稿将其标注为与 GS(2024)0650 同源。陆地边界、海岸线和海上界线分别管理。

### 世界地图

配套文稿将世界矢量图层追溯至 Di 等（2025）在《干旱区研究》42(6)，993–1003 的作物虚拟水贸易研究，标注为与 GS(2025)0904 同源。包中提供国家、海岸线和边界图层，支持投影与跨日界线处理。

这些编号指向来源地图，不能当作软件或用户生成地图的审图号。

### 地形与植被

中国高程数据使用 GEBCO_2024（GEBCO Compilation Group，2024）。植被数据为《中国植被图 1:1000000》（中国科学院中国植被图编辑委员会，2007）的 1 km 栅格表达。默认配色参考 Su 等（2020）发表于 *Science Bulletin* 65(13)，1125–1136 的中国植被图更新研究。

## 延伸阅读

[绘图教程](https://rimagination.github.io/ggmapcn/)介绍投影与跨日界线处理、地形栅格叠加、植被图层、地图配色，以及区域地图和全球地图的不同处理方法。

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fggmapcn&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fggmapcn&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fggmapcn&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/ggmapcn">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Fggmapcn&type=date&legend=top-left)
