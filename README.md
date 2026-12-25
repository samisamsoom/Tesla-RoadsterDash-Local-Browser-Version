# Tesla Roadster Dash Local Browser Version
a fanmade local copy of Roadsterster Dash (for (ONLY LOCALLY) modding and testing purposes)

do NOT mistake me for the creator of Roadster Dash, i am not stealing their work , i simply am allowing you to play the game locally

the original (non local) version is here: https://roadsterdash.com/


# 🚗 Roadster Dash – Local Setup & Mod Menu

Welcome to the Roadster Dash local setup!

This project lets you switch between different versions of Roadster Dash, including the original game, a Local Account Only version, and a version with a Mod Menu.

The idea is to give you more control over how you play, with the ability to launch the game locally, use cheats, and play offline.

## 📌 What this project is (and isn't)

**✅ What it IS:**
- A way to run Roadster Dash locally through your browser.
- A version switcher for Original, Local Account Only, and Mod Menu.
- A way to test cheats and features locally.
- An option for playing offline, without relying on an internet connection.

**❌ What it ISN'T:**
- A modification to the original online game servers.
- A cloud-based backup or save system.
- A guarantee that scores and progress will always be tracked correctly.
- A way to preserve progress made while using cheats.

## ⚠️ Important gameplay notes

A few things to keep in mind before playing:

- 🎮 **Cheats and progress:** When you enable a cheat, your progress does NOT save. Keep that in mind before using the Mod Menu.
- 🌐 **Offline play:** You can play the game completely offline using the local server.
- 📊 **Score tracking:** Offline score tracking is quite buggy. Scores may behave unexpectedly or fail to reflect your actual gameplay, so don't rely on them being accurate.

---

## 🚀 Getting started
1. run `settings.bat` 

2. Select `1` for the **Original Version** (no Modifications!), `2` For **Local Only** (the only modification is that almost all features are unlocked like the store), `3` for **Mod Menu** 🎮

3. Once you've chosen your mode, close the settings window.
4. Open `run.bat`.
5. The game should launch in your browser at `http://localhost:8000`.

Press F8 to open the mod menu.

### 🛑 Stopping the local server

To stop the server, simply press `Ctrl + C` in the server window.

### 🔄 Seeing an older/ Different game version (or build)?

Press `Ctrl + F5` to force-refresh the browser and load the latest changes.

---

## ⚙️ Data options

There's more to `settings.bat` than just switching game modes. It also includes a few data-management options:

- 🧹 Reset trainer settings.
- 👤 Reset the local game profile.
- 💥 Delete ALL local Roadster Dash data.

Each reset option is separate, so you can reset exactly what you need without wiping everything.

## 📁 Folder layout

Here's what everything does:

- `game_build` - contains the currently active game files.
- `game_build/_versions` - stores the saved **Original**, **Local Account Only**, and **Mod Menu** versions.
- `settings.bat` - lets you switch between versions and access the data tools.
- `run.bat` - starts the local server and launches the game in your browser.
- `mode-switch.ps1` - handles copying the selected version into the active game build.

## 📝 A few things worth knowing

- ✅ The **Original** version is kept completely separate from the modified versions.
- 💾 Local data stays on your device. It's NOT a cloud backup.
- 🎮 The Mod Menu is intended for local testing and personal offline play.
- 🔙 Want the normal game experience back? Just select **Original** in `settings.bat`.
- 🔧 Something looking a little off after switching versions? Restart `run.bat`, then hit `Ctrl + F5`.

**And that's pretty much it!** You're all set. Enjoy Roadster Dash! 🚗💨
