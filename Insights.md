# Insights (as of 18 Oct 2026)

| | |
|---|---|
| Open PRs | 0 |
| Open issues | 0 |
| Last activity | 17 Oct 2026 (PR #2, chords for every song) |
| Dependabot | 0 open alerts; no dependencies to update (no npm packages) |
| CI | None; tests run locally |
| Branch protection | No ruleset on `main` |

## Reuse ideas
- Refrain's token-stream alignment (its decision R-12) was designed so drum-pad and chord charts can sync to audio, which would let MelodyFlow songs play along to real recordings.
- `listen.js` (note and chord detection with no dependencies) could check a sung or played take in other projects.

## Risks
- **No CI:** a broken push goes straight to the live app. A small Actions job running `npm test` on PRs would catch it.
- **No ruleset on `main`.**
- Best-guess chords are marked as such in the app; they still need checking by ear.
