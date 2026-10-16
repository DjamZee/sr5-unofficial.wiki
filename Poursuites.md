# Poursuites

_(Depuis la djamz.13.)_ _Livre de base p. 199-205 ; Rigger 5.0 p. 175-185._

Le MJ tient la poursuite dans une fenêtre à part : les véhicules engagés, leur Vitesse actuelle, la portée d'engagement entre chaque paire, le terrain, et qui est hors de contrôle. Le système applique de lui-même ce que le livre fait découler de la fin d'un tour. Chaque action de poursuite est un bouton de la fenêtre qui prépare le jet du pilote et reporte son résultat dans la poursuite (voir [Actions de poursuite](#actions-de-poursuite)). Les cascades et la Chance aussi (voir [Cascades et Chance](#cascades-et-chance)).

## Deux jeux de règles

Le réglage de monde **Règles de conduite avancées (Rigger 5.0)** (onglet Rigging des réglages) choisit lequel s'applique. Le MJ le change aussi d'un clic en haut de la fenêtre de poursuite, sur **Système de poursuite** : **Livre de base** ou **Règles avancées (Rigger 5.0)**. _(Depuis la djamz.13.)_

**Le terrain** : chaque choix de la liste porte un exemple parlant (Dégagé : route déserte, ville la nuit ; Normal : ville le jour…). Sous la liste, la fenêtre rappelle les exemples du livre pour le terrain choisi _(Livre de base p. 201 ; Rigger 5.0 p. 175)_, puis des exemples « à la table », de notre cru, pour aider le MJ à trancher. **Le journal** de la fenêtre défile dans sa boîte, ligne la plus récente en haut, et garde les 200 dernières lignes. _(Depuis la djamz.13.)_

| | Décoché (par défaut) : livre de base, p. 204-205 | Coché : Rigger 5.0, p. 175-185 |
|---|---|---|
| Portées | Courte, Moyenne, Longue, Extrême | **Contact** en plus, avant Courte ; **Repérage** après Extrême si un aéronef est engagé |
| Environnement | Rapide (limite : Vitesse) ou Encombré (limite : Maniabilité), au choix du MJ à chaque tour ; il donne les distances | Pas d'environnement : une seule table de distances |
| Terrain | Dégagé +0, Normal +1, Limité +2, Restreint +3 | Ouvert +0, Léger +1, Restreint +2, Obstrué +3, Exigu +4, Impossible +6 |
| Vitesse actuelle | De 0 à l'attribut Vitesse | Chaque tour : jusqu'à l'Accélération de plus, 1 de moins au plus, sans dépasser l'attribut Vitesse |

Les deux tables de terrain emploient le même mot, « Restreint », pour deux valeurs : le système les tient séparées. Si le réglage change pendant une poursuite, le terrain passe à la même place dans l'autre table, d'après les exemples du livre (le Restreint du livre de base, forêts denses et marécages, devient l'Exigu de Rigger 5.0).

Avec Rigger 5.0, chaque véhicule a aussi un **type** (terrestre, nautique, aéronef à rotors, avion à réaction), qui rend leurs Vitesses comparables (×1, ×0,8, ×3, ×4, _Rigger 5.0 p. 184_). Il est déduit de la catégorie du véhicule ; le MJ le change dans la fenêtre.

## Mener une poursuite

1. Dans les contrôles des jetons (barre de gauche), le bouton **Poursuite** ouvre la fenêtre. **Engager une poursuite**.
2. Sélectionner sur la scène les jetons des véhicules et des drones, puis **Ajouter les jetons sélectionnés**. Chaque nouvelle paire commence à portée Moyenne. Le premier véhicule ajouté est le poursuivi ; le rôle se change dans la fenêtre.
3. Pour chaque véhicule : sa **Vitesse actuelle** (la première se donne librement ; ensuite, avec Rigger 5.0, la fenêtre la borne et l'explique au survol). Pour les passagers, sélectionner leurs jetons puis **Embarquer les jetons sélectionnés** sur le bon véhicule. Le pilote qui conduit à la main est compté à bord sans qu'on l'embarque.
4. Pour chaque paire : la portée, à fixer directement ou à faire varier d'un cran avec **−** et **+**. Au-delà de la portée la plus lointaine, le poursuivi a semé l'autre véhicule _(Livre de base p. 205, Rigger 5.0 p. 177)_ : la paire l'indique, et **Reprendre la poursuite entre eux** la remet en jeu si le MJ le décide.
5. Pendant le tour, cocher **Contrôlé ce tour** pour chaque pilote qui prend l'action complexe Contrôler un véhicule _(Livre de base p. 203)_. Un véhicule en autopilote est contrôlé par son autopilote.
6. **Fin du tour de combat**. Si une rencontre était en cours quand la poursuite a commencé, le tour suit ses rounds et ce bouton disparaît.

Le **journal** de la fenêtre et un message dans le chat disent ce qui s'est passé à chaque fin de tour.

## Actions de poursuite

_(Depuis la djamz.13.)_ _Livre de base p. 203-205 ; Rigger 5.0 p. 176-181._

Sous chaque véhicule, la ligne **Action de poursuite** : choisir l'action, le véhicule visé (**Contre**) quand elle en demande un, puis **Lancer**. Le MJ peut lancer pour tous les véhicules ; le joueur ou la joueuse qui possède un véhicule lance pour le sien, depuis sa propre fenêtre. La liste ne propose que les actions du jeu de règles en vigueur et du type du véhicule ; une action impossible (mauvaise portée, déjà tentée ce tour, véhicule semé) est refusée avec sa raison.

**Le jet** est le test de véhicule de la fiche, tel qu'il est déjà calculé : compétence de pilotage + Réaction [Maniabilité] du pilote à la main ou à distance, Autopilote + autosoft en autopilote, plongée avec le câblage de contrôle (qui abaisse le seuil, _Livre de base p. 200_). La boîte de jet arrive avec le **seuil** déjà posé, et la limite **Vitesse** au lieu de Maniabilité quand le livre de base le demande (environnement rapide, _p. 205_). Le seuil reste modifiable dans la boîte, comme pour tout jet.

**Le déroulé** :

1. La carte du jet dit l'action. Si l'action est opposée, la carte porte un bouton **« … s'oppose »**, que voit seul le joueur ou la joueuse qui possède le véhicule visé (et le MJ) ; il lance le même test, sans seuil. Une fois l'opposition lancée, le bouton disparaît de la carte. _(Depuis la djamz.13.)_
2. Le MJ clique **Appliquer à la poursuite** sur la dernière carte. Le système reporte le résultat : portée de la paire, rôles, contrôle, Vitesse, Maniabilité, terrain. Une carte s'applique une seule fois.
3. Quand l'action demande un test de plus (rester à portée Extrême, éviter l'accident, suivre sur le nouveau terrain…), la carte du MJ porte un bouton par véhicule concerné, pour son propriétaire. Son résultat s'applique de la même façon.

Chaque résultat va aussi dans le journal de la fenêtre.

**Ce qui coûte une action** _(Livre de base p. 205, arbitrage de DjamZ)_ : l'action que l'on lance (Contrôler un véhicule, une action de poursuite, une cascade choisie) compte son action complexe. **S'opposer** à l'action d'un autre et les **tests de suite** (suivre une cascade, éviter l'accident, rester à Extrême, suivre sur le nouveau terrain…) sont gratuits, comme une défense : ni action ni initiative, même quand le véhicule n'a plus d'action ce tour. _(Depuis la djamz.13.)_ Hors poursuite aussi : après un **éperonnage** réussi, le test de pilotage de chaque pilote pour garder le contrôle (seuil 2 pour celui qui percute, 3 pour celui qui est percuté, _Livre de base p. 204_) ne coûte plus d'action.

**Les dommages** : quand une action en inflige (Percuter, Collision, Comme un chef raté), la carte du MJ porte un bouton **Appliquer les dommages** par véhicule touché, que voient son propriétaire et le MJ. Il ouvre la résistance habituelle du véhicule : Structure + Blindage, PA −6 _(Livre de base p. 204-205)_ ; le bouton disparaît une fois la résistance jetée, et la carte de résistance applique les dommages comme d'habitude. Pour un **accident** (cascade ratée, test d'accident raté), le MJ clique **Accident : …, fixer les dommages** : le livre lit la VD sur la table des collisions avec la Vitesse du véhicule et la Structure de ce qu'il percute, que le système ne connaît pas ; une valeur est proposée (un choc latéral contre un obstacle aussi solide que le véhicule), modifiable. Une nouvelle carte donne alors un bouton au véhicule et à chacun de ceux qui sont à bord (pilote à la main, passagers embarqués) : Constitution + Armure − PA 6 pour une personne, des dommages étourdissants si la VD est sous son Armure _(p. 202)_.

### Livre de base (réglage décoché)

| Action | Test | Seuil | Effet |
|---|---|---|---|
| Contrôler un véhicule _(p. 203)_ | aucun | — | le véhicule est sous contrôle ce tour ; le malus « hors de contrôle » tombe |
| Rattraper son retard / Prendre de l'avance _(p. 205)_ | [Vitesse ou Maniabilité] selon l'environnement | seuil de manœuvre (table p. 200, **Moyenne (2)** par défaut, choisi au lancer) + terrain | une portée par succès excédentaire, au plus l'Accélération ; le poursuivant se rapproche, le poursuivi s'éloigne. Au-delà d'Extrême, le poursuivant fait le même test pour rester à Extrême, sinon il est semé |
| Couper la route _(Courte, p. 205)_ | opposé [Maniabilité] | — | si l'initiateur l'emporte, la cible fait un test seuil = succès excédentaires + terrain ; raté, elle est hors de contrôle et le MJ décide de l'accident |
| Percuter _(Courte, p. 205)_ | opposé [Vitesse ou Maniabilité] | — | la carte donne les dommages : Structure de l'attaquant + succès excédentaires pour la cible, moitié de sa Structure pour l'attaquant |

### Rigger 5.0 (réglage coché)

Le seuil part du **terrain** (celui du tour pour ce véhicule, voir Semer le chaos et Ouvrir la voie) ; une action à **Vitesse optimale** ajoute l'écart entre la Vitesse actuelle et cette Vitesse _(p. 176)_.

| Action | Seuil | Effet appliqué |
|---|---|---|
| Faire un demi-tour rapide _(p. 176)_ | terrain + Vitesse de la cible | un succès excédentaire : derrière la cible à Extrême, puis une portée de moins par succès en plus, jusqu'à Contact ; l'initiateur devient poursuivant |
| Rattraper son retard / Prendre de l'avance _(opposé, p. 177)_ | terrain + écart de Vitesse (terrain seul pour le plus rapide de tous) | une portée par succès net au-delà du seuil, au plus l'Accélération ; au-delà d'Extrême, test final du poursuivant (même seuil) : chacun de ses succès nets retire une portée |
| Couper la route _(opposé, Courte, p. 178)_ | terrain | la cible teste terrain + succès excédentaires, sinon accident et hors de contrôle |
| Passer dans les six _(opposé, p. 179)_ | terrain | la cible a +1 dé par portée au-delà de Courte ; réussi : derrière la cible à Extrême, une portée de moins par succès en plus, jusqu'à Courte ; les rôles s'inversent |
| TIP _(opposé, Courte, p. 179)_ | terrain | réussi : la Maniabilité de la cible baisse des succès excédentaires (effet « Maniabilité réduite » sur le véhicule, jusqu'à la fin de la poursuite ; à 0 il est coincé) ; raté : la Vitesse de l'initiateur baisse de l'écart |
| Comme un chef _(p. 178)_ | modificateur du nouveau terrain, choisi au lancer | raté : la carte donne les dommages (Vitesse + terrain choisi), le terrain ne change pas ; réussi : nouveau terrain jusqu'à la fin du combat (le MJ le change ensuite dans la fenêtre), et chaque véhicule adverse teste avec lui : raté, il recule de deux portées et a −2 dés à Rattraper tant que ce terrain dure |
| Comme un chef, chemin impossible à suivre _(encart « Fin de course-poursuite », p. 178)_ | +2 si les véhicules diffèrent par le type ou la taille (case au lancer) | réussi : la poursuite est finie pour les poursuivants (paires semées) |
| Semer le chaos _(p. 179)_ | terrain | terrain +1 pour les poursuivants à moins de 100 m (portée Moyenne ou plus près) jusqu'à la fin du tour ; une fois par tour |
| Ouvrir la voie _(terrestre, Vitesse optimale 4, p. 180-181)_ | terrain + écart | terrain −1 par succès excédentaire jusqu'à la fin du tour pour les véhicules du même camp à moins de 100 m ; la carte donne les dommages de l'initiateur |
| Drifter _(terrestre, Vitesse optimale 2, p. 180)_ | terrain + écart | +1 dé à Rattraper ce tour |
| Feuille morte _(aéronef, Vitesse optimale 2, p. 181)_ | terrain + écart | réussi : chaque succès excédentaire l'éloigne d'une portée de chacun de ses poursuivants (sans poursuivant, la carte le dit), puis Vitesse 0 et l'aéronef quitte la poursuite ; complication : hors de contrôle et test seuil Maniabilité, chaque succès manquant ôte 1 en Maniabilité |
| Rafaler _(aéronef, Courte ou Moyenne, p. 181)_ | terrain + écart | la carte donne le bonus aux tirs ; plus de Rattraper ce tour |

Les autres actions de Rigger 5.0 ont leur jet préréglé et leur résultat sur la carte, sans rien changer à la poursuite : Manœuvre d'Ivan le Fou, Prendre en filature (seuil terrain + distance), Mitrailler en passant, Embarquer à l'arrache, Collision (dommages selon l'angle choisi au lancer), Sortie contrôlée, Contrôle de l'essaim.

**Tests opposés avec seuil** _(arbitrage de DjamZ, 08/10)_ : Rigger 5.0 décrit ces actions comme un « test opposé » avec un seuil sans dire comment les deux se combinent, ni en VF _(p. 177)_ ni en VO _(p. 174-175)_. Le système compte les **succès nets** (ceux de l'initiateur moins ceux de la cible), puis ceux qui dépassent le seuil.

## Cascades et Chance

_(Depuis la djamz.13.)_ _Livre de base p. 205 ; Rigger 5.0 p. 176-183._

### Cascade, livre de base (réglage décoché)

**Cascade** est une action de la liste, pour le véhicule **poursuivi** seulement, à toute portée _(p. 205)_. Le seuil se choisit au lancer : le seuil de manœuvre (table p. 200, Moyenne (2) par défaut) plus le terrain ; le test est [Vitesse ou Maniabilité] selon l'environnement du tour.

- **Ratée** : le véhicule est **hors de contrôle** aussitôt (−2 dés à bord) ; la carte rappelle que le MJ décide de la suite : un accident _(p. 202)_, ou les poursuivants qui gagnent une portée.
- **Réussie** : la carte du MJ porte un bouton par poursuivant, **suivre la cascade**, même test et même seuil. Un poursuivant qui le rate **recule d'une portée** ; s'il était déjà à Extrême, le poursuivi l'a semé.

### Cascades de Rigger 5.0 (réglage coché)

Une cascade se fait **seule** (action **Cascade**, seuil = niveau + terrain) ou **intégrée** à une autre action : le champ **Cascade** de la ligne d'action donne son niveau (0 pour aucune), qui s'ajoute au seuil de l'action _(p. 183)_. Le pilote choisit le niveau. L'autopilote ne fait pas de cascade.

Au lancer, la fenêtre demande l'**avantage** que donnera la cascade si l'action réussit, sa valeur étant le niveau _(p. 182)_ :

| Avantage | Ce que fait le système |
|---|---|
| Succès en plus au changement de portée (Rattraper / Prendre de l'avance, Demi-tour rapide, Passer dans les six) | ajoutés aux succès nets ; ils peuvent dépasser l'Accélération, jamais son double |
| Maniabilité + niveau ce tour | ajoutée à la limite des tests de poursuite du véhicule jusqu'à la fin du tour, jamais au-delà du double de sa Maniabilité |
| Ralentir le véhicule visé | sa Vitesse actuelle ou sa Maniabilité (au choix) baisse du niveau jusqu'à la fin du tour ; la Vitesse revient au tour suivant, sans dépasser l'attribut |
| Cascade folle | elle exige un point de Chance du pilote : la fenêtre demande confirmation et le débite au lancer, et le test repousse ses limites (les dés de Chance habituels) sans qu'on en dépense un autre ; réussie, son effet est celui que le MJ accorde |
| Dés pour encaisser les dommages, succès pour éviter une attaque, dés à un test social | donnés sur la carte (au plus +4 dés) ; le MJ les applique |

**Cascade ratée**, seule ou intégrée : la carte du MJ porte un test **éviter l'accident après la cascade**, avec **−niveau en dés**, seuil = terrain ; raté, le véhicule est hors de contrôle et la carte annonce l'accident. Le livre dit « un modificateur égal au niveau de la cascade » sans en donner le signe ni le seuil : _arbitrage de DjamZ (08/10)_.

### Dépenser de la Chance

Le point de Chance est celui du **pilote** (le personnage qui contrôle le véhicule), pris sur son moniteur de Chance comme pour n'importe quel test. La fenêtre demande confirmation avant de le dépenser ; la carte le dit.

| Action | Qui | Effet |
|---|---|---|
| **Pilotage zen** _(R5 p. 176, 179)_ | rigger plongé dans ce véhicule, une fois par tour | le véhicule est sous contrôle ce tour, sans l'action Contrôler un véhicule ; le malus hors de contrôle tombe |
| **Tiens bon, bébé** _(R5 p. 178)_ | rigger plongé, moniteur de condition du véhicule plein | le véhicule ne quitte pas la poursuite à la fin de ce tour ; à refaire chaque tour ; ses malus de dommages restent |
| **Comme une feuille au vent** _(R5 p. 181)_ | pilote d'un aéronef détruit ou à Vitesse 0, pas l'autopilote | test (terrain + malus de dommages) ; chaque succès excédentaire réduit d'autant le malus de dommages du test Contrôler un véhicule qui amortit l'atterrissage (donné sur la carte) |

**La Chance sur les tests de véhicule** : la boîte de jet d'un test de véhicule propose désormais la Chance du pilote (repousser les limites, puis seconde chance sur la carte), à la main, à distance ou en plongée, jamais en autopilote _(arbitrage de DjamZ, 08/10)_. La cascade folle, elle, paie son point au lancer et son test repousse les limites de lui-même _(Rigger 5.0 p. 182)_.

### Qualités

**Cascadeur** _(R5 p. 37)_ : +2 dés aux tests de cascade (Cascade du livre de base, test du poursuivant qui la suit, cascade de Rigger 5.0 seule ou intégrée). **Poursuivant infatigable** _(R5 p. 37)_ : +2 dés quand le personnage lance une action de poursuite de la fenêtre (pas quand il s'oppose ni pour un test de suite). Les deux comptent à la main, à distance ou en plongée, jamais pour l'autopilote. Voir [Rigging, qualités de Rigger 5.0](Rigging#qualités-de-rigger-50).

## Hors de contrôle

_(Livre de base p. 203, Rigger 5.0 p. 176.)_

- Un véhicule que personne n'a contrôlé pendant le tour est **hors de contrôle** : tous ceux qui sont à bord (le véhicule, son pilote, ses passagers) subissent **−2 dés** à toutes leurs actions. Le système pose l'effet « Véhicule hors de contrôle » sur chacun et le retire dès que le pilote reprend le contrôle (case cochée).
- Un second tour sans contrôle : l'**autopilote** reprend la main à la fin de ce tour, si le véhicule en a un (indice d'Autopilote). Le système le note dans la fenêtre ; il ne change pas le mode de contrôle sur la fiche (un rigger plongé n'est pas débranché).
- Sans autopilote, le véhicule file tout droit et ne peut plus se défendre ; le MJ décide de l'accident.

## Fin de la poursuite pour un véhicule

Un véhicule détruit (moniteur de condition plein) quitte la poursuite à la fin du tour. Avec Rigger 5.0, aussi : **coincé** (Maniabilité tombée à 0) et **immobilisé** (Vitesse et Accélération à 0) _(Rigger 5.0 p. 175)_.

**Terminer la poursuite** efface la poursuite et retire tous les malus « hors de contrôle ».

## Ce que voient les joueurs et les joueuses

Le joueur ou la joueuse qui possède un véhicule engagé, ou qui est à bord, voit la fenêtre s'ouvrir d'elle-même quand une poursuite le ou la concerne, et la suit en direct, sans pouvoir la modifier. Le bouton **Poursuite** n'apparaît qu'aux personnes concernées. Seul le MJ actif mène la poursuite.

## Vitesse actuelle et qualités

La Vitesse actuelle choisie dans la fenêtre est celle du véhicule : quand sa fiche a le champ **Vitesse actuelle** (voir [Rigging, qualités de Rigger 5.0](Rigging#qualités-de-rigger-50)), la fenêtre lit ce champ et l'écrit. Une seule Vitesse, donc, pour la poursuite et pour les qualités qui la lisent.

## Limites connues

- Les actions des passagers (Éjection, Aborder) ne sont pas proposées.
- Une cascade de Rigger 5.0 n'est proposée que dans les actions de la fenêtre : une cascade jointe à une attaque de mêlée ou à un tir _(exemple p. 185)_ se règle à la main.
- Les dommages d'**Ouvrir la voie** sont donnés sur la carte, sans bouton : le MJ les applique avec les outils habituels.
- _(Corrigé dans la djamz.13.)_ Le point de Chance de la **cascade folle**, ou d'une autre action de poursuite qui en coûte un, est rendu au pilote si le joueur ou la joueuse ferme la fenêtre de jet sans lancer.
- _(Corrigé dans la djamz.13.)_ Un véhicule de la poursuite **sans acteur** (ou sans Vitesse sur sa fiche) n'est plus tenu à Vitesse 0 : la Vitesse qu'une cascade lui a prise lui revient en fin de tour, comme aux autres.
- _(Corrigé dans la djamz.13.)_ La carte d'un **test de suite** (éviter l'accident après la cascade, suivre la cascade…) dit lequel : « Cascade : éviter l'accident après la cascade », « X réussit le test de suite : … ». En terrain Ouvert (seuil 0), ce test réussit toujours : la carte ne laisse plus croire que la cascade a réussi.
- Les effets sur la **perception** (Ivan le Fou, filature) et sur les **tirs** (Mitrailler en passant, Rafaler, Contrôle de l'essaim) sont donnés sur la carte, pas appliqués aux jets suivants.
- Les portées se tiennent paire par paire ; le regroupement de véhicules sous un leader _(Livre de base p. 204)_ n'est pas proposé.
- La position des jetons sur la scène n'est pas lue : la portée est celle que tient le MJ.
- Le système ne connaît pas les places assises : un passager est à bord parce que le MJ l'a embarqué dans la fenêtre.
