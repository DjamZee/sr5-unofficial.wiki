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

## Les tables aléatoires imbriquées

Une table dont un résultat en tire une autre — un générateur de contacts qui enchaîne le genre, le métatype, l'âge — doit désigner cette autre table par son adresse **dans le compendium**, jamais par celle du monde.

Une table montée à la main dans un monde, puis versée dans un paquet, garde l'adresse du monde. Chez le MJ qui installe le module, Foundry cherche alors la sous-table parmi ses propres tables, ne trouve rien, et le tirage ne rend rien : la sous-table paraît vide et le générateur reste muet, sans le moindre message. Le même piège vaut pour un résultat qui désigne un acteur ou un objet.

La vérification tient en un tirage : ouvrez la table mère depuis le compendium installé et lancez-la. Si une ligne du résultat sort vide, son renvoi est cassé.

Pensez aussi à la formule : elle doit couvrir exactement les plages de la table. Un `1d15` sur seize lignes ne sort jamais la seizième, et un `1d50` sur quarante lignes reste muet une fois sur cinq.

## Le droit d'auteur

Le système ne contient **aucun texte** issu des ouvrages officiels, et c'est ce qui lui permet d'exister. Un module de contenu qui recopierait les descriptions des livres n'est pas distribuable publiquement.

Des statistiques de jeu saisies pour votre table sont une chose ; republier le texte d'un livre en est une autre.

## Voir aussi

- [Navigateur de compendiums](Navigateur-de-compendiums)
- [Tables aléatoires](Tables-aleatoires)
- [Contribuer](Contribuer)
