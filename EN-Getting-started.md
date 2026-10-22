# Getting started

You have installed the system ([Installation and updates](EN-Installation-and-updates)). This page takes you from an empty world to a first character ready to play, and shows where the built-in manual lives. The gamemaster (GM) reads all of it; the player can jump to [section 3](#3-your-first-character-with-the-character-designer).

---

## 1. Your first world

### Creating it

On Foundry's setup screen, **Game Worlds** tab → **Create World**, and choose the **Shadowrun 5** system. Launch the world and log in as the GM.

### The new world question

The first time a new world opens, the GM sees one question, once: how far should the system enforce the rules of the book?

- **Automation: Advanced** (the default): where a rule of the book forbids an action, the system refuses it; it sets the "Running" state from the distance moved, moves the clock forward in combat and delivers purchases after their delay. This is the book.
- **Automation: Light**: no refusal; the system lets things through and gives the GM a discreet message at each deviation. Purchases arrive at once.
- **Automation: Custom**: nothing is changed, and the settings window opens on its **Presets** tab.

Closing the window without choosing applies **Advanced**. You can change this at any time (Presets tab, or rule by rule in the rule locks).

### The Shadowrun settings window

All the system's settings sit in one window: **Settings** tab of the sidebar → **Configure Settings** → in the system's section, **Open the settings**.

- Tabs on the left (Presets, Interface, Combat, Magic, Matrix, Rigging, Shop, Calendar, Gamemaster's tools…), and a search field at the top that finds a setting by its name or description.
- Each setting recalls its default value at the end of its description. A tag flags what departs from the Core Rulebook: **book option** (a printed optional rule) or **house rule** (a rule no book gives). House Rules are off by default.
- A player who opens the window only sees their own settings (interface, PAN crown).

Take five minutes on the **Combat**, **Magic**, **Matrix** and **Rigging** tabs before the campaign starts: these options change what the roll windows offer, and are best not switched mid-campaign.

### Content

The Megapack Lite is part of the system: open the **Compendium Packs** tab and you will find **SR5 - Objets** (items), **SR5 - Acteurs** (actors), **SR5 - Tables** and **SR5 - Macros**. The system reads it on its own for spirit powers, sprite powers and natural weapons (reference compendium settings, **Automatic** by default). Entries give the stats and the book page, never the book's text.

### Scenes

On each scene, the system adds environment modifiers (visibility, light, glare, wind), the Matrix **noise** of the area and the **background count**. Filling them in once saves many adjustments in play.

---

## 2. The built-in manual

The full user manual is **inside Foundry**, in English and in French:

1. Open the **Journal** tab of the sidebar.
2. Click the **Manual** button at the top of the tab (GM and players alike).

It opens on the first page of the manual compendium in Foundry's language (**Shadowrun 5 Manual** in English; any language other than French gets the English edition). Each part has a MENU page, and each page ends with a link back to it.

The same manual comes as a PDF attached to each release: [Manual-SR5.pdf](https://github.com/DjamZee/sr5-unofficial/releases/latest/download/Manual-SR5.pdf).

How to read it:

- **Once, before playing**: part 0 (getting started). The GM then reads part 8 (settings and tools); the player reads part 2 (the sheet and rolls), then the part for their archetype (magic, Matrix, rigging).
- **At the table**: look up the button or the window in the table of contents. Each chapter begins with "What it is for" and ends with its settings and references.

The English manual is a translation of the French one: its screenshots carry French labels (match them by layout and icons), and its book pages point to the English editions of the books. The system's own cards and roll windows still cite French page numbers, so a page given in Foundry can differ by a few pages.

> 💡 Turn on **hover help** (Shadowrun settings → **Interface** → **Show Help Window**, a personal setting): a small window explains whatever you hover on a sheet, with the detail of each computed value. It is the quickest way to discover a sheet.

---

## 3. Your first character, with the Character Designer

The creation wizard comes from a separate module, **Concepteur de personnage** (the **Character Designer**; manifest in [Installation and updates](EN-Installation-and-updates#optional-modules)). It keeps the budget for you, following the book: priorities (_Core Rulebook_ p. 65), and Sum to Ten or point buy (_Run Faster_).

### GM: preparing creation

1. Activate the **Concepteur de personnage** module in the world (**Manage Modules**).
2. **Configure Settings** → the module's section: choose the default **Creation method** (Priorities, Sum to Ten, Karma) and the **Priority tables** (book tables by default).
3. Choose the level of play in the Shadowrun settings window, **Shop** tab, **Shop: creation level** (Street, Experienced runner — the book's default —, or Prime runner). It also sets the purchase caps at creation.
4. Create the actor (type **Character**) and give the player ownership of it, as usual in Foundry.
5. Open its sheet, click the three dots in the title bar, then **In creation** (GM only). A question asks for the method and the starting Karma (the book's value, or another).

The **Create this character** button then appears in the sheet's title bar, for you and for the player.

### Player: the wizard

1. Open your character's sheet and click **Create this character**.
2. Go through the eleven steps, in the book's order. A banner at the top counts your budget at every click: what is left, what overflows, what is paid in Karma.
3. Close the window whenever you like: every choice is stored on the character, and each step you leave is written onto the sheet.
4. No step blocks you. Everything is settled at the last step, the **Summary**: fix what is listed under **To correct**, then click **Submit to the gamemaster**.

Lists can be searched by English or French name.

### GM: reviewing and validating

1. The submission arrives as a whispered chat card with a **Review** button; it opens the wizard at the summary.
2. Choose **Send back with a word** (the player gets your note and can edit again) or **Validate**.
3. Validation writes the starting nuyen and the Karma kept into the sheet's transactions, then returns the sheet to normal play.

### Without the Character Designer

You can fill in a sheet by hand: chapter 1.6 of the manual shows how. Drag items from the compendiums onto the sheet; the sheet's padlock switches between play mode and edit mode.

---

## 4. Playing

- Rolls start **from the sheet**: click what the character uses.
- Chains continue **from the chat**: the attack card offers the defense to the target, the defense offers damage resistance. **Target** the opponent first (right-click its token → target).
- Combat runs in Foundry's **combat tracker**, which handles Initiative Passes and counts actions.
- If a dice pool surprises you, unfold the **modifiers** in the roll window: every term is listed with its source.

---

## See also

- [FAQ](EN-FAQ)
- [How to report a bug](EN-How-to-report-a-bug)
- French pages: [Premiers pas MJ](Premiers-pas-MJ) (GM's first steps), [Réglages du système](Reglages-du-systeme) (system settings) _(French)_

_[English home](EN-Home)_
