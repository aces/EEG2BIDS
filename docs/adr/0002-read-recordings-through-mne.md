---
status: accepted
date: 2026-07-16
---

# Recordings are read through `mne.io.read_raw()`; supported formats are the tested ones

EEG2BIDS had an EDF-only reader (`EDF.py`, `edfrw`) and a separate, unmerged attempt at EEGLAB SET support (#132). We replaced both with MNE's generic `mne.io.read_raw()`, which picks the format-specific reader and resolves companion files such as `.fdt`. EEG2BIDS keeps no list of its own of MNE-readable extensions, and it keeps channel types that MNE resolves rather than overwriting them with its own inference.

Because `read_raw` accepts far more formats than we test, we separate *verified* formats (those with conversion fixtures and BIDS validation in the test suite, initially continuous EDF and EEGLAB SET) from formats that merely may work. Only verified formats are claimed as supported. Scope is continuous EEG and iEEG; other modalities are out of scope, and epoched data is covered by [ADR 0006](0006-reject-epoched-recordings.md).

Sources: [#134](https://github.com/aces/EEG2BIDS/issues/134), [#135](https://github.com/aces/EEG2BIDS/issues/135), [PR #173](https://github.com/aces/EEG2BIDS/pull/173). Supersedes [#84](https://github.com/aces/EEG2BIDS/issues/84), [#85](https://github.com/aces/EEG2BIDS/issues/85), [#128](https://github.com/aces/EEG2BIDS/issues/128) and others listed in #134.
