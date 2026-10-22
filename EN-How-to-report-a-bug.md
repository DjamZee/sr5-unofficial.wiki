# How to report a bug

Bugs, feature requests and data corrections go to the **issues of the public repository**: [DjamZee/sr5-unofficial → New issue](https://github.com/DjamZee/sr5-unofficial/issues/new/choose). You need a GitHub account. A clear report is already a contribution: a bug that can be reproduced is half fixed.

---

## Before reporting

1. **Update to the latest version**: the bug may already be fixed. The [releases](https://github.com/DjamZee/sr5-unofficial/releases) and the [Changelog](Changelog) _(French)_ list what changed.
2. **Disable the other modules** (**Manage Modules**) and try again. If the bug only happens with a given module, it may belong to that module.
3. **Search the [existing issues](https://github.com/DjamZee/sr5-unofficial/issues?q=is%3Aissue)**: someone may have reported it already. Add what you know to it rather than opening a second one.
4. Check the [FAQ](EN-FAQ): some surprises are settings, not bugs.

## Choosing a template

Blank issues are disabled: each report starts from a template, in English or in French. Pick the one in your language.

| Template | For |
|---|---|
| **Bug Report** (_Rapport de bug_) | something that does not work, computes wrong, or breaks the display |
| **Feature Request** (_Demande de fonctionnalité_) | a rule you would like automated, or an improvement |
| **Data Correction** (_Correction de données_) | a wrong value, stat or translation in a compendium entry |

## What a bug report needs

The template asks for it field by field. Required:

- the **system version** (setup screen, **Game Systems** tab) and the **Foundry version** (bottom-right of the setup screen);
- the **area** affected (sheet, combat, magic, Matrix, rigging, rolls, effects, items, compendiums, translations…);
- **what happened** and **what you expected**;
- the **steps to reproduce**, starting from a known state (for example: "1. Create a new character. 2. Drag a weapon from the compendium. 3. Open the Combat tab.");
- how often it happens, and how much it affects play.

Helpful extras:

- **Console errors**: open the browser's developer tools (`F12`), **Console** tab, and copy the red messages. For more detail, first turn on **Show Development Logs** with **Development Logs Filter** on **Debug** (Shadowrun settings window; type "Development" in its search field), then reproduce the bug;
- **screenshots** or a short recording, for anything visual;
- the actor or item type involved, the theme and the browser;
- whether you tested **with all modules disabled**, or else the list of active modules.

## Suggesting a feature

Say which **rule** you would like handled, with its **book and page**. That is what allows a choice between automating the book and offering a House Rule (which, in this system, is always a world setting, off by default).

## Reporting a data error

Give the exact name of the entry, what is wrong and the right value, with the **book and page** that prove it. Please do not paste the book's text: a page reference is enough.

_[English home](EN-Home)_
