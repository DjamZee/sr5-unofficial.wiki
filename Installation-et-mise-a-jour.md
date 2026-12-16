# Installation et mise à jour

## Prérequis

| | |
|---|---|
| Foundry VTT | **version 14** (minimum 14, vérifiée 14.371) depuis la 1.2.0 ; la 1.1.9 reste disponible pour la version 13 |
| Navigateur | Chrome, Edge ou l'application Foundry. Firefox fonctionne mais est moins testé |
| Langues | Français et anglais fournis avec le système |

Depuis la 1.2.0, le système demande Foundry V14. Une table restée en V13 garde la 1.1.9 (adresse ci-dessous) ; les dernières versions V13 des modules sont en archive, à installer à la main.

## Quelle version installer ?

Ce wiki décrit **Shadowrun 5 (unofficial)**, le système de DjamZ dérivé de celui de shadowfoundry. Il porte le même identifiant (`sr5`) que le système officiel de [shadowfoundry](https://github.com/shadowfoundry/sr5/releases) : installer l'un **remplace** l'autre sur votre Foundry.

| Vous voulez | Lien du manifeste |
|---|---|
| **Shadowrun 5 (unofficial)** (ce que décrit ce wiki) | `https://github.com/DjamZee/sr5-unofficial/releases/latest/download/system.json` — adresse fixe, toujours la dernière version |
| Rester en **Foundry V13** (1.1.9, dernière version pour la V13) | `https://github.com/DjamZee/sr5-unofficial/releases/download/v13.2.9/system.json` — sert toujours la 1.1.9 ; ouvrez chaque monde une fois en 1.1.9 avant de le passer en V14 |
| L'alpha officielle de shadowfoundry pour Foundry v13 | `https://github.com/shadowfoundry/sr5/releases/download/pre-release-alpha/system.json` |

> **Installé par l'adresse Dropbox de la djamz.17 ?** Rien à faire : cette adresse sert désormais la 1.0, Foundry propose la mise à jour dans l'onglet **Systèmes**, puis suit d'elle-même l'adresse ci-dessus. **Installé par un lien GitHub d'une djamz.16 ou plus ancienne ?** Ce lien ne répond plus : réinstallez une seule fois par l'adresse ci-dessus (écran d'accueil → **Systèmes** → **sr5** → **Désinstaller**, puis **Installer un système**). La désinstallation ne touche pas vos mondes.
>
> Le lien officiel `https://github.com/shadowfoundry/sr5/releases/latest/download/system.json` mène à la version stable **12.0.5**, faite pour **Foundry v12** : elle ne convient pas à Foundry v13.

### Où trouver le numéro de version

- Dans le [Changelog](Changelog) : chaque section (`1.0 (13.1.0)`, puis les anciennes `13.0.0-djamz.N`) correspond à une publication ; la plus récente est en haut. Chaque publication est aussi annoncée sur le Discord.
- Pour savoir quelle version est **installée** : onglet **Systèmes** de l'écran d'accueil, le numéro s'affiche à côté de « Shadowrun 5 ».

Le manifeste, lui, ne change plus d'une version à l'autre :

```
https://github.com/DjamZee/sr5-unofficial/releases/latest/download/system.json
```

## Installer le système

1. Dans l'écran d'accueil de Foundry, onglet **Systèmes** → **Installer un système de jeu**.
2. En bas de la fenêtre, collez le lien du manifeste (voir ci-dessus) dans le champ **URL du Manifeste**, puis lancez l'installation. La recherche dans la liste propose le système officiel, pas le fork.
3. Créez un monde (**Mondes** → **Créer un monde**) et choisissez **Shadowrun 5** comme système.

Le manuel utilisateur reprend ces étapes pas à pas : chapitre **0.2, « Installer et mettre à jour »**.

## Le contenu (compendiums)

Le système fournit les **règles**, pas le **contenu** : armes, sorts, augmentations et pouvoirs sont livrés par un module de compendiums séparé. Installez-le comme un module classique, puis activez-le dans **Réglages → Gérer les modules** de votre monde.

Sans ce module, le système fonctionne, mais certaines créations automatiques (attaques naturelles d'un esprit, pouvoirs d'un sprite) ne trouveront rien à poser sur la fiche. Voir [Réglages du système](Reglages-du-systeme#compendiums-de-référence-monde) pour indiquer au système où chercher.

### Les modules (1.2.0, Foundry V14)

Chaque module s'installe par son manifeste (**Modules complémentaires** → **Installer un module** → **URL du Manifeste**) ; ensuite, Foundry propose lui-même ses mises à jour. La Lite du Mégapack est livrée avec le système ; le Mégapack complet, s'il est installé, prend sa place. Installez-le **avant** le Concepteur.

| Module | Version | Manifeste |
|---|---|---|
| **Câblage Maison** (Règles Maison en pack, volets décochés par défaut ; exige la 1.0) | 0.3.0 | `https://www.dropbox.com/scl/fi/q18axxhd7lmxy2lkubszh/module.json?rlkey=izfxr4qyogbppd1t9hlv5vmuf&dl=1` |
| **Augur — VF (Shadowrun 5)** (demande les modules Augur, payants, chez leur auteur) | 0.3.0 | `https://www.dropbox.com/scl/fi/nyl6tfup3fxrxb4wekvhk/module.json?rlkey=z4tfzqo6pjezls3h81q99l9og&dl=1` |
| **Casino SR5** (demande Gambit's Games, payant, chez son auteur ; exige la 1.0) | 0.4.0 | `https://www.dropbox.com/scl/fi/k9o73ooulg170jrhfll1s/module.json?rlkey=a0xf2s7xabts77l39eomwt1xv&dl=1` |
| Mégapack SR5 (exige la 1.2.0) | 2.4.0 | `https://www.dropbox.com/scl/fi/dundxf0driu4s2hty40k7/module.json?rlkey=lbrh4gnwa5o9snv5jj1tvaagw&dl=1` |
| Mégapack Lite — **abandonné** : la Lite est dans le système depuis la 1.0 ; ne plus l'installer, et le désactiver s'il est présent | 2.0.23 | `https://www.dropbox.com/scl/fi/xci3wd02qwvn3bwc69nw7/module.json?rlkey=gcwpcq7mu0hbqubm4trd1myni&dl=1` |
| Concepteur de personnage (exige la 1.0 ; la 1.1.1 pour l'Amplification des monades) | 0.16.0 | `https://www.dropbox.com/scl/fi/h32uhi0wrkt5qlk20akqg/module.json?rlkey=3wi5gja8o1rnd9ym6z7b9kf4c&dl=1` |
| Matrice (exige la 1.1) | 1.3.0 | `https://www.dropbox.com/scl/fi/uc3l05c8jz6d6oc08kja3/module.json?rlkey=un4g0l8la2id63z22io7kgbx8&dl=1` |
| Topologie | 0.6.0 | `https://www.dropbox.com/scl/fi/zv5igln0aiwrdhsjvjdrf/module.json?rlkey=rbwvual0iqaggpnh99ud9u42j&dl=1` |
| Landing Page et Metroplexes (exige la 1.1) | 1.10.0 | `https://www.dropbox.com/scl/fi/hiexh2dp2uif5eqzlkcro/module.json?rlkey=micm5d62zwoepu1hrg8k9ibt7&dl=1` |
| Technologie prototype (exige la 1.0) | 0.4.0 | `https://www.dropbox.com/scl/fi/57gsph29rnskhy8cv6i4i/module.json?rlkey=vishxav2jboqcidwwppb3vhal&dl=1` |
| Technomancers+ | 0.3.0 | `https://www.dropbox.com/scl/fi/3gxxgo6pecmrcx8too1ap/module.json?rlkey=la6a2upuzkfurroftg25ks5v6&st=lk27l8zl&dl=1` |
| Technomancers+ Lite | 0.3.0 | `https://www.dropbox.com/scl/fi/fq8m8vo9lrlv7slwepfcp/module.json?rlkey=2ib6ha9a1yjbpy3a7rwja0elv&st=0g4o9zt4&dl=1` |

## Mettre à jour

> ⚠️ **Avant toute mise à jour, sauvegardez votre monde.** Le dossier à copier est `Data/worlds/<nom-du-monde>` dans votre dossier de données Foundry.

**Foundry propose lui-même la mise à jour**, comme pour un module : le système installé par l'adresse GitHub (ou par l'adresse Dropbox de la djamz.17) (voir [Quelle version installer ?](#quelle-version-installer-)) apparaît avec un bouton de mise à jour dans l'onglet **Systèmes** dès qu'une nouvelle version est publiée.

**Installé par un ancien lien GitHub (djamz.16 ou avant) ?** Ce manifeste renvoie à sa propre version, Foundry n'y verra jamais de mise à jour, et le lien va cesser de fonctionner. Réinstallez **une dernière fois** :

1. Sauvegardez le monde (voir ci-dessus).
2. Écran d'accueil → **Systèmes** → **sr5** → **Désinstaller** (vos mondes ne sont pas touchés).
3. **Installer un système** → collez l'adresse GitHub ci-dessus dans **URL du Manifeste**.
4. Ouvrez le monde : il s'ouvre tel quel.

L'alpha officielle de shadowfoundry suit un canal (`pre-release-alpha`) : installée par ce lien, Foundry peut signaler ses nouvelles versions dans **Systèmes**.

Au premier lancement après une mise à jour, le système peut exécuter une **migration** : les fiches sont converties au nouveau format. Laissez la fenêtre travailler jusqu'au bout sans rafraîchir la page. Sur un gros monde, cela peut prendre une minute.

## Versions alpha

Les versions `13.0.0-djamz.N` (fork) et `13.0.0-alpha.x` (shadowfoundry) sont des versions de développement pour Foundry v13. Elles sont utilisables mais peuvent contenir des régressions : ne les installez pas sur un monde de campagne sans sauvegarde récente. Avant d'installer, lisez la section de la version dans le [Changelog](Changelog) : elle dit quels modules l'accompagnent (Mégapack, compendiums).

## Désinstaller ou revenir en arrière

Foundry ne permet pas de rétrograder un système depuis l'interface. Pour revenir à une version antérieure :

- **Par l'archive** :
  1. Fermez le monde.
  2. Récupérez l'archive de la version voulue (`sr5_13.0.0-djamz.N.zip`). Chaque version a son archive dans les [publications](https://github.com/DjamZee/sr5-unofficial/releases) (`sr5.zip`) ; celles de la djamz.17 et d'avant ne sont plus servies. Les versions de shadowfoundry sont sur [ses publications](https://github.com/shadowfoundry/sr5/releases).
  3. Remplacez le contenu du dossier `Data/systems/sr5` par celui de l'archive, puis rouvrez le monde depuis la sauvegarde faite avant la mise à jour.

Ne récupérez jamais le système par un clone du dépôt Git : il lui manquerait ses styles.

Attention : si une migration a déjà tourné, les fiches sont au format récent et l'ancienne version peut ne plus savoir les lire. D'où la sauvegarde.

## Ça ne marche pas ?

Voir la [FAQ](FAQ).
