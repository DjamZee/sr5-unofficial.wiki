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
- **Clic droit sur le nom du moniteur** : tout remettre à zéro.
- **Clic gauche sur le nom du moniteur** (physique ou étourdissant) : lancer un test de guérison naturelle _(Livre de base p. 207)_.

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

Dans les compendiums français et le Mégapack _(une fois leur mise à jour installée)_, la case est déjà cochée sur l'armure corporelle intégrale _(Livre de base, p. 439)_ et sur les armures de même sorte : armures militaires renforcées, armures de sécurité, SWAT, anti-émeutes, scaphandres, combinaisons de plongée, de froid et de pompier, tenue désert, combinaison Mitsuhama EE _(Run & Gun, p. 84-98)_, combinaison caméléon _(Livre de base, p. 439)_ ; dans le Mégapack, aussi la Bug Stomper et le BASES _(Street Lethal)_, la Catsuit _(Cutting Aces)_, le PED Mk III _(Gun Heaven 3)_, les vêtements pneumatiques antichocs _(Balles et Pansements)_ et les exemplaires déjà portés par ses personnages. Les casques ne sont pas cochés. Une armure posée sur une fiche avant la mise à jour garde sa case décochée : cochez-la à la main.

Les cases ajoutées par un échec critique ne sont pas divisées.

Un échec est annoncé comme tel — les premiers soins ne se retentent pas indéfiniment sur la même blessure.

**Ce que les premiers soins ne soignent pas** _(depuis la djamz.9)_ : un appareil ou un drone (les premiers soins sont des soins médicaux, _p. 150_), et un patient sans moniteur physique ni étourdissant _(p. 207)_. Le test s'arrête avec un avertissement. **Sans meneur connecté**, le soin s'applique une fois et la carte dit ce qu'elle n'a pas pu transmettre.

**Armure renforcée** : ses succès automatiques (la moitié de l'écart entre l'indice et la PA) sont **arrondis au supérieur** _(p. 397)_, et elle protège quand la VD modifiée est **inférieure ou égale** à son indice. _(depuis la djamz.9)_

### La guérison naturelle et la Médecine

La compétence **Médecine** utilise le même dialogue de conditions. La guérison naturelle se lance en cliquant sur le moniteur ; c'est un test étendu, dont chaque **Nouveau jet** repart de la réserve de base.

**L'étourdissant guérit avant le physique** _(p. 207)_ : tant que le personnage a des dommages étourdissants, la guérison naturelle des dommages physiques est refusée — au lancement, au bouton de soin d'une carte déjà postée, et au **Nouveau jet**. Les premiers soins, la Médecine et le sort Soins ne sont pas concernés.

Une carte de guérison physique tirée **pendant** l'étourdissement reste valable une fois l'étourdissant guéri : son bouton fonctionne de nouveau. Le meneur peut toujours demander de relancer.

> **Depuis la djamz.8.** Avant cela, la guérison physique ne tenait aucun compte de l'étourdissant.

### Soins sous le feu ennemi (Balles et Pansements) _(depuis la djamz.11)_

Deux règles optionnelles de _Balles et Pansements_, chacune un réglage de monde **décoché par défaut** : décochées, rien de ce qui suit n'existe et le livre de base s'applique.

**Soins sous le feu ennemi** _(Balles et Pansements p. 14-16)_ :

- **Les blessures graves s'aggravent.** Une attaque qui inflige **5 cases physiques ou plus** (après la résistance) fait saigner le personnage : sa blessure s'aggrave d'**une case tous les (Constitution) tours de combat**, jusqu'à sa stabilisation, et continue dans le surplus jusqu'à la mort. Une seule aggravation par patient, même avec plusieurs blessures. Le meneur reçoit une carte chuchotée « saigne : +1 case » et **applique lui-même chaque case** ; rien ne bouge sans son clic. Hors combat, rien d'automatique : le meneur arbitre.
- **Le dialogue des Premiers soins** demande le **Soin** : *Traitement*, *Stabilisation* ou *Diagnostic*. Celui de la Médecine propose le diagnostic. Ciblez le patient.
- **Stabilisation** : Premiers soins + Logique [Mentale], test étendu (le dialogue le coche, un jet par tour de combat). Seuil : les cases physiques et le surplus du patient qui saigne ; pour un patient qui ne saigne pas, **un seul test** au seuil de la somme des deux moniteurs (la VO l'emporte sur la VF, qui demande un test par moniteur). Réussi, le meneur clique **Stabiliser** : l'aggravation s'arrête, aucune case n'est soignée, et chaque succès en trop baisse les malus de blessure de 1 pendant (Premiers soins du médecin) heures de jeu. Le médecin peut continuer le test pour les baisser davantage.
- **Diagnostic** : la carte donne les succès, le meneur choisit le seuil (table p. 15, proposée selon les cases du patient). Le bonus (+2, +1 sur complication, −2 sur échec critique) va au **prochain** test de stabilisation ou de traitement de ce patient, quand on choisit le Soin dans le dialogue.
- **Traitement** : comme au livre de base, mais un patient **déjà stabilisé** guérit **2 cases par succès net**, plafonné au plus haut entre Premiers soins et l'indice du médikit. Un traitement réussi hors du surplus stabilise aussi le patient qui saigne (bouton du meneur).
- **Sort Stabilisation** : son Drain vaut (cases d'aggravation + surplus) / 2, arrondi au supérieur, minimum 2 (règle de la VO, absente de la VF). Les cases subies pendant le maintien ne s'y ajoutent pas d'elles-mêmes. Réussi sur un patient ciblé qui saigne ou est dans le surplus, avec une Puissance au moins égale à ses cases d'aggravation et de surplus _(p. 15)_, sa carte offre au meneur **Stabiliser**.
- **Sort Soins** : réussi sur un patient qui saigne, hors du surplus, il le stabilise d'office _(p. 16)_ : même bouton du meneur. Le meneur revérifie la condition au clic (Puissance plafonnée au double de la Magie du lanceur).
- **Ce que le meneur applique, il le recompte** : la réduction des malus vient des succès de la carte bornés par les dés lancés, et du seuil du patient au moment du clic ; le bouton et la confirmation affichent le même chiffre. Une fois appliqué, le bouton devient « … : fait ».

**Médikits avancés** _(Balles et Pansements p. 16-19)_ : l'indice du médikit est un bonus de dés seulement, la limite reste Mentale (table des Réserves de dés de Biotech, p. 18) ; ses **fournitures** sont ses charges, une de moins par patient soigné ou stabilisé, quel que soit le nombre de jets du test étendu ; vide, il garde son bonus mais le −3 « sans fournitures » revient. Le meneur corrige les charges sur l'objet.

Les compteurs (saignement, stabilisation, diagnostic) vivent dans un registre que **seul le meneur actif** écrit ; un joueur ou une joueuse qui clique un bouton du meneur reçoit un avertissement et rien ne change.

Non automatisé : drogues et équipement des p. 19-23 (Cryo, HémoSynth, HoméoStatiX…), traits Guérisseur doué et Torturé, pose du médikit en test, matériel improvisé, amélioration de médikit, contrôle à distance.

---

## Voir aussi

- [Fiche de personnage](Fiche-de-personnage)
- [Limites, Chance et complications](Limites-Chance-et-complications)
