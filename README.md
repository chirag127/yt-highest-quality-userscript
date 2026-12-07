> Maintained in [chirag127/yt-highest-quality-userscript](https://github.com/chirag127/yt-highest-quality-userscript). [Install](https://raw.githubusercontent.com/chirag127/yt-highest-quality-userscript/main/yt-highest-quality.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# ⤒ YouTube Highest Quality

Always play YouTube at the highest quality the video and your connection actually allow — no menu clicking, and it stays set for every following video.

## Install
First read the shared **[userscript install guide](https://github.com/chirag127/userscript-install-guide)** (how to set up ScriptCat/Tampermonkey). Then click:
**[Install yt-highest-quality.user.js](https://raw.githubusercontent.com/chirag127/yt-highest-quality-userscript/main/yt-highest-quality.user.js)**

## Use
It works on its own. Navigate to any video and it pins playback to the best available resolution.

On watch pages, a small **⤒** button appears in the player's control bar (`.ytp-right-controls`); pages without a control bar get no button. Click it once to also set the **account-wide preference**, so newly started videos begin at max quality without the script having to intervene each time. Hover it afterwards to see what it did (`already`, `set:1080p`, …).

## Limits
- It does not check bandwidth. `setPlaybackQualityRange(best, best)` pins the **highest resolution the current video offers**, taken from the player's own available-quality list. A slow connection may buffer.
- It cannot tell a manual downgrade from an adaptive drop. When the level falls below best, it waits 400 ms and re-pins. A manual lower-quality choice is therefore overridden.
- `Auto` mode is not respected for the current video: the range pin runs on attach and when playback starts, whatever mode is selected. Clicking the button also replaces an `auto` account preference with the top `NNNp` entry.

## Why not just `setPlaybackQuality()`?
Because it does not work. `setPlaybackQuality()` is current-video scoped and the adaptive algorithm usually wins anyway. This script uses the two mechanisms that do work:

| API | Scope | Used for |
|-----|-------|----------|
| `setPlaybackQualityRange(best, best)` | current video | pin the video already playing |
| `getUserPlaybackQualityPreference()` (via the real settings menu) | account | make all future videos start at max |

Recent YouTube builds expose no public setter for the preference, so the settings menu is driven the way a user would. If any expected element is missing the attempt is abandoned rather than guessing.

## Run and test
There is no build and there are no dependencies. The product is the single file `yt-highest-quality.user.js`.

- Syntax check: `node --check yt-highest-quality.user.js` (prints nothing and exits 0 when healthy).
- Manual test: install the script, open a video, and confirm the button appears. Confirm playback sits at the highest level `getAvailableQualityLevels()` reports. Click the button and confirm `getUserPlaybackQualityPreference()` changes.
- Logs go to `console.debug` with the prefix `[yt-hq]`.

## Configuration
There are no settings. Behavior is fixed in code (`QUALITY_RANK`, a 400 ms re-pin grace period, menu polling of 20 tries at 60 ms).

## Project layout
- `yt-highest-quality.user.js` - the userscript (metadata block and code).
- `AGENTS.md` - agent rules for this repo.
- `okf/` - knowledge bundle (`okf/index.md`).
- `LICENSE` - MIT.

## License
[MIT](LICENSE) © 2026 chirag127
