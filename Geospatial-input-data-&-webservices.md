# Problem

A spatial disease model needs to have easy access to (input) spatial population data. We can create and use synthetic data for certain cases but we of course want real data for real work. There are well known global population data sources. And there are sources of shape files. We can require researchers/modelers to "roll their own" solutions, but it's in our interest to provide a turnkey solution for at least a decent family of use cases so that modelers can get up and running as quickly as possible.

There is Python code which does this sort of thing in emod-api (from Prashanth) and [RasterTools](https://github.com/InstituteforDiseaseModeling/RasterTools) (from Kurt).

# Prototype

We wanted to prototype a new solution (with a lot of help from the AI) that would take a country code and an LGA level and return a csv of the cumulated population in each LGA. We wanted this solution to download population data and shape files from a reliable webservice (or ftp server, honestly). 

The code we came up with can be found on this DeepNote app (and associate notebook): https://deepnote.com/app/idm/LASER-095fb38b-bc23-4447-ab35-79eb252c9bd3

## Data Sources

It uses data.worldpop.org (for population data) and geoBoundaries.org for shapefiles. geoBoundaries has a nice RESTful webservice which makes it relatively easy to programmatically retrieve data by country and admin level (e.g., https://www.geoboundaries.org/api/current/gbOpen/CAN/ADM2/). WorldPop data seems to ben available in URLs that follow a predictable, regex-able, pattern. We, of course, have no control over how long those particular URLs/services remain valid. 

## Dependencies
The DN notebook code can be brought into laser-core utils. The biggest problem with that, however, is that these geospatial scripts tend to have a lot of substantial dependencies. E.g., geopandas, shapely, rasterio. There is a good argument that we might want not want to impose a bunch of additional environmental requirements on users for "just" this capability. That's why we consider docker containers and webservices as options.

## Containers

## Webservices
