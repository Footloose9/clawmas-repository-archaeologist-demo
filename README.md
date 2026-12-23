# RaRa — Repository Archaeologist + Restoration Architect (OpenClaw Challenge Round 2 demo)

[![Watch the 4:57 demo](cover.png)](https://footloose9.github.io/clawmas-repository-archaeologist-demo/)

**Hosted demo:** <https://footloose9.github.io/clawmas-repository-archaeologist-demo/>  
**Direct MP4:** <https://footloose9.github.io/clawmas-repository-archaeologist-demo/RepositoryArchaeologist_OpenClaw_OpenShell_Demo.mp4>

This repository hosts the 4:57 demo video and landing page for RaRa's OpenClaw Challenge Round 2 submission.

## What the demo shows

The **Repository Archaeologist** reads the Git graph; the **Restoration Architect** turns that evidence into dispositions and patches. In the recording, OpenClaw operates the `repository-archaeologist` skill against `openclaw/mcporter` and `ai-openshell/openshell`, then NVIDIA OpenShell runs the dossier and verification inside a policy-scoped sandbox and denies an out-of-policy route.

## Source and evidence

- **Source repository:** <https://github.com/Footloose9/clawmas-repository-archaeologist>
- **DEV submission write-up:** <https://dev.to/footloose9/repository-archaeologist-recover-forgotten-git-history-without-letting-an-agent-delete-it-4i58>
- **Upstream evidence:** <https://github.com/Footloose9/clawmas-repository-archaeologist/blob/main/docs/UPSTREAM_EVIDENCE.md>
- **Demo runbook:** <https://github.com/Footloose9/clawmas-repository-archaeologist/blob/main/docs/DEMO_RUNBOOK.md>

## Recording and current source state

- Video length: **4:57**; size: **44,290,088 bytes**; SHA-256: `c9cf61879fab44e896d441490efc923302442aa90242cb0694f89e9029f6febb`.
- The video was recorded at source commit **`cf99137`** (12 commits before `69048f2`); its on-screen status cards show that older snapshot (`cf99137`, 141 tests, 0 failures).
- Current code/test record: **`6151b17`** (integrates the structured/legacy fingerprint gate fix and evidence-escaping hardening on top of `9256bb6`, inert Markdown rendering for untrusted evidence names, and `88fc715`); the source test suite runs **211 tests, 0 failed, 3 environment-specific skips**, with CI green (run `51247306142`). Documentation-only commits after `6151b17` do not change code or tests; the current public tip is `a183caf`.
- The recording predates the later dossier-exhibit re-render gate, the Markdown hardening, and the gate compatibility work; all three are covered by current source code and tests but are not claimed in the video.

## Files

- `index.html` — GitHub Pages landing page
- `RepositoryArchaeologist_OpenClaw_OpenShell_Demo.mp4` — the demo video
- `cover.png` — poster and social preview image
