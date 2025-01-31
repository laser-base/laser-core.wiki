# Problem

A spatial disease model needs to have easy access to (input) spatial population data. We can create and use synthetic data for certain cases but we of course want real data for real work. There are well known global population data sources. And there are sources of shape files. We can require researchers/modelers to "roll their own" solutions, but it's in our interest to provide a turnkey solution for at least a decent family of use cases so that modelers can get up and running as quickly as possible.

There is existing reliable Python code which does this sort of thing in emod-api (from Prashanth) and [RasterTools](https://github.com/InstituteforDiseaseModeling/RasterTools) (from Kurt).

# Prototype

We wanted to prototype a new solution (with a lot of help from the AI) that would take a country code and an LGA level and return a csv of the cumulated population in each LGA. We wanted this solution to download population data and shape files from a reliable webservice (or ftp server, honestly). 

The code we came up with can be found on this DeepNote app (and associate notebook): https://deepnote.com/app/idm/LASER-095fb38b-bc23-4447-ab35-79eb252c9bd3

## Data Sources

It uses data.worldpop.org (for population data) and geoBoundaries.org for shapefiles. geoBoundaries has a nice RESTful webservice which makes it relatively easy to programmatically retrieve data by country and admin level (e.g., https://www.geoboundaries.org/api/current/gbOpen/CAN/ADM2/). WorldPop data seems to ben available in URLs that follow a predictable, regex-able, pattern. We, of course, have no control over how long those particular URLs/services remain valid. 

## Dependencies
The DN notebook code can be brought into laser-core utils. The biggest problem with that, however, is that these geospatial scripts tend to have a lot of substantial dependencies. E.g., geopandas, shapely, rasterio. There is a good argument that we might want not want to impose a bunch of additional environmental requirements on users for "just" this capability. That's why we consider docker containers and webservices as options.

## Containers
If end users have docker installed on their machines, we can provide a docker image which has the complete environment ready-to-go and the user can do something like:

```
docker run -v ... <pop_tool_image_name:latest> tool.sh
```

This approach assumes users have docker installed in some form (or are willing to). Such a requirement might add to the perception of complexity of the toolset.

## Webservices

In this day and age, everyone is doing thousands of HTTP_GET calls from their computers every day. Propping up the population input file generator as a webservice enables browser, commandline, or programmatic retrieval of the data with zero setup.

There is a simple prototype webservice running here: http://ipadvapp06.linux.idm.ctr:8080/popcsv

Hitting that in a browser or on the commandline with wget, gets a response like:

```
Please provide iso=XXX and adm=[0..5].
```

In reality, it would provide a semi-formal schema in json format. E.g.,
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Population Input File Service",
  "description": "A web service that provides population input files for Local Government Areas (LGAs) based on a country ISO3 code and administrative level.",
  "type": "object",
  "properties": {
    "iso": {
      "type": "string",
      "description": "Three-letter ISO 3166-1 country code (e.g., 'NGA' for Nigeria).",
      "pattern": "^[A-Z]{3}$",
      "examples": ["NGA", "KEN", "USA"]
    },
    "adm": {
      "type": "integer",
      "description": "Administrative level (0 for country, 1 for states/provinces, 2 for LGAs).",
      "enum": [0, 1, 2],
      "examples": [0, 1, 2]
    }
  },
  "required": ["iso3", "admin_level"],
  "example": {
    "iso": "NGA",
    "adm": 2
  }
}
```

This is perfectly sufficient for a user to give to ChatGPT to prompt: "Give me a python script which can use this webservice. <paste schema here>".

E.g.,
```
import requests
import json

# Define the base URL of your web service
BASE_URL = "https://ipadvapp06.linux.idm.ctr:8080/popcsv"

def get_schema():
    """Fetches and prints the schema from the web service."""
    response = requests.get(BASE_URL)
    if response.status_code == 200:
        schema = response.json()
        print(json.dumps(schema, indent=2))
    else:
        print(f"Error fetching schema: {response.status_code} - {response.text}")

def get_population_data(iso3, admin_level):
    """Fetches population input file based on ISO3 country code and admin level."""
    params = {"iso": iso3, "adm": admin_level}
    response = requests.get(BASE_URL, params=params)

    if response.status_code == 200:
        content_type = response.headers.get("Content-Type", "")
        
        if "application/json" in content_type:
            data = response.json()
            print(json.dumps(data, indent=2))
        elif "application/octet-stream" in content_type or "text/csv" in content_type:
            filename = f"{iso3}_admin{admin_level}_population.csv"
            with open(filename, "wb") as f:
                f.write(response.content)
            print(f"Population data saved to {filename}")
        else:
            print("Unknown response format")
    else:
        print(f"Error fetching data: {response.status_code} - {response.text}")

if __name__ == "__main__":
    # Example usage
    get_schema()  # Fetch schema when called with no parameters
    get_population_data("NGA", 2)  # Fetch Nigeria's admin level 2 population data
```
