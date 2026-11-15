# Maintainer handoff

Updated: 2026-11-15. Source/local build: 0.5.3; published release referenced by the README: 0.5.2. Check release metadata before claiming a newer published package.

## Current behavior

The Windows toolbar provides direct phrase insertion into an external native destination, explicit microphone control, independent pinning, configurable activation shortcut and microphone/model settings. Listening starts off. The retired transcript-panel, rolling-revision and background-lock designs must not be restored without a new product decision.

The launcher displays a dark readiness checklist, serializes startup and checks Docker, Whisper, gateway and toolbar readiness. Failure diagnostics remain visible. Execution policy is process-scoped; managed policies still apply. Startup never enables the microphone automatically. Supersampled control assets are included in portable builds.

Recognition ellipses are removed at gateway and desktop boundaries, preserving spaces and ordinary punctuation; intended literal ellipses are also removed. Source PNG generation and operating details are documented in docs/README.md.

Normal exit and the lifetime helper attempt cleanup only of the two owned speech services and helper processes. Unrelated containers and the Docker engine remain outside application ownership. Cleanup failure is reported. There is no resident sign-in watcher. OS or Docker failure can prevent cleanup guarantees.

## Recorded verification

The 0.5.3 Windows suite ran 66 checks: 64 passed and two opt-in checks were skipped. Startup-worker checks covered success ordering, service/app failure, scoped cleanup and existing-owner behavior. Ellipsis checks covered joining, empty pauses and punctuation. Historical packaged normal/forced-exit acceptance and PowerShell parsing passed. Synthetic desktop tests did not open a microphone or target a user application.

These are historical results, not new execution in this documentation cleanup. Hosted checks must be inspected for the exact new commit. Recognition quality, arbitrary application compatibility and full disconnected operation are separate claims.

## Continue safely

Read AGENTS.md, CLAUDE.md, README.md, docs/README.md and docs/REPOSITORIES.md. Consult private handoffs for owner-specific installation status and deployment context. Pull current state, preserve user work and update both project records at milestones. Never publish recordings, transcripts, raw conversations, credentials, weights, private databases or backups.
