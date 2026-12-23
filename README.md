# cap32 — 32-channel dry-electrode motor imagery EEG

## Dataset summary

This raw BIDS EEG dataset is a conversion of the Hugging Face dataset [Twu31/cap32-mi-eeg](https://huggingface.co/datasets/Twu31/cap32-mi-eeg), source revision `663cd808cd945f7646ad33cf165436b6c847b62e`. It contains exactly one subject (`sub-01`) and five continuous BrainVision EEG recordings. BIDS session entities are not used; the recordings are represented by their task and run entities. The total recording duration is 1,146.796 seconds (0.3186 hours). All recordings contain exactly 32 EEG channels sampled at exactly 250 Hz.

The dataset is licensed CC BY 4.0. The upstream code, analysis, and reports are at <https://github.com/twu3202/EEG_MI>.

## Recordings

| BIDS recording | Task | Duration (s) | Channels | Sampling rate (Hz) |
| --- | --- | ---: | ---: | ---: |
| `sub-01/eeg/sub-01_task-unlabelled_run-01_eeg.vhdr` | not documented | 0.764 | 32 | 250 |
| `sub-01/eeg/sub-01_task-unlabelled_run-02_eeg.vhdr` | not documented | 31.024 | 32 | 250 |
| `sub-01/eeg/sub-01_task-motorimagery_run-03_eeg.vhdr` | left/right hand imagery | 269.832 | 32 | 250 |
| `sub-01/eeg/sub-01_task-handsrest_run-04_eeg.vhdr` | hands imagery vs rest | 170.076 | 32 | 250 |
| `sub-01/eeg/sub-01_task-handsfeetmath_run-05_eeg.vhdr` | hands/feet imagery, math | 675.100 | 32 | 250 |

Runs 03, 04 and 05 include event files; each event marks the onset of a 4 s imagery period. All five recordings have matching `.vhdr`, `.vmrk`, `.eeg`, sidecar `.json`, and `_channels.tsv` files. The source uses a 32-channel dry-electrode cap (TI ADS1299); the converted signal is continuous BrainVision EEG in µV with no acquisition time recorded (`n/a`).

## Source

Hugging Face dataset https://huggingface.co/datasets/Twu31/cap32-mi-eeg at revision `663cd808cd945f7646ad33cf165436b6c847b62e`, CC BY 4.0, by Twu. The five continuous recordings in `data/mi/` are converted with sample values unchanged (no filtering or re-referencing). Interpolated-sample flags, cue onsets and trial end times from the upstream files, and the amplifier calibration recordings, are not included.

## Known limitations reported upstream

- Runs 01 and 02 have no documented paradigm and no trials; run 01 is under one second long.
- Run 03: a countdown digit changed during imagery, so this run is not usable to evaluate motor imagery decoding.
- Run 04: the receiver stalled; only 19 of 50 logged trials carry signal and only those are marked. 84 samples are linearly interpolated.
- Run 03 and run 05 recordings have a small frame loss (0.108 % and 0.045 %).
- F7 is an intermittent open circuit; FC1, O2 and OZ are also bad in run 02.
- The single participant had no prior motor imagery training.
- Channels can reach the amplifier full scale (±187500 µV).

Electrode coordinates are standard 10-20 template positions, not digitised. The `value` column of the events files holds the upstream task code (rest 1, left 2, right 3, feet 4, hands 6, math 10).

## Ethics

The upstream data card states: "Recordings are from a single consenting adult subject (the author), released deliberately. No clinical or identifying information is included." No ethics committee approval is stated, so `EthicsApprovals` is omitted.

## Participants

There is exactly one participant, `sub-01`. Age, sex, handedness, weight, and height are not available and are recorded as `n/a`.

## Derivatives

`derivatives/neuralreport/` contains a NeuralReport quality-control derivative for all five recordings. It reports 1 subject, 5/5 recordings loaded, 250.0 Hz, 32 channels per recording, and a passed light QC status. The derivative is metadata/timeline QC and does not replace the raw recordings.

## Directory layout

```text
.
├── .bidsignore
├── .gitattributes
├── .gitignore
├── CHANGES
├── LICENSE
├── README.md
├── dataset_description.json
├── .nemar/
│   └── metadata.json
├── derivatives/
│   └── neuralreport/
│       ├── README.md
│       ├── dataset_description.json
│       ├── report.html
│       └── summary.json
├── participants.json
├── participants.tsv
└── sub-01/
    ├── eeg/
    │   ├── sub-01_space-CapTrak_coordsystem.json
    │   ├── sub-01_space-CapTrak_electrodes.json
    │   ├── sub-01_space-CapTrak_electrodes.tsv
    │   ├── sub-01_task-unlabelled_run-01_channels.tsv
    │   ├── sub-01_task-unlabelled_run-01_eeg.eeg
    │   ├── sub-01_task-unlabelled_run-01_eeg.json
    │   ├── sub-01_task-unlabelled_run-01_eeg.vhdr
    │   ├── sub-01_task-unlabelled_run-01_eeg.vmrk
    │   ├── sub-01_task-unlabelled_run-02_channels.tsv
    │   ├── sub-01_task-unlabelled_run-02_eeg.eeg
    │   ├── sub-01_task-unlabelled_run-02_eeg.json
    │   ├── sub-01_task-unlabelled_run-02_eeg.vhdr
    │   ├── sub-01_task-unlabelled_run-02_eeg.vmrk
    │   ├── sub-01_task-motorimagery_run-03_channels.tsv
    │   ├── sub-01_task-motorimagery_run-03_eeg.eeg
    │   ├── sub-01_task-motorimagery_run-03_eeg.json
    │   ├── sub-01_task-motorimagery_run-03_eeg.vhdr
    │   ├── sub-01_task-motorimagery_run-03_eeg.vmrk
    │   ├── sub-01_task-motorimagery_run-03_events.json
    │   ├── sub-01_task-motorimagery_run-03_events.tsv
    │   ├── sub-01_task-handsfeetmath_run-05_channels.tsv
    │   ├── sub-01_task-handsfeetmath_run-05_eeg.eeg
    │   ├── sub-01_task-handsfeetmath_run-05_eeg.json
    │   ├── sub-01_task-handsfeetmath_run-05_eeg.vhdr
    │   ├── sub-01_task-handsfeetmath_run-05_eeg.vmrk
    │   ├── sub-01_task-handsfeetmath_run-05_events.json
    │   ├── sub-01_task-handsfeetmath_run-05_events.tsv
    │   ├── sub-01_task-handsrest_run-04_channels.tsv
    │   ├── sub-01_task-handsrest_run-04_eeg.eeg
    │   ├── sub-01_task-handsrest_run-04_eeg.json
    │   ├── sub-01_task-handsrest_run-04_eeg.vhdr
    │   ├── sub-01_task-handsrest_run-04_eeg.vmrk
    │   ├── sub-01_task-handsrest_run-04_events.json
    │   └── sub-01_task-handsrest_run-04_events.tsv
    └── sub-01_scans.tsv
```

## References

- Upstream dataset: <https://huggingface.co/datasets/Twu31/cap32-mi-eeg>
- Upstream repository: <https://github.com/twu3202/EEG_MI>
- License: <https://creativecommons.org/licenses/by/4.0/>
