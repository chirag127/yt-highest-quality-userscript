---
type: Reference
description: Commands and checks for yt-highest-quality, with healthy output.
tags: [userscript, commands, testing]
sources: [yt-highest-quality.user.js, AGENTS.md]
verified: 2026-12-07
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package.json, build or automated test suite.

## Syntax check

```sh
node --check yt-highest-quality.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07.

## Manual browser test

1. Install the script in a userscript manager.
2. Open a YouTube video. The button appears in the control bar.
3. In the console, `document.getElementById("movie_player").getPlaybackQuality()` matches the top non-auto entry of `getAvailableQualityLevels()`.
4. Click the button. Its tooltip reads `Preference: already` or `Preference: set:<label>`.

Debug logs use `console.debug` with the prefix `[yt-hq]`, for example `[yt-hq] pinned to hd1080 (playing), was hd720`. The manual test was not run here.
