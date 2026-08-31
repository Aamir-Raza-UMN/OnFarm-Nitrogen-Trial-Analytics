# 🌽 Precision Nitrogen Management (PNM) Evaluation

This folder contains the final agronomic and economic evaluation of alternative nitrogen (N) management strategies within the on-farm precision nitrogen management framework. The analysis uses outputs generated in the preceding repository folders to compare **farmer practice (FP)**, alternative N-management scenarios, implemented **precision nitrogen management (PNM)**, and the estimated **economic optimum**. The framework evaluates not only whether a PNM strategy improves performance relative to FP, but also:
- how much economic opportunity exists;
- how much of that opportunity is realized by implemented PNM; and
- how much opportunity remains for further improvement.

---

## 📂 Files

```text
05_PNM_evaluation/
├── 01_PNM_Evaluation.ipynb
└── README.md
```

### Notebook

[`01_PNM_Evaluation.ipynb`](01_PNM_Evaluation.ipynb) The notebook evaluates:

- total applied N;
- grain yield;
- partial factor productivity of applied N (PFPN);
- partial profit;
- profit difference relative to FP;
- PNM economic potential;
- realized economic benefit;
- potential capture;
- remaining economic opportunity; and
- cumulative spatial profit-potential zones.

---

# 🔄 Overall Workflow

```text
03_N_response
Grid-specific AONR/EONR
        │
        ▼
04_multiscale_analysis
Block- and grid-level summaries
        │
        ▼
05_PNM_evaluation
        │
        ├── Farmer Practice (FP)
        ├── Alternative N Scenarios
        ├── Implemented PNM
        └── Economic Optimum
        │
        ▼
Agronomic Performance
├── Total N
├── Grain Yield
└── PFPN
        │
        ▼
Economic Performance
├── Partial Profit
└── ΔProfit relative to FP
        │
        ▼
PNM Benchmarking
├── PNM Potential
├── Realized Benefit
├── Potential Capture
└── Remaining Opportunity
        │
        ▼
Spatial Profit-Potential Zones
```

---

# 1️⃣ Upstream Inputs

The notebook uses outputs generated in the previous analytical folders. From [`04_multiscale_analysis`](../04_multiscale_analysis/):

```text
outputs/multiscale/
├── eligible_grids.csv
├── block_treatment_summary.csv
└── block_onr_summary.csv
```

From [`03_N_response`](../03_N_response/):

```text
outputs/n_response/
└── grid_AONR_EONR_summary.csv
```

The grid-specific economic optimum is based by default on the EONR derived using the **Stacking ML** strategy.

```python
OPTIMUM_STRATEGY = "Stacking"
```

---

# 2️⃣ N-Management Scenarios

The evaluated N-management scenarios differ among the three site-years.

## Site 1 — 2023

```text
FP
FNR+34
FNR−102
FNR−68
FNR−34
Economic optimum
```

## Site 2 — 2023

```text
FP
MRTN
N-rich
40% FNR + VRN
60% FNR + VRN
80% FNR + VRN
PNM
Economic optimum
```

## Site 2 — 2024

```text
FP
FNR−66 + VRN
FNR−44 + VRN
FNR−22 + VRN
FNR+22 + VRN
PNM
Economic optimum
```

The notebook supports multiple treatment aliases because abbreviated treatment names were used in some original computational files. For site-years containing variable-rate N treatments, the **implemented PNM scenario** represents the integration of the actual PNM treatment assigned to each spatial unit.

---

# 3️⃣ Grid-Level Scenario Evaluation

For each available management scenario, the notebook extracts or constructs grid-level:

```text
N rate
Grain yield
PFPN
Partial profit
```

The general grid-level structure is:

```text
Grid i
├── Farmer Practice
├── Alternative N Scenario(s)
├── Implemented PNM
└── Economic Optimum
```

The **economic optimum** is obtained from the grid-specific EONR generated in `03_N_response`. When precomputed PNM scenario variables are unavailable, the notebook attempts to reconstruct implemented PNM from the treatment actually assigned to each grid and its corresponding modeled treatment performance.

---

# 4️⃣ Block-Level Scenario Evaluation

Block-scale scenarios are constructed from the treatment summaries generated in `04_multiscale_analysis`.

Both:

```text
Observed block performance
```

and:

```text
ML-predicted block performance
```

are retained.

For each block and management scenario, the following variables are summarized:

```text
Total N
Grain yield
PFPN
Partial profit
```

Implemented PNM is constructed by integrating the actual variable-rate N treatments represented within each block. The predicted block economic optimum uses the ML-derived block EONR generated during the multiscale analysis.

---

# 5️⃣ Total Applied Nitrogen

Total N represents the total fertilizer N applied under a management scenario.

For grid `i`:

```math
N_i
=
N_{\mathrm{preplant},i}
+
N_{\mathrm{sidedress},i}
+
N_{\mathrm{starter},i}
```

where:

- `N_i` = total applied N;
- `N_preplant,i` = preplant N;
- `N_sidedress,i` = sidedress N; and
- `N_starter,i` = starter N.

---

# 6️⃣ Partial Factor Productivity of Applied N

Partial factor productivity of applied N (**PFPN**) represents grain production per unit of fertilizer N applied. For analytical unit `i`:

```math
\mathrm{PFP}_{N,i}
=
\frac{Y_i}{N_i}
```

where:

- `Y_i` = grain yield on a mass basis; and
- `N_i` = total applied N.

Higher PFPN indicates greater grain production per unit of applied fertilizer N.

---

# 7️⃣ Partial Profit

Partial profit is calculated as grain revenue minus fertilizer N cost. For grid `i` under management scenario `s`:

```math
\Pi_{i,s}
=
P_Y Y_{i,s}
-
P_N N_{i,s}
```

where:

- `Π_i,s` = partial profit;
- `P_Y` = grain price;
- `Y_i,s` = grain yield;
- `P_N` = fertilizer N price; and
- `N_i,s` = applied N rate.

Only grain revenue and fertilizer N cost are included because the remaining production costs are assumed to be unchanged among the compared N-management scenarios.

---

# 8️⃣ Profit Difference Relative to Farmer Practice

Farmer practice (**FP**) is used as the primary economic reference. For management scenario `s`:

```math
\Delta \Pi_{i,s}
=
\Pi_{i,s}
-
\Pi_{i,\mathrm{FP}}
```

A positive value indicates greater profit than FP:

```math
\Delta \Pi_{i,s} > 0
```

A negative value indicates lower profit than FP:

```math
\Delta \Pi_{i,s} < 0
```

---

# 9️⃣ Economic Optimum

The economic optimum represents management at the grid-specific **economic optimum nitrogen rate (EONR)** estimated from the fitted yield–N response.

For grid `i`, EONR is defined as the N rate that maximizes partial profit:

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
- `Ŷ_i(N)` = fitted yield response at N rate `N`;
- `P_Y` = grain price; and
- `P_N` = fertilizer N price.

The corresponding optimum profit is:

```math
\Pi_i^{*}
=
P_Y
\hat{Y}_i
\left(
N_i^{*}
\right)
-
P_N N_i^{*}
```

This represents the attainable economic benchmark for each grid.
---

# 🔟 PNM Economic Potential

PNM economic potential represents the maximum estimated profit improvement available relative to farmer practice. For grid `i`:

```math
\mathrm{Potential}_i
=
\Pi_i^{*}
-
\Pi_{i,\mathrm{FP}}
```

where:

- `Π_i*` = profit under the grid-specific economic optimum; and
- `Π_i,FP` = profit under farmer practice.

A larger positive potential indicates greater opportunity for economically improving N management.

---

# 1️⃣1️⃣ Realized PNM Benefit

The realized benefit represents the economic gain actually achieved by implemented PNM relative to farmer practice. For grid `i`:

```math
\mathrm{Realized}_i
=
\Pi_{i,\mathrm{PNM}}
-
\Pi_{i,\mathrm{FP}}
```

where:

- `Π_i,PNM` = profit under implemented PNM; and
- `Π_i,FP` = profit under farmer practice.

A positive realized benefit indicates that implemented PNM increased profit relative to FP.

---

# 1️⃣2️⃣ Remaining Economic Opportunity

Remaining opportunity represents the economic potential that was **not captured** by implemented PNM.

For grid `i`:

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

This metric identifies locations where further improvement in N recommendations could potentially increase economic returns.

---

# 1️⃣3️⃣ Relationship Among PNM Economic Metrics

The three PNM benchmarking metrics are directly related:

```math
\mathrm{Potential}_i
=
\mathrm{Realized}_i
+
\mathrm{Remaining}_i
```

Substituting the corresponding profit terms:

```math
\Pi_i^{*}
-
\Pi_{i,\mathrm{FP}}
=
\left(
\Pi_{i,\mathrm{PNM}}
-
\Pi_{i,\mathrm{FP}}
\right)
+
\left(
\Pi_i^{*}
-
\Pi_{i,\mathrm{PNM}}
\right)
```

Conceptually:

```text
Farmer Practice (FP)
       │
       │──────────── Total PNM Potential ────────────│
       │                                             │
       ▼                                             ▼
Implemented PNM                             Economic Optimum
       │                                             │
       │────── Realized Benefit ──────│              │
       │                              │              │
       │                              └──────────────┘
       │                                      │
       └──────────────────────────────────────┘
                                              │
                                              ▼
                                   Remaining Opportunity
```

The framework therefore distinguishes between:

1. the total economic opportunity available;
2. the portion captured by implemented PNM; and
3. the portion remaining for future improvement.

---

# 1️⃣4️⃣ Area-Weighted Aggregation

Because grids and blocks may differ in retained spatial area, agronomic and economic metrics are summarized using area-weighted means. For any variable `X`:

```math
\bar{X}_{w}
=
\frac{
\sum_{i=1}^{n} A_i X_i
}{
\sum_{i=1}^{n} A_i
}
```

where:

- `X_i` = metric value for analytical unit `i`;
- `A_i` = retained area of analytical unit `i`; and
- `n` = number of valid analytical units.

Area weighting is applied when summarizing:

```text
Total N
Grain yield
PFPN
Partial profit
PNM potential
Realized benefit
Remaining opportunity
```

---

# 1️⃣5️⃣ Potential Capture

Potential capture represents the proportion of available economic potential realized by implemented PNM. It is calculated from **area-weighted aggregate gains**, rather than by averaging individual grid-level percentages.

```math
\mathrm{Potential\ Capture}
=
100
\times
\frac{
\overline{\mathrm{Realized}}_{w}
}{
\overline{\mathrm{Potential}}_{w}
}
```

Equivalently:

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

This formulation ensures that management units contribute according to their retained spatial area.

---

# 1️⃣6️⃣ Scenario-Specific Field Performance

For management scenario `s`, area-weighted N rate is:

```math
\bar{N}_{s}
=
\frac{
\sum_{i=1}^{n} A_i N_{i,s}
}{
\sum_{i=1}^{n} A_i
}
```

Area-weighted grain yield is:

```math
\bar{Y}_{s}
=
\frac{
\sum_{i=1}^{n} A_i Y_{i,s}
}{
\sum_{i=1}^{n} A_i
}
```

Area-weighted PFPN is:

```math
\overline{\mathrm{PFP}_{N,s}}
=
\frac{
\sum_{i=1}^{n} A_i \mathrm{PFP}_{N,i,s}
}{
\sum_{i=1}^{n} A_i
}
```

Area-weighted partial profit is:

```math
\bar{\Pi}_{s}
=
\frac{
\sum_{i=1}^{n} A_i \Pi_{i,s}
}{
\sum_{i=1}^{n} A_i
}
```

The field-level profit difference relative to FP is:

```math
\Delta \bar{\Pi}_{s}
=
\bar{\Pi}_{s}
-
\bar{\Pi}_{\mathrm{FP}}
```

---

# 1️⃣7️⃣ Grid-Level Economic Potential

For each grid, the potential economic gain relative to FP is defined as:

```math
G_i
=
\Pi_i^{*}
-
\Pi_{i,\mathrm{FP}}
```

where `G_i` represents the economic opportunity associated with moving from FP to the estimated grid-specific economic optimum. This grid-level quantity is subsequently used to define spatial **profit-potential zones**.

---

# 1️⃣8️⃣ Profit-Potential Zones

Spatial heterogeneity in economic opportunity is evaluated using cumulative profit-potential zones. The zones are defined according to grid-specific economic potential.

| Zone | Definition |
|---|---|
| **Whole field** | All valid grids |
| **Moderate** | Potential ≥ $25 ha⁻¹ |
| **High** | Potential ≥ $50 ha⁻¹ |
| **Very High** | Potential ≥ $75 ha⁻¹ |

Mathematically, the whole-field zone is:

```math
\mathcal{Z}_{\mathrm{WF}}
=
\left\{
i :
i \text{ is a valid grid}
\right\}
```

The moderate-potential zone is:

```math
\mathcal{Z}_{25}
=
\left\{
i :
G_i \geq 25
\right\}
```

The high-potential zone is:

```math
\mathcal{Z}_{50}
=
\left\{
i :
G_i \geq 50
\right\}
```

The very-high-potential zone is:

```math
\mathcal{Z}_{75}
=
\left\{
i :
G_i \geq 75
\right\}
```

The thresholds in the equations above are expressed in **$ ha⁻¹**.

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

Therefore, a grid classified in the Very High zone is also included in the High, Moderate, and Whole-field zones.

---

# 1️⃣9️⃣ Area Share of Profit-Potential Zones

For profit-potential zone `z`, its proportion of the analyzed field area is calculated as:

```math
\mathrm{AreaShare}_{z}
=
100
\times
\frac{
\sum_{i \in z} A_i
}{
\sum_{i=1}^{n} A_i
}
```

where `A_i` is the retained area of grid `i`.

For each profit-potential zone, the notebook summarizes:

```text
Area
Area share
PNM potential
Realized benefit
Potential capture
Remaining opportunity
```

---

# 2️⃣0️⃣ Potential Capture Within Profit-Potential Zones

Potential capture is calculated independently for each cumulative profit-potential zone.

For zone `z`:

```math
\mathrm{Capture}_{z}
=
100
\times
\frac{
\sum_{i \in z}
A_i
\left(
\Pi_{i,\mathrm{PNM}}
-
\Pi_{i,\mathrm{FP}}
\right)
}{
\sum_{i \in z}
A_i
\left(
\Pi_i^{*}
-
\Pi_{i,\mathrm{FP}}
\right)
}
```

This provides a spatially targeted measure of how effectively implemented PNM captures the economic opportunity available in areas with different levels of profit potential.

---

# 2️⃣1️⃣ Interpretation of the PNM Benchmarking Framework

The framework addresses three practical questions.

### How much economic opportunity exists?

Measured using:

```text
PNM Potential
```

### How much of that opportunity was achieved?

Measured using:

```text
Realized Benefit
Potential Capture
```

### How much opportunity remains?

Measured using:

```text
Remaining Opportunity
```

This provides a more informative evaluation than comparing implemented PNM with FP alone because poor realized performance may arise from either:

```text
Low underlying economic potential
```

or:

```text
High economic potential
but incomplete realization
```

The framework separates these two situations.

---

# 2️⃣2️⃣ Unit Conversion

The original computational datasets use U.S. customary units, whereas manuscript summaries are reported primarily using SI units.

## Nitrogen Rate

```math
N_{\mathrm{kg\,ha^{-1}}}
=
1.120851156
\times
N_{\mathrm{lb\,ac^{-1}}}
```

## Corn Grain Yield

```math
Y_{\mathrm{t\,ha^{-1}}}
=
0.0627704
\times
Y_{\mathrm{bu\,ac^{-1}}}
```

## Economic Return

```math
\Pi_{\mathrm{USD\,ha^{-1}}}
=
2.47105381
\times
\Pi_{\mathrm{USD\,ac^{-1}}}
```

These conversions allow the computational outputs to be reported consistently with the manuscript.

---

# 📤 Outputs

The notebook generates:

```text
outputs/
└── pnm_evaluation/
    ├── grid_scenario_performance.csv
    ├── block_scenario_performance.csv
    ├── field_scenario_summary.csv
    ├── pnm_potential_capture.csv
    └── profit_potential_zone_summary.csv
```

---

## `grid_scenario_performance.csv`

Contains grid-level agronomic and economic performance for the available N-management scenarios. Typical variables include:

```text
SiteYear
GridID
TransectID
Scenario
Area_ac
N_lb_ac
Yield_bu_ac
PFPN_kg_kg
Profit_USD_ac
N_kg_ha
Yield_t_ha
Profit_USD_ha
```

---

## `block_scenario_performance.csv`

Contains observed and ML-predicted block-level performance under the evaluated N-management scenarios. Typical information includes:

```text
SiteYear
TransectID
Analysis
Scenario
Area_ac
N rate
Yield
PFPN
Profit
```

---

## `field_scenario_summary.csv`

Contains area-weighted field-scale summaries for each analytical approach and management scenario.

The principal variables are:

```text
Total N
Yield
PFPN
Profit
ΔProfit relative to FP
```

---

## `pnm_potential_capture.csv`

Contains grid-specific economic benchmarking information.

Typical variables include:

```text
FP profit
PNM profit
Economic-optimum profit
PNM potential
Realized benefit
Potential capture
Remaining opportunity
```

---

## `profit_potential_zone_summary.csv`

Contains cumulative spatial summaries for:

```text
Whole Field
Moderate Potential
High Potential
Very High Potential
```

For each zone, the output includes:

```text
Area
Area share
Potential profit gain
Realized benefit
Potential capture
Remaining opportunity
```

---

# 🔗 Relationship to the Repository Workflow

```text
01_data_preprocessing
        │
        ▼
Spatially aligned predictors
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
Grid-specific yield–N responses
        │
        ▼
AONR and EONR
        │
        ▼
04_multiscale_analysis
        │
        ▼
Whole-field + Block + Grid comparison
        │
        ▼
05_PNM_evaluation
        │
        ▼
Agronomic and Economic Evaluation
        │
        ├── PNM Potential
        ├── Realized Benefit
        ├── Potential Capture
        └── Remaining Opportunity
```

---

# 📦 Main Python Dependencies

```text
numpy
pandas
```

---

# ⚠️ Reproducibility Notes

Before applying the workflow to another site-year or dataset, verify:

- site-year identification;
- treatment labels and aliases;
- farmer-practice definition;
- implemented PNM definition;
- economic-optimum strategy;
- grid and block identifiers;
- retained grid areas;
- N-rate units;
- yield units;
- profit units;
- PFPN definition;
- availability of FP, PNM, and economic-optimum scenarios; and
- consistency with outputs produced by `03_N_response` and `04_multiscale_analysis`.

The notebook should be run only after the required upstream outputs have been generated.


---

[⬅️ Back to Main Repository](../README.md)
