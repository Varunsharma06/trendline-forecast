**STUDIO SIX　 /　 06　 /　 TIME SERIES ANALYSIS

# Trendline

Forecast monthly data with least-squares regression and compare actual values with a projected trend.

**[Launch live demo ↗](https://varunsharma06.github.io/trendline-forecast/)**　 ·　 [View source](./index.html)　 ·　 [All six projects](https://github.com/Varunsharma06)

[![Trendline dashboard showing the editable example and calculated results](./preview.svg)](https://varunsharma06.github.io/trendline-forecast/)

## Try it

Enter `100, 120, 140, 160` and set the forecast horizon to 3. Select **Forecast**.

**Expected result**　A slope of 20 units per month gives projections of 180, 200 and 220. The dashed segment connects the last observation to the forecasts.

## How it works

Ordinary least squares fits a straight line to 2–120 equally spaced values. The horizon is 1–12 months. No seasonal terms or prediction intervals are included. Extrapolation can produce negative values.

## Run locally

Download [index.html](./index.html) and open it in a modern browser. The calculation runs locally. Refresh to restore the example. The navigation links open the other Studio Six tools online.

---

Built with **HTML**, **CSS** and **JavaScript**　 ·　 [Varunsharma06](https://github.com/Varunsharma06)
