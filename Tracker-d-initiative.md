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

---

## Les actions

Sur chaque ligne du tracker, trois compteurs : **libre**, **simple**, **complexe**.

Ils se décomptent **automatiquement** quand le personnage agit depuis sa fiche : un tir consomme une action simple, un sort une action complexe, et ainsi de suite. Une notification dit ce qui a été pris et pourquoi.

Vous pouvez aussi cliquer directement sur un compteur pour l'ajuster à la main — le système signale alors que l'ajustement est manuel.

### Ce qui coûte de l'initiative

Certains choix ne coûtent pas une action mais des **points d'initiative**, et le tracker les applique :

| Choix | Coût |
|---|---|
| Défense totale | −10 |
| Défense active | selon la défense choisie |
| Action d'interruption | selon l'action — le plus souvent −5, mais −10 pour certaines |

Une action d'interruption sert à agir **hors de son tour**, pour couper la manœuvre de quelqu'un d'autre. Le système refuse le choix quand le score d'initiative ne suffit pas à en payer le prix, et il dit lequel des deux chiffres manque.

Le cas des −10 est celui des hackers : une **mark Watchdog** permet de lancer **Détraquer** ou **Popup** en pleine action d'un adversaire, ce qui coûte 10 points d'initiative au lieu des 5 habituels _(Kill Code, p. 45)_. Voir plus bas.

---

## Chance et initiative

Deux usages de la Chance se déclenchent depuis le tracker :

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
- **la cible ne porte qu'une mark ordinaire**, obtenue par Pirater à la volée ou Force brute : seule une mark Watchdog ouvre cette possibilité ;
- **aucune cible n'est désignée**, ou plusieurs.

Et si l'initiative est trop basse pour payer le prix, le système refuse l'interruption, revient au type d'action normal et dit ce qui manque.

La capacité dure **tant que la mark Watchdog reste en place**. Effacée, elle se referme.

---

## Voir aussi

- [Portées, couvert et environnement](Portees-couvert-environnement)
- [Lire un message de chat](Messages-de-chat)
- [Moniteurs de condition et guérison](Moniteurs-de-condition)
