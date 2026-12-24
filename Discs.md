# Discs

The Discs screen is your collection: every disc you've logged, with filters to find one and a way to see which agent it suits best. You log the discs you own here, and the app scores each one against your agents so you can tell which to keep, equip or replace.

![The Discs screen: the header, the filter rows and the newest discs at the top of the list](images/discs-overview.png)

## Log a disc

1. Open **Discs** and select **Log disc**. (Farming has the same button.) A drawer opens beside the list.
2. Pick the **Partition**, P1 to P6. Partitions 1 to 3 have a single fixed main stat. Partitions 4 to 6 offer several.
3. Pick the **Main stat**.
4. Pick the disc's **Substats**. Each click on a chip adds one roll of that stat. A stat with more than one roll shows as `+1`, `+2` and so on, the same way the game shows upgrades. To take a roll off, right click or use the minus on the chip.
5. Pick the set from the grid of **disc sets** underneath.
6. Select **Save disc** (or press Ctrl+Enter).

![The Log disc drawer with a Partition 4 disc half filled in: main stat, substats with one at +2, and a set picked](images/discs-log-disc.png)

Good to know while entering a disc:

- A new disc is catalogued at level 15. The roll count bubble next to the dial counts every roll you've picked, one for each substat plus its upgrades. A level 15 disc has at most five upgrade rolls on top of its substats, so the bubble stops at 8 (or 9 to account for discs with 4 starting substats).
- A disc has 3 or 4 substats. If you try to save with fewer or more, you'll get an alert.
- A disc can't have its main stat as a substat. If you pick a main stat that's already one of the substats, the substat is reset.
- After a save the form DOES NOT immediately clear itself. It keeps your current picks, so logging a run of similar discs is quick. **Clear** blanks the whole form. **Clear substats** keeps the set, partition and main stat and drops only the substats. If you press Save again on identical picks, the app saves nothing and offers **Save another** for a genuine duplicate.
- The **Fictional** switch marks a disc as made-up, for planning builds with discs you don't own. Fictional discs are hidden from the list until you switch on Fictional in the filters.

## See which agents want it

Right after you save a disc, a **Ranked fits** list appears under the form. It scores the disc against your agents and ranks them by how much each one would gain from wearing it. See [Which discs are worth keeping](#which-discs-are-worth-keeping) below.

The list only appears after a save. Opening **Edit disc** on a disc already in your list doesn't show it. Select **Save changes**, even without changing anything, and the list appears under the form, headed “Updated”.

![The Ranked fits list after saving a disc, with three agents, their fit percentages, and Compare and Equip on each row](images/discs-ranked-fits.png)

## Edit or delete a disc

1. Find the disc in the list and select **Edit disc** (the pencil) on its row. The drawer opens on that disc.
2. Change the partition, main stat, substats, set or Fictional switch, then select **Save changes**.
3. To remove it, select **Delete** in the drawer, or **Delete disc** (the bin) on the row. The app asks you to confirm. If the disc is equipped, the confirmation says which agent loses it.

If you change an equipped disc's partition, it comes off the agent that wears it, because that agent may already have a disc in the new partition. A toast offers **Undo**.

## Find a disc

The filters sit above the list. Each row combines with the others, and inside a row the picks are alternatives. For example, picking two sets shows discs from either.

| Filter | What it does |
| --- | --- |
| Set | Pick one or more disc sets. |
| Equipment | **All**, **Equipped** or **Unequipped**. |
| Fictional | Switch on to include fictional discs. |
| Partition | P1 to P6. |
| Main stat | The main stats that exist for the partitions you've picked. |
| Substat | The substats that appear on your discs. The **Or** and **And** switch decides whether a disc needs any of the picks or all of them. |

The header line tells you how many discs match, how many are equipped, and that the list runs newest first. **Clear all** removes every filter. When nothing matches, the list says so and offers a way out.

![The Discs filters with a set, Unequipped, Partition P5 and two substats picked, above the three matching discs](images/discs-filters.png)

Home's **Unequipped discs** tile has a shortcut that opens Discs already filtered to the discs no agent is wearing.

## Mark favourites

Each row has a star. Click it to step through the marks: none, **Favourite (good enough)**, **Gold (perfect)**, then none again. Hover the star to see what the next click does.

The mark is for you. It doesn't change a disc's fit, the ranking or Farming. Favourite and gold behave the same, and gold only looks different. It stays with the disc when you move it between agents.

## Equip, swap and unequip

You equip a disc to an agent from the disc's Ranked fits, or from the agent's own card.

**From Ranked fits**

1. Save the disc (or open it with **Edit disc** and select **Save changes**) so its Ranked fits show.
2. Find the agent and select **Equip**. The row's **Compare** button opens a closer look first (see below).
3. If the agent already wears a disc in that partition, it is replaced and goes back to your unequipped discs.
4. A toast names what changed and offers **Undo**.

If the disc is already on another agent, the app asks **Move … to …?** and offers:

- **Swap discs**, which trades it for the disc the new agent has in that partition. It only appears if the new agent has one.
- **Unequip only**, which takes the disc off its current agent without equipping it to the new one.
- **Cancel**.

You can undo either choice.

**From the agent's card.** Open the agent on **Agents**, open the **Discs** tab in the editor drawer and use its partition tabs. **All** lists every partition at once, with **Unequip**, and **Find upgrades** or **Find a disc** for each. A partition's own tab lists candidate discs, and you can click one to compare it, or drag it onto the partition to equip it. [Agents and builds](Agents-and-builds) has the detail.

## Which discs are worth keeping

The app doesn't mark discs as good or bad on their own. A disc is only good for a particular agent, so it scores each disc against each agent. That score is the disc's **Fit**.

- **Fit** is how close the disc's substats are to the best possible disc for that agent. It shows as a percentage when the agent has a best-possible disc to measure against, such as `68%`. Otherwise it shows a plain score.
- The score counts each roll by how much the agent wants that substat: Primary, Secondary, Other or Ignore. You set these per agent. A stat past the agent's cap scores 0.
- **Ranked fits** lists agents best gain first. Gain is how much better the new disc is than the one the agent wears in that partition. A green **▲** is an upgrade, a red **▼** is a downgrade. An empty partition counts the disc's own fit as the gain. The top row gets a ring when it's a real upgrade.
- By default the list shows only agents whose set targets name this disc's set, and says how many of your agents want it. Switch on **Show all** to score it against every agent.
- **Compare** opens a closer look at one agent: the set bonus, a roll-by-roll substat comparison, and what the swap does to the agent's caps and breakpoints.
- Agents that are fictional aren't scored.

A disc with a high fit for an agent who wants its set is a keeper. A disc whose best fit is under what an agent already wears, for every agent that wants the set, is a candidate to leave in the box. The star is there for you to remember your own decisions.

Two settings in **Disc Data → Fit and Ranking** change how this reads: the substat weights, and the fit tiers that turn a disc's fit pill into a foil badge on the agent card.

## Good to know

- **Fit** does NOT necessarily mean how *optimised* a disc is for a particular build. Sometimes discs that have a lower fit are technically better because it maintains an important stat threshold. Make sure to double check your thresholds and breakpoints after swapping discs around.
- The list is newest first and has no sort controls.
- To enter a lot of equipped discs at once, [import from Enka](Importing-from-Enka). It brings in the discs your showcase agents wear.
- Discs belong to your database and are never uploaded. [Backups, updates and troubleshooting](Backups-updates-and-troubleshooting) covers how to back them up.
- To decide what to farm next, see [Farming](Farming).
