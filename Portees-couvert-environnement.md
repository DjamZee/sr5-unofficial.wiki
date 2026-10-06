# Portées, couvert et environnement

Tout ce qui dépend de **la distance entre deux jetons** : la portée d'une arme à distance, l'allonge d'une arme de mêlée, la zone d'un sort, et les modificateurs que la scène impose.

Le système mesure lui-même cette distance sur la grille et en tire les malus. Ce qu'il faut savoir tient en une phrase : **il faut une cible désignée**, et l'échelle de votre scène compte.

---

## La distance est celle de votre grille, ramenée en mètres

> **Depuis la djamz.8.** Les versions précédentes lisaient toute scène comme si elle était en mètres.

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

**Sans réglage choisi, une arme est en petite dispersion** — celle qu'affiche sa fiche. Le livre ne donne pas de défaut _(p. 182)_ : c'est une décision du meneur. _(depuis la djamz.9)_

### Arcs et armes de jet

Tirer à l'arc ou lancer une arme est une **action simple** _(p. 166-167)_, et ne cumule **aucun recul progressif** : le recul est celui des armes à feu _(p. 177-180)_. _(depuis la djamz.9)_

---

## Mêlée : l'allonge se compte en cases

Le livre ne donne **aucune distance en mètres** pour la mêlée : l'Allonge y est un modificateur à la réserve de dés du défenseur, calculé sur la **différence** d'allonge entre les deux combattants _(p. 187)_.

Il faut pourtant bien décider qui est à portée sur une carte. La convention du système :

> **Une cible adjacente est toujours à portée, et chaque point d'Allonge ajoute une case.**

La case en diagonale compte comme adjacente, quelle que soit la règle de diagonale de la scène. Un gros jeton (2×2 et plus) se mesure depuis **la case qu'il occupe la plus proche** de l'autre, et non depuis son coin. Sur une grille hexagonale, on compte en hexagones : les six voisins sont tous au contact.

> **Depuis la djamz.8.** Avant cela, un couteau ne pouvait pas atteindre une cible en diagonale sous certaines règles de diagonale, un jeton 2×2 était refusé quand il touchait sa cible par la droite ou par le bas, et deux des six voisins d'un hexagone étaient jugés trop loin.

| Arme | Portée d'attaque |
|---|---|
| Mains nues, couteau (Allonge —) | la case voisine |
| Matraque télescopique, bâton (Allonge 1) | deux cases |
| Hache de combat (Allonge 2) | trois cases |

Un troll ajoute son allonge naturelle de +1 à celle de son arme _(p. 187)_ : avec un bâton, il atteint trois cases.

**La portée de mêlée suit donc l'échelle de la carte.** Sur une scène à 1,5 m par case, un couteau porte à 1,5 m ; sur une carte de ville à 20 m par case, il porterait à 20 m. Si vos scènes ont de grandes cases, la mêlée devient généreuse — c'est le prix d'une règle qui marche sur toutes les échelles.

Au-delà, un **avertissement** orange **« La cible est trop éloignée »** s'affiche et le jet ne part pas. _(Après la djamz.10 : c'était une simple information, fugace, qu'on prenait pour une panne du bouton.)_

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
| Défense contre un tir | Visibilité, lumière, éblouissement — **ni le vent ni la portée**, qui ne regardent que le tireur |
| Mêlée | Visibilité, lumière, éblouissement — **pas le vent** |
| Perception visuelle | Visibilité, lumière, éblouissement |

**La portée se cumule avec l'environnement.** « Notez que la portée est un modificateur environnemental » _(p. 176)_ : seule la condition la plus pénalisante compte, un cran plus haut si plusieurs sont aussi sévères. La fenêtre de jet garde la ligne **Environnement** et affiche une ligne **Portée (cumulée avec l'environnement)** qui ne donne que ce que la portée ajoute. Exemples : portée moyenne (−1) dans un brouillard modéré (−3) donne −3 et non −4 ; portée moyenne dans un brouillard léger, deux conditions légères à égalité, donne −3 et non −2. _(depuis la djamz.9)_

Les visions du personnage atténuent ces malus : voir [Types de vision](Types-de-vision). La défense est calculée avec la vision **du défenseur**, sur la scène où l'attaque a été lancée _(p. 176)_.

**La scène lue est celle qui est affichée** à l'écran, celle où se mesurent aussi les distances. Si aucune scène n'est affichée, le jet part sans modificateur environnemental et un avertissement le dit. Si la scène de l'attaque a été supprimée entre-temps, la défense lit la scène affichée, avec un avertissement. Une scène dont l'onglet SR5 n'a jamais été enregistré compte comme « rien » sur chaque ligne.

> **Depuis la djamz.8.** Avant cela, la défense contre un tir se lançait sans aucun malus d'environnement, même dans le noir complet ; une scène jamais réglée annulait tout l'environnement, obscurité comprise ; et un test de perception visuelle plantait sans fixer son type ni sa limite.

> **Lumière et éblouissement forment une seule colonne** dans la table du livre _(p. 176)_ : le système retient la pire des deux, sans les additionner. La mêlée garde donc l'éblouissement avec la lumière _(p. 188)_ — un combattant pris dans un flashbang le subit aussi au corps à corps.
>
> **Depuis la djamz.8.** Avant cela, lumière et éblouissement comptaient comme deux conditions distinctes : une lumière faible sous un éblouissement modéré montait d'une ligne de trop. Et une version intermédiaire faisait perdre l'éblouissement en mêlée.

> Le livre laisse une latitude au meneur _(p. 188)_ : si les deux combattants subissent les mêmes malus, il peut décider de les ignorer et de considérer que ça s'équilibre. C'est un **réglage de monde**, décoché par défaut : **Mêlée : ignorer l'environnement s'il est égal pour les deux**. Coché, le malus de lumière et de visibilité de chacun est calculé avec sa propre vision, puis ignoré des deux côtés s'il est le même. Décoché, il s'applique à tout le monde. Voir [Réglages du système](Reglages-du-systeme).

---

## Zones et gabarits

Un sort de zone, une grenade ou un lanceur posent un **gabarit** sur la carte. La distance est alors mesurée depuis le gabarit, et non depuis le lanceur.

- Un défenseur **hors de la zone** d'un sort n'est pas concerné : sa défense est refusée avec « La cible est trop éloignée ».
- Une grenade lancée **au-delà de la portée extrême** est refusée, et son gabarit retiré.

Les portées d'une grenade se calculent sur la **Force** du lanceur, comme celles d'une arme de jet.

**Sorts de zone indirects** — ils se lancent avec un seuil de 3 et dévient comme une grenade quand le seuil est manqué : voir [Sorts de zone, résistance et contresort](Sorts-de-zone-et-contresort). _(depuis la djamz.9)_

**Sorts de combat indirects et environnement** — ni leur lancement ni la défense contre eux ne subissent les modificateurs d'environnement (visibilité, lumière, vent) : seule compte la ligne de tir dégagée. Le livre est muet ; c'est la décision de DjamZ (06/10), et le comportement de l'alpha.

**Le rayon du gabarit est celui du livre**, exprimé en mètres : le rayon de souffle de la grenade, ou la Puissance du sort pour un sort de zone _(p. 282)_. Il est dessiné à la bonne taille quelle que soit l'unité de votre scène.

**Et une grenade qui rate son point de chute dévie du nombre de mètres que la table de déviation donne** _(p. 183)_ — pas d'autant de cases. Sur une grille à 1,5 m, une déviation de 3 mètres déplace le gabarit de deux cases.

> **Depuis la djamz.8.** Avant cela, la scène était lue comme si elle était en mètres, quelle que soit son unité, et une grenade déviait d'autant de cases que de mètres. Un gabarit plus grand que la carte était aussi raboté : voir [Configuration de scène](Configuration-de-scene#un-gabarit-nest-plus-rétréci-à-la-taille-de-la-carte).

### La déviation

> **Défaut connu (mesuré le 06/10, non corrigé).** L'effet d'une fumée ou d'une autre zone posée par un gabarit se décide sur la position du jeton au début de son déplacement, pas à son arrivée. Voir le [Changelog](Changelog).

Le bouton **Déviation** de la carte d'attaque déplace le gabarit **du tir en cours**, même si d'autres cercles de la même grenade sont encore sur la carte.

- **La distance** : 1D6 mètres pour une grenade standard, 2D6 pour une grenade aérodynamique, **3D6 pour une grenade tirée au lance-grenades**, moins les succès du lanceur _(p. 183)_.
- **La direction** se tire au **2D6** sur le diagramme du livre, orienté selon la **ligne de tir** (du tireur vers le point visé) : un 7 part au-delà de la cible, un 2 ou un 12 revient vers le tireur, les autres résultats s'écartent de part et d'autre.
- Le lance-grenades a son bouton Déviation, et pas de bouton « Se défendre » : on ne se défend pas d'un souffle, on l'encaisse.
- **Sur la grille**, la distance de déviation se compte avec la règle de mesure de la scène. Sur une scène à 1,5 m par case, en diagonales « équidistantes », une diagonale compte pour une case entière. Mesuré en jeu le 06/10 : une grenade standard à 0 succès, lancée à 10 m, sur 10 essais. La règle de Foundry retrouvait chaque fois la distance tirée (de 1 à 6 m), et la direction suivait le diagramme. Par exemple, 5 m en diagonale arrière font 5 m à la règle, mais 7 m à vol d'oiseau.
- Seul **celui qui a posé le gabarit**, ou le meneur, peut le dévier ou le retirer : les autres sont prévenus et le bouton reste sur la carte.
- Si le gabarit a été retiré, l'encaissement du souffle est refusé avec un avertissement : sans gabarit, il n'y a plus de point d'où mesurer la distance. Replacez-le, ou réglez les dommages à la main.
- **Une carte d'attaque plus ancienne que le suivi des gabarits** (tirée avant la djamz.8) ne sait pas quel cercle est le sien. Elle ne déplace donc plus le gabarit le plus récent de la même grenade : elle prévient, et ne lance aucun dé. Faites la déviation à la main. _(Après la djamz.10, en relecture.)_
- **À 0 succès**, la grenade dévie de toute la distance tirée _(p. 183)_. Un sort indirect de zone à 0 succès, lui, échoue et ne part pas : c'est un arbitrage de DjamZ du 04/10.
- **Une cible hors du souffle** (les dommages tombent à 0 avec la distance, _p. 184_) n'a rien à encaisser : le bouton prévient « cible trop éloignée » et n'ouvre pas de fenêtre.

> **Depuis la djamz.8.** Avant cela, la direction se tirait au 1D8 sur une rose des vents fixe, le lance-grenades déviait de 1D6, et après deux lancers c'était le premier cercle qui déviait.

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
