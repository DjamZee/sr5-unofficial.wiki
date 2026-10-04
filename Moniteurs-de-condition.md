# Moniteurs de condition et guérison

Les moniteurs sont en bas de la fiche, visibles quel que soit l'onglet ouvert. Ce sont eux qui disent dans quel état est le personnage — et ils alimentent automatiquement le malus de blessure de tous ses jets.

---

## Les quatre moniteurs

| Moniteur | Ce qu'il reçoit |
|---|---|
| **Physique** | Balles, lames, chutes — tout ce qui abîme le corps |
| **Étourdissant** | Coups non létaux, Drain, fatigue |
| **Matriciel** | Dégâts subis dans la Matrice |
| **Chance** | Points de Chance dépensés |

Le moniteur physique se prolonge par un **surplus** : les cases au-delà du moniteur, celles où l'on commence à mourir.

## Cocher, décocher, remettre à zéro

- **Clic** sur une case : cocher ou décocher les dégâts.
- **Clic sur le nom du moniteur** : tout remettre à zéro.

Le malus de blessure est recalculé aussitôt et s'applique à tous les jets, sans rien avoir à cocher dans le dialogue.

Les cases **grisées** sont verrouillées : le personnage n'a pas cette case-là — c'est un moniteur plus court que la moyenne.

---

## Encaisser des dommages

Quand un jet de résistance applique des dommages, le système coche les cases lui-même, en comptant sur la **longueur réelle** du moniteur : celle que la fiche affiche, calculée depuis la Constitution et la Volonté du moment.

> ⚠️ **À partir de la djamz.8.** Avant cela, un personnage, un PNJ ou un esprit **tout juste créé** encaissait comme si ses moniteurs avaient **0 case** : **5 dommages physiques le tuaient**, alors que sa fiche affichait 10 cases. Et un personnage dont une valeur avait été modifiée par clic gardait la longueur de moniteur **de ce moment-là** : une Constitution montée ensuite ne rallongeait pas le moniteur au moment d'encaisser. Même chose pour la limite physique : avec l'ancienne lecture, **tout dommage mettait à terre**. Rien à faire sur vos fiches : elles sont justes dès cette version, sans migration.

---

## Les blessures aggravées

Une case marquée comme **blessure aggravée** est signalée visuellement. Elle **compte double pour les soins** : il faut deux succès de guérison pour l'effacer.

Un clic droit sur la case retire la marque.

Ces blessures sont posées automatiquement par ce qui les inflige selon la règle (_Howling Shadows_), et le système annonce dans le chat combien ont été appliquées.

---

## Soigner

Deux temps, comme dans le livre.

### Les premiers soins

Un test de **Premiers soins**, dont le dialogue demande deux choses :

- les **fournitures médicales** : aucunes, improvisées, ou médikit sans fil ;
- les **conditions** de soin : bonnes (installation médicale stérilisée), moyennes (intérieur), inconfortables (rue ou nature), mauvaises (combat, mauvais temps, marécage), terribles (feu, orage violent).

La carte de chat propose ensuite un bouton **Soigner N cases** : cliquez, les cases se décochent.

**Armure complète** _(Livre de base, p. 207)_ — soigner quelqu'un à travers une armure intégrale est plus difficile : les effets sont divisés par deux, arrondis au supérieur, avant le plafond fixé par l'indice de Premiers soins. Pour que le système le sache, cochez **Armure complète** dans l'onglet d'édition de l'armure (décochée par défaut). Seule une armure **portée** compte, pas une armure rangée.

- Si vous **ciblez** le blessé avant le jet, la carte affiche directement le bon nombre : « Soigner 2 cases de dommages (armure complète : effets divisés par deux) ».
- Si vous le **sélectionnez** seulement au moment du clic, la carte garde le nombre plein, mais le soin appliqué est divisé et une notification le dit.

Les cases ajoutées par un échec critique ne sont pas divisées.

Un échec est annoncé comme tel — les premiers soins ne se retentent pas indéfiniment sur la même blessure.

**Ce que les premiers soins ne soignent pas** _(djamz.9)_ : un appareil ou un drone (les premiers soins sont des soins médicaux, _p. 150_), et un patient sans moniteur physique ni étourdissant _(p. 207)_. Le test s'arrête avec un avertissement. **Sans meneur connecté**, le soin s'applique une fois et la carte dit ce qu'elle n'a pas pu transmettre.

**Armure renforcée** : ses succès automatiques (la moitié de l'écart entre l'indice et la PA) sont **arrondis au supérieur** _(p. 397)_, et elle protège quand la VD modifiée est **inférieure ou égale** à son indice. _(djamz.9)_

### La guérison naturelle et la Médecine

La compétence **Médecine** utilise le même dialogue de conditions. La récupération naturelle reste à arbitrer par le MJ, moniteur en main.

---

## Voir aussi

- [Fiche de personnage](Fiche-de-personnage)
- [Limites, Chance et complications](Limites-Edge-et-glitchs)
