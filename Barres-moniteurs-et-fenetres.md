# Barres, moniteurs et fenêtres

Trois améliorations d'affichage : des barres de jeton qu'on lit d'un coup d'œil, des fiches qu'on peut agrandir et qui retiennent leur taille, des moniteurs de condition qui s'adaptent à leur nombre de cases. _(depuis la djamz.11)_

Ce sont des choix d'interface : aucune règle de jeu n'est touchée.

## Les barres des jetons

Chaque case de la barre a une couleur fixe, qui ne dépend plus du thème de Foundry. Avant, une case vide et une case blessée étaient presque du même beige.

| Barre | Case cochée |
|---|---|
| Physique, état (PNJ, drone) et débordement physique | rouge |
| Étourdissant | ambre |
| Matriciel | bleu |
| Tout autre attribut (la Chance, par exemple) | or pâle, qui n'évoque pas une blessure |

Les cases vides sont **gris moyen**, avec un liseré noir entre les cases : la longueur de la barre se lit sur une carte claire comme sur une carte sombre.

Les barres sont posées à la création de l'acteur (physique et étourdissant pour un PJ ou un esprit, état pour un PNJ, état et matriciel pour un drone). On peut en changer dans la configuration du jeton ; les couleurs suivent l'attribut choisi. Les jetons liés comme non liés sont concernés.

## Sur la fiche

- Case blessée : **rouge vif**.
- Case vide : sarcelle, comme avant.
- Case hors du moniteur (verrouillée) : **gris hachuré**, pour ne plus se confondre avec le fond du pied de fiche.

## Des fiches redimensionnables

Toutes les fiches s'agrandissent par leur coin inférieur droit, en largeur et en hauteur : PJ, PNJ, esprit, sprite, drone, appareil, agent, boîte de stockage, et toutes les fiches d'objet.

- On ne peut pas les rendre **plus petites que leur taille d'origine** (800 × 618 pour un PJ, 650 × 445 pour un objet) : la mise en page ne se casse jamais.
- Le contenu des onglets suit la hauteur et défile.
- La taille choisie est **retenue par type de fiche et par poste** : chaque joueur ou joueuse retrouve sa taille pour toutes ses fiches de PJ, une autre pour ses fiches d'arme, etc. Rien n'est écrit dans les acteurs ni dans les objets ; un autre ordinateur garde sa propre taille.
- Réduire une fiche (double-clic sur sa barre de titre) puis la déplacer ne change pas la taille retenue.

**Limite connue** : il arrive que Foundry restaure une fiche réduite en toute petite fenêtre (environ 200 × 52). La réouverture donne alors la hauteur d'origine au lieu de la taille retenue. Recharger la page (F5) rend la taille retenue.

## Des moniteurs qui s'adaptent

Les cases d'un moniteur occupent la place disponible dans le pied de fiche :

- avec peu de cases, elles s'élargissent (jusqu'à 12 px) ;
- avec beaucoup de cases (un troll, un gros débordement physique), elles rétrécissent, jusqu'à 6 px ;
- quand même des cases de 6 px ne tiennent plus, le moniteur **passe à la ligne d'un bloc, avec son libellé**, au lieu de déborder.

Agrandir la fiche en largeur rend aux cases leur taille maximale.
