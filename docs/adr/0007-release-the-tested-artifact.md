---
status: accepted
date: 2026-07-31
---

# Releases promote the tested release candidate without rebuilding

The first proposal was to run manual QA after tests pass, then tag and build the release in CI. We rejected it because the published installer would be a different build from the one that was tested. Instead:

1. Package metadata is set to the final version, and an immutable tag such as `v3.0.0-rc.1` runs the full CI suite, builds the packages, records checksums and source provenance, and creates a GitHub prerelease.
2. Manual QA ([docs/manual-qa.md](../manual-qa.md)) runs against those exact artifacts.
3. A failed candidate is never replaced or retagged. Fixes produce `rc.2` and so on. `v3.0.0-rc.1` remains as a failed candidate.
4. A manual workflow, gated by the protected `production-release` environment, copies the qualified assets byte for byte into a draft final release. Maintainers write the release notes and publish.

Consequences: packaging commands pass `--publish never`, because electron-builder otherwise tries to publish on tags by itself, and that broke rc.1. Only the release workflows publish. Windows builds were released unsigned, and macOS builds are ad-hoc signed.

Sources: [#190](https://github.com/aces/EEG2BIDS/issues/190), [PR #208](https://github.com/aces/EEG2BIDS/pull/208), [PR #209](https://github.com/aces/EEG2BIDS/pull/209), [PR #211](https://github.com/aces/EEG2BIDS/pull/211).
