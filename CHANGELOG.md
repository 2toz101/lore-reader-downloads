# Changelog

## 0.4.0 — beta distribution candidate

- Keep a reading session active while waiting for more text.
- Prevent a pinned title from joining body text with no reliable overlap.
- Repair uncommitted OCR text at a faded bottom edge without queuing the preceding paragraph again.
- Hold visibly clipped final lines even when OCR adds a false full stop.
- Support Pause/Resume while waiting as well as during audio playback.
- Wait for an explicit Start after a clearly detected new entry.
- Show Reading / Waiting / Paused / Stopped in a non-activating desktop indicator outside the selected region where space permits.
- Replace modal scroll recovery with a quiet request for a small scroll back.
- Preserve existing voice settings, saved areas and custom bindings.

Validation: 67 automated core checks pass. Native Windows game, OCR, audio, overlay and controller testing remains necessary.
