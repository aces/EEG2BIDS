---
status: accepted
date: 2026-07-31
---

# Anonymization is delegated to MNE-BIDS, with an extra EDF header scrub

After [ADR 0002](0002-read-recordings-through-mne.md), only EDF input went through the old anonymization path, and nobody could say why it was EDF-only. [#172](https://github.com/aces/EEG2BIDS/issues/172) put the policy questions to the team, and the team decided in Slack to use MNE's anonymization tools rather than maintain an EEG2BIDS-specific policy. When anonymization is enabled, `write_raw_bids` anonymizes every format, using a `daysback` date shift that is derived from the participant ID so all of a participant's recordings shift together. For EDF output we also clear the header's recording-identification fields, which MNE does not expose.

The issue records the outcome but not the discussion behind it. The detailed guarantees EEG2BIDS offers are whatever MNE-BIDS's `anonymize` provides. They are described for users in `docs/user-guide.md`.

Sources: [#172](https://github.com/aces/EEG2BIDS/issues/172), commit `cab419b`.
