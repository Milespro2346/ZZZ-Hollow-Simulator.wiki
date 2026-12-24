# Backups, updates and troubleshooting

How to update ZHS, keep your data safe, move to a new PC, and get help when something goes wrong. ZHS keeps the program and your data in separate folders, so updating or reinstalling the app never touches your agents, discs or images.

## Update ZHS

ZHS never checks for updates on its own. You ask, and it only goes online when you do.

1. Open Settings → About.
2. Under **Updates**, click **Check for updates**. It asks GitHub for the latest release.
3. If a newer version exists, the notice shows its number and release date. Click **Update now**.
4. A progress line follows the download. When it finishes, ZHS closes, the installer runs and the new version starts. Your data is kept.

![The Updates tray after Check for updates, with Update now and Open release page](images/backups-update-now.png)

The version numbers in this picture are made up.

If **Update now** isn't offered or fails, click **Open release page** and download the installer from there.

The first time the new version starts, it updates your database. Before it does, it saves a copy (see [Automatic database copies](#automatic-database-copies)).

## Download the starter kit

A release install has no artwork in it. The starter kit holds the icons for agents, W-Engines and disc sets, and the card backgrounds. It downloads separately, only when you ask.

1. On Home, click **Download starter kit** in the notice. If you can't see it, go to Settings → About and find the **Starter kit** tray.
2. Watch the progress line. **Pause** stops it, and **Resume** picks up where it stopped. If it fails, click **Try again**.
3. When it says **Done**, the images are in your asset library.

![The Starter kit tray on an install without the kit](images/backups-starter-kit.png)

**Check for updates** also tells you whether this version's kit has images your asset library is missing. If it has, the notice gets a **Download** button. Images you have deleted from the library are not downloaded again. If you close the offer on Home with the cross, Settings → About still has it.

## Where your data lives

| Folder | What's in it |
| --- | --- |
| `%LOCALAPPDATA%\ZZZ Hollow Simulator\` | The program: `disc-archive.exe` and the uninstaller. None of your data is kept here. |
| `%APPDATA%\app.zhs.hollow-simulator\` | Your data. Settings → Diagnostics → Data folder → **Open folder** opens it. |
| `%LOCALAPPDATA%\app.zhs.hollow-simulator\` | The app window's cache. Nothing you'd miss if it went. |

Inside the data folder:

- `disc-archive.db`: the database. Your agents, discs, builds, game data and settings.
- `asset-library\`, `agent-art\`, `disc-set-art\`, `w-engine-art\`: your images, including the starter kit if you have downloaded it.
- `asset-thumbs\`: thumbnails. ZHS makes them again if they go.
- `art-downloads\`: starter kit downloads that are paused or were interrupted.
- `backups\`: copies of the database. ZHS makes them automatically, and you can make your own.
- `logs\app.log`: the log file for bug reports.

Your own installation may look slightly different if you changed folders during install.

## Automatic database copies

ZHS copies the database into `backups\` before anything that could overwrite it:

- `pre-migration_v<old version>_<time>.db`: before each database update, which happens the first time a new version starts. The newest 5 are kept and older ones are deleted. If an update fails, the startup screen points to the folder.
- `pre-enka-import_<time>.db`: before an Enka import is applied. This is your way back if an import brings in something you didn't want.
- `pre-restore_<time>.db`: before **Restore from backup…**, so an accidental restore can be undone.
- `pre-repair_<time>.db`: before **Repair built-in data** on the startup screen.

Only the `pre-migration` copies are ever deleted. These copies hold database data only, not images.

To go back to one, close ZHS, then copy the copy you want into the data folder as `disc-archive.db`, replacing the one there. Anything you changed since that copy was made is lost.

## Back up and restore

Nothing is exported automatically, so back up whenever you want a safety copy.

1. Open Settings → Backup and restore.
2. Under **Export**, click **Export backup…** and pick where to save the `.zip`.
3. When it finishes, the screen says where it went and how many images are inside. **Last exported** shows the date.

![Settings, Backup and restore, with the Export and Restore trays](images/backups-export-restore.png)

The backup holds the database and every image it uses, starter kit included, so it can be large. It does not include the log, the `backups\` folder or thumbnails.

To restore:

1. Open Settings → Backup and restore.
2. Under **Restore**, click **Restore from backup…** and pick the `.zip`.
3. Read the confirmation, then click **Restore**.
4. ZHS saves a copy of your current database to `backups\`, swaps in the backup and reloads.

Restore replaces your agents, discs, game data and settings with the backup's. Its images are added to your art folders. Nothing you already have is deleted. A backup from an older version is brought up to date. A backup from a newer version needs you to update ZHS first.

**Database only (.db)…** in the same panel is a raw copy of the database with no images. It isn't a full backup, and **Restore from backup…** only takes a `.zip`, so it can't read it. To go back to a `.db` copy, close ZHS and put it in the data folder as `disc-archive.db`, as described under [Automatic database copies](#automatic-database-copies).

## Move to a new PC

Either of these keeps everything:

- **Export a backup.** Export it on the old PC, install ZHS on the new one, then use **Restore from backup…** with the `.zip`.
- **Copy the data folder.** Close ZHS, copy `%APPDATA%\app.zhs.hollow-simulator\` somewhere safe, and put it back in the same place on the new PC before you start ZHS there.

## Uninstall

Open Windows Settings → Apps and remove ZZZ Hollow Simulator. The uninstaller removes the program, then asks what to do with your data:

- **Keep everything** (picked by default): nothing in the data folder is deleted. If you install again, you carry on where you left off.
- **Delete everything except the backups folder**: deletes the data folder but keeps `%APPDATA%\app.zhs.hollow-simulator\backups`.
- **Delete everything**: deletes the data folder, including `backups\`, and the app's cache.

Either delete choice asks once more before it deletes anything. Backups you exported as `.zip` are never touched, wherever you saved them. Delete those yourself if you want them gone.

## If ZHS won't start

If the database fails its check at start-up, ZHS shows a **Startup failed** screen instead of the app, with what it found.

- **Repair built-in data**: shown when the game data that ships with the app is missing. It puts the missing game data back as it came with the app. It only fills a built-in table that is empty or gone, and never touches one that still has rows, so everything you added or edited is kept, including formulas and enemy presets under Calculations. It saves a copy first (`pre-repair_<time>.db`). If the app opens afterwards, you're done.
- **Open the download page**: shown instead of Repair when the database can't be repaired: some updates to it didn't apply, so reinstalling the current version runs them again. (It's also on the newer-version screen below.)
- **Copy details**: copies a technical report to paste into a bug report.

The screen's text names what it found and where the copy was saved, and says what to try next.

![The Startup failed screen when built-in game data is missing](images/backups-startup-failed.png)

If you see **Your data needs a newer version of ZZZ Hollow Simulator**, the database was saved by a newer version than the one you have. Open the download page and install the newer one. To stay on the older version, restore an automatic copy from `backups\` as described above. You lose what you changed since that update.

If the app opens but something looks off, open Settings → Diagnostics. **Start-up checks** shows what the app checked. **Run a full check** reads the whole database for damaged pages and records that point at something deleted.

## Report a bug

Bugs and feedback go in the [ZHS Discord server](https://discord.gg/xfZhzvyCV2).

1. Open Settings → Diagnostics → Report a bug.
2. Click **Copy diagnostics**, and paste the text into your message.
3. Next to **Log**, click **Show in folder**. File Explorer opens with `app.log` selected. Attach it to your message.
4. Say what you were doing when it went wrong.

![The Report a bug tray in Settings, Diagnostics](images/backups-report-a-bug.png)

The copied text and the log leave out your Windows user name. The log is at `%APPDATA%\app.zhs.hollow-simulator\logs\app.log` if the button doesn't work. It is created when ZHS starts, so restart the app if it isn't there.

You can also use **Open Discord invite** on that screen, or in Settings → About.

## Good to know

- The release installer is unsigned, so Windows shows a SmartScreen warning the first time you run it. The [README](https://github.com/Milespro2346/ZZZ-Hollow-Simulator#installing) says how to get past it.
- ZHS only goes online when you ask: an Enka import, Check for updates, Update now, the starter kit download and game data downloads. Settings → Enka Network turns the Enka requests off.
- More short answers are in the [FAQ](FAQ).
