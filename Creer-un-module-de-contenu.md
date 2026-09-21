# Créer un module de contenu

Le système fournit les règles, pas le matériel : armes, sorts, augmentations et pouvoirs vivent dans des **modules de compendiums**. Voici ce qu'il faut savoir pour en faire un.

---

## Le principe

Un module de contenu est un module Foundry ordinaire : un `module.json`, des compendiums d'Items et d'Acteurs. Les documents qu'il contient sont ceux du système sr5 — voir [Panorama des types d'objet](Panorama-des-objets).

## La règle d'or : les effets, pas les noms

Quand le système fabrique un acteur — un esprit invoqué, un sprite compilé — il va chercher ses attaques naturelles et ses pouvoirs dans les compendiums désignés par les [réglages](Reglages-du-systeme#compendiums-de-reference).

Il reconnaît ces objets à leurs **effets système**, jamais à leur nom :

| Ce que le système cherche | Effet système à poser |
|---|---|
| Armes de base, attaques naturelles | `baseOwnItem` |
| Pouvoirs de créature et d'esprit | `spiritPower` |
| Pouvoirs de sprite | `baseOwnItem`, `spritePower` |

Un compendium maison qui se contente de reprendre les intitulés officiels **ne fonctionnera pas** : les esprits arriveront nus. Reproduisez les effets.

Voir [Ajouter un effet via un Item](Ajouter-un-effet-via-un-Item) et [Référence des effets](Reference-des-effets).

## Se faire désigner dans les réglages

Il n'y a rien à déclarer : tout compendium d'Items présent dans le monde apparaît dans les trois listes de réglages. Le MJ choisit le vôtre à la place de l'option **Automatique**.

Si un compendium désigné disparaît — module désactivé, renommé — le réglage l'affiche comme _(introuvable)_ et le système avertit dans la console plutôt que d'échouer en silence. Évitez donc de renommer vos paquets entre deux versions.

## Les langues

Le module officiel fournit ses paquets par langue, et l'option **Automatique** suit la langue du monde. Si votre module est monolingue, dites-le dans sa description : le MJ devra le choisir explicitement.

## Le droit d'auteur

Le système ne contient **aucun texte** issu des ouvrages officiels, et c'est ce qui lui permet d'exister. Un module de contenu qui recopierait les descriptions des livres n'est pas distribuable publiquement.

Des statistiques de jeu saisies pour votre table sont une chose ; republier le texte d'un livre en est une autre.

## Voir aussi

- [Navigateur de compendiums](Navigateur-de-compendiums)
- [Contribuer](Contribuer)
