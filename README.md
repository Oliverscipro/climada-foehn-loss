# Foehn windstorm loss estimate with CLIMADA

A small end-to-end Nat Cat model chain for a single foehn event in the Alps (4–5 June 2025), built with [CLIMADA](https://github.com/CLIMADA-project/climada_python), the open-source climate risk platform from ETH Zurich:

**hazard** (ICON 500 m wind gusts) → **exposure** (LitPop asset values) → **vulnerability** (European windstorm damage curve) → **loss**

The notebook [`climada_foehn_loss_20250604.ipynb`](climada_foehn_loss_20250604.ipynb) runs the whole chain and includes all outputs and figures.

## Main result

| | Value |
|---|---|
| Event | Foehn 4–5 June 2025, ICON 500 m simulation (+14 h to +48 h) |
| Domain | 46.6–47.8 N / 9.3–12.3 E (Tyrol, Vorarlberg, eastern Switzerland, Liechtenstein) |
| Estimated maximum gust | median 9.2 m/s, max. 41.1 m/s (ridges) |
| Exposure (LitPop AT, CH, LI) | 1230 points, ~186 billion USD |
| **Estimated event loss** | **~300 USD** (practically zero) |
| Where | almost all of it (~260 USD) at a single point on Lake Constance, between St. Gallen and Rorschach |

### Sensitivity to wind bias

| Gusts × | Loss | Change |
|---|---|---|
| 0.8 | 1 USD | −100 % |
| 0.9 | 7 USD | −98 % |
| 1.0 | 301 USD | — |
| 1.1 | 1,450 USD | ×4.8 |
| 1.2 | 6,632 USD | ×22 |

In the model, the foehn was strong only on ridges with little exposed value; at the highest-value locations (Innsbruck, Rhine Valley) gusts stayed at 4–16 m/s, below the damage threshold of the curve (~25 m/s). The key finding is the **non-linearity**: a +10 % bias in modelled gusts almost quintuples the loss, and +20 % multiplies it by 22. Accurate wind representation in the hazard model is critical for loss estimates.

## Method

1. **Hazard** – 10 m wind (u, v) from an ICON 500 m simulation; event maximum gust per grid point = max over time of the wind speed × gust factor 1.45 (no gust variable in the output).
2. **Exposure** – LitPop gridded asset values for Austria, Switzerland and Liechtenstein, cropped to the model domain.
3. **Vulnerability** – Schwierz et al. (2010) impact function for European windstorms (`ImpfStormEurope.from_schwierz`).
4. **Loss** – `ImpactCalc`, with each exposure point assigned to the nearest grid point (max. 2 km).
5. **Sensitivity** – the gust field is scaled uniformly by 0.8–1.2 and the loss recomputed.

## Limitations

- Single event: this is an event loss, not an annual expected loss or a return-period loss.
- LitPop is total economic value, not insured value.
- The Schwierz curve was calibrated on winter storms, not foehn.
- The gust factor is an assumption, and the sensitivity test applies a spatially uniform bias, whereas real model errors vary in space (e.g. valley floor vs. ridges).

## Reproduce

```
mamba create -n climada_env -c conda-forge climada jupyterlab
mamba activate climada_env
jupyter lab
```

The ICON model output is not included in this repository. Place a GRIB2 or NetCDF file with 10 m wind next to the notebook and set `NC_FILE` in cell 1. LitPop exposure data is downloaded automatically by CLIMADA on the first run.
