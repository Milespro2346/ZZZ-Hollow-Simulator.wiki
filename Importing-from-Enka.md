# Importing from Enka

Enka Network keeps a public copy of the Agent Showcase on your in-game profile. ZHS can read it by UID and bring in those agents and the discs they wear, so you don't have to type them in by hand.

## Before you start

- In the game, put the agents you want in your profile's **Agent Showcase**. The import reads up to six showcase agents and the discs each one has equipped.
- Make sure you have your **UID**, the 8 to 10 digit number on your in-game profile.
- Enka refreshes a profile every few minutes. If you've just changed your showcase, give it a moment.

## Import your showcase

1. Open **Agents** in the left nav and press **Import from Enka**. (The same screen is the **Import from Enka** tab of **New agent**, and the shortcut on Home's first-run list, and the **Go to Agents** button under Settings → Enka Network.)
2. Type your UID into the **UID** box.
3. Press **Fetch showcase**. Nothing is saved yet. The app shows a preview of every showcase agent.

![The Import from Enka tab with a UID typed in](images/importing-from-enka-uid.png)

4. Look at each agent's row. The dropdown on the right says what the import will do with that agent:
   - **Equip to** an agent on your roster. The best match is at the top, labelled how it was found: “matched by in-game ID”, “matched by name” or “wears these discs”.
   - **Create** the agent, if it isn't on your roster yet. (This is greyed out if the app can't create it, and the row says why.)
   - **Import discs unequipped** keeps the discs but doesn't tie them to an agent.
   - **Skip this agent** leaves it out.
5. Under each agent is its list of discs, one line per partition, each marked **New**, **Upgraded**, **Already here** or **Skipped**. A short count sums them up.
6. Press the **Import** button at the bottom. It's labelled with what it will bring in, for example “Import 12 discs”.

![The preview after Fetch showcase: three agents, their changes, disc lines and the Import button](images/importing-from-enka-preview.png)

The agents and UID in this picture are made up.

A copy of your database goes to the backups folder before anything is written, and the result line tells you where it is.

## What's imported

For each agent you import:

- **Level, Mindscape and Core Skill rank**. For an agent already on your roster, the preview shows the change (for example “Level 50 → 60” or “Core skill C → F”).
- **The active W-Engine.** It becomes the agent's counted W-Engine, and is added to the agent if it wasn't there. Others the agent holds stay, switched off.
- **The equipped discs**: set, partition, main stat, level and substat rolls. Discs are matched by the game's own per-disc ID, so importing the same showcase again updates discs in place instead of duplicating them. A disc you've levelled up in the game shows as **Upgraded**.
- **The in-game ID.** The agent is linked to it, so the next import matches by ID however you've named the agent.

Equipping follows the game. The disc goes on the agent, and if that agent already wears a different disc in the partition, it comes off. It stays in your discs. A disc that was on another agent in ZHS moves.

A new agent made by an import gets the level, Mindscape and Core Skill rank it has in the game, and is linked to the agent catalogue when the catalogue has that agent. It doesn't get base stats: HP, ATK and DEF start at 0 until you fill them in (see below).

## What isn't imported

- **Stat values.** The app doesn't read the game's numbers. It rebuilds disc stats from the substat rolls instead.
- **Discs that aren't S-rank.** The app only tracks S-rank discs, so an A-rank or B-rank disc is marked **Skipped** with its reason.
- **Discs from sets the app doesn't know**, or with a stat it doesn't know. They're **Skipped**, and the line says what's missing. For a new disc set, add it under Game Data (**Check for new game data** can do this), then fetch again.
- **A W-Engine that isn't in Game Data.** The row warns that it's left off. The app also doesn't change a W-Engine's Overclock. If the game's Overclock differs from the one in Game Data, a note says so and you change it under Game Data → W-Engines.
- **Agents outside your showcase**, and the discs on them. Enter those by hand (see [Discs](Discs)).
- **Everything else about the build**: set targets, priorities, caps and breakpoints, modifiers and Team buffs. Set these up on the agent (see [Agents and builds](Agents-and-builds)).

## What to check afterwards

1. Read the result line. It says how many discs were new, updated or already up to date, how many were equipped or unequipped, and which agents were created or had their level, Mindscape or Core Skill changed.
2. Open the agents you imported. Check the disc ring and the W-Engine panel against the game.
3. For an agent the import created, open **Edit** and look at the gaps. Its base stats are empty (the **Stats** tab says “HP, ATK and DEF are all 0”), and it has no set targets. If the agent is in the catalogue, **Stats** → **Base stats** has a **From catalogue** button that fills the base stats for the level you pick. Set targets are yours to add.
4. Look over **Discs** for anything marked Skipped that you want to enter by hand.
5. If something looks wrong, the backup copy of your database is in the backups folder. See [Backups, updates and troubleshooting](Backups-updates-and-troubleshooting).

## What's sent online

Press **Fetch showcase** and the app makes one request:

- **Where:** `https://enka.network/api/zzz/uid/` followed by your UID.
- **What it carries:** the UID in the address, and a User-Agent header that names the app and its version, plus the link to the project's GitHub page. That's all. Nothing else from your database goes with it: no agents, discs, names or settings.
- **What Enka sees:** your UID and, like any website you visit, your IP address.
- **When:** only when you press **Fetch showcase**. The app never fetches on startup or in the background. The **Import** button doesn't go online. It only writes to your own database.

The app checks the UID is 8 to 10 digits before it sends anything. It saves the UID on your machine so the box is filled in next time.

To stay polite to Enka, the app waits 10 seconds between requests and stops after 30 requests in one run, until you restart it. If Enka asks it to slow down, the app waits and does not retry on its own.

### Turn it off

Settings → Enka Network has the switch **Allow requests to Enka Network**. Switch it off and **Fetch showcase** is disabled. The switch is app-wide, so it also stops the agent catalogue and patch data downloads. It's the same switch on the Import from Enka form.

### Other things that use Enka

**Check for new game data** (on the Game Data screen) is a separate button. It downloads five files from Enka Network's published game data on GitHub, and sends nothing about you. Adding a new disc set from it also downloads that set's icon from enka.network.

## Good to know

- If the notice says Enka's copy is the same as when you last fetched it, nothing changed on their side yet. Wait a few minutes and fetch again.
- An empty showcase gives an error. Add agents to your showcase in the game and try again.
- A UID that Enka doesn't know gives “No player with that UID”. Check the number on your in-game profile.
- Enka can be under maintenance when the game is. Try again later.
