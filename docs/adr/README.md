# Architecture decision records

Decisions for EEG2BIDS are made and discussed in [GitHub Issues](https://github.com/aces/EEG2BIDS/issues). These ADRs are short summaries of the decisions that are hard to reverse or would surprise a new reader. Each one links to the issues and pull requests that hold the full discussion.

ADRs 0001 to 0008 were written in December 2026 from the July to November 2026 issue history. Their dates are the dates the decisions were made.

| ADR | Decision |
|---|---|
| [0001](0001-no-vendored-python-dependencies.md) | Python dependencies come from PyPI through uv, not vendored copies |
| [0002](0002-read-recordings-through-mne.md) | Recordings are read through `mne.io.read_raw()`; supported formats are the tested ones |
| [0003](0003-electron-process-and-security-model.md) | Sandboxed renderer, narrow preload API, Electron-owned backend, safeStorage |
| [0004](0004-events-replace-annotations.md) | BIDS annotation files are removed in favour of events |
| [0005](0005-anonymization-through-mne-bids.md) | Anonymization is delegated to MNE-BIDS, with an extra EDF header scrub |
| [0006](0006-reject-epoched-recordings.md) | Epoched recordings are rejected rather than converted |
| [0007](0007-release-the-tested-artifact.md) | Releases promote the tested release candidate without rebuilding |
| [0008](0008-batch-import-never-guesses.md) | Batch import prefills only canonical BIDS entities and never guesses |
