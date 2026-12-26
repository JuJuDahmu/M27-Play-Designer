# Gridiron Forge: Install

Offline only. Never use mods made with this app online.

## What you need
1. **Madden NFL 27** and/or **EA SPORTS College Football 27** (PC). You only need the game you want to make plays for.
2. **Football Mod Manager**: turns on the mods the app makes.
3. **FootballEditor**: used once per game to export its playbook files.

Football Mod Manager and FootballEditor come in one zip, and they're not made by this app's maker: https://github.com/Bowersrd/FootballAssetEditor_PublicRelease/releases/latest (download **FootballAssetEditor-…zip**, not the PluginSdk one).

## 1. Install the app
1. Download `Gridiron-Forge-win64.zip` from https://github.com/JuJuDahmu/M27-Play-Designer/releases/latest
2. Right-click the zip → **Extract All…** → pick a folder, like `C:\Games\Gridiron Forge`.
3. Check that you see both a **locales** and a **resources** folder. If one is missing, extract again.
4. Double-click **Gridiron Forge.exe**.
   - **"Windows protected your PC"**: the app isn't code-signed, so Windows warns you the first time. Click **More info** → **Run anyway**. Only do this for the zip from the official GitHub page above.
   - If your antivirus moves the .exe to quarantine, scan the zip at virustotal.com before you restore it.

**Had M27 Play Designer before?** It's the same app. Your playbooks, folders and settings are kept.

## 2. Export your playbook files (once per game, about 15 to 30 minutes)
1. Make a new **empty** folder for each game, like `C:\Madden Export` or `C:\CFB Export`. Don't mix the two games in one folder.
2. Open **FootballEditor** and pick your game's .exe in the folder where the game is installed. The first load can take 10 to 30 minutes.
3. In the **Data Explorer** (left), open **football** → **gameplay**.
4. Right-click the whole **playbooks** folder → **Export** → choose **.bin** → pick your new folder.
5. When it's done, that folder has `football\gameplay\playbooks\...` in it.

**Common mistakes**
- Exporting only one sub-folder (like GameSheets). Export the whole **playbooks** folder.
- Exporting into a folder that already has other stuff in it. Use an empty one.
- Exporting as JSON. Choose **.bin**.
- In the app, picking a folder *inside* the export. Pick the folder you exported **into**.

## 3. First-run setup
1. Open the app and pick **Madden NFL 27** or **College Football 27**. Each game has its own setup, playbooks and colors.
2. Check the Mods, Designs and saves folders. If the saves folder says "Not found", start the game once, or click **Change…**.
3. Under **Your game files**, click **Choose folder…** and pick the folder you exported that game into.
4. Click **Finish setup**. The app adds the team playbooks. This can take a few minutes.

For the other game: **Main menu** → pick it → do its setup.

**DO NOT DELETE YOUR EXPORT FOLDERS. THE APP NEEDS THEM FOR UPDATES.**

**After a game update:** export that game's playbooks folder again, then **⚙ Settings → Run setup again**.

## 4. Make a play and use it
1. Home → **+ New playbook**, or open a base game playbook and click **Copy** on a play you like.
2. Click **Export**. The mod goes to your Mods folder and the playbook goes to your game's saves. If a playbook with that name was already there, the app backs up the old one first.
3. Football Mod Manager → add the .fbmod → turn it on → start the game from there.
4. Pick your playbook in an **offline** mode. Use one playbook mod at a time.

## Updates
When a new version is out, the app asks you when you open it. Click **Restart now** to install it, or **Later** to wait. Your playbooks and settings are kept.

## Problems?
- "That is your Madden export" (or College Football): you picked the other game's folder.
- "N game files are missing": export the whole **playbooks** folder again.
- "ffmpeg.dll was not found": extract the whole zip again and open the app from that folder. Don't download ffmpeg from a website.
- The game crashes: turn off all mods except one, then report it with your playbook file from the Designs folder.
- **Report a problem** (Home) copies what I need to help you. Paste it into a GitHub issue.
