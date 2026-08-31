# 🤖 Machine-Learning Modeling

This folder contains the machine-learning workflows used in this study. Three complementary machine-learning strategies were evaluated:

1. **Single machine-learning models**
2. **Stacking ensemble machine learning**
3. **Causal Forest Double Machine Learning (CF-DML)**

The objective was not only to predict corn grain yield accurately, but also to develop models capable of supporting agronomically meaningful yield responses to changing nitrogen (N) management.

---

## 📂 Files

```text
02_machine_learning/
│
├── 01_Single_ML_Yield.ipynb
│
├── 02_Stacking_ML_Yield.ipynb
│
├── 03_Causal_Forest_DML.ipynb
│
└── README.md
```

### Notebook Overview

| Notebook | Purpose |
|---|---|
| `01_Single_ML_Yield.ipynb` | Develops and evaluates individual yield-prediction models |
| `02_Stacking_ML_Yield.ipynb` | Integrates optimized individual models using a Ridge regression meta-learner |
| `03_Causal_Forest_DML.ipynb` | Estimates heterogeneous effects of N management using Causal Forest Double Machine Learning |

---

# 🌽 Modeling Framework

Corn yield was represented as a function of environmental and management conditions:

```text
Yield = f(Environment, Management)
```

Because the same corn hybrid was used within each on-farm trial site-year, genetic effects were treated as constant within the trial.

The machine-learning predictors included variables derived during the [`01_data_preprocessing`](../01_data_preprocessing/) stage.

Major predictor groups included:

### Management

```text
TotalN
RN
SeedingRate
```

where:

- `TotalN` = total applied nitrogen rate
- `RN` = ratio of sidedress N to total N
- `SeedingRate` = seeding rate

### Remote Sensing

```text
SBI
```

where `SBI` represents the Soil Brightness Index.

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

The exact predictor set used for an individual site-year is defined within each notebook.

---

# 🔀 Data Partitioning

Point-level observations were used for model development.

The point dataset was divided into:

```text
Point-level dataset
       │
       ├── 70% Calibration
       │
       └── 30% Validation
```

Hyperparameter optimization was performed within the calibration dataset using cross-validation.

A separate **grid-level dataset**, excluded from model fitting and hyperparameter optimization, was used for independent model evaluation.

The complete evaluation structure was therefore:

```text
Point-Level Data
       │
       ├── Calibration
       │      │
       │      └── Hyperparameter optimization
       │
       └── Validation
              │
              ▼
      Model selection
              │
              ▼
Independent Grid-Level Evaluation
```

This separation was used to evaluate whether models developed from point-level observations generalized to spatially aggregated experimental grids.

---

# 1️⃣ Single Machine-Learning Models

Notebook:

[`01_Single_ML_Yield.ipynb`](01_Single_ML_Yield.ipynb)

Four individual machine-learning algorithms were evaluated.

---

## Random Forest

**Random Forest (RF)** is a bagging-based ensemble method that combines predictions from multiple randomized decision trees.

RF was used because it can represent nonlinear relationships and interactions among nitrogen management, soil, topography, and other predictors while reducing the variance associated with individual decision trees.

---

## Extreme Gradient Boosting

**Extreme Gradient Boosting (XGB)** constructs decision trees sequentially, with each new tree attempting to reduce prediction errors from the preceding trees.

XGB was used to capture complex nonlinear relationships while providing regularization to control model complexity.

Agronomic knowledge was incorporated through monotonicity constraints on N-management variables where specified in the notebook configuration.

In particular, increasing total N was constrained to produce a non-decreasing yield response within the constrained XGB implementation.

---

## Support Vector Regression

**Support Vector Regression (SVR)** represents nonlinear relationships through kernel-based transformation of the predictor space.

SVR provides a structurally different modeling approach from tree-based algorithms and therefore contributes complementary information to the model comparison and stacking framework.

Predictor standardization is performed before SVR fitting where required.

---

## Transformer-Based Tabular Model

A transformer-based tabular neural-network model, referred to as **TabTrans** in the study, was evaluated as a deep-learning alternative.

The model uses attention-based transformations to learn interactions among tabular predictor variables.

It provides an architecture that is fundamentally different from tree-based and kernel-based approaches.

---

# ⚙️ Hyperparameter Optimization

Each single model was independently optimized before final evaluation.

The general procedure was:

```text
Calibration Data
      │
      ▼
Hyperparameter Search
      │
      ▼
Cross-Validation
      │
      ▼
Best Parameters
      │
      ▼
Refit Model
      │
      ▼
Validation
      │
      ▼
Independent Grid Evaluation
```

Three-fold cross-validation was used during hyperparameter optimization.

Model-specific parameter spaces and random seeds are documented directly within the notebooks.

---

# 2️⃣ Stacking Ensemble Machine Learning

Notebook:

[`02_Stacking_ML_Yield.ipynb`](02_Stacking_ML_Yield.ipynb)

Individual machine-learning algorithms may represent yield responses differently because each model has a different learning structure.

A model with high overall prediction accuracy may therefore not necessarily provide the most stable representation of yield response across changing N-management conditions.

To reduce dependence on a single algorithm, the optimized models were combined using a **stacking ensemble**.

The stacking architecture was:

```text
Random Forest ───────────┐
                         │
XGBoost ─────────────────┤
                         │
SVR ─────────────────────┼──► Ridge Regression ──► Final Yield Prediction
                         │
Transformer Model ───────┘
```

The four optimized models served as **base learners**:

```text
RF
XGB
SVR
TabTrans
```

Their predictions were supplied to a **Ridge regression meta-learner**.

---

## Ridge Meta-Learner

For observation `i`, the stacking model can be represented conceptually as:

```text
ŷstack,i = β0
         + β1 ŷRF,i
         + β2 ŷXGB,i
         + β3 ŷSVR,i
         + β4 ŷTabTrans,i
```

where:

- `ŷstack,i` = final stacking prediction
- `ŷRF,i` = Random Forest prediction
- `ŷXGB,i` = XGBoost prediction
- `ŷSVR,i` = SVR prediction
- `ŷTabTrans,i` = transformer-model prediction
- `β0` = intercept
- `β1 ... β4` = Ridge regression coefficients

Ridge regression regularization helps stabilize the ensemble when predictions from the base learners are correlated.

---

## Knowledge-Guided Modeling

The stacking workflow incorporates agronomic knowledge through constraints applied during base-model development.

A positive monotonic relationship between total N and predicted yield was imposed within the constrained XGBoost component so that, when other predictors were fixed, increasing total N was not allowed to directly produce an implausible decreasing yield response within that learner.

Additional N-management monotonicity settings used in the computational analysis are explicitly defined in the notebook configuration.

The final agronomic plausibility of simulated yield–N curves is evaluated in the subsequent N-response stage.

---

# 3️⃣ Causal Forest Double Machine Learning

Notebook:

[`03_Causal_Forest_DML.ipynb`](03_Causal_Forest_DML.ipynb)

Conventional predictive machine learning estimates:

```text
E[Y | X]
```

whereas the causal modeling strategy was designed to estimate how yield changes when N management changes while accounting for observed covariates.

The study therefore implemented **Causal Forest Double Machine Learning (CF-DML)**.

---

## Causal Framework

The causal analysis defines:

```text
Y = Corn grain yield

T = Nitrogen treatment

X = Soil, topographic, planting,
    and other management covariates
```

The objective is to estimate heterogeneous N-treatment effects conditional on local environmental and management conditions.

---

## Treatment Preparation

Nitrogen treatment levels represented by fewer than **10 observations** were excluded to reduce estimation from sparsely represented treatments.

The lowest retained N treatment was used as the reference treatment:

```text
N0 = Lowest retained N rate
```

The effect of an alternative N rate `Nx` relative to `N0` can be represented as:

```text
τi(Nx, N0) =
E[Y_i(Nx) - Y_i(N0) | X_i]
```

where `τi` represents the conditional treatment effect for observation `i`.

---

# 🌲 CF-DML Architecture

The CF-DML workflow consists of three major components:

```text
Observed Data
     │
     ├── Outcome Model
     │      └── Gradient Boosting Regression
     │
     ├── Treatment Model
     │      └── Gradient Boosting Classification
     │
     ▼
Residualization + Cross-Fitting
     │
     ▼
Causal Forest
     │
     ▼
Heterogeneous N-Treatment Effects
```

The nuisance models estimate:

```text
E[Y | X]
```

and:

```text
E[T | X]
```

before the causal forest estimates local treatment effects from residualized outcome and treatment information.

Cross-fitting is used to reduce bias caused by using flexible machine-learning nuisance models.

---

# 🔍 CF-DML Hyperparameter Optimization

Hyperparameters were optimized using **Optuna**.

The computational workflow evaluates **80 hyperparameter combinations**.

Model selection considers both statistical performance and agronomic plausibility.

The optimization criterion includes:

```text
Treatment-model performance
          +
Outcome/treatment prediction quality
          -
Penalty for negative yield responses
```

The composite objective used in the analysis is:

```text
Objective = 2 × AT + AC - 0.5 × Pneg
```

where:

- `AT` = transformed treatment-prediction performance
- `AC` = treatment-classification accuracy
- `Pneg` = proportion of observations exhibiting at least one negative yield response to a higher N treatment

The `Pneg` term penalizes parameter combinations that produce agronomically undesirable negative responses when N rate increases.

After hyperparameter optimization, the selected CF-DML model is refitted using **five-fold cross-fitting**.

---

# 📊 Model Performance Evaluation

Predictive model performance was evaluated using:

### Coefficient of Determination

```text
R²
```

### Root Mean Square Error

```text
RMSE
```

### Mean Absolute Error

```text
MAE
```

### Mean Bias Error

```text
MBE
```

Positive MBE indicates overall overprediction, whereas negative MBE indicates overall underprediction.

Performance was reported separately for:

```text
Calibration
Validation
Independent Evaluation
```

The independent evaluation was performed using the held-out grid-level dataset.

---

# 🧠 Feature Importance

Permutation importance was used to evaluate the contribution of predictor variables to model performance.

This analysis helps identify which management, soil, remote-sensing, and topographic variables contributed most strongly to spatial variation in predicted corn yield.

Feature importance is interpreted as model-based predictive importance and should not automatically be interpreted as a causal effect.

---

# 🔄 Relationship Among the Three Strategies

The three strategies answer related but different modeling questions:

| Strategy | Main purpose |
|---|---|
| **Single ML** | Evaluate predictive performance of individual model architectures |
| **Stacking ML** | Combine complementary predictive information from multiple algorithms |
| **CF-DML** | Estimate heterogeneous effects associated with changing N treatment |

The overall workflow can be summarized as:

```text
Prepared Point-Level Data
          │
          ├───────────────────────┐
          │                       │
          ▼                       ▼
     Predictive ML             Causal ML
          │                       │
   ┌──────┼──────┐                │
   │      │      │                │
   ▼      ▼      ▼                ▼
  RF     XGB    SVR ...        CF-DML
   │      │      │                │
   └──────┼──────┘                │
          ▼                       │
      Stacking ML                 │
          │                       │
          └───────────┬───────────┘
                      ▼
               Yield–N Analysis
```

The ML notebooks in this folder stop at **model development, validation, independent evaluation, and treatment-effect estimation**.

Agronomic response-curve fitting, AONR/EONR estimation, and economic optimization are handled separately in:

[`03_N_response`](../03_N_response/)

---

# 📦 Main Python Dependencies

The notebooks use packages including:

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

Additional dependencies may be required depending on the computational environment.

Users should verify the imports listed at the beginning of each notebook before execution.

---

# ⚠️ Reproducibility Notes

The notebooks require the processed point- and grid-level datasets generated from the methodological workflow described in:

[`01_data_preprocessing`](../01_data_preprocessing/)

The original research datasets are not included in this repository because they are owned by participating farmers and are subject to privacy and data-sharing restrictions.

File paths therefore need to be configured by users before running the notebooks with their own datasets.

For reproducibility:

- retain the random seeds specified in each notebook;
- preserve calibration, validation, and independent evaluation separation;
- do not use the independent grid-level dataset during hyperparameter tuning;
- maintain identical predictor definitions between point- and grid-level datasets;
- verify N-rate units before model fitting;
- ensure that the N-treatment variable is not simultaneously included as a causal covariate in CF-DML;
- verify that all required treatment levels have sufficient observations before causal modeling.

---

# ➡️ Next Analytical Step

The predictions and treatment-effect estimates generated by the machine-learning workflows are subsequently used to construct and evaluate yield–N response relationships.

See:

[`03_N_response`](../03_N_response/)

---

[⬅️ Back to Main Repository](../README.md)
