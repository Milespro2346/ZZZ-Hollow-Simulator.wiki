# FAQ

Short answers to common questions about ZHS. Each one links to the page with the full story.

## Windows says “Windows protected your PC”. Is the installer safe?

That's Microsoft Defender SmartScreen. It appears because the installer isn't code-signed. It doesn't mean anything was found in the file. Select **More info**, then **Run anyway**. Each release also lists the installer's SHA-256 hash if you'd like to check your download. The steps are in the [README](https://github.com/Milespro2346/ZZZ-Hollow-Simulator#windows-protected-your-pc), and [Getting started](Getting-started) walks through the install.

## Is ZHS official?

No. ZHS is an unofficial, fan-made companion app, not affiliated with or endorsed by HoYoverse. It's free, non-commercial and made by one person. Its source code is public on GitHub.

## Does ZHS read my game or log in to my account?

No. It never touches the game or your account. Everything in ZHS is what you enter yourself, plus whatever you pick to import from Enka. See [Importing from Enka](Importing-from-Enka).

## Does it work offline? What does it send online?

It works offline. The app only goes online when you ask it to: fetching a showcase from Enka Network (which sends your UID), downloading the starter kit, checking for updates and installing one. Your agents and discs are never uploaded. **Settings → Enka Network** has a switch that stops every request to Enka.

## Where is my data, and how do I back it up?

Your data is in `%APPDATA%\app.zhs.hollow-simulator\`, separate from the program, so updating or reinstalling doesn't touch it. **Settings → Diagnostics → Data folder → Open folder** takes you there. The app also copies the database before anything that could change it. For a backup you can keep or move to another PC, use **Settings → Backup and restore**. See [Backups, updates and troubleshooting](Backups-updates-and-troubleshooting).

## Why are the icons and card backgrounds missing?

The installer carries no art. Download the starter kit from the notice on Home, or from **Settings → About → Starter kit**. If you hid the Home offer, the Settings copy is still there. See [Getting started](Getting-started).

## Why did the Enka import only bring in some of my agents?

Enka's public profile only holds the agents in your in-game Agent Showcase, up to six, and the discs they're wearing. Agents outside the showcase, and the discs they wear, need entering by hand. Enka also takes a few minutes to refresh, so a change you just made in the game may not show yet. See [Importing from Enka](Importing-from-Enka).

## Why is a damage number different from what I see in the game?

The Damage calculator gives a rough estimate from an agent's stats. It isn't a combat simulator, and it leaves some in-game details out. Treat it as a way to compare builds with each other, not as an exact prediction. See [Damage calculator and Calculations](Damage-calculator).

## The app says it couldn't finish starting up. What now?

Read the message on the screen first, since it says what went wrong. If it offers **Repair built-in data**, select it. This restores the game data that ships with the app, and it copies your database first. If it says your data needs a newer version, install the latest release from the download page. If neither helps, select **Copy details** and paste them into a bug report in the [Discord server](https://discord.gg/xfZhzvyCV2). See [Backups, updates and troubleshooting](Backups-updates-and-troubleshooting).
