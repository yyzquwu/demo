# Match Cut · Shasta Lake

Shasta Lake and Don Pedro Reservoir gained almost the same amount of surface area in percentage terms during two refills. **Shasta’s storage grew 219%. Don Pedro’s grew 112%.**

I built Match Cut to see how often a similar shoreline change tells a different story about the water behind it. Pick a period at Shasta and the app searches eight other California reservoirs for similar changes in satellite observations. It then checks the matches against independent storage measurements.

## Reproduce the comparison

Open [`index.html`](index.html) from a local checkout. The images, observations and search code are bundled, so the demo works offline. You can also run `python -m http.server 8000 --bind 127.0.0.1` and visit [the local demo](http://127.0.0.1:8000/).

1. Keep the default **2022-11** start and **7 months**. Folsom Lake ranks first.
2. Under **Inspect another result**, select **2 · Don Pedro Reservoir · 2015-10**. Expand **Inspect monthly observations** to see the area in km² and storage in acre-feet.

| Reservoir | Window | Surface area change | Storage change |
| --- | --- | ---: | ---: |
| Shasta Lake | Nov 2022 – May 2023 | +62.1% | +218.7% |
| Don Pedro Reservoir | Oct 2015 – Apr 2016 | +60.8% | +112.3% |

Try **Show most misleading match**. This selects the largest storage disagreement across the full series, considering only top-ten results with complete gauge records. For the default search, that’s Folsom Lake starting in October 2016.

## What counts as a match?

I use monthly surface area from 2010 through 2024. [The search](search.js) converts each 4-, 7- or 10-month window to percentage changes from its first month. It ranks windows by the root mean square difference between area curves, in percentage points. It keeps up to ten matches, skipping any window that overlaps an already selected one at the same reservoir.

A missing area observation rules out a window. A missing gauge observation leaves its area rank intact and removes the storage comparison. Area and storage can reflect different days within a month. The gap tells me where to investigate, but it cannot establish the cause or estimate basin depth.

The opening Landsat images stay fixed when the search changes. The **31%** and **98%** labels refer to the share of capacity on November 18, 2022 and May 29, 2023. The table above measures change relative to the first month.

## Data and attribution

- **Surface area** comes from Global Water Watch (Deltares, WWF and WRI), preserved by J. Schellekens. I selected stations and dates and converted m² to km². The subset is redistributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), without boundary geometries. [Archive release](https://doi.org/10.5281/zenodo.24130434) · [Donchyts et al., 2022](https://doi.org/10.1038/s41598-022-17074-6)
- **Storage** comes from the California Department of Water Resources’ [CDEC](https://cdec.water.ca.gov/) monthly sensor 15 records. [CSV snapshot](data/cdec-storage.csv) · [Station and archive IDs](data/stations.json)
- **Images** by Lauren Dauphin, NASA Earth Observatory, using USGS Landsat data. [California Reservoir Rebound](https://science.nasa.gov/earth/earth-observatory/california-reservoir-rebound-151422/)

## Tests and data rebuild

Run `node --test test.cjs` to check ranking, missing observations and the Shasta example against the bundled data.

To rebuild [`data/observations.js`](data/observations.js), download `gww_reservoir_timeseries.nc` from the archive release above (MD5 `a72a720b6a46b8dd0a786752c2f44165`). From the repository root with Python 3.10 or newer, run

```sh
python -m pip install numpy netCDF4
python scripts/build.py /path/to/gww_reservoir_timeseries.nc
```

I’d use this area search as the baseline for a comparison with OlmoEarth on held-out reservoirs. A satellite filmstrip for each match would make the dates easier to inspect.
