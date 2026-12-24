# Damage calculator and Calculations

The damage calculator gives a quick, rough estimate of what an agent's build does against an enemy, so you can see whether a disc or a stat is worth chasing. It is not exact in-game numbers and it is not a combat simulator. The Calculations screen holds the formulas and enemy presets behind it, for anyone who wants to tune them.

Damage calculation formulas are still being reviewed to improve their accuracy and correct errors, but even when perfect, they may still be off by a few percentage points. I've made a point to tag equations with their status in research and confirmations. If you notice an error, please report it on the [ZHS Discord server](https://discord.gg/xfZhzvyCV2).

## What the estimate covers

The calculator takes one hit (or one anomaly, Disorder or Vortex) and works out its damage from:

- **The agent's live stats.** Base stats, the W-Engine, the equipped discs and their set bonuses, the Core Skill, the agent's modifiers and any Team buffs you have switched on. Change a disc or a modifier and the numbers follow.
- **An enemy preset.** Base DEF, a RES% fallback and any effects you have switched on (see [Enemy Presets](#enemy-presets)).
- **Inputs you type.** Skill multiplier %, stun DMG bonus, enemy DMG taken % and so on. These are shared by every calculation on the screen.

It ships with formulas for regular hits, Sheer damage, Sharp and Maim hits, and the anomaly, Disorder and Vortex damage of each element, including the Refringe, Luminize and Abloom variants.

## What it leaves out

- **Skills.** There is no skill list. You type the multiplier of the hit you care about into Skill multiplier % yourself.
- **Rotations and timing.** It does not play out a fight, chain hits together or track how long a buff lasts. Each calculation is one hit with the inputs you set.
- **Anything that isn't a stat or an input.** Enemy mechanics only count if they are an effect on the enemy preset or an input you set by hand.
- **Exact crit.** A formula that reads Crit Rate shows a crit-weighted average, plus the crit and non-crit hits. Real fights vary around it.

Use it to compare builds and discs against each other. If you need a number to match the game exactly, check it against a hit you saw in game (see [Compare with a hit you saw](#compare-with-a-hit-you-saw)).

## Open the calculator

1. Open [Agents and builds](Agents-and-builds) and pick an agent.
2. Click **Damage** on the agent card. The calculator opens in a drawer beside the card, on its **Damage** tab. (The drawer's other tabs are the agent's editor.)
3. Under **Calculations**, pick a formula from the **Formula** drop-down.

![An agent card with Damage highlighted and the calculator open beside it](images/damage-calculator-open.png)

The drop-down lists the formulas that fit this agent's element and specialty. Turn on **All formulas** if you want every top-level formula, whether or not it fits.

Some formulas are built from a teammate's anomaly, such as Refringe and Regular Voidflare damage. Those show a **Source agent** picker: pick the teammate the formula reads.

## Read a result

Each calculation is a card:

- The big number is the average, crit-weighted if the formula reads Crit Rate, or the plain per-hit result if not. Below it you get **Crit hit**, **Non-crit** and, for some formulas, **Multi-crit hit**.
- A tag next to the name (**Research** or **In progress**) means the formula, or something it reads, isn't settled yet. Hover the tag to see why.
- **Equation** opens the formula with the value of every part, so you can see what drives the result.

![A calculation card with its result, Crit hit, Non-crit and the Equation open](images/damage-calculator-card.png)

## Compare calculations

1. Click **Add calculation** to add another card, for example a crit hit and a Disorder for the same agent.
2. Change the formula on each card with its **Formula** drop-down. Remove one with the cross (it appears once there are two or more cards).
3. Switch the display between **Boxes** and **Table**. The table puts one formula per row, with **Average**, **Crit hit**, **Non-crit** and, where it applies, **Multi-crit** columns. Click a row to jump to its card.
4. To bring back a set of cards later, open **Sets**, type a name and click **Save**. **Apply** brings the set back. Sets are remembered for that agent on this PC. Inputs aren't part of a set.

The strip pinned at the top of the panel keeps one line per calculation in view while you scroll through the inputs.

## Set the enemy

The **Enemy** section appears when a formula reads the enemy.

1. Pick a preset from the drop-down. Its DEF, RES and level show underneath.
2. Switch any of its effects on or off. They start at the preset's own defaults.
3. Use the edit button to change the preset here, or the plus button to make a new one. Delete presets in Calculations → Enemy Presets.

![The Enemy section with a preset picked and its effect switches](images/damage-calculator-enemy.png)

## Change the inputs

Every input a calculation needs sits in the **Inputs** section, grouped by scope (Skill, Enemy debuffs and so on).

1. Find the input, for example Skill multiplier % under the Skill group.
2. Type the number. Changed values are highlighted and the group shows how many it has changed.
3. Inputs the open calculations don't read are tucked under **More inputs**. You can still type in them. The value is kept and applies as soon as a calculation reads it.
4. Click **Reset to defaults** to put every input back. The button shows up once you have changed something.

Some inputs also read a stat. They show the agent's own share above the box, and what you type is added on top.

## Compare with a hit you saw

Type a number into **Expected** on a card, for example a hit from a target dummy. The card shows how far the calculation is from it and which single factor would close the gap. That is a good way to find an input you forgot to set.

## Find the best next roll

Open **Best next roll** on a card. It ranks each substat by how much one more roll of it would raise that formula.

- **×N** is how many rolls of that stat the equipped discs already have.
- Use the minus and plus buttons to try other roll counts. The card switches to **Sandbox** and shows the real number next to the sandbox one. **Reset** clears it. Nothing is saved to your discs.

## Calculations: tune the formulas

Calculations is in the left navigation. It holds the game data behind the calculator in three tabs: **Variables**, **Scopes** and **Enemy Presets**. Most players never need it. Open it if a formula doesn't match what you see in game, or if you want to add your own.

![The Calculations screen on the Variables tab with a top-level formula selected](images/damage-calculator-calculations.png)

### Variables

A variable is one named value the calculator can use. There are two kinds:

- **Formula**: worked out from other variables. You type it like `ATK * (1 + [DMG% Mod])`, with a name in square brackets when it has spaces or symbols. Names autocomplete as you type, and a mistake is underlined with a message. **Save** stays off until it parses.
- **Reference**: reads a value from somewhere else, such as one of the agent's stats, an enemy preset field, or an input you type on the Damage panel.

A formula marked **Top-level** can be picked in the Damage panel. Everything else is a building block that other formulas read.

To add a variable:

1. Click **New** at the top right of the panel, beside **Import…** and **Export…**.
2. Give it a **Name**. Add a **Label** if you want something friendlier shown, and a **Description**.
3. Pick a **Scope**.
4. Switch on **Top-level** if it should be pickable in the Damage panel.
5. Pick the **Kind**. For a **Formula**, type it in the **Formula** box. For a **Reference**, pick a **Reference type** and its **Target**. For one you type on the Damage panel, set its **Default**.
6. Click **Save**.

To change one, pick it in the list and click **Edit**, at the bottom of its detail pane. **Delete** is beside it, asks first, and tells you if other formulas still read it.

The list filters by kind and by **Top-level only**, and **Group by scope** groups it under the scopes. The detail pane shows the equation, a **Terms** list saying what each part is, and the value for a test agent and enemy you pick. Open **Try a formula** at the bottom of the detail pane to run a top-level formula as the calculator would.

Set **Status** to **Research** or **In progress** if a formula isn't settled, and say why. The tag shows up wherever the formula is used.

**Export…** and **Import…** share formulas as a file or as a pasted string. Everything a formula reads goes with it, and importing never changes anything you already have. A formula can also be shared from its card in the Damage panel.

### Scopes

A scope is a group that organises variables. The Damage panel groups its inputs by scope, in the order set here.

1. Open the **Scopes** tab.
2. Click **New**, type a name and press **Add**. Use **Edit** on a scope to rename it.
3. Drag a scope to reorder it. The Damage panel follows the new order.

Before a scope is deleted, ZHS checks what still uses it.

### Enemy Presets

An enemy preset is the target a rough estimate is worked out against.

1. Open the **Enemy Presets** tab and click **New**.
2. Fill in **Name**, **Base DEF**, **RES % default** and **Level**. The RES% default applies to every element.
3. Click **Add effect** for anything that changes the enemy. Pick a **Stat**, a **Value**, and whether it is **Flat** or **%**. A negative value lowers the stat.
4. Switch **On by default** on for effects that should start active. Each effect gets a switch in the Damage panel, so a mechanic that only runs some weeks can be turned on and off.
5. Optionally set an icon, then **Save**.

![An enemy preset in edit mode with two effects](images/damage-calculator-enemy-preset.png)

## Good to know

- Your edits to formulas, scopes and presets only change estimates. They never touch your agents or discs.
- The list of cards is remembered per agent, on this PC. Typed inputs and Expected values are not.
- A formula marked **Research** is a best guess. Treat its numbers as a direction, not an answer.
- Hover the information marks beside an input for what it means and where it comes from.
