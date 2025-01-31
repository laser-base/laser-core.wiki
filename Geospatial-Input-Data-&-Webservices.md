# Problem

A spatial disease model needs to have easy access to (input) spatial population data. We can create and use synthetic data for certain cases but we of course want real data for real work. There are well known global population data sources. And there are sources of shapefiles for administrative boundaries. While researchers could develop their own scripts to retrieve and process population data, providing a turnkey solution accelerates their workflow and ensures consistency.

There is existing reliable Python code which does this sort of thing in emod-api (from Prashanth) and [RasterTools](https://github.com/InstituteforDiseaseModeling/RasterTools) (from Kurt).

# Prototype

We wanted to prototype a new solution (with a lot of help from the AI) that would take a country code and an LGA level and return a csv of the cumulated population in each LGA. We wanted this solution to download population data and shape files from a reliable webservice (or ftp server, honestly). 

The code we came up with can be found on this DeepNote app (and associate notebook): https://deepnote.com/app/idm/LASER-095fb38b-bc23-4447-ab35-79eb252c9bd3

## Data Sources

It uses data.worldpop.org (for population data) and geoBoundaries.org for shapefiles. geoBoundaries has a nice RESTful webservice which makes it relatively easy to programmatically retrieve data by country and admin level (e.g., https://www.geoboundaries.org/api/current/gbOpen/CAN/ADM2/). WorldPop data seems to be available at URLs that follow a predictable, regex-able, pattern. We, of course, have no control over how long those particular URLs/services remain valid. 

## Dependencies
The DN notebook code can be brought into laser-core utils. The biggest problem with that, however, is that these geospatial scripts tend to have a lot of substantial dependencies. E.g., geopandas, shapely, rasterio. There is a good argument that we might not want to impose a bunch of additional environmental requirements on users for "just" this capability. That's why we consider docker containers and webservices as options.

## Containers
If end users have docker installed on their machines, we can provide a docker image which has the complete environment ready-to-go and the user can do something like:

```
docker run -v $(pwd):/data pop_tool_image:latest tool.sh --iso NGA --adm 2
```

This approach assumes users have docker installed in some form (or are willing to). Such a requirement might add to the perception of complexity of the toolset.

## Webservices

A web service allows users to retrieve population data using standard HTTP GET requests, making integration straightforward for browsers, scripts, and commandline tools. Propping up the population input file generator as a webservice enables browser, commandline, or programmatic retrieval of the data with zero setup.

There is a simple prototype webservice running here:

```
http://ipadvapp06.linux.idm.ctr:8080/popcsv
```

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
  "required": ["iso", "adm"],
  "examples": {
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
import argparse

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
    parser = argparse.ArgumentParser(description="Fetch population data from the web service.")
    parser.add_argument("iso", type=str, help="Three-letter ISO country code (e.g., 'NGA')")
    parser.add_argument("adm", type=int, help="Administrative level (0=country, 1=state, 2=LGA)")
    args = parser.parse_args()
    get_population_data(args.iso, args.adm)  # Fetch Nigeria's admin level 2 population data
```

### Caveats
Some caveats on this very prototype webservice:
- You have to be on the GF VPN (and even then you might have issues if trying from home).
- It just handles one request at a time (it's just a single instance).
- There is very little error handling.
- It's pretty slow handling non-cached requests.
- The WS doesn't return the nice visualization you can see in the DeepNote notebook. It wouldn't be that much work to add that as an optional returned asset.

### WebServices at IDM
There is still no great go-to solution for webservices at scale in the organization, especially not publicly facing. That's been a long-term work in progress.