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
- Jonathan has been doing some detailed explorations and experiments on "dataframe-based" light-agent-spatial models, comparing and contrasting functionally equivalent implementations in [SQL(ite)](https://www.sqlite.org/index.html), [Polars](https://pola.rs/), and numpy. Getting performance metrics at various different scales between populations of 10<sup>6</sup> and 10<sup>8</sup>. Everything spatial, where spatial always means "agent has a node attribute". Also been ramping up on numba including numba.cuda. : [laser/sql_modeling at sql_experiments · jonathanhhb/laser (github.com)](https://github.com/jonathanhhb/laser/tree/sql_experiments/sql_modeling)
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