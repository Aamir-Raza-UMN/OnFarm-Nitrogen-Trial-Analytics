# 📊 Data Preprocessing Methodology

This section documents the data collection, preprocessing, feature engineering, and spatial data-integration procedures used in this study:

> **Methods for analyzing on-farm nitrogen trials to support precision management**

The preprocessing framework integrated weather, soil, topographic, remote-sensing, management, and yield-monitor data to generate spatially aligned datasets for subsequent machine-learning and multiscale analyses.

---

## 🔄 Data Preparation Framework

```text
Weather Data
     │
Soil Data
     │
Topographic Data
     │
Remote-Sensing Data
     │
Management Data
     │
Yield-Monitor Data
     │
     ▼
Data Cleaning and Feature Engineering
     │
     ▼
Spatial Alignment and Extraction
     │
     ▼
Point-Level and Grid-Level Analysis Datasets
```

---

# 🌽 1. Yield Data Processing

Corn grain yield was recorded using combine-mounted yield monitors as georeferenced point observations. Raw yield-monitor data were processed before integration with other spatial predictors. The main cleaning steps included:

- Correction of grain-flow and moisture delays
- Removal of observations with grain moisture outside **10-33%**
- Removal of observations collected outside the harvest-speed range of **0.7-8.2 mph**
- Standardization of grain yield to **15.5 % moisture**
- Removal of yield observations outside the site-year mean ± **3 standard deviations**
- Assignment of retained yield observations to their corresponding experimental grids and blocks

Yield-monitor preprocessing in the study was performed using **USDA-ARS Yield Editor 2.0.7** before subsequent spatial processing.

---

# 🚜 2. Nitrogen Management Data

Georeferenced as-applied nitrogen records were compiled for each site-year. As-applied records were spatially compared with the experimental treatment maps to verify:

- Application location
- Applied N rate
- Treatment assignment
- Preplant N application
- Sidedress N application

Invalid or missing application records were excluded before analysis. Two primary N-management variables were calculated.

### Total Nitrogen Rate

```text
TotalN = Preplant N + Sidedress N
```

where `TotalN` represents total applied nitrogen in kg N ha⁻¹.

### Sidedress Nitrogen Ratio

```text
RN = Sidedress N / TotalN
```

where `RN` represents the proportion of total N applied as sidedress.

For experiments without sidedress N application:

```text
RN = 0
```

---

# 🌱 3. Additional Management Variables

Georeferenced machine records were also used to obtain:

- `SeedingRate`
- Treatment identifiers
- Grid identifiers
- Block identifiers
- Site-year identifiers

The principal management features used in the machine-learning dataset are:

```text
TotalN
RN
SeedingRate
```

---

# 🛰️ 4. Remote-Sensing Data

Preplant **PlanetScope imagery (3-m spatial resolution)** was used to characterize spatial variation in soil surface properties.

PlanetScope imagery was acquired on **April 12, 2023** for both study sites and **March 20, 2024** for Site 2.

The **Soil Brightness Index (SBI)** was calculated from the red and green reflectance bands to characterize soil surface brightness:

<p align="center">
<strong>SBI = √[(Red² + Green²) / 2]</strong>
</p>

where:

- **Red** = red-band reflectance (665 nm)
- **Green** = green-band reflectance (565 nm)

SBI was used as a remote-sensing-derived soil predictor in the subsequent machine-learning analysis.

Remote-sensing observations acquired during approximately the **V6–V9 corn growth stages** were also summarized within experimental blocks and grids to support remote sensing and calibration strip (**RSCS**) nitrogen-management treatments.

The primary remote-sensing-derived predictor included in the machine-learning dataset was:

```text
SBI
```

---

# 🌎 5. Soil Data

Soil properties were obtained from the **POLARIS** soil database. POLARIS soil data can be accessed and processed using the **XPolaris** R package: [🔗 XPolaris GitHub Repository](https://github.com/cran/XPolaris) Three soil layers were used:

```text
0–5 cm
5–15 cm
15–30 cm
```

Soil properties were combined using depth-weighted averaging to represent the **0–30 cm soil profile**. The resulting soil variables include:

```text
Sand
Clay
Silt
SOM
BulkDens
pH
SSWC
```

where:

| Variable | Description |
|---|---|
| `Sand` | Sand content (%) |
| `Clay` | Clay content (%) |
| `Silt` | Silt content (%) |
| `SOM` | Soil organic matter (%) |
| `BulkDens` | Soil bulk density (kg m⁻³) |
| `pH` | Soil pH |
| `SSWC` | Saturated soil water content (m³ m⁻³) |

---

# ⛰️ 6. Topographic Data
Topographic attributes were derived from **3-m LiDAR digital elevation models (DEMs)** obtained through **MnTOPO**. DEM data can be accessed from the Minnesota Topographic Data Portal:
[🔗 MnTOPO – Minnesota Topographic Data Portal](https://mntopo.gis.data.mn.gov/) The following terrain variables were derived from the DEM:

```text
RelElev
sTPI
TWI
PlanCurv
ProfCurv
TanCurv
Roughness
TRI
Slope
AspNorth
AspEast
```

### Relative Elevation

Relative elevation was calculated as elevation above the minimum elevation within each field.

```text
RelElev = Elevation - Minimum field elevation
```

### Standardized Topographic Position Index

Topographic Position Index (TPI) represents the difference between the elevation of a location and the mean elevation of its surrounding neighborhood. TPI was standardized using the field-specific standard deviation to obtain:

```text
sTPI
```

### Topographic Wetness Index

Topographic Wetness Index (TWI) represents terrain-controlled potential water accumulation.

```text
TWI = ln(A / tanβ)
```
where:

- `A` = specific catchment area
- `β` = local slope angle

### Aspect Transformation
Because aspect is circular, aspect values were transformed into northness and eastness components:

```text
AspNorth = cos(Aspect)
AspEast  = sin(Aspect)
```

---

# 🌦️ 7. Weather Data

Daily weather data were obtained from **ERA5-Land** through Google Earth Engine. The weather variables included:

- Daily air temperature
- Precipitation
- Solar radiation

Derived weather indicators included:

```text
GDD
CHU
Accumulated precipitation
Mean solar radiation
SDI
AWDR
```

where:

- `GDD` = Growing Degree Days
- `CHU` = Crop Heat Units
- `SDI` = Shannon Diversity Index of precipitation
- `AWDR` = Abundant and Well-Distributed Rainfall Index

Weather variables were summarized for three crop-development periods:

```text
Planting → Remote sensing
Remote sensing → Harvest
Planting → Harvest
```

Long-term weather conditions were also standardized relative to the **1991–2020 climate normal** using:

```text
Z = (X - μ) / σ
```

where:

- `X` = site-year weather value
- `μ` = historical mean
- `σ` = historical standard deviation

---

# 📍 8. Spatial Data Structure and Extraction

Spatial data were organized at three analytical supports: **block, grid, and point levels**. The preprocessing procedure differed according to the intended analytical objective so that treatment comparison, spatial prediction, and machine-learning model development were performed at an appropriate spatial support.

<p align="center">
  <img src="Spatial%20Data.png" alt="Spatial data structure and extraction workflow" width="900">
</p>

<p align="center">
  <em>Figure: Spatial data structure and extraction workflow used for block-, grid-, and point-level analyses.</em>
</p>

### (a) Block and Treatment-Grid Structure

Each experimental block consisted of multiple treatment grids representing different nitrogen-management treatments. Cleaned georeferenced yield-monitor observations were assigned to their corresponding treatment grids and experimental blocks. This spatial structure was retained to support locally matched comparisons among N treatments under similar field conditions.

For block-based analysis, yield observations within each treatment grid were aggregated by **block × treatment** to obtain representative observed grain yield and applied N values. These data were subsequently used for observed treatment comparisons and evaluation of model-predicted block-level responses.

### (b) Grid Buffer Removal

To reduce potential contamination from adjacent treatments, machine turning, treatment transitions, and boundary effects, buffer areas were removed before block- and grid-level spatial aggregation. Approximately **3–5 m across the machine swath** and **9–15 m along the travel direction** were excluded from each treatment grid. Only the retained interior portion of the grid was used in subsequent analyses. The retained grid areas were used to summarize:

- Cleaned yield-monitor observations
- Nitrogen-management information
- Soil properties
- Topographic attributes
- Remote-sensing variables
- Other spatially referenced predictors

For block-based analysis, retained yield observations were aggregated by treatment within each block. For grid-based analysis, predictor variables were summarized within the retained grid area to generate representative grid-level environmental and management conditions. The resulting grid-level dataset was subsequently used for:

- Independent model evaluation
- Spatial yield prediction
- Yield–N response simulation
- Grid-specific AONR estimation
- Grid-specific EONR estimation
- Precision nitrogen management evaluation

### (c) Point-Support Spatial Extraction

For machine-learning model development and validation, cleaned yield-monitor observations were treated as point-level response observations. A **3-m-radius circular extraction mask** was centered on each retained yield-monitor point. Within each mask, spatially corresponding predictor information was extracted from soil, topographic, remote-sensing, and management layers. The extracted predictor values were linked with the corresponding yield observation to construct the point-level machine-learning dataset. This procedure was used to improve spatial correspondence between the yield response and its associated environmental and management predictors.

The principal variables included:

| Category | Variables |
|---|---|
| **Response** | Yield |
| **Management** | TotalN, RN, SeedingRate |
| **Remote sensing** | SBI |
| **Soil** | Sand, Clay, Silt, SOM, BulkDens, pH, SSWC |
| **Topography** | RelElev, sTPI, TWI, Slope, PlanCurv, ProfCurv, TanCurv, Roughness, TRI, AspNorth, AspEast |
| **Spatial identifiers** | Site, Year, BlockID, GridID |

### Analytical Role of Each Spatial Level

The three spatial datasets supported different components of the analytical framework:

| Spatial level | Data representation | Primary purpose |
|---|---|---|
| **Block** | Treatment observations aggregated within experimental blocks | Observed treatment comparison |
| **Grid** | Spatially summarized environmental and management predictors | Spatial ML prediction and yield–N response fitting |
| **Point** | Predictor values extracted within a 3-m radius around yield-monitor observations | ML model development and validation |

The overall spatial workflow can be summarized as:

```text
Experimental Blocks and Treatment Grids
                 │
        ┌────────┼────────┐
        │        │        │
        ▼        ▼        ▼
      Block     Grid     Point
      data      data      data
        │        │        │
        ▼        ▼        ▼
   Observed    Spatial    ML model
  treatment      ML     development
 comparison   prediction     and
                 and      validation
              response
               fitting
```

This multilevel spatial structure allowed the same on-farm experiment to support **observed treatment evaluation at the block level, spatial prediction and N-response estimation at the grid level, and machine-learning model development and validation at the point level**.

---

## (a) Block and Treatment-Grid Structure

Each experimental block contained multiple treatment grids representing different N-management treatments. Georeferenced yield-monitor observations were assigned to their corresponding:

```text
Site
   │
   ▼
Block
   │
   ▼
Treatment Grid
   │
   ▼
Yield-monitor points

---

# 🧩 9. Point-Level Dataset

The extracted spatial variables were merged with cleaned yield observations to construct the point-level dataset used for machine-learning model development and validation. A typical analysis-ready dataset contains variables such as:

```text
Site
Year
BlockID
GridID
Yield
TotalN
RN
SeedingRate
SBI
Sand
Clay
Silt
SOM
BulkDens
pH
SSWC
RelElev
sTPI
TWI
PlanCurv
ProfCurv
TanCurv
Roughness
TRI
Slope
AspNorth
AspEast
```

Additional site-year or weather variables may be included where required by the analytical workflow.

---

# 🗂️ 10. Grid-Level Dataset

Predictor variables were also summarized within each retained experimental grid. The resulting grid-level dataset provides one set of representative predictor values for each grid and is used as an independent spatial dataset for model evaluation and subsequent nitrogen-response simulation.

```text
Point-level observations
        │
        ├── Model development
        └── Model validation

Grid-level summaries
        │
        └── Independent model evaluation
             and N-response simulation
```

---

# 📐 11. Block-Level Data Preparation

For block-based analyses, edge buffers were removed to reduce contamination between neighboring treatments and machine passes. The study used approximately:

```text
3–5 m   across the machine swath
9–15 m  along the travel direction
```

Retained yield-monitor observations were then aggregated by:

```text
Block × Treatment
```

to obtain representative observed yield and applied N values for each treatment within each block.

---

# 📦 Expected Outputs

The preprocessing workflow generates analysis-ready datasets for subsequent repository components.

### Point-Level Dataset

Used by:

```text
../02_machine_learning/
```

for model training and validation.

### Grid-Level Dataset

Used for:

```text
Independent model evaluation
Grid-specific yield prediction
Yield–N response simulation
AONR estimation
EONR estimation
```

### Block-Level Dataset

Used by:

```text
../04_multiscale_analysis/
```

for observed and predicted block-level treatment comparisons.

---

# ⚠️ Data Quality Checks

Before passing processed datasets to subsequent analyses, verify that:

- Coordinate reference systems are consistent among spatial layers.
- Grid and block identifiers are correctly assigned.
- Nitrogen application rates match treatment records.
- Preplant and sidedress N are not double counted.
- `TotalN` equals the sum of preplant and sidedress N.
- `RN` is calculated correctly.
- Yield observations have passed all cleaning criteria.
- Soil-depth averages are calculated consistently.
- Raster layers have compatible spatial reference information.
- Missing or invalid records are identified before modeling.
- Duplicate observations are removed where appropriate.
- Predictor variable names remain consistent across site-years.

---

# 🔒 Data Availability

The original datasets used in the study are **not included in this repository**.

The datasets are owned by participating farmers and cannot be publicly distributed because of privacy and data-sharing restrictions.

This directory therefore contains **data-processing scripts only**. Users should provide their own appropriately formatted input data when adapting the workflow.

---

# ➡️ Next Step

After completing data preprocessing, the prepared point- and grid-level datasets are passed to:

```text
../02_machine_learning/
```

for individual machine-learning, stacking ensemble, and causal machine-learning analyses.

---

[⬅️ Back to Main Repository](../README.md)
