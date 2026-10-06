# Monde astral : champ magique, mana gris, blight, esprits

Cette page réunit ce que le système automatise des suppléments *Aetherologie*, *Shadow Spells*, *Arcanes Interdites* et *Better Than Bad* autour de l'astral. _(depuis la djamz.11)_

---

## Le champ magique va de −24 à +24

Le champ magique d'une scène se règle dans **Configurer la scène > Champ magique** (voir [Scènes](Configuration-de-scene)).

- **Valeur positive (domaine)** : la tradition alignée gagne la valeur en Limite ; toutes les autres la perdent en dés.
- **Valeur négative (reflux, vide de mana)** : c'est un **malus pour tout le monde**, quel que soit l'alignement. Un champ de −5 retire 5 dés à chaque jet de magie _(Aetherologie p. 34)_.
- La valeur est bornée de −24 à +24.

> Avant ce correctif, un champ négatif donnait par erreur un bonus aux traditions non alignées. C'était vrai aussi pour un gabarit de zone ; les deux sont corrigés.

---

## Phénomènes astraux

Le menu **Phénomène astral**, au-dessus de l'indice, remplit l'indice et l'alignement d'un clic. Le livre donne des fourchettes : la valeur proposée est le milieu, et vous pouvez la modifier.

| Phénomène | Indice proposé | Ce que fait le système |
|---|---|---|
| Faille astrale | 0 | rappel seulement |
| Haut-fond astral | 0 | rappel : basculer en perception astrale y est une Action gratuite |
| La Brume | +6 (3 à 10) | ajoute sa Puissance au **bruit matriciel** de la scène |
| Daoineann Draoidheil | +10 (8 à 12) | aligné sur la tradition druidique |
| Fovéa | −9 (−7 à −12) | reflux |
| Nuage Maya | +15 (14 à 16) | ajoute sa Puissance au **bruit matriciel** |
| Le Voile | +13 (12 à 14) | — |
| Le Vide | −16 (−13 à −20) | reflux |
| Tempête mana | à saisir | renvoi au Grimoire des Ombres p. 36 |

L'indicateur en bas à gauche affiche le nom du phénomène. Son **infobulle** rappelle les effets que le système laisse au MJ : malus de Perception, test de Sang-froid, déviation des sorts, perte de Puissance des préparations, etc. _(Aetherologie p. 33-35)_

---

## Rituels Flux mana et Creux mana

Les deux rituels sont dans le compendium **Rituels** _(Shadow Spells p. 25)_.

1. Le rituel se joue comme d'habitude : préparation, scellement, jet, résistance.
2. S'il réussit, la carte affiche au **MJ** le bouton **Appliquer Flux mana à la scène (+1, X h)** ou **Appliquer Creux mana à la scène (−1, X h)**.
3. Le champ de la scène se rapproche de 0 de 1 point pendant **[Puissance] heures de jeu**.

Règles appliquées :
- **Flux mana** ne réussit que sur un champ **négatif**, **Creux mana** que sur un champ **positif**. Sinon, le bouton explique l'échec ; le Drain reste à résister. Le texte de Creux mana se contredit en VF comme en VO ; c'est l'arbitrage de DjamZ.
- Plusieurs rituels **se cumulent**, mais le champ ne passe jamais de l'autre côté de 0 (arbitrage de DjamZ).
- Le rayon de Puissance × 100 m n'est pas géré : toute la scène compte.

La fenêtre de scène liste les rituels en cours, avec leur temps restant et une corbeille pour en retirer un. Un rituel expiré disparaît quand le MJ avance l'horloge (voir [Calendrier](Calendrier)).

---

## Mana gris

Deux objets, dans les compendiums _(Better Than Bad p. 140-141)_ :

- **Intégration de mana gris** : accessoire d'armure, indice 1 à 6, à brancher sur l'armure.
- **Tatouage de mana gris** : implant, indice 1 à 3, qui coûte 0,1 point d'Essence par indice (rendu dès qu'on le retire).

Ils **ne se cumulent pas** : seul l'indice le plus haut compte. Leurs effets :

- **+indice dés** pour résister à un sort, un sort direct ou un pouvoir magique. Rien contre un **focus d'arme**, qui reste une attaque physique.
- Un **Éveillé** qui le porte perd **l'indice en dés** sur tout jet lié à sa Magie.
- Un **sort maintenu** lancé en le portant perd **1 de Puissance et 1 succès** (arbitrage de DjamZ). Un message le signale.

Le livre dit que l'armure joue aussi contre les sorts **bénéfiques**. Le système ne fait pas de jet de résistance aux sorts bénéfiques : cette partie n'est pas automatisée.

---

## Blight

Deux toxines s'ajoutent au bouton **Toxines du livre** : **Blight** (injection, Puissance 12) et **Blight + DMSO** (contact) _(Better Than Bad p. 141)_. Voir [Toxines](Toxines).

- Si la résistance laisse une Puissance, l'effet **Coupé de la manasphère** s'applique : la Magie tombe à 0 pendant **max(1, 12 − la plus haute de Constitution et Magie) heures**.
- Un être de **nature duale** subit aussi **−4 dés** à toutes ses actions.
- Un profane n'est pas touché.
- Avec du DMSO, l'Éveillé résiste avec sa Résistance au Drain : c'est rappelé sur la carte, le MJ l'applique.
- Sous l'effet, **aucune magie, sous quelque forme que ce soit** _(Better Than Bad p. 141)_ : le système refuse, avec le même message, le lancement de sorts, l'ouverture d'un rituel et la participation à celui d'un autre (son aide n'est pas comptée), l'invocation, le lien et le bannissement d'esprits, le contresort (plus de dés de défense contre les sorts), l'alchimie (création d'une préparation), l'artifice et le désenchantement. Les **pouvoirs d'adepte sont désactivés** : leur jet est refusé, ils ne s'allument plus, et leurs effets ne comptent plus tant que dure le blight. **Déclencher une préparation déjà faite reste permis** : elle agit par son propre Potentiel. _(Après la djamz.11, en relecture.)_
- L'**astral** est coupé aussi : perception et projection astrales, Observation astrale, Combat astral. Un être de nature duale le perd aussi, et subit −4 dés à toutes ses actions _(« affectées de manière similaire »)_ ; un esprit garde son astral, la page ne le nommant que pour le DMSO. Quand le blight frappe, le MJ actif **met fin aux sorts maintenus** (leur gabarit de zone est retiré), **désactive les focus actifs** et **ramène en initiative physique** un personnage en projection astrale ; tant que dure l'effet, focus et sorts maintenus ne se rallument pas, et un focus forcé ne donne rien. À la fin de l'effet, rien ne revient seul : le joueur ou la joueuse réactive ses focus. _(Après la djamz.11, en relecture.)_

---

## Nouveaux types d'esprit

Le compendium **Types d'esprit** réunit treize types d'*Arcanes Interdites*, recopiés de la VO, parce que la VF contient des coquilles. Voir [Types d'esprit](Types-d-esprit-personnalises).

- **Nécrotiques** (p. 50) : carcasses, cadavres, pourriture, feu pâle, détritus.
- **Sauvages urbains** (p. 173) : céramiques, métal, énergie, ondes radio.
- **Véhicules** (p. 174-175) : navires, trains, voitures, appareils volants. Ils ont les pouvoirs **Évasion**, **Manœuvre** et **Furtivité**, qui valent l'autosoft du même nom à la Puissance de l'esprit.

Sept pouvoirs sont ajoutés : Évasion, Manœuvre, Furtivité, Hantise, Coriace, Attaque en piqué et Compétence. Armure, Renforcement, Tempête et Toucher paralysant sont désormais retrouvés par les fiches d'esprit.

**Esprits nécrotiques et Magie** : chaque esprit nécrotique sur la fiche du mage lui retire **1 point de Magie**, qu'il soit lié ou non, tant qu'il est là. Retirer l'esprit rend le point _(Arcanes Interdites p. 50)_.

Ce qui n'est pas fait : la réputation, l'appel et la négociation des esprits sauvages (règle optionnelle, p. 169-171).
