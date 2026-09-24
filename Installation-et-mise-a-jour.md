# Installation et mise à jour

## Prérequis

| | |
|---|---|
| Foundry VTT | **version 13** (minimum 13, vérifiée 13.351) |
| Navigateur | Chrome, Edge ou l'application Foundry. Firefox fonctionne mais est moins testé |
| Langues | Français et anglais fournis avec le système |

Le système n'est **pas** compatible Foundry v12 ou antérieur : installez-le sur un monde v13.

## Installer le système

1. Dans l'écran d'accueil de Foundry, onglet **Game Systems** → **Install System**.
2. Si « Shadowrun 5 » apparaît dans la liste, cliquez sur **Install**.
3. Sinon, collez ce lien dans le champ **Manifest URL** :

```
https://github.com/shadowfoundry/sr5/releases/latest/download/system.json
```

4. Créez un monde (**Game Worlds** → **Create World**) et choisissez **Shadowrun 5** comme système.

## Le contenu (compendiums)

Le système fournit les **règles**, pas le **contenu** : armes, sorts, augmentations et pouvoirs sont livrés par un module de compendiums séparé. Installez-le comme un module classique, puis activez-le dans **Réglages → Gérer les modules** de votre monde.

Sans ce module, le système fonctionne, mais certaines créations automatiques (attaques naturelles d'un esprit, pouvoirs d'un sprite) ne trouveront rien à poser sur la fiche. Voir [Réglages du système](Reglages-du-systeme#compendiums-de-référence-monde) pour indiquer au système où chercher.

## Mettre à jour

Dans **Game Systems**, une pastille signale les mises à jour disponibles ; cliquez sur **Update**.

> ⚠️ **Avant toute mise à jour, sauvegardez votre monde.** Le dossier à copier est `Data/worlds/<nom-du-monde>` dans votre dossier de données Foundry.

Au premier lancement après une mise à jour, le système peut exécuter une **migration** : les fiches sont converties au nouveau format. Laissez la fenêtre travailler jusqu'au bout sans rafraîchir la page. Sur un gros monde, cela peut prendre une minute.

## Versions alpha

Les versions `13.0.0-alpha.x` sont des versions de développement pour Foundry v13. Elles sont utilisables en partie mais peuvent contenir des régressions : ne les installez pas sur un monde de campagne sans sauvegarde récente.

## Désinstaller ou revenir en arrière

Foundry ne permet pas de rétrograder un système depuis l'interface. Pour revenir à une version antérieure :

1. Fermez le monde.
2. Téléchargez le `sr5.zip` de la version voulue depuis les [releases](https://github.com/shadowfoundry/sr5/releases).
3. Remplacez le contenu du dossier `Data/systems/sr5` par celui de l'archive.

Attention : si une migration a déjà tourné, les fiches sont au format récent et l'ancienne version peut ne plus savoir les lire. D'où la sauvegarde.

## Ça ne marche pas ?

Voir la [FAQ](FAQ).
