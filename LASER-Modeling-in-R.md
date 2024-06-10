# Purpose
There have been questions about how tightly LASER will be tied to the Python language. This document attempts to show one way that modelers could work in R to run LASER. Note that the model in question here is just one of the LASER prototypes.

# Code
We will mostly be referencing code in this commit: https://github.com/jonathanhhb/laser/commit/54d9d75946267069100f713f5f75015ff59b0616

# Workflow
![image](https://github.com/InstituteforDiseaseModeling/laser/assets/13157334/d224a7ff-d958-40ed-be97-c64846891f23)

1. Create input CSV files.
2. Run model as a webservice.
3. Post-process output CSV into results of interest.

Note that all 3 of those steps can be done just as easily in R as Python. Dataframe manipulation an communicating with RESTful webservices doesn't require Python.

# Input File Notes
At this point, the model service actually has the input files bundled with it so this simplified workflow is papering over a step. If one wants to unpack that part further, there are 2 or 3 options:
1. Document the tools and workflow to publish the new input files; rebundle a new docker version of the docker image; republish a new instance of the model service.
2. Upload the new input files to the service.
3. Upload the new input files to a shared path and notify the service of the path.

I prefer option 3. The details of that workflow would be:
1. Upload new input files to idm-data in artifactory using curl (might need to get permission).
2. Include full or partial URL in params set to model webservice along with existing params.
3. Model webservice will download the new model files from the public data location prior to kicking off the simulation.

It would be pretty trivial to mock this up but somehow doesn't feel completely worthwhile unless someone really wants to see it all for themselves.

# Post-Processing
The workflow outlined above and the existing functionality of the model webservice