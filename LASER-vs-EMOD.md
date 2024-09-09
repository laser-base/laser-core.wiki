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

## Design Details

### Scenario.
Both EMOD and LASER had working versions of Measles in England and Wales in the 1950s and these are highly spatial, so it made sense to use this for the exercise.

### Population.
The population was chosen to be as big as possible while still running in about an hour.

### Nodes.
These ought to be the same. Investigating why EMOD has more than LASER. Note also that in the existing EMOD example, we were pruning out nodes with populations before a certain threshold. This was because with our 5% sampling rate, a population of 2000 people, say, would come to 100 agents, which really doesn't perform well when our susceptible population is mostly under 5, or about 5-10 agents. This same math comes into effect if we sample at 100% but scale down the population in absolute terms.

### Duration.
Could easily be 20 years, but 10 years proves the same point.

### Sampling.
In order to get the best apples-to-apples comparison, we did away with all the resampling/downsampling optimizations that a modeler would exploit in EMOD or LASER. In EMOD, we adaptively downsample immune individuals. In LASER, we use EULAs. So while this creates a 'fairer' comparison in some sense, it also means the numbers don't really represent how one would really use either system.

### Platform.
It was easy enough to run both on COMPS to get the best numbers on common, high powered hardware.


# Features
- SEIR
- Migration
- No interventions
- Seasonality
- Maternal Immunity
- Full Acquired Immunity

# Discrepancies
- EMOD has disease deaths
- Endemicity is most robust to population scaling (without reimportation) in EMOD.
- EMOD scenario has 1450 nodes while LASER has 940, reflecting slightly different original data.

# Results

## 370k Initial Pop running on COMPS

### EMOD

[Experiment](https://comps.idmod.org/#explore/Simulations?filters=ExperimentId=a4d206db-916c-ef11-aa17-9440c9be2c51&selectedId=a5d206db-916c-ef11-aa17-9440c9be2c51&resizer=502C502C0)

![image](https://github.com/user-attachments/assets/7593e0f6-2275-4623-9296-524e22ae4155)
*Population*

![image](https://github.com/user-attachments/assets/c2ca5202-5040-4708-b2a7-37ea1d6bc984)
*Births*

![image](https://github.com/user-attachments/assets/ea67df73-2d42-4f59-ba97-4df13f4977a3)
*Prevalence*

### LASER

[Experiment](https://comps.idmod.org/#explore/Simulations?filters=ExperimentId=5145658e-d26e-ef11-aa17-9440c9be2c51&selectedId=5245658e-d26e-ef11-aa17-9440c9be2c51)
![image](https://github.com/user-attachments/assets/bb6e95db-77a6-42a4-9ae0-2718d37a0056)
**_370k: EMOD runs in 25 minutes, while LASER runs in about 25 seconds._**

# Open Items
- Scaling population up and down in EMOD doesn't seem to be playing nicely with how fertility was being done in the example with the result that the CBR seems to be doubling (too many babies) in the "800k population" version. 
- Going with 375k -- 1/10 the the original -- seems to preserve the fertility CBR of ~19 without further investigation.

# Attic

## 800k initial pop

- [EMOD](https://comps.idmod.org/#explore/Simulations?filters=ExperimentId=1e615f2f-f263-ef11-aa16-b88303911bc1&selectedId=1f615f2f-f263-ef11-aa16-b88303911bc1)
![image](https://github.com/user-attachments/assets/b677b6ce-8104-4bb3-923c-1f9314171692)
![image](https://github.com/user-attachments/assets/7e0f7216-2373-4920-ad1c-40fd60bf6092)
![image](https://github.com/user-attachments/assets/5c6013c4-e538-432c-a6ec-eedb7fe37bbc)

- [LASER](https://comps.idmod.org/#explore/Simulations?filters=ExperimentId=d289519c-a264-ef11-aa16-b88303911bc1&selectedId=d489519c-a264-ef11-aa16-b88303911bc1)

EMOD runs in about 66 minutes (with too many births) while LASER runs in about 35 seconds.