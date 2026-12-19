# Solar Panel Output and Efficiency

![A day of solar generation](media/solar_day.gif)

A physically based model of PV panel output: sun position → clear-sky irradiance → irradiance on the tilted panel → reflection loss → cell temperature → electrical power. Soiling and cleaning are modelled too.

## What the notebook does

* Computes the sun's position from latitude, day of year and time, and **checks it** against the equinox noon angle and the analytic day-length formula.
* Uses a clear-sky irradiance model (Kasten–Young air mass, Meinel DNI), isotropic diffuse light and ground reflection, an ASHRAE incidence-angle modifier, and the NOCT cell-temperature model.
* Simulates one clear day for a 400 W module in Nairobi.
* Finds the **best tilt angle** for an equatorial site and a 40° N site.
* Estimates the **annual soiling loss** for different cleaning intervals.

| Daily profile | Annual energy vs tilt | Soiling vs cleaning interval |
|---|---|---|
| ![](media/daily_profile.png) | ![](media/tilt_optimum.png) | ![](media/soiling.png) |

## Key results

* Clear equinox day in Nairobi (10° tilt): 2.7 kWh, peak 368 W. The cell reaches 56 °C, so efficiency **falls to 18.3 % around midday**, compared with 20.5 % at standard test conditions.
* Best tilt: about 36° at 40° N (+19 % over a flat panel). Near the equator the optimum is about flat, but a 10–15° tilt costs only 1–2.5 % and helps rain wash the panel.
* With soiling at 0.15 %/day, monthly cleaning loses about 2 % a year, and never cleaning loses about 27 %.

## Note on the earlier version

The earlier version multiplied *efficiency* by cos(angle of incidence) as well as reducing irradiance by the sun angle, so the angle effect was counted twice. The cosine belongs to irradiance only. The real efficiency loss from steep angles is extra reflection, which this version models with an incidence-angle modifier.

## Limitations

Clear-sky only (no clouds), solar time without the equation of time, isotropic diffuse sky, and no inverter or wiring losses.

## Run

```bash
pip install -r ../requirements.txt
jupyter lab Solar_Panel_Efficiency.ipynb
```
