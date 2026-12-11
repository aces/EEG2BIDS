---
status: accepted
date: 2026-07-21
---

# BIDS annotation files are removed in favour of events

EEG2BIDS accepted `_annotations.tsv` and `_annotations.json`, copied them into output, and hid them from the validator through `.bidsignore`. These files are not part of the BIDS standard. The BIDS community settled on representing such markers in `*_events.tsv`, with extra columns described in `*_events.json` ([bids-specification#959](https://github.com/bids-standard/bids-specification/issues/959)). We removed annotation files as an input and output concept with no compatibility shim. Markers embedded in recordings, and any optional external events file, are written as events, and extra information is kept as additional columns.

"Annotation" may still appear where it is an input library's own term, such as `mne.Annotations`, but never as a BIDS output artifact.

Sources: [#184](https://github.com/aces/EEG2BIDS/issues/184), [PR #187](https://github.com/aces/EEG2BIDS/pull/187), revisiting [#123](https://github.com/aces/EEG2BIDS/issues/123).
