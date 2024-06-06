# Purpose
This post captures some details and experiences doing calibrations with Optuna and Jonathan's prototype model.


# Experiments

## Setup

The calibration tool used everywhere here was Optuna.

The model was run as a webservice. Initially locally, and then deployed to k8s using Tanzu. So far it's just been a single simulation "trial" at a time.

The webservice is built using Flask. It runs inside a docker container. 

## Experiment 1: Single Node (London-ish)

### Summary
In this calibration, we just modeled London, by far the largest city in the model -- with ~2.5e6 souls. This let us removed migration entirely from the problem domain and focus on fewer inputs and outputs, and run faster simualtions.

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

### Results


