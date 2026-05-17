# Notebook 01 — Findings
**Confirmed facts and numbers from the data**


---

## Overview
This file contains only confirmed findings — things I can prove 
from the actual data output. No guesses, no assumptions.

---

## Finding 01 — Dataset Size

| File | Rows | Columns |
|---|---|---|
| executions.xlsx | 767 | 16 |
| orders.xlsx | 20 | 22 |

767 executions represent every manufacturing step across all 20 
bicycle orders. 20 orders is our ground truth for evaluation.

---

## Finding 02 — Two Types of Processes Exist

| Type | Count | How identified |
|---|---|---|
| VAP (Value Added Process) | 436 | Feature column is NOT empty |
| Transport / Logistics | 331 | Feature column IS empty |
| Total | 767 | — |

VAPs are the only rows relevant for order generation research.
Transport rows carry no customer order information.

---

## Finding 03 — Process Name Counts

| Category | Unique process names |
|---|---|
| Total | 108 |
| VAP processes | 103 |
| Transport processes | 5 |

Almost all factory variety comes from product configuration.
Only 5 different movement/logistics process types exist.

---

## Finding 04 — Executions Per Order

| Metric | Value |
|---|---|
| Minimum | 17 executions |
| Average | 38.4 executions |
| Maximum | 47 executions |

Variation is caused by different features triggering different 
numbers of VAPs. Complex features = more executions.

---

## Finding 05 — Features Per Order (Hard Rule)

Every single order has exactly 12 features — confirmed across 
all 20 orders with zero exceptions.

Generated orders must also always contain exactly 12 features.
This is a non-negotiable rule of the OFacT order structure.

---

## Finding 06 — Product Class

Only one product class exists in this dataset: frame_et.
All 20 bicycles are the same base product type.
Only the chosen features make each bicycle different.

Price range: €2,928.39 to €6,148.38
Price variation is caused entirely by feature selection.

---

## Finding 07 — Feature to VAP Relationship

Confirmed by tracing order 22650 completely:

| Feature | Number of VAPs triggered |
|---|---|
| black_metallic_f | 1 |
| saddle_trekking_male_f | 1 |
| suspension_terrain_extrem_f | 1 |
| dynamo_lightning_standard_f | 1 |
| pedale_racing_bike_pro_f | 1 |
| rims_terrain_standard_f | 2 |
| disc_brakes_standard_f | 2 |
| wheel_racing_bike_standard_f | 2 |
| customer_delivery_f | 2 |
| handlebar_comfort_with_sport_ring_f | 3 |
| female_trekking_carbon_f | 4 |
| gear_shift_racing_bike_f | 5 |

Order 22650 total: 44 executions, 25 of which were VAPs.

---

## Finding 08 — Global Feature Statistics

| Metric | Value |
|---|---|
| Total unique features | 51 |
| Maximum VAPs per feature | 6 |
| Minimum VAPs per feature | 1 |
| Average VAPs per feature | 2.0 |

Feature with most VAPs: gear_shift_standard_electric_f (6 VAPs)
Features with fewest VAPs: paint, lighting, saddle, pedals (1 VAP)

---

## Finding 09 — The 12 Feature Clusters

All 20 orders respect the one-feature-per-cluster rule. ✅

| Cluster | Number of options |
|---|---|
| FRAME | 3 |
| PAINT | 5 |
| SUSPENSION | 5 |
| SADDLE | 5 |
| HANDLEBAR | 6 |
| RIMS | 4 |
| WHEEL_TIRE | 4 |
| BRAKES | 4 |
| GEAR_SHIFT | 5 |
| PEDALS | 5 |
| LIGHTING | 5 (after fix) |
| DELIVERY | 1 |
| **Total** | **52 features** |

---

## Finding 10 — Historical Quotas (Top Picks)

| Cluster | Most chosen feature | Probability |
|---|---|---|
| FRAME | male_city_bike_f | 50% |
| PAINT | blue_metallic_f | 35% |
| SUSPENSION | suspension_terrain_extrem_f | 45% |
| SADDLE | saddle_junior_f | 50% |
| HANDLEBAR | handlebar_standard_with_horns_f | 35% |
| RIMS | rims_terrain_pro_f | 55% |
| WHEEL_TIRE | wheel_racing_bike_pro_f | 50% |
| DELIVERY | customer_delivery_f | 100% |

Full quota table saved to: outputs/historical_quotas.csv

---

## Finding 11 — Transformation Model Pattern

| Parts involved | VAP executions |
|---|---|
| 1 part | 65 |
| 2 parts | 264 |
| 3 parts | 105 |
| 4 parts | 2 |

Pattern confirmed:
- Part 0 = always the bicycle frame (main entity, goes in)
- Part 1 = the component being added (goes in)
- Output = same frame with component now attached

This matches the Part Assembly transformation type from 
the OFacT workshop slides exactly.

---

## Summary — What This Notebook Proved

1. The data is clean and consistent with the project description
2. VAP and transport processes are clearly separable
3. Every order always has exactly 12 features
4. Features map reliably to specific VAP processes
5. 12 feature clusters cover all 51 features (after fixing LIGHTING)
6. Historical quotas can be calculated from 20 orders
7. Transformation models follow a consistent Part Assembly pattern