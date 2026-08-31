# 🌾 Multiscale AONR and EONR Analysis

This folder integrates optimum nitrogen (N) estimates across **whole-field, block, and grid spatial scales** to evaluate how N-management recommendations change with analytical scale and modeling strategy. The workflow combines:

1. **Whole-field AONR and EONR** as uniform field benchmarks
2. **Observed block-level AONR and EONR**
3. **ML-predicted block-level AONR and EONR**
4. **Grid-level Stacking ML AONR and EONR**
5. **Grid-level CF-DML AONR and EONR**

The grid-level optimum N estimates are generated previously in: [`03_N_response`](../03_N_response/) This folder does not retrain machine-learning models or regenerate grid-level yield–N response curves.

---

## 📂 Files

```text
04_multiscale_analysis/
│
├── 01_Multiscale_ONR_Analysis.ipynb
└── README.md
```

### Notebook

[`01_Multiscale_ONR_Analysis.ipynb`](01_Multiscale_ONR_Analysis.ipynb) The notebook integrates whole-field, block-level, and grid-level AONR/EONR estimates into a common analytical framework.

---

# 🔄 Overall Multiscale Framework

The analytical workflow is:

```text
                    On-Farm N Experiment
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
    Whole-Field          Block Level       Grid Level
      Analysis              │                 │
          │          ┌──────┴──────┐          │
          │          │             │          │
          ▼          ▼             ▼          ▼
    Whole-Field   Observed      ML-Predicted  ML Yield–N
    AONR/EONR      Block           Block      Responses
                   AONR/EONR      AONR/EONR       │
                                                  ▼
                                       Grid AONR/EONR
                                       ├── Stacking ML
                                       └── CF-DML
          │                 │                 │
          └─────────────────┼─────────────────┘
                            ▼
                  Multiscale Comparison
                            │
                            ▼
             Local vs. Whole-Field EONR
```

The framework enables optimum N recommendations derived at different spatial scales to be compared consistently.

---

# 1️⃣ Whole-Field Analysis

The whole-field analysis provides a **uniform benchmark** for evaluating spatially varying N-management recommendations. For each site-year, the whole-field response is derived by pooling grid-level observations and weighting them by grid area. The whole-field yield response is represented using a **quadratic-plateau response model**. The whole-field:

```text
AONR = N rate at the fitted yield-response breakpoint

EONR = N rate that maximizes partial profit
```

The whole-field EONR serves as the primary benchmark for evaluating whether local block- or grid-specific optimum N rates are similar to, lower than, or higher than the uniform field recommendation. The whole-field response calculation itself is performed separately. This notebook loads the previously calculated benchmark from a table containing:

```text
SiteYear
AONR_lbN_ac
EONR_lbN_ac
```

The manuscript defines the whole-field AONR and EONR using this field-level response framework. :contentReference[oaicite:1]{index=1}

---

# 2️⃣ Block-Level Analysis

Each experimental block contains multiple treatment grids and serves as a **local treatment-comparison unit**. The block-level analysis uses the cleaned and spatially filtered experimental data generated during preprocessing.

The basic structure is:

```text
Experimental Block
       │
       ├── Treatment 1
       ├── Treatment 2
       ├── Treatment 3
       ├── ...
       │
       ▼
Local treatment comparison
```

Observed and ML-predicted treatment performance are evaluated independently. The manuscript describes block-level analysis as comparing treatments within spatial blocks after removing treatment-boundary buffers and aggregating retained observations by block and treatment. :contentReference[oaicite:2]{index=2}

---

# 🧹 3️⃣ Eligible Experimental Grids

The notebook first retains experimental grids considered valid for analysis. Where the `Criteria` field is available, the default requirement is:

```text
Criteria == 0
```

Optional grid and block exclusions can also be defined in the notebook configuration. Only one record per `GridID` is retained for the multiscale analysis. The notebook uses:

```text
GridID
TransectID
Treatment
Area_ac
```

to preserve the relationship among individual treatment grids, analysis blocks, treatments, and spatial area.

---

# 🔗 4️⃣ Reference-Treatment Matching

Some experimental blocks may not contain every required reference treatment. When a required reference treatment is unavailable within a block, the nearest appropriate reference grid can be used to provide the corresponding local comparison. The notebook stores these relationships in:

```python
BORROW_GRID_MAP
```

Conceptually:

```text
Target Block
     │
     ├── Required treatment available
     │        │
     │        └── Use local treatment
     │
     └── Required treatment unavailable
              │
              ▼
       Use configured nearby
        reference treatment
```

Borrowed reference grids are intended only to provide the missing reference-treatment value and should not increase the calculated area of the target block. This follows the manuscript procedure in which the nearest block containing the corresponding reference treatment was used when a reference treatment was absent. :contentReference[oaicite:3]{index=3}

---

# 📊 5️⃣ Block × Treatment Summaries

For each block and treatment combination, the notebook summarizes observed and ML-predicted performance. The principal variables include:

```text
Yield
N rate
Partial profit
PFP
```

The notebook uses `PFP` as the computational variable name; the manuscript reports this metric as **partial factor productivity of applied N (PFPN)**. The resulting structure is:

```text
Block
  │
  ├── Treatment
  │      ├── Observed Yield
  │      ├── Observed N
  │      ├── Observed Profit
  │      ├── Observed PFP
  │      │
  │      ├── Predicted Yield
  │      ├── Predicted N
  │      ├── Predicted Profit
  │      └── Predicted PFP
  │
  └── ...
```

---

# 🎯 6️⃣ Block-Level AONR

At the block scale, the **Agronomic Optimum Nitrogen Rate (AONR)** is selected from the discrete N treatments represented within the block. For observed data:

```text
Observed Block AONR
        =
N rate of the treatment
with the highest observed yield
```

For ML-predicted data:

```text
Predicted Block AONR
        =
N rate of the treatment
with the highest predicted yield
```

Unlike the grid-level analysis, block AONR is therefore selected from the **discrete experimental treatment rates** rather than from a continuous fitted response curve.

---

# 💰 7️⃣ Block-Level EONR

The **Economic Optimum Nitrogen Rate (EONR)** is similarly selected from the available block-level treatments. For observed treatments:

```text
Observed Block EONR
        =
N rate of the treatment
with the highest observed partial profit
```

For ML-predicted treatments:

```text
Predicted Block EONR
        =
N rate of the treatment
with the highest predicted partial profit
```

Therefore, each block can contain four optimum-N estimates:

```text
Observed AONR
Observed EONR
Predicted AONR
Predicted EONR
```

The manuscript uses this same discrete-treatment definition for block-level AONR and EONR. :contentReference[oaicite:4]{index=4}

---

# 🤖 8️⃣ Observed vs. ML-Predicted Block Optima

The observed and predicted block results are compared to determine whether the ML predictions reproduce the N-management decisions supported by the field observations. For each block:

```text
Observed Yield
      │
      ▼
Observed AONR

Observed Profit
      │
      ▼
Observed EONR
```

and:

```text
ML-Predicted Yield
        │
        ▼
Predicted AONR

ML-Predicted Profit
        │
        ▼
Predicted EONR
```

Differences are calculated as:

```text
ΔAONR =
Predicted AONR - Observed AONR
```

and:

```text
ΔEONR =
Predicted EONR - Observed EONR
```

These comparisons evaluate whether spatial yield prediction translates into similar local N-management decisions.

---

# 🔲 9️⃣ Grid-Level Analysis

Grid-specific AONR and EONR estimates are imported from:

[`03_N_response`](../03_N_response/)

The grid-level workflow has already:

```text
Loaded trained ML models
        │
        ▼
Varied N rate for each grid
        │
        ▼
Held other predictors fixed
        │
        ▼
Generated Yield–N Response
        │
        ▼
Fitted Agronomic Response
        │
        ▼
Estimated AONR and EONR
```

The multiscale notebook does **not repeat these calculations**.

Instead, it loads:

```text
grid_AONR_EONR_summary.csv
```

and merges the resulting N optima with grid identifiers, block identifiers, and grid areas. The manuscript describes grid-level analysis as varying N while holding all other grid-specific predictors constant and converting the resulting yield–N relationships to AONR and EONR. :contentReference[oaicite:5]{index=5}

---

# 🧠 1️⃣0️⃣ Grid-Level Modeling Strategies

For the primary multiscale comparison, the notebook retains:

```text
Stacking ML
CF-DML
```

Therefore, the principal strategies compared across scales are:

| Analytical strategy | Spatial scale | Basis for EONR |
|---|---|---|
| **Whole-field** | Entire field | Fitted whole-field yield–N response |
| **Observed Block** | Block | Highest-profit observed treatment |
| **Predicted Block** | Block | Highest-profit ML-predicted treatment |
| **Grid-based Stacking ML** | Grid | Fitted grid-specific yield–N response |
| **Grid-based CF-DML** | Grid | CF-DML-derived grid-specific yield–N response |

This distinction is important because the optimum N rate is derived differently at each analytical scale.

---

# 🗺️ 1️⃣1️⃣ Multiscale Integration

All optimum-N estimates are converted into a common long-format dataset. The general structure is:

```text
SiteYear
Scale
Strategy
UnitID
Area_ac
AONR_lbN_ac
EONR_lbN_ac
```

The analytical scales are:

```text
Whole-field
Block
Grid
```

and the strategies include:

```text
Whole-field

Observed Block

Predicted Block

Grid-based Stacking

Grid-based CF-DML
```

This common structure enables direct comparison among analytical approaches.

---

# ⚖️ 1️⃣2️⃣ Whole-Field EONR as a Benchmark

The whole-field EONR represents the uniform N recommendation against which local estimates are evaluated. For every block or grid:

```text
EONR Difference
      =
Local EONR - Whole-Field EONR
```

A positive difference indicates that the local analysis recommends more N than the whole-field benchmark. A negative difference indicates that the local analysis recommends less N.

---

# 📏 1️⃣3️⃣ EONR Agreement Classification

Local EONRs are classified according to their difference from the whole-field EONR. A tolerance of approximately:

```text
±30 lb N/ac
```

equivalent to approximately:

```text
±34 kg N/ha
```

is used.

The three categories are:

### Lower

```text
Local EONR <
Whole-field EONR - 30 lb N/ac
```

### Consistent

```text
|Local EONR - Whole-field EONR|
≤ 30 lb N/ac
```

### Higher

```text
Local EONR >
Whole-field EONR + 30 lb N/ac
```

The percentage of valid analytical units classified as:

```text
Lower
Consistent
Higher
```

is calculated independently for each strategy. The manuscript uses the same ±34 kg N ha⁻¹ criterion for comparing block- and grid-level EONRs with the corresponding whole-field EONR. :contentReference[oaicite:6]{index=6}

---

# 📐 1️⃣4️⃣ Area-Weighted Multiscale Summaries

Because analytical units differ in spatial area, local AONR and EONR estimates can also be summarized using area-weighted means. For a local optimum N rate `Ni` with corresponding area `Ai`:

```text
                    Σ (Ni × Ai)
Area-weighted N =  ─────────────
                       Σ Ai
```

Area-weighted summaries are calculated independently for each analytical strategy. The resulting summaries include:

```text
Area-weighted AONR

Area-weighted EONR

Difference between area-weighted EONR
and whole-field EONR
```

The whole-field benchmark is retained directly and is not reweighted.

---

# 🔬 1️⃣5️⃣ Why Compare Multiple Spatial Scales?

Each analytical scale provides different information.

### Whole-Field Analysis

```text
Advantages
├── Simple field-level benchmark
├── Uses the complete experimental response
└── Represents a uniform N-management decision
```

However, it does not represent within-field spatial variability.

### Block-Level Analysis

```text
Advantages
├── Local treatment comparison
├── Uses actual experimental treatments
└── Maintains local experimental structure
```

However, treatment observations occur at different spatial positions, so treatment differences may include both N effects and remaining spatial variability.

### Grid-Level Analysis

```text
Advantages
├── Fine spatial resolution
├── Same grid evaluated across alternative N rates
└── Other grid-specific predictors remain fixed
```

This allows spatially explicit yield–N responses and optimum N rates to be estimated for individual management units. The manuscript therefore uses these complementary scales rather than assuming that one analytical resolution is appropriate for every objective. :contentReference[oaicite:7]{index=7}

---

# 📤 1️⃣6️⃣ Outputs

The notebook generates:

```text
outputs/
└── multiscale/
    ├── eligible_grids.csv
    ├── block_treatment_summary.csv
    ├── block_onr_summary.csv
    ├── multiscale_onr_long.csv
    ├── whole_field_agreement_summary.csv
    └── area_weighted_onr_summary.csv
```

---

## `eligible_grids.csv`

Contains the experimental grids retained after eligibility filtering. Typical information includes:

```text
GridID
TransectID
Treatment
Area_ac
Observed variables
Predicted variables
```

---

## `block_treatment_summary.csv`

Contains one record for each:

```text
Block × Treatment
```

with summarized observed and predicted:

```text
Yield
N
Profit
PFP
```

It also records information about reference grids used for block-level treatment matching.

---

## `block_onr_summary.csv`

Contains block-specific optimum N estimates:

```text
Observed AONR
Observed EONR

Predicted AONR
Predicted EONR

ΔAONR
ΔEONR
```

The corresponding optimum treatments, yields, profits, and PFP values are also retained.

---

## `multiscale_onr_long.csv`

Provides the common dataset used to compare:

```text
Whole-field
Observed Block
Predicted Block
Grid-based Stacking
Grid-based CF-DML
```

Typical variables include:

```text
SiteYear
Scale
Strategy
UnitID
Area_ac
AONR_lbN_ac
EONR_lbN_ac
```

---

## `whole_field_agreement_summary.csv`

Summarizes the proportion of local optimum-N estimates classified as:

```text
Lower
Consistent
Higher
```

relative to the corresponding whole-field EONR.

---

## `area_weighted_onr_summary.csv`

Contains the area-weighted AONR and EONR for each strategy together with its difference from the whole-field benchmark.

---

# 🔗 Relationship to Previous Folders

```text
01_data_preprocessing
        │
        ▼
Spatial data preparation
        │
        ▼
02_machine_learning
        │
        ▼
Single ML + Stacking ML + CF-DML
        │
        ▼
03_N_response
        │
        ▼
Grid-specific Yield–N Responses
        │
        ▼
Grid AONR and EONR
        │
        ▼
04_multiscale_analysis
        │
        ├── Whole-field benchmark
        ├── Observed block AONR/EONR
        ├── Predicted block AONR/EONR
        ├── Grid Stacking AONR/EONR
        └── Grid CF-DML AONR/EONR
        │
        ▼
Multiscale comparison
```

---

# ➡️ Next Analytical Step

The multiscale analysis establishes how optimum N recommendations vary among whole-field, block-level, and grid-level analytical approaches. The resulting management scenarios are subsequently used to evaluate:

```text
N input

Grain yield

Partial factor productivity of N

Partial profit

PNM economic potential

Realized economic benefit

Potential capture

Remaining opportunity
```

See:

[`05_PNM_evaluation`](../05_PNM_evaluation/)

Inferential statistical comparisons are handled separately in:

[`06_statistical_analysis`](../06_statistical_analysis/)

Publication-quality figures and spatial maps are handled in:

[`07_figures`](../07_figures/)

---

# 📦 Main Python Dependencies

The notebook primarily uses:

```text
numpy
pandas
geopandas
```

`geopandas` is required only when the block/grid input is supplied as an ESRI Shapefile.

---

# ⚠️ Data Availability

The original experimental datasets are not distributed with this repository because they are owned by participating farmers and are subject to privacy and data-sharing restrictions. Users applying the workflow to other experiments must configure their own input files and verify:

- grid identifiers;
- block identifiers;
- treatment labels;
- area units;
- observed and predicted yield columns;
- observed and predicted N-rate columns;
- observed and predicted profit columns;
- reference-treatment matching;
- site-specific grid and block exclusions;
- whole-field AONR/EONR benchmarks;
- consistency of N-rate units across analytical scales.

---

[⬅️ Back to Main Repository](../README.md)
