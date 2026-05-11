# 🎲 Scrabble Score Keeper

A Progressive Web App (PWA) for keeping track of Scrabble game scores on your iPhone and iPad.

## Features

- ✅ Support for 2-4 players
- ✅ Player names (max 4 letters)
- ✅ Round-by-round score entry
- ✅ Running score totals
- ✅ Support for negative scores (final round)
- ✅ Undo functionality
- ✅ Local storage (game persists if you close the app)
- ✅ Works offline once installed
- ✅ Mobile-optimized interface

## Installation Instructions

### Step 1: Create App Icons

1. Open `create-icons.html` in your browser
2. Download both icons (192x192 and 512x512)
3. Save them as `icon-192.png` and `icon-512.png` in this folder

### Step 2: Host the App

You have several options:

#### Option A: GitHub Pages (Recommended - Free & Easy)

1. Create a GitHub account if you don't have one
2. Create a new repository called "scrabble-scorer"
3. Upload all files from this folder:
   - index.html
   - manifest.json
   - service-worker.js
   - icon-192.png
   - icon-512.png
4. Go to repository Settings → Pages
5. Select "main" branch and click Save
6. Your app will be live at: `https://yourusername.github.io/scrabble-scorer/`

#### Option B: Local Server (For Testing)

Using Python (if installed):
```bash
cd scrabble-scorer
python -m http.server 8000
```

Then open: `http://localhost:8000` on your laptop
To access on iPhone/iPad, use your laptop's IP address: `http://YOUR_IP:8000`

### Step 3: Install on iPhone/iPad

1. Open Safari on your iPhone/iPad
2. Navigate to your app URL (from GitHub Pages or local server)
3. Tap the **Share** button (square with arrow pointing up)
4. Scroll down and tap **"Add to Home Screen"**
5. Tap **"Add"** in the top right
6. The app icon will appear on your home screen!

## How to Use

1. **Start a Game:**
   - Select number of players (2-4)
   - Enter player names (4 letters max)
   - Tap "Start Game"

2. **Enter Scores:**
   - The current player is highlighted
   - Use the number pad to enter their score
   - Tap +/- button for negative scores
   - Tap "Submit Score" to move to next player

3. **Game Controls:**
   - **Undo**: Remove the last score entry
   - **New Game**: Start fresh (confirms before clearing)

4. **Game Persistence:**
   - Your game is automatically saved
   - Close and reopen the app to continue

## Technical Details

- **Technology:** HTML, CSS, JavaScript
- **Storage:** LocalStorage (client-side)
- **Offline:** Service Worker for offline functionality
- **Responsive:** Works on iPhone, iPad, and browsers

## Files

- `index.html` - Main app file
- `manifest.json` - PWA configuration
- `service-worker.js` - Offline functionality
- `icon-192.png` - App icon (192x192)
- `icon-512.png` - App icon (512x512)
- `create-icons.html` - Icon generator tool
- `README.md` - This file

## Troubleshooting

**App won't install:**
- Make sure you're using Safari on iOS
- Check that all files are in the same folder
- Verify icons are named correctly

**Scores not saving:**
- Check browser settings allow local storage
- Make sure you're not in private/incognito mode

**App won't work offline:**
- Visit the app once while online first
- Service worker needs initial load to cache files

## Future Enhancements

Possible additions:
- Game history
- Player statistics
- Timer for turns
- Dark mode
- Export scores

---

Created with ❤️ for Scrabble enthusiasts!