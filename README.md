# Taskbar Music Player (Vision Glass)

A **Windhawk mod** that embeds a frosted glass media player directly inside the Windows 11 XAML taskbar (`Taskbar.TaskbarFrame`), styled to blend in with the built-in Search pill.

> **Requires [Windhawk](https://windhawk.net).** Rather than running as a separate overlay app or `.exe`, the mod compiles and runs natively inside `explorer.exe` using Windows 11 XAML and WinRT SMTC (`GlobalSystemMediaTransportControls`).

## Features

- **Native-feeling taskbar pill (`32px` height, `CornerRadius=16`)**
  - Single-layer milky frosted wash with a subtle top-to-bottom specular hairline rim, matching Windows 11's native Search pill.
  - Smooth hover brighten and expansion (`208px → 364px`) revealing `Previous`, `Play/Pause`, `Next`, `•••`, `Lyrics`, and `Apps` controls.
  - Concentric `22×22` circular album art, crisp `Segoe UI Variable Text` typography, and a GPU-composited hairline progress bar.
- **Floating vertical glass popup**
  - **Now Playing:** Rounded album art, monochrome seek slider with timestamps, aligned Shuffle/Prev/Play-Pause/Next/Repeat buttons (with `Repeat One` support), and a live mini-lyric line.
  - **Lyrics:** Time-synced lyrics from [LRCLIB](https://lrclib.net) with automatic fallback search, click-to-seek lines, auto-scroll, subtle opacity/scale highlight transitions, and configurable timing offset.
  - **Apps:** Switch active playback control between media sessions.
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
| `enableLyrics` | `true` | Fetch synced lyrics from [LRCLIB](https://lrclib.net) on track change |
| `lyricOffsetMs` | `0` | Fine-tune lyric sync offset in ms (`-5000` to `5000`) |

## Privacy

When `enableLyrics` is enabled, the mod sends only the current track's **title** and **artist** to `https://lrclib.net` to retrieve lyrics. No telemetry or account credentials are used.

## License

[MIT](LICENSE)
