# OfficeMirror – Jordal EDB Apps

> Noise-cancelling headphones don't cancel colleagues.

OfficeMirror turns your webcam into a rear-view mirror for your desk. It watches the
office door, shows a tiny mirror in the corner of your screen and gives you a heads-up
*before* someone taps your shoulder.

**Current version:** v1.10.22

## Use it
- **Web (recommended):** open https://jordaledb.github.io/OfficeMirror/ in Microsoft Edge or Google Chrome
  and click **⬇ Install app** to get it on your taskbar.
- **iPhone / iPad:** open the link in Safari → Share → **Add to Home Screen**.
- **Offline:** download `index.html` and open it from your PC.

The camera image never leaves your computer – everything runs locally in the browser.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole app (single file) |
| `manifest.webmanifest` | Lets the browser install it as an app |
| `sw.js` | Keeps it working offline and updates it automatically |
| `icon-*.png` | App icons |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are |

## Publish a new version
Replace the files with the ones from the new version and commit.
GitHub Pages updates the site within a minute; installed apps update on next start.
