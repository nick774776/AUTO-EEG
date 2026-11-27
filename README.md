# EEG → Brain Health Score & Longitudinal Tracking

An n8n workflow that converts resting-state EEG recordings into
quantitative EEG features, calculates an interpretable **0--100 Brain
Health Score**, and tracks session-level changes over time using
**Google Sheets as a lightweight database**.

The workflow includes synthetic Muse-style demo data, EEG input
validation, epoch-based artefact rejection, Welch power spectral density
(PSD) estimation, biomarker extraction, weighted scoring, historical
comparison, and idempotent Google Sheets upserts.

![Workflow overview](Screenshot%202026-11-27%20232219.png)


> **Important:** This project produces a wellness/research-oriented
> indicator from resting EEG. It is **not a medical diagnostic tool**,
> does not diagnose or rule out any condition, and should not be used to
> make clinical decisions. The scoring thresholds and weights are
> implementation choices, not established clinical reference ranges.

------------------------------------------------------------------------

## Contents

-   [What the workflow does](#what-the-workflow-does)
-   [Workflow architecture](#workflow-architecture)
-   [Features](#features)
-   [EEG metrics and scoring model](#eeg-metrics-and-scoring-model)
-   [Requirements](#requirements)
-   [Quick start](#quick-start)
-   [Google Sheets database setup](#google-sheets-database-setup)
-   [Using real EEG recordings](#using-real-eeg-recordings)
-   [Input schema](#input-schema)
-   [Data processing details](#data-processing-details)
-   [Longitudinal tracking](#longitudinal-tracking)
-   [Output fields](#output-fields)
-   [Error handling and
    troubleshooting](#error-handling-and-troubleshooting)
-   [Limitations and responsible use](#limitations-and-responsible-use)
-   [Customization ideas](#customization-ideas)

------------------------------------------------------------------------

## What the workflow does

The workflow accepts multi-channel EEG data and processes each recording
as a session.

For every valid session, it:

1.  Normalises and validates the incoming EEG payload.
2.  Splits each channel into 2-second epochs.
3.  Rejects epochs that fail basic signal-quality checks.
4.  Estimates PSD using Welch's method.
5.  Extracts frequency-domain features, including theta/beta ratio, peak
    alpha frequency, relative high-beta power, relative alpha power, and
    frontal alpha asymmetry when a suitable channel pair is available.
6.  Combines available features into a weighted 0--100 score.
7.  Reads previously stored sessions from Google Sheets.
8.  Calculates baseline-relative, previous-session, and trend metrics.
9.  Appends or updates the session row in Google Sheets using
    `session_id` as the matching key.

The exported workflow is configured to run immediately with three
deterministic synthetic EEG sessions. No webhook or front end is
required for the demo.

## Workflow architecture

``` mermaid
flowchart LR
    A[Manual Trigger] --> B[Generate Synthetic EEG Sessions]
    B --> C[Normalise and Validate Input]
    C --> D{Input Valid?}
    D -- No --> E[Stop: Invalid Input]
    D -- Yes --> F[Quantify EEG and Compute Score]
    F --> G[Read Session History from Google Sheets]
    G --> H[Longitudinal Tracking]
    H --> I[Upsert Session Results to Google Sheets]

    J[Error Trigger] --> K[Format Error Alert]
```

### Main workflow nodes

  -----------------------------------------------------------------------
  Node                                Responsibility
  ----------------------------------- -----------------------------------
  **Manual - Run demo**               Starts the workflow manually.

  **Generate demo sessions (synthetic Creates three reproducible,
  EEG)**                              synthetic four-channel EEG
                                      sessions.

  **Normalise and validate input**    Parses supported payload formats,
                                      normalises units and channel names,
                                      and checks recording validity.

  **Input valid?**                    Routes valid data to EEG
                                      quantification and invalid data to
                                      the stop/error node.

  **Stop - invalid input**            Stops execution with the validation
                                      errors.

  **Quantify EEG and compute brain    Performs epoch QC, Welch PSD,
  health score**                      feature extraction, signal-quality
                                      estimation, and weighted scoring.

  **Sheets - Read session history**   Reads existing rows from the
                                      `sessions` worksheet.

  **Longitudinal tracking (baseline   Merges current and historical
  and trend)**                        sessions and calculates
                                      longitudinal metrics.

  **Sheets - Upsert session results** Appends new sessions or updates
                                      rows matched by `session_id`.

  **Error Trigger → Format error      Formats execution-failure
  alert**                             information, including the failed
                                      node and execution URL when
                                      available.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Features

-   **Ready-to-run demo:** generates three synthetic weekly EEG
    sessions.
-   **Multiple input formats:** accepts channel arrays, named channel
    objects, or CSV text.
-   **Device presets:** includes channel layouts for Muse Athena-style
    four-channel and Neurosity Crown-style eight-channel recordings.
-   **Signal-quality checks:** rejects high-amplitude and near-flat
    2-second epochs.
-   **Frequency-domain analysis:** calculates band power using Welch
    PSD.
-   **Composite score:** uses a transparent weighted model with a 0--100
    output.
-   **Confidence and flags:** reports signal-quality confidence and
    processing warnings.
-   **Longitudinal analysis:** calculates session number, baseline
    difference, previous-session difference, prior-session z-score,
    trend, and score slope.
-   **Google Sheets storage:** uses a spreadsheet as a simple
    session-history database.
-   **Idempotent upsert:** re-running a session updates the matching row
    rather than intentionally adding another row.

------------------------------------------------------------------------

## EEG metrics and scoring model

The current implementation uses the following frequency bands:

  Band            Frequency range
  ------------- -----------------
  Delta                   1--4 Hz
  Theta                   4--8 Hz
  Alpha                  8--13 Hz
  Beta                  13--30 Hz
  High beta             20--30 Hz
  Gamma                 30--45 Hz
  Total power            1--45 Hz

The score uses five components:

  ------------------------------------------------------------------------------------------------
  Component                                   Weight Implementation
  --------------------- ---------------------------- ---------------------------------------------
  Theta/beta ratio                               30% `100 × (4.5 − TBR) / 3.0`, clamped to 0--100
  (TBR)                                              

  Peak alpha frequency                           25% `100 × (PAF − 8) / 2.5`, clamped to 0--100
  (PAF)                                              

  Relative high-beta                             20% `100 × (0.22 − relative high-beta) / 0.16`,
  power                                              clamped to 0--100

  Relative alpha power                           15% `100 × (relative alpha − 0.08) / 0.22`,
                                                     clamped to 0--100

  Frontal alpha                                  10% `100 × (0.8 − abs(FAA)) / 0.65`, clamped to
  asymmetry (FAA)                                    0--100
  ------------------------------------------------------------------------------------------------

The final score is the weighted mean of the available component scores.
If FAA cannot be calculated because a suitable left/right frontal
channel pair is unavailable, the remaining weights are re-normalised.

### Score labels

       Score Label
  ---------- -----------------
     75--100 Optimal
    55--74.9 Typical
    35--54.9 Below typical
     0--34.9 Needs attention

These labels are software-defined categories. They should not be
interpreted as population norms or clinical classifications.

### Additional extracted metrics

-   Absolute and relative delta, theta, alpha, beta, high-beta, and
    gamma power.
-   Peak alpha frequency and the method used (`peak` or `cog`).
-   Frontal alpha asymmetry and the channel pair used, when available.
-   Per-channel clean epoch counts, theta/beta ratio, peak alpha
    frequency, and relative high-beta power.
-   Signal quality percentage, confidence category, and processing
    flags.

------------------------------------------------------------------------

## Requirements

-   An n8n instance that supports the workflow's Code, IF, Stop and
    Error, Error Trigger, and Google Sheets nodes.
-   A Google account.
-   A Google Sheets credential configured in n8n.
-   A Google spreadsheet with a worksheet named `sessions`.
-   For real-data processing: EEG recordings in one of the supported
    payload formats.

The workflow export uses placeholder spreadsheet IDs
(`YOUR_SPREADSHEET_ID`). Configure the actual spreadsheet in both Google
Sheets nodes before running.

------------------------------------------------------------------------

## Quick start

1.  Import the workflow JSON into your n8n instance.
2.  Open the **Google Sheets** nodes and configure your Google account
    credential.
3.  Create the spreadsheet and worksheet described in [Google Sheets
    database setup](#google-sheets-database-setup).
4.  Set the spreadsheet ID in both Google Sheets nodes.
5.  Confirm that both nodes point to the worksheet named `sessions`.
6.  Click **Execute workflow** using the manual trigger.
7.  Check the execution and confirm that the three demo sessions have
    been written to the sheet.
8.  Run the workflow again. The same session IDs should update their
    existing rows rather than create duplicates.

The demo generator creates three deterministic sessions (`S1`, `S2`, and
`S3`) for `demo-subject-01`, dated one week apart from 1 November 2026.
These are simulated signals, not recordings from a person or EEG device.

------------------------------------------------------------------------

## Google Sheets database setup

Create a Google spreadsheet and rename the first worksheet to:

``` text
sessions
```

Paste the following header row into cell `A1`:

``` csv
subject_id,session_id,timestamp,device,condition,brain_health_score,score_label,confidence,signal_quality_pct,theta_beta_ratio,peak_alpha_hz,high_beta_rel,alpha_rel,faa,session_number,baseline_score,delta_vs_baseline,delta_vs_previous,z_vs_prior,trend,slope_pts_per_week,flags,summary,recorded_at
```

Then:

-   Select the Google credential in **Sheets - Read session history**.
-   Select the same credential in **Sheets - Upsert session results**.
-   Set the spreadsheet ID (or select the spreadsheet) in both nodes.
-   Keep the worksheet name as `sessions`.
-   In the upsert node, retain `session_id` as the matching column.

The workflow maps its output fields to the matching column names. Avoid
changing the header names unless you also update the workflow's output
mapping.

------------------------------------------------------------------------

## Using real EEG recordings

To process real recordings, replace **Generate demo sessions (synthetic
EEG)** with a node or upstream workflow that emits the input structure
described below.

Possible upstream sources include:

-   Read Binary File followed by an extraction/parsing step.
-   A file or cloud-drive source.
-   Google Sheets or another structured data source.
-   An HTTP request or webhook that receives an EEG payload.

The workflow's overview note describes the intended body structure as:

``` json
{
  "body": {
    "subject_id": "subject-001",
    "session_id": "subject-001-session-001",
    "timestamp": "2026-11-01T09:00:00.000Z",
    "device": "muse_athena",
    "sampling_rate": 256,
    "units": "uV",
    "condition": "eyes_closed_rest",
    "data": {
      "TP9": [0.1, 0.2, 0.3],
      "AF7": [0.1, 0.2, 0.3],
      "AF8": [0.1, 0.2, 0.3],
      "TP10": [0.1, 0.2, 0.3]
    }
  }
}
```

The arrays above are illustrative only. Each channel must contain the
actual recording samples and all channels in a session must have the
same number of samples.

### Supported payload forms

The normalisation node accepts:

1.  **Named channel object**

    `data` is an object whose keys are channel names and whose values
    are arrays of samples.

2.  **Array of channel arrays**

    `data` is an array of arrays. Supply `channel_names` when the
    channel order cannot be inferred from a supported device preset.

3.  **CSV string**

    `csv` contains a delimited table. Header-based parsing excludes
    columns whose names look like timestamps, indices, markers,
    accelerometer, gyroscope, PPG, heart-rate, battery, or other non-EEG
    fields. You can provide `channel_names` or `channel_indices` to
    guide column selection.

Example array payload:

``` json
{
  "subject_id": "subject-001",
  "session_id": "session-001",
  "timestamp": "2026-11-01T09:00:00Z",
  "device": "muse_athena",
  "sampling_rate": 256,
  "units": "uV",
  "condition": "eyes_closed_rest",
  "channel_names": ["TP9", "AF7", "AF8", "TP10"],
  "data": [
    [0.1, 0.2, 0.3],
    [0.2, 0.1, 0.0],
    [0.1, 0.0, -0.1],
    [0.0, 0.1, 0.2]
  ]
}
```

### Input validation rules

The current normalisation code checks that:

-   Sampling rate is between **64 and 1000 Hz**.
-   At least one EEG channel is present.
-   No more than **16 channels** are supplied.
-   All channels have the same number of samples.
-   The recording contains at least **10 seconds** of data.
-   More than 5% non-numeric samples in a channel triggers a validation
    error.
-   The payload contains either `data` or `csv`.

The normaliser supports unit labels `V`, `mV`, and `uV`
(case-insensitive) and converts samples to microvolts for downstream
processing. Check the units supplied by your device/export carefully;
incorrect unit metadata can invalidate signal-quality checks and derived
metrics.

### Device presets

  ------------------------------------------------------------------------
  Device key                   Default sampling rate Expected channel
                                                     names
  --------------------- ---------------------------- ---------------------
  `muse_athena`                               256 Hz `TP9`, `AF7`, `AF8`,
                                                     `TP10`

  `neurosity_crown`                           256 Hz `CP3`, `C3`, `F5`,
                                                     `PO3`, `PO4`, `F6`,
                                                     `C4`, `CP4`
  ------------------------------------------------------------------------

These are parser defaults in this workflow. Confirm the actual montage,
channel order, reference, sampling rate, and exported units for the
recording being processed.

------------------------------------------------------------------------

## Data processing details

### 1. Epoching and artefact rejection

Each channel is divided into **2-second epochs** with 50% overlap.

An epoch is rejected when either condition is met:

-   Peak-to-peak amplitude is greater than **200 µV**.
-   The epoch's standard deviation is below **0.05 µV** (near-flat
    signal).

The code removes the mean and applies a linear detrend before
calculating the spectrum. The quality estimate is based on the
proportion of accepted epochs across the selected channels.

### 2. Welch PSD

The workflow applies a Hann window to each accepted 2-second epoch and
calculates its power spectrum using an FFT-based Welch implementation.
The spectra are averaged across accepted epochs and then across usable
selected channels to obtain a regional spectrum.

### 3. Feature extraction

Band power is integrated over the configured frequency ranges. Relative
power is calculated against total 1--45 Hz power.

Peak alpha frequency is estimated within the alpha range. The
implementation uses a parabolic peak estimate when the peak is
sufficiently prominent; otherwise, it falls back to a centre-of-gravity
estimate.

Frontal alpha asymmetry is calculated as:

``` text
FAA = ln(right alpha power) − ln(left alpha power)
```

The workflow searches for a matching left/right pair among AF, F, or FP
channel labels. If no frontal channels are recognised, it falls back to
using all channels for the regional PSD and adds a processing flag. This
fallback does not create a valid frontal alpha asymmetry pair.

### 4. Confidence and flags

Confidence is assigned from the signal-quality percentage:

      Signal quality Confidence
  ------------------ ------------
       80% or higher High
    50% to below 80% Medium
           Below 50% Low

Flags may include:

-   `no_frontal_channels_found_used_all_channels`
-   `low_signal_quality`
-   `possible_muscle_artefact`
-   `some_channels_fully_rejected`

These flags are processing indicators, not diagnoses.

------------------------------------------------------------------------

## Longitudinal tracking

The tracking node reads stored rows from Google Sheets and merges them
with the current scored sessions.

For each current session, it calculates:

  -----------------------------------------------------------------------
  Field                               Meaning
  ----------------------------------- -----------------------------------
  `session_number`                    Position of the session in
                                      chronological history for the
                                      subject.

  `baseline_score`                    Mean score of the first up to three
                                      sessions in the subject's merged
                                      history.

  `delta_vs_baseline`                 Current score minus the calculated
                                      baseline score.

  `delta_vs_previous`                 Current score minus the immediately
                                      preceding session score, when one
                                      exists.

  `z_vs_prior`                        Difference from the mean of prior
                                      session scores, expressed in
                                      prior-session standard deviations;
                                      calculated when at least three
                                      prior scores are available and
                                      their standard deviation is
                                      non-zero.

  `trend`                             `improving`, `declining`, `stable`,
                                      or `insufficient_data`.

  `slope_pts_per_week`                Linear-regression slope of score
                                      against elapsed weeks when at least
                                      three sessions are available.
  -----------------------------------------------------------------------

Trend classification uses the calculated slope:

-   Greater than **+1.5 points/week** → `improving`
-   Less than **−1.5 points/week** → `declining`
-   Otherwise → `stable`

With fewer than three sessions, the trend is `insufficient_data`.

### Idempotency

The Google Sheets upsert node matches records using `session_id`. The
tracking code also merges current and historical sessions by
`session_id` before calculating longitudinal metrics.

**Use a unique session ID for every recording.** Because the Google
Sheets matching key is `session_id` alone, IDs should be globally unique
across subjects (or the matching strategy should be changed to a
composite subject/session key) to prevent one subject's row from
matching another subject's session.

------------------------------------------------------------------------

## Output fields

The workflow writes one row per successfully scored session.

  Field                  Description
  ---------------------- --------------------------------------------------
  `subject_id`           Subject identifier.
  `session_id`           Unique recording/session identifier.
  `timestamp`            Recording timestamp in ISO format.
  `device`               Device identifier supplied in the input.
  `condition`            Recording condition supplied in the input.
  `brain_health_score`   Weighted composite score from 0 to 100.
  `score_label`          Software-defined score category.
  `confidence`           High, medium, or low signal-quality confidence.
  `signal_quality_pct`   Percentage of accepted epochs.
  `theta_beta_ratio`     Theta power divided by beta power.
  `peak_alpha_hz`        Estimated peak alpha frequency in Hz.
  `high_beta_rel`        Relative high-beta power.
  `alpha_rel`            Relative alpha power.
  `faa`                  Frontal alpha asymmetry, when available.
  `session_number`       Chronological session number.
  `baseline_score`       Mean of the first up to three scores in history.
  `delta_vs_baseline`    Score difference from baseline.
  `delta_vs_previous`    Score difference from the previous session.
  `z_vs_prior`           Prior-history z-score, when calculable.
  `trend`                Longitudinal trend classification.
  `slope_pts_per_week`   Estimated score change per week.
  `flags`                Pipe-separated processing flags.
  `summary`              Human-readable session summary.
  `recorded_at`          Time the output row was generated.

Sessions that fail validation are routed to the stop/error branch.
Sessions that fail during EEG quantification return an error status from
the scoring code and are not included among successfully scored
sessions.

------------------------------------------------------------------------

## Error handling and troubleshooting

  -----------------------------------------------------------------------
  Issue                               What to check
  ----------------------------------- -----------------------------------
  `Invalid EEG input`                 Review the validation message,
                                      payload structure, sampling rate,
                                      channel lengths, and units.

  `No EEG payload`                    Supply `data` as an object/array or
                                      provide a `csv` string.

  Recording too short                 Provide at least 10 seconds of
                                      samples per channel.

  Different channel lengths           Ensure all channel arrays have
                                      equal sample counts.

  All epochs rejected                 Check electrode contact, signal
                                      amplitude, flat channels, and
                                      whether the supplied units are
                                      correct.

  Google Sheets node error            Recheck the Google credential,
                                      spreadsheet ID, worksheet name, and
                                      access permissions.

  Rows are duplicated or overwritten  Check that `session_id` is unique
  unexpectedly                        and that the upsert node matches on
                                      the intended key.

  No longitudinal trend               At least three chronological
                                      sessions are required for the
                                      slope-based trend.

  FAA is blank                        Confirm that a matching left/right
                                      AF, F, or FP channel pair is
                                      available and usable.
  -----------------------------------------------------------------------

The **Error Trigger → Format error alert** branch formats the workflow
name, last executed node, error message, execution URL, and timestamp.
The current branch formats an alert payload; connect it to an email,
messaging, or monitoring node if you want notifications to be delivered.

------------------------------------------------------------------------

## Limitations and responsible use

-   The demo data are synthetic and must not be presented as real
    participant measurements.
-   The 0--100 score is a custom weighted composite. Its weights,
    cut-offs, and labels are not established clinical norms.
-   EEG features are affected by age, recording condition, vigilance,
    medication, device hardware, reference montage, electrode contact,
    preprocessing, and other factors.
-   Basic amplitude and flat-line rejection does not replace a validated
    EEG artefact-removal pipeline. Eye movement, muscle activity, line
    noise, movement, and other artefacts may remain.
-   The implementation uses a selected frontal/regional channel set;
    results from different montages or devices may not be directly
    comparable.
-   Relative power, TBR, PAF, and FAA should be interpreted in the
    context of the recording protocol and relevant scientific evidence.
-   The workflow does not currently perform clinical-grade calibration,
    age-adjusted normative comparison, or external validation of the
    composite score.
-   Protect subject identifiers and EEG data. Apply appropriate consent,
    access control, retention, and data-protection practices before
    using real participant data.

**Do not use this score to diagnose, screen, treat, or make decisions
about a person's health.** Any research or clinical application requires
appropriate validation, governance, and expert oversight.

------------------------------------------------------------------------

## Customization ideas

Potential next steps for extending the workflow:

-   Add a webhook/API ingestion endpoint for live or uploaded EEG
    sessions.
-   Add file parsing for the exact export formats produced by supported
    EEG devices.
-   Add configurable channel selection, referencing, filtering, and
    artefact-removal methods.
-   Store raw recordings and derived outputs separately, with access
    controls.
-   Add participant-level dashboards for score and biomarker
    trajectories.
-   Add configurable baseline definitions and minimum data-quality
    thresholds.
-   Add notification delivery to email or messaging platforms.
-   Validate the scoring model against an appropriate reference dataset
    before making interpretive claims.

------------------------------------------------------------------------

## Project status

This repository documentation describes the supplied n8n workflow
export. The workflow is configured with a manual synthetic-data demo and
Google Sheets persistence. Real-data ingestion requires replacing the
demo generator and configuring the spreadsheet credentials and ID.

## License

Add a license file before distributing or reusing this project. Until a
license is specified, no open-source license is granted by this README.
