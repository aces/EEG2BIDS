---
status: accepted
date: 2026-07-31
---

# Epoched recordings are rejected rather than converted

MNE can read epoched recordings, but MNE-BIDS has no `write_epochs_bids()`, and BIDS EEG/iEEG data needs a continuous recording timeline. Converting epochs would mean building a synthetic continuous recording, and with it a lossy policy for gaps, overlaps, pre-stimulus time, rejected epochs, baseline correction and event timing. That is a scientific-semantics decision, not something a reader fallback can settle. EEG2BIDS therefore rejects epoched input with a clear continuous-only error that keeps MNE's underlying message. Regression tests cover this in `tests/test_reader_errors.py`.

Support is deferred until there is a concrete use case, an owner and a real de-identified fixture ([#207](https://github.com/aces/EEG2BIDS/issues/207)).

Sources: [#171](https://github.com/aces/EEG2BIDS/issues/171), [#207](https://github.com/aces/EEG2BIDS/issues/207), [#134](https://github.com/aces/EEG2BIDS/issues/134).
