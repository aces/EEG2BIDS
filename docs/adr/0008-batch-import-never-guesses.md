---
status: accepted
date: 2026-07-22
---

# Batch import prefills only canonical BIDS entities and never guesses

Batch import originally included explainable inference: canonical BIDS tokens, heuristics for repeated folder names, and a Suggestions panel. On a real flat, non-canonical dataset (`raw/subj018_SS1.vhdr`) it suggested meaningless values such as `participant=raw`. It helped only datasets that already used BIDS naming, which are the ones that need batch tooling least. We cut it back to what can be proven. Explicit `sub-`, `ses-`, `task-` and `run-` tokens prefill *empty* fields only, each prefilled value shows where it came from, and ambiguous values stay unresolved. Arbitrary tokens, abbreviations and folder names are never given meaning automatically. Instead, users declare token mappings themselves and preview them before applying.

The rule: inference may help build the batch manifest, but never controls conversion directly. A bad guess must create review work, never wrongly named output.

Related boundaries from the same design: the versioned manifest file is the only contract between the workbench and conversion, Configuration never writes back to it, and existing output is never silently overwritten.

Sources: [#192](https://github.com/aces/EEG2BIDS/issues/192), [#195](https://github.com/aces/EEG2BIDS/issues/195), [PR #241](https://github.com/aces/EEG2BIDS/pull/241). Supersedes [#86](https://github.com/aces/EEG2BIDS/issues/86).
