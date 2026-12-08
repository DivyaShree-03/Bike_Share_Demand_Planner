# Demo Video Plan

Target duration: about 4 minutes.
Record the running Streamlit app with plain spoken voice-over.

## 00:00–00:20 — Intro

- Open the app on `2012-12-04` with `LightGBM` selected.
- Say what it does: rolling 24-hour demand estimates for a bike-share system using only forecast-time inputs, with plain-language explanations and uncertainty ranges.
- State the limit upfront: this dataset has hourly rental totals only, not station stock, so every number is an expected rentals (demand estimate).

**Voice-over:** "Hi, I'm Divya. This is my Bike-Share Demand Planner. It gives rolling 24-hour demand estimates for a bike-share system, using only information an operator would have at forecast time, with plain-language explanations and uncertainty ranges. One limit upfront: this dataset has hourly rental totals only, not station stock, so every number is an expected rentals figure, a demand estimate."

## 00:20–01:10 — Normal Day (4 December 2012)

- Point to the top summary card: `Forecast for Tue 04 Dec 2012`.
- Show `4,641` expected rentals and the daily 80% range `3,689 to 5,786`.
- Show the top three peak hours: `17:00` (`551`), `08:00` (`485`), `18:00` (`461`).
- Show the 24-hour chart: predicted line, grey dashed actual, shaded hourly range, peak circles.
- Show "Why this forecast" and the recommendation ending with "Check station stock before moving bikes."

**Voice-over:** "For Tuesday 4 December 2012, the summary card shows 4,641 expected rentals, with an 80 percent range of 3,689 to 5,786, built from validation errors. The top three peak hours are 5 PM with 551 rentals, 8 AM with 485, and 6 PM with 461. In the chart, the line is the prediction, the grey dashed line is the actual, and the shaded band is the hourly range. Under Why this forecast, the app explains the day in plain words, and the recommendation ends with: check station stock before moving bikes."

## 01:10–01:40 — Model Switch

- Switch from `LightGBM` to `Seasonal Naive`: forecast `3,959`, Test MAE `41.50` to `62.88`, explanation cites last week's actual demand.
- Switch to `AutoReg` (Test MAE `51.61`), then back to `LightGBM`.

**Voice-over:** "Now I switch to Seasonal Naive. The forecast changes to 3,959 rentals, and test MAE goes from 41.50 to 62.88. The explanation now cites last week's actual demand directly. AutoReg sits in between at 51.61. Switching back to LightGBM."

## 01:40–02:25 — Holiday Period (24 and 25 December 2012)

- Select `2012-12-25` with `LightGBM`: `1,443` expected vs `1,013` actual, 80% range `0 to 3,635`.
- Point to the `Low confidence` tag and the note that only `1` earlier Christmas existed.
- Select `2012-12-24`: still overestimated (`2,906` vs `920` actual).

**Voice-over:** "Now Christmas Day, 25 December, with LightGBM. It expects 1,443 rentals, and the actual was 1,013. The actual is inside the 80 percent range, 0 to 3,635, but that range is very wide, and the app shows a Low confidence tag, because only one earlier Christmas exists in the data. Christmas Eve is still overestimated: 2,906 expected against 920 actual. I'm showing that openly instead of hiding it."

## 02:25–03:10 — Model Comparison & Weather Experiments

- Open the `Model comparison` tab.
- Headline table (`Calendar and holidays only`): `LightGBM` MAE `41.50`, RMSE `64.84`, `33.99%` below `Seasonal Naive`; `AutoReg` `51.61`; `Seasonal Naive` `62.88`.
- Why it is the headline: won on validation (`45.53` vs `48.71`).
- Weather experiments: previous-day weather helped Christmas (`1,274` vs `1,443`) but was worse overall (`45.76`); simulated forecast is offline only.
- 80% range coverage: `71.43%` (`20/28` days).

**Voice-over:** "In the Model comparison tab, the headline table uses calendar and holidays only. LightGBM has a test MAE of 41.50 and RMSE of 64.84, which is 33.99 percent better than Seasonal Naive. AutoReg is 51.61 and Seasonal Naive is 62.88. I chose calendar and holidays only because it won on validation data, before the test: 45.53 against 48.71 for previous-day weather. Previous-day weather helped Christmas Day, 1,274 against 1,443, but was worse overall, with test MAE 45.76. The simulated weather forecast is an offline experiment only, since an operator would not have it. Finally, my 80 percent range covered 71.43 percent of days, 20 of 28, which is below the 80 percent target, so it is a guide, not a guarantee."

## 03:10–03:45 — Explanation Validation

- Open the `Explanation validation` tab: `26 / 26` supported checks across 6 dates.
- `2012-12-04`, `LightGBM` 17:00 (`Recent rental demand`): original `551.07`, modified `521.64`, attributed `+21.40`, measured `+29.43`.
- `2012-12-25`, `LightGBM` Daily total (`Holiday effects`): original `1,442.87`, modified `3,936.42`, attributed `-1,751.19`, measured `-2,493.55`.

**Voice-over:** "To check the explanations are true, I ran 26 checks across 6 test dates, and all 26 were supported. For 4 December at 5 PM, the explanation credits recent rental demand with plus 21. I changed that input and the forecast moved from 551 to 522, the same direction, by 29. For Christmas Day, the explanation says holiday effects reduce the daily total. I changed the holiday input and the forecast jumped from 1,443 to 3,936, again the same direction. This shows the explanation matches how the model behaves, not real-world causation."

## 03:45–04:05 — Leakage & Closing

- All inputs known before midnight, all rental lags at least 24 hours, tests show changing future rentals or weather never changes a forecast.
- Station-level stock data is needed before moving bikes.

**Voice-over:** "On leakage: every input is known before midnight, all rental lags are at least 24 hours old, and automated tests prove that changing future rentals or future weather never changes a day's forecast. To act on this at station level, an operator would need stock data. Thank you."
