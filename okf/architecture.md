---
type: Architecture
description: Structure and runtime flow of yt-highest-quality.user.js.
tags: [userscript, youtube, architecture]
sources: [yt-highest-quality.user.js, AGENTS.md]
verified: 2026-12-07
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `yt-highest-quality.user.js`. It runs at `document-idle` on `https://www.youtube.com/*`, with `@grant none` and `@noframes`.

## Parts

- **Player lookup**: `getPlayer()` returns `#movie_player` only if it has `getAvailableQualityLevels`.
- **Ranking**: `QUALITY_RANK` orders tokens from `tiny` to `hd4320`. `bestAvailable()` drops `auto` and picks the top rank.
- **Pin**: `pinCurrentVideo()` calls `setPlaybackQualityRange(best, best)`. It skips the call when the current level is already the best.
- **Attach**: `upgradePlayer()` uses a `WeakSet` guard. It listens to `onStateChange` (acts only on `1`, playing) and `onPlaybackQualityChange` (re-pins after 400 ms if below best).
- **Discovery**: a `MutationObserver` on `childList` + `subtree` calls `scan()`, which is batched with `requestAnimationFrame`.
- **Persistent preference**: `setPersistentHighest()` drives the settings menu (`.ytp-settings-button`, then `Quality`, then the top `NNNp` entry). It returns a status string such as `already`, `set:1080p`, `timeout` or `no-settings-button`.
- **Button**: `mountButton()` adds a button to `.ytp-right-controls`. A click pins the video and sets the preference, then shows the result in the tooltip.
- **Re-mount**: a second observer (`uiObserver`) calls `mountButton()` when `.ytp-right-controls` exists and the button is missing. The `yt-navigate-finish` listener re-runs both `scan()` and `mountButton()`.
