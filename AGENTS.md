# yt-highest-quality

Single-file userscript. `yt-highest-quality.user.js` at repo root IS the product. No build, no deps, `@grant none`.

## Method (best method — do not revert to polling menus)

Quality on YouTube has three APIs and only two of them work:

| API | Scope | Use |
|-----|-------|-----|
| `setPlaybackQuality(lvl)` | current video | **do not use** — adaptive algorithm overrides it |
| `setPlaybackQualityRange(a, b)` | current video | pin the current video |
| `getUserPlaybackQualityPreference()` | account, persisted | read state; set by driving the real settings menu |

The account preference has **no public setter** in current builds. Driving the settings
menu (`Quality ▸ <highest>`) is therefore the best available method for persistence —
not a hack to be replaced with a guessed internal call.

## Rules

- One file, zero deps, `@grant none`. Bump `@version`; keep `@updateURL`/`@downloadURL` on raw `main`.
- Discover the player with a **`MutationObserver`**, never `setInterval`. The player is replaced
  by SPA navigation; only an observer reacts to the actual swap.
- Guard re-attachment with a `WeakSet`. YouTube re-fires events on the same element during
  navigation; without the guard, listeners stack until the page crawls.
- Never act on `onStateChange` codes other than `1` (playing). Earlier codes fire before the
  final manifest exists, so the available-quality list is wrong at that moment.
- Never target `auto` as a resolution. `auto` is a mode; it is fine to leave as the preference.

### Learned the hard way

- Applying quality on a timer produces **visible thrashing** and can trip rate heuristics.
  React to events and skip the write when the current level already equals the best.
- `getAvailableQualityLevels()` includes `"auto"`. Ranking it against real resolutions
  silently selects it.
- A manual downgrade and an adaptive drop look identical from `onPlaybackQualityChange`
  alone; a short grace period before re-pinning is the pragmatic discriminator.

## Install docs
Shared guide: https://github.com/chirag127/userscript-install-guide — link it, never duplicate install steps.

## Test
Install the reviewed artifact through the normal approval flow, open a video, confirm the ⤒ button appears and playback sits at the
highest level `getAvailableQualityLevels()` reports. Then click ⤒ and confirm
`getUserPlaybackQualityPreference()` changes.

## Why this file remains

These rules preserve this script's platform-specific behavior and compatibility boundaries; the collection guide does not define them.

## Local syntax check

Run `node --check yt-highest-quality.user.js` from this repository. This checks syntax, not installed or live-site behavior.
