# 🌽 Precision Nitrogen Management (PNM) Evaluation

This folder contains the final agronomic and economic evaluation of alternative nitrogen (N) management strategies. The workflow uses outputs generated from the previous analytical steps to compare **farmer practice (FP)**, alternative N-management scenarios, implemented **precision nitrogen management (PNM)**, and the estimated **economic optimum**. The main objectives are to quantify:

- total N input;
- grain yield;
- partial factor productivity of applied N (PFPN);
- partial profit;
- economic gain relative to FP;
- PNM economic potential;
- realized economic benefit;
- potential capture;
- remaining economic opportunity; and
- spatial profit-potential zones.

---

## 📂 Files

```text
05_PNM_evaluation/
│
├── 01_PNM_Evaluation.ipynb
└── README.md
```

### Notebook

[`01_PNM_Evaluation.ipynb`](01_PNM_Evaluation.ipynb)

---

# 🔄 Overall Workflow

```text
03_N_response
Grid-specific EONR
        │
        ▼
04_multiscale_analysis
Block- and grid-level information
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

# 1️⃣ Input Data

The notebook uses outputs generated in the previous repository folders. From:

[`04_multiscale_analysis`](../04_multiscale_analysis/)

```text
outputs/multiscale/
├── eligible_grids.csv
├── block_treatment_summary.csv
└── block_onr_summary.csv
```

and from:

[`03_N_response`](../03_N_response/)

```text
outputs/n_response/
└── grid_AONR_EONR_summary.csv
```

The grid-specific economic optimum is based on the EONR estimated using the selected **Stacking ML** workflow.

---

# 2️⃣ N-Management Scenarios

The evaluated management scenarios differ among site-years.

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

The implemented PNM scenario represents the integration of the actual variable-rate N treatments assigned within the field.

---

# 3️⃣ Agronomic Performance

Agronomic performance is evaluated using:

```text
Total N
Grain Yield
PFPN
```

---

## Total Applied Nitrogen

Total N represents the total fertilizer N applied under each management scenario. For grid \(i\):

$$
N_i = N_{\mathrm{preplant},i}
+ N_{\mathrm{sidedress},i}
+ N_{\mathrm{starter},i}
$$

where:

- \(N_i\) = total applied N;
- \(N_{\mathrm{preplant},i}\) = preplant N;
- \(N_{\mathrm{sidedress},i}\) = sidedress N;
- \(N_{\mathrm{starter},i}\) = starter N.

---

# 4️⃣ Partial Factor Productivity of Applied N

Partial factor productivity of applied N (\(\mathrm{PFP_N}\)) measures grain production per unit of fertilizer N applied.

For analytical unit \(i\):

$$
\mathrm{PFP}_{N,i}
=
\frac{Y_i}{N_i}
$$

where:

- \(Y_i\) = grain yield;
- \(N_i\) = total applied N.

Higher \(\mathrm{PFP_N}\) indicates greater grain production per unit of applied N.

---

# 5️⃣ Economic Performance

Partial profit is calculated as grain revenue minus fertilizer N cost. For N-management scenario \(s\):

$$
\Pi_{i,s}
=
P_Y Y_{i,s}
-
P_N N_{i,s}
$$

where:

- \(\Pi_{i,s}\) = partial profit for grid \(i\) under scenario \(s\);
- \(P_Y\) = grain price;
- \(Y_{i,s}\) = grain yield;
- \(P_N\) = fertilizer N price;
- \(N_{i,s}\) = applied N rate.

---

# 6️⃣ Profit Difference Relative to Farmer Practice

Farmer practice (FP) is used as the primary economic reference. The profit difference for scenario \(s\) is:

$$
\Delta \Pi_{i,s}
=
\Pi_{i,s}
-
\Pi_{i,\mathrm{FP}}
$$

where:

- \(\Pi_{i,s}\) = profit under management scenario \(s\);
- \(\Pi_{i,\mathrm{FP}}\) = profit under farmer practice.

Interpretation:

$$
\Delta \Pi_{i,s} > 0
$$

indicates an economic improvement relative to FP, whereas

$$
\Delta \Pi_{i,s} < 0
$$

indicates lower economic performance than FP.

---

# 7️⃣ Economic Optimum

The economic optimum represents management at the grid-specific EONR estimated from the fitted yield–N response. For grid \(i\):

$$
N^{*}_{i}
=
\operatorname*{arg\,max}_{N}
\left[
P_Y \hat{Y}_i(N)
-
P_N N
\right]
$$

where:

- \(N^{*}_{i}\) = grid-specific EONR;
- \(\hat{Y}_i(N)\) = fitted yield response to N;
- \(P_Y\) = grain price;
- \(P_N\) = fertilizer N price.

The corresponding optimum profit is:

$$
\Pi^{*}_i
=
P_Y\hat{Y}_i(N^{*}_{i})
-
P_NN^{*}_{i}
$$

This represents the attainable economic benchmark for each grid.

---

# 8️⃣ PNM Economic Potential

PNM potential represents the maximum economic improvement available relative to farmer practice. For grid \(i\):

$$
\mathrm{Potential}_i
=
\Pi^{*}_i
-
\Pi_{i,\mathrm{FP}}
$$

where:

- \(\Pi^{*}_i\) = profit under the grid-specific economic optimum;
- \(\Pi_{i,\mathrm{FP}}\) = profit under farmer practice.

A larger positive value indicates greater opportunity for improving N management.

---

# 9️⃣ Realized PNM Benefit

The realized benefit represents the economic gain actually achieved by implemented PNM relative to FP.

For grid \(i\):

$$
\mathrm{Realized}_i
=
\Pi_{i,\mathrm{PNM}}
-
\Pi_{i,\mathrm{FP}}
$$

where:

- \(\Pi_{i,\mathrm{PNM}}\) = profit under implemented PNM;
- \(\Pi_{i,\mathrm{FP}}\) = profit under farmer practice.

---

# 🔟 Remaining Economic Opportunity

Remaining opportunity represents the economic potential that was **not captured** by implemented PNM. For grid \(i\):

$$
\mathrm{Remaining}_i
=
\Pi^{*}_i
-
\Pi_{i,\mathrm{PNM}}
$$

Equivalently:

$$
\mathrm{Remaining}_i
=
\mathrm{Potential}_i
-
\mathrm{Realized}_i
$$

This metric identifies locations where further improvement in N recommendations may provide additional economic benefit.

---

# 1️⃣1️⃣ Area-Weighted Aggregation

Because grids and blocks may differ in retained area, agronomic and economic metrics are summarized using area-weighted means. For any variable \(X\):

$$
\bar{X}_{w}
=
\frac{
\sum_{i=1}^{n} A_i X_i
}{
\sum_{i=1}^{n} A_i
}
$$

where:

- \(X_i\) = value for analytical unit \(i\);
- \(A_i\) = retained area of analytical unit \(i\);
- \(n\) = number of analytical units.

Area weighting is applied to:

```text
Total N
Yield
PFPN
Profit
PNM potential
Realized benefit
Remaining opportunity
```

---

# 1️⃣2️⃣ Potential Capture

Potential capture represents the proportion of available economic potential realized by implemented PNM. It is calculated using **area-weighted aggregate gains**, rather than by averaging grid-level percentages.

$$
\mathrm{Potential\ Capture}
=
100
\times
\frac{
\overline{\mathrm{Realized}}_{w}
}{
\overline{\mathrm{Potential}}_{w}
}
$$

Equivalently:

$$
\mathrm{Potential\ Capture}
=
100
\times
\frac{
\displaystyle\sum_{i=1}^{n}
A_i
\left(
\Pi_{i,\mathrm{PNM}}
-
\Pi_{i,\mathrm{FP}}
\right)
}{
\displaystyle\sum_{i=1}^{n}
A_i
\left(
\Pi^{*}_{i}
-
\Pi_{i,\mathrm{FP}}
\right)
}
$$

where \(A_i\) is the retained area of grid \(i\).

This formulation ensures that larger management areas contribute proportionally to field-level economic performance.

---

# 1️⃣3️⃣ PNM Evaluation Framework

The relationship among the economic metrics is:

$$
\mathrm{Potential}
=
\mathrm{Realized}
+
\mathrm{Remaining}
$$

or:

$$
\Pi^{*}
-
\Pi_{\mathrm{FP}}
=
\left(
\Pi_{\mathrm{PNM}}
-
\Pi_{\mathrm{FP}}
\right)
+
\left(
\Pi^{*}
-
\Pi_{\mathrm{PNM}}
\right)
$$

Conceptually:

```text
Farmer Practice
      │
      │────────────── PNM Potential ──────────────│
      │                                            │
      ▼                                            ▼
Implemented PNM                           Economic Optimum
      │                                            │
      │──── Realized Benefit ────│                 │
      │                          │                 │
      └──────────────────────────┴─────────────────┘
                        │
                        ▼
               Remaining Opportunity
```

This distinguishes:

- the total economic opportunity available;
- the portion captured by current PNM; and
- the portion remaining for future improvement.

---

# 1️⃣4️⃣ Profit-Potential Zones

Spatial heterogeneity in economic opportunity is evaluated using cumulative profit-potential zones. Let:

$$
G_i
=
\Pi^{*}_i
-
\Pi_{i,\mathrm{FP}}
$$

where \(G_i\) is the potential profit gain for grid \(i\).

The zones are defined as:

### Whole Field

$$
\mathcal{Z}_{\mathrm{WF}}
=
\{i : \text{all valid grids}\}
$$

### Moderate Potential

$$
\mathcal{Z}_{25}
=
\{i : G_i \geq 25\ \$/\mathrm{ha}\}
$$

### High Potential

$$
\mathcal{Z}_{50}
=
\{i : G_i \geq 50\ \$/\mathrm{ha}\}
$$

### Very High Potential

$$
\mathcal{Z}_{75}
=
\{i : G_i \geq 75\ \$/\mathrm{ha}\}
$$

Therefore:

$$
\mathcal{Z}_{75}
\subseteq
\mathcal{Z}_{50}
\subseteq
\mathcal{Z}_{25}
\subseteq
\mathcal{Z}_{\mathrm{WF}}
$$

The zones are therefore **cumulative rather than mutually exclusive**.

---

# 1️⃣5️⃣ Area Share of Profit-Potential Zones

For zone \(z\), area share is calculated as:

$$
\mathrm{AreaShare}_z
=
100
\times
\frac{
\displaystyle\sum_{i \in z} A_i
}{
\displaystyle\sum_{i=1}^{n} A_i
}
$$

where:

- \(A_i\) = retained grid area;
- \(z\) = selected profit-potential zone.

For every zone, the following metrics are summarized:

```text
Area
Area share
PNM potential
Realized benefit
Potential capture
Remaining opportunity
```

---

# 1️⃣6️⃣ Scenario-Specific Field Performance

For management scenario \(s\), the area-weighted field-level N rate is:

$$
\bar{N}_{s}
=
\frac{
\sum_i A_iN_{i,s}
}{
\sum_iA_i
}
$$

Area-weighted yield is:

$$
\bar{Y}_{s}
=
\frac{
\sum_i A_iY_{i,s}
}{
\sum_iA_i
}
$$

Area-weighted PFPN is:

$$
\overline{\mathrm{PFP_N}}_{s}
=
\frac{
\sum_i A_i\mathrm{PFP}_{N,i,s}
}{
\sum_iA_i
}
$$

and area-weighted profit is:

$$
\bar{\Pi}_{s}
=
\frac{
\sum_i A_i\Pi_{i,s}
}{
\sum_iA_i
}
$$

The field-level profit difference relative to FP is:

$$
\Delta\bar{\Pi}_{s}
=
\bar{\Pi}_{s}
-
\bar{\Pi}_{\mathrm{FP}}
$$

---

# 1️⃣7️⃣ Unit Conversion

The computational datasets use U.S. customary units, whereas the manuscript reports results primarily in SI units. The notebook converts:

### Nitrogen

$$
N_{\mathrm{kg\,ha^{-1}}}
=
1.120851156
\times
N_{\mathrm{lb\,ac^{-1}}}
$$

### Corn Grain Yield

$$
Y_{\mathrm{t\,ha^{-1}}}
=
0.0627704
\times
Y_{\mathrm{bu\,ac^{-1}}}
$$

### Economic Return

$$
\Pi_{\$/\mathrm{ha}}
=
2.47105381
\times
\Pi_{\$/\mathrm{ac}}
$$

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

Contains observed and ML-predicted block-level performance under the evaluated N-management scenarios.

---

## `field_scenario_summary.csv`

Contains area-weighted field-scale summaries of:

```text
Total N
Yield
PFPN
Profit
ΔProfit relative to FP
```

---

## `pnm_potential_capture.csv`

Contains grid-specific economic benchmarking metrics:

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

including:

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
Spatially aligned data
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
Yield–N response curves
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
Agronomic and economic performance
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

# ⚠️ Data Availability

The original on-farm datasets are not distributed with this repository because they are owned by participating farmers and are subject to privacy and data-sharing restrictions. Users applying this workflow to another dataset should verify:

- site-year definitions;
- treatment labels;
- farmer-practice scenario;
- implemented PNM scenario;
- economic-optimum scenario;
- grid and block identifiers;
- retained grid areas;
- N-rate units;
- yield units;
- fertilizer and grain prices;
- PFPN definitions; and
- consistency with outputs generated by `03_N_response` and `04_multiscale_analysis`.

---

[⬅️ Back to Main Repository](../README.md)
