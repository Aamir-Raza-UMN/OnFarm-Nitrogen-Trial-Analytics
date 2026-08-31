# 🌽 OnFarm-Nitrogen-Trial-Analytics

<p align="center">
  <img src="Figures/PAC_UMN.png" alt="University of Minnesota Precision Agriculture Center" height="200">
</p>

## Methods for Analyzing On-Farm Nitrogen Trials to Support Precision Management

This repository contains the analytical workflow developed for the study:

> **Methods for analyzing on-farm nitrogen trials to support precision management**

The repository provides a reproducible framework for analyzing spatially referenced **on-farm nitrogen (N) experiments** and supporting **precision nitrogen management (PNM)**.

The framework integrates **data preprocessing, machine learning, causal machine learning, agronomic yield–N response modeling, whole-field, block-based, and grid-based analyses, agronomic optimum nitrogen rate (AONR) and economic optimum nitrogen rate (EONR) estimation, and agronomic and economic evaluation of alternative N-management strategies**.

---

# 🎯 Study Objectives

The analytical framework was developed to:

1. **Compare analytical approaches across spatial scales and on-farm experimental designs** for estimating optimum N rates.
2. **Develop a knowledge-guided stacking machine-learning approach** for robust local EONR estimation.
3. **Establish a benchmarking framework** to quantify PNM economic potential, realized benefits, potential capture, and remaining opportunities.

---

# 🔬 Analytical Workflow

The repository follows the major analytical steps used in the study:

```text
On-Farm Experimental Data
        │
        ▼
01_data_preprocessing
        │
        ▼
Spatially Aligned Predictors
        │
        ▼
02_machine_learning
        │
        ├── Individual ML
        ├── Stacking ML
        └── CF-DML
        │
        ▼
03_N_response
        │
        ▼
Yield–N Response Curves
        │
        ├── AONR
        └── EONR
        │
        ▼
04_multiscale_analysis
        │
        ├── Whole Field
        ├── Block
        └── Grid
        │
        ▼
05_PNM_evaluation
        │
        ├── Agronomic Performance
        ├── Economic Performance
        ├── PNM Potential
        ├── Realized Benefit
        ├── Potential Capture
        └── Remaining Opportunity
```

---

# 📂 Repository Structure

```text
OnFarm-Nitrogen-Trial-Analytics/
│
├── README.md
│
├── 01_data_preprocessing/
│   └── Data preprocessing methodology, spatial extraction,
│       aggregation, and predictor preparation
│
├── 02_machine_learning/
│   ├── 01_Single_ML_Yield.ipynb
│   ├── 02_Stacking_ML_Yield.ipynb
│   ├── 03_Causal_Forest_DML.ipynb
│   └── README.md
│
├── 03_N_response/
│   ├── 01_N_Response_AONR_EONR.ipynb
│   └── README.md
│
├── 04_multiscale_analysis/
│   ├── 01_Multiscale_ONR_Analysis.ipynb
│   └── README.md
│
├── 05_PNM_evaluation/
│   ├── 01_PNM_Evaluation.ipynb
│   └── README.md
│
└── Figures/
    └── Repository logos and graphical materials
```

---

# 📊 1. Data Preprocessing

The [`01_data_preprocessing`](01_data_preprocessing/) folder documents the methodology used to prepare spatially referenced experimental, environmental, and management variables for subsequent analyses.

The preprocessing framework integrates:

```text
Management
Yield Monitor
Soil
Topography
Remote Sensing
Weather
Spatial Experimental Structure
```

---

## Management Variables

Management information includes:

- Total N rate
- Preplant N rate
- Sidedress N rate
- Starter N rate, where applicable
- Relative N-management variables
- Seeding rate
- Treatment information
- Block identifiers
- Grid identifiers

Total applied N is represented conceptually as:

```math
N_{\mathrm{total}}
=
N_{\mathrm{preplant}}
+
N_{\mathrm{sidedress}}
+
N_{\mathrm{starter}}
```

---

## Yield-Monitor Data

Corn grain yield was collected using combine-mounted yield monitors.

The preprocessing workflow included:

- grain-flow delay correction;
- grain-moisture filtering;
- harvest-speed filtering;
- yield outlier removal;
- grain-moisture standardization;
- spatial buffering; and
- assignment of cleaned observations to experimental grids and blocks.

---

## Soil Variables

Soil properties include:

- Sand
- Silt
- Clay
- Soil organic matter
- Bulk density
- Soil pH
- Saturated soil water content

Soil variables were summarized over the relevant soil-depth interval before integration with the spatial experimental dataset.

---

## Topographic Variables

LiDAR-derived terrain attributes include:

- Relative elevation
- Standardized topographic position index
- Topographic wetness index
- Slope
- Plan curvature
- Profile curvature
- Tangential curvature
- Surface roughness
- Terrain ruggedness index
- Aspect northness
- Aspect eastness

---

## Remote-Sensing Information

Satellite-derived information includes bare-soil and crop spectral variables used to characterize spatial field variability.

The soil brightness index (SBI) is among the remotely sensed predictors used in the analysis.

---

## Spatial Data Integration

Cleaned yield-monitor observations and spatial predictors are integrated within the experimental grid structure.

Point-level observations are used for machine-learning model development and validation, whereas predictor information summarized within retained grids is used for independent grid-level analysis.

---

# 🤖 2. Machine Learning

The [`02_machine_learning`](02_machine_learning/) folder contains the notebooks used to develop the yield-prediction and causal machine-learning models.

Three modeling components are included:

```text
Individual ML Models
        │
        ▼
Stacking Ensemble
        │
        ▼
Causal Forest Double Machine Learning
```

---

## Individual Machine-Learning Models

Four individual machine-learning algorithms are evaluated:

- **Random Forest (RF)**
- **Extreme Gradient Boosting (XGB)**
- **Support Vector Regression (SVR)**
- **TabTransformer (TabTrans)**

Model hyperparameters are optimized using cross-validation within the model-development dataset.

A held-out validation dataset and independent grid-level dataset are used to evaluate model generalization.

---

## Stacking Machine Learning

The optimized individual models are integrated into a stacking ensemble.

```text
Random Forest ──────┐
                    │
XGBoost ────────────┤
                    │
SVR ────────────────┼──► Ridge Meta-Learner ──► Yield Prediction
                    │
TabTransformer ─────┘
```

Ridge regression is used as the meta-learner to combine predictions from the individual base models.

Agronomic knowledge is incorporated into the modeling workflow to reduce biologically unrealistic yield responses to increasing N rates.

---

## Causal Machine Learning

A **Causal Forest Double Machine Learning (CF-DML)** framework is also implemented.

The causal framework distinguishes:

```text
Outcome
    Corn grain yield

Treatment
    Nitrogen rate

Covariates
    Soil
    Topography
    Seeding rate
    Other management variables
```

Unlike conventional predictive ML, CF-DML estimates heterogeneous N-treatment effects while controlling for observed covariates.

The estimated treatment effects can subsequently be integrated with stacking-model yield predictions to construct spatial yield–N responses.

---

## Model Evaluation

Yield-prediction performance is evaluated using:

- coefficient of determination (**R²**);
- root mean square error (**RMSE**);
- mean absolute error (**MAE**); and
- mean bias error (**MBE**).

Permutation importance can also be used to evaluate predictor contributions.

---

# 📈 3. Yield–Nitrogen Response Analysis

The [`03_N_response`](03_N_response/) folder converts trained ML models into spatially explicit yield–N response curves.

The notebook:

```text
Loads trained models
        │
        ▼
Changes candidate N rate
        │
        ▼
Keeps other grid predictors fixed
        │
        ▼
Predicts Y(N)
        │
        ▼
Fits agronomic response functions
        │
        ▼
Estimates AONR and EONR
```

No machine-learning models are retrained in this folder.

---

## Machine-Learning Strategies

Yield–N responses can be generated using:

- XGB
- RF
- SVR
- TabTrans
- Stacking ML
- CF-DML

---

## Agronomic Yield–N Response Functions

Four agronomic response functions are evaluated.

### Plateau

```text
P
```

Represents situations where increasing N produces little or no measurable yield response.

### Linear

```text
L
```

Represents a continuing positive yield response across the evaluated N range.

### Linear-Plateau

```text
LP
```

Represents a linear yield increase until a critical N rate is reached, followed by a plateau.

### Quadratic-Plateau

```text
QP
```

Represents a diminishing yield response until the agronomic maximum is reached, followed by a plateau.

Candidate response models are ranked using the **Akaike Information Criterion (AIC)**.

---

## Agronomic Optimum Nitrogen Rate

The **AONR** represents the N rate associated with the maximum agronomic yield supported by the selected response function.

---

## Economic Optimum Nitrogen Rate

The **EONR** represents the N rate that maximizes partial profit.

For grid `i`:

```math
N_i^{*}
=
\underset{N}{\mathrm{arg\,max}}
\left[
P_Y \hat{Y}_i(N)
-
P_N N
\right]
```

where:

- `N_i*` = grid-specific EONR;
- `Ŷ_i(N)` = fitted yield response;
- `P_Y` = grain price; and
- `P_N` = fertilizer N price.

---

# 🗺️ 4. Multiscale On-Farm Analysis

The [`04_multiscale_analysis`](04_multiscale_analysis/) folder integrates optimum N information across three analytical scales:

```text
Whole Field
     │
     ├──────── Block
     │
     └──────── Grid
```

These scales represent different levels of spatial aggregation and different approaches to estimating optimum N rates.

---

## Whole-Field Analysis

Whole-field analysis provides a uniform-management benchmark.

The whole-field framework evaluates:

- whole-field yield–N response;
- whole-field AONR;
- whole-field EONR; and
- uncertainty associated with the field-level optimum.

The resulting whole-field optimum provides a benchmark against which spatially varying block- and grid-level EONRs can be compared.

---

## Block-Based Analysis

Experimental blocks are used as locally matched treatment-comparison units.

The analysis summarizes:

- observed yield;
- ML-predicted yield;
- total N;
- PFPN;
- partial profit;
- observed block AONR;
- observed block EONR;
- ML-predicted block AONR; and
- ML-predicted block EONR.

Block-level AONR and EONR are selected from the discrete N-management scenarios evaluated within each local comparison unit.

Observed and model-derived optimum N rates are compared to evaluate whether ML reproduces N-management decisions supported by field observations.

---

## Grid-Based Analysis

For each spatial grid, the trained ML models simulate grain yield across candidate N rates while keeping other grid-specific predictors fixed.

```text
Grid-Specific Conditions
        │
        ├── Soil
        ├── Topography
        ├── Seeding Rate
        ├── Management
        └── Other Predictors
                │
                ▼
         Simulate N Rates
                │
                ▼
         Predict Yield Y(N)
                │
                ▼
      Fit Agronomic Response
                │
          ┌─────┴─────┐
          ▼           ▼
        AONR         EONR
```

This provides spatially explicit optimum N estimates at the grid scale.

---

## Comparison Across Scales

The multiscale framework enables comparison among:

```text
Whole-field EONR
Observed block EONR
Predicted block EONR
Grid-based Stacking EONR
Grid-based CF-DML EONR
```

This comparison helps determine how spatial scale and analytical strategy influence optimum N recommendations.

---

# 💰 5. Precision Nitrogen Management Evaluation

The [`05_PNM_evaluation`](05_PNM_evaluation/) folder provides the final agronomic and economic evaluation of alternative N-management strategies.

The workflow compares:

```text
Farmer Practice
Alternative N Scenarios
Implemented PNM
Economic Optimum
```

---

## Agronomic Performance

The principal agronomic indicators are:

- total N rate;
- grain yield; and
- partial factor productivity of applied N (**PFPN**).

PFPN is defined as:

```math
\mathrm{PFP}_{N,i}
=
\frac{Y_i}{N_i}
```

where `Y_i` is grain yield on a mass basis and `N_i` is total applied N.

---

## Partial Profit

Partial profit is calculated as grain revenue minus fertilizer N cost:

```math
\Pi_{i,s}
=
P_Y Y_{i,s}
-
P_N N_{i,s}
```

where `s` represents the evaluated N-management scenario.

---

## PNM Potential

PNM potential represents the estimated economic improvement available if a grid were managed at its economic optimum rather than under FP.

```math
\mathrm{Potential}_i
=
\Pi_i^{*}
-
\Pi_{i,\mathrm{FP}}
```

---

## Realized Benefit

Realized benefit represents the economic gain actually achieved by implemented PNM relative to FP.

```math
\mathrm{Realized}_i
=
\Pi_{i,\mathrm{PNM}}
-
\Pi_{i,\mathrm{FP}}
```

---

## Potential Capture

Potential capture quantifies the proportion of available economic potential realized by implemented PNM.

```math
\mathrm{Potential\ Capture}
=
100
\times
\frac{
\sum_{i=1}^{n}
A_i
\left(
\Pi_{i,\mathrm{PNM}}
-
\Pi_{i,\mathrm{FP}}
\right)
}{
\sum_{i=1}^{n}
A_i
\left(
\Pi_i^{*}
-
\Pi_{i,\mathrm{FP}}
\right)
}
```

Potential capture is calculated using **area-weighted aggregate economic gains**, rather than by averaging grid-level percentages.

---

## Remaining Opportunity

Remaining opportunity represents the portion of the estimated economic potential not captured by implemented PNM.

```math
\mathrm{Remaining}_i
=
\Pi_i^{*}
-
\Pi_{i,\mathrm{PNM}}
```

Equivalently:

```math
\mathrm{Remaining}_i
=
\mathrm{Potential}_i
-
\mathrm{Realized}_i
```

---

## Profit-Potential Zones

Spatial economic opportunity is summarized using cumulative profit-potential zones.

| Zone | Definition |
|---|---|
| **Whole field** | All valid grids |
| **Moderate** | Potential ≥ $25 ha⁻¹ |
| **High** | Potential ≥ $50 ha⁻¹ |
| **Very High** | Potential ≥ $75 ha⁻¹ |

Because these zones are cumulative:

```math
\mathcal{Z}_{75}
\subseteq
\mathcal{Z}_{50}
\subseteq
\mathcal{Z}_{25}
\subseteq
\mathcal{Z}_{\mathrm{WF}}
```

For each zone, the workflow summarizes:

- area;
- area share;
- PNM potential;
- realized benefit;
- potential capture; and
- remaining opportunity.

---

# ⚙️ Software Environment

The computational workflow was developed primarily in Python using Jupyter notebooks.

## Python

Core analyses include:

- data preparation;
- machine-learning model development;
- hyperparameter optimization;
- causal machine learning;
- yield–N simulation;
- agronomic response fitting;
- AONR estimation;
- EONR estimation;
- multiscale integration; and
- agronomic and economic PNM evaluation.

Major Python libraries include:

```text
numpy
pandas
scikit-learn
xgboost
torch
skorch
optuna
econml
joblib
matplotlib
```

Not every package is required for every notebook.

---

## R

R was used in the associated research analysis for statistical procedures and whole-field response analyses.

These statistical analyses are **not distributed as a separate repository folder** in the current public workflow.

---

## Spatial Analysis

QGIS and associated geospatial tools were used for spatial processing, raster analysis, terrain-feature extraction, and map development.

---

# 🔧 Requirements

Package requirements depend on the analytical component being executed.

A complete environment specification may be provided in:

```text
requirements.txt
```

Once available, Python dependencies can be installed using:

```bash
pip install -r requirements.txt
```

Users should also review the README within each analytical folder before execution because some components require specialized packages such as PyTorch, Skorch, Optuna, XGBoost, or EconML.

---

# ▶️ Running the Workflow

The recommended execution order is:

```text
1. 01_data_preprocessing
          ↓
2. 02_machine_learning
          ↓
3. 03_N_response
          ↓
4. 04_multiscale_analysis
          ↓
5. 05_PNM_evaluation
```

The `Figures` folder contains supporting graphical materials and is **not an analytical processing step**.

Each analytical folder contains a dedicated `README.md` describing its methodology, inputs, outputs, and execution sequence.

---

# 🖼️ Figures

The [`Figures`](Figures/) folder contains graphical resources associated with the repository, including institutional and funding logos and other supporting figure materials.

```text
Figures/
├── PAC_UMN.png
├── USDA NIFA.png
├── USDA_NRCS.png
├── AFREC.png
├── MCRPC.png
└── ...
```

---

# 🔒 Data Availability

The original datasets used in this study are **not included in this repository**.

The data are owned by the participating farmers and are not publicly available because of privacy, confidentiality, and data-sharing restrictions.

This repository therefore distributes the **analytical methodology, notebooks, and computational workflow rather than the original research data**.

Researchers interested in applying the methodology can adapt the notebooks to spatially referenced on-farm experiments containing equivalent input variables.

---

# 📖 Citation

If you use or adapt this repository, please cite the associated manuscript:

> **Lu, J., Miao, Y., Mizuta, K., Raza, A., Adeyemi, B., Negrini, R., & Anthony, P.**  
> *Methods for analyzing on-farm nitrogen trials to support precision management.*

The complete journal citation and DOI will be added after publication.

---

# ✍️ Contributors

## Junjun Lu

🌱 Precision Agriculture Center<br>
📍 Department of Soil, Water and Climate<br>
University of Minnesota | St. Paul, MN 55108, USA<br>
📍 School of Surveying and Land Information Engineering<br>
Henan Polytechnic University | Jiaozuo 454000, China

## Yuxin Miao, Ph.D.

🌱 Precision Agriculture Center<br>
📍 Department of Soil, Water and Climate<br>
University of Minnesota | St. Paul, MN 55108, USA<br>
📧 ymiao@umn.edu

## Katsutoshi Mizuta

🌱 Plant and Soil Science Department<br>
📍 University of Kentucky<br>
Lexington, KY 40546-0091, USA

## Aamir Raza

🌱 Precision Agriculture Center<br>
📍 Department of Soil, Water and Climate<br>
University of Minnesota | St. Paul, MN 55108, USA

## Biola Adeyemi

🌱 Precision Agriculture Center<br>
📍 Department of Soil, Water and Climate<br>
University of Minnesota | St. Paul, MN 55108, USA

## Renzo Negrini

🌱 Precision Agriculture Center<br>
📍 Department of Soil, Water and Climate<br>
University of Minnesota | St. Paul, MN 55108, USA

## Peter Anthony

🌽 Anthony Farm Inc.<br>
📍 St. Peter, MN 56082, USA

---

# 🙏 Acknowledgments

We sincerely acknowledge the collaborating farmers and agricultural consultants whose participation made this on-farm research possible.

We particularly thank:

- **Peter Anthony — Anthony Farm**
- **Brian Molitor — Molitor Brothers Farm**
- **Blake Carlson — Molitor Brothers Farm**

We gratefully acknowledge their contribution of **field access, farmer-owned research data, operational support, and practical knowledge** throughout the on-farm experiments.

We also thank members of the **University of Minnesota Precision Agriculture group** for field and data-collection support, including:

- Nicholas Brand
- Seiya Wakahara
- Ayoub Kechchour
- Sukhdeep Singh

---

# 💵 Funding

Field research and data collection were supported by the **USDA National Institute of Food and Agriculture (USDA NIFA)**, **USDA Natural Resources Conservation Service (USDA NRCS)**, **Minnesota Department of Agriculture Agricultural Fertilizer Research and Education Council (AFREC)**, and **Minnesota Corn Research and Promotion Council (MCRPC)**.

<p align="center">
  <img src="Figures/USDA%20NIFA.png" alt="USDA National Institute of Food and Agriculture" height="120">
  &nbsp;&nbsp;&nbsp;
  <img src="Figures/USDA_NRCS.png" alt="USDA Natural Resources Conservation Service" height="120">
  &nbsp;&nbsp;&nbsp;
  <img src="Figures/AFREC.png" alt="Agricultural Fertilizer Research and Education Council" height="120">
  &nbsp;&nbsp;&nbsp;
  <img src="Figures/MCRPC.png" alt="Minnesota Corn Research and Promotion Council" height="120">
</p>

Funding included support from:

- Minnesota Department of Agriculture Agricultural Fertilizer Research and Education Council (**AFREC**), projects **R2024-27** and **R2025-Q**;
- USDA-NRCS Conservation Innovation Grants On-Farm Trials Program, awards **NR213A750013G005** and **NR243A750011G014**;
- Minnesota Corn Research and Promotion Council Innovation Grant; and
- USDA National Institute of Food and Agriculture state projects **MIN-25-134** and **MIN-25-119**.

---

# 📜 License

Code-use and redistribution conditions are provided in the repository `LICENSE` file, when applicable.

The repository license applies only to the distributed **code and documentation**.

**Farmer-owned research data are not distributed under the repository license.**
