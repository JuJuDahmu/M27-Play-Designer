# M27 Play Designer — Install (one time, about 30 minutes — most of it is FootballEditor's first load)

Offline only. Mods made with this app are for offline modes — never use them online.

## What you need
1. **Madden NFL 27** (PC).
2. **Football Mod Manager** — turns on the mods the app makes.
3. **FootballEditor** — used once to export your game's playbook files.

## 1. Install the app
1. Download `M27-Play-Designer-win64.zip` from the latest Release on GitHub:
   https://github.com/JuJuDahmu/M27-Play-Designer/releases/latest
2. Right-click the zip → **Extract All…** → pick a folder (for example `C:\Games\M27 Play Designer`).
3. Check that you see both a **locales** and a **resources** folder. If one is missing, the zip didn't fully extract: do step 2 again.
4. Open the folder and double-click **M27 Play Designer.exe**.
   - **"Windows protected your PC" / "Unknown publisher"** (blue SmartScreen box): this shows for apps that aren't code-signed (signing costs money every year). Click **More info** → **Run anyway**. You only see it the first time.
   - Only do this for the zip from the official GitHub Releases page above. Never run a copy someone re-uploaded somewhere else.
   - If your antivirus moves the .exe to quarantine: restore it and add the app folder as an exception. If you're unsure, scan the zip at virustotal.com first.

## 2. Export your playbook files (FootballEditor) — one time, about 15–30 minutes
The app ships with **no EA game files**. It builds everything from your own copy of the game, so you export Madden's playbook files once.

**Get the tools:** FootballEditor and Football Mod Manager come in one zip: https://github.com/Bowersrd/FootballAssetEditor_PublicRelease/releases/latest (download **FootballAssetEditor-…zip**, not the PluginSdk one). They're not made by this app's maker. Unzip it anywhere.

1. **Open FootballEditor.** The first time, it asks for your game: pick `Madden27.exe` in your Madden NFL 27 install folder (EA app: usually `C:\Program Files\EA Games\Madden NFL 27`). The first load builds a cache — it can take 10–30 minutes. Let it finish.
2. On the left, find the **Data Explorer** (the folder tree).
3. Open **football** → **gameplay**. You'll see a folder called **playbooks**.
4. **Right-click `playbooks` → Export.**
   - If it asks for a format, choose **.bin** (not .json / .png).
   - Pick an **empty** folder, for example `C:\Games\M27 Export` (make a new folder).
5. Wait until it finishes. It writes a few thousand files (a few hundred MB) — that's normal.
6. Check it worked: inside your folder there should be `football\gameplay\playbooks\...`

**Common mistakes**
- Exporting only one sub-folder (like GameSheets). Export the whole **playbooks** folder.
- Exporting into a folder that already has other stuff in it. Use an empty one.
- Exporting as JSON. Choose **.bin**.
- In the app, picking a folder *inside* the export. Pick the folder you exported **into** (the app also accepts the `football` or `playbooks` folder inside it).

## 3. First-run setup (inside the app)
The setup screen opens by itself the first time.
1. **Mods folder** — where your .fbmod files go (default: Documents\M27 Play Designer\Mods).
2. **Designs folder** — where your playbooks are saved (default: Documents\M27 Play Designer\Designs).
3. **Your Madden saves folder** — found automatically (also when Documents is in OneDrive). If it says "Not found", start Madden 27 once, or click **Change…** and pick `Documents\Madden NFL 27\saves`.
4. **Your game files** — click **Choose folder…** and pick the folder you exported into in step 2. The app checks it and tells you if anything is missing.
5. **Team logos** — optional (coming in a later update).
5. Click **Finish setup**.

Run it again any time: **⚙ Settings → Run setup again**.

**After a Madden update:** export the playbooks folder again (step 2), then run setup again. If your game files don't match the Madden version the app was built for, the app shows a yellow **⚠ Madden update?** warning on Home and before Export. Then check for an app update, and test on a TEST playbook name until it's confirmed working.

## 4. Make a play and use it in Madden
1. Home → open a playbook (or **+ New playbook**). Draw your plays.
2. Click **Export** → the mod is saved in your Mods folder and your playbook goes into your Madden saves. If a playbook with that name was already there, the old one is backed up in `Designs\_madden_save_backups` first.
3. Football Mod Manager → add the .fbmod → turn it on → launch Madden.
4. Use the playbook in an **offline** mode.

## Updates
When a new version is out, the app asks you when you open it. Click **Restart now** to install it, or **Later** to wait. Your playbooks and settings are kept.

If the update needs more game files, the app gets them from your export folder by itself.

**DO NOT DELETE YOUR EXPORT FOLDER. THE APP NEEDS IT FOR UPDATES.**

## Problems?
- "That folder doesn't have the playbooks export in it" → export the whole **playbooks** folder (step 2) and pick the folder you exported *into*.
- "N game files are missing" → the listed folders weren't exported; export the playbooks folder again.
- "ffmpeg.dll was not found" → the zip didn't fully extract, or the .exe was moved out by itself. Extract the whole zip again and open the app from that folder. Don't download ffmpeg from a website.
- "That's your Madden saves folder" → pick the folder you exported into from FootballEditor, not Documents\Madden NFL 27.
- Game crashes → turn off all mods except one, and report it with the playbook file (.json from your Designs folder).
- **Report a problem** (Home or ⚙ Settings) copies the app version, recent errors and your last steps. Paste it into a GitHub issue and add what you were doing.
