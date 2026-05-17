while working to find the value added process I have found three groups , based on the starting and ending location and part 1 filled  or not.

Group A : it is  a Transportation group
Group B: where it a special group which tells what is the specfic feature choosed by the customer, does he want to skip and thing or any speciality. in a way considered as VAP.
Group C : A proper vaps triggered by group B , here multiple processes happens for single feature and this is the main column for finding the features.


now my current step is to find the 

1. VAps (Almost found and in last stage of finding the relations)
2. finding what vaps go together for single feature(need to start with it, need find a logic how to use group B and C to find vaps grouping)
3. Then find the feaures , if had found proper grouping, then can directly fetch features and could validate them with in formation I already have.



but the question is what I have to do with no lighting customisations from group B?


Group B with exclusive Group C links → feature with sub-parts (e.g. handlebar type)
Group B with NO Group C links → feature with no installation needed (e.g. no lighting, junior frame)
Both types are valid features — they just have different "weight"


Step 1 — Find all feature SLOTS
         Look at which Group B processes are "mutually exclusive" 
         per order (only one handlebar type per order, only one lighting type)
         → Each mutex group = one SLOT (one feature dimension)

Step 2 — Find what fills each SLOT
         For each slot, list all possible values 
         (e.g. handlebar slot can be: Retro, comfort, standard_with_horns, racing_bike...)

Step 3 — For each slot value, find the Group C sub-processes
         handlebar_Retro → always installs ring + grips_Retro
         handlebar_comfort → always installs ring_comfort + grips_comfort

Step 4 — Build a feature matrix
         Rows = orders, Columns = slots, Values = which option was chosen

Step 5 — Cluster orders by this matrix
         Orders with similar slot choices → same customer profile


The key challenge is Step 1 — finding which Group B processes are mutually exclusive (i.e. belong to the same slot). Want me to run that analysis now and show you what the slots look like from the data?


1.What do 1, 2, 3 Group B processes mean?
Each Group B process is a decision marker. It says "for this order, THIS option was chosen for THIS slot."

Order with 1 Group B → only 1 optional decision was made
Order with 2 Group B → 2 optional decisions were made
Order with 3 Group B → 3 optional decisions were made

They do NOT trigger Group C. They just co-exist in the same order. Group C processes run independently — they are not caused by Group B.

2. Does one B process trigger all Group C processes?
No. Think of it this way:
One ORDER contains:
├── Group B process 1  → marks "customer chose handlebar type X"
├── Group B process 2  → marks "customer chose no lighting"
├── Group C process 1  → installs frame
├── Group C process 2  → installs brakes
├── Group C process 3  → installs ring for handlebar X
├── Group C process 4  → installs grips for handlebar X
├── Group C process 5  → installs gear system
├── ... more Group C
└── Group A processes  → transport between stations
Group B and Group C are siblings inside the same order. They don't trigger each other. The factory system schedules them all together for one order.

3. Slots concept — detailed
Imagine every bicycle has a configuration sheet with fixed rows:
SLOT 1: Handlebar type    → [Retro / Comfort / Standard / Racing / ...]
SLOT 2: Lighting system   → [No light / Standard light / Pro light / ...]
SLOT 3: Frame type        → [Standard / Junior / ...]
SLOT 4: Brakes            → [Disc standard / Disc racing / ...]
SLOT 5: Gear system       → [Basic / Pro / ...]
... and so on
Every order fills every slot with one option. That combination of choices = the customer's feature configuration.
Group B processes mark the slots where the customer chose a non-default or special option that needed recording. Group C processes do the actual work for ALL slots.



RAW DATA (executions)
        │
        ▼
┌─────────────────────────────────────────┐
│  CLASSIFY by Origin==Destination + Part1│
└─────────────────────────────────────────┘
        │
        ├──► GROUP A (Origin ≠ Destination)
        │    → Transport robot
        │    → No parts installed
        │    → IGNORE completely
        │
        ├──► GROUP B (Origin == Destination, No Part 1)
        │    → Station visit marker
        │    → Records "customer chose X, nothing to install"
        │    → Covers only 3 slots (handlebar, lighting, frame-junior)
        │    → USEFUL as supporting evidence only
        │
        └──► GROUP C (Origin == Destination, Has Part 1)
             → Actual assembly work
             → Parts installed here
             → ALL slots represented here
             → THIS is where features live
                    │
                    ▼
        "Always together" logic
        → Groups C processes that appear
          in IDENTICAL order sets
        → Gives us 61 feature VARIANTS
                    │
                    ▼
        NOW STUCK: how to group
        61 variants into SLOTS?



Jaccard = |orders with both A and B| / |orders with A or B|

Jaccard = 1.0 → always together → same feature
Jaccard = 0.0 → never together → different features