As of May 15, 2024, here is a working list of open design questions where we have been experimenting with or at least considering alternative approaches.

* **"USEIRD" memory layout + index swapping.** Both Jonathan & Christopher have done extensive development & testing of this approach which seemed to offer a lot of promise. There are definite upsides, but downsides include the fact the index management is kind of a pain and routine immunization is a lot faster/easier if everyone is age-ordered.

* **numpy accelerations.** Jonathan has been experimenting with compiled C ctypes extensions which definitely are faster than numpy but create challenges for portability and also debugging. Christopher has been working with numba (details TBD). GPUs would be awesome if we can overcome portability challenges.

* **migration**. Jonathan has been experimenting with moving infected people away (and back again). Christopher has been using the Kurt Frey approach of "migrating infections".

* **Process nodes separately.** Jonathan has been keeping the whole population together with node or patch id as simply 1 integer property like any other. Christopher has been processing each node separately. There are interesting pros and cons of each approach.

* **Input Files.** Jonathan has been decoupling scenario creation from simulation by having the first step create the modeled population (and births and deaths data) as csv or npy files. Christopher has been ...

* **EULA**. Jonathan has been working with the initial Epidemiologically Useless Light Agents as a complete separate cohort that is only modeled in a way that keeps track of population over time.

* **Mortality.** Jonathan has been modeling mortality by pre-fitting curves for the EULA populations by node and using pre-calculated lifespans for the modeled population.