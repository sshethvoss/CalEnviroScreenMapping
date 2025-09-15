# CalEnviroScreenMapping
# Atmospheric Gases & CalEnviroScreen Mapping (R)

This script shows how to:

* pull **NOAA/GML** surface flask records for **methane (CH₄)** and **carbon dioxide (CO₂)** and visualize trends with **ggplot2**, and
* download and map the **CalEnviroScreen 4.0** shapefile with **leaflet** (choropleth by impact percentile).

You’ll load time-series data from URLs, wrangle headers, facet by month, and render an interactive map shaded by `CIscoreP`.

---

## Contents

* [Data sources](#data-sources)
* [Prerequisites](#prerequisites)
* [Quick start](#quick-start)
* [What the script does](#what-the-script-does)
* [Save/share outputs](#saveshare-outputs)
* [Troubleshooting](#troubleshooting)
* [Suggested repo layout](#suggested-repo-layout)
* [Attribution & license](#attribution--license)

---

## Data sources

* **NOAA/GML surface flask monthly data**

  * CH₄ at **ALT** (Alert, Canada): `.../ch4_alt_surface-flask_1_ccgg_month.txt`
  * CO₂ at **ASK** (Assekrem, Algeria): `.../co2_ask_surface-flask_1_ccgg_month.txt`
    (Files include a long header; you’ll skip lines to reach tabular data.)
* **CalEnviroScreen 4.0 shapefile** (OEHHA, California): zip contains census-tract polygons with attributes including `CIscoreP` (percentile).

> Note on units: NOAA GML **CO₂ is typically in ppm** for flask records, while **CH₄ is typically in ppb**. Adjust axis labels accordingly (the script’s CO₂ label says “ppb”—change to “ppm” to be correct).

---

## Prerequisites

* R (≥ 4.1 recommended)
* Packages:

  ```r
  install.packages(c("tidyverse", "sf", "leaflet", "downloader", "readr"))
  ```

  (Optional) for HTML export: `htmlwidgets`

For reproducibility:

```r
install.packages("renv")
renv::init()
```

---

## Quick start

1. Open the project in RStudio (or your IDE).
2. Run the script top-to-bottom. It will:

   * fetch and plot CH₄ (ALT) and CO₂ (ASK) time series, and
   * download/unzip CalEnviroScreen 4.0 and render a leaflet choropleth by `CIscoreP`.

---

## What the script does

### 1) Load NOAA CH₄ (ALT) and plot a trend

```r
URL.ALT.CH4 <- "https://gml.noaa.gov/aftp/data/trace_gases/ch4/flask/surface/txt/ch4_alt_surface-flask_1_ccgg_month.txt"

# Header length can vary; 70 works as of writing
ALT.CH4 <- readr::read_table(URL.ALT.CH4, skip = 70)

colnames(ALT.CH4) <- c("site","year","month","value")
ALT.CH4 |>
  dplyr::mutate(decimal.Date = year + month/12) |>
  ggplot2::ggplot(aes(decimal.Date, value)) +
  ggplot2::geom_point() +
  ggplot2::geom_line(alpha = 0.6) +
  ggplot2::geom_smooth() +
  ggplot2::theme_bw() +
  ggplot2::labs(x = "Year", y = "Methane concentration (ppb)",
                title = "Alert, Canada — Methane trend")
```

### 2) Load NOAA CO₂ (ASK), facet by month

```r
URL.ASK.CO2 <- "https://gml.noaa.gov/aftp/data/trace_gases/co2/flask/surface/txt/co2_ask_surface-flask_1_ccgg_month.txt"
ASK.CO2 <- readr::read_table(URL.ASK.CO2, skip = 68)

colnames(ASK.CO2) <- c("site","year","month","value","BLANK1","BLANK2")

ASK.CO2 |>
  dplyr::mutate(decimal.Date = year + month/12) |>
  ggplot2::ggplot(aes(decimal.Date, value)) +
  ggplot2::facet_wrap(~ month) +
  ggplot2::geom_point() +
  ggplot2::geom_line(alpha = 0.6) +
  ggplot2::geom_smooth() +
  ggplot2::theme_bw() +
  ggplot2::labs(x = "Year", y = "CO2 concentration (ppm)",  # adjust to ppm
                title = "Assekrem, Algeria — CO₂ trend")
```

### 3) Explore network ZIP (optional sampling)

```r
Network.URL <- "https://gml.noaa.gov/aftp/data/trace_gases/ch4/flask/surface/ch4_surface-flask_1_ccgg_ASCIItext.zip"
download.file(Network.URL, destfile = "NOAA_CH4.zip")
unzipped.files <- unzip("NOAA_CH4.zip")

# Read a few files with a larger header (e.g., skip = 160)
data1  <- readr::read_table(unzipped.files[1],   skip = 160)
data5  <- readr::read_table(unzipped.files[5],   skip = 160)
data32 <- readr::read_table(unzipped.files[32],  skip = 160)
data107<- readr::read_table(unzipped.files[107], skip = 160)
```

### 4) Download & map CalEnviroScreen 4.0 (leaflet choropleth)

```r
CalEJ.URL <- "https://oehha.ca.gov/media/downloads/calenviroscreen/document/calenviroscreen40shpf2021shp.zip"

# Cross-platform download: base R
download.file(CalEJ.URL, "CalEJ.zip", mode = "wb")

# If needed:
# downloader::download(CalEJ.URL, "CalEJ.zip", mode = "curl")  # macOS
# downloader::download(CalEJ.URL, "CalEJ.zip", mode = "wb")    # Windows

unzip("CalEJ.zip", exdir = "CalEJ_shapefiles")
CalEJ4 <- sf::read_sf("CalEJ_shapefiles") |>
  sf::st_transform("+proj=longlat +ellps=WGS84 +datum=WGS84") |>
  dplyr::filter(CIscoreP >= 0)

palEJ <- leaflet::colorNumeric(palette = "YlOrBr", domain = CalEJ4$CIscoreP)

leaflet::leaflet(data = CalEJ4) |>
  leaflet::addTiles() |>
  leaflet::addPolygons(stroke = FALSE,
                       fillColor = ~palEJ(CIscoreP),
                       fillOpacity = 0.8) |>
  leaflet::addLegend(pal = palEJ,
                     title = "CalEnviroScreen Impact (%)",
                     values = ~CIscoreP)
```

---

## Save/share outputs

* **Save plots**:

  ```r
  ggsave("alt_ch4_trend.png", width = 8, height = 4, dpi = 300)
  ggsave("ask_co2_facet.png", width = 10, height = 6, dpi = 300)
  ```

* **Export leaflet as HTML**:

  ```r
  install.packages("htmlwidgets"); library(htmlwidgets)

  m <- leaflet::leaflet(CalEJ4) |>
    leaflet::addTiles() |>
    leaflet::addPolygons(stroke = FALSE,
                         fillColor = ~palEJ(CIscoreP),
                         fillOpacity = 0.8) |>
    leaflet::addLegend(pal = palEJ, title = "CalEnviroScreen Impact (%)", values = ~CIscoreP)

  saveWidget(m, file = "CalEJ4_map.html", selfcontained = TRUE)
  ```

  Host via GitHub Pages (place in `docs/`) or Netlify/Vercel.

---

## Troubleshooting

* **Header length / `skip` value**
  NOAA file headers occasionally change. If `read_table(..., skip = 70)` fails, try 68–72 and inspect `readr::problems()`.

* **Column names**
  After reading, standardize names:

  ```r
  names(df) <- tolower(names(df))
  ```

* **Units**
  Confirm units from file headers. Typically: **CO₂ ppm**, **CH₄ ppb**. Fix plot labels to match.

* **Windows downloads**
  Use `mode = "wb"` for binary zips. On macOS, `mode = "curl"` via `downloader::download` can help behind proxies.

* **CRS for Leaflet**
  Use WGS84 (long/lat). The script already transforms:

  ```r
  st_transform("+proj=longlat +ellps=WGS84 +datum=WGS84")
  ```

* **Shapefile directory**
  `read_sf("CalEJ_shapefiles")` auto-detects the layer when the folder contains `.shp/.dbf/.shx/.prj`. If multiple layers exist, pass `layer = "<name>"`.

---

## Suggested repo layout

```
.
├── data/                         # optional cache (gitignore large/raw files)
├── outputs/
│   ├── alt_ch4_trend.png
│   ├── ask_co2_facet.png
│   └── CalEJ4_map.html
├── scripts/
│   └── gases_calenviroscreen.R
├── docs/                         # for GitHub Pages (optional)
│   └── CalEJ4_map.html
├── README.md
└── renv.lock                     # if using renv
```

---

## Attribution & license

* **Data**: NOAA Global Monitoring Laboratory (GML) surface flask program (CH₄/CO₂); OEHHA CalEnviroScreen 4.0.
* **Code**: MIT License (add a `LICENSE` file if you intend open licensing).
  If you publish or present, please credit the data providers and this repository.
