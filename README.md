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
  - Smooth hover brighten and expansion (`208px → 364px`) revealing `Previous`, `Play/Pause`, `Next`, `•••`, `Lyrics`, and `Apps` controls.
  - Concentric `22×22` circular album art, crisp `Segoe UI Variable Text` typography, and a GPU-composited hairline progress bar.
- **Floating vertical glass popup**
  - **Now Playing:** Rounded album art, monochrome seek slider with timestamps, aligned Shuffle/Prev/Play-Pause/Next/Repeat buttons (with `Repeat One` support), and a live mini-lyric line.
  - **Lyrics:** Time-synced lyrics from [LRCLIB](https://lrclib.net) with automatic fallback search, click-to-seek lines, auto-scroll, subtle opacity/scale highlight transitions, and configurable timing offset.
  - **Apps:** Switch active playback control between media sessions.
- **Event-driven & lightweight**
  - Subscribes to Windows SMTC change events instead of polling every media app.
  - Runs its UI progress timer (`250ms`) only while media is playing or while the popup card is open.
- **Universal media support**
  - Works with Spotify, Apple Music, Chrome, Edge, Brave, Firefox, VLC, Windows Media Player, and any app reporting to Windows SMTC.
- **Taskbar & theme friendly**
  - Strictly targets `Taskbar.TaskbarFrame`'s `RootGrid` (explicitly skipping `SystemTrayFrameGrid` and notification icons).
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
| `collapsedWidth` | `208` | Pill width (px) when idle |
| `pillWidth` | `364` | Expanded pill width (px) on hover (keep around `350–380` to stay clear of a centered Start button) |
| `leftMargin` | `8` | Distance (px) from the left edge of the taskbar |
| `hideWhenIdle` | `false` | Hide the pill when no media session is active |
| `enableLyrics` | `true` | Fetch synced lyrics from [LRCLIB](https://lrclib.net) when the popup card is open |
| `lyricOffsetMs` | `0` | Fine-tune lyric sync offset in ms (`-5000` to `5000`) |

## Privacy & Network Access

**Fetch synced lyrics from LRCLIB** is **on by default** and can be turned off in settings. Requests are sent **only when the popup card is opened** (and on subsequent track changes while it stays open).

When triggered, the mod sends outbound HTTPS GET requests to `https://lrclib.net` (first `/api/get`, then up to two `/api/search` fallbacks if no synced lyrics are found — up to 3 requests per track) containing the **cleaned track title**, **first artist**, and **track duration in seconds**, with `User-Agent: VisionGlassTaskbarPlayer/3.2`. Because SMTC reports any active media session, opening the card while a browser video/tab is active sends that session's reported title. Only `syncedLyrics` / `plainLyrics` are displayed as text; no telemetry or credentials are transmitted.

## License

[MIT](LICENSE)
