# 📓 Manufacturing Line Productivity: Notebook Walkthrough

A section-by-section guide to `Manufacturing_Line_Productivity_EN.ipynb`: what each step does, why it is done that way, and what it finds.


## 🗺️ Notebook map

| Task | Sections | Goal |
|---|---|---|
| **1. Exploration and preparation** | 1.1 – 1.5 | Load, clean, reshape and join the data into one table per batch |
| **2. Descriptive statistics** | 2.1 – 2.3 | Measure duration, excess time, efficiency and downtime |
| **3. Operator performance** | 3.1 – 3.5 | Test whether operators differ, and how reliable the tests are |
| **4. Downtime factors** | 4.1 – 4.4 | Rank causes, split operator-related vs not, check links to product and operator |
| **5. Product performance** | 5.1 – 5.4 | Compare products, sizes and flavors against their own minimum time |
| **6. Interpretation** | 6.1 – 6.2 | Key figures, report, recommendations |

**Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `openpyxl`

## 📐 Definitions used everywhere

| Metric | Formula |
|---|---|
| **Actual duration** | end time − start time (minutes) |
| **Excess time** | actual duration − `Min batch time` |
| **Relative excess** | excess time / minimum time × 100 |
| **Efficiency** | minimum time / actual duration × 100 |
| **Overall efficiency** | total of minimum times / total of actual durations × 100 |

## 📥 Input data

Source file: `Manufacturing_Line_Productivity.xlsx`

| Sheet | Shape | Content |
|---|---|---|
| `Line productivity` | 38 × 6 | Date, product, batch, operator, start and end time |
| `Products` | 6 × 4 | Product, flavor, size, minimum batch time |
| `Downtime factors` | 12 × 3 | Factor number, description, operator-error flag |
| `Line downtime` | 39 × 13 | Wide table: minutes lost per batch and per factor |

---

## Task 1: Exploration and preparation

### 1.1 – 1.3 Import and quality checks
- Loads the 4 sheets with `pd.read_excel`.
- Prints types and missing values for each table.
- Checks duplicate batch IDs: **0 duplicates, 38 unique batches**.
- `Line downtime` shows many "missing" values, but they only mean *no stop of this type*, so they are not errors.

### 1.4 Reshape downtime: wide → long
`Line downtime` has one column per factor. The notebook promotes the first row to headers, then uses `melt` so that **one row = one stop** (batch, factor, minutes):

```python
stops = dt.melt(id_vars="Batch", var_name="Factor", value_name="Minutes")
stops = stops.dropna(subset=["Minutes"])
stops = stops.merge(downtime_factors, on="Factor", how="left")
```

Result: **61 recorded stops**, each tagged with its description and operator-error flag.

### 1.5 Build one row per batch
The `batches` table is the statistical unit. Joining stops directly onto batches would repeat batches and distort every average, so downtime is **aggregated first**, then joined.

| New column | Meaning |
|---|---|
| `Duration` | End − start, with `% 1 day` so batches crossing **midnight** stay correct |
| `Downtime` | Total stop minutes in the batch |
| `Downtime_op` / `Downtime_non_op` | Stops split by the operator-error flag |
| `Excess`, `Excess_pct`, `Efficiency` | Metrics defined above |

**Checks and decisions**
- ✅ Excess time equals recorded downtime: **maximum gap = 0.0 min**.
- ⚠️ Batch **422148** has no end time. It stays in downtime analyses but is **excluded from duration analyses** (no invented values), leaving **37 batches**.

---

## Task 2: Descriptive statistics

### 2.1 Production time

| Mean | Median | Min | Max | Std. dev. |
|---:|---:|---:|---:|---:|
| 100.8 min | 100.0 | 60.0 | 205.0 | 30.0 |

A histogram with KDE (mean and median lines) and a box plot show the spread. A mean above the median would signal a few very slow batches pulling the average up.

### 2.2 Excess time and efficiency
- Mean excess: **36.6 min** per batch
- Mean efficiency per batch: **66.9 %**
- **Overall efficiency: 63.6 %** (a ratio of totals, so long batches weigh more)
- Batches made in minimum time: **3 out of 37**

### 2.3 Downtime minutes
- Total: **1,388 min**, mean **36.5 min** per batch.
- Table by factor with minutes, occurrences and % of total, sorted by cost.
- Two charts: labeled bar plot (total per factor) and box plot (duration of each stop).

---

## Task 3: Operator performance

### 3.1 Questions and hypotheses
Five questions (excess time, efficiency, downtime per batch, operator-related downtime, downtime type), each with H₀ = *same for all operators* and H₁ = *at least one differs*. Threshold: **5 %**.

**Why these tests?** With 7 to 11 batches per operator and non-normal data, the notebook uses **Kruskal-Wallis** (no normality assumption) and **chi-square** for two categorical variables, with an expected-count check.

### 3.2 Summary by operator

| Operator | Batches | Mean excess | Mean efficiency |
|---|---:|---:|---:|
| Charlie | 11 | 34.9 | 71.0 % |
| Dee | 11 | 33.6 | 66.8 % |
| Dennis | 8 | 37.8 | 65.9 % |
| Mac | 7 | 42.9 | 61.5 % |

Three box plots with overlaid data points show excess, efficiency and downtime by operator.

### 3.3 Kruskal-Wallis results

| Variable | p-value | Verdict |
|---|---:|---|
| Excess time | 0.721 | no difference demonstrated |
| Efficiency | 0.435 | no difference demonstrated |
| Downtime per batch | 0.719 | no difference demonstrated |
| Operator-related downtime | 0.928 | no difference demonstrated |

### 3.4 Downtime type × operator
Cross-tabulation, heatmap and chi-square test (p = 0.684). **100 % of cells have an expected count below 5**, so the test is unreliable. The table is read as a *description*, not as proof.

### 3.5 Statistical power
A custom `power()` function uses the non-central F distribution to estimate the power of a 4-group ANOVA:

| Effect size (Cohen's f) | Power |
|---|---:|
| 0.10 (small) | 7 % |
| 0.25 (medium) | 20 % |
| 0.40 (large) | 46 % |
| 0.60 (very large) | 83 % |

> A non-significant result here means **inconclusive**, not "no difference". The notebook therefore draws **no conclusion about any individual operator**.

---

## Task 4: Downtime factors

### 4.1 Most costly and most frequent

| Factor | Minutes | Occurrences | Mean stop | Operator-related |
|---|---:|---:|---:|:---:|
| Machine adjustment | 332 | 12 | 27.7 | Yes |
| Machine failure | 254 | 11 | 23.1 | No |
| Inventory shortage | 225 | 9 | 25.0 | No |
| Batch change | 160 | 5 | 32.0 | Yes |
| Batch coding error | 145 | 6 | 24.2 | Yes |
| Other | 74 | 6 | 12.3 | No |
| Product spill | 57 | 3 | 19.0 | Yes |
| Calibration error | 49 | 3 | 16.3 | Yes |
| Labeling error | 42 | 2 | 21.0 | No |
| Label switch | 33 | 3 | 11.0 | Yes |
| Conveyor belt jam | 17 | 1 | 17.0 | No |

The top 3 by minutes are also the top 3 by frequency.

### 4.2 – 4.3 Operator-related vs not

| | Stops | Minutes | Mean stop | Share |
|---|---:|---:|---:|---:|
| Operator-related | 32 | 776 | 24.3 | 55.9 % |
| Not related | 29 | 612 | 21.1 | 44.1 % |

A Mann-Whitney test on stop duration gives **p = 0.965**: related stops are no longer than the others. A pie chart shows the split.

### 4.3 Factors by product and operator
Two heatmaps plus chi-square tests (factor × product p = 0.752, factor × operator p = 0.684). Counts are too small, so patterns are **leads to verify**.

---

## Task 5: Product performance

Products are always compared to **their own minimum time**, never on raw durations (CO-2L has a 98 min minimum against 60 min for the others).

### 5.1 Summary by product

| Product | Batches | Min time | Mean duration | Mean excess | Efficiency |
|---|---:|---:|---:|---:|---:|
| CO-600 (Cola, 600 ml) | 15 | 60 | 92.9 | 32.9 | 67.3 % |
| RB-600 (Root Beer, 600 ml) | 7 | 60 | 96.9 | 36.9 | 64.5 % |
| LE-600 (Lemon lime, 600 ml) | 6 | 60 | 88.2 | 28.2 | 71.0 % |
| DC-600 (Diet Cola, 600 ml) | 4 | 60 | 88.8 | 28.8 | 71.7 % |
| CO-2L (Cola, 2 L) | 4 | 98 | 159.3 | 61.3 | 63.8 % |
| OR-600 (Orange, 600 ml) | 1 | 60 | 135.0 | 75.0 | 44.4 % |

### 5.2 Size effect (Mann-Whitney)
Excess p = **0.082**, relative excess p = **0.864**, efficiency p = **0.864**. Only 4 batches are 2 L, so nothing is conclusive.

### 5.3 Flavor effect (Kruskal-Wallis)
Restricted to the most common format (**600 ml**) and to flavors with **at least 3 batches** (Orange is dropped). Efficiency by flavor: H = 0.80, **p = 0.848**.

### 5.4 Duration, minimum and downtime
- **Scatter 1:** actual duration vs minimum time, with a y = x reference line.
- **Scatter 2:** excess vs downtime, Spearman ρ = **1.00**. This is true **by construction** (excess is fully explained by recorded stops), not an independent finding.
- A summary table and a bar chart of the six main indicators close the section.

---

## Task 6: Interpretation and recommendations

### 6.1 Key figures
One code cell prints all main results and every test with its p-value, using the label *difference detected* or *inconclusive* at the 5 % level. All tests are **inconclusive**.

### 6.2 Report
Research questions, hypotheses, methods, interpretation, limitations, and six recommendations:

1. Tackle the 3 costliest downtime factors first.
2. Standardize operator-related actions (checklists, procedures, cross-training), without evaluating individuals.
3. Act on non-operator causes: preventive maintenance and supply planning.
4. Track efficiency batch by batch.
5. Collect better data: end time, shift, machine, stop duration.
6. Confirm the leads on more batches before any decision about people or products.

---

## 🧠 Design choices worth knowing

| Choice | Reason |
|---|---|
| One row per batch | Avoids repeated batches and biased averages |
| Aggregate downtime before joining | Same reason |
| `% 1 day` on durations | Handles batches that cross midnight |
| Exclude the batch with no end time from duration stats | No invented data |
| Non-parametric tests | Small groups, non-normal data |
| Power analysis | Shows what a non-significant test can and cannot tell |
| Compare to the product's own minimum | Products have different minimum times |

## ⚠️ Limitations

- 38 batches only; some products have 1 to 5.
- Operator, product and time of production are confounded.
- Many tests on little data: low power and risk of false positives.
- Cross-tabulations have counts too small for reliable chi-square tests.

