### Why it happened
I built the cluster list by reading feature names from 
executions.xlsx. But dynamo_lightning_comfort_f exists only in 
orders.xlsx — it was chosen by order 22669 as a lighting option 
but has no recorded VAP execution in the event log.

Because I only read one file when building clusters, I missed 
a feature that only appears in the other file.

### What I fixed
Added dynamo_lightning_comfort_f to the LIGHTING cluster:

```python
"LIGHTING": [
    "battery_lightning_standard_f",
    "dynamo_lightning_standard_f",
    "dynamo_lightning_comfort_f",   # added after validation warning
    "lightning_pro_f",
    "no_lightning_f",
]
```

### What this teaches me
Manual cluster definition from one file alone is not safe.
Notebook 02 must read BOTH files when discovering clusters 
automatically to avoid missing any features.

---

## Issue 02 — Data Inconsistency Between Files
**Severity:** Low
**Status:** 🔄 Noted, to monitor

### What happened
dynamo_lightning_comfort_f exists in orders.xlsx (order 22669)
but has NO corresponding execution in executions.xlsx.

This means a customer chose this lighting feature but there is 
no record of the factory actually executing the corresponding 
VAP process.

### Possible explanations
- The execution was not recorded (logging error)
- The process ran under a different name than expected
- This is a known data quality limitation of the dataset

### Impact on research
For Notebook 01 and 02 this does not block progress.
For Notebook 03 (transformation models), this feature will have 
no transformation data — it will need to be handled specially.

### Action
Note this in RESEARCH_DIARY.md and raise with supervisor 
if it causes problems in later notebooks.

---

## Issue 03 — DELIVERY Cluster Has Only One Option
**Severity:** Low
**Status:** 🔄 Open question

### What happened
The DELIVERY cluster contains only one feature:
customer_delivery_f — and it appears in ALL 20 orders (100%).

### Why this is unusual
A cluster is supposed to represent a customer choice between 
options. But if there is only one option and it is always chosen,
it is not really a choice — it is a mandatory step.

### Questions this raises
- Should DELIVERY be treated as a cluster or as a fixed step?
- Should generated orders always include customer_delivery_f 
  automatically rather than sampling it from a cluster?
- Or does this cluster sometimes have other options in 
  real-world factories not seen in this 20-order dataset?

### Current decision
Keep it as a cluster for now with 100% probability.
Revisit in Notebook 04 when building the order generator.

---

## Issue 04 — Small Dataset Size (20 Orders)
**Severity:** Medium
**Status:** 🔄 Ongoing limitation

### What this means
With only 20 orders, probability estimates are not very reliable.
A feature appearing once has 5% probability — but is that real 
customer behaviour or just a coincidence in this small sample?

### Impact
Some features appear very rarely:
- suspension_standard_f: 5% (1 order)
- black_metallic_f: 5% (1 order)
- rims_trekking_f: 5% (1 order)

These low-frequency features are kept in the cluster definitions 
because removing them would make the generator unable to produce 
certain valid configurations.

### What to remember
Results from this 20-order dataset should always be described 
as "preliminary" in the thesis. Semester 3 with the Fraunhofer 
industrial dataset will provide more reliable statistics.

---

## Issue 05 — Clusters Defined Manually
**Severity:** Medium
**Status:** 🔄 To be solved in Notebook 02

### What this means
In this notebook I defined the 12 clusters by reading feature 
names myself and grouping them based on naming patterns.

This approach has two problems:
1. It can miss features (as proved by the LIGHTING issue above)
2. It does not scale — a new factory with different naming 
   conventions would require starting from scratch manually

### Why this matters for research
The whole point of the project is to discover these structures 
automatically from the event log, not manually. So Notebook 01 
is really just building a baseline hypothesis that Notebook 02 
will then try to reproduce algorithmically.

### Next step
Notebook 02 will use co-occurrence analysis to discover clusters 
automatically and compare the result to the manual definition 
from this notebook.

---

## Open Questions — To Answer in Future Notebooks

| Question | Will be answered in |
|---|---|
| Can clusters be discovered automatically? | Notebook 02 |
| Why does dynamo_lightning_comfort_f have no execution? | Notebook 03 |
| Should DELIVERY be a cluster or a fixed step? | Notebook 04 |
| Are rare features (5%) real or data noise? | Notebook 03 + 04 |
| What exactly are the 6 VAPs of gear_shift_standard_electric? | Notebook 03 |
| Can price be used to validate generated orders? | Notebook 04 |

---

## Why I Am Moving to Notebook 02

Notebook 01 proved that the data is understandable and that 
manual cluster definition works — but it also revealed three 
important limitations:

1. Manual definition missed a feature (LIGHTING issue)
2. Manual definition does not scale to new factories
3. The clusters need to be discovered from data, not by 
   a human reading names — because that is the actual 
   research contribution of this project

Notebook 02 addresses all three by trying to discover the same 
12 clusters automatically using only the patterns in the data,
without any human reading feature names.

If the algorithm produces the same 12 clusters that I found 
manually, that is strong evidence the approach works.
If it finds different clusters, that is also valuable — it means 
my manual definition was wrong somewhere.