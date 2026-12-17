# la-uv-anomaly-analysis

Analyzing UV trends in Los Angeles using NASA satellite data (DSCOVR EPIC, MERRA-2), with AI-assisted interpretation via the Claude API.

![Daily erythemal UV dose in Los Angeles, all-sky vs. clear-sky](src/images/uv_daily.png)

## Overview

This project investigates whether recent UV spikes in Los Angeles are anomalous compared to the historical record, and how UV relates to atmospheric factors such as clouds, aerosols and global temperature.

## Key Features

- Downloads satellite data from NASA (DSCOVR EPIC, MERRA-2) using `earthaccess`
- Removes the seasonal cycle and identifies anomalies
- Fits a linear (OLS) trend to the deseasonalized UV anomaly
- Compares UV against cloud optical thickness, aerosol optical depth and global temperature
- Uses the Claude API to synthesize findings and explore possible causes

## Data Sources

| Dataset | Coverage | Description |
|---|---|---|
| DSCOVR EPIC UV Aerosol | 2015-present | Daily UV and aerosol measurements |
| MERRA-2 Aerosol Optical Depth | 1980-present | Atmospheric aerosol data |

## Results

### Seasonality and anomalies

UV dose follows a strong seasonal cycle. Clear-sky values sit above all-sky values because clouds attenuate UV.

![Monthly mean UV dose and deseasonalized anomaly](src/images/uv_deseasonalized.png)

*Top: monthly mean UV dose. Bottom: anomaly (%) after removing the seasonal cycle.*

### Trend

![Deseasonalized UV anomaly with OLS trend](src/images/uv_trend.png)

*Deseasonalized monthly anomaly (%) with a linear OLS trend. Trend slope: `<add value>` per decade (p = `<add>`).*

### Clouds and spatial context

![Global all-sky dose, clear-sky dose and cloud optical thickness](src/images/uv_thickness.png)

*Global maps for 2005-01-01 (red star = Los Angeles). Differences between all-sky and clear-sky dose reflect cloud optical thickness.*

![Dose distribution and zonal mean vs. latitude](src/images/uv_minmax.png)

*Left: distribution of all-sky dose. Right: zonal mean dose by latitude.*

### Global temperature

![Global temperature anomaly](src/images/uv_globaltemps.png)

*Global temperature anomaly (°C), used to examine whether UV changes track warming.*

### Summary of findings

`<2-3 sentences: is the recent spike anomalous? Is there a significant trend? Any correlation with temperature/aerosols?>`

## Project Structure

```
la-uv-anomaly-analysis/
├── data/          # downloaded datasets
├── notebooks/     # analysis notebooks
├── src/
│   ├── images/    # figures used in this README
│   └── ...        # download and analysis code
└── README.md
```

## Getting Started

```bash
git clone https://github.com/<your-username>/la-uv-anomaly-analysis.git
cd la-uv-anomaly-analysis
pip install -r requirements.txt
```

You'll need a NASA Earthdata login for `earthaccess` and an `ANTHROPIC_API_KEY` environment variable for the Claude step.

## License

MIT (or whichever you choose)