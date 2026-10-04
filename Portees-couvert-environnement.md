# Portées, couvert et environnement

Tout ce qui dépend de **la distance entre deux jetons** : la portée d'une arme à distance, l'allonge d'une arme de mêlée, la zone d'un sort, et les modificateurs que la scène impose.

Le système mesure lui-même cette distance sur la grille et en tire les malus. Ce qu'il faut savoir tient en une phrase : **il faut une cible désignée**, et l'échelle de votre scène compte.

---

## La distance est celle de votre grille, ramenée en mètres

Le système mesure la distance entre l'attaquant et la cible avec la règle de mesure de Foundry, puis **la ramène en mètres** avant de la comparer à quoi que ce soit — parce que les portées des armes sont écrites en mètres dans le livre _(p. 186)_.

Vous n'avez donc rien à régler : une scène en pieds donne les mêmes paliers qu'une scène en mètres. Une cible à 40 pieds est traitée comme une cible à 12 mètres. Les unités reconnues sont le **mètre** et le **pied** ; si vous écrivez autre chose dans le champ, le système considère que la scène est en mètres — voir [Configuration de scène](Configuration-de-scene).

Ce qui reste votre choix, dans **Configuration de la scène → Grille → Distance de la case**, c'est la **taille** d'une case.

> **Le réglage à recommander pour une battlemap :** celui de Foundry, **1,5 m par case** (5 pieds). C'est ce que la plupart des cartes du commerce supposent.

---

## Armes à distance : les quatre paliers

Chaque arme porte quatre valeurs — courte, moyenne, longue, extrême — et le malus vient du palier dans lequel tombe la cible _(p. 176)_ :

| Palier | Malus |
|---|---|
| Courte | — |
| Moyenne | -1 |
| Longue | -3 |
| Extrême | -6 |
| Au-delà de l'extrême | le tir est refusé |

**Les bornes sont incluses.** La table du livre écrit ses paliers `0–5`, `6–10`, `11–15`, `16–20` _(p. 186)_ : une cible **pile à 5 m** d'un pistolet lourd est à portée **courte**, pas moyenne. Et une cible **pile à la portée extrême** est à portée extrême — un mètre plus loin, le tir est refusé.

### Les portées ne sont pas toutes fixes

Trois familles d'armes, et c'est le type de l'arme qui décide :

| Famille | Comment les portées sont calculées |
|---|---|
| **Armes à feu** | Valeurs fixes de l'arme. |
| **Arcs, arbalètes, armes de jet** | **Force × un coefficient par palier** _(p. 186)_. Un arc entre les mains d'un personnage à Force 5 porte à 5 / 50 / 150 / 300 ; des couteaux de lancer, à 5 / 10 / 15 / 25. Les armes aérodynamiques gagnent un peu de longue et d'extrême. |
| **Attaques de créatures** (souffle nocif, crachat corrosif) | Constitution × un coefficient. |

Conséquence pratique : **les portées d'un même arc changent selon qui le tient.** Elles sont affichées sur la fiche de l'arme, et c'est là qu'il faut les lire plutôt que de les supposer.

### Fusils à pompe

Le palier de portée alimente aussi le réglage de **dispersion** : il modifie les dommages, la limite et la réserve de défense de la cible. Un shotgun change donc de comportement quand la cible change de palier.

**Sans réglage choisi, une arme est en petite dispersion** — celle qu'affiche sa fiche. Le livre ne donne pas de défaut _(p. 182)_ : c'est une décision du meneur. _(djamz.9)_

### Arcs et armes de jet

Tirer à l'arc ou lancer une arme est une **action simple** _(p. 166-167)_, et ne cumule **aucun recul progressif** : le recul est celui des armes à feu _(p. 177-180)_. _(djamz.9)_

---

## Mêlée : l'allonge se compte en cases

Le livre ne donne **aucune distance en mètres** pour la mêlée : l'Allonge y est un modificateur à la réserve de dés du défenseur, calculé sur la **différence** d'allonge entre les deux combattants _(p. 187)_.

Il faut pourtant bien décider qui est à portée sur une carte. La convention du système :

> **Une cible adjacente est toujours à portée, et chaque point d'Allonge ajoute une case.**

| Arme | Portée d'attaque |
|---|---|
| Mains nues, couteau (Allonge —) | la case voisine |
| Matraque télescopique, bâton (Allonge 1) | deux cases |
| Hache de combat (Allonge 2) | trois cases |

Un troll ajoute son allonge naturelle de +1 à celle de son arme _(p. 187)_ : avec un bâton, il atteint trois cases.

**La portée de mêlée suit donc l'échelle de la carte.** Sur une scène à 1,5 m par case, un couteau porte à 1,5 m ; sur une carte de ville à 20 m par case, il porterait à 20 m. Si vos scènes ont de grandes cases, la mêlée devient généreuse — c'est le prix d'une règle qui marche sur toutes les échelles.

Au-delà, le message **« La cible est trop éloignée »** s'affiche et le jet ne part pas.

---

## Il faut une cible désignée

La distance ne se mesure que si une cible est **ciblée** (clic droit sur le jeton, ou la touche `T`). Sans cible :

- aucun malus de portée n'est appliqué ;
- l'attaque de mêlée part quand même, sans contrôle de distance.

C'est à vous de cibler. Une seule cible à la fois : au-delà, le jet est refusé.

---

## Modificateurs environnementaux

La scène porte quatre réglages — **visibilité**, **lumière**, **éblouissement**, **vent** — décrits dans [Configuration de scène](Configuration-de-scene). Le système retient **la condition la plus pénalisante**, et monte d'un cran quand plusieurs conditions sont à égalité _(p. 176)_.

| Ligne | Malus |
|---|---|
| Rien | — |
| Léger | -1 |
| Modéré | -3 |
| Sévère | -6 |
| Extrême | -10 |

Ce qui s'applique dépend de l'action :

| Action | Colonnes retenues |
|---|---|
| Tir | Visibilité, lumière, éblouissement, **vent**, portée |
| Mêlée | Visibilité, lumière, éblouissement — **pas le vent** |
| Perception visuelle | Visibilité, lumière, éblouissement |

**La portée se cumule avec l'environnement.** « Notez que la portée est un modificateur environnemental » _(p. 176)_ : seule la condition la plus pénalisante compte, un cran plus haut si plusieurs sont aussi sévères. La fenêtre de jet garde la ligne **Environnement** et affiche une ligne **Portée (cumulée avec l'environnement)** qui ne donne que ce que la portée ajoute. Exemples : portée moyenne (−1) dans un brouillard modéré (−3) donne −3 et non −4 ; portée moyenne dans un brouillard léger, deux conditions légères à égalité, donne −3 et non −2. _(djamz.9)_

Les visions du personnage atténuent ces malus : voir [Types de vision](Types-de-vision).

> **Sur la version alpha, la mêlée ignore l'éblouissement.** Une modification en attente restreint la mêlée à la visibilité et à la lumière seules. La table du livre n'ayant qu'**une** colonne « Lumière / **Éblouissement** » _(p. 176)_, cette restriction fait perdre l'éblouissement en mêlée — un combattant pris dans un flashbang ne subit plus rien. C'est en cours de discussion ; si votre alpha se comporte ainsi, c'est pour cette raison.

> Le livre laisse une latitude au meneur _(p. 188)_ : si les deux combattants ont les mêmes systèmes de vision et donc les mêmes malus, il peut décider de les ignorer et de considérer que ça s'équilibre. Le système, lui, les applique — à vous de trancher à la table.

---

## Zones et gabarits

Un sort de zone, une grenade ou un lanceur posent un **gabarit** sur la carte. La distance est alors mesurée depuis le gabarit, et non depuis le lanceur.

- Un défenseur **hors de la zone** d'un sort n'est pas concerné : sa défense est refusée avec « La cible est trop éloignée ».
- Une grenade lancée **au-delà de la portée extrême** est refusée, et son gabarit retiré.

Les portées d'une grenade se calculent sur la **Force** du lanceur, comme celles d'une arme de jet.

**Sorts de zone indirects** — ils se lancent avec un seuil de 3 et dévient comme une grenade quand le seuil est manqué : voir [Sorts de zone, résistance et contresort](Sorts-de-zone-et-contresort). _(djamz.9)_

**Le rayon du gabarit est celui du livre**, exprimé en mètres : le rayon de souffle de la grenade, ou la Puissance du sort pour un sort de zone _(p. 282)_. Il est dessiné à la bonne taille quelle que soit l'unité de votre scène.

**Et une grenade qui rate son point de chute dévie du nombre de mètres que la table de déviation donne** _(p. 183)_ — pas d'autant de cases. Sur une grille à 1,5 m, une déviation de 3 mètres déplace le gabarit de deux cases.

---

## Brouillage de signal

Un appareil qui brouille le signal pose l'effet **Signal brouillé** sur les jetons situés **dans un rayon de 100 mètres**, quelle que soit l'unité dans laquelle la scène est dessinée. Les jetons plus éloignés ne sont pas touchés.

**Un jeton posé exactement à 100 mètres est brouillé** : le livre écrit ses frontières de distance borne haute comprise — la table des portées d'arme donne `0–5`, puis `6–10`, puis `11–15` _(p. 186)_.

Ce seuil n'est pas une valeur héritée : c'est celui de l'action **« Brouiller des signaux »**, qui ajoute les succès du test à l'indice de bruit « pour toute action matricielle effectuée par ou ciblant n'importe quel appareil se trouvant **dans un rayon de 100 mètres** » _(p. 239)_.

> **Le brouilleur que l'on achète, lui, n'a pas de rayon fixe.** C'est une autre règle _(p. 443)_ : il génère un bruit égal à son **Indice d'appareil**, réduit de 1 tous les 5 mètres en sphère, ou tous les 20 mètres pour un brouilleur directionnel (cône de 30°). Sa portée dépend donc de son indice — un indice 6 en sphère s'éteint à 30 mètres, un indice 1 à 5 mètres. Le rayon de 100 m ne s'y applique pas. Les murs, eux, sont laissés « à la discrétion du meneur de jeu » : le système ne les prend pas en compte.

Le signe est corrigé : le brouillage **ajoute** ses succès au bruit _(p. 239)_, et il s'applique sur la scène du brouilleur quelle que soit la scène affichée par le meneur. ⚠️ Un brouillage lancé avant l'alpha djamz.9 garde l'ancien signe jusqu'à son arrêt : **arrêtez-le et relancez-le**.

*Sur une scène dessinée à 1,5 m la case, aucune position ne tombe exactement sur 100 mètres — on passe de 99 à 100,5. La question de la borne ne se pose donc qu'aux échelles où 100 est un multiple de la case.*

---

## Voir aussi

- [Sorts de zone, résistance et contresort](Sorts-de-zone-et-contresort)
- [Matrice : IA, appareils et véhicules](Matrice-IA-et-appareils)
- [Anatomie d'un jet](Anatomie-d-un-jet)
- [Modificateurs de jet](Modificateurs-de-jet)
- [Configuration de scène](Configuration-de-scene)
- [Types de vision](Types-de-vision)
