# FAQ and common problems

---

### The system does not appear in Foundry's install list

Foundry's list only offers the official shadowfoundry system. Shadowrun 5 (unofficial) installs from its manifest URL:

```
https://github.com/DjamZee/sr5-unofficial/releases/latest/download/system.json
```

shadowfoundry's `releases/latest/download/…` link leads to version 12.0.5, made for Foundry v12. See [Installation and updates](EN-Installation-and-updates#which-version-to-install).

---

### Foundry does not offer the new version

Foundry offers updates only to a system installed from the manifest URL above. Installed from an old link (`…/releases/download/13.0.0-djamz.N/system.json`), it will never see an update: back up the world, uninstall the system, then reinstall it once from the URL above. See [Updating](EN-Installation-and-updates#updating).

---

### My world is on Foundry v12. Can I install this system?

No. The system requires **Foundry v13**. Update Foundry first — after a backup. Sheets exported from a v12 world can be imported into v13 (see [Installation and updates](EN-Installation-and-updates#bringing-in-a-foundry-v12-sheet)).

---

### Why are some things in French?

The system's interface, the built-in manual and the chat cards are in English when Foundry is set to English. Some content is still in French: most Megapack item names (many carry their English name alongside, and the shop and the Character Designer search both languages), some module journals, and the detailed pages of this wiki. The screenshots of the English manual were taken in French: match them by layout and icons. Book pages cited by the system's own cards are French page numbers, so they can differ by a few pages from your English book.

---

### Where is the manual?

In Foundry: **Journal** tab → **Manual** button at the top. As a PDF: [Manual-SR5.pdf](https://github.com/DjamZee/sr5-unofficial/releases/latest/download/Manual-SR5.pdf), attached to each release. See [Getting started](EN-Getting-started#2-the-built-in-manual).

---

### The compendium browser is empty

Three causes, from the most frequent:

1. the content compendiums are hidden or not activated in this world;
2. the compendiums are **locked** for your role: a player only sees what the GM has made available;
3. you are filtering on a type that does not exist in your packs — clear the filters.

---

### A summoned spirit arrives without powers or attacks

The system looks for them in the compendiums named by the **Creature powers compendium**, **Sprite powers compendium** and **Base weapons compendium** settings (Shadowrun settings, **Gamemaster's tools** tab). Set to **Automatic**, they read the Megapack first.

If your table uses its own content module instead, point those settings at the compendium that really holds your powers. The system recognizes these items by their **system effects**, not by their name: a home-made compendium that only copies the names will not work. The system warns you with a notification, once per compendium, when it finds nothing.

---

### I cannot change the values on a sheet

The sheet is in **play mode**. Click the 🔒 in its title bar to switch to edit mode.

---

### Where is the "Customize Sheet Display" button?

It is hidden in play mode, so you do not disturb your sheet mid-game. Switch to edit mode.

---

### The dice pool is not what I expect

Unfold the **modifiers** line in the roll window: each term is listed. The usual suspects are the wound modifier, accumulated recoil, scene modifiers and active effects.

If a modifier seems wrong, it comes from its cause — a ticked monitor box, an active effect, a scene setting — not from the roll window. Hover help (Shadowrun settings → **Interface** → **Show Help Window**) shows where each value comes from.

---

### My character keeps a recoil penalty after they stopped shooting

Recoil resets when the character spends a **Simple or Complex Action on something other than shooting** (_Core Rulebook_ p. 176). As long as they keep firing, it accumulates.

---

### A purchase was "free" and does not show in the expenses

**Compendium browser: creation mode** is still on. It is a setting that adds items without debiting them, meant for character creation: untick it. (It is not the same as putting a character **In creation** for the Character Designer, which the GM does from the sheet's menu.)

---

### The nuyen balance does not move the way I think

A character's total is **the sum of their transactions**, never a value typed directly. To correct it, add or edit a transaction line in the **Gear** tab.

Do not confuse it with **cash**: what is loaded on a credstick is not part of that total until it is deposited.

---

### My weapon disappeared from the Combat tab

It is probably **stored** (in a backpack, a locker, a vehicle…). What is stored leaves the lists used to act — Combat, Matrix, Magic — because none of it is at hand. You will find it in the **Gear** tab, greyed out and marked as stored, and in the **Storage** tab. Take it out and it comes back exactly as it was.

---

### Combat turns do not follow each other the way I expected

Shadowrun plays in **Initiative Passes**: 10 points are removed at each pass, and only those whose Initiative stays positive act again (_Core Rulebook_ p. 160).

---

### After an update, the sheets look broken

A **migration** may be running, or may have been interrupted. Reload the page and let it finish without touching anything. If the problem persists, restore the world backup and [report the bug](EN-How-to-report-a-bug).

---

### How do I report a bug usefully?

See [How to report a bug](EN-How-to-report-a-bug).

_[Version française](FAQ) · [English home](EN-Home)_
