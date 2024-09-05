# Purpose

We were asked to do a little "apples-to-apples", bare metal comparison of LASER and EMOD.

# Design
* **Scenario**: Measles in England & Wales​
* **Population**: ~500k agents at the start of simulation
* **Nodes**: 950-1450​
* **Duration**: 10 Years
* **Sampling**: Full in time and people
* **Platform**: COMPS​
* **Parellelization**: Multicore​

# Features
- SEIR
- Migration
- No interventions
- Seasonality
- Maternal Immunity

# Discrepancies
- EMOD has disease deaths
- Endemicity is robust to population scaling in EMOD but seems to require recalibration in LASER prototype.

# Results
EMOD runs in about 66 minutes while LASER runs in about 35 seconds.