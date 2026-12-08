# Data Sources and Processing

## Dataset

This project uses the REFIT Electrical Load Measurements dataset.

Official documentation:
https://pure.strath.ac.uk/ws/portalfiles/portal/62090183/CLEAN_READ_ME_081116.txt

Raw archive:
https://pure.strath.ac.uk/ws/portalfiles/portal/62090177/REFIT_RAW_081116.7z

Official cleaned archive:
https://pure.strath.ac.uk/ws/portalfiles/portal/62090184/CLEAN_REFIT_081116.7z

Consult the source documentation for attribution and reuse terms.

## Required files

Download the archives into `data/archives/` and extract these files:

| Destination | Files |
|---|---|
| `data/raw/` | `RAW_House1_Part1.csv`, `RAW_House1_Part2.csv` |
| `data/cleaned/` | `CLEAN_House1.csv`, `CLEAN_House2.csv`, `CLEAN_House6.csv`, `CLEAN_House9.csv` |

Extraction may create nested folders. The notebooks expect the CSV files directly in the destinations above.

The Colab project root is:

`/content/drive/MyDrive/flock-energy-assignment`

Large source archives and CSV files are not intended to be committed to GitHub.

## Two separate processing paths

Notebook 1 independently processes raw House 1 data to demonstrate data auditing and cleaning.

Notebooks 2 and 3 use the official cleaned files for four households. They do not use Notebook 1's processed House 1 file as their modelling input.

These paths have different cleaning and timestamp conventions and should not be treated as interchangeable.

## Notebook 1: raw House 1 processing

The two raw files contain 8,518,763 rows in total.

The workflow:

1. Audits timestamp parsing, ordering, duplicates, overlap, missing readings, and power ranges.
2. Interprets displayed timestamps using Europe/London as a working convention and converts resolved timestamps to UTC.
3. Excludes 2,185 rows with unresolved ambiguous or nonexistent local timestamps.
4. Uses Part 1 before the first resolved Part 2 timestamp and Part 2 thereafter.
5. Masks negative aggregate readings and appliance readings outside 0–4,000 W.
6. Combines duplicate timestamps using mean power after invalid values are masked.
7. Resamples to one-minute sample means while retaining observation counts.
8. Fills only isolated empty minute bins bounded by observed bins, using the preceding value. Longer gaps remain missing.

Unusual aggregate peaks are not automatically removed solely because they are large.

The resulting grid contains 920,031 minutes. The processed file has 40 columns: power, observation counts, imputation flags, and missingness flags for ten channels.

Important outputs in `data/processed/`:

- `house1_1min_before_imputation.parquet`
- `house1_1min_processed.parquet`
- `house1_selected_raw_1min_before_cleaning.parquet`

The before-imputation file already includes value cleaning; it is not an untouched raw-data copy.

## Timestamp limitations

Initial raw-versus-cleaned timestamp agreement did not hold uniformly across the full recording period.

Monthly comparisons identified periods where shifting the converted raw series by one hour substantially improved agreement with the official cleaned series. The origin of this discrepancy was not established.

No month-specific shifts were fitted to force agreement.

For the official cleaned files, Unix timestamps are interpreted as UTC and checked against the Time column. Plots showing local time convert that index to Europe/London. Agreement between the two supplied columns does not independently establish the correctness of their physical clock convention.

Precise hour-of-day interpretations therefore remain qualified.

## Washing-machine channels

| House | Channel | Modelling role |
|---|---|---|
| 1 | Appliance5 | Training |
| 2 | Appliance2 | Training |
| 6 | Appliance2 | Validation |
| 9 | Appliance3 | Test |

The common analysis period is:

- Start: `2014-06-01 00:00:00+00:00`
- End, excluded: `2014-12-01 00:00:00+00:00`

Each household has a grid of 263,520 minutes.

## Notebook 2: official cleaned data

Each file is processed separately. Aggregate and washing-machine power are averaged within each minute, with sample counts and Issues flags retained.

A minute passes the initial quality screen when:

- Both channels contain at least three valid readings.
- Both minute-level power values are available.
- Mean aggregate power is positive.

This is a practical coverage screen, not proof that the entire minute was observed. No additional gap filling is applied.

Official cleaning can replace missing readings with zeros. An appliance-specific outage can therefore resemble genuine inactivity.

The official Issues flag indicates that the sum of monitored appliance readings exceeds aggregate power. It is not a general outage indicator.

Issues flags are retained in the main analysis and examined through sensitivity checks. Removing them disproportionately affects detected appliance activity.

## Descriptive event detection

Candidate washing-machine events are derived from measured appliance power using:

- Active threshold: 20 W.
- Maximum internal inactive pause: 5 minutes.
- Minimum event duration: 10 minutes.
- Minimum active minutes: 5.

Unknown intervals are not bridged. Events affected by unavailable boundary context are excluded from the retained-event summaries.

Threshold and pause sensitivity are examined using the training households. These events are descriptive rule-based estimates, not independently verified cycle labels.

The regression model uses measured washing-machine power as its target, rather than these event labels.

## Notebook 3: feature eligibility and evaluation

Predictors use only current and historical aggregate power.

A complete valid 31-minute aggregate history is required for the 20 features. Target availability and the initial quality screen are also required for scoring.

| House | Eligible minutes |
|---|---:|
| 1 | 247,228 |
| 2 | 246,534 |
| 6 | 235,733 |
| 9 | 249,060 |

Quality flags and washing-machine readings are not predictor features.

Model selection uses House 6. House 9 predictive results are evaluated after model selection, without further tuning. House 9 had previously been included in descriptive exploration.

Energy is calculated from one-minute mean power as:

`energy_kWh = sum(power_W) / 60000`

Reported model energy totals cover the same eligible minutes for predictions and measurements. They do not represent complete-period consumption.

## Generated data and configuration

Notebook 2 saves:

- `data/processed/official_house_{house}_1min.parquet`
- `data/processed/analysis_house_{house}_1min.parquet`
- `analysis_config.json`

Notebook 3 uses these analysis files and configuration. It saves predictions, evaluation tables, model settings, and the fitted model under `outputs/modelling/`.

Regenerate these artifacts by running the notebooks in order. Preserve missing intervals and quality indicators rather than replacing excluded observations with zero.
