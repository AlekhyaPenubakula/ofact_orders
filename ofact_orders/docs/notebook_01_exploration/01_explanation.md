# Notebook 01 — Explanation
**What every cell does and why we wrote it**

---

## Purpose of This Notebook
This was the very first notebook of the project.
The goal was simple — before writing any algorithm or doing any 
smart analysis, I needed to understand what the data actually looks 
like. What columns exist, what they mean, how the files connect to 
each other, and what the basic numbers are.

Think of this notebook as "getting to know the data" before doing 
anything serious with it.

---

## Cell 1 — Imports

### Code
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from collections import defaultdict
```

### What it does
Loads the Python libraries needed for the whole notebook.
- `pandas` — reads Excel files and handles tables
- `numpy` — handles numbers and calculations
- `matplotlib` — draws charts and graphs
- `defaultdict` — a special dictionary used later for grouping 
  features into clusters without crashing when a key is missing

### Why I wrote it
Without importing these tools first, every cell below would fail 
immediately. This is always the first cell in any Python notebook.

### What I gain
Nothing visible yet — but the tools are ready.

---

## Cell 2 — Load the Data Files

### Code
```python
exec_df  = pd.read_excel("../data/executions.xlsx")
order_df = pd.read_excel("../data/orders.xlsx")
print("Files loaded!")
```

### What it does
Reads both Excel files from the data/ folder and stores them as 
dataframes. A dataframe is like a table in memory that Python can 
work with — rows and columns, just like Excel but inside Python.

The `../` means go one folder up from notebooks/ then into data/.

### Why I wrote it
All analysis depends on having the raw data available. This is the 
foundation of everything.

### What I gain
Two tables ready to use:
- `exec_df` — the event log (767 rows)
- `order_df` — the 20 real orders (ground truth)

---

## Cell 3 — Check Shapes

### Code
```python
print("Executions shape:", exec_df.shape)
print("Orders shape:", order_df.shape)
```

### What it does
Prints how many rows and columns each file has.
Shape means (rows, columns).

### Why I wrote it
This is the very first sanity check. Did the files load correctly?
Are the numbers what I expected from reading the exposé?

### What I gain
- executions.xlsx → 767 rows, 16 columns ✅
- orders.xlsx → 20 rows, 22 columns ✅
Both match what was described in the project documentation.

---

## Cell 4 — Look at Column Names and Missing Values

### Code
```python
for col in exec_df.columns:
    print(col, "->", exec_df[col].notna().sum())
```

### What it does
For every column in executions.xlsx, counts how many rows actually 
have a value. Rows with no value show as NaN (Not a Number) in 
pandas — meaning the cell was empty in Excel.

### Why I wrote it
Missing values always tell a story in data. If a column is only 
half filled, it means something specific is happening — not that 
the data is broken.

### What I gain
The most important discovery of the notebook:
- `Feature` column → only 436 out of 767 rows have a value
- This means 331 rows have NO feature at all
- This led directly to the VAP vs Transport discovery

---

## Cell 5 — VAPs vs Transport Split

### Code
```python
with_feature    = exec_df["Feature"].notna().sum()
without_feature = exec_df["Feature"].isna().sum()
```

### What it does
Counts how many executions have a feature (VAP processes) and how 
many do not (transport/logistics processes). Then draws a bar chart.

### Why I wrote it
Understanding this split is critical for the whole research.
Only VAP processes are relevant for order generation. Transport 
processes carry no information about what the customer ordered —
they just move parts around the factory.

### What I gain
- 436 VAPs (57% of all executions) — these matter for research
- 331 transport processes (43%) — logistics only, skip for now
- Key rule: filter data with exec_df["Feature"].notna() whenever 
  I only want VAP rows

---

## Cell 6 — Unique Process Names

### Code
```python
all_procs   = exec_df["Process Name"].nunique()
vap_procs   = exec_df[exec_df["Feature"].notna()]["Process Name"].nunique()
trnsp_procs = exec_df[exec_df["Feature"].isna()]["Process Name"].nunique()
```

### What it does
Counts how many different process names exist in total, and split 
by type.

### Why I wrote it
To understand the complexity of the factory — how many different 
things actually happen during production.

### What I gain
- 108 total unique processes
- 103 are VAP processes
- Only 5 are transport processes
This shows that almost all variety in the factory comes from the 
product configuration, not from logistics.

---

## Cell 7 — Executions Per Order

### Code
```python
execs_per_order = exec_df.groupby("Order Identifier").size()
```

### What it does
Groups all executions by their Order Identifier and counts how many 
process steps each order triggered. Then draws a bar chart showing 
all 20 orders.

### Why I wrote it
I wanted to understand how complex each order is — does every 
bicycle take the same number of steps to build, or does it vary?

### What I gain
- Minimum: 17 executions for one order
- Average: 38.4 executions per order
- Maximum: 47 executions for one order
The variation exists because different features trigger different 
numbers of VAPs. Complex features like gear_shift trigger 6 VAPs 
while simple ones like paint trigger only 1.

---

## Cell 8 — Orders Column Names

### Code
```python
for col in order_df.columns:
    print(f"  {col}")
```

### What it does
Prints all 22 column names from orders.xlsx so I can understand 
the structure of a real order.

### Why I wrote it
Before doing any analysis on orders, I need to know what 
information each order contains.

### What I gain
Orders have: Identifier, Product Class, Price, Customer, dates, 
Urgent flag, and Feature 0 through Feature 11 — 12 feature slots 
per order.

---

## Cell 9 — Features Per Order

### Code
```python
feature_cols = [c for c in order_df.columns if c.startswith("Feature")]
order_df["num_features"] = order_df[feature_cols].notna().sum(axis=1)
```

### What it does
Finds all columns named "Feature 0" through "Feature 11" and counts 
how many are filled in for each order.

### Why I wrote it
I wanted to check — does every order always have all 12 features, 
or do some orders have fewer?

### What I gain
Every single order has exactly 12 features — no exceptions across 
all 20 orders. This becomes a hard rule: any generated order must 
also always have exactly 12 features.

---

## Cell 10 — Product Class and Price

### Code
```python
print("Product classes:", order_df["Product Class"].unique())
print(f"Price range: {order_df['Price'].min()} — {order_df['Price'].max()}")
```

### What it does
Shows what product types exist and plots the price distribution 
as a histogram.

### Why I wrote it
To understand the scope of the dataset — are there multiple product 
types or just one?

### What I gain
- Only one product class: frame_et (all 20 bicycles are the same 
  base type)
- Price ranges from €2,928 to €6,148
- Price variation is caused entirely by which features were chosen

---

## Cell 11 — Tracing One Order End to End

### Code
```python
example_order_id = order_df["Identifier"].iloc[0]
order_execs = exec_df[exec_df["Order Identifier"] == example_order_id]
vap_execs = order_execs[order_execs["Feature"].notna()]
```

### What it does
Picks order 22650 and finds all its executions. Then filters to 
only the VAP executions and shows which process ran for which 
feature.

### Why I wrote it
This is the most important cell for building intuition. Numbers 
and counts are useful, but actually following ONE complete order 
through the factory shows exactly how the whole chain works.

### What I gain
The complete confirmed picture for order 22650:
- 44 total executions
- 25 of them are VAPs
- Each feature triggered 1 to 5 specific VAP processes
- The chain is: customer picks feature → factory runs VAPs
This is the core logic the whole research is built on.

---

## Cell 12 — Feature to VAP Mapping (All Orders)

### Code
```python
vap_df = exec_df[exec_df["Feature"].notna()][["Feature", "Process Name"]].drop_duplicates()
feature_to_vaps = vap_df.groupby("Feature")["Process Name"].apply(list).reset_index()
```

### What it does
For every unique feature across all 20 orders, finds all the VAP 
process names it triggers. Groups them and counts.

### Why I wrote it
I needed the global picture — not just for one order but for all 
51 features across the entire dataset.

### What I gain
- 51 unique features total
- Each triggers between 1 and 6 VAPs
- gear_shift_standard_electric_f triggers the most (6 VAPs)
- paint and saddle features trigger the least (1 VAP each)
- Average is 2.0 VAPs per feature

---

## Cell 13 — Feature Clusters Definition

### Code
```python
FEATURE_CLUSTERS = {
    "FRAME": [...],
    "PAINT": [...],
    "SUSPENSION": [...],
    ...12 clusters total...
}
```

### What it does
Manually defines 12 groups of features based on reading the 
feature names. Features with similar names are grouped together — 
e.g. all saddle options go in SADDLE cluster, all paint colors 
go in PAINT cluster.

### Why I wrote it
In OFacT, a Feature Cluster is a group of mutually exclusive 
options — a customer picks exactly one per cluster. I needed to 
define these clusters to validate my understanding and to later 
calculate probabilities for order generation.

### What I gain
A hypothesis — 12 clusters covering all 51 features. This needs 
to be validated before I can trust it.

---

## Cell 14 — Cluster Validation

### Code
```python
for _, row in order_df.iterrows():
    cluster_counts = defaultdict(list)
    for f in chosen_features:
        cluster = feature_to_cluster.get(f, "UNKNOWN")
        cluster_counts[cluster].append(f)
    violations = {c: fs for c, fs in cluster_counts.items() if len(fs) > 1}
```

### What it does
Goes through all 20 orders and checks two things:
1. Does any order pick more than one feature from the same cluster?
2. Does any feature appear that was not assigned to any cluster?

### Why I wrote it
The cluster definition is only useful if it is correct. Validation 
against real orders is the proof. If an order picked two paint 
colors, my PAINT cluster would be wrong.

### What I gain
- ✅ No order ever picked two features from the same cluster
- ⚠️ One warning: dynamo_lightning_comfort_f in order 22669 was 
  not in my cluster definition
- This means my manual definition was almost correct but missed 
  one feature — it exists in orders.xlsx but not in executions.xlsx

  later I fixed the issue...

---

## Cell 15 — Historical Quotas

### Code
```python
feature_counts["probability"] = feature_counts.groupby("cluster")["count"].transform(
    lambda x: x / x.sum()
)
```

### What it does
Counts how often each feature was chosen across all 20 orders 
and converts the count to a probability (percentage).

### Why I wrote it
When generating a new order, I need to pick one feature per 
cluster. These probabilities tell me which features real customers 
chose more often — so my generated orders reflect realistic 
customer behaviour.

### What I gain
The historical quota table — the most important output of this 
notebook. For example:
- FRAME: male_city_bike_f chosen 50% of the time
- RIMS: rims_terrain_pro_f chosen 55% of the time
- DELIVERY: customer_delivery_f chosen 100% of the time (always)
Saved to outputs/historical_quotas.csv

---

## Cell 16 — Transformation Model Preview

### Code
```python
vap_parts_clean = exec_df[exec_df["Feature"].notna()][part_cols].notna().sum(axis=1)
print(vap_parts_clean.value_counts().sort_index())
```

### What it does
Looks at Part 0, Part 1, Part 2, Part 3 columns for all VAP 
executions and counts how many parts are typically involved in 
each process step.

### Why I wrote it
Transformation models describe what goes in and what comes out 
of each VAP. This is a first preview before the dedicated 
Notebook 03 analysis.

### What I gain
- Most VAPs (264 cases) involve exactly 2 parts
- Part 0 is always the bicycle frame (main entity)
- Part 1 is always the component being added (paint, saddle, etc.)
- This matches the Part Assembly transformation type from the 
  OFacT workshop slides exactly