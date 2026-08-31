# 📈 Nitrogen Response, AONR, and EONR Estimation

This folder contains the workflow used to convert trained machine-learning models into **grid-specific yield–nitrogen (N) response curves** and estimate the corresponding **agronomic optimum nitrogen rate (AONR)** and **economic optimum nitrogen rate (EONR)**. The machine-learning models are developed and trained separately in: [`02_machine_learning`](../02_machine_learning/) The purpose of this folder is therefore **not to retrain the models**, but to use the trained models to simulate yield responses across alternative N rates while holding the remaining grid-specific environmental and management conditions constant.

---

## 📂 Files

```text
03_N_response/
│
├── 01_N_Response_AONR_EONR.ipynb
└── README.md
```

### Notebook

[`01_N_Response_AONR_EONR.ipynb`](01_N_Response_AONR_EONR.ipynb) The notebook performs the complete grid-level N-response workflow for:

```text
Single ML
├── XGB
├── RF
├── SVR
└── TabTrans
Stacking ML
CF-DML
```

---

# 🌽 Overall Workflow

The general analytical framework is:

```text
Trained Models from 02_machine_learning
                 │
        ┌────────┼─────────┐
        │        │         │
        ▼        ▼         ▼
    Single ML  Stacking   CF-DML
        │        │         │
        └────────┼─────────┘
                 ▼
       Grid-Level Predictors
                 │
                 ▼
       Vary Nitrogen Rate
                 │
                 ▼
 Keep Other Grid Variables Fixed
                 │
                 ▼
       Simulate Yield–N Curve
                 │
                 ▼
   Fit Agronomic Response Models
        ┌────────┼─────────┬─────────┐
        ▼        ▼         ▼         ▼
    Plateau    Linear      LP        QP
                 │
                 ▼
          AIC Model Selection
                 │
          ┌──────┴──────┐
          ▼             ▼
        AONR          EONR
```

This approach allows the effect of changing N management to be evaluated for the **same spatial grid**, rather than comparing yield observations collected from different parts of the field.

---

# 1️⃣ Load Trained Models

The notebook loads previously trained models generated in `02_machine_learning`.

The predictive strategies include:

| Strategy | Description |
|---|---|
| **XGB** | Extreme Gradient Boosting |
| **RF** | Random Forest |
| **SVR** | Support Vector Regression |
| **TabTrans** | Transformer-based tabular model |
| **Stacking ML** | Ensemble of XGB, RF, SVR, and TabTrans with a Ridge meta-learner |
| **CF-DML** | Causal Forest Double Machine Learning |

No model training or hyperparameter optimization is performed in this folder.

---

# 2️⃣ Grid-Level Prediction Data

The independent **grid-level dataset** generated during data preprocessing is used for N-response simulation. Each grid contains representative values for management, soil, topographic, and remote-sensing predictors.

Examples include:

### Management

```text
Total_N
RN
SeedingRate
```

### Remote Sensing

```text
SBI
```

### Soil

```text
Sand
Clay
Silt
SOM
BulkDens
pH
SSWC
```

### Topography

```text
RelElev
sTPI
TWI
Slope
PlanCurv
ProfCurv
TanCurv
Roughness
TRI
AspNorth
AspEast
```

For each grid, these environmental and management characteristics remain fixed while the N treatment is varied.

---

# 3️⃣ Nitrogen-Rate Simulation

For each grid, yield is predicted across a sequence of candidate N rates. The default computational configuration is:

```text
N range:     0–130 lb N/ac
Increment:   5 lb N/ac
```

The specific N component being varied is defined in the notebook configuration. For every simulated N rate:

```text
Candidate N rate
       │
       ▼
Recalculate Total_N
       │
       ▼
Recalculate RN
       │
       ▼
Keep soil, topography,
remote sensing, and other
management variables fixed
       │
       ▼
Predict grain yield
```

This generates a grid-specific relationship:

```text
N rate → Predicted yield
```

---

# 4️⃣ Single-ML Yield–N Responses

For each individual predictive model:

```text
XGB
RF
SVR
TabTrans
```
the trained model is loaded and applied repeatedly to the same grid while changing only the selected N-management variable. Conceptually:

```text
Ŷi(N) = f(N, Xi)
```

where:

- `Ŷi(N)` = predicted yield for grid `i` at N rate `N`
- `N` = simulated nitrogen rate
- `Xi` = fixed soil, topographic, remote-sensing, and other management conditions for grid `i`

A separate yield–N response is therefore generated for each:

```text
Grid × ML model
```

---

# 5️⃣ Stacking-ML Yield–N Response

The trained stacking ensemble is also used to simulate grid-specific yield across candidate N rates. The stacking model combines predictions from:

```text
RF ───────────┐
XGB ──────────┤
SVR ──────────┼──► Ridge Meta-Learner
TabTrans ─────┘
```

For each candidate N rate, all other grid-specific predictors remain fixed and the trained ensemble produces the corresponding predicted yield. The resulting sequence forms the grid-specific **Stacking ML yield–N response**. The manuscript uses this knowledge-guided stacking approach to obtain spatially explicit N-response information while reducing dependence on an individual ML architecture. :contentReference[oaicite:0]{index=0}

---

# 6️⃣ CF-DML Yield–N Response

The CF-DML strategy differs from conventional predictive ML because it estimates the effect associated with changing the N treatment. The workflow therefore uses:

```text
Stacking yield prediction
          +
CF-DML treatment effect
          │
          ▼
Estimated yield at alternative N rate
```

For each grid, the stacking prediction at the observed N treatment provides an **anchor yield**. CF-DML then estimates treatment effects for alternative supported N levels relative to a reference N rate.

Conceptually:

```text
Yield(Nx) =
Anchor Yield
+
CF Treatment Effect(Nx)
-
CF Treatment Effect(Nobserved)
```

This reconstructs a grid-specific yield–N response from the causal treatment-effect estimates. This follows the study methodology in which CF-DML treatment effects were integrated with stacking yield predictions to generate spatially explicit yield–N response curves. :contentReference[oaicite:1]{index=1}

---

# 🧠 7️⃣ Knowledge-Based Agronomic Response Fitting

Raw ML predictions may contain local fluctuations that are not agronomically meaningful. To obtain biologically interpretable N-response relationships, four established agronomic response functions are evaluated.

```text
P   = Plateau
L   = Linear
LP  = Linear-Plateau
QP  = Quadratic-Plateau
```

The manuscript uses these four response forms as an agronomic safeguard when converting ML predictions into optimum N-rate estimates. :contentReference[oaicite:2]{index=2}

---

## Plateau Model

The plateau model represents a condition in which increasing N does not produce a measurable yield response.

```text
Y(N) = a
```

where:

- `Y(N)` = predicted grain yield
- `a` = constant yield level

For a plateau response, the lowest valid N rate is considered sufficient to achieve the predicted yield level.

---

## Linear Model

The linear model represents a continuing positive response to increasing N:

```text
Y(N) = a + bN
```

where:

- `a` = intercept
- `b` = positive linear response coefficient
- `N` = nitrogen rate

A valid linear response requires:

```text
b > 0
```

If the response continues increasing throughout the evaluated N range, the AONR occurs at the upper boundary of the evaluated range.

---

## Linear-Plateau Model

The linear-plateau model represents increasing yield up to a critical N rate followed by a constant plateau.

```text
              a + bN,       N ≤ Nc

Y(N) =

              a + bNc,      N > Nc
```

where:

- `a` = intercept
- `b` = linear response coefficient
- `Nc` = critical N rate or breakpoint

The breakpoint represents the agronomic optimum:

```text
AONR = Nc
```

---

## Quadratic-Plateau Model

The quadratic-plateau model represents diminishing yield response as N increases until maximum yield is reached.

```text
              a + bN + cN²,       N ≤ Nc

Y(N) =

              Y(Nc),               N > Nc
```

with:

```text
Nc = -b / (2c)
```

where:

- `a`, `b`, and `c` = fitted coefficients
- `c < 0`
- `Nc` = N rate at which the response reaches the plateau

For a valid quadratic-plateau response, the estimated breakpoint must fall within the evaluated N range.

---

# 📊 8️⃣ Response-Model Selection Using AIC

The candidate agronomic response models are compared using the **Akaike Information Criterion (AIC)**. Conceptually:

```text
AIC = n × ln(SSE / n) + 2k
```

where:

- `n` = number of simulated observations
- `SSE` = residual sum of squares
- `k` = number of fitted model parameters

The model with the lowest AIC is preferred.

When competing response models differ by:

```text
ΔAIC < 2
```

the **simpler response model** is selected.

This reduces unnecessary model complexity and helps prevent overinterpretation of small differences among fitted response forms. The same criterion is specified in the manuscript. :contentReference[oaicite:3]{index=3}

---

# 🎯 9️⃣ Agronomic Optimum Nitrogen Rate

The **Agronomic Optimum Nitrogen Rate (AONR)** represents the N rate associated with maximum predicted grain yield. The definition depends on the selected response model:

| Response model | AONR |
|---|---|
| Plateau | Lowest evaluated valid N rate |
| Linear | Highest evaluated valid N rate |
| Linear-Plateau | Estimated breakpoint `Nc` |
| Quadratic-Plateau | Estimated breakpoint `Nc` |

Thus:

```text
Selected Response Model
          │
          ▼
Yield-Maximizing N Rate
          │
          ▼
         AONR
```

---

# 💰 1️⃣0️⃣ Economic Optimum Nitrogen Rate

The **Economic Optimum Nitrogen Rate (EONR)** is determined from the fitted yield–N response. Partial profit is calculated as:

```text
Profit(N) =
Predicted Yield(N) × Grain Price
-
N Rate × N Price
```

The EONR is:

```text
EONR = N rate that maximizes Profit(N)
```
The notebook evaluates the fitted response over a fine N-rate sequence and identifies the N rate producing the maximum partial economic return. The default economic parameters are defined in the notebook configuration:

```text
Grain price = $5.22/bu
N price     = $0.66/lb N
```

These parameters can be changed before running the analysis under alternative economic conditions.

---

# 🔬 1️⃣1️⃣ Grid-Specific Estimation

The complete procedure is independently repeated for each spatial grid.

```text
Grid 1
  └── Yield–N curve
       ├── Response model
       ├── AONR
       └── EONR

Grid 2
  └── Yield–N curve
       ├── Response model
       ├── AONR
       └── EONR

...

Grid n
  └── Yield–N curve
       ├── Response model
       ├── AONR
       └── EONR
```

This provides spatially explicit optimum N estimates while maintaining the soil, terrain, remote-sensing, and management characteristics of each grid. The manuscript similarly describes grid-level analysis as predicting yield across candidate N rates while keeping the other grid-specific predictors fixed and then converting those relationships to AONR and EONR. :contentReference[oaicite:4]{index=4}

---

# 📤 1️⃣2️⃣ Outputs

The notebook generates two primary output files:

```text
outputs/
└── n_response/
    ├── grid_yield_N_curves.csv
    └── grid_AONR_EONR_summary.csv
```

---

## `grid_yield_N_curves.csv`

This file stores the simulated yield response for each grid, N rate, and modeling strategy. Typical fields include:

```text
GridID
Strategy
N_component
Total_N
Yield
Profit
```

This file preserves the underlying simulated response information before spatial aggregation or management-scenario evaluation.

---

## `grid_AONR_EONR_summary.csv`

This file contains the final optimum-N information for each grid and modeling strategy. Typical fields include:

```text
GridID
Strategy
Response_Model
AIC

AONR_lbN_ac
EONR_lbN_ac

AONR_Yield_bu_ac
EONR_Yield_bu_ac
EONR_Profit_USD_ac

a
b
c
Nc
```

where:

- `Response_Model` = selected P, L, LP, or QP model
- `AIC` = Akaike Information Criterion of the selected response
- `AONR_lbN_ac` = agronomic optimum N rate
- `EONR_lbN_ac` = economic optimum N rate
- `Nc` = estimated response breakpoint where applicable

---

# 📈 Yield–N Response Plots

The notebook can optionally generate diagnostic plots for selected grids. Each plot displays:

```text
Simulated ML Yield
        +
Selected Agronomic Response Curve
        +
AONR
        +
EONR
```

These plots are intended primarily for checking the fitted response behavior and identifying potentially problematic grid-level relationships.

---

# ⚠️ Agronomic and Computational Safeguards

Several safeguards are included when generating N responses:

- soil, topography, remote-sensing, and other grid-specific predictors remain fixed while N is changed;
- `Total_N` is recalculated for every simulated N rate;
- `RN` is recalculated when sidedress N changes;
- simulated values outside configured N-management limits can be excluded;
- candidate response functions are constrained to agronomically meaningful forms;
- negative linear slopes are not accepted as valid positive N responses;
- quadratic-plateau curvature must be negative;
- response breakpoints must occur within the evaluated N range;
- AIC is used to compare alternative response functions;
- simpler models are preferred when `ΔAIC < 2`;
- economic optimization is performed only over the supported fitted N range.

These safeguards help reduce unrealistic N recommendations arising from local prediction noise or unsupported extrapolation.

---

# 🔄 Relationship to Other Repository Folders

```text
01_data_preprocessing
        │
        ▼
Prepare point- and grid-level datasets
        │
        ▼
02_machine_learning
        │
        ▼
Train Single ML, Stacking ML, and CF-DML
        │
        ▼
03_N_response
        │
        ▼
Simulate yield–N responses
        │
        ├── P
        ├── L
        ├── LP
        └── QP
        │
        ▼
Estimate AONR and EONR
        │
        ▼
04_multiscale_analysis
        │
        ▼
Compare whole-field, block-, and grid-level estimates
        │
        ▼
05_PNM_evaluation
```

Therefore, this folder provides the connection between **machine-learning prediction** and **nitrogen-management decision variables**.

---

# 📦 Main Python Dependencies

The notebook uses packages including:

```text
numpy
pandas
scipy
scikit-learn
xgboost
torch
skorch
econml
joblib
matplotlib
```

The exact environment should remain consistent with that used to train the models in `02_machine_learning`.

---

# ⚠️ Data Availability

The original on-farm datasets are not distributed with this repository because they are owned by participating farmers and are subject to privacy and data-sharing restrictions. Users applying this workflow to their own data should configure the input paths and ensure that the predictor definitions, units, and model inputs are consistent with those used during model development.

---

# ➡️ Next Analytical Step

The resulting grid-specific AONR and EONR estimates are subsequently integrated with whole-field and block-level analyses.

See:

[`04_multiscale_analysis`](../04_multiscale_analysis/)

---

[⬅️ Back to Main Repository](../README.md)
