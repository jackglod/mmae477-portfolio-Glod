# Design Decision Log

Every consequential design decision gets a row **when it is made**, not
reconstructed later. This log is the backbone of every design review and
defense this semester, they ask exactly these questions.

| # | Date | Decision | Alternatives considered | Criteria used | Evidence (link) | Assumptions still uncertain |
|---|---|---|---|---|---|---|
| 1 |8.21.26 |Chose to devlop an autonomous mapping and reconnaissance drone designed for terrain assessment and search-and-rescue applications.  | *unmanned| *component availability, familiarity, scope* | *`00-drone-sizing-exercise/sizing-table.csv`* | *how these numbers compare to the real course constraints, not yet set* |
| 2 | 8.28.26 | Refined the initial drone sizing by replacing rough component estimates with specific parts and verified masses. Selected the iFlight XING2 2207 2755KV motor and verified that it provides sufficient hover thrust for the 541.86 g vehicle. | Original rough component estimates and iFlight XING2 1855KV motor | Actual component mass, 4S compatibility, documented motor thrust, and ≤35% hover margin | [01-precision-sizing/sizing-table.csv](01-precision-sizing/sizing-table.csv) | Actual thrust may vary with the final propeller and real operating conditions |
| 3 | 9.4.26 | Compared a 6061 aluminum flat plate with a carbon fiber round tube for the 120 mm drone arm. Paired aluminum with the flat plate and carbon fiber with the round tube. The carbon fiber tube had lower self-weight (6.81 gf vs. 13.06 gf), while both designs produced only a small change from the idealized bending moment. | Carbon fiber flat plate and aluminum round tube | Self-weight, cross-sectional area, material density, shear force, and bending moment | [Aluminum flat bar](PASTE_ALUMINUM_LINK_HERE), [Carbon fiber tube](PASTE_CF_TUBE_LINK_HERE), `02` calc-table.csv | This pass does not yet determine which arm is stronger or stiffer. Stress, deflection, mounting method, and final arm dimensions still need to be evaluated. |
