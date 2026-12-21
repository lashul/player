# Simple Media Player

A dependency-free offline media player that runs as a Progressive Web App.
Open audio or video files from your device, and they stay in the playlist
across reloads.

## Features

- Plays any format your browser can decode (`<audio>` / `<video>`)
- Playlist persisted in IndexedDB — files survive a reload or an app restart
- Prev / Next with wraparound, and auto-play that rolls on to the next track
  (a single track simply replays from the start), including while the phone
  screen is locked
- Large touch-friendly seek bar: the thumb grows while held and you can drag
  anywhere along the track
- OS media controls via the Media Session API (lock screen, headset buttons,
  notification)
- Installable and works offline (service worker)

## Running it

It is a static site — no build step, no dependencies. Any static server works:

```sh
python -m http.server 8000
# or
npx serve .
```

Then open <http://localhost:8000>.

Opening `index.html` directly with `file://` mostly works, but service workers
and installability require `http(s)://`.

## Files

| File            | Purpose                                              |
| --------------- | ---------------------------------------------------- |
| `index.html`    | Markup, styles and all application logic              |
| `sw.js`         | Service worker: network-first pages, cached assets    |
| `manifest.json` | PWA metadata (name, icons, standalone display)        |
| `icon.svg`      | App icon (`any` + `maskable`)                         |

## Notes

- Browsers cannot decode some containers (e.g. MKV, AVI, MOV). The player
  detects the failure and reports it instead of failing silently.
- Storage is best-effort: the app requests persistent storage, but the browser
  may still evict IndexedDB under pressure or after long inactivity (Safari).
- Clearing the playlist deletes the stored files permanently; the Clear button
  asks for confirmation.
