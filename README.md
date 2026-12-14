[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001438-blue)](https://doi.org/10.82901/nemar.nm001438)

# Data from: Long-term unsupervised recalibration of cursor BCIs

## What this dataset is

This BIDS `ieeg` derivative dataset contains longitudinal closed-loop 2D cursor-control intracortical BCI recordings from participant `sub-T5` enrolled in the BrainGate2 pilot clinical trial (NCT00912041), released on Dryad alongside Wilson et al. (2026, *Nature Biomedical Engineering*, doi:10.1038/s41551-025-01536-z). Note that as documented in the upstream Dryad README, T11 personal-use data were withheld by the source authors due to potential PHI, so only participant `sub-T5` is present in the release.

## Source and license

- **Upstream source**: https://datadryad.org/dataset/doi:10.5061/dryad.1jwstqk6g (`doi:10.5061/dryad.1jwstqk6g`, version `4`)
- **License**: `CC0-1.0`
- **Companion publication**: Wilson, G., Stein, E., Kamdar, F., Avansino, D., Pun, T., et al. (2026). *Long-term unsupervised recalibration of cursor BCIs*. Nature Biomedical Engineering, doi:10.1038/s41551-025-01536-z (preprint: doi:10.1101/2023.02.03.527022).

## Converted vs. omitted upstream files

- **Converted**: All human neural recordings in `T5/raw_data/` — `83` `historical/` sessions (`ses-hist001`..`ses-hist083`, `50 Hz`), `20` `new/` sessions (`ses-new001`..`ses-new020`, `50 Hz`), and `97` `one_month_recal/` FittsTask blocks (`ses-recal*`, `10 Hz`) — were converted into `IEEE_FLOAT_32` BrainVision `ieeg` files (`acq-neural`, `192` Utah-array channels `UTAH001`-`UTAH192`), companion `acq-kin` BrainVision `MISC` cursor/target kinematics, and `*_events.tsv` trial/state annotations (`200` neural recordings across `104` sessions, **68.3834 unique neural hours**). The documented flipped-pedestal cable ordering on one historical session (`2017.08.04`) was corrected identically to the upstream `DataStruct` loader.
- **Omitted**: Synthetic BCI simulator sweeps (`simulator/`), recalibration hyperparameter sweep result `.npy`/`.pkl`/TensorFlow checkpoint artifacts (`T5/methods/`, `*.pkl`, `Decoders/*.mat`), and the outer `PRIT_paper_data.tar.gz` archive were omitted. Session calendar dates were replaced by sequential session identifiers (`ses-hist*`, `ses-new*`, `ses-recal*`) with `acq_time=n/a` in `scans.tsv`.

## Contents

- **Participants**: `1` (`sub-T5`; `age` and `sex` set to `n/a` in `participants.tsv` to protect clinical trial cohort privacy).
- **Sessions & recordings**: `104` sessions, `200` continuous BrainVision `ieeg` recordings totaling **68.3834 hours**.
- **Channels**: `192` `SEEG`-typed Utah-array binned threshold-crossing channels per recording (`50 Hz` for `historical`/`new` sessions, `10 Hz` for `one_month_recal` Fitts blocks).

## Ethics

> The trial is conducted under an Investigational Device Exemption provided by the US Food and Drug Administration (Caution—Investigational Device, Limited by Federal Law to Investigational Use) and is approved by the institutional review boards of Stanford University Medical Center (protocol 52060), Brown University (0809992560) and Mass General Brigham (2009P000505 and 2011P001036) and the Department of Veterans Affairs Providence Institutional Review Board (1633692).

Source: Wilson et al. (2026), *Nature Biomedical Engineering*, doi:10.1038/s41551-025-01536-z.
