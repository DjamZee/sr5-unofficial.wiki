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

Décocher des cases sur la fiche **réveille** un personnage assommé par ses dommages, dès qu'aucun moniteur n'est plein.

Les cases **grisées** sont verrouillées : le personnage n'a pas cette case-là — c'est un moniteur plus court que la moyenne.

---

## Encaisser des dommages

Quand un jet de résistance applique des dommages, le système coche les cases lui-même, en comptant sur la **longueur réelle** du moniteur : celle que la fiche affiche, calculée depuis la Constitution et la Volonté du moment.

> **Depuis la djamz.8.** Avant cela, un personnage, un PNJ ou un esprit **tout juste créé** encaissait comme si ses moniteurs avaient **0 case** : **5 dommages physiques le tuaient**, alors que sa fiche affichait 10 cases. Et un personnage dont une valeur avait été modifiée par clic gardait la longueur de moniteur **de ce moment-là** : une Constitution montée ensuite ne rallongeait pas le moniteur au moment d'encaisser. Même chose pour la limite physique : avec l'ancienne lecture, **tout dommage mettait à terre**. Rien à faire sur vos fiches : elles sont justes dès cette version, sans migration.

### Un moniteur plein

Un moniteur ne compte jamais plus de cases qu'il n'en a : l'excédent passe au moniteur suivant comme le veut la règle, il n'est plus gardé en réserve.

- **Un personnage** dont le moniteur étourdissant ou physique est plein est **assommé** _(p. 171)_. Une guérison, une régénération ou des cases décochées le **réveillent** dès qu'aucun moniteur n'est plein. Un statut Inconscient posé à la main par le meneur reste en place, et les morts restent morts _(p. 209)_.
- **Un esprit** est **dissipé** dès que l'un de ses deux moniteurs est plein, l'étourdissant compris _(p. 305)_ ; l'excédent d'étourdissant passe toujours au physique. Un **guetteur** et un **homoncule**, qui n'ont qu'un moniteur, sont eux aussi dissipés.
- **Une brute** pleine est **hors de combat**, pas morte _(p. 381)_. Elle ne meurt que si l'attaque qui l'a mise à terre était physique et **dépassait** sa Constitution ; une blessure égale à sa Constitution la laisse en vie.

> **Depuis la djamz.8.** Avant cela, un moniteur pouvait afficher 13 cases sur 10, et l'excédent mangeait la guérison suivante ; rien ne réveillait un personnage assommé ; un esprit à l'étourdissant plein tombait inconscient au lieu d'être dissipé ; un guetteur ou un homoncule ne pouvait ni encaisser ni être soigné.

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

La carte de chat propose ensuite un bouton **Soigner N cases** : cliquez, les cases se décochent. **Le patient est le jeton ciblé** au moment du test, à défaut le jeton sélectionné — jamais le soigneur, sauf s'il se soigne lui-même. Si le patient a un moniteur physique et un moniteur étourdissant, le bouton demande lequel soigner ; s'il n'en a qu'un (brute, guetteur, IA), c'est celui-là. Le malus du patient Éveillé ou Émergé ne s'applique qu'à un patient qui a de la Magie ou de la Résonance _(p. 208)_.

> **Depuis la djamz.8.** Avant cela, avec une cible, le bouton soignait le soigneur ; un esprit n'était pas soigné ; et un échec critique sans cible plantait au lieu d'infliger ses 1D3 cases.

**Armure complète** _(Livre de base, p. 207)_ — soigner quelqu'un à travers une armure intégrale est plus difficile : les effets sont divisés par deux, arrondis au supérieur, avant le plafond fixé par l'indice de Premiers soins. Pour que le système le sache, cochez **Armure complète** dans l'onglet d'édition de l'armure (décochée par défaut). Seule une armure **portée** compte, pas une armure rangée.

- Si vous **ciblez** le blessé avant le jet, la carte affiche directement le bon nombre : « Soigner 2 cases de dommages (armure complète : effets divisés par deux) ».
- Si vous le **sélectionnez** seulement au moment du clic, la carte garde le nombre plein, mais le soin appliqué est divisé et une notification le dit.

Les cases ajoutées par un échec critique ne sont pas divisées.

Un échec est annoncé comme tel — les premiers soins ne se retentent pas indéfiniment sur la même blessure.

**Ce que les premiers soins ne soignent pas** _(depuis la djamz.9)_ : un appareil ou un drone (les premiers soins sont des soins médicaux, _p. 150_), et un patient sans moniteur physique ni étourdissant _(p. 207)_. Le test s'arrête avec un avertissement. **Sans meneur connecté**, le soin s'applique une fois et la carte dit ce qu'elle n'a pas pu transmettre.

**Armure renforcée** : ses succès automatiques (la moitié de l'écart entre l'indice et la PA) sont **arrondis au supérieur** _(p. 397)_, et elle protège quand la VD modifiée est **inférieure ou égale** à son indice. _(depuis la djamz.9)_

### La guérison naturelle et la Médecine

La compétence **Médecine** utilise le même dialogue de conditions. La guérison naturelle se lance en cliquant sur le moniteur ; c'est un test étendu, dont chaque **Nouveau jet** repart de la réserve de base.

**L'étourdissant guérit avant le physique** _(p. 207)_ : tant que le personnage a des dommages étourdissants, la guérison naturelle des dommages physiques est refusée — au lancement, au bouton de soin d'une carte déjà postée, et au **Nouveau jet**. Les premiers soins, la Médecine et le sort Soins ne sont pas concernés.

Une carte de guérison physique tirée **pendant** l'étourdissement reste valable une fois l'étourdissant guéri : son bouton fonctionne de nouveau. Le meneur peut toujours demander de relancer.

> **Depuis la djamz.8.** Avant cela, la guérison physique ne tenait aucun compte de l'étourdissant.

---

## Voir aussi

- [Fiche de personnage](Fiche-de-personnage)
- [Limites, Chance et complications](Limites-Chance-et-complications)
