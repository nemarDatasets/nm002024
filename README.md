[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002024-blue)](https://doi.org/10.82901/nemar.nm002024)

# cap32 — 32-channel dry-electrode motor imagery EEG

This raw BIDS dataset contains all five continuous EEG recordings from one participant in the cap32 motor imagery study. The 32 dry electrodes were sampled at 250 Hz. The five runs contain 286,704 samples per channel, or 1,146.816 seconds (0.31856 hours). Durations count every sample, including the last one.

## Source

Twu (2026), [cap32 — 32-channel dry-electrode motor imagery EEG](https://huggingface.co/datasets/Twu31/cap32-mi-eeg), revision [663cd808cd945f7646ad33cf165436b6c847b62e](https://huggingface.co/datasets/Twu31/cap32-mi-eeg/tree/663cd808cd945f7646ad33cf165436b6c847b62e). The [dataset card, section 8](https://huggingface.co/datasets/Twu31/cap32-mi-eeg/blob/663cd808cd945f7646ad33cf165436b6c847b62e/README.md) licenses the recordings under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please link to the [author’s project and analysis reports](https://github.com/twu3202/EEG_MI) when using the data.

## Conversion scope

Each session under `data/mi/` appears once in BrainVision format. The NPZ and FIF representations describe the same five recordings. The conversion retains the original 250 Hz sampling rate and on-board floating reference without additional filtering. The dataset card identifies the amplifier chip as the Texas Instruments ADS1299. The manufacturer fields refer to that component. The signals are in µV and the acquisition times in `scans.tsv` are `n/a`.

The five off-head calibrator recordings are excluded. Native archives, FIF copies, source logs, software and reports remain upstream. The NPZ files for runs 03–05 contain the sample-level interpolation flags and trial tables.

## Recordings

Run numbers follow the order of the sessions in section 5 of the dataset card. Each run has a BrainVision header, marker file and signal file, an EEG sidecar and a channel table. The two brief recordings labelled `unlabelled` have no documented task or trial events.

| Run | BIDS task | Condition | Duration (s) | Onset markers |
| --- | --- | --- | ---: | ---: |
| 01 | `unlabelled` | Undocumented | 0.768 | 0 |
| 02 | `unlabelled` | Undocumented | 31.028 | 0 |
| 03 | `motorimagery` | Left or right hand imagery | 269.836 | 30 |
| 04 | `handsrest` | Both hands imagery or rest | 170.080 | 19 |
| 05 | `handsfeetmath` | Both hands imagery, both feet imagery or serial subtraction by seven | 675.104 | 75 |

## Trial timing and condition counts

The protocol in section 3 of the dataset card specifies 1.5 seconds of fixation, a 1.5-second cue, a four-second task period and two seconds of rest. For movement cues the participant imagined the sensation of moving. The nine rest markers in run 04 label cued rest trials, distinct from the two-second rest at the end of every trial.

The 124 markers comprise 15 left and 15 right trials in run 03, 10 hands and 9 rest trials in run 04, and 25 each of hands, feet and math in run 05. Each zero-duration marker indicates task onset. The `sample` column counts from zero in the BIDS tables, while BrainVision marker positions count from one.

The four seconds in the protocol are nominal. The event tables give the zero-based cue onset (`cue_sample`), task onset (`sample`) and first sample after the task (`task_end_sample`). These correspond to `trial_cue_onset`, `trial_onset` and `trial_end` in the source NPZ files. To recover the task duration in seconds, divide `task_end_sample - sample` by 250. The recorded durations range from 3.856 to 4.064 seconds in run 03 and from 3.840 to 4.136 seconds in run 04. All 75 tasks in run 05 last exactly four seconds.

## Interpolated samples in run 04

The receiver filled three gaps by linear interpolation. The source NPZ `gap` array marks samples 18800–18828, 33440–33479 and 37640–37654 (zero-based, both endpoints included). These 84 samples are estimates.

The run 04 events table counts flagged samples in the four seconds starting at each task onset. To exclude task periods containing interpolated data, select rows with `interpolated_samples` equal to zero. The ninth and seventeenth task periods contain 29 and 15 flagged samples, respectively. The counts are the same when using the recorded task boundaries. The other 40 fall between task periods. For longer epochs, check the full sample ranges above.

## Known limitations reported upstream

- Run 01 is under one second long.
- In run 03, a countdown digit changed during imagery. The author advises against using this run to evaluate motor imagery decoding.
- The receiver stalled during run 04. Only 19 of 50 logged trials carry signal and only those are marked. The source reports 0.308 % frame loss for this run.
- Run 03 and run 05 recordings have a small frame loss (0.108 % and 0.045 %).
- F7 is an intermittent open circuit and is marked bad in runs 02–05. FC1, O2 and OZ are also bad in run 02.
- The single participant had no prior motor imagery training.
- Channels can reach the amplifier full scale (±187500 µV).

Electrode coordinates are standard 10-20 template positions, not digitised. The `value` column of the events files holds the upstream task code (rest 1, left 2, right 3, feet 4, hands 6, math 10).

## Ethics statement

The author was the sole participant and describes consent to share the recordings in section 8 of the dataset card.

> Recordings are from a single consenting adult subject (the author), released deliberately.
> No clinical or identifying information is included.

The only participant is the author, who states consent to share the recordings. The source names no ethics committee. No committee approval is claimed here, because this is a self-recording by the author.

## Participants

There is exactly one participant, `sub-01`. Exact age, sex, handedness, weight, and height are unavailable in the session inventory and are recorded as `n/a`.

## Derivatives

`derivatives/neuralreport/` contains a NeuralReport quality-control derivative for all five recordings. It reports 1 subject, 5/5 recordings loaded, 250.0 Hz, 32 channels per recording, and a passed light QC status. The derivative is metadata/timeline QC and does not replace the raw recordings.


## Author Attribution

The upstream Hugging Face dataset is published under handle `Twu31` (`https://huggingface.co/datasets/Twu31/cap32-mi-eeg`), whose linked GitHub profile (`https://github.com/twu3202`) identifies the author as **Tianyao Wu**.
