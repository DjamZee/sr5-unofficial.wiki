# Installation et mise à jour

## Prérequis

| | |
|---|---|
| Foundry VTT | **version 13** (minimum 13, vérifiée 13.351) |
| Navigateur | Chrome, Edge ou l'application Foundry. Firefox fonctionne mais est moins testé |
| Langues | Français et anglais fournis avec le système |

Le système n'est **pas** compatible Foundry v12 ou antérieur : installez-le sur un monde v13.

## Quelle version installer ?

Ce wiki décrit **l'alpha du fork** ([DjamZee/sr5](https://github.com/DjamZee/sr5/releases)). Elle porte le même identifiant (`sr5`) que le système officiel de [shadowfoundry](https://github.com/shadowfoundry/sr5/releases) : installer l'un **remplace** l'autre sur votre Foundry.

| Vous voulez | Lien du manifeste |
|---|---|
| **L'alpha du fork** (ce que décrit ce wiki) | `https://github.com/DjamZee/sr5/releases/download/13.0.0-djamz.N/system.json` — remplacez **N** par le numéro de la version |
| L'alpha officielle de shadowfoundry pour Foundry v13 | `https://github.com/shadowfoundry/sr5/releases/download/pre-release-alpha/system.json` |

> ⚠️ Le fork ne publie que des **préversions** : chez lui, un lien en `releases/latest/download/…` n'existe pas (GitHub répond « introuvable »). Prenez toujours le lien **par version**.
>
> Le lien officiel `https://github.com/shadowfoundry/sr5/releases/latest/download/system.json` mène à la version stable **12.0.5**, faite pour **Foundry v12** : elle ne convient pas à Foundry v13.

### Où trouver le numéro de version

- Sur la page des [publications du fork](https://github.com/DjamZee/sr5/releases) : la plus récente est en haut, intitulée `13.0.0-djamz.N` ; son fichier `system.json` est le manifeste à coller (clic droit → copier l'adresse du lien).
- Dans le [Changelog](Changelog) : chaque section `13.0.0-djamz.N` correspond à une publication.
- Pour savoir quelle version est **installée** : onglet **Systèmes** de l'écran d'accueil, le numéro s'affiche à côté de « Shadowrun 5 ».

Exemple, pour la djamz.14 :

```
https://github.com/DjamZee/sr5/releases/download/13.0.0-djamz.14/system.json
```

## Installer le système

1. Dans l'écran d'accueil de Foundry, onglet **Systèmes** → **Installer un système de jeu**.
2. En bas de la fenêtre, collez le lien du manifeste (voir ci-dessus) dans le champ **URL du Manifeste**, puis lancez l'installation. La recherche dans la liste propose le système officiel, pas le fork.
3. Créez un monde (**Mondes** → **Créer un monde**) et choisissez **Shadowrun 5** comme système.

Le manuel utilisateur reprend ces étapes pas à pas : chapitre **0.2, « Installer et mettre à jour »**.

## Le contenu (compendiums)

Le système fournit les **règles**, pas le **contenu** : armes, sorts, augmentations et pouvoirs sont livrés par un module de compendiums séparé. Installez-le comme un module classique, puis activez-le dans **Réglages → Gérer les modules** de votre monde.

Sans ce module, le système fonctionne, mais certaines créations automatiques (attaques naturelles d'un esprit, pouvoirs d'un sprite) ne trouveront rien à poser sur la fiche. Voir [Réglages du système](Reglages-du-systeme#compendiums-de-référence-monde) pour indiquer au système où chercher.

## Mettre à jour

> ⚠️ **Avant toute mise à jour, sauvegardez votre monde.** Le dossier à copier est `Data/worlds/<nom-du-monde>` dans votre dossier de données Foundry.

**Pour l'alpha du fork, Foundry ne propose pas la mise à jour tout seul.** Le manifeste d'une préversion du fork renvoie à sa propre version (celui de la djamz.14 renvoie à la djamz.14) : la vérification des mises à jour de Foundry ne trouve donc jamais rien de plus récent. Pour passer à la version suivante :

1. Repérez le numéro de la nouvelle version (voir [Où trouver le numéro de version](#où-trouver-le-numéro-de-version)).
2. Installez-la par **son** lien de manifeste, comme une première installation : elle remplace la version en place.
3. Ouvrez le monde.

L'alpha officielle de shadowfoundry suit un canal (`pre-release-alpha`) : installée par ce lien, Foundry peut signaler ses nouvelles versions dans **Systèmes**.

Au premier lancement après une mise à jour, le système peut exécuter une **migration** : les fiches sont converties au nouveau format. Laissez la fenêtre travailler jusqu'au bout sans rafraîchir la page. Sur un gros monde, cela peut prendre une minute.

## Versions alpha

Les versions `13.0.0-djamz.N` (fork) et `13.0.0-alpha.x` (shadowfoundry) sont des versions de développement pour Foundry v13. Elles sont utilisables mais peuvent contenir des régressions : ne les installez pas sur un monde de campagne sans sauvegarde récente. Avant d'installer, lisez la section de la version dans le [Changelog](Changelog) : elle dit quels modules l'accompagnent (Mégapack, compendiums).

## Désinstaller ou revenir en arrière

Foundry ne permet pas de rétrograder un système depuis l'interface. Pour revenir à une version antérieure :

- **Par le manifeste** : installez l'ancienne version par son propre lien (`…/13.0.0-djamz.N/system.json` avec l'ancien numéro), puis rouvrez le monde depuis la sauvegarde faite avant la mise à jour.
- **Par l'archive**, si cela ne passe pas :
  1. Fermez le monde.
  2. Téléchargez l'archive de la version voulue depuis les [publications du fork](https://github.com/DjamZee/sr5/releases) (`sr5_13.0.0-djamz.N.zip`) ou depuis celles de [shadowfoundry](https://github.com/shadowfoundry/sr5/releases).
  3. Remplacez le contenu du dossier `Data/systems/sr5` par celui de l'archive.

Ne récupérez jamais le système par un clone du dépôt Git : il lui manquerait ses styles.

Attention : si une migration a déjà tourné, les fiches sont au format récent et l'ancienne version peut ne plus savoir les lire. D'où la sauvegarde.

## Ça ne marche pas ?

Voir la [FAQ](FAQ).
