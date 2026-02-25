# TrackMan Distance Calculator

A browser-based golf distance calculator that adjusts your raw yardage to the pin based on real on-course conditions — no app download or account required.

## What It Does

Enter your shot conditions and get an adjusted distance that accounts for:

- **Wind** — speed and direction (compass-based), with cosine adjustment for angle
- **Elevation** — uphill or downhill change to the pin in feet
- **Altitude** — course elevation above sea level (ball flies farther in thin air)
- **Power %** — playing at less than full power? Get the right club distance
- **Spin %** — estimate carry distance at reduced spin rates

Results include a step-by-step breakdown showing exactly how each factor changed the distance.

## How to Use

1. Open `trackman-calculator.html` in any web browser — no install needed
2. Set your course altitude once per round
3. For each shot, enter the raw distance to the pin and your current conditions
4. Hit **Calculate Adjusted Distance**
5. Use the adjusted number to select your club

## Features

- Single-file app — one `.html` file, no dependencies
- Range mode for power and spin (enter a low/high % to see a best/worst case spread)
- Interactive compass that rotates with wind direction input
- Mobile-friendly layout

## Formulas

| Factor | Formula |
|---|---|
| Wind | −0.5% per mph tailwind · +1.0% per mph headwind · cosine-adjusted for angle |
| Elevation | ±1 yard per 3 feet of elevation change |
| Altitude | Divide by `1 + (altitude ft / 1000) × 0.02` |
| Power | Divide adjusted distance by power % |
| Spin carry | Adjusted distance × spin % |

## Tech Stack

- HTML / CSS / Vanilla JavaScript
- No frameworks, no build step, no dependencies
