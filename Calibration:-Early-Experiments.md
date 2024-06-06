# Purpose
This post captures some details and experiences doing calibrations with Optuna and Jonathan's prototype model. This work is entirely "Dev Work" and not Research, as a technology demonstrator to show how the model can be integrated into a popular calibration tool and run against our primary reference scenario.

# Experiments
We used the famous England & Wales measles dataset from the 1950s as our scenario. The software model was the late May version of Jonathan's prototype. The calibration tool used everywhere here was Optuna. We did 2 overall calibrations: Single-node London-ish, to explore CCS (Critical Community Size) and Seasonality, including output periodicity, and a Full 954 node spatial model.

## Setup
The model was run as a webservice -- initially running locally, and then deployed to k8s using Tanzu. So far it's just been a single simulation "trial" at a time. We've configured Optuna to store results in a local SQLite db.

The webservice is built using Flask. It runs inside a docker container. The docker container is run locally using docker-compose or remotely using kubernetes. The remote machine available to me had 16 cores whereas my local had fewer.

The conversion of raw output to calibration metric is done in a post-processing step at the end of the sim -- in the container -- and just the set of metrics (keys and values) are returned back to Optuna. A very simple objective function is used to measure the error or delta.

## Experiment 1: Single Node (London-ish)

### Summary
In this calibration, we just modeled London, by far the largest city in the model -- with ~2.5e6 souls. This let us removed migration entirely from the problem domain and focus on fewer inputs and outputs, and run faster simulations. Our simulations ran for 20 years. The first few years were deemed burnin.

### Parameters
- Base Infectivity
- Seasonal Multiplier

### Targets


### Results


## Experiment 2: Full Spatial (954 nodes)

### Summary

### Parameters
- Base Infectivity
- Seasonal Multiplier
- Migration Fraction (daily fraction of infectious people who migrate)

### Targets
- mean new infections per year (all)
- mean new infections per year
- mean CCS fraction for big cities
- CCS median fraction
- slope of sigmoid fit to plot of "fraction of weeks without cases vs pop size"

### Results
Each simulation completes in about 3 minutes. We ran 100 trials. It seemed to produce acceptable results. Unfortunately I haven't figured out how to get plots from Optuna even though it's supposed to be easily available, so no eye candy yet.