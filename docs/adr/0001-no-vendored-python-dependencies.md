---
status: accepted
date: 2026-07-16
---

# Python dependencies come from PyPI through uv, not vendored copies

The repository carried full copies of MNE 1.0.3, MNE-BIDS 0.10 and bids-validator 1.9.3 under `python/libs/` alongside a `requirements.txt` that installed the same packages, so it was unclear which copy ran. We removed the copies and made `pyproject.toml` and `uv.lock` the only dependency source, upgrading to current releases rather than keeping old pins. Before deleting them we compared each copy byte for byte against its PyPI wheel: none had local modifications, so nothing needed porting. First-party modules were kept but not carried forward unchanged: each was to be checked against current MNE and MNE-BIDS and reduced where upstream already does the job. That is how the custom EDF reader went (see [ADR 0002](0002-read-recordings-through-mne.md)).

Consequences: upstream API changes can break first-party code during upgrades. #135 accepted this explicitly, and tests rather than pins protect behaviour.

Sources: [#138](https://github.com/aces/EEG2BIDS/issues/138), [#135](https://github.com/aces/EEG2BIDS/issues/135), [PR #139](https://github.com/aces/EEG2BIDS/pull/139), [PR #144](https://github.com/aces/EEG2BIDS/pull/144).
