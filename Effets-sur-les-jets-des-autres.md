# Effets sur les jets des autres

Certains effets ne touchent pas leur porteur mais **ceux qui l'entourent** : un esprit qui se dissimule
gêne la Perception de qui le cherche (pouvoir Dissimulation, SR5 p. 398), une qualité maison peut gêner
les hackers qui visent un personnage. Le système sait désormais porter ces effets sur un objet et les
appliquer aux jets des **autres** personnages.

## Sur la fiche de l'objet

Dans l'onglet des effets, choisir la catégorie **Jets des autres** (groupe Spécial), puis la propriété :
les jets concernés, en dés **[Réserve]** ou en **[Limite]** :

| Jets concernés | Ce qui compte |
|---|---|
| Tous les jets | n'importe quel jet |
| Attaques / à distance / de mêlée | attaque avec une arme (une grenade est à distance) |
| Sorts | lancement de sort |
| Actions matricielles | actions matricielles, attaques de CI, formes complexes, actions de résonance |
| Perception | test de Perception |
| Compétences sociales | Escroquerie, Étiquette, Imposture, Enseignement, Intimidation, Leadership, Négociation, Représentation |

Sous l'effet, une liste dit **qui est touché** :

- **Qui me cible** (par défaut) : quiconque désigne le porteur comme cible (touche T de Foundry) et lance
  un jet **dirigé vers lui** — attaque, sort, compétence, action matricielle, lutte… Une défense ou une
  résistance n'est jamais concernée. Sans cible désignée, rien ne s'applique ; avec plusieurs cibles,
  seule la première compte. Un appareil visé comme objet de son propriétaire (son commlink) ne prend pas
  les effets du persona.
- **Zone autour de moi** : quiconque lance un jet près du jeton du porteur, le porteur compris.
  - **Rayon** en mètres ; **vide ou 0 = toute la scène**. La distance est convertie depuis l'unité de la
    scène (une scène en pieds marche).
  - **Camp** : tout le monde, **mes alliés** (même disposition de jeton que le porteur) ou **mes ennemis**
    (disposition opposée). Un jeton **neutre** n'est ni allié ni ennemi. Une zone « ennemis » ne touche
    jamais son porteur.
  - Un personnage qui a plusieurs jetons sur la scène ne compte qu'une fois, par son jeton le plus proche.

Le champ **Quand ?** reste disponible pour préciser la situation.

**Case « Circonstanciel »** _(depuis la djamz.13, lot 42)_ : cochée, l'effet arrive **décoché** dans la fenêtre de jet des
autres, avec le texte du champ **Quand ?** dans son libellé ; chacun le coche quand la condition est remplie. Utile quand
seuls certains jets sont touchés et que le système ne peut pas le savoir (voir l'exemple des subacoustiques plus bas).
Un tel effet n'est jamais masqué par le réglage « Rien » : masqué et décoché, il ne pourrait plus être coché.

## Dans la fenêtre de jet

L'effet arrive en **ligne déjà cochée** (décochée s'il est « Circonstanciel ») dans la liste des cases, par exemple
« Rascal (cible : Kiko) » ou « Bannière (zone : Chef) ». Elle est déjà comptée dans la réserve ou la Limite ;
**la décocher la retire**. Le MJ arbitre : si l'effet ne doit pas jouer, on décoche. La carte de chat garde
l'état de la case.

Rien n'est écrit sur les personnages touchés : tout est recalculé à l'ouverture de chaque fenêtre de jet,
y compris côté joueur.

## Réglage : ce que voit le lanceur

Réglage de monde **Effets portés par la cible ou par une zone** :

- **Nom de l'effet et de son porteur** (défaut) ;
- **Libellé neutre** « Effet extérieur », case décochable ;
- **Rien** : appliqué sans case, sous le libellé neutre.

**Un effet porté par le personnage d'un joueur ou d'une joueuse est toujours affiché avec son nom**, quel que soit le
réglage : « Neutre » et « Rien » ne masquent que les effets des personnages du MJ. Côté joueur, on ne peut donc
pas glisser un malus invisible dans les jets du MJ.

Exception voulue : un effet qu'un joueur ou une joueuse **transmet à un PNJ** (un sort, par exemple), une fois que le MJ l'a confirmé, est porté par ce PNJ. Il suit donc le réglage comme les autres effets du MJ, et peut être masqué.

## Exemple : Rascal (à saisir par le MJ)

« Rascal » n'est dans aucun livre : c'est un exemple de règle de table. Pour que les hackers qui visent
un personnage subissent −2 dés :

1. créer une qualité **Rascal**, l'activer ;
2. effet : catégorie **Jets des autres**, propriété **Actions matricielles [Réserve]**, type **Valeur**,
   valeur **−2** ; qui est touché : **Qui me cible**.

Le hacker qui cible ce personnage et lance une Perception matricielle voit « Rascal (cible : Nom) », −2.

## Invisibilité et Masque : résister avant de percevoir

_Depuis la djamz.11._ Le livre ne demande pas un test de Perception contre un seuil : **qui veut percevoir
le sujet doit d'abord résister au sort**. Le lanceur fait un seul jet, et ses succès servent de seuil à
tous ceux qui résistent ensuite (SR5 p. 294). On résiste par **Logique + Volonté** à une illusion mana et
par **Intuition + Logique** à une illusion physique ; un drone ou un appareil résiste comme un objet très
élaboré (15 dés). **Une illusion mana ne trompe ni drone ni caméra** (SR5 p. 292).

1. Sur la fiche du sort (catégorie Illusion), régler **À résister avant de percevoir** : **Invisibilité
   (tir au jugé)** ou **Masque (déguisement)**. Les variantes de véhicule (Grimoire p. 111) se règlent de même.
2. Lancer le sort. Sans cible, le sujet est le lanceur ; avec une cible, c'est le jeton ciblé. **Le MJ
   confirme chaque lancement** : sa fenêtre affiche le lanceur, le sujet et le seuil, et signale une carte
   dont le nombre de succès ne correspond pas à ses dés, ou un sujet que l'auteur ou l'autrice ne ciblait pas. Cocher
   **Maintenir** sur la fiche : l'effet ne vaut que tant que le sort est maintenu.
3. Celui qui attaque (à distance ou en mêlée) le sujet invisible sans l'avoir percé voit d'office la ligne
   **Tir au jugé, Invisibilité (Nom) −6** (SR5 p. 180), décochable si le MJ juge qu'il le localise
   autrement (ouïe, odorat). Tant qu'elle est cochée, la case manuelle « Tir au jugé » est grisée, et
   inversement : le −6 ne compte jamais deux fois.
4. Pour percer l'illusion : sélectionner son jeton et cliquer **Résister à l'illusion** sur la carte du sort.
   Le MJ reçoit le résultat ; le ou la propriétaire du personnage apprend seulement **percé** ou **pas percé**,
   jamais le seuil.

Un nouveau lancement remet tout à zéro, et **décocher Maintenir** aussi : ceux qui avaient percé doivent
résister de nouveau. Le Masque ne change aucun dé : sa carte dit seulement si le déguisement est percé.

Le seuil et la liste de ceux qui ont percé sont tenus dans un **registre que seul le MJ écrit, lisible en
console** ; l'interface ne les montre pas aux joueurs et joueuses.

**Ce que le MJ vérifie sur chaque carte**, puisqu'une carte de chat est écrite par son auteur ou son autrice :
- l'auteur ou l'autrice possède le personnage (l'observateur, ou le lanceur et son sort) ;
- les succès sont recomptés sur les dés de la carte, jamais lus dans le nombre écrit à côté ;
- une résistance ne lance pas plus de dés que la réserve recalculée par le MJ (+ Chance) ;
- un lancement ne compte qu'une fois, et ses succès restent sous la Puissance (au plus 2 × Magie).
Une carte qui échoue est ignorée, et le MJ en est prévenu. **Limite restante** : des dés forgés mais
vraisemblables (6 succès sur 8 dés, par exemple) passent ces contrôles. C'est pourquoi chaque lancement est
confirmé par le MJ ; une résistance sous ces bornes reste automatique.

_Depuis la djamz.11._ **Sort de zone posé par son gabarit.** Quand un gabarit applique un sort dont l'effet vaut
ses succès (Lumière, Ténèbres…) à une cible que le joueur ou la joueuse du lanceur ne possède pas, le MJ ne lit pas les
succès écrits sur la fiche du sort : il les recompte sur la carte du lancement, avec les mêmes bornes, et
confirme une fois par gabarit. Un écart avec la fiche s'affiche. Sort d'un PNJ, ou cible qui appartient à la
même personne : rien ne change.

Sur un **gabarit posé par un joueur ou une joueuse**, la lumière, la visibilité, le bruit et le champ magique écrits
dessus sont ignorés : seuls comptent ceux que donne la grenade ou le lanceur qui l'a posé (une grenade fumigène). Un sort de zone qui change la lumière ou la visibilité donne la sienne par son propre effet, une seule fois. Pour une zone d'ambiance (brouillard,
spam, fond magique), **le MJ pose le gabarit lui-même**. Avec plusieurs MJ, c'est le MJ actif qui confirme.

## RP-Tac (tacnet) : le réseau tactique

_Depuis la djamz.11._ Une unité RP-Tac relie une équipe (Run & Gun p. 118-119). Sur l'équipement, régler
**RP-Tac (tacnet)** : Niveau I, II ou III, et l'**Indice d'appareil** (Renraku Taka 4, Tacticien Novatech 5,
ComPac-Esprit Général 6). Le réseau ne donne rien tant que l'objet n'est pas **actif avec son sans-fil allumé**.

- **Membres** : au plus Indice × 1,5, drones compris, le porteur compté (7 pour un Indice 5).
- **Entrer** : le porteur cible les jetons voulus et clique **Ajouter les jetons ciblés** ; le MJ actif
  reçoit la demande et l'accepte ou la refuse. La croix retire un membre, par la même voie. La liste est
  tenue dans un registre que seul le MJ écrit, lisible en console.
- **Indice baissé** : si le nouvel Indice ne laisse plus assez de places, les derniers entrés sortent du
  réseau et le MJ reçoit un message.
- **Bonus**, ligne cochée d'office « RP-Tac niveau N (nom de l'unité) » :

| Niveau | Perception | Discrétion | Pistage | Mode combat |
|---|---|---|---|---|
| I | +1 | — | — | — |
| II | +2 | +1 | — | +1 |
| III | +3 | +2 | +2 | +2 |

- **Mode combat** : chaque membre choisit sur la fiche de l'unité une compétence parmi Armes automatiques,
  Armes contondantes, Armes tranchantes, Combat à mains nues, Fusils, Pistolets ; le bonus ne va qu'aux
  attaques faites avec celle-là.
- Le bonus de Perception va aussi aux compétences de connaissance **Tactiques d'escouade** et **Tactiques
  d'unités mixtes** (Street Lethal p. 176), reconnues à leur nom.
- Deux réseaux ne se cumulent pas : le meilleur compte.

Non automatisés : coordination d'équipe (Initiative transférée), unité d'amélioration, accès aux véhicules.

## Objets et véhicules ciblés

Un effet « Qui me cible » porté par un objet actif (équipement, armure, modification de véhicule) ou par un
drone s'applique déjà à qui vise son porteur. Quand on vise un véhicule, ce sont **ses** effets qui
comptent, pas ceux de ses occupants.

## Exemple : subacoustiques subliminales (Cutting Aces p. 146)

Dans la zone de diffusion, chacun fait un test **Logique + Volonté (2)** ; raté, il subit **−2 dés aux actions contraires à
l'émotion induite** (rage : pas de malus au combat, malus en négociation). L'objet **Logiciel Subacoustiques Subliminaux**
du Mégapack porte l'effet tout prêt : Jets des autres, Tous les jets, −2 dés, Zone autour de moi, tout le monde,
Circonstanciel, « Logique + Volonté (2) raté, action contraire à l'émotion induite ».

1. Le MJ donne l'objet au personnage ou à l'acteur qui diffuse (un PNJ, un haut-parleur posé sur la scène) et l'**équipe** :
   non équipé, il ne diffuse rien. Il règle le **rayon** (vide = toute la scène).
2. Chaque personnage dans la zone lance un **Test d'attribut** : Logique, attribut secondaire Volonté ; moins de 2 succès = raté.
3. Ensuite, la ligne du logiciel apparaît **décochée** dans chaque fenêtre de jet de la zone : le joueur ou la joueuse qui a
   raté la coche quand son action va contre l'émotion, sur l'arbitrage du MJ.

Mesuré en jeu : Étiquette d'un personnage dans la zone, ligne décochée (7 dés), cochée (−2), carte à 4 dés avec Cynique ;
test Logique + Volonté à 8 dés ; objet déséquipé = plus de ligne.

## Ce qui n'est pas couvert

- En matrice, l'appareil précis qui défend n'est choisi qu'**après** le jet de l'attaquant : les effets
  d'un appareil visé ne peuvent donc pas entrer dans sa fenêtre.
- Le jeton invisible reste caché pour tous par le statut « invisible » ; celui qui a percé l'illusion n'en
  voit pas davantage sur la carte, seul son malus disparaît.
- Les pouvoirs qui sont des actions (Peur, Confusion, Influence) : ce sont des tests opposés, pas des effets passifs.
- Le brouillage de signal reste géré par son propre mécanisme.
- Subacoustiques subliminales : le système ne sait ni qui a raté le test Logique + Volonté, ni quelle action va contre
  l'émotion induite : c'est la case décochée, cochée à la main. Pas de gabarit posé : la zone est le rayon autour du jeton
  qui porte le logiciel.
