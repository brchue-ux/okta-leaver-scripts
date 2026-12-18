# okta-leaver-scripts

Read-only Okta leaver reconciliation for Windows PowerShell 5.1. It reconciles a termination report against AD evidence and Okta. It only sends GET requests and never changes anything in Okta.

- `Invoke-OktaLeaverReconcile-v*.ps1`: the reconciliation script.
- `Run-LeaverReconcile.ps1`: the launcher. Run `-PreflightOnly` first; that check works offline.
- `leaver-config.psd1`: the config template. Fill it in locally and never commit it with real values.
- `SHA256SUMS`: the fingerprint of every file at this tag.

Each version is a git tag, for example `v1.4`. Download files from a tag, not from `main`, and check them against `SHA256SUMS`.
- `*.md`: text copies of each script for review tools that won't accept .ps1 files. For reading only: never run them or rebuild a script from them.
- `Test-LeaverRun.ps1`: a read-only self-check of a finished run that prints counts only. Run it before you trust a manifest.
- `HOW-TO-READ-RESULTS.md`: how to interpret a run, with rules for any assistant reviewing it.
