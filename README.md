# AeroVoice — turning it into an installable PWA

The folder is already a complete PWA. You need to put it on an **HTTPS** web address once. After that you can install it, it runs offline, and pitch tracking can use the mic. Browsers only allow microphone access and service workers over HTTPS or `localhost`.

## Files (keep them together in one folder)
| File | Purpose |
|---|---|
| `index.html` | The app |
| `manifest.json` | App name, icons, colors, standalone display |
| `sw.js` | Service worker that caches everything for offline use |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Icons |

## 1. Host it (pick one, all free)
**Netlify Drop (fastest, no account needed at first)**
1. Go to https://app.netlify.com/drop
2. Drag the whole `aerovoice` folder onto the page.
3. You get an `https://something.netlify.app` URL. Claim the site with a free account so it doesn't expire.

**GitHub Pages**
1. Create a public repo and upload all the files to its root.
2. Go to Settings → Pages → Source: *Deploy from a branch* → `main` / `root` → Save.
3. Your app will be at `https://<username>.github.io/<repo>/` within a minute or two.

**Cloudflare Pages / Vercel** also work: drag-and-drop or connect the repo. You don't need any build step.

**Local test only:** `cd aerovoice && python3 -m http.server 8000`, then open `http://localhost:8000`. Installing and the mic both work on localhost.

> Opening `index.html` straight from your file system (`file://`) works for the piano and lessons. It will **not** install, run offline, or (in most browsers) use the mic.

## 2. Install it
- **iPhone / iPad (Safari):** open the URL → Share button → **Add to Home Screen** → Add.
- **Android (Chrome):** open the URL → tap the **⬇ Install** button in the app header, or ⋮ menu → **Install app**.
- **Desktop Chrome / Edge:** click the install icon in the address bar, or the **⬇ Install** button in the header.
- **Mac Safari (Sonoma+):** File → **Add to Dock**.

Allow microphone access the first time you turn on **Pitch tracking**.

## 3. Updating later
If you edit any file, open `sw.js` and change `VERSION` (for example `aerovoice-v2` → `aerovoice-v3`), then re-upload. Installed copies pick up the new version the next time you open the app twice: the first launch downloads it and the second launch uses it.

## What's inside (v2)
- **Today**: daily routine (Quick 4 / Standard 7 / Extended 10 exercises) drawn from 34 exercises, all transposed to your range and played on piano, plus a daily lesson (20 in total). Includes a pitch chart, a loop button to repeat one key, and tempo control.
- **Gentle mode**: when you check in as Hoarse or Tired, that day's routine switches to easy, low-effort exercises and stays narrower in range.
- **Train**: Bubble Pop pitch matching (3 levels plus Ear mode), Interval Ear Quiz with a reference song for each interval, Sustain Challenge (how long you can hold a note), and Range Explorer (a siren sweep that suggests your range and voice type).
- **Tools**: Drone Tuner (5 chord voicings), Song Key Fit (best transposition for a song), Practice Recorder (piano can be included), Exercise Builder (write your own scale-degree patterns), Pitch Accuracy Map (which notes you sing flat or sharp), and Backup/Restore.
- **Journal**: voice check-in, hydration tracker, notes, monthly calendar heatmap, 14-day chart and stats.
- **Badges**: 26 achievements.
- **Settings**: 4 themes (Aqua, Eco, Aurora, Sunset), letter or solfège note names, key step, direction, cue chord, volume.

## Tips
- Wear headphones when pitch tracking is on so the mic hears your voice and not the piano.
- ⚙ Settings → set your range by hand, pick a voice-type preset, or press **Detect** and hold a note for 3 seconds.
- Keyboard shortcuts: Space = play/pause, ← / → = previous/next key, Alt+1–5 = switch sections.
- Pitch features need the mic, which needs HTTPS (or localhost).
- Your progress, streaks and settings are stored on the device (localStorage). Clearing site data resets them.
