# Open-source ABMs

This page is intended to document a **broad & shallow** look at a lot of existing open-source ABMs, with the goal of simply ruling them in/out as worthy of a deeper investigation.  Building from Clinton Collins' wiki page


|Model|Language|Worth a deeper look?| Notes why/why not | Other notes |
|:--:|:--:|:--:|:--:|:--:|
|[MESA](https://mesa.readthedocs.io/en/stable/)|Python|||[below](https://github.com/InstituteforDiseaseModeling/laser/wiki/Open%E2%80%90Source-ABM-Packages#mesa)|
|[Agents.jl](https://juliadynamics.github.io/Agents.jl/stable/)|Julia|
|[Gama](https://gama-platform.org)|Java|Yes, so far -- very GIS/spatial. Though written in Java, can be run from Python or R|Java, Rich GUI, runs on Ubuntu. Still looking, especially at max agents and performance.|Another one with a declarative interface and rich GUI|
|[Pathogens.jl](https://github.com/jangevaare/Pathogen.jl)|Julia|No|Person-to-person transmission-network, no spatial metapopulations||
|[epydemic](https://pyepydemic.readthedocs.io/en/latest/)|Python|No|Person-to-person transmission-network, no spatial metapopulations||
|[metawards](https://metawards.org)|Python|Yes-ish|Spatial metapopulation SEIR-type agent-based model.  Multiple migration types, multiple demographic cohorts. |May be worth a second look, but probably more to see what they did for any ideas we might want to take. A quick look through docs and tutorials gives the impression that this is overall quite COVID-specific and that design decisions explicitly target modeling things like work closures, etc. |
|[epi-spot](https://epispot.github.io/epispot/en/latest/)|Python|No|Compartmental modeling platform||
|summer|Python|
|JADE|Java|
|MASON|Java|
|NetLogo|Scala/Java|So far|Seems to have deep penetration into Academia, and mature set of training materials, including textbooks and coursera|
|Repast|C++|
|Unity ABM Framework|C#/Unity|
|June|Python|
|[FLAME GPU](https://flamegpu.com/)|C++/Python|@clorton||[below](https://github.com/InstituteforDiseaseModeling/laser/wiki/Open%E2%80%90Source-ABM-Packages#flame-gpu)|

## MESA

- @clorton:
  - Has `click` (command line package), `matplotlib` (to be expected), `networkx`, `numpy`, `pandas`, and `tqdm` (the progress bar tool I have been using) as dependencies (among others). Also, `ruff` (a Rust based linter) for development (among others).
  - "ticks" might be better than "timesteps" (shorter == more efficient).
  - interesting "overlays" (my word) of spatial on the model and the different spatial components: Grid, HexGrid, NetworkGrid . Auxiliary tools to support these spatial models could be very useful in LASER.
  - `PropertyLayer` construct for specifying node level (spatial) properties is interesting.
  - Reporting infrastructure - per agent, model level, and "other" is interesting.
  - `StagedActivation` (i.e., the `step()` function for agents is not sufficient, need it broken down into stages) as a per tick update option.
  - Also have `DiscreteEventScheduler` which uses a priority queue. It appears that this is separate from the fixed tick update options. There may be a good argument for a hybrid tick scheduler model.

## FLAME GPU

- [Nvidia blog post](https://developer.nvidia.com/blog/fast-large-scale-agent-based-simulations-on-nvidia-gpus-with-flame-gpu)
- [FLAME GPU documentation](https://docs.flamegpu.com/index.html)
- Started investigation by cloning the example repository to [here](https://github.com/clorton/flamegpu2-example)
- Currently waiting on availability of Nvidia hardware...
- [Discussion board on GitHub](https://github.com/FLAMEGPU/FLAMEGPU2/discussions)
