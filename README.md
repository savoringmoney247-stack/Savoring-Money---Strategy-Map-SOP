# 🪙 Savoring Money — Strategy Map PWA

**Kingshuk's Financial Education Ecosystem · Foundation Phase Strategy Map**

A fully installable Progressive Web App (PWA) for tracking, planning, and building the Savoring Money financial education platform.

---

## 📁 Files

| File | Purpose |
|------|---------|
| `index.html` | Main app — all UI, data, and logic |
| `manifest.json` | PWA install metadata (name, icons, shortcuts) |
| `sw.js` | Service worker — offline caching & background sync |
| `icon-192.png` | App icon 192×192 (Android home screen, splash) |
| `icon-512.png` | App icon 512×512 (install prompt, splash screen) |
| `README.md` | This file |

---

## 🚀 Deploy to GitHub Pages

1. Create a **new public repository** on GitHub (e.g. `savoring-money`)
2. Upload all 6 files to the **root** of the repository
3. Go to **Settings → Pages**
4. Under **Source**, select `Deploy from a branch` → `main` → `/ (root)`
5. Click **Save**
6. Your app will be live at `https://<your-username>.github.io/<repo-name>/`

> ⏱ GitHub Pages deployment usually takes 1–3 minutes after the first push.

---

## 📱 Install as a PWA

### Android (Chrome)
1. Open the app URL in Chrome
2. Tap the **⋮ menu → "Add to Home Screen"**
3. Or wait for the automatic install banner to appear

### iOS (Safari)
1. Open the app URL in Safari
2. Tap the **Share icon → "Add to Home Screen"**
3. Tap **Add**

### Desktop (Chrome / Edge)
1. Open the app URL
2. Click the **install icon** in the address bar (right side)
3. Or use the banner that appears automatically

> ✅ Once installed, the app works fully **offline** — no internet connection needed after first load.

---

## ✨ Features

- **12 navigation tabs**: Dashboard, Role Models, Watch, Read, Listen, Connect, Insights, Roadmap, Targets, Ideas, Tracker, SOP
- **Live clock** with year progress bar
- **Milestone tracker** with particle animations and persistent progress (localStorage)
- **SOP checklist** — 12 sections, 50+ tasks with frequency badges, expand/collapse, TSV export
- **Affirmation rotator** with tap-to-refresh animation
- **Quote cycler** — tap the quote block on Dashboard to cycle through 10 curated quotes
- **Interactive calendar** — month/week/day views
- **Animated starfield** background
- **Streak tracking** — daily visit streak with 7-dot progress bar
- **PWA install banner** with one-tap install
- **Offline support** via Service Worker caching
- **Full landscape mode** — nav moves to right rail on landscape phones
- **Safe area insets** — notch/Dynamic Island support on all devices

---

## 🛠 Tech Stack

- **Vanilla HTML/CSS/JS** — zero dependencies, zero build step
- **Google Fonts** — Playfair Display, DM Sans, DM Mono
- **Service Worker** — Stale-while-revalidate caching strategy
- **Web App Manifest** — PWA installability with app shortcuts
- **localStorage** — Persistent milestone + SOP state

---

## 📐 Orientation Support

| Mode | Behaviour |
|------|-----------|
| Portrait | Standard bottom tab navigation |
| Landscape (narrow) | Side rail navigation (56px right sidebar) |
| Landscape (tall) | Standard bottom nav retained |
| Tablet/wide | Wider max-width, expanded grid layouts |

---

## 🎨 Brand Colors

| Token | Hex | Use |
|-------|-----|-----|
| `--gold` | `#c9a227` | Primary accent |
| `--gold-light` | `#e0c45a` | Headings, values |
| `--bg` | `#0a0a0f` | App background |
| `--surface` | `#12122a` | Cards |
| `--fg` | `#ede8d8` | Body text |

---

## 📄 License

Personal use — Savoring Money · Kingshuk © 2025
