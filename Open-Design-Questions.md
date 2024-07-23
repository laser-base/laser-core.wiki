As of June 15, 2024, here is a working list of open design questions where we have been experimenting with or at least considering alternative approaches.

# Open
* **Hard-coding Properties?** Christopher has been using an approach in which all properties (e.g., age) are adding dynamically and programmatically, potentially based on step function code. Jonathan has been treating the modeled population file headers as the definition of properties but there is also code in the step functions that references specific properties. Which of these do we want to go with? Or do we want a variation on this? Are there any built-in properties? Like age or node? But even with those, one modeler might want an age property which gets updated every timestep and another might want date-of-birth which gets compared to "now" each timestep. And with node, a single node sim might not have a node property. Do we want the core code to be completely agnostic of properties? (Probably) As for adding properties to the model, at some point once the model is loaded/generated, the columns are defined. Some combination of model definition and step function coding freezes the property set.

* **Input Files:** Jonathan has been decoupling scenario creation from simulation by having the first step create the modeled population (and births and deaths data) as CSV or .npy files. Christopher has been initializing the population de novo on each run. At some point it comes down to whether we choose to think of model initialization as a separate pre-processing step or as part of running the model itself. See [here](https://github.com/InstituteforDiseaseModeling/laser/wiki/Data-Input-Files).

* **EULAs:** Jonathan has been working with the initial Epidemiologically Useless Light Agents as a complete separate cohort that is only modeled in a way that keeps track of population over time. Christopher has not yet optimized ignoring inactive (recovered or deceased) agents. See [here](https://github.com/InstituteforDiseaseModeling/laser/wiki/EULA) for more details.

* **Mortality:** Jonathan has been modeling mortality by pre-fitting curves for the EULA populations by node and using pre-calculated lifespans for the modeled population.

* **Priority Queues:** Jonathan [did an investigation](https://github.com/InstituteforDiseaseModeling/laser/wiki/Managing-Infected-as-a-Few-Queues-instead-of-Many-Vectors) as to whether priority queues made sense for things like vaccination. He concluded that the perf didn't pencil out. Chris still interested in doing his own investigation.

* **Julia:** Does it make sense to provide a Julia version of our model? What would that entail? What are the pros and cons?


# Liminal
(Mostly resolved, but still ironing out details)
* **NumPy accelerations:** Jonathan has been experimenting with compiled C `ctypes` extensions which definitely are faster than NumPy but create challenges for portability and also debugging. Christopher has been working with Numba (details TBD). GPUs would be awesome if we can overcome portability challenges. The [Taichi package](https://docs.taichi-lang.org/) may help here. Rust is "the new hotness" in Python extensions and needs to be considered for "native" LASER extensions/optimizations.

* **Support for R users:** A layer of R code + [Reticulate](https://cran.r-project.org/web/packages/reticulate/index.html) may be a solution here. Also by decoupling model creation/pre-processing and post-processing, and by running the model as a service, we can enable R users to work almost entirely in R. We don't imagine ever being able to extend the model itself with R unless we take the approach of ctypes extensions to Python and create compiled C step functions which can be called from R.


# Resolved

* **"USEIRD" memory layout + index swapping:** Both Jonathan & Christopher have done extensive development & testing of this approach which seemed to offer a lot of promise. There are definite upsides, but downsides include the fact the index management (including UID tracking - implicit when not swapping) is kind of a pain and routine immunization is a lot faster/easier if everyone is age-ordered.

* **Rust:** Does it make sense to provide a Rust version of our model? Parts of the model (extensions?) What would that entail? What are the pros and cons?

* **Process nodes separately:** Jonathan has been keeping the whole population together with node or patch id as simply 1 integer property like any other. Christopher was experimenting with processing each node separately. There are interesting pros and cons of each approach. It seems we have settled on processing all nodes together and just keeping node as an attribute or property like any other, not a container to hold or organize agents.

* **Migration:** Jonathan has been experimenting with moving infected people away (and back again). Christopher has been using the Kurt Frey approach of "migrating infections". Christopher also has node ID (patch ID) as a property, so agent migration rather than contagion migration would be trivial. It seems we will want to support or allow for both of these approaches depending on what the user needs.