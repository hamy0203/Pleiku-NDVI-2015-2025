# NDVI around Pleiku, 2015–2025

My first geospatial project: a first look at **NDVI**, the first of the common vegetation indexes, for Pleiku and the surrounding Central Highlands (Tây Nguyên), Vietnam.

I am an absolute beginner in geospatial data. This repository is a learning project, not a finished study. I wrote down what worked and what did not, so the limits are visible.

![Change in NDVI 2015 to 2025](change_map_2015_2025.png)

## What it does

1. Downloads one NDVI file per year (1 March, 2015–2025) from WEkEO.
2. Cuts out only the Pleiku area (lon 107.0–109.2, lat 12.8–14.7) and saves a small file, about 0.5 MB instead of ~2 GB.
3. Hides the "bad" pixels (water, snow, unknown, missing) before averaging.
4. Draws maps for every year, a change map (2025 minus 2015), a yearly time series, and a straight-line trend.

The notebook is `Pleiku_NDVI_2015_2025.ipynb`. It is safe to stop and restart: years that already have a small file are skipped.

## Data

**Generated using European Union's Copernicus Land Monitoring Service information.**

- **Product:** Normalised Difference Vegetation Index 2014–present, raster 300 m, global, 10-daily, version 3
- **Dataset ID:** `EO:CLMS:DAT:NDVI_300M_10_DAILY_V3`
- **Provider:** Copernicus Land Monitoring Service, accessed through [WEkEO](https://www.wekeo.eu)
- **Dates used:** 1 March of each year, 2015–2025
- **Satellite instruments** (from the file names): PROBA-V for 2015–2018, OLCI (Sentinel-3) for 2019–2025

The small cropped files are in `data_pleiku/` and are unmasked (max 0.936). They must be masked at load time to keep values up to 0.92. The original 2 GB globe files are not in this repository.

## Results (1st March only)

| Year | Satellite | Mean NDVI |
|------|-----------|-----------|
| 2015 | PROBAV | 0.547 |
| 2016 | PROBAV | 0.543 |
| 2017 | PROBAV | 0.564 |
| 2018 | PROBAV | 0.578 |
| 2019 | OLCI | 0.579 |
| 2020 | OLCI | 0.583 |
| 2021 | OLCI | 0.579 |
| 2022 | OLCI | 0.622 |
| 2023 | OLCI | 0.601 |
| 2024 | OLCI | 0.600 |
| 2025 | OLCI | 0.602 |

- Straight-line trend: about +0.0064 NDVI per year (about +0.064 per 10 years).
- Between 2015 and 2025, about 48 % of valid pixels got greener (more than +0.05) and about 10 % got browner (less than −0.05).
- Masked pixels: about 1.1 % in most years and about 2.0 % in 2025 (white patches in the south-east of the map, probably cloud or missing data).

## Limits

- **One date per year is only a snapshot.** Haze, burning or the timing of the season on that single day can move the average. The 2022 value is noticeably high; without it the trend is about +0.0058 per year instead of +0.0064.
- **The instrument changed** between 2018 and 2019. Two sensors can read slightly different NDVI. I see no obvious step in these numbers, but I have not tested it.
- **Eleven points are few.** The trend is a hint, not proof of greening. No significance test was done.
- **300 m pixels mix everything** (trees, roads, bare soil, houses). Good for the big picture, not for single plantation blocks.
- **NDVI shows greenness, not the cause.** It does not directly measure drought or explain why something changed.
- **Saturation:** over dense forest, NDVI levels off and small differences are hard to see. My impression is that Tây Nguyên is still well covered with forest, so its greenness feels saturated. This is only an impression and I have not tested it.

## Honest notes from a beginner

- WEkEO gave me the **whole globe** (~2 GB) for every date, even when I asked for a small area. For this product, through the download tool I used, the area box did not shrink the file. I do not know whether other WEkEO products or access routes behave differently.
- Because of download time and bandwidth, I could not afford other months for Pleiku. About 132 global files (12 months × 11 years) would take roughly 30 hours at my download speed. A seasonal analysis (monthly values, anomalies) would be much better than one date per year, and it is the obvious next step.
- My code ended up very different from the training tutorial, which is based on Spain. I used a different area and date, wrote my own request instead of loading a JSON file, and added masking of the flag values, which my first attempt had missed.
- There are many libraries (xarray, numpy, pandas, cartopy, hda), and it helps to print each object first to see its shape. The only part that felt familiar was matplotlib, which I learned in a Codecademy course.

## Run it yourself

```
pip install xarray netCDF4 numpy pandas matplotlib cartopy hda
```

1. You need a free WEkEO account. The notebook asks for the username and password once and stores them in `~/.hdarc` in your home folder. Never paste a password into a notebook cell.
2. In the Settings cell, check `raw_dir` and `out_dir`. Use relative paths, for example `"data"` and `"data_pleiku"`.
3. Run all cells. Without the small files, each year downloads about 2 GB and can take 10–15 minutes.

## Next steps (undecided)

- Add more dates per year (for example the 1st, 11th and 21st, or the dry season) and compute seasonal anomalies.
- Compare with weather data such as ERA5-Land rainfall and temperature.
- Try a finer dataset (for example Sentinel-2, 10 m) for single plantation blocks.
- Keep practising Python, and decide whether to go deeper on the Python side or the Earth-observation data side.

## Credits

Inspired by the *WEkEO Earth Sessions – Python for Earth Data* tutorial (["Is the land getting greener or browner?"](https://youtu.be/RFgbEO9dlL0)). This repository contains my own code, adapted to a different area.
