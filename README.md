# 🌿 Vision Board 2026

A beautifully designed, **offline-ready productivity web app** that helps you visualise your goals, track habits, and stay focused — all in a single HTML file. No frameworks, no installs, no backend. Just open and go.

---

## ✨ Features

### 🗂️ Multiple Boards
- Create, name, and emoji-tag unlimited vision boards
- Each board is fully independent with its own goals, settings, and theme

### 📌 Goal & Affirmation Cards
- Pin **goals** with categories, timeframes (Daily / Weekly / Monthly / Yearly), and optional notes
- Add **affirmations & quotes** with custom background colours or images
- Drag-and-drop to reorder cards
- Mark goals as ✅ achieved — triggers a confetti celebration

### 📊 Progress & Stats
- Live stats bar: total pinned, categories, achieved, and % complete
- Per-category progress bars
- Per-timeframe progress bars

### 📈 Activity Heatmap (Analytics)
- Visual 90-day heatmap of goal activity

### 📋 Habit Tracker
- Track daily habits in a grid view directly from the tracker modal

### 🗒️ Journal & Logs
- Attach timestamped reflection notes to any goal card
- Full log history stored per card

### ⏱️ Pomodoro Focus Timer
- Fixed floating widget with 25-min focus / 5-min break presets
- Custom time input — click the clock or ⚙️ to set any duration
- Task label field to name what you're working on

### 🎨 Themes & Customisation
- 5 built-in themes: **Default Light**, **Midnight**, **Ocean**, **Forest**, **Soft Rose**
- Upload a custom background image per board
- Custom card background colours and text colours
- Glassmorphism card style option

### 💾 Data Backup & Restore
- Export your full board data as a `.json` file
- Re-import from backup at any time — no data loss

### 🖼️ Export as PNG
- Capture your entire vision board as a high-resolution PNG image (2× scale)

### 📲 Installable PWA
- Works offline via Service Worker (network-first caching)
- Installable on desktop and mobile as a standalone app

---

## 🚀 Getting Started

No installation required.

1. **Clone or download** this repository
2. Open `vision.html` in any modern browser
   - Or use [VS Code Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) for live reload during development

```bash
git clone https://github.com/your-username/vision-board.git
cd vision-board
# Open vision.html in your browser
```

---

## 📁 File Structure

```
vision-board/
├── vision.html        # Complete app (HTML + CSS + JS, all-in-one)
├── manifest.json      # PWA manifest for installability
├── service-worker.js  # Offline support (network-first caching)
├── logo.svg           # App logo
└── README.md
```

---

## 🛠️ Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Structure  | HTML5 (semantic)                    |
| Styling    | Vanilla CSS (CSS variables, Grid)   |
| Logic      | Vanilla JavaScript (ES6+)           |
| Fonts      | Google Fonts — Lora & DM Sans       |
| Libraries  | html2canvas, canvas-confetti (CDN)  |
| Storage    | localStorage (no backend needed)    |
| PWA        | Service Worker + Web App Manifest   |

---

## 🔒 Privacy

All data is stored **100% locally** in your browser's `localStorage`. Nothing is ever sent to a server.

---

## 📄 License

MIT — free to use, modify, and share.
