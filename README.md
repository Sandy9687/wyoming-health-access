# Rural access to hospitals and clinics in Wyoming

Modeled drive time from every populated 2020 census block in Wyoming to the nearest emergency department, general hospital and primary care site, counting facilities in the six neighboring states, and hospital beds within reach using the enhanced two-step floating catchment method (E2SFCA).

**Live map:** https://sandy9687.github.io/projects/wyoming-health-access/

## What it finds

- Half of Wyoming lives within a 5-minute modeled drive of an emergency department. 7.8% of residents (45,049) live more than 30 minutes from one, and 6,397 (1.1%) more than an hour from any general hospital.
- 5.1% live more than 30 minutes from a primary care site (rural health clinic, community health center or hospital).
- Counties with the largest share more than 30 minutes from an ER: Crook 41%, Uinta 33%, Sublette 32%, Weston 23%, Lincoln 23%.
- Population-weighted beds within reach: 2.2 per 1,000; lowest in Sweetwater (0.6) and Sublette (0.9).
- 5,035 Wyoming residents have their nearest hospital in another state.

## Method

1. Hospitals: CMS Hospital General Information (acute care and critical access; VA hospitals left out), with bed counts from the CMS Provider of Services file (Q2 2025). Critical access hospitals count as having an emergency department, as federal rules require 24-hour emergency care.
2. Clinics: HRSA health center service delivery sites (permanent, not school-based) and CMS rural health clinics.
3. Addresses geocoded with the Census batch geocoder, with a town-center fallback.
4. Road network from Census TIGER 2023: all Wyoming roads plus primary and secondary roads in neighboring states, with assumed speeds by road class, joined at the border.
5. Each populated block (and each neighboring block group within 120 km) is snapped to the network; the off-road gap is added at 25 mph.
6. Multi-source Dijkstra gives every block its drive time to the nearest facility of each kind.
7. E2SFCA with 15/30/60-minute zones (weights 1.0, 0.68, 0.22) gives beds per 1,000 within reach.
8. Blocks are summed to counties and block groups.

### Corrections to the federal lists

- Sublette County Health (Pinedale) opened 4 August 2025, after the latest Provider of Services file; it is given 8 beds, the inpatient rooms reported at opening (Pinedale Roundup; Wyoming Public Media).
- SageWest Health Care files as one hospital in Riverton but runs a second campus with an emergency room in Lander. A Lander campus is added and SageWest's beds are split evenly between the two (an assumption).

### Limits

Drive times assume dry roads, assumed speeds and no closures, so they are a best case. Bed counts are the CMS-listed counts, not staffed beds.

## Files

- `health_access.ipynb`: the full analysis, in explained sections
- `index.html`, `app.js`, `app.css`, `data/data.js`: the web map
- `outputs/`: figures and `block_group_access.csv`

## Run it

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute health_access.ipynb
```

A Census API key is read from a local `.secrets/census_key.txt` (not committed; edit the path in section 1). Downloads are cached in `data/raw/` (not committed).

## Data

- CMS Hospital General Information: https://data.cms.gov/provider-data/dataset/xubh-q36u
- CMS Provider of Services file, hospital and other, Q2 2025: https://data.cms.gov/provider-characteristics/hospitals-and-other-facilities/provider-of-services-file-hospital-non-hospital-facilities
- HRSA health center service delivery sites: https://data.hrsa.gov/data/download
- U.S. Census Bureau: TIGER/Line 2020 blocks and block groups, 2023 roads; 2020 redistricting data (P.L. 94-171)
