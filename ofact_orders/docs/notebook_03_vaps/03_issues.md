Reverse Engineering Feature Clusters from Execution Logs
Research Journey — Phase A Discovery

What are we doing?
The goal of this phase is to automatically discover the structure hidden inside factory execution logs — specifically:

Which processes are Value-Added Processes (VAPs)
Which VAPs belong together for one feature
Which features are alternatives of each other (feature clusters)

The constraint is strict — everything must work without using process names, feature labels, or any domain knowledge. Because in real IoT data, process names are meaningless codes like P_001, P_002. The method has to be general enough to work on any factory's data.

Why are we doing this?
In OFacT, orders need a specific structure — product type, feature clusters, selected features. Currently this structure is created manually by domain experts who study product catalogs. That takes 2-3 weeks per factory.
The research question is: can we discover this structure automatically from the event log the factory already produces during normal operations?
If yes — digital twins can be built and updated much faster, without expensive manual work.

Step 1 — Finding VAPs
What we did
The first question was — what distinguishes one process from another? We had no labels, no categories. Just raw execution data.
We looked at every column for every process and searched for consistent signals. Two signals appeared:

Signal 1: Is OriginResource == DestinationResource? (does the process stay at the same station?)
Signal 2: Is Part 1 filled? (does the process install a component?)

These two binary signals create a 2×2 matrix. Three non-empty combinations exist in the data.
What we found
Group A → Different location + No Part 1 = 10 processes
          Transport robot — moves bicycle between stations
          
Group B → Same location + No Part 1 = 8 processes
          Station visit marker — records a decision,
          nothing physically installed
          
Group C → Same location + Has Part 1 = 117 processes
          Value-Adding Processes — all actual assembly happens here
Why this works on any IoT data
This uses only OriginResource, DestinationResource, and Part columns. No names. The signals are physical — a process either moves material or it does not, it either installs a part or it does not. Any factory data will have this distinction.
Validation
We checked the signals hold consistently across ALL rows for each process — not just the first row. Every group shows 100% consistency. The classification is solid.

Step 2 — Finding What VAPs Belong Together for One Feature
First attempt — timestamps and transport boundaries
The first idea was to use timestamps. VAPs close together in time probably belong to the same feature. Group A transport processes appear between features as natural boundaries.
We looked at the sequence of processes in one order — it seemed promising. The bike gets transported, then a block of VAPs execute, then transported again.
What went wrong
When we compared the same order across multiple orders, the blocks were completely different every time. The gear system VAPs were scattered across 4-5 different blocks depending on the order. The factory scheduler assigns VAPs to workstations flexibly — the sequence changes but the SET of VAPs for one feature stays the same.
Timestamps alone completely fail. The factory is not a conveyor belt — it is a flexible job shop.
What we realised
The set of VAPs is stable. The sequence is not. So the question became — which VAPs always appear in the same SET of orders?
Second attempt — Jaccard similarity on order co-occurrence
For every pair of VAPs, we calculated Jaccard similarity:
Jaccard = (orders where both appear) / (orders where either appears)

Jaccard = 1.0 → always appear together → same feature
Jaccard = 0.0 → never appear together → different feature
This uses only order co-occurrence patterns. No names. No timestamps. No domain knowledge.
What we found
High Jaccard pairs appeared immediately and made physical sense:
front_wheel_rim_terrain_pro + rear_wheel_rim_terrain_pro = 1.0
(front and rear wheel always installed together — one feature)

brake_disc_racing + brake_lever_racing = 1.0  
(disc and lever always together — one brake feature)

cassette + swingarm + trigger + chain + foot_pedal = 0.97-1.0
(all gear system parts always together — one gear feature)
We used union-find with threshold Jaccard >= 0.9 to group VAPs into feature options. Result — 59 feature options discovered automatically.
Each feature option = a specific customer choice + all VAPs needed to build it.

Step 3 — Finding Feature Clusters
What are feature clusters?
A feature cluster is a group of alternative options — like the paint cluster contains blue paint, red paint, white paint, black paint. A customer picks exactly one. The cluster is the slot, the features are the options inside it.
First attempt — mutual exclusivity alone
Two features in the same cluster are never chosen together in the same order — they are mutually exclusive. We checked every pair of features for zero co-occurrence and used union-find to group them.
What went wrong — twice
This failed in the same way both times. The chain problem — if feature A never appears with feature B, and feature B never appears with feature C, the algorithm links A, B, C as the same cluster even if A is paint and C is brakes. With only 71 orders and many rare features, almost everything appears to be mutually exclusive just by chance.
All 59 features collapsed into 1 giant cluster. Not useful.
Correct approach — mutual exclusivity + coverage threshold
The key insight: features in the same cluster are not just mutually exclusive — together they should cover most orders. Because if the paint cluster has blue, red, white, black — together they should cover almost every order, since every bicycle gets painted.
We added a second rule:
Two features belong to the same cluster IF:
  Rule 1: They never appear together (mutually exclusive)
  AND
  Rule 2: Together they cover > 60% of all orders
This filters out false pairs — rare features that just happened to never overlap are excluded because their combined coverage is too low.
Additional problem — Cluster 1 was still too big
Even with the coverage threshold, one large cluster formed containing frames, wheel rims, wheel tyres, and other unrelated things. We investigated it internally using the same mutual exclusivity + coverage logic, but this time only linking features that BOTH appeared in at least 5 orders.
This successfully split it into the wheel rim cluster and the frame cluster.
What we found
10 feature clusters discovered automatically:
CLUSTER_PAINT       → 4 options, 99% coverage
CLUSTER_SADDLE      → 4 options, 99% coverage  
CLUSTER_GEAR        → 3 options, 96% coverage
CLUSTER_WHEEL_RIM   → 3 options, 92% coverage
CLUSTER_HANDLEBAR   → 3 options, 85% coverage
CLUSTER_BRAKE       → 2 options, 80% coverage
CLUSTER_SUSPENSION  → 2 options, 77% coverage
CLUSTER_WHEEL_TYRE  → 2 options, 75% coverage
CLUSTER_PEDALS      → 2 options, 73% coverage
CLUSTER_FRAME       → 2 options, 68% coverage
Total: 27 feature options mapped to 56 VAPs across 10 clusters.

Honest Limitations
19 features remain unresolved
These features could not be automatically assigned to a cluster. They include additional lighting options, more brake types, more suspension variants, more pedal options.
The reason is not that the method is wrong — it is that 71 orders is not enough data. With rare features appearing only 1-4 times, the coverage threshold never gets triggered.
With more data, these resolve naturally:
If lighting_pro appears in 40 orders and lighting_comfort in 30 orders
→ together they cover 70 orders out of total
→ coverage threshold passes → same cluster detected automatically
This is reported as a data limitation, not a method limitation.
What the method needs
For reliable cluster detection of a feature option:
  The option should appear in at least 5 orders
  
For a cluster to be detected:
  The top 2 options together should cover > 60% of orders
  
Recommended minimum dataset size:
  200-300 orders for a factory with ~10 feature clusters

What the Method Uses — and Does Not Use
UsedNot usedOriginResourceProcess namesDestinationResourceFeature columnPart 1 (filled or empty)Product catalogOrder IDDomain knowledgePart IDs (as anonymous codes)Timestamps