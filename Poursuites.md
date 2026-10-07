# Poursuites

_(Après la djamz.12.)_ _Livre de base p. 199-205 ; Rigger 5.0 p. 175-185._

Le MJ tient la poursuite dans une fenêtre à part : les véhicules engagés, leur Vitesse actuelle, la portée d'engagement entre chaque paire, le terrain, et qui est hors de contrôle. Le système applique de lui-même ce que le livre fait découler de la fin d'un tour. Les jets restent ceux d'aujourd'hui (test de véhicule depuis la fiche) : les actions de poursuite en jets préréglés et les cascades viendront ensuite.

## Deux jeux de règles

Le réglage de monde **Règles de conduite avancées (Rigger 5.0)** (onglet Rigging des réglages) choisit lequel s'applique.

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

- Les **actions de poursuite** (Rattraper son retard, Prendre de l'avance, Couper la route, Percuter et celles de Rigger 5.0) ne sont pas encore des jets préréglés : le MJ les fait lancer comme un test de véhicule et reporte le résultat (portée, Vitesse) dans la fenêtre. Les **cascades** et les dépenses de Chance de Rigger 5.0 (Tiens bon bébé, Pilotage zen) viendront avec elles.
- Les portées se tiennent paire par paire ; le regroupement de véhicules sous un leader _(Livre de base p. 204)_ n'est pas proposé.
- La position des jetons sur la scène n'est pas lue : la portée est celle que tient le MJ.
- Le système ne connaît pas les places assises : un passager est à bord parce que le MJ l'a embarqué dans la fenêtre.
