# Virginia County and City Data Dashboard

An interactive [Dash](https://dash.plotly.com/) dashboard for exploring demographic, economic, education and health data across Virginia's 133 localities (95 counties and 38 independent cities). I built it for my Data Pipelines class.

## Features

The dashboard has four tabs:


| Tab                                   | What it shows                                                                                                         |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Information About One City/County** | Pick a locality from a dropdown to see where it is on a map of Virginia.                                              |
| **Geographic Data**                   | A choropleth map of Virginia shaded by any variable you choose. Hovering shows average annual pay and cost of living. |
| **Cities vs Counties**                | Box plots that compare independent cities with counties on any variable you choose.                                   |
| **Scatter Plots**                     | Plot any two variables against each other, with an OLS trendline. Points are colored by total population.             |

## Data

`data/vacounties.csv` has one row per locality, keyed by its FIPS code. The columns cover:

- **Population:** total population and the percentage of each racial and ethnic group
- **Economics:** average annual pay, number of people in poverty, cost of living index
- **Education:** percentages without a high school diploma, with only a high school diploma, with some college, and with a college degree
- **Health:** years of potential life lost rate, percent in fair or poor health, average mentally unhealthy days, percent of adults who smoke, percent of adults with obesity, food environment index

When the app starts, it adds these columns:

- `income_over_costofliving`: average annual pay divided by the cost of living index
- `city`: `city` when the FIPS code is above 51500 (Virginia's independent cities), otherwise `county`

The county boundaries come from Plotly's public [GeoJSON of US counties](https://raw.githubusercontent.com/plotly/datasets/master/geojson-counties-fips.json), which the app downloads at startup.

## Running locally

You need Python 3 and an internet connection, because the GeoJSON and the Bootstrap theme are loaded from the web.

```bash
pip install pandas numpy requests plotly dash dash-bootstrap-components statsmodels
python app.py
```

Then open http://localhost:8050 in your browser.

`statsmodels` is required for the scatter plot trendlines. The app runs in debug mode on port 8050 and listens on all interfaces (`0.0.0.0`).

## Built with

- [Dash](https://dash.plotly.com/) and [Plotly Express](https://plotly.com/python/plotly-express/) for the layout and charts
- [Dash Bootstrap Components](https://dash-bootstrap-components.opensource.faculty.ai/) with the Vapor theme
- [pandas](https://pandas.pydata.org/) for loading and transforming the data
