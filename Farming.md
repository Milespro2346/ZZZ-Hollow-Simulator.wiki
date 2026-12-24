# Farming

The Farming screen turns your agents' set targets into a shopping list. It shows which disc sets you still need, which farm sources are worth running first, and which breakpoints your equipped discs can't reach. You can log discs from the same screen while you farm.

![The Farming screen at the minimum window size: the Set need and Farm source priority tabs, with Set need open](images/farming-overview.png)

## Before it has anything to show

Farming works from what you've told the app about your agents, so it stays empty until you've done three things:

1. **Add agents** to the roster. See [Getting started](Getting-started) or [Agents and builds](Agents-and-builds).
2. **Give each agent set targets.** Open the agent, then its editor drawer, and add a 2pc or 4pc target naming the disc set (or sets) you want. These live in the drawer's **Stats → Build rules** tab. Until at least one agent has a target, Set need says “No agent set targets configured yet.”
3. **Set a farming threshold.** A disc only counts toward a target when its fit is high enough. The threshold is off by default, so until you set one nothing counts: every target reads as fully needed and the header says **0 satisfied**. Set one for everyone in **Disc Data → Fit and Ranking → Farming threshold** (a whole percent from 1 to 100), or per partition on an agent's Stats → Build rules tab.

You also need to have logged the discs those agents wear, because the screen counts your equipped discs. Select **Log disc** at the top, or see [Discs](Discs).

## Set need

**Set need** has one line per set target: the piece count (2pc or 4pc), the set or sets that satisfy it, and a verdict.

- **Need 2** means two more pieces. A disc counts only when it's equipped to that agent and its fit reaches the threshold for its partition.
- **Satisfied** means the target is covered.
- **No sets attached** means the target has no disc set yet. Add one on the agent.
- A small check count, such as **✓1**, shows how many pieces already meet the threshold.

The header tags add up the whole list: how many targets **need discs**, how many are **satisfied**, and how many have **no sets**.

![The Set need panel grouped by agent, with the need discs and satisfied tags and a Need or Satisfied verdict on each line](images/farming-set-need.png)

Change how it's grouped with the switch in the panel header:

- **By agent** groups the lines under each agent.
- **By set** groups them under each set, most wanted first. An agent who'd take any of several sets appears under each one, with a small `+n` that names the others.
- **Hide satisfied** drops everything you've already finished, so only the work left is on screen.

Both settings are remembered. **Go to** on any line opens that agent's set targets.

## Pick where to farm

**Farm source priority** ranks the places that drop discs by how much outstanding set demand they cover. The top row's rank number is lit: that's the source to run first. Each row shows the source, the sets it drops, and a **Demand** number, the total of pieces still needed across the sets it drops. Sources that drop nothing you need collect under **No demand**, which opens and closes with its arrow.

At the bottom, **Bardic Needle exchange** is always there as a fallback. It isn't ranked.

![The Farm source priority panel with ranked sources and their Demand numbers, the No demand group closed and the Bardic Needle exchange row below](images/farming-source-priority.png)

On a narrow window, or with the disc drawer open, the two panels sit under a tab row, **Set need** and **Farm source priority**, and show one at a time. The tab shows a count. The first screenshot above is the smallest window, so it shows the tabs. The panels sit side by side from about 1,400 px of content, which is a full-HD screen with the window maximised.

A typical session:

1. Open Farming and read **Farm source priority** for the top source.
2. Run it in the game.
3. Select **Log disc** for each disc worth keeping. The drawer opens beside the page. After you save, its Ranked fits show who it suits (see [Discs](Discs)). Equip it there if it's an upgrade.
4. Watch **Set need** drop and the ranking change as the discs you log and equip count toward the targets.

## Breakpoint alerts

If an agent has recorded caps and breakpoints (on the agent's Stats → Caps tab), and their equipped discs can't reach one even fully levelled, a **Breakpoint alerts** panel appears below. It's hidden when there's nothing to say.

Each line names the agent, the stat and where it stands (for example `190 / 200`), then what to farm: the partition, the set (or **Any set**), a main stat when it matters, and the sources that drop the set. The verdict is one of:

- **+N · reaches it**: one ideal disc in that partition closes the gap.
- **+N · M short**: it helps most but needs more than one new disc.
- **Out of reach**: discs alone can't close it. It needs a bigger buff, a W-Engine or a base stat.
- **counts for set**: a disc that already counts toward a set target but is holding the breakpoint back.

**Go to** opens the agent's Stats → Caps tab.

## Good to know

- Farming reads your discs live. Logging, equipping, swapping or unequipping a disc updates the screen straight away, and so does an Undo.
- Home's **Farming snapshot** shows a quick summary: discs logged, agents tracked, how long since your last disc or agent update, unequipped discs and when you last exported.
- Fictional agents aren't counted.
- Which sets drop from which source is part of **Disc Data → Farm Sources**.
- A disc's favourite star doesn't count. Only equipped discs that reach the fit threshold do.
