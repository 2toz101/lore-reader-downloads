# Lore Reader — Windows beta

Listen to visible game lore, item descriptions and other on-screen English text using a saved reading area and a local narrator.

This repository is the distribution and feedback page. It contains user documentation and release notes. Development source code is maintained separately and is not included here.

## Download

Open **Releases** on this repository and choose the Windows ZIP under **Assets**. Extract the entire ZIP into a new folder, then open `LoreReader.exe`.

GitHub's automatic **Source code (zip)** and **Source code (tar.gz)** links contain this distribution repository's documentation. They are not the Windows application.

Primary test target: Windows 11 x64. The portable package includes its .NET runtime, English OCR data and local voice model. Ordinary narration does not need an app account, API key or internet connection.

## First reading

1. Exit an older Lore Reader instance using its tray menu.
2. Extract every file from the new Windows ZIP and open `LoreReader.exe`.
3. Open **Start here → Open practice page**, or open a game in Borderless Windowed mode.
4. Select that window in Lore Reader and choose the text area. Include the entry title where practical; leave menus and control hints outside the rectangle.
5. Start an entry, then scroll while listening. Leave enough overlapping text for the reader to connect successive views.
6. Use Pause/Resume to hold your position. Stop ends the reading session.

Saved areas, voice settings and custom controller bindings are stored locally. Version 0.4 re-enables scroll following once when upgrading from an earlier version.

## Default controls

| Action | Keyboard | Xbox after clicking both thumbsticks |
| --- | --- | --- |
| Start / Stop | Ctrl + Alt + R | X |
| Pause / Resume | Ctrl + Alt + P | Y |
| Choose reading area | Ctrl + Alt + A | A |
| Stop | Ctrl + Alt + S | B |

On Xbox, click LS + RS, release, then press the action within two seconds. Use a fresh gesture for each command. Bindings can be changed under **Voice & controls**.

The reader shows **Reading**, **Waiting**, **Paused** or **Stopped**. Waiting remains active and can continue when more connected text appears. A clearly detected new entry waits for Start. If the reader cannot connect a scroll, a quiet notice asks for a small scroll back.

## What to test

- A passage that fits on one screen: Start, Pause/Resume and Stop.
- A long entry: Start once, scroll during narration and check for repetition or missing words.
- Waiting at the end of captured text, then scrolling to reveal more.
- Pausing while waiting and resuming later.
- Switching to a different entry.
- Keyboard and Xbox control behaviour in your game.

Please open a **Bug report** issue with the app version, game, input method, steps and repeated or missing phrase. A short recording and approximate timestamp can help. Remove personal information before posting logs or screenshots.

## Beta status and limitations

Version 0.4 has 67 automated core checks and a Windows x64 cross-compiled build. Those checks do not establish compatibility with every game or validate native Windows capture, audio hardware, overlay placement or physical controller behaviour.

English OCR accuracy depends on the font, text size, contrast and animation. End-of-entry and title detection are heuristics. Large scroll jumps can omit text that was never captured. **New entry** and **Read remaining** are available as manual fallbacks. Current reading progress lasts until app exit; preferences persist.

The app is unsigned, so Windows may identify the publisher as unknown. Do not disable security software to run it. Check the release's published SHA-256 value and the origin of the download.

## Privacy

Lore Reader does not automatically upload captures, recognised text or narration. Ordinary reading is local. Settings and a bounded diagnostic log are stored in `%LOCALAPPDATA%\LoreReader`. Feedback posted as a GitHub issue is public.

## Licensing

Lore Reader retains the MIT licence; see [LICENSE.md](LICENSE.md) and the copy included in the Windows package. Development source is maintained privately, while the MIT permissions on distributed material remain in effect. Bundled third-party components retain their own licences and notices in `THIRD-PARTY.md` and `Licenses`.
