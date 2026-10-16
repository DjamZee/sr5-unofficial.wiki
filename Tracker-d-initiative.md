# Tracker d'initiative

Shadowrun ne joue pas les tours comme les autres jeux : un personnage rapide agit **plusieurs fois par round**, et chaque action dépensée se décompte. Le tracker du système gère tout ça à votre place.

---

## Lancer un combat

Comme dans Foundry : sélectionnez les tokens, clic droit → **Ajouter au combat**, puis lancez l'initiative (bouton 👥 pour tout le monde, 👥⚙ pour les PNJ seuls).

L'initiative est lancée avec l'**initiative active** du personnage : physique, astrale ou matricielle selon ce qu'il est en train de faire. Le système choisit la bonne tout seul.

---

## Les passes d'initiative

Sous le numéro de round, le tracker affiche la **passe d'initiative** en cours.

Au passage à la passe suivante, le système :

- retire **10** à chaque score d'initiative ;
- rend leur tour aux combattants dont le score reste **supérieur à 0** — les autres ont fini leur round ;
- **remet à zéro les actions** de ceux qui rejouent ;
- décrémente les effets dont la durée se compte en passes.

Au round suivant, tout est relancé et les dépenses de Chance du round précédent sont oubliées.

### RG4 : initiative alternative _(depuis la djamz.13)_

Avec le réglage **RG4 : règle alternative d'initiative** (onglet Combat, décoché par défaut, _Run & Gun p. 123_), il n'y a plus de passes :

- le score le plus élevé agit ; à la fin de son tour, il perd **10 tout de suite** et, s'il lui reste plus de 0, retrouve ses actions pour sa prochaine phase ;
- le suivant est le plus haut score restant au-dessus de 0, qui peut être **le même personnage** (35 joue, passe à 25, rejoue avant un 12) ;
- le tour de combat finit quand tous les scores sont à 0, et le round suivant relance tout.

Le tracker affiche « Initiative alternative (RG4) » à la place du numéro de passe. Les effets qui durent « une passe » perdent une unité à chaque phase du personnage qui les porte. Un joueur ou une joueuse qui termine son tour passe la main au MJ, qui fait l'avance, comme d'ordinaire. Un personnage qui entre en cours de tour n'a pas de malus de passe : il n'y en a pas (le livre signale cet effet, _p. 123_).

---

## Les actions

Sur chaque ligne du tracker, trois compteurs : **libre**, **simple**, **complexe**.

Ils se décomptent **automatiquement** quand le personnage agit depuis sa fiche : un tir consomme une action simple, un sort une action complexe, et ainsi de suite. Une notification dit ce qui a été pris et pourquoi.

Vous pouvez aussi cliquer directement sur un compteur pour l'ajuster à la main — le système signale alors que l'ajustement est manuel.

**Simples et complexe sont liées** : par passe, deux actions simples **ou** une action complexe _(Livre de base p. 164)_. Une action simple dépensée retire l'action complexe, et une action complexe retire les deux simples.

Quelques coûts à connaître :

- **Basculer le wifi** d'un appareil est une **action gratuite** _(p. 165)_. Avec le réglage de monde qui exige une IND, il ne l'est que si la case **Relié par IND** du personnage est cochée, une action simple sinon _(p. 167)_.
- **Redémarrer** son appareil depuis le bouton de la fiche coûte une action complexe. Un redémarrage imposé par une CI n'en coûte aucune.
- **Résister** à un test opposé n'est pas une action et ne dépense rien.
- **Courir** coûte une action gratuite par passe où l'on court _(p. 164)_ : voir [Course](Course#laction-gratuite--courir-). _Depuis la djamz.11._
- **Hors combat, rien n'est décompté.** Activer ou désactiver un focus, charger un programme, basculer un wifi (fiche ou drone), échanger deux attributs matriciels ou redémarrer son appareil ne touche plus aux compteurs hors combat : ils ne descendent plus à −1, −2 avant le combat. _Depuis la djamz.11._
- **Un test de compétence hors de sa phase** (une Perception demandée par le meneur pendant le tour d'un autre) est une réaction : il ne coûte aucune action, n'avertit pas et n'est jamais bloqué. Dans sa propre phase, il reste une action complexe _(p. 164)_.

**Hors de sa phase, ou à 0 et moins.** Une action simple ou complexe se joue dans sa propre phase _(p. 164)_, et un score d'initiative de 0 ou moins ne laisse qu'une action gratuite _(p. 162)_. Le système l'avertit par une notification, y compris pour le meneur qui joue un PNJ, mais l'action passe. Avec le réglage **Bloquer une action qu'on n'a plus** coché, une action simple ou complexe à 0 ou moins est refusée ; hors de sa phase, il n'y a qu'un avertissement.

**Une action qu'on n'a plus.** Par défaut, elle passe quand même : c'est au meneur de faire respecter le décompte. Le réglage de monde **Bloquer une action qu'on n'a plus** la refuse avec un avertissement, sans rien dépenser. Voir [Réglages du système](Reglages-du-systeme).

**PNJ à jetons non liés : jouez depuis le jeton.** La fiche ouverte depuis la liste des acteurs est celle de l'acteur de base, qui n'est aucun de ses jetons : ses jets ne décomptent plus d'actions et ne touchent plus à l'initiative. Avant, ils prenaient celles du premier jeton du combat. Ouvrez la fiche par un double clic sur le jeton. _(Depuis la djamz.11.)_

**Remettre ses actions à neuf** : dans le menu du clic droit sur un combattant, le meneur peut lui rendre toutes ses actions (gratuite, simples, complexe), comme au début d'une passe. Seul le meneur peut le faire.

> **Depuis la djamz.8.** Avant cela, une action simple et une action complexe se décomptaient séparément, basculer le wifi coûtait une action simple, et les compteurs pouvaient passer sous zéro sans que personne ne puisse les remettre à neuf.

### Ce qui coûte de l'initiative

Certains choix ne coûtent pas une action mais des **points d'initiative**, et le tracker les applique :

| Choix | Coût |
|---|---|
| Défense totale | −10 |
| Défense active | selon la défense choisie |
| Action d'interruption | selon l'action — le plus souvent −5, mais −10 pour certaines |

**Défense totale et défense active se paient ensemble** : l'initiative doit dépasser leur coût **cumulé** _(p. 170)_. Un personnage à 12 ne peut plus prendre la défense totale puis une parade. « Dépasser » veut dire strictement plus : la défense totale seule demande 11 ou plus (à 10 pile, elle est refusée), et avec une esquive, un blocage ou une parade, 16 ou plus _(p. 170 ; p. 192, Blackfeather passe de 11 à 1)_. Cocher **Défense totale** dans le dialogue de défense applique bien l'effet et ses −10.

Une action d'interruption sert à agir **hors de son tour**, pour couper la manœuvre de quelqu'un d'autre. Le système refuse le choix quand le score d'initiative ne suffit pas à en payer le prix, et il dit lequel des deux chiffres manque. Deux interruptions jouées d'un même geste se paient chacune : leurs coûts s'additionnent _(p. 170)_.

Le cas des −10 est celui des hackers : une **mark Watchdog** permet de lancer **Détraquer** ou **Popup** en pleine action d'un adversaire, ce qui coûte 10 points d'initiative au lieu des 5 habituels _(Kill Code, p. 45)_. Voir plus bas.

**Les blessures baissent l'initiative, une fois par blessure.** Dès qu'un personnage est blessé, son modificateur de blessure s'applique à son score d'initiative _(p. 162 et 171)_ ; le tracker l'enlève aussitôt, et le rend quand la blessure guérit. Pour un PNJ à jetons non liés, chaque jeton a ses propres blessures : modifier l'acteur de base ne touche à l'initiative d'aucun jeton, sauf si ce changement modifie réellement l'initiative du jeton (une Réaction augmentée, par exemple, est reportée à la mise à jour suivante de l'acteur qui touche ses moniteurs). Quand deux MJ sont connectés, seul le MJ actif retire ou rend ce malus, pour qu'il ne compte pas deux fois. _(Depuis la djamz.11. À la djamz.10, chaque mise à jour de l'acteur de base ajoutait 1 point au premier jeton blessé.)_

**Les autres malus d'un jeton non lié restent sur ce jeton.** Défense totale ou active, tir ciblé, peur, électricité, anticoagulant, acide ou CI Shocker : le malus est retiré au jeton concerné, et à lui seul. _(Depuis la djamz.11.)_

---

## Chance et initiative

Deux usages de Chance se déclenchent depuis le tracker :

- **Prendre l'initiative** — le personnage passe en tête de la passe en cours ;
- **Blitz** — l'initiative est relancée avec **5d6**.

Les deux dépensent un point de Chance, et le système refuse si le personnage n'en a plus — en le disant.

---

## Retarder son action

Un combattant peut **retarder** : il sort de l'ordre et reprend la main quand il le décide.

---

## Couper l'action d'un autre : la mark Watchdog

Un hacker qui a réussi une action **Watchdog** pose une mark particulière sur sa cible. Tant qu'il la garde, il anticipe ce que sa cible s'apprête à faire dans la Matrice et peut la contrer **sans attendre son tour** _(Kill Code, p. 45)_.

Concrètement : quand ce n'est pas son tour et qu'il cible quelqu'un qui porte sa mark Watchdog, sa fenêtre de jet propose un choix supplémentaire, **Type d'action**.

| Action lancée | Type normal | En interruption |
|---|---|---|
| Détraquer | action complexe | **−10** d'initiative |
| Popup _(piratage ou cybercombat)_ | action simple | **−10** d'initiative |
| Isoler | action simple | **−5** d'initiative |

Le premier choix reste le type habituel de l'action ; le second la joue en interruption, au prix indiqué. Le score d'initiative baisse d'autant dès que le jet part.

Trois cas où le choix **n'apparaît pas**, et c'est normal :

- **c'est le tour du hacker** — on n'interrompt que les autres ;
- **la cible ne porte qu'une mark ordinaire**, obtenue par Hacker à la volée ou Passer en force : seule une mark Watchdog ouvre cette possibilité ;
- **aucune cible n'est désignée**, ou plusieurs.

Et si l'initiative est trop basse pour payer le prix, le système refuse l'interruption, revient au type d'action normal et dit ce qui manque.

La capacité dure **tant que la mark Watchdog reste en place**. Effacée, elle se referme.

---

## Voir aussi

- [Portées, couvert et environnement](Portees-couvert-environnement)
- [Lire un message de chat](Messages-de-chat)
- [Moniteurs de condition et guérison](Moniteurs-de-condition)
