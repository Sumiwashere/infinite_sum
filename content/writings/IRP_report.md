---
title: "Accessibility of Too Good To Go vendors to low-income housing in New York City"
date: 2026-12-03
---

* **Date:** 3/12/2026

<iframe src="/maps_graphics/nyc-tracts-swipe-map.html"
        width="100%" height="560" style="border:0" loading="lazy"
        title="NYC census tracts: buildings vs stores"></iframe>

**Abstract:** This study assesses the accessibility of Too Good To Go (TGTG) vendors to buildings with very low and extremely low income housing units in New York City (NYC). By using APIs to fetch large amounts of data and accessibility measures such as walking networks, gravity and cumulative measures, and 2SFCA, it was determined that Manhattan has the most accessible TGTG locations within a 10 minute walk, and Staten Island and the Bronx have the least. Future research should assess awareness of TGTG among residents of low-income housing to determine how beneficial a resource it is to this demographic, and in what ways, if any, it could provide more food security to those who would benefit from it the most.

## GitHub Repository (with all code and data for replication)

- **GitHub Link:** https://github.com/Sumiwashere/GG4257_IRP

## 1 Introduction

### 1.1 Problem

Food insecurity is a widespread problem in many cities, and New York City (NYC) in particular has a higher rate of food insecurity (14.6%) than the United States national average (11.5%) and common even among residents earning wages 200% of the federal poverty level, who are unlikely to qualify for food assistance programs (NYC Mayor’s Office of Food and Policy, 2022; New York City Council, 2025). Existing policies that aim to tackle food insecurity in NYC include the Supplemental Nutrition Assistance Program (SNAP) and Community Food Connection (CFC), which serve residents earning below the federal poverty threshold for their household size.

Little research has been done on the impact or potential that food waste-saving products could have when addressing food insecurity. Too Good To Go (TGTG) is one such app that allows restaurants and grocery stores to sell their leftover products at various times throughout the day at a discounted price. With over 120 million active users and 200,000 participating vendors (Too Good To Go, 2025), it is a popular choice for buying discounted food items. Compared to government assistance programs that filter participants based on income, TGTG is open to anyone, which could widen access to food for anyone experiencing food insecurity, even if they earn over the federal poverty wage. This study aims to determine how accessible stores on TGTG are to residents who are likely to experience food insecurity, as TGTG could provide an additional source of discounted food items.

### 1.2 Research question

How accessible are TGTG vendors to affordable housing locations, such that they might be a viable food source for people experiencing food insecurity?

### 1.3 Hypotheses

- H1: The Bronx will have the greatest ratio of affordable housing to TGTG restaurants.

- H2: TGTG stores will be the most accessible in Manhattan.

## 2 Methodology

All the code to go through the methods and reproduce results is in [IRP.ipynb](https://github.com/Sumiwashere/GG4257_IRP/blob/HEAD/GG4257_IRP/IRP.ipynb)

### 2.1. Data and Study Area

The study area is New York City. The accessibility analyses were conducted on a borough scale rather than city scale because the former proved faster when fetching osmnx data. This also allows for more granular, cross-borough comparison. Affordable housing units were determined to be an appropriate proxy for residents who experience food insecurity, as residents who experience food insecurity were recently found to experience 62% higher odds of experiencing housing instability compared to residents who are not food insecure (NYU Food Environment and Policy Research Coalition, 2025)

Two datasets are used in this study:

- Buildings with affordable housing units, taken from the NYC Open Data Affordable Housing Production by Building dataset.
- Too Good To Go vendors available on the app in NYC, taken from an open-source client for the TGTG API.

### 2.2. Method 1: Working with large amounts of spatial data and using services instead of local files (e.g APIs)

The TGTG API is not publicly available, so I used an open-source API client (https://github.com/ahivert/tgtg-python). The client connects the user to the API with their email and generates API credentials (an access token, refresh token, and cookie) for the user to access data with. However, because the restaurants on TGTG change depending on whether they have leftover items to sell, the TGTG restaurant data should be taken as a snapshot from the day it was accessed (25 November, 2026) rather than a consistent state. The TGTG API itself occasionally changes its endpoints, creating a 403 error when one attempts to use their credentials repeatedly. The first time I used the client, I successfully retrieved restaurant data and saved it as a .csv file, included in the repo, in case future attempts to use the API resulted in a 403 error.

The second API I used was the NYC Open Data API for Affordable Housing by Production data. The most useful data included in this dataset was the borough of the housing units, the latitude and longitude, and number of units for residents of varying degrees of low income. The housing data was narrowed down to units for people with very low and extremely low income to focus on residents who would be most in need of affordable food options.

### 2.3: Method 2: Networks

To assess walkability and accessibility of housing units to stores, I used osmnx and networkx to fetch walking graphs of each borough to compare accessibility across the city. I used walking networks for each borough to snap the housing and TGTG data to nodes of the walking network. I use these libraries in each ‘Loading data’ heading in ‘IRP_ipynb’. A .graphml file is generated for each borough and saved in a folder called walk_networks, which is generated before any of the borough analysis.

### 2.4. Method 3: Accessibility and Urban Metrics

To assess accessibility of stores to housing units, I relied on osmnx and networkx to fetch walking graphs of each borough. At first, I tried fetching data for all of NYC at once, which caused the server to timeout, and I decided that a borough-by-borough analysis would allow for better comparison of accessibility within the city. I used walking networks for each borough to snap the housing and TGTG data to nodes of the walking network and conduct four types of accessibility tests:

1. Percent of stores 10 minutes from junctions in the walk network.
2. Percent of units 10 minutes from stores, using both gravity-based and cumulative calculations.
3. The number of stores within a 10-minute walk.
4. 2SFCA analysis to determine the demand for TGTG stores in each borough.

In total, for each borough, there are four figures and one table generated. The table is created under the ‘Summary statistics’ subheading for each borough, and all five tables are combined at the end to create ‘nyc_results.csv’.

### 2.4 Workflow diagram

![Workflow diagram](attachments/irp-workflow-diagram.png)

*Figure 1: diagram of workflow and methods.*

## 3 Results

All code for generating results can be found at [IRP.ipynb](https://github.com/Sumiwashere/GG4257_IRP/blob/HEAD/GG4257_IRP/IRP.ipynb)

Results including figures can be found in the figures folder and borough analyses tables can be found in the borough_results folder.

### 3.1. API results

#### Housing data

The NYC Open Data API fetched a total of 9551 buildings with affordable housing units. I narrowed down the selection of housing units to those for residents with very low and extremely low income (residents who would be most economically disadvantaged). This created a dataset of 1551 buildings, mostly concentrated in the south Bronx and north Brooklyn. Figure 3, the results of a .explore() map after converting the data to a GeoDataFrame show this distribution:

*Figure 3: Study area with points representing locations of buildings with affordable housing units with very low and extremely low income units.*

#### Too Good To Go data

Going borough by borough, I initially retrieved 2821 instances of vendors across NYC based on the sampling strategy shown in ‘access_TGTG.ipynb’. After removing any duplicate stores due to overlap, there were 1958 stores, mostly concentrated in lower and mid-town Manhattan and west Brooklyn. Figure 4 shows the distribution of stores across the city through a .explore() map.

![Map of TGTG store locations](attachments/irp-tgtg-store-locations.png)

*Figure 4: Study area with points representing locations of TGTG stores.*

### 3.2. Accessibility analysis results

#### Time taken to walk to TGTG stores along walking network

Figures in the `figures` folder called "nearest_stores_{borough_abbreviation}_junction.png" show these results.

This step was a preliminary accessibility analysis of the TGTG stores in each neighborhood, with the number of minutes to each dot representing a vendor indicated by the gradient of the map. These can be reproduced under the ‘Nearest stores from each junction on the walk network’ heading for each borough in ‘IRP.ipynb’.

#### Cumulative and Gravity Measure plots

Figures in the `figures` folder called "{borough_abbreviation}_cumulative_gravity.png" show these results.

For the gravity function, I use a negative exponential decay and beta value of 0.14, which halves the weight of a store every five minutes of walking, based on the assumption that people will prefer stores that are closer to them. These can be reproduced under the ‘Cumulative and gravity-based measures of stores within  a10-minute walk’ in ‘IRP.ipynb.’

Manhattan and the Bronx had more TGTG hotspots distributed throughout the borough, leading to areas with greater store density and higher gravity scores. In comparison, Brooklyn and Queens have concentrations in the northwest, and Staten Island has concentrations in the northeast. This matches the points in the .explore maps and the ‘Time taken to walk to TGTG stores along walking network’.

#### Percent of homes that are within a 10 min walk of a TGTG store

Figures in the `figures` folder called "{borough_abbreviation}_10min_walk.png" show these results.

Manhattan TGTG locations were most accessible (100% of units were within a ten-minute walk, and a median of 16 stores ten minutes away). Staten Island showed the least accessibility (the closest restaurant was at least 11 minutes away), however it also has the fewest affordable housing units (26). The Bronx notably had the most units (503) and the highest ratio of units to vendors (258.9). These figures can be reproduced under the ‘% of homes that are within a 10 min walk to a TGTG store’.

* Manhattan, 100% of units are within 10 mins
* The Bronx, 72.9% of units are within 10 mins
* Brooklyn, 74.1% of units are within 10 mins
* Queens, 55.4% of units are within 10 mins
* Staten Island, 64.9% of units are within 10 mins

#### 2SFCA

Figures in the `figures` folder called "2sfca_{borough_abbreviation}.png" show these results.

The 2SFCA value signifies how many units one store can serve within a 10-minute walking radius. A higher value means that a store can support a higher demand. These figures show the 2SFCA values and plot for each borough. These can be reproduced using ‘2SFCA: Competition for TGTG restaurants among housing units’ in ‘IRP.ipynb’.

* Manhattan: 2SFCA of 11.1, 0% of units have no TGTG store 10 mins away.
* The Bronx: 2SFCA of 1.1, 31% of units have no TGTG store 10 mins away.
* Brooklyn: 2SFCA of 11.4, 21% of units have no TGTG store 10 mins away.
* Queens: 2SFCA of 6.5 23% of units have no TGTG store 10 mins away.
* Staten Island: 2SFCA of 0.0, 57% of units have no TGTG store 10 mins away.

### Summary tables

**Table 1: [nyc_results.csv](https://github.com/Sumiwashere/GG4257_IRP/blob/HEAD/GG4257_IRP/borough_results/nyc_results.csv) results by borough of number of low-income housing units, TGTG vendors, and accessibility measures.**

| Borough | TGTG stores | Buildings | Affordable units | Home junctions | % junctions within 10 min | % units within 10 min | Median minutes to nearest store | Median stores within 10 min | Median 2SFCA |
|---|---|---|---|---|---|---|---|---|---|
| Manhattan | 733 | 438 | 20,462 | 325 | 100.0 | 100.0 | 2.6 | 9 | 11.1 |
| The Bronx | 86 | 503 | 22,271 | 422 | 69.4 | 72.9 | 7.6 | 1 | 1.1 |
| Brooklyn | 553 | 491 | 18,495 | 388 | 79.4 | 74.1 | 4.7 | 4 | 14.5 |
| Queens | 410 | 93 | 8,543 | 66 | 77.3 | 55.4 | 7.3 | 1 | 6.5 |
| Staten Island | 69 | 26 | 2,154 | 23 | 43.5 | 64.9 | 11.2 | 0 | 0.0 |

**Table 2: ratios of units to stores and buildings to stores.**

| Borough | Unit-to-store ratio | Building-to-store ratio |
|---|---|---|
| Manhattan | 27.9 | 0.60 |
| The Bronx | 258.9 | 5.85 |
| Brooklyn | 33.4 | 0.89 |
| Queens | 20.8 | 0.23 |
| Staten Island | 31.2 | 0.38 |

## 4 Discussion

### 4.1 Interpretation of results

H1 was supported: The Bronx had the highest ratio of affordable housing to TGTG vendors, with 258.9 low-income units for every store, compared with values between 20 and 32 in other boroughs. The Bronx has the largest low-income population in the study but only 86 stores, and its residents have a median of one store within a 10-minute walk. This is consistent with research linking housing instability to food insecurity (NYU Food Environment and Policy Research Coalition & City Harvest, 2025).

H2 was partly supported: Manhattan was the most accessible borough for every walking-based measure, but not on 2SFCA, where Brooklyn scored slightly higher (14.5 versus 11.1). The gap is small, and may not be interpreted as a real difference, but it shows that Brooklyn's large number of stores (553) compensates for higher demand. Manhattan's result is probably due to its dense network of restaurants and grocery stores. This would make sense, as TGTG is a commercial platform. Vendors likely cluster in busy areas, which is not always where need is greatest.

Queens has many TGTG stores (410) but low accessibility based on the percentage of units a ten-minute walk away from a store (55.4%). This is probably due to the concentration of vendors near the west (Figure 4), compared to the small number of units which are mostly in the east of Queens (Figure 3). The 7.3 minutes that it takes to reach the median stores close by further points to the distance between stores and units.

### 4.2 Relationship to existing food assistance

My analysis focuses on very low and extremely low-income housing, which includes many households that already qualify for SNAP and Community Food Connection. However, anyone can use TGTG. This is a limitation of the housing as a food insecurity proxy, since affordable housing data does not capture households earning around 200% of the poverty line who are not in subsidized housing. Future work could use relevant data to map these residents specifically.

### 4.3 Implications

Where there is a gap in access, as in the Bronx, I propose two responses: recruiting more vendors in underserved areas or improving awareness among residents. Partnerships with grocery stores and bakeries in the south Bronx and integrating TGTG into existing food-access maps could widen access cheaply. However, because TGTG's design does not target food insecurity, it should support, not replace, existing assistance.

### 4.4 Limitations

The TGTG data came from the specific day during which the API was accessed, so it is not truly representative of all the options that a NYC resident would have while living there regularly. To improve the robustness of this dataset, a longitudinal study that collates TGTG data from the API over time would help provide more data on the restaurant options available to residents. The API was also queried by borough sampling, so some stores may be missed.

A borough-by-borough analysis ignores scenarios in which residents might travel across boroughs (e.g. between Brooklyn and Queens) or venture outside the boundaries of NYC to accessible locations in the surrounding areas. However, given that I chose to analyse accessibility via the walking network due to its affordability, it seems unlikely that residents other than those in the Bronx, Brooklyn, and Queens would walk to places beyond NYC boundaries, as they are the only boroughs contiguous with non-NYC landmasses.

## 5 Conclusion

Too Good to Go could be a viable way of buying affordable food for those who would most benefit from affordable food sources and earn income above the threshold that would make them eligible for assistance programs such as SNAP. However, this should only be an interim solution, as the nature of TGTG facilitates irregular availability of items and cannot always meet the dietary restrictions or preferences of potential customers. There is also no guarantee that items bought from TGTG will consistently be as cost-effective as the options available through food assistance programs. I would argue that the primary benefit of TGTG is its reduction of food waste, and its business model only incidentally supports those with food insecurity.

In the Bronx (which has the highest number of units) and Queens (which has the least accessible stores from housing units), increased awareness of TGTG vendors and additional vendors could provide support for residents experiencing food insecurity. To continue this work, I would conduct a survey of residents in affordable housing to assess their awareness and use of TGTG and determine whether access barriers such as price and food options have more influence than distance does.

## 6 Appendix

### Raw data tables

* NYC Too Good To Go data: [tgtg_nyc_stores.csv](https://github.com/Sumiwashere/GG4257_IRP/blob/HEAD/GG4257_IRP/tgtg_nyc_stores.csv)
* Results of the accessibility analyses: [borough results](https://github.com/Sumiwashere/GG4257_IRP/blob/HEAD/GG4257_IRP/borough_results/nyc_results.csv)

### Figures

* Figures illustrating analysis results: [figures](https://github.com/Sumiwashere/GG4257_IRP/tree/HEAD/GG4257_IRP/figures)

### TGTG API client acess code

* [access_tgtg.ipynb](https://github.com/Sumiwashere/GG4257_IRP/blob/HEAD/GG4257_IRP/access_TGTG.ipynb)

## References

Impact report 2025. (2025, December 31). Too Good To Go’s 2025 Impact Report. Retrieved from https://www.toogoodtogo.com/en-gb/impact-report.

New York City Office of Food Policy. (2022). The City of New York.https://www.nyc.gov/assets/foodpolicy/downloads/pdf/Food%20Metrics%20Report%20FY%202022_FINAL.pdf

New York City Council. (2025). Emergency Food in NYC. Data Team. https://council.nyc.gov/data/emergency-food-in-nyc/

NYC Health. (2026). Food insecurity risk in New York City from 2021 to 2024. EPI Data Brief. https://www.nyc.gov/assets/doh/downloads/pdf/epi/databrief163-food-insecurity-risk-2026.pdf

NYU Food Environment and Policy Research Coalition & City Harvest. (2025, January). The hidden cost of living: A memo on how housing instability drives food insecurity in NYC [Policy memo]. City Harvest. https://www.cityharvest.org/wp-content/uploads/2025/03/The-Hidden-Cost-of-Living-A-Memo-on-how-Housing-Instability-Drives-Food-Insecurity-in-NYC.pdf
