# Caching

It might be valuable in LASER to be able to easily save and reload a full population. We do this in EMOD under the nomenclature of serialization and deserialization. Since our entire agent population in LASER is just a dataframe -- though admittedly a big one -- it should really not be that hard.

This page documents an initial approach that is checked in [here](https://github.com/InstituteforDiseaseModeling/laser/commit/19857eba6a12ca0fd88122464e7235fcd4115727). This is part of the idmlaser_cholera prototype.

## Summary
- Full population of 100m agents saved in hdf5 file.
- In directory "./laser_cache".
- Saving done via ["save"](https://github.com/InstituteforDiseaseModeling/laser/blob/cholera_linelist_2/src/idmlaser_cholera/numpynumba/population.py#L172) function in LaserFrame class.
- User currently modifies code to manually do a save at a desired time.
- Population is saved with some associated metadata which is designed to help discovery-and-loading process tell if the saved file matches the current set of inputs. Those inputs include:
  - input population
  - age distribution
  - cumulative deaths
  - eula age (not applicable to Cholera)
- Discovery and reload is done by searching through all the files with the correct suffix (.h5) in the correct directory (laser_cache) and loading the first one whose meta-parameters match the ones in the current simulation.
- Caching is famously one of the "hard things" in software, so we'll ultimately want to revisit this a bit to make sure a user never uses a cached population file when they didn't intend to.

## Performance
The caching lets one skip some of the startup steps. This has been shown to shave 15-30 seconds off a simulation.

## COMPS
There is an open question as to whether saved population files should be assets or files stored on a fileshare.

## Code
It was necessary to refactor the startup code a bit because some setup code is not applicable if one is loading a full population file.

Details TBD

## Design Choices

### HDF5

This file format seems to work very nicely for our purposes. It's fast, flexible in terms of adding metadata, easy to convert to CSV, and it's easy to get ChatGPT to produce code that works with it.

