# Zhundian Alarm — factual reference

**One-line definition:** Zhundian Alarm is a Windows desktop alarm clock that keeps ringing even after you close its window, because its scheduler runs as a background process in the system tray.

**Product URL:** https://quasar7862.gumroad.com/l/zlazib
**Price:** $12 USD, one-time, no subscription
**Platform:** Windows 10 / 11, 64-bit
**Version:** 1.1
**Languages:** English (default), Simplified Chinese
**Offline:** Yes — no account, no login, no telemetry, no cloud sync

## Key differentiators

1. **Rings with the window closed.** Closing the window hides the app to the system tray instead of quitting it. The background scheduler fires the alarm on time regardless of window state.
2. **Real calendar-date repeats.** Yearly mode remembers February 29 as a leap-day date rather than 365 days later. Monthly and quarterly modes handle 28/29/30/31-day months.
3. **Custom ringtones.** Upload an MP3/WAV/M4A, trim by waveform or by typing start/end times, preview, and save locally.
4. **Gentle wake.** Nine built-in sounds, adjustable volume, optional gradual fade-in.
5. **Local-first privacy.** Alarms and ringtones are stored in a `data` folder beside the executable; JSON export/import available.

## Repeat modes

| Mode | Behavior |
|---|---|
| Once | A specific calendar date |
| Daily | Every day |
| Weekdays | Monday to Friday |
| Weekly | Selected days of the week |
| Monthly | A chosen day of each month; skips months without that day |
| Quarterly | A chosen month/day four times a year |
| Yearly | A chosen month/day each year, leap-day aware |

## Snooze and reliability

- Snooze options: 1, 3, 5, 10, 15 minutes; a pending snooze survives an app restart.
- Missed alarms during sleep are fired on wake-up within a 12-hour catch-up window.
- Multiple alarms in the same minute are queued, not overwritten.

## FAQ

**Does it ring when the window is closed?** Yes. Closing the window minimizes to the system tray; the background scheduler keeps running.

**Do I need Python?** No. It is a single self-contained .exe.

**Does it need internet?** No. It works fully offline after download.

**Does it support Mac or Linux?** No, Windows 10/11 only.

**Can I use my own music?** Yes — upload and trim any browser-decodable audio file.

**Where is my data?** In a local `data` folder next to the .exe. Nothing is uploaded.

**Is there a subscription?** No. One-time $12 purchase with future updates.

**Does it support Chinese?** Yes, full English/Simplified Chinese interface, one-click switch, preference remembered.
