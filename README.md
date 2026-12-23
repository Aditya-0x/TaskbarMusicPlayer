# Taskbar Music Player (Vision Glass)

A **Windhawk mod** that embeds a frosted glass media player directly inside the Windows 11 XAML taskbar (`Taskbar.TaskbarFrame`), styled to blend in with the built-in Search pill.

> **Requires [Windhawk](https://windhawk.net).** Rather than running as a separate overlay app or `.exe`, the mod compiles and runs natively inside `explorer.exe` using Windows 11 XAML and WinRT SMTC (`GlobalSystemMediaTransportControls`).

## Screenshots

**Compact taskbar pill (idle):**

![Compact taskbar pill](assets/pill-collapsed.png)

**Hover-expanded pill next to Windows 11's native Search pill:**

![Expanded taskbar pill next to Search](assets/pill-expanded.png)

**Floating vertical popup card (`Now Playing`, `Lyrics`, and `Apps`):**

![Popup card tabs: Now Playing, Lyrics, and Apps](assets/popup-showcase.png)

## Features

- **Native-feeling taskbar pill (`32px` height, `CornerRadius=16`)**
  - Single-layer milky frosted wash with a subtle top-to-bottom specular hairline rim, matching Windows 11's native Search pill.
  - Compact `208px` capsule while playing, or smoothly shrinks into a **`32×32` circular glass mini orb** when idle or paused for `4s` (`shrinkWhenNotPlaying`, on by default).
  - Smooth hover brighten and expansion (`364px`) revealing `Previous`, `Play/Pause`, `Next`, `•••`, `Lyrics`, and `Apps` controls. Buttons on the pill remain clickable even while the popup card is open (`OverlayInputPassThroughElement`).
  - Concentric `22×22` circular album art, crisp `Segoe UI Variable Text` typography, and a GPU-composited hairline progress bar.
- **Floating vertical glass popup**
  - **Now Playing:** Rounded album art with a softly blurred Ambient Mode halo behind the artwork (keeping the taskbar pill strictly monochrome), monochrome seek slider with preview-while-dragging coalesced seeking and timestamps, aligned Shuffle/Prev/Play-Pause/Next/Repeat buttons (with `Repeat One` support), automatic `-10s / +10s` fallback when an app disables track skip (e.g. standalone YouTube tabs in Chrome), dimming with dynamic hover tooltips for unsupported controls, and a live mini-lyric line.
  - **Lyrics:** Time-synced lyrics from [LRCLIB](https://lrclib.net) with automatic fallback search, variant-mismatch scoring (e.g. Remix/Reprise/Lofi/Live vs original), timestamp-overrun filtering for mismatched uploads, optional **Prefer Latin / Romanized lyrics** toggle (`preferLatinLyrics`, off by default), click-to-seek lines synced immediately with playback, auto-scroll, subtle opacity/scale highlight transitions, and configurable timing offset.
  - **Apps:** Switch active playback control between media sessions.
- **Event-driven & lightweight**
  - Subscribes to Windows SMTC change events across active media sessions (auto-switching when another app starts playing while a paused app was selected, keeping **Apps** markers live) instead of polling.
  - Runs its UI progress timer only while media is playing or while the popup card is open (`100ms` while open, `500ms` while closed).
- **Universal media support**
  - Works with Spotify, Apple Music (with `"Artist — Album"` metadata cleanup and unsupported-seek tooltips), Chrome, Edge, Brave, Firefox, VLC, Windows Media Player, and any app reporting to Windows SMTC.
- **Taskbar & theme friendly**
  - Strictly targets `Taskbar.TaskbarFrame`'s `RootGrid` (explicitly skipping `SystemTrayFrameGrid` and notification icons) on both primary (`Shell_TrayWnd`) and secondary monitor (`Shell_SecondaryTrayWnd`) taskbars.
  - Defaults to the **Right** edge (clear of Windows Widgets on centered taskbars, switchable to **Left**) with a `0–2000 px` auto-clamped margin and edge-aligned auto-flipping popup.
  - Auto-hides natively with the taskbar and pairs cleanly with [TranslucentTB](https://github.com/TranslucentTB/TranslucentTB).
  - Built for Windows 11 (24H2–26H2 / build `26300`).

## Installation

1. Install [Windhawk](https://windhawk.net).
2. Open Windhawk and click **Create a New Mod**.
3. Replace the template source code with the contents of [`vision-glass-player.wh.cpp`](vision-glass-player.wh.cpp).
4. Click **Compile Mod**, then **Exit Editing Mode**.
5. Make sure the mod is **Enabled**.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `collapsedWidth` | `208` | Pill width (px) when not hovering |
| `pillWidth` | `364` | Expanded pill width (px) on hover (keep around `350–380` to stay clear of a centered Start button) |
| `position` | `right` | Anchor edge (`right` next to the system tray, clear of Windows Widgets on centered taskbars, or `left`) |
| `leftMargin` | `8` | Horizontal margin (px) from the anchored edge (`0–2000`, auto-clamped to taskbar width) |
| `hideWhenIdle` | `false` | Hide the pill when no media session is active |
| `shrinkWhenNotPlaying` | `true` | Smoothly shrink to a `32×32` circular mini orb when idle or paused for `4s` |
| `enableLyrics` | `true` | Fetch synced lyrics from [LRCLIB](https://lrclib.net) when the popup card is open |
| `preferLatinLyrics` | `false` | Prefer synced Latin/Romanized lyrics within `10s` of track duration when multiple uploads exist (falls back to original script if none exist) |
| `lyricOffsetMs` | `0` | Fine-tune lyric sync offset in ms (`-5000` to `5000`) |

## Privacy & Network Access

**Fetch synced lyrics from LRCLIB** is **on by default** and can be turned off in settings. Requests are sent **only when the popup card is opened** (and on subsequent track changes while it stays open).

When triggered, the mod sends outbound HTTPS GET requests to `https://lrclib.net` over a reused keep-alive connection (first `/api/get`, then up to two `/api/search` fallbacks if no matching synced lyrics are found, if `/api/get` returns a variant mismatch or timestamps past track duration, or when **Prefer Latin / Romanized lyrics** is turned on and `/api/get` returns non-Latin script — up to **3 lookups per track**, each retried once if the cached connection drops) containing the **cleaned track title**, **first artist**, and **track duration in seconds**, with `User-Agent: VisionGlassTaskbarPlayer/3.3`. Because SMTC reports any active media session, opening the card while a browser video/tab is active sends that session's reported title. Only `syncedLyrics` / `plainLyrics` are displayed as text; no telemetry or credentials are transmitted.

## License

[MIT](LICENSE)
