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

## Dans la fenêtre de jet

L'effet arrive en **ligne déjà cochée** dans la liste des cases, par exemple
« Rascal (cible : Kiko) » ou « Bannière (zone : Chef) ». Elle est déjà comptée dans la réserve ou la Limite ;
**la décocher la retire**. Le MJ arbitre : si l'effet ne doit pas jouer, on décoche. La carte de chat garde
l'état de la case.

Rien n'est écrit sur les personnages touchés : tout est recalculé à l'ouverture de chaque fenêtre de jet,
y compris par un joueur.

## Réglage : ce que voit le lanceur

Réglage de monde **Effets portés par la cible ou par une zone** :

- **Nom de l'effet et de son porteur** (défaut) ;
- **Libellé neutre** « Effet extérieur », case décochable ;
- **Rien** : appliqué sans case, sous le libellé neutre.

**Un effet porté par le personnage d'un joueur est toujours affiché avec son nom**, quel que soit le
réglage : « Neutre » et « Rien » ne masquent que les effets des personnages du MJ. Un joueur ne peut donc
pas glisser un malus invisible dans les jets du MJ.

## Exemple : Rascal (à saisir par le MJ)

« Rascal » n'est dans aucun livre : c'est un exemple de règle de table. Pour que les hackers qui visent
un personnage subissent −2 dés :

1. créer une qualité **Rascal**, l'activer ;
2. effet : catégorie **Jets des autres**, propriété **Actions matricielles [Réserve]**, type **Valeur**,
   valeur **−2** ; qui est touché : **Qui me cible**.

Le hacker qui cible ce personnage et lance une Perception matricielle voit « Rascal (cible : Nom) », −2.

## Ce qui n'est pas couvert

- Les **seuils** fixés par un sort (Invisibilité, Masque, SR5 p. 294) et le tir au jugé qui en découle.
- Le **RP-Tac / tacnet** (Rigger 5 p. 118-119) : c'est un réseau de membres, plafonné à Indice × 1,5,
  pas une zone autour d'un jeton. Il n'est pas couvert par la zone « mes alliés ».
- Les effets d'un objet ou d'un véhicule ciblé.
- Les pouvoirs qui sont des actions (Peur, Confusion, Influence) : ce sont des tests opposés, pas des effets passifs.
- Le brouillage de signal reste géré par son propre mécanisme.
