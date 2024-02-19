## 2024-02-16

- [Decision Dependencies Graph](https://github.com/InstituteforDiseaseModeling/laser/wiki/LASER-Decision-Dependencies)
- [Required Features Table](https://github.com/InstituteforDiseaseModeling/laser/wiki/Required-Model-Features)
- [LASER Language/Technology Decision Criteria Document](https://bmgf-my.sharepoint.com/:w:/g/personal/kevin_mccarthy_gatesfoundation_org/EdtEcUDGQJxOm1T19uoWrNUBJ5v7O1gv0aOO5PsBDpEt3g?e=bZZ6MP)

### Investigations

- CL: agent consolidation by groups [PowerPoint](https://bmgf-my.sharepoint.com/:p:/g/personal/christopher_lorton_gatesfoundation_org/ESaXju0u5-1Omoafs7BQa_ABginRk3dUe5IQwA5oicnY-Q?e=YiEWg6) [code](https://github.com/InstituteforDiseaseModeling/laser/blob/clorton/well-mixed-abc/proto/consolidate.py)
  - (performance expectations/implementation algorithms)
- JB: moving EULA populations to a separate table/data structure
  - (performance expectations/implementation algorithms)
- KR: looked into 8-bit vs. 64-bit operations after the previous bit packing conversation. Write-up [here](https://wiki.idmod.org/pages/viewpage.action?spaceKey=~krosenfeld@idmod.org&title=Array+operations).
  - (performance expectations)
- CL: started on a more accessible version of England & Wales measles data along with pre-calculated distance between population centers (the expensive part of gravity model calculations)
  - (other ABM tools research/technology decisions)
- JB: started looking into the [GAMA Platform](https://gama-platform.org/)
  - (other ABM tools)
- KM: spoke with Alex about agricultural modeling and required model features:
  - (desired scenarios)

> The smaller scale model is agent based:
> - currently I’m simulating a field worth of agents (about 6k), but with a more efficient model it might be nice to simulate a village worth of plants
> - Agent properties - viral titre, level of symptom expression. They both increase at set rates and are represented/updated in a similar way to what you mention.
> - spatial homogeneity in terms of agent spacing and variety (which would impact things like susceptibility) 
> - The important longer term temporal dynamics are changes in infection level and the spatial distribution of infection between years after replanting
> - Additionally: there’s an explicit vector layer, explicit simulation of surveys, simulation of several management interventions which involve removing agents based on symptom expression/replacing random agents with uninfected agents/selecting agents based on symptom expression to use for replanting the field
> - There is a dispersal kernel for vector movement, and when vectors move from infected to uninfected plants, the probability of a new infection is dependent on the viral titre of the infected plant.
> 
> The larger scale model is not agent based:
> - The scale is all of SSA divided into roughly 1km cells
> - The only agent properties tracked are the proportion of a cell that is susceptible/infected/removed at each time step
> - Spatial heterogeneity comes from a raster for host density and a separate raster for vector density
> - The interventions included are trade restrictions, clean seed introduction, and mass culling
> - Infection spread is controlled by a dispersal kernel that is dependent on host and vector density

### February 7th Team Meeting

> - Kevin McCarthy emphasized the need for a decision criteria document to guide technology selection and its timeline.
> - The team discussed the balance between exploring new technologies and the necessity to make timely decisions.
> - There was a concern about the potential risk of limiting technology options prematurely.
> - Consideration of whether to attend an upcoming conference as learners or presenters, with an upcoming deadline for presentation submissions.
> - Stressed the significance of properly scoping problems before coding and the potential requirement to present prototypes to management.
> - Plans were made to continue discussions on the conference participation and presentation opportunities through the team's communication channel.

### February 8th Team Meeting

> The transcript outlines a detailed discussion on modeling strategies for a population, focusing on handling non-epidemic individuals (EULAs) in simulations. Key points include:
> 
> - Experimentation with down sampling EULAs to manage computational load, including various methods for representing these individuals in the model.
> - Consideration of maintaining accurate demographic information, such as age and mortality rates, despite aggregation techniques.
> - Discussion on the pros and cons of separating EULA individuals into different data structures or tables for more efficient computation and analysis.
> - Acknowledgment of the complexity added by having multiple ways to handle population data, with a focus on finding a balance between model accuracy and performance.
> 
> This conversation highlights the team's efforts to optimize their modeling approach while preserving the integrity and usability of their data.

### February 15th Team Meeting

> The transcript from the LASER Core team's weekly meeting on February 15, 2024, revolves around discussions on the integration of artificial intelligence and machine learning technologies into their software and workflows. The conversation includes perspectives on enhancing software packages with AI tutors to improve usability, exploring the potential of AI in debugging, executing models, and guiding users through modifying underlying models. Participants express optimism about removing barriers for model installation and execution, emphasizing the importance of user-friendly interfaces and the role of AI in making model building and execution more intuitive. The dialogue touches on the need for comprehensive documentation and FAQs to support users, with a focus on leveraging AI to streamline these processes. There's an underlying theme of balancing technical ambitions with practical user support and ensuring the tools developed remain accessible and useful to a broad audience.

## 2024-02-02

- all: iterating on LASER language/technology decision criteria document
  - scenario proposals:
    - Measles in England and Wales 1944-1964
    - Multi-Node SEIR with a Part II of adding a [re-infected individuals feature](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3724053/)
    - Single Node SIR
  - still iterating on how to assess "approachability" of various languages and implementations
  - some additional considerations, among others:
    - availability of or ease of setting up development and modeling environments, e.g. notebook environments or GitHub codespaces
    - AI assistance for model implementation (new features)
    - [AI assistance for model development](https://wiki.idmod.org/display/~jproctor@idmod.org/Teaching+GPT+to+build+and+run+a+disease+model) (composing features into a model and parameterizing simulations)
- Jonathan: I'm wrapping up an exploration of various ways of doing the EULA modeling, including downsampling with weights, and moving them into a separate fully sampled population, including putting that population into an on-disk database. Also exploring doing this a way that is abstracted enough to be reusable across (Python) modeling design choices. Added make-based pipeline for splitting the population to 2 -- modeled pop and EULA pop -- as a pre-modeling step. These EULA design details impact births and deaths and can't really be evaluated without fertility and mortality being in place.

### January 24th Team Meeting

> The meeting transcript from January 24, 2024, primarily involved discussions among the LASER Core team members, Kevin McCarthy, Katherine Rosenfeld, and others (Jonathan Bloedow and Christopher Lorton), focusing on various technical aspects of disease modeling and simulations.
> 
> Key points discussed include:
> 
> 1. **Collaboration and Feedback from Other Teams:** Kevin McCarthy mentioned reaching out to Jillian from the Cholera team and attending a malaria meeting to gather additional features for simulations. He also discussed getting feedback from the polio team, specifically from Steve [Kroiss], who emphasized the need for incorporating features like seasonality in transmission, migration, and a method for handling viral evolution.
> 
> 2. **Cohort Modeling and Distribution:** There was a detailed discussion on cohort modeling and distributions, particularly in the context of epidemiologically "uninteresting" agents. The idea was to simplify simulations by grouping these agents and potentially reactivating them if they become relevant again.
> 
> 3. **Use of Different Technologies and Languages:** The team discussed the importance of using idiomatic code in different programming languages (like Julia, MATLAB, Lisp) to implement common algorithms for the simulations.
> 
> 4. **Scenario Definition and Performance Benchmarking:** Katherine Rosenfeld emphasized the need for defining scenarios for disease modeling, which would help in benchmarking performance across different technologies. She suggested creating detailed scenarios that include reactive interventions and other specific agent behaviors.
> 
> 5. **Handling of Epidemiologically Interesting Agents:** The discussion delved into the technicalities of managing agents in simulations, particularly those that might become interesting again due to factors like waning immunity. Various approaches to modeling these agents were discussed.
> 
> 6. **Next Steps and Asynchronous Work:** The team concluded with a plan for asynchronous follow-up, particularly on defining scenarios for simulations. Katherine Rosenfeld highlighted the importance of considering emergent phenomena and how they might be incorporated into the models.
> 
> In summary, the meeting focused on technical discussions about disease modeling, with a particular emphasis on how to efficiently manage different types of agents in simulations, the use of various programming languages and technologies, and the need for defining clear scenarios for benchmarking performance. The next steps involve further asynchronous collaboration to refine these ideas and integrate them into their modeling platform.

### January 31st Team Meeting

> - bit packing - Katherine
>   - manipulating packed bits - hassle vs. payoff
>   - can we get all an agent's data into a tractable number of bits (32? 64?)
>   - expectations for performance gains
>   - link to [Katherine's experiment](https://github.com/krosenfeld-IDM/laser/tree/bitpacker/bitpacker) showing a nice way to interact with packed data
> - Jillian's comments on modeling cholera
>   - age and immune state
>   - lots of subpopulations
>   - cholera outbreaks look different - sporadic and localized
>   - surveillance and reactive interventions are necessary features for a model
>   - ¿Do we plan to integrate calibration into LASER or use an existing tool?
> - feedback from the Malaria team
>   - not many scenarios that don't need heavy agent/heavy pathogen
>   - EMOD vector is their light model (includes genetics)
>   - maybe some of Prashanth's scenarios with vector migration and pathogen genetics could be LASER scenarios
> - feedback from Steve on polio:
>   - need seasonally adjusted R<sub>0</sub>
>   - need migration
>   - need some viral evolution with changing R<sub>0</sub>/evolution tracking (more than Kevin's age adjusted transmissibility?)
>   - PolioSim has no spatial component. Which is easier - making PolioSim spatial or implementing polio in LASER?
> - feedback from Hil on polio:
>   - preferential mixing
>   - multiple strain transmission
>   - more complex immuno-infection model (not just SIR but an immune state that maps onto your infectiousness)

### Additional Activities

- CL: Created issues in the LASER GitHub repository for investigating existing, alternative ABM tools. Addressing those issues is dependent on finishing the technology decision criteria document.
- CL & JB: worked on adding births and deaths to prototype models to support endemicity and start seeing periodic propagation beyond CCS nodes
- JB: diving into efficient EULA handling
- CL: took a quick, initial look at using OpenMP in JB's C extensions. First results were unimpressive.
- CL/JB/KM: nothing formalized yet but looking at SQL -> Pandas/Polars -> NumPy -> NumPy + Numba | NumPy + C implementations with the expectation that SQL and Pandas/Polars models are more approachable and easier to validate. Other implementations would build on the validated code to improve performance and still pass tests.
- KR: [Wiki post on LLMs for learning and using software packages](https://wiki.idmod.org/pages/viewpage.action?pageId=226852906)
- all: testing philosophy and the pros and cons of bit-identical test outputs vs. statistical tests
- CL: working on a vectorized implementation with vital dynamics _and_ keeping agents in the same state, e.g., susceptible or infectious, in contiguous entries of the vectorized data structures. [code](https://github.com/InstituteforDiseaseModeling/laser/blob/clorton/well-mixed-abc/proto/consolidate.py) [Vector Consolidation.pptx](https://github.com/InstituteforDiseaseModeling/laser/tree/clorton/well-mixed-abc/proto)
- CL: learned a little about the required S/N fraction for endemic transmission
- all: [GEOMED 2024](https://www.uhasselt.be/en/events-en/2023-2024/geomed2024) "GEOMED is an international, interdisciplinary conference on spatial statistics, geographical epidemiology and public health. The GEOMED conference is held every 2 years since 1997, and brings together researchers from different disciplines: statisticians, geographers, epidemiologists, computer scientists and public health professionals."
- JB: exploring how to address non-disease mortality in EULAs if EULAs are consolidated into a few or just one agent with large MCW.
- JB: exploring KM's idea about putting EULAs in a separate table (SQL)
- all: ¿What should the LASER team bring to the IDM symposium in October? ¿What should the team try to get from participants about their approaches and challenges?
- KM to CL: comments about wavelets and spatial modeling are more about analysis tools than features expected in a spatial model. Waves/periodicity/etc. should be emergent properties of a sufficiently accurate model (features/population/connectivity/etc.).
- all: discussing approach to initial/input population
  - pre-processing tools
    - challenges here with joint distributions etc.
  - burn-in
  - other?
- JB: propose a test scenario of NxM independent communities with size varying along one dimension and birthrate varying along another. Our models should show relationship between those two values and CCS (endemicity).
- KR: Sent around the E&W data. We need to coordinate on her EMOD model and expectations. Is the EMOD model the standard for out technology decision scenario?
- KR & CL: some low-level experiments with bit packing and processing different sized data 8-bit/16-bit/32-bit/64-bit (simple NumPy `sum()` of array of 8-bit values is _slower_ than `sum()` of array of same count of 64-bit values).
- KR: Microbenchmarking examples on tasks like [array manipulation](https://wiki.idmod.org/display/~krosenfeld@idmod.org/Array+operations) and [priority queues](https://wiki.idmod.org/display/~krosenfeld@idmod.org/Priority+queues).
- KR: Setup an example [GitHub codespace for Julia](https://github.com/krosenfeld-IDM/julia_codespace)

## 2024-01-22

- JB: [SQL with Polars](https://github.com/jonathanhhb/laser/blob/sql_experiments/sql_modeling/src/sir_sql_polars.py) model implementation
- JB: Investigated EULAs (Epidemiologically Uninteresting Light Agents) in his models.
- JB: Implemented equivalent models in SQL/Polars/NumPy
- JB: Looked at Python implementation with performance sensitive functions calling out to compiled C.
- JB: Working on models with vital dynamics.
- JB: Looking at priority queues for scheduled events, e.g. RI for individuals.
- KR: Implemented [Julia versions of SIR and SEIR models](https://github.com/krosenfeld-IDM/laser/tree/0e6386070ccd06a1be7c87c2310407c51972ad6c/julia)
- KR: Identified bug in CL's SIR model. CL fixed and verified fix.
- KR: Started [LASER technology comparison repository](https://github.com/krosenfeld-IDM/laser-technology-comparison)
- KM: Started document on standard modeling scenario for comparison purposes (implementation and performance)
- KM: Reviewed earlier work on potential for measles eradication in Nigeria
- CL: Wrote up [notes on Performance](https://github.com/InstituteforDiseaseModeling/laser/wiki/Notes-on-Performance)
- CL: Got spatial SEIR (Nigeria) working on Taichi. Taichi implementation worked unchanged on Windows w/CUDA and with one minor change on Ubuntu w/CUDA.
- CL: Took a stab at a Julia implementation of SEIR - didn't get impressive performance. Need to look at multi-threading and GPU computing with Julia.

### Discussion Points

- scientific validation tests
- [Clinton's list of ABM tools](https://wiki.idmod.org/display/~ccollins@idmod.org/Open-source+modeling+frameworks+and+tools)
- technology assessment axes:
  - performance on one or more common scenarios
  - ease of development
  - ease of use/ramp-up
  - other?
    - comprehensibility
    - scalability
    - AI readiness?

### LASER Team Meeting Summary

The meeting transcript you provided is from a weekly team meeting of the LASER Core team, dated January 17, 2024. Here is a high-level summary:

1. **Technology Evaluation and Decision-Making**: The team discusses evaluating and choosing technologies for their projects. There is an emphasis on conducting direct comparisons and performance tests between different technologies. Kevin McCarthy highlights the need for careful decision-making and suggests assembling a set of performance tests for direct comparison between technologies.

2. **Experiences with Various Technologies**: Team members share their experiences with different technologies, particularly Python and its various libraries like NumPy and Numba. There's a discussion about the feasibility of running models on CPUs and the successful use of Apple Silicon for specific tasks. 

3. **Consideration of Julia Language**: Julia is considered as a potential technology choice. Katherine Rosenfeld expresses optimism about Julia, citing its speed and the evolving ecosystem. However, there are concerns about the learning curve associated with new languages and technologies, especially given the team's existing expertise in Python.

4. **Debate Over Technology Adoption**: The discussion includes the challenges of convincing people to adopt new technologies or programming languages. They discuss the difficulty in shifting from established methods to new ones, even when the new methods might be more efficient or powerful.

5. **Integration of AI and Machine Learning**: There's a segment where the role of AI and machine learning in their work is discussed. They consider how AI might assist in model development and configurations, potentially bridging skill gaps.

6. **Practical Applications and Future Plans**: The team discusses practical applications of their work, including running different models and simulations. They explore the idea of integrating AI more deeply into their toolset and consider how to make their technology choices more data-driven.

7. **Collaboration and Sharing of Expertise**: Throughout the meeting, there is a strong emphasis on collaboration, sharing of expertise, and learning from each other. The team members are encouraged to contribute their knowledge and perspectives to the decision-making process.

The meeting reflects a thoughtful and collaborative approach to technology decision-making, with a focus on performance, user experience, scalability, and the potential for integrating advanced technologies like AI.




## 2024-01-05

* Several meetings between various team members, Kevin, Katherine, Jonathan, and Christopher since the IDM retreat and foundation week.
- GitHub repository seeded with template for a Python library (no code at this time on the main branch): [InstituteforDiseaseModeling/laser: Light Agent Spatial modeling for ERadication (github.com)](https://github.com/instituteforDiseaseModeling/laser)
- Christopher testing out some [Numpy](https://numpy.org/)+[Numba](https://numba.pydata.org/) technology to see what is possible on reasonably current laptops. SIR, SEIR, and Spatial SEIR models in the `well-mixed-abc` branch: [laser/tests at clorton/well-mixed-abc · InstituteforDiseaseModeling/laser (github.com)](https://github.com/InstituteforDiseaseModeling/laser/tree/clorton/well-mixed-abc/tests)
- Jonathan has been doing some detailed explorations and experiments on "dataframe-based" light-agent-spatial models, comparing and contrasting functionally equivalent implementations in [SQL(ite)](https://www.sqlite.org/index.html), [Polars](https://pola.rs/), and NumPy. Getting performance metrics at various different scales between populations of 10<sup>6</sup> and 10<sup>8</sup>. Everything spatial, where spatial always means "agent has a node attribute". Also been ramping up on Numba including numba.cuda. : [laser/sql_modeling at sql_experiments · jonathanhhb/laser (github.com)](https://github.com/jonathanhhb/laser/tree/sql_experiments/sql_modeling)
- As a first test for scientific validation, Katherine took a look at reproducing the [Kermack-McKendrick](https://en.wikipedia.org/wiki/Kermack%E2%80%93McKendrick_theory) result for the size of an outbreak in a fully susceptible population.  In the SIR model, the final attack fraction doesn’t look quite right, see below. This is still under investigation. SEIR model appears correct.<br>
<p align="center" width="100%"><img src="https://github.com/InstituteforDiseaseModeling/laser/assets/10873335/d6c2754d-dccd-435d-b239-cfa33cdc52a2.png" alt="sir-attack-fraction" width="600px"/></p>
  - We know that EMOD reproduces this result (near R<sub>0</sub> of 1, conditional on an epidemic actually taking off):<br>
<p align="center" width="100%"><img src="https://github.com/InstituteforDiseaseModeling/laser/assets/10873335/155b9353-98bb-48ef-a4df-cbea71922f90.png" alt="emod-attack-fraction" width="600px"/></p>

- Over the Christmas break, Christopher looked at implementing the [SEIR model with PyCUDA](https://github.com/clorton/laser-cuda)†. Initial assessment is that it is too technical and finicky – both setup and implementation – and would set the bar for user customization too high. However, [Numba supports CUDA](https://numba.readthedocs.io/en/stable/cuda/index.html) and might be useful for some targeted performance improvements on particular models.
- Kevin set some targets for measles eradication modeling. Specific scenarios for performance testing potentially to be based on replicating Kevin’s past Nigeria elimination scenarios from [this paper](https://www.thelancet.com/journals/langlo/article/PIIS2214-109X(22)00335-7/fulltext):
  - 100M-1B agents distributed into 1k+ subpopulations ranging from 10M person megacities to <1k person villages
  - Agents need, at a minimum, age, accessibility label, and maybe an SES or nutrition status label
  - Spatial heterogeneity in demography, RI, campaign schedules, and performance.
  - Vaccine effect on individuals is age-dependent
  - Reactive OBR necessary
  - Temporal dynamics in demography and RI performance
- Christopher would like to survey other future users of LASER to get similar requirements to prevent going down an implementation path that inhibits or outright prevents use for additional scenarios
- Kevin to follow up with additional researchers for these requirements (polio, typhoid/cholera, light-agent malaria, et al.)
 
†Very, very, very rough repository. No readme, inconsistent setup requirements (some code plays with Numba but Numba isn’t in the requirements.txt). [PyCUDA](https://documen.tician.de/pycuda/) requires access to both the CUDA SDK and the Microsoft Compiler. It’s not clear to me how to get the Python process to run in an environment with all the correct settings for that, so the code brute-forces the working environment variables into the local environment. Almost certainly will not work on your machine.
 
### Ongoing conversations about:

- Design philosophy: composition over configuration, i.e., modelers should build a model with only the components they need (minimize cognitive load) rather than selectively enabling/disabling features from an array of features for a variety of diseases (larger cognitive load with extraneous information).
- If composition is the way to go, what infrastructure does LASER provide?
- What is the upper limit on size required for IDM needs? ~200M agents (Nigeria, Pakistan) ~1.4B agents (Africa, India, China)?
- Most scenarios have large “epidemiologically uninteresting” cohorts (post-exposure or vaccination, pre-debut for STIs, inactive-TB, etc.). What’s the design of cohorts to enable quicker compute and lower memory requirements?
- If the community or node implementation is pluggable, would it be useful to have compartmental model nodes or something like a neuronal network (not _neural_ network) with activation (infection) thresholds and refractory periods (delay until subsequent re-infection is possible)?
- Kevin starting a document for us to collectively lay out technology decision-making process - defining specific test scenarios for performance comparisons across technologies, plus other non-perf considerations (ease of use, ease of dev, community, ...)
----

- Visualization is still an open question. Some options:
  - Bryan Ressler’s [vis-tools](https://github.com/InstituteforDiseaseModeling/vis-tools)
  - 3rd party tools
  - LASER bespoke tools
 
LASER Teams channel is here: [Light-Agent Spatial model for ERadication | General | Microsoft Teams](https://teams.microsoft.com/l/channel/19%3AkPCMxDcrAVaEtdJ1WdTnbf2CeOxwbXRrAVm4d1Hz9-Y1%40thread.tacv2/General?groupId=3cef0609-d18f-4e78-b6fe-e5ae3dda97f7&tenantId=)