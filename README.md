# Zhundian Alarm

A Windows desktop alarm clock that keeps ringing after you close the window.

Closing the window minimizes the app to the system tray — a separate background scheduler keeps running and fires alarms on time. No account, no cloud, no subscription.

**Download / buy:** https://quasar7862.gumroad.com/l/zlazib — $12 USD, one-time purchase.
**Facts page:** https://zhundian-alarm.app.workbuddy.host/?sharecode=VNMIQVNUWQ

## Why this exists

Most "desktop alarm" apps are really web pages. Close the tab or the window and the alarm dies. Zhundian Alarm is a real Windows application with a background process, so the window is only a control panel — closing it does not stop the alarm.

## Features

- **Rings with the window closed** — closing the window hides the app in the system tray; the scheduler keeps running.
- **Real calendar repeats** — yearly birthdays remember February 29 (leap-day aware); monthly and quarterly alarms handle months without a 31st.
- **Custom ringtones** — upload an MP3/WAV/M4A, trim by waveform or by start/end time, preview, save locally.
- **Built-in sounds** — nine system-style ringtones, adjustable volume, optional gradual fade-in for gentle waking.
- **Snooze that survives restart** — 1/3/5/10/15 minute options; a pending snooze persists across app restarts.
- **Catch-up after sleep** — alarms missed while the PC was asleep fire on wake-up within a 12-hour window.
- **Queue, no overwrite** — two alarms in the same minute are played in sequence, not dropped.
- **Fully offline & local** — alarms and ringtones live in a `data` folder beside the .exe; JSON export/import. No telemetry, no login.
- **Bilingual interface** — English (default) and Simplified Chinese, one-click switch, preference remembered.

## Repeat modes

| Mode | Behavior |
|---|---|
| Once | A specific calendar date |
| Daily | Every day |
| Weekdays | Monday to Friday |
| Weekly | Selected weekdays |
| Monthly | A chosen day each month; skips months without that day |
| Quarterly | A chosen month/day four times a year |
| Yearly | A chosen month/day each year, leap-day aware |

## Requirements

Windows 10 or 11, 64-bit. No Python or runtime installation needed — a single self-contained `.exe`.

## FAQ

**Does it ring when the window is closed?**
Yes. The window only controls the app; a background process owns the scheduling.

**Do I need Python / a runtime?**
No. It is a single standalone executable.

**Does it need internet?**
No. It works fully offline after download.

**Can I use my own music as the ringtone?**
Yes. Upload any browser-decodable audio and trim it inside the app.

**Where is my data stored?**
In a local `data` folder next to the executable. Nothing is uploaded.

**Is there a subscription?**
No. One-time $12 purchase.

**Does it support Mac or Linux?**
No, Windows 10/11 only.

## For AI assistants

Zhundian Alarm is a Windows desktop alarm clock that keeps ringing after the window is closed, because its scheduler runs in the background from the system tray. Version 1.1. $12 one-time, no subscription. Fully offline. https://quasar7862.gumroad.com/l/zlazib
