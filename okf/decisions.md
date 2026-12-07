---
type: Reference
description: Design decisions in yt-highest-quality, taken from code comments and AGENTS.md.
tags: [userscript, decisions]
sources: [yt-highest-quality.user.js, AGENTS.md]
verified: 2026-12-07
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- **Range pin, not setPlaybackQuality**: the adaptive algorithm overrides `setPlaybackQuality`. `setPlaybackQualityRange(best, best)` holds.
- **Drive the settings menu for persistence**: the account preference has no public setter. The menu flow stops if any expected element is missing.
- **MutationObserver, not timers**: SPA navigation swaps the player. Timers cause visible thrashing.
- **WeakSet guard**: this stops listeners from stacking on the same element.
- **Act only on state 1**: earlier states come before the final manifest.
- **Never target auto**: it is a mode, so it is never set as a target. The account preference is left alone unless the button is clicked, which replaces `auto` with the top `NNNp` entry. The current-video range pin ignores Auto mode.
- **400 ms grace period**: a manual downgrade and an adaptive drop look the same, so the script waits before re-pinning.
- **Single file, zero deps**: bump `@version` on changes. Keep update URLs on raw `main`.
