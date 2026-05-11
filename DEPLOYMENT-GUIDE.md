# 🚀 Deploy Scrabble Score Keeper to iPhone/iPad

## ✅ What You've Already Built

All files are ready in `C:/Users/I050827/Desktop/scrabble-scorer/`:
- ✅ index.html (main app with history & end game features)
- ✅ manifest.json (PWA configuration)
- ✅ service-worker.js (offline support)
- ✅ create-icons.html (icon generator)

## 📱 3 Ways to Deploy & Install

---

## METHOD 1: GitHub Pages (RECOMMENDED - Permanent, Free)

### Step 1: Create Icons First
1. Double-click `create-icons.html` to open it in your browser
2. Click "Download 192x192 Icon"
3. Click "Download 512x512 Icon"
4. Save both files in the `scrabble-scorer` folder

### Step 2: Upload to GitHub
1. Go to https://github.com and sign up/login
2. Click the **"+"** button (top right) → **"New repository"**
3. Name it: `scrabble-scorer`
4. Make it **Public**
5. Click **"Create repository"**

### Step 3: Upload Files
On the new repository page:
1. Click **"uploading an existing file"** link
2. Drag these 5 files into the upload area:
   - index.html
   - manifest.json
   - service-worker.js
   - icon-192.png
   - icon-512.png
3. Click **"Commit changes"**

### Step 4: Enable GitHub Pages
1. In your repository, click **"Settings"** tab
2. Scroll down to **"Pages"** in the left sidebar
3. Under "Source", select **"main"** branch
4. Click **"Save"**
5. Wait 1-2 minutes

### Step 5: Get Your URL
Your app will be live at:
```
https://YOUR-USERNAME.github.io/scrabble-scorer/
```

### Step 6: Install on iPhone/iPad
1. Open **Safari** on your iPhone/iPad (MUST be Safari!)
2. Go to your GitHub Pages URL
3. Tap the **Share** button (square with arrow ↑)
4. Scroll down and tap **"Add to Home Screen"**
5. Edit name if desired, tap **"Add"**
6. 🎉 App icon appears on your home screen!

---

## METHOD 2: Netlify Drop (EASIEST - No GitHub Account)

### Step 1: Create Icons
Same as Method 1 - use `create-icons.html`

### Step 2: Deploy
1. Go to https://app.netlify.com/drop
2. Drag your entire `scrabble-scorer` folder into the upload area
3. Netlify instantly hosts it and gives you a URL like:
   ```
   https://random-name-12345.netlify.app
   ```

### Step 3: Install on iPhone/iPad
Same as Method 1, Step 6

**Note:** The URL stays active forever, but you can't update files without re-uploading.

---

## METHOD 3: Local Network (Testing Only - No Internet Needed)

### Option A: Using Node.js (If Installed)
1. Open Command Prompt
2. Navigate to folder:
   ```
   cd C:\Users\I050827\Desktop\scrabble-scorer
   ```
3. Run:
   ```
   npx http-server -p 8000
   ```
4. Find your laptop's IP address:
   - Run: `ipconfig`
   - Look for "IPv4 Address" (e.g., 192.168.1.100)

### Option B: Using Visual Studio Code
1. Install "Live Server" extension in VS Code
2. Right-click `index.html`
3. Select "Open with Live Server"
4. Get your laptop's IP address (see above)

### Connect from iPhone/iPad
1. Make sure iPhone/iPad is on the **same WiFi** as your laptop
2. Open Safari on iPhone/iPad
3. Go to: `http://YOUR-LAPTOP-IP:8000`
4. Follow install steps (Add to Home Screen)

**Limitation:** Only works when laptop is on and both devices are on same network.

---

## 🎯 RECOMMENDED PATH FOR YOU

**Use GitHub Pages (Method 1)** because:
- ✅ Free forever
- ✅ Works from anywhere (not just your home network)
- ✅ Easy to update (just upload new files)
- ✅ Professional URL you can share
- ✅ Reliable hosting

---

## 📋 Quick Checklist

- [ ] Open `create-icons.html` and download both icons
- [ ] Save icons as `icon-192.png` and `icon-512.png`
- [ ] Create GitHub account (if needed)
- [ ] Create new repository called `scrabble-scorer`
- [ ] Upload 5 files to repository
- [ ] Enable GitHub Pages in Settings
- [ ] Wait 1-2 minutes for deployment
- [ ] Open Safari on iPhone/iPad
- [ ] Visit your GitHub Pages URL
- [ ] Tap Share → Add to Home Screen
- [ ] 🎉 Enjoy your app!

---

## 🆘 Troubleshooting

**Q: "Add to Home Screen" doesn't appear?**
- Must use Safari browser (not Chrome)
- Make sure you're viewing the actual page, not a search result

**Q: Icons not showing after install?**
- Make sure `icon-192.png` and `icon-512.png` are uploaded
- Check file names are exactly right (lowercase, correct extension)

**Q: App won't work offline?**
- Visit the app once while online first
- Service worker needs initial load to cache files

**Q: GitHub Pages not working?**
- Wait a few minutes (can take up to 10 minutes)
- Check Settings → Pages shows "Your site is live at..."
- Make sure repository is Public, not Private

**Q: Want to update the app?**
- Just upload new files to GitHub
- They'll automatically deploy
- Users may need to refresh the page once

---

## 🎮 Using the App

Once installed:
1. Tap app icon on home screen
2. Select 2-4 players
3. Enter names (4 letters max)
4. Start scoring!
5. Use "📊 View Score History" to see all rounds
6. Use "🏁 End Game" to see final results with medals

**Features:**
- ✅ Auto-saves your game
- ✅ Works offline
- ✅ Undo button for mistakes
- ✅ Supports negative scores (final round)
- ✅ Running totals
- ✅ Complete score history

---

## 💡 Pro Tips

1. **Bookmark the URL** on your laptop for easy access
2. **Share the URL** with friends so they can install it too
3. **Update anytime** by uploading new files to GitHub
4. **Works on iPad** in both portrait and landscape
5. **No App Store** needed - installs directly from Safari

---

Need help? All files include detailed documentation:
- `README.md` - Complete technical documentation
- `QUICK-START.txt` - Quick reference guide
- This file - Deployment instructions

**Ready to deploy? Start with Method 1 (GitHub Pages)! 🚀**