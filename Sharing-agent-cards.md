# Sharing agent cards

Any agent card can be copied or saved as a picture, or saved as a short looping animation, so you can post your build in Discord or anywhere else. This page covers the formats and what to expect from each.

## Export a card

1. Open **Agents** and click the agent you want.
2. Set the card up the way you want it to look. The export is the card as it is on screen: the Base or Combat stat view you've picked, the equipped discs, the W-Engine and the art. To change how it looks, use **Edit** → **Style** (see [Agents and builds](Agents-and-builds)).
3. Press **Export** on the toolbar above the card. A menu opens.

![The Export menu on an agent card's toolbar](images/sharing-agent-cards-export-menu.png)

4. Pick one:
   - **Copy image** puts a PNG of the card on your clipboard. A “Card copied” message confirms it. Paste it straight into a chat.
   - **Save image…** saves a PNG. The app asks where to put it.
   - **Save animation…** saves a looping animation in the format selected on the switch just below it: **MP4**, **GIF** or **WebP**. Pick the format first, then the menu item. The format you pick is remembered. With the menu open, the left and right arrow keys change the format and Enter runs the highlighted item.
   - **Export build…** isn't a picture. It saves a build file. See the last section below.
5. For **Save image…** and **Save animation…**, name the file and press save. The Export button turns into a progress readout, such as “Rendering MP4 video…” with a frame count, and **Cancel** appears beside it. When it finishes, a message shows the file's path with a **Show in folder** button.

![The toolbar while an animation renders, with a frame count and Cancel](images/sharing-agent-cards-export-progress.png)

The suggested file name is the agent's name followed by “card”, for example “Ellen Joe card.png”. The export runs in a hidden window, so the card on screen and the rest of the app carry on as normal while it works.

## The formats

| Format | What you get | Notes |
|---|---|---|
| PNG (**Copy image**, **Save image…**) | A still picture | The card's rounded corners are transparent. |
| **MP4** | A looping video | The default animation format. The corners are filled with black, because MP4 has no transparency. |
| **GIF** | A looping animated GIF | Capped at 800 pixels wide (the picture is scaled down to fit, keeping its shape) and limited to 256 colours, so it looks rougher than the others. The corners are transparent. |
| **WebP** | An animated WebP | The corners are transparent. Not every app plays animated WebP. |

The animation is one seamless loop of 96 frames at 24 frames a second, so about four seconds. The discs on the ring turn and the background and art tilt as if the cursor were circling the card, and the last frame runs straight back into the first.

## File size

The app doesn't show a size limit and doesn't stop you from saving a large file. How big the file is depends on the format and the size of the card.

- The picture is the size the card has on screen when you press Export, apart from GIF, which is capped at 800 pixels wide. The card is laid out differently when the **Edit** or **Damage** drawer is open: it is narrower and taller, and the picture comes out in that shape. For the wide card, close the drawer first.
- MP4 usually comes out several times smaller than animated WebP: roughly 5 MB against 14 MB for a wide card. Your file will differ with your art and theme.
- Chat apps have their own upload limits, and those change. Check the current limit for where you're posting. If a file is too big, save the animation as MP4 or save a still image instead.

## If an export fails

- “The export stopped responding.” appears if the export window goes quiet for 30 seconds. Try again.
- “This webview can't encode video” (or WebP) means this PC's web component can't make that format. Pick another format.
- “The card's images didn't load in time.” means the art took too long to load. Try again.

## Share a build instead

**Export build…** (in the same menu) saves the agent's build as a file that anyone with ZHS can import: equipped discs, W-Engines, modifiers, base stats, substat priority, caps and breakpoints, and card art. To export several agents at once, or to import a build file someone sent you, use Settings → Sharing: **Export build…** there, or **Import build…**.

An imported build is always added as new copies, marked fictional. It never changes anything you already have, and you see a preview before it's added.

## Good to know

- The card follows its theme. You can set one for the agent under **Edit** → **Style**, or set a default for all agents under Settings → Preferences.
- The export is the card only, not the panels under it.
