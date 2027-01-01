# SaifTube

**SaifTube** is a lightweight Android YouTube client with a beautiful Liquid Glass design, its own player, downloads, background and popup playback, Shorts, inline feed previews, accent themes.

This repository is the official home for SaifTube APK downloads and releases.

> **[Download the latest SaifTube APK](https://github.com/TariqueCode/SaifTube/releases/latest)**

## Download and installation

1. Open the [latest release](https://github.com/TariqueCode/SaifTube/releases/latest).
2. Download **`SaifTube.apk`**.
3. Open the downloaded file on your Android device.
4. If Android asks, allow your browser or file manager to **install unknown apps**.
5. Tap **Install**, then open SaifTube.

Future updates can be checked and installed from within the app via About, then Check updates.
- **Latest release — v1.1.0:** recommendations are on by default with a Settings control; a new **Remove Shorts** toggle (off by default) can remove Shorts from Home, search results, and related videos and switch the bottom navigation to Home · Subscriptions · Library · Downloads; and all bottom-navigation icons are now equal in size. The previous v1.0.0 (r11) release remains available on the Releases page.

## Release information

| Item | Details |
| --- | --- |
| Latest version | 1.1.0 (v1.1.0) |
| Package | `bd.info.saif.tube` |
| Minimum Android | 6.0 (API 23) |
| Target Android | 15 (API 35) |
| APK size | 3,381,464 bytes (3.22 MB) |
| Official channel | [SaifTube on Telegram](https://t.me/Saif_Tube) |

**APK SHA-256**

```text
ca123aad79e0648206ff63099aa889df029efe96dac9223a592a4a2c4cd506e8
```

## What's new in v1.1.0

- **Recommendations control** — Recommendations are **on by default**, and you can turn them on or off at any time from **Settings**.
- **Remove Shorts toggle** — This new Settings option is **off by default**. When you turn it on, Shorts are removed from **Home**, **search results**, and **related / up-next videos**, and the bottom navigation becomes **Home · Subscriptions · Library · Downloads**.
- **Equal navigation icons** — All bottom-navigation icons are now the **same size** for a cleaner, more balanced navigation bar.

The previous **v1.0.0 (r11)** release remains available on the [Releases page](https://github.com/TariqueCode/SaifTube/releases) if you need it.

## Features





### Home, search, and feed

- Home feed with category chips (All, Trending, Music, Gaming, News, and more) and a country setting for trending content.
- Rectangular video cards like the official app; thumbnails are shown whole, never cropped.
- Inline playback in the feed: when scrolling stops, the most visible video plays muted with captions on by default, in-video speaker, CC, and duration icons, and a thin red progress bar with its round knob.
- Tapping the preview speaker unmutes without auto re-muting; tapping CC toggles preview captions without opening the video.
- Settings → **Playback in feeds**: Always on, Wi-Fi only, or Off.
- Search with suggestions and search history.
- Top bar and bottom navigation hide while scrolling down and return while scrolling up, at the top, and on page change. The bottom navigation stays visible in Shorts.
- SaifTube's own navigation icons: the selected icon is filled, the others are outline, with a gravity-responsive liquid selector in the theme colour.

### Player

- SaifTube's own player — no YouTube banner or branding in playback.
- Official-style controls: previous, play/pause, next, autoplay switch, Cast, CC, resolution button, playback speed, and fullscreen.
- Autoplay is on by default, controllable in Settings and on the player. The next related video then plays automatically; downloaded videos are excluded.
- CC icon is filled when captions are on and outline when off, with a simple caption language menu.
- Double-tap right to jump forward 10 seconds, left to go back 10 seconds, cumulative on repeated taps, with a small red indication and seek bar.
- Thin red seek bar flush with the black border at the bottom of the video, with a round knob fully visible in front of the border.
- Portrait and tall videos are shown whole, without cropping, inside a 16:9 box. They never auto-fullscreen; fullscreen is button-only and adjusts responsively to portrait with no black side bars.
- Fullscreen brightness gestures return to the system default on exit, pause, and leaving the watch page.
- Fast loading: a found or preloaded video opens almost immediately; the spinner shows only while loading, when the video is not found, or offline.
- Related videos, comments, like/dislike, share, save, and subscribe actions, and channel pages.

### Quality

- Nothing fake: only resolutions that really exist in the stream are shown, including above 720p in Shorts when a real stream exists.
- Menu, sheet, and tick always show the actual playing resolution.
- Settings default quality has **Auto** at the top (recommended, adaptive). A manually chosen resolution stays pinned and never moves on its own; only Auto adapts.
- Segments load ahead at the selected resolution; changing resolution starts new segments from the change point, with the best audio.

### Shorts

- Shorts with official-style right-side actions (like with count, dislike, comments, share, download, save, mute), channel picture/name and Subscribe, search, and a three-dot menu.
- The bottom bar can be dragged forward and back like the official app; while dragging it turns red with a round knob and other elements hide cleanly, returning on release.
- Adjacent Shorts are preloaded so scrolling is smooth and the next or previous Short plays immediately with sound.

### Downloads

- Download video (with audio) or audio only, at real available qualities.
- Downloads are saved in the **SaifTube** folder inside the phone's Download folder.
- At most two downloads run at once; the rest wait in a queue and start automatically. Expired links are refreshed and downloads resume where they stopped, with retry backoff.
- Downloading and paused rows show pause/resume; failed rows show retry and delete; finished rows show delete only.
- Official-style download rows with thumbnail, duration, title, channel, file type, and size, with the playing row highlighted.
- Downloaded video and audio show the source channel: avatar, name, subscribers, views, and date.
- Downloaded video and audio have their own players, separate from the main player.

### Background, popup, and miniplayer

- Background playback with a media notification.
- Popup (picture-in-picture style) player with its own controls.
- Miniplayer with a selectable type in Settings.

### Library and account

- Library with history, Watch Later, liked videos, and downloads.
- Subscriptions feed.
- Optional Google sign-in; sign-out removes the saved sign-in from the app.
- Backup and restore of app data.

### Themes and appearance

- System, Dark, and Light modes, with matching splash screens.
- Seven accent themes: Red, Blue, Green, Amber, Violet, Teal, and Pink. Each theme is bright and balanced in dark and light mode, and the whole app, logo, icons, and selector take the theme colour.
- Changing the theme restarts the app and reopens it by itself, and the launcher icon changes to the theme colour.
- Original SaifTube logo everywhere — launcher, splash, and top bar — sharp and high-resolution, with a YouTube-like splash logo animation.
- Developer profile and About page with the official channel link.

### Settings and updates

- Theme mode and accent colour, language, country (trending), default quality, autoplay, playback in feeds, miniplayer type, exit mode (background or popup), and more.
- **In-app updates:** SaifTube checks this repository for new releases and can download and install updates from within the app via About, then Check updates.
- **Latest release — v1.1.0:** recommendations are on by default with a Settings control; a new **Remove Shorts** toggle (off by default) can remove Shorts from Home, search results, and related videos and switch the bottom navigation to Home · Subscriptions · Library · Downloads; and all bottom-navigation icons are now equal in size. The previous v1.0.0 (r11) release remains available on the Releases page.

## Known limitations


- Main-player captions use the simple base system; preview captions are a separate system.
- Playback on networks where YouTube flags the client may still require sign-in.

## Credits

- **[Tarique](https://saif.info.bd)** — developer of SaifTube. Visit [saif.info.bd](https://saif.info.bd).
- **[Adrian](https://t.me/talegramxadmin)** — with gratitude to Adrian, the source code builder of the original app this project is based on. Contact Adrian on [Telegram](https://t.me/talegramxadmin).
- Stream extraction uses **NewPipeExtractor**.

## Official channel

Join the official SaifTube channel on Telegram: **[https://t.me/Saif_Tube](https://t.me/Saif_Tube)**

---

SaifTube is an independent client and is not affiliated with YouTube or Google.


## Official website

Visit the official SaifTube website: **[https://tube.saif.info.bd](https://tube.saif.info.bd)**
