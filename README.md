# Washing-Machine Energy Disaggregation with REFIT

Can whole-home electricity readings reveal washing-machine demand in a household the model has not been trained on?

This project investigates that question through raw-data auditing, appliance-level exploration, and supervised regression. It documents both predictive improvements and practical limitations.

## Project workflow

| Notebook | Purpose |
|---|---|
| `01_data_inspection_and_cleaning.ipynb` | Audit raw House 1 data, resolve overlapping sources, handle invalid readings, and create a one-minute dataset with quality indicators. |
| `02_washing_machine_exploration.ipynb` | Explore washing-machine behaviour across four households, identify candidate cycles, and examine sensitivity to detection rules and quality flags. |
| `03_modelling_and_evaluation.ipynb` | Engineer aggregate-power features, compare baselines and gradient-boosting models, and evaluate predictions on a separate household. |

Notebook 1 uses raw data to demonstrate an independent cleaning workflow.
Notebooks 2 and 3 use the official cleaned REFIT files. These are separate data paths, with their timestamp and missing-data limitations documented.

## Data and evaluation design

- Dataset: REFIT household electricity measurements.
- Washing-machine channels: House 1 — Appliance5; House 2 — Appliance2; House 6 — Appliance2; House 9 — Appliance3.
- Analysis period: 1 June–1 December 2014, with the end excluded, under the official timestamp convention.
- Training households: 1 and 2.
- Validation household: 6.
- Test household: 9.

House 9 was included in descriptive exploration, but its predictive results were not used to select or tune the model.

## Modelling approach

The model estimates one-minute washing-machine power using 20 features derived exclusively from current and past aggregate demand:

- Current power and six lagged readings.
- One-minute power change.
- Rolling mean, standard deviation, minimum, and maximum over 5, 15, and 30 minutes.

A complete valid 31-minute aggregate history is required. Washing-machine measurements provide training targets and evaluation references, not predictive features.

Histogram-based gradient boosting is compared with always-off and training-mean baselines. A current-power-only model tests the contribution of recent history. Model selection uses validation RMSE.

## Main results

Adding recent history reduced validation RMSE by 3.18% compared with current power alone.

Test results cover 249,060 eligible minutes in House 9:

| Metric | Always off | Training mean | Selected history model |
|---|---:|---:|---:|
| MAE (W) | 13.634 | 25.580 | 23.471 |
| RMSE (W) | 154.427 | 153.827 | 143.150 |
| Active-minute MAE (W) | 543.018 | 530.305 | 426.734 |
| Energy bias (%) | -100.000 | -6.757 | +20.075 |
| Activity F1 | 0.000 | 0.000 | 0.258 |

Activity is evaluated at a 20 W threshold. The selected model's precision is 16.5% and recall is 59.2%.

The model improves RMSE and active-minute error relative to always predicting zero, but does not improve overall MAE. A constant prediction achieves closer total energy agreement while detecting no activity, illustrating why energy totals alone are insufficient.

## Limitations

- Frequent false positives and missed sustained demand limit practical reliability.
- Evaluation on one test household does not establish general performance across homes.
- Official cleaning can encode missing appliance readings as zeros.
- Raw-versus-cleaned timestamp comparisons revealed period-dependent discrepancies; clock-time interpretations remain qualified.
- Scores and energy totals refer to eligible minutes, not every minute in the analysis period.
- Performance at 15- or 30-minute resolution and transfer to Indian households have not been established.

This is an exploratory benchmark, not a deployment-ready appliance billing or alerting system.

## Running the project

The notebooks were developed in Google Colab with Google Drive storage.

1. Create `MyDrive/flock-energy-assignment`.
2. Obtain the REFIT archives and place/extract data as described in `DATA.md`.
3. Put the three notebooks in the `notebooks` folder.
4. Run Notebook 1, then Notebook 2, then Notebook 3 from top to bottom.
5. Mount Google Drive when prompted.

Notebook 2 saves the analysis datasets and configuration used by Notebook 3. Each notebook contains its setup and import instructions.

Expected directory layout:

    flock-energy-assignment/
        notebooks/
        data/
            archives/
            raw/
            cleaned/
            processed/
        outputs/
            eda/
            modelling/
        analysis_config.json
        README.md
        DATA.md
        RESULTS.md
        Recommendation.md

Large source datasets and generated intermediate data should be obtained or regenerated rather than committed to GitHub.

## Supporting documentation

- `DATA.md`: data access, channel mappings, processing decisions, and quality limitations.
- `RESULTS.md`: exploration findings, model comparisons, and failure analysis.
- `Recommendation.md`: practical opportunity, proposed measurement plan, and deployment constraints.

## AI assistance

I used OpenAI ChatGPT/Codex for assistance with planning, code drafting, explanations, and interpretation. I executed the notebooks and reviewed their outputs. AI assistance does not constitute independent validation of the analysis.
