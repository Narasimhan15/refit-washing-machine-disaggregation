# Recommendation: Test Washing-Machine Load Shifting in a Metered Pilot

## Decision

Run a small, opt-in pilot to investigate whether households can move washing-machine use away from a predefined peak period. Use verified appliance measurements to evaluate the pilot. The current disaggregation model should remain an experimental tool, not the basis for billing, automated appliance control, or customer alerts.

## Evidence and opportunity

Across four REFIT households, the analysis retained 377 candidate events. Median event energy ranged from 0.226 to 0.588 kWh, while median duration ranged from 33 to 130 minutes. Usage timing and frequency differed across households.

These differences motivate testing household-specific scheduling suggestions. However, the observations do not establish willingness to shift, achievable peak reduction, or financial savings. Not every detected event is a verified complete cycle, and descriptive timing is subject to the dataset's timestamp uncertainty.

The model offers limited support for automatic attribution. On the test household, it reduced RMSE by approximately 7.3% relative to always predicting zero, but activity precision was only 16.5% and predicted energy was 20.1% too high. False positives make confident appliance-specific messages inappropriate at this stage.

## Proposed pilot and measurement plan

Recruit consenting households with compatible, appropriately rated appliance-level meters and aggregate meters. Verify clock alignment, missing-data handling, and appliance mapping before collecting a baseline period.

Define the peak window, eligible participants, primary outcome, and analysis plan before intervention. Use baseline variability to determine the required sample size.

Randomly assign households to a suggestion group or a control group. Offer the suggestion group a convenient alternative time, subject to their stated availability and appliance safety instructions. Keep the household in control.

The primary outcome is the difference between groups in the change in measured washing-machine kWh within the predefined peak window, relative to baseline. Analyze households according to their assigned group and report uncertainty at the household level.

Secondary outcomes include:

- Whole-home peak-window demand and energy.
- Energy moved into adjacent periods, including possible new peaks.
- Total washing-machine energy, to distinguish shifting from reduced use.
- Participation, accepted suggestions, completed shifts, and reported inconvenience.
- Measurement coverage and missing-data differences between groups.

Apply actual participant tariffs to measured consumption only when estimating bill effects. Moving energy in time does not necessarily reduce total energy or bills. Do not claim emissions benefits without suitable time-specific evidence.

## UK-to-India and meter-resolution limits

The four UK households cannot establish performance in India. Appliance designs, water-heating arrangements, household routines, and background loads may differ. Validate the opportunity and prediction quality using local measurements before transfer.

This model uses one-minute readings and features defined over minutes. Fifteen- or thirty-minute readings average away short changes and can mix several appliances within one interval. The existing model cannot be applied unchanged.

A separate experiment should aggregate both inputs and targets to the intended resolution, rebuild features using elapsed time, and compare against simple baselines on households excluded from development. Coarser data may support interval-energy analysis even when cycle timing is poorly resolved; that capability must be measured.

## Success criteria and next decision

Before launch, agree on a minimum worthwhile peak-window reduction, acceptable inconvenience, and required measurement coverage. Continue only if the pilot demonstrates a useful benefit with reported uncertainty and no unacceptable rebound peak or participant burden.

Develop disaggregation further only under a new evaluation protocol. Changes informed by the examined House 9 errors require fresh held-out evidence before making stronger performance claims.
