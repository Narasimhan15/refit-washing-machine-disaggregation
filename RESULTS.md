# Results

## 1. Raw-data audit and cleaning

Notebook 1 processed 8,518,763 raw rows from the two House 1 files.

The audit identified overlapping sources, duplicate timestamps, invalid appliance readings, substantial recording gaps, and uncertainty in timestamp interpretation.

After source selection, invalid-value masking, and duplicate consolidation, 6,910,345 timestamps remained. Resampling produced a grid of 920,031 minutes.

The longest interval between retained records was approximately 41.6 days. Long gaps were preserved rather than filled. Only isolated empty minute bins bounded by observations were imputed.

For aggregate power, 508 minute bins were imputed and 119,293 remained missing. Keeping missingness and imputation indicators makes these decisions traceable.

Raw-versus-official comparisons revealed period-dependent one-hour discrepancies. Consequently, the raw timestamp interpretation remains provisional, and local-time findings require caution.

## 2. Washing-machine exploration

The four-house analysis covers June–November 2014 using the official cleaned data.

### Data availability

| House | Usable equivalent days | Usable share of grid |
|---|---:|---:|
| 1 | 175.52 | 95.91% |
| 2 | 174.04 | 95.10% |
| 6 | 170.15 | 92.98% |
| 9 | 176.44 | 96.42% |

Equivalent days are usable minutes divided by 1,440; they are not counts of fully observed calendar days.

### Detected events

Using a 20 W threshold, a maximum five-minute internal pause, and the documented duration and boundary rules:

| House | Retained events | Events per usable equivalent day | Median duration (min) | Median energy (kWh) |
|---|---:|---:|---:|---:|
| 1 | 140 | 0.798 | 33 | 0.226 |
| 2 | 119 | 0.684 | 96 | 0.560 |
| 6 | 33 | 0.194 | 130 | 0.588 |
| 9 | 85 | 0.482 | 71 | 0.580 |

The 377 retained events show substantial household variation in duration, energy, and frequency. These are rule-based detected events, not independently verified complete washing cycles.

Coverage-adjusted start patterns also differ between households. Houses 1 and 2 show morning peaks, while House 9 shows higher weekend rates. These observations describe this sample and should not be generalized to all households.

### Sensitivity checks

Across the tested threshold and pause settings, retained event counts changed by no more than approximately 4.3% for House 1 and 3.4% for House 2.

Quality-flag sensitivity was much greater: 363 of 377 retained events touched an Issues-flagged minute. Excluding flagged minutes and repeating detection retained only 12 events across the four houses.

This does not establish that the original events were incorrect. Exclusion fragments events and removes boundary context. It demonstrates that quality-filter choices can strongly affect conclusions about appliance activity.

## 3. Feature engineering and model selection

Twenty features describe current aggregate demand, lagged readings, immediate change, and rolling statistics over 5, 15, and 30 minutes.

Training used Houses 1 and 2, comprising 493,762 eligible minutes. House 6 supplied 235,733 validation minutes.

### Validation results

| Model | MAE (W) | RMSE (W) | Active-minute MAE (W) | Energy bias (%) | Activity F1 |
|---|---:|---:|---:|---:|---:|
| Always off | 5.929 | 93.670 | 365.876 | -100.000 | 0.000 |
| Training mean | 18.210 | 93.728 | 353.163 | +114.424 | 0.000 |
| Current power only | 19.037 | 87.282 | 296.580 | +161.185 | 0.147 |
| Recent history, 15 leaves | 11.390 | 84.509 | 300.793 | +29.024 | 0.158 |
| Recent history, 31 leaves | 11.119 | 84.920 | 296.092 | +27.448 | 0.185 |

Recent history reduced RMSE by 3.18% relative to current power alone.

The 15-leaf history model was selected using validation RMSE. The 31-leaf alternative improved some secondary metrics but not the selection metric. The small RMSE difference is descriptive; statistical significance was not established.

## 4. Test-house evaluation

The fixed model was evaluated on House 9 using 249,060 eligible minutes, representing 94.51% of the analysis grid. Measured activity occupied 2.50% of eligible minutes.

| Model | MAE (W) | RMSE (W) | Active-minute MAE (W) | Predicted energy (kWh) | Energy bias (%) |
|---|---:|---:|---:|---:|---:|
| Always off | 13.634 | 154.427 | 543.018 | 0.000 | -100.000 |
| Training mean | 25.580 | 153.827 | 530.305 | 52.771 | -6.757 |
| Selected history model | 23.471 | 143.150 | 426.734 | 67.956 | +20.075 |

Measured energy over the same scored minutes was 56.595 kWh.

Compared with always predicting zero, the selected model reduced RMSE by approximately 7.3% and active-minute MAE by approximately 21.4%. However, overall MAE was worse.

At the 20 W activity threshold, precision was 16.5%, recall was 59.2%, and F1 was 0.258. These are minute-level activity metrics, not complete-cycle detection metrics.

The training-mean baseline estimated total energy more closely despite detecting no active minutes. This illustrates how aggregate energy agreement can conceal incorrect timing.

## 5. Quality-subset evaluation

On test minutes with Issues=0, the selected model had:

- RMSE: 129.881 W.
- Active-minute MAE: 423.781 W.
- Energy bias: +49.187%.
- Activity F1: 0.221.

Removing flagged minutes reduced RMSE but worsened energy bias and F1. The subset has a different activity composition, so lower RMSE does not establish that the model became more reliable.

This check filters the scored minute's flag; it does not guarantee that every preceding feature-window minute is unflagged.

## 6. Visual error analysis

### Example active day: 13 June 2014

All 1,440 minutes were scored. Measured washing-machine energy was approximately 0.929 kWh, compared with 0.652 kWh predicted.

The model recognized the main activity period but underestimated its demand and produced false positives elsewhere. The day was selected using measured energy and coverage, not prediction accuracy.

### Largest false-positive energy window

On 21 October 2014, 00:00–02:00 UTC, the model assigned 533.39 Wh to washing-machine activity during minutes when measured power was below 20 W.

The plot shows substantial predictions accompanying increases in whole-home demand while the recorded washing-machine channel remains near zero. Other-load confusion is a possible explanation, but the plot cannot identify the source or rule out target-data problems.

### Largest underestimation window

On 30 September 2014, 16:00–18:00 UTC, positive prediction shortfalls during measured activity totalled 1,190.22 Wh.

Measured washing-machine power remained around 2,000–2,200 W for an extended period. Predictions were much lower and later approached zero while measured demand remained high.

Both selected windows contained 120 scored minutes. These are extreme examples selected for diagnosis, not estimates of typical error. The reported quantities are directional totals, not net energy bias.

## 7. Conclusion

Recent aggregate-power history provides predictive value in this experiment, but reliable appliance attribution remains difficult.

The strongest contribution is a traceable evaluation: explicit data-quality rules, household-separated model selection, simple baselines, a feature comparison, sensitivity checks, and inspection of both successful and unsuccessful predictions.

The model is not ready for appliance billing or automated customer alerts. Further development requires broader household evaluation, better verification of target measurements, and a fresh evaluation protocol for any changes motivated by these test results.

Results do not establish transfer to Indian households or to 15- or 30-minute meter readings.
