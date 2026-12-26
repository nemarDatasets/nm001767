[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001767-blue)](https://doi.org/10.82901/nemar.nm001767)

# Visual imagery and perception share neural representations in the alpha frequency band

Raw EEG from 8 of the study’s 38 participants who viewed images of 12 objects (perception) and imagined the same objects after hearing their German names (imagery), in two sessions on different days. The 16 sessions comprise 33 continuous recordings totaling 20.79 hours.

## Source

Upstream repository: OSF, record ykp9w, https://osf.io/ykp9w/, DOI 10.17605/OSF.IO/YKP9W, CC-BY 4.0, accessed 2026-12-26. Associated paper: Xie, Kaiser and Cichy (2020), Current Biology 30(13), 2621-2627, https://doi.org/10.1016/j.cub.2020.04.074.

## What was converted

This release contains the recordings from the first 8 of 38 participant archives in RawData, in numerical order. These are the complete set of recordings present in the original partial deposit. The other 30 archives are excluded. The upstream PreprocData folder (epoched MATLAB arrays with bad-channel flags) was not converted. The auditory task described in the paper is excluded.

Binary signal files are unchanged. Header and marker files were renamed to BIDS names; header comment blocks (amplifier settings report, impedances) and marker recording timestamps were removed. The upstream deposit gives no per-participant demographics. For the full cohort, the paper reports 38 participants (30 female), mean age 24.1 years (SD 4.99).

## Acquisition

Brain Products actiCHamp, EASYCAP 10-10 layout, 63 stored EEG channels, 1000 Hz, online reference Fz. The paper describes a 64-electrode setup. Fz is the reference and has no separate signal channel in the files. The sidecars distinguish the hardware band (DC to 280 Hz) from the recorder software settings (5.30516 s low-cutoff time constant and 100 Hz high cutoff). The paper states that the data were filtered online between 0.3 and 100 Hz. Power line frequency is 50 Hz.

## Tasks

- task-perception: each object image shown for 500 ms; participants pressed a button and blinked when a paper-clip catch image appeared.
- task-imagery: a spoken German word cued visual imagery of the object for 2500 ms, followed by a response screen for high or low vividness. Response positions were counterbalanced.

## Directory layout

sub-XX/ses-YY/eeg/ holds BrainVision files (vhdr, vmrk, eeg), events.tsv, channels.tsv and eeg.json per task. A run label appears where a session task has more than one upstream recording. ses-01 and ses-02 are the two upstream session folders. derivatives/neuralreport/ holds a light-tier automated QC report.

## Events

Trigger codes documented in the upstream readme: 11 apple, 12 carrot, 13 rose, 21 butterfly, 22 chicken, 23 sheep, 31 car, 32 chair, 33 violin, 41 ear, 42 eye, 43 hand. The `value` column keeps the code and `trial_type` gives the object.

Codes 88, 91 and 92 also occur and are not defined in the deposit. They are labelled marker_88, marker_91 and marker_92. Trial counts vary by recording. One session has two imagery recordings, distinguished by run labels. The catch image has no documented code, and the mapping of 91 and 92 to vividness responses is not established.

Marker counts in this subset: apple 1288, butterfly 1290, car 1285, carrot 1286, chair 1287, chicken 1291, ear 1288, eye 1289, hand 1288, marker_88 9669, marker_91 3757, marker_92 3859, rose 1282, sheep 1286, violin 1291.

## Ethics

The associated paper ([STAR Methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC7342016/)) states: "All procedures were approved by the ethical committee of the Freie Universität Berlin and conducted in accordance with the Declaration of Helsinki." It also states that participants gave written informed consent.

## License

CC-BY 4.0, as on the OSF record. See the LICENSE file.
