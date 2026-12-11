---
status: accepted
date: 2026-07-17
---

# Sandboxed renderer, narrow preload API, Electron-owned backend, safeStorage

The app was on unsupported Electron 22. `@electron/remote` and a generic preload bridge gave the renderer privileged Electron objects, including a whole `dialog` object, and credentials were stored with the archived native `keytar` module. As part of moving to a supported Electron release we decided:

- Renderers run with `sandbox: true`, `contextIsolation: true` and `nodeIntegration: false`. They reach Electron only through `window.eeg2bids`, a narrow preload API with fixed IPC channels and serializable inputs and results. No Electron objects are exposed. Navigation and new windows are denied, and external URLs are validated in the main process.
- The Electron main process owns the Python backend. It spawns it (through `uv run` in development, as the bundled executable when packaged), captures its output, reports availability to the renderer, and terminates it on exit. The rejected simpler option was a separately launched backend.
- Credentials are encrypted with Electron `safeStorage` and kept apart from ordinary settings. On Linux without a secret service, the app warns rather than presenting `basic_text` as secure storage. Existing keytar credentials were not migrated, so users sign in again.
- The main process is split by responsibility under `electron/main/` instead of one `public/electron.js`.

Sources: [#137](https://github.com/aces/EEG2BIDS/issues/137), [#136](https://github.com/aces/EEG2BIDS/issues/136), [PR #148](https://github.com/aces/EEG2BIDS/pull/148), [PR #154](https://github.com/aces/EEG2BIDS/pull/154).
