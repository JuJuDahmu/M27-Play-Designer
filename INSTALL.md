# M27 Play Designer — Install (one time, ~10 minutes)

Offline only. Mods made with this app are for offline modes — never use them online.

## What you need
1. **Madden NFL 27** (PC).
2. **Football Mod Manager** — turns on the mods the app makes.
3. **FootballEditor** — used once to export your game's playbook files.

## 1. Install the app
1. Download `M27-Play-Designer-vX.Y.zip` from the latest Release on GitHub:
   https://github.com/JuJuDahmu/M27-Play-Designer/releases/latest
2. Right-click the zip → **Extract All…** → pick a folder (for example `C:\Games\M27 Play Designer`).
3. Open the folder and double-click **M27 Play Designer.exe**.
   - **"Windows protected your PC" / "Unknown publisher"** (blue SmartScreen box): this shows for apps that aren't code-signed (signing costs money every year). Click **More info** → **Run anyway**. You only see it the first time.
   - Only do this for the zip from the official GitHub Releases page above. Never run a copy someone re-uploaded somewhere else.
   - If your antivirus moves the .exe to quarantine: restore it and add the app folder as an exception. If you're unsure, scan the zip at virustotal.com first.

## 2. Export your playbook files (FootballEditor)
The app ships with **no EA game files**. It builds everything from your own copy of the game.
1. Open **FootballEditor** and load Madden 27.
2. In the Data Explorer go to `football › gameplay`.
3. Right-click the **playbooks** folder → **Export** → choose an empty folder (for example `C:\Games\M27 Export`).
4. Wait until it finishes.

## 3. First-run setup (inside the app)
The setup screen opens by itself the first time.
1. **Mods folder** — where your .fbmod files go (default: Documents\M27 Play Designer\Mods).
2. **Designs folder** — where your playbooks are saved (default: Documents\M27 Play Designer\Designs).
3. **Your game files** — click **Choose folder…** and pick the folder you exported into in step 2. The app checks it and tells you if anything is missing.
4. **Team logos** — optional (coming in a later update).
5. Click **Finish setup**.

Run it again any time: **⚙ Settings → Run setup again**.

**After a Madden update:** export the playbooks folder again (step 2), then run setup again. If your game files don't match the Madden version the app was built for, the app shows a yellow **⚠ Madden update?** warning on Home and before Export. Then check for an app update, and test on a TEST playbook name until it's confirmed working.

## 4. Make a play and use it in Madden
1. Home → open a playbook (or **+ New playbook**). Draw your plays.
2. Click **Export** → the mod is saved in your Mods folder.
3. Football Mod Manager → add the .fbmod → turn it on → launch Madden.
4. Use the playbook in an **offline** mode.

## Updates
When a new version is out, the home screen shows **Update available** → **Download**. Extract the new zip over the old folder (your playbooks and settings are kept).

## Problems?
- "That folder doesn't have the playbooks export in it" → export the whole **playbooks** folder (step 2) and pick the folder you exported *into*.
- "N game files are missing" → the listed folders weren't exported; export the playbooks folder again.
- Game crashes → turn off all mods except one, and report it with the playbook file (.json from your Designs folder).
- **Report a problem** (Home or ⚙ Settings) copies the app version, recent errors and your last steps. Paste it into a GitHub issue and add what you were doing.
