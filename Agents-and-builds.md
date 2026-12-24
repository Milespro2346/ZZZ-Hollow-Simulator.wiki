# Agents and builds

Agents is where you keep your roster and set up each build: which discs and W-Engine an agent wears, what it is chasing (set targets, caps and breakpoints) and which bonuses count. This page walks through the roster, adding an agent and the agent card.

## Find your way around the roster

Open **Agents** in the left nav. Every agent you track is a tile, grouped by element.

![The Agents roster in banner density, grouped by element, with the search, filter, grouping and density controls above the tiles](images/agents-and-builds-roster.png)

- **Search.** Type in the search box to narrow tiles by name. Press `/` to jump to it, and Escape to clear it.
- **Filter.** The Filter button opens a panel with Element and Specialty chips (pick several to widen the match within a row; the rows combine). It also holds two switches: **Show archived** and **Include fictional**. Everything you switch on shows as a chip beside the button. **Clear all** removes current filters.
- **Group by.** Element, Specialty or None.
- **Density.** **Banner** shows splash art tiles. **Compact** shows slim strips, so more agents fit on screen.
- **What a tile shows.** The agent's art, name and rank, a build fit badge, and a gap count (for example “2 gaps”) when parts of the setup are still missing. Filling a gap in, or marking its section **Not needed** (see below), takes it off the count. Each tile has a pin button, and hovering over it shows Duplicate agent and Archive agent buttons too.

### Put the roster in your own order

Drag a tile to move it. Tiles swap as you pass over them, and the new order is saved when you let go. A tile only moves within its own group, such as one element, and passing over a tile in another group does nothing, so switch **Group by** to None if you want one list. Dragging is switched off while a search is active, because the matches are only part of the list.

**Reset sort** puts every tile back in alphabetical order. It asks first, because it throws away your manual order.

![The Agents roster in compact density with no grouping, one slim strip per agent](images/agents-and-builds-roster-compact.png)

## Add an agent

Pick **New agent** at the top right of the roster. A drawer opens with three tabs.

![The New agent drawer on the Template tab with an agent picked from the catalogue](images/agents-and-builds-new-agent-template.png)

### From the catalogue (Template)

1. Open the **Template** dropdown and pick an agent. Agents already on your roster carry an “On roster” tag. You can still make a second copy.
2. Set **Level**, **Promotion** and **Core skill**. **Promotion** follows the level and only offers a choice at a level on a boundary, such as 40 or 50. The stats they give show below.
3. Press **Create agent**.

The name, rank, element, specialty, art and base stats all come from the template. The Core Skill bonus goes on the agent's Core Skill card at the rank you picked, so you can change the rank later and the stats follow.

If the Template list is empty, press **Load the built-in catalogue** and the agents shipped with the app will be added.

### By hand (Advanced)

Use this for an agent that isn't in the catalogue, or for a made-up one.

1. Switch to the **Advanced** tab.
2. Fill in **Name** and **Rank**. Pick **Element** and **Specialty**. A **Tag** is optional.
3. Turn on **Fictional agent** if it is a made-up agent. Fictional agents are left out of scoring and hidden from lists unless you switch on **Include fictional**.
4. Optionally add art. The accent colour can be sampled from it.
5. **Paste stats** fills in the form and the base stats from copied text. This is optional.
6. Press **Create agent**.

Once an agent is created, the drawer turns into that agent's Identity editor, where you can carry on filling in details.

### From your in-game showcase

The second tab, **Import from Enka**, reads agents and discs from the game. See [Importing from Enka](Importing-from-Enka).

## The agent card

Click a tile to open that agent. The agent card shows the build at a glance:

![A fully built agent's card in the Base stat view: nameplate, stats, the ring of six equipped discs and the W-Engine in the middle](images/agents-and-builds-agent-card.png)

- The **nameplate**: name, rank, specialty, element, level (LV) and Mindscape (M).
- The **Stats** panel. The **Base / Combat** switch changes what it shows. Base is what the game's agent screen shows. Combat is the live total: base stats, W-Engine, discs, set effects and every modifier you've switched on. Under it, **Primary** and **Secondary** count the substat rolls on the equipped discs, and the fit badge shows the build's total fit.
- The **disc drive**: a ring of the six partitions. Each filled partition shows its set icon and the disc's fit. A small “!” means that disc can't reach a breakpoint you've set, so a better one is worth farming. The W-Engine sits in the middle with its Overclock (OC).
- A **plate** for each equipped disc, with its main stat and substats. The star mark on a plate is the disc's favourite level. Click it to change it.

The toolbar above the card has four buttons:

- **Edit** opens the editor drawer.
- **Damage** opens the damage estimate. See [Damage calculator](Damage-calculator).
- **Export** copies or saves the card, or exports the build. See [Sharing agent cards](Sharing-agent-cards).
- **More actions** (the three dots) holds Pin to nav, Duplicate and Archive.

**Back to roster** is above the card.

## Equip discs

1. Click a partition on the ring (or its plate). The drawer opens on that partition with a list of candidate discs. **Equipped now** is at the top as a reference, and each candidate shows how its fit compares to the equipped disc.
2. Click a candidate to open the comparison, then press **Equip**. Or skip the comparison and drag the candidate onto the matching partition on the ring.
3. The **Candidates / All discs** switch changes the list. Candidates are discs from the agent's set targets. All discs lists everything you own for that partition, with set-target matches first.
4. **New disc** in the same row adds a disc without leaving the agent and works the same way as the interface in **Discs** or **Farming**.

If the disc is on another agent, you'll be asked first. **Swap discs** trades it for the disc this agent has in that partition. **Unequip only** takes it off the other agent without equipping it here. Either one shows an **Undo** toast.

The drawer's **Discs** tab has an **All** view with every partition at once, including a total fit and an **Unequip** button for each disc. For adding and editing the discs themselves, see [Discs](Discs).

![The agent drawer on the Discs tab, partition 6, with a candidate disc compared against the equipped one and the Equip button at the top](images/agents-and-builds-equip-compare.png)

## Equip a W-Engine

1. Open **Edit**, then **Stats**, then the **W-Engine** tab.
2. Press **Add W-Engine**, pick one from the **W-Engine** list and press **Add**. If it isn't in Game Data yet, press **New** beside the list to register it.
3. The **Counted in stats** row picks which held W-Engine counts, or **None**.

One W-Engine counts at a time. The **W-Engine** panel under the agent card has a switch for each one, so you can flip between them without opening the editor. The edit button on a W-Engine opens its name, rank, Overclock, stats and art. 

IMPORTANT NOTE: Those stat lines belong to the W-Engine, so changing them changes it for every agent holding it.

## Set up a build

The **Edit** drawer has five tabs: **Identity**, **Style**, **Stats**, **Discs** and **Damage**. Most of the build lives under **Stats**, which has its own tabs: **Base**, **W-Engine**, **Caps**, **Modifiers** and **Build rules**.

![The Build rules tab with substat priorities sorted into Primary, Secondary, Other and Ignore](images/agents-and-builds-build-rules.png)

A tab with a dot and a gap count still has something missing. The first lines of each tab say what. Where a section doesn't apply to an agent, a **Not needed** button marks the whole section so its tab stops being flagged. The button gives way to a note, “Marked not needed”, with an **Undo** beside it.

### Build rules

Build rules holds what every disc's fit is judged by.

- **Priority.** Drag each substat into **Primary**, **Secondary**, **Other** or **Ignore**. Primary substats weigh the most when discs are scored. Ignore means not worth chasing, such as CRIT DMG on an agent that doesn't care about crit. **Max weight possible** shows the best disc these priorities allow, and every disc's fit is measured against it.
- **Farming threshold.** A fit percentage for each partition. An equipped disc that reaches it counts towards this agent's set targets in [Farming](Farming). Leave a partition blank to use the default from Disc Data → Fit and Ranking.
- **Set targets.** The set bonuses this agent is chasing: usually its 4pc, plus whichever 2pc it wants. Press **Add set target**, pick a set and a piece count. Any of a target's sets satisfies it, and the app suggests other sets with the same effect. Targets save as you go.

![The Build rules tab scrolled down to the Farming threshold, with a fit percentage for each of the six partitions, and to the Set targets](images/agents-and-builds-build-rules-targets.png)

### Caps and breakpoints

Caps & breakpoints is where you set the numbers you are building towards. The editor's tab is called **Caps**, and the panel under the agent card is **Caps & breakpoints**. Press **Add cap or breakpoint**, pick a stat and a type:

- A **Cap** is a ceiling. Anything past it is wasted. E.g. Crit Rate on an Attack agent.
- A **Breakpoint** is a floor you need to reach. E.g. ATK thresholds for Support agents.
- A **Threshold** adds a bonus for every point past its limit. A limit of 0 counts every point, which turns one stat into another (each 1% of one stat adds some of another). E.g. Rupture agents converting HP into Sheer Force.

Each entry reads either the **Initial** total (out of combat) or the **Live** total (with combat buffs and 4pc bonuses). The panel under the card shows progress bars, how many breakpoints you have reached, and warns when levelling the equipped discs can't reach one.

### Modifiers

Modifiers are bonuses that aren't on a disc or W-Engine, such as a Mindscape effect. The **Modifiers** tab lists every one linked to the agent as a switch. Press **Add modifier**, then either start a **New template** or use an **Existing template**. Give it a **Source** (the label on this agent's list, for example “Mindscape 1”). Switches save at once, and totals, the card and the Damage tab update straight away. The Core Skill card sits at the bottom of this tab, where you pick the agent's current rank.

The **Modifiers** panel under the card has the same switches, plus the set effects your equipped discs qualify for.

### Team buffs

Team buffs are effects this agent borrows from other agents' gear. They live in the **Team buffs** panel at the bottom of the agent screen.

1. Press **Add source**.
2. Pick the kind: **Teammate**, **W-Engine** or **Disc set**. A teammate lends whatever it has equipped. A W-Engine lends its conditional effects. A disc set lends its 2pc and 4pc effects, as if a teammate wore all four. A squad has room for two teammates.
3. Switch on each item you want to count. Nothing counts until you do.

A teammate is live: what it lends is read from its current build each time, so a swap on that agent shows here the next time you open this one. The switch on a source pauses all of it, and the switches inside keep their state.

**Preset** saves your sources as a named squad. The first preset takes the sources you already have. After that, a new preset can **Copy this squad** or **Start empty**. You can keep several squad presets for one agent and flip between them, and each one changes the totals and damage all at once.

![The Team buffs panel with a teammate source, two of its items switched on, and a squad preset](images/agents-and-builds-team-buffs.png)

## Edit the rest

- **Identity** holds the name, rank, title, faction, level, Mindscape, element, specialty, tag and the Fictional agent switch. It also has **Game agent**, which links the agent to the game's own agent so the Enka import recognises it by its in-game ID, whatever it's named. A change here saves as soon as you make it.
- **Style** is everything that changes how the card looks: its theme, background, art, avatar, trim colours and the roll tally.
- **Base** holds the agent's base stats. **Add stat**, **Paste** or **From catalogue** add rows, and the eye button on each row sets whether it shows on the card.

## Pin an agent to the left nav

Open the **More actions** menu on the agent card and pick **Pin to nav**, or press the pin button on a roster tile. The agent appears in the left nav, and a click opens it directly. Drag the pins to reorder them, or focus one and press Alt with the up or down arrow. **Unpin from nav** removes it.

## Duplicate, archive and delete

- **Duplicate** (in More actions, or the copy button on a tile) makes a copy with its base stats, W-Engine, set targets, modifiers and caps. The copy starts with nothing equipped.
- **Archive** hides an agent without losing its setup. It unequips every disc on that agent first, and restoring the agent later does not put them back. Press **Show archived** in the Filter panel to see archived agents in a list at the bottom.
- **Restore** brings an archived agent back.
- **Delete permanently** only appears for an archived agent. It removes the agent and all of its own data. Other agents' Team buffs that borrow it go with it, and the confirmation lists them. It can't be undone.

## Good to know

- Duplicate names are fine. A fictional variant usually shares its original's name.
- Archiving unequips the discs but never deletes them. They stay in [Discs](Discs).
- Every fit figure in the app means the same thing: how close a disc gets to the best disc your Priority settings allow.
- If a tab has a dot but you don't need that part, use **Not needed** rather than filling in dummy data. It also takes the gap off the agent's roster tile.
