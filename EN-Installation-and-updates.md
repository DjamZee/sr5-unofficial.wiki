# Installation and updates

## Requirements

| | |
|---|---|
| Foundry VTT | **version 14** (minimum 14, checked on 14.371) since 1.2.0; 1.1.9 remains available for version 13 |
| Browser | Chrome, Edge or the Foundry desktop app. Firefox works but is less tested |
| Languages | English and French, both shipped with the system |

Since 1.2.0, the system requires Foundry V14. A table staying on V13 keeps 1.1.9 (address below); the last V13 versions of the modules are archived, to install by hand.

## Which version to install?

This wiki describes **Shadowrun 5 (unofficial)**, derived from the shadowfoundry `sr5` system. It uses the same identifier (`sr5`) as the official [shadowfoundry](https://github.com/shadowfoundry/sr5/releases) system: installing one **replaces** the other on your Foundry.

| You want | Manifest URL |
|---|---|
| **Shadowrun 5 (unofficial)** (what this wiki describes) | `https://github.com/DjamZee/sr5-unofficial/releases/latest/download/system.json` — a fixed address, always the latest version |
| Stay on **Foundry V13** (1.1.9, last version for V13) | `https://github.com/DjamZee/sr5-unofficial/releases/download/v13.2.9/system.json` — always serves 1.1.9 |
| shadowfoundry's official alpha for Foundry v13 | `https://github.com/shadowfoundry/sr5/releases/download/pre-release-alpha/system.json` |

> shadowfoundry's `releases/latest/download/system.json` link leads to the stable **12.0.5** version, made for **Foundry v12**: it does not suit Foundry v13.

To see which version is **installed**: setup screen, **Game Systems** tab, the number is shown next to "Shadowrun 5". What changed in each version is listed in the [Changelog](Changelog) _(French)_ and in the notes of each [release](https://github.com/DjamZee/sr5-unofficial/releases).

## Installing the system

1. On Foundry's setup screen, open the **Game Systems** tab, then click **Install System**.
2. At the bottom of the window, paste the manifest URL above into the **Manifest URL** field, then start the installation. Searching the list finds the official system, not this one: use the URL.
3. In the **Game Worlds** tab, click **Create World** and choose the **Shadowrun 5** system.

Then go on with [Getting started](EN-Getting-started). The built-in manual covers the same steps in chapter **0.2, "Installing and updating"**.

## Content (compendiums)

Since 1.0, the **Megapack Lite** ships inside the system: items (weapons, armor, augmentations, spells, qualities, vehicles, drones, programs…), actors (grunts, contacts, vendors, critters, spirits, security devices, hosts) and random tables, in the compendiums **SR5 - Objets**, **SR5 - Acteurs**, **SR5 - Tables** and **SR5 - Macros**. Each entry carries its stats, price, Availability and effects, and refers to the book and page for the rule — never the book's text. Its content is mostly in French, with the English name of many items alongside (you can search the shop in English).

The system reads it on its own for spirit and sprite powers and natural weapons (the three **reference compendium** settings, set to **Automatic**).

## Optional modules

None is required. Each installs from its manifest (**Add-on Modules** → **Install Module** → **Manifest URL**); Foundry then offers its updates by itself. Install the full Megapack, if you want it, **before** the Character Designer. Their interface is in English and French; some content (item names searched in compendiums, journals) stays in French.

| Module | Version | Manifest URL |
|---|---|---|
| **Concepteur de personnage** (Character Designer: guided character creation; requires 1.0, 1.1.1 for the monads' Attribute Amplification) | 0.16.0 | `https://www.dropbox.com/scl/fi/h32uhi0wrkt5qlk20akqg/module.json?rlkey=3wi5gja8o1rnd9ym6z7b9kf4c&dl=1` |
| **Câblage Maison** (the House Rules as a pack, every part unticked by default; requires 1.0) | 0.3.0 | `https://www.dropbox.com/scl/fi/q18axxhd7lmxy2lkubszh/module.json?rlkey=izfxr4qyogbppd1t9hlv5vmuf&dl=1` |
| Mégapack SR5 (the full Megapack; replaces the Lite when installed; requires 1.2.0) | 2.4.0 | `https://www.dropbox.com/scl/fi/dundxf0driu4s2hty40k7/module.json?rlkey=lbrh4gnwa5o9snv5jj1tvaagw&dl=1` |
| Mégapack Lite — **discontinued**: the Lite is part of the system since 1.0; do not install it, and disable it if present | 2.0.23 | `https://www.dropbox.com/scl/fi/xci3wd02qwvn3bwc69nw7/module.json?rlkey=gcwpcq7mu0hbqubm4trd1myni&dl=1` |
| Matrice (Matrix House Rules, with the inside of hosts as a map; requires 1.1) | 1.3.0 | `https://www.dropbox.com/scl/fi/uc3l05c8jz6d6oc08kja3/module.json?rlkey=un4g0l8la2id63z22io7kgbx8&dl=1` |
| Topologie (corporate topology: the map of the megacorporations, era by era) | 0.6.0 | `https://www.dropbox.com/scl/fi/zv5igln0aiwrdhsjvjdrf/module.json?rlkey=rbwvual0iqaggpnh99ud9u42j&dl=1` |
| Landing Page et Metroplexes (requires 1.1) | 1.10.0 | `https://www.dropbox.com/scl/fi/hiexh2dp2uif5eqzlkcro/module.json?rlkey=micm5d62zwoepu1hrg8k9ibt7&dl=1` |
| Technologie prototype (prototype technology; requires 1.0) | 0.4.0 | `https://www.dropbox.com/scl/fi/57gsph29rnskhy8cv6i4i/module.json?rlkey=vishxav2jboqcidwwppb3vhal&dl=1` |
| Technomancers+ | 0.3.0 | `https://www.dropbox.com/scl/fi/3gxxgo6pecmrcx8too1ap/module.json?rlkey=la6a2upuzkfurroftg25ks5v6&st=lk27l8zl&dl=1` |
| Technomancers+ Lite | 0.3.0 | `https://www.dropbox.com/scl/fi/fq8m8vo9lrlv7slwepfcp/module.json?rlkey=2ib6ha9a1yjbpy3a7rwja0elv&st=0g4o9zt4&dl=1` |
| Casino SR5 (needs Gambit's Games, a paid module from its author) | 0.4.0 | `https://www.dropbox.com/scl/fi/k9o73ooulg170jrhfll1s/module.json?rlkey=a0xf2s7xabts77l39eomwt1xv&dl=1` |
| Augur — VF (a French-language generator for The Augur modules, which are paid, from their author) | 0.3.0 | `https://www.dropbox.com/scl/fi/nyl6tfup3fxrxb4wekvhk/module.json?rlkey=z4tfzqo6pjezls3h81q99l9og&dl=1` |

The French page [Installation et mise à jour](Installation-et-mise-a-jour) keeps this table up to date with each release.

## Updating

> ⚠️ **Back up your world before any update.** The folder to copy is `Data/worlds/<world name>` in your Foundry user data folder.

**Foundry offers the update by itself**, as for a module: a system installed from the manifest URL above shows an update button in the **Game Systems** tab as soon as a new version is released.

**Installed from an old link** (a `…/releases/download/13.0.0-djamz.N/system.json` address)? That manifest points to its own version: Foundry will never see an update there, and the link will stop working. Reinstall **once**:

1. Back up the world (see above).
2. Setup screen → **Game Systems** → **sr5** → **Uninstall** (your worlds are not touched).
3. **Install System** → paste the manifest URL above into **Manifest URL**.
4. Open the world: it opens as it was.

A system installed from the djamz.17 Dropbox address has nothing to do: that address now serves 1.0, and Foundry then follows the GitHub address on its own.

On the first launch after an update, the system may run a **migration**: sheets are converted to the new format. Let the window finish without reloading the page. On a large world, it can take a minute.

### Bringing in a Foundry v12 sheet

A sheet exported from a v12 world (right-click on the actor → **Export Data**) carries over into v13: create an actor of the same type in the v13 world, right-click it → **Import Data**, and choose the file. The system repairs what v12 stored differently on the way (manual, chapter 0.2).

## Going back to an earlier version

Foundry cannot downgrade a system from its interface. To go back:

1. Close the world.
2. Download the archive of the version you want (`sr5.zip`) from the [releases](https://github.com/DjamZee/sr5-unofficial/releases).
3. Replace the contents of the `Data/systems/sr5` folder with those of the archive, then reopen the world **from the backup made before the update**.

Never get the system from a clone of the Git repository: it would lack its styles.

If a migration has already run, the sheets are in the newer format and the older version may not read them any more. Hence the backup.

## Uninstalling

Setup screen → **Game Systems** → **sr5** → **Uninstall**. Your worlds stay on disk; they cannot be opened until a `sr5` system is installed again.

## Something does not work?

See the [FAQ](EN-FAQ), then [How to report a bug](EN-How-to-report-a-bug).

_[Version française](Installation-et-mise-a-jour) · [English home](EN-Home)_
