# Stockage et rangement

Un shadowrunner ne se promène pas avec tout son arsenal sur le dos. Les **stockages** servent à ça : dire où est rangé le matériel qu'on ne porte pas — une planque, un coffre, un paquetage laissé au van, un garage.

L'onglet **Stockage** de la fiche les réunit. Et ce qui y est rangé **sort du jeu** : une armure au fond de la planque ne protège plus.

---

## Créer un stockage

Bouton **+** dans la ligne d'en-tête de l'onglet. Un stockage est un objet comme un autre : il a un nom, une image, et sa propre fiche.

| Champ | Rôle |
|---|---|
| **Type de stockage** | Planque, Coffre, Paquetage, Cache, Garage |
| **Capacité** | Nombre d'objets acceptés. **0 = illimitée** |
| **Peut être posé sur la carte** | Autorise à déposer ce stockage sur le terrain |

Chaque type a son **icône** : maison, coffre-fort, valise, caisse, entrepôt.

Le **prix** n'apparaît que sur un Coffre, un Paquetage ou une Cache — des objets qu'on achète. Une planque et un garage se paient au loyer du style de vie, pas au comptant.

---

## Ranger et sortir

Le **+** en bout de ligne d'un stockage ouvre la liste de ce que le personnage porte et qui peut y entrer : cochez, validez.

Pour ressortir un objet, la **croix** sur sa ligne le rend au personnage.

### Ce qui peut être rangé

Équipement, armes, armures, munitions, appareils, drogues, focus, véhicules et augmentations non implantées.

Quatre exceptions, volontaires :

- un **accessoire monté** sur une arme ou une armure voyage avec elle ; démontez-le et il redevient rangeable ;
- les **attaques naturelles** et les mains nues font partie du corps ;
- une **augmentation implantée** ne se range pas — il faudrait l'extraire ;
- un **bien immatériel** — contrat DocWagon, licence, abonnement — se possède sans être une chose. Rien dans les données ne distingue un contrat d'un pied-de-biche : cochez **Bien immatériel** sur la fiche de l'équipement concerné, une fois pour toutes.

---

## Ce que ranger change

Un objet rangé **ne compte plus**. L'armure ne protège plus, le cyberdeck ne répond plus sur la Matrice, le focus ne donne plus son bonus, l'objet sans fil est coupé du réseau.

Il disparaît aussi des listes qui servent à **agir** — Combat, Matrice, Magie — parce que rien de tout cela n'est à portée de main.

Il reste en revanche dans les listes qui disent ce qu'on **possède** — Équipement, Véhicules, Augmentations — grisé, suivi de la mention _(rangé dans …)_. Vous voyez donc toujours votre matériel, et où il se trouve.

> **Rien n'est perdu.** L'objet n'est pas modifié : il est seulement tenu pour inactif tant qu'il est rangé. Sortez-le et il revient exactement comme il était, toujours équipé s'il l'était.

---

## Le garage

Un stockage de type **Garage** est réservé aux **véhicules et drones** — et réciproquement, un véhicule ne va que dans un garage. L'action s'y appelle **Garer un véhicule**.

Le garage n'est pas un meuble : c'est un **Atout de style de vie**, qui abrite **un seul véhicule**. Pour en abriter deux, il faut deux garages. Et le véhicule détermine le train de vie qu'il faut mener pour le loger _(Run Faster, p. 216)_ :

| Véhicule | Style de vie minimum | Coût mensuel | Points |
|---|---|---|---|
| Moto | Moyen | 50 ¥ | 1 |
| Voiture, Structure 14 ou moins | Moyen | 50 ¥ | 1 |
| Voiture, Structure 15 ou plus | Moyen | 100 ¥ | 2 |
| Bateau | Élevé \* | 5 000 ¥ | 3 |
| Hélicoptère | Luxueux \*\* | 10 000 ¥ | 4 |
| Avion | Luxueux | 20 000 ¥ | 4 |

\* Comprend une place au dock et l'accès à l'eau.
\*\* Comprend une zone d'atterrissage.

La fiche du garage annonce l'exigence dès que vous choisissez un type de véhicule, et le rangement la vérifie : un personnage au style de vie Moyen ne gare pas d'hélicoptère, et le système lui dit ce qu'il lui manque.

> Un MJ dont la table ne suit pas les styles de vie peut décocher **Vérifier le Niveau de vie des garages** dans les [réglages du système](Reglages-du-systeme).

---

## Lire la liste

Chaque stockage affiche son **type**, la **valeur** de ce qu'il contient — le prix cumulé des objets, quantités comprises, pas les nuyens du personnage — et son **contenu** sous la forme `rangés / capacité`, ou simplement le nombre si la capacité est illimitée.

Un stockage **plein** est signalé, et le système refuse d'y ajouter davantage en précisant combien de places restent.

### Deux affichages

L'icône en haut à droite bascule entre :

- **cases à icônes** — un inventaire de jeu vidéo, compact, avec la quantité en pastille ;
- **liste détaillée** — une ligne par objet, avec son type et sa quantité.

Le choix est **le vôtre** : il est mémorisé par joueur ou joueuse et ne change rien pour les autres.

---

## Poser un sac par terre

Un stockage dont la case **Peut être posé sur la carte** est cochée porte une icône de dépôt en bout de ligne. Elle le fait apparaître **aux pieds du personnage**, et tout ce qu'il contient part avec lui : le matériel quitte la fiche.

Le sac devient alors un acteur à part entière, avec son propre jeton — de la taille d'une demi-case, et qu'on pousse plutôt qu'il ne marche. Sa fiche s'ouvre comme celle de n'importe qui.

L'icône de reprise, au même endroit, le ramasse : le stockage et ce qu'il **contient encore** reviennent sur la fiche, chaque objet toujours rangé dedans. Ce que d'autres y ont pris entre-temps ne revient pas.

Les objets ressortent tels qu'ils ont été rangés : une armure portée, rangée dans le sac, ressort **portée**.

> **Depuis la djamz.8.** Avant cela, un sac fouillé puis ramassé rendait à son ou sa propriétaire ce qu'un autre venait d'y prendre — l'objet existait alors deux fois, et un créditube certifié doublait son argent. Et une armure portée, rangée dans un sac **posé** au sol, ressortait retirée.
>
> **Un sac posé avant la mise à jour** garde ce défaut pour l'armure qu'il contient déjà : elle ressortira retirée. Rééquipez-la à la main sur la fiche ; les sacs posés ensuite n'ont plus ce souci.

### Fouiller

C'est tout l'intérêt : **n'importe qui peut fouiller un sac trouvé par terre**, pas seulement celui qui l'a posé.

Sur la fiche du stockage posé, une **main** en bout de ligne prend un objet, et une main dans le bandeau prend tout. Ce qui est pris va au personnage dont le **jeton est sélectionné**, et arrive **porté**, pas rangé : on vient de le ramasser. L'objet quitte le sac **avant** d'arriver : un double clic sur « Prendre » ne le donne qu'une fois.

> Ouvrez le sac par l'**icône de malle du HUD du jeton**, sous le jeton. Voir [Token HUD et effets de statut](Token-HUD-et-statuts).
>
> Si la sélection ne désigne personne d'utilisable, le système demande **qui prend** plutôt que de deviner. Ne peuvent pas prendre : un autre stockage, le sac lui-même, un appareil (commlink, deck…), un sprite ou un agent — rien de ce qui n'a pas de mains dans le monde physique. Les drones et les esprits restent proposés.
>
> **Depuis la djamz.8.** Avant cela, un commlink ou un deck posé sur la carte était proposé dans « Qui prend ? », parfois coché d'office, et pris pour le preneur s'il était seul sélectionné.

---

## Laisser une dépouille

Le MJ peut décider qu'un personnage qui meurt **laisse une partie de ce qu'il portait** sur place : un sac « Dépouille de … » apparaît sur le corps, avec ce que le sort a désigné.

Chaque objet porté a une chance, réglable, d'y finir. Les implants restent dans le corps et les mains nues ne vont nulle part, comme partout ailleurs.

> **Aucune règle de _Shadowrun 5_ ne prévoit ça** : c'est un confort de table. Le réglage est donc **éteint par défaut**, et la part laissée vous appartient. Voir [Réglages du système](Reglages-du-systeme).
>
> ⚠️ Le matériel tombé **quitte le corps**. Si vous annulez une mort, ramassez le sac pour le rendre.

---

## Voir aussi

- [Panorama des types d'objet](Panorama-des-objets)
- [Token HUD et effets de statut](Token-HUD-et-statuts)
- [Réglages du système](Reglages-du-systeme)
