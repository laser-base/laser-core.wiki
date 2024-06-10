# Purpose
There have been questions about how tightly LASER will be tied to the Python language. This document attempts to show one way that modelers could work in R to run LASER. Note that the model in question here is just one of the LASER prototypes.

# Code
We will mostly be referencing code in this commit: https://github.com/jonathanhhb/laser/commit/54d9d75946267069100f713f5f75015ff59b0616

# Workflow
1. Create input CSV files.
2. Run model as a webservice.
3. Post-process output CSV into results of interest.

Note that all 3 of those steps can be done just as easily in R as Python. Dataframe manipulation an communicating with RESTful webservices doesn't require Python.