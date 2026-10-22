# Factions et réputation de faction

_(Depuis la djamz.11.)_ La règle de **réputation de faction** de _Cutting Aces_ (p. 156-160) : chaque personnage a une réputation auprès de chaque faction avec laquelle il a traité (gang, corporation, quartier, syndicat du crime, cercle social…). Cette réputation rend les membres de la faction plus ou moins bien disposés, et le personnage peut en dépenser une partie pour obtenir des avantages.

Tout se tient dans un **registre du MJ** : seul le MJ actif l'écrit, les joueurs et joueuses le lisent sans pouvoir le changer.

---

## La fenêtre Factions (MJ)

On l'ouvre depuis **Paramètres → Réglages du système → Factions**, ou par l'icône de groupe de l'encart « Réputation de faction » de la fiche d'un personnage (onglet Social, visible du MJ seul). _Depuis la djamz.13_ : aussi par le bouton **Factions** (icône de groupe) des contrôles de jeton, à gauche de la scène, à côté de la poursuite ; le MJ seul le voit, et il répond dès qu'une scène est affichée.

- **Créer une faction** : un nom et un type (table des factions types, p. 156).
- **Crayon** : renommer, changer le type, écrire une note, et cocher les **factions ennemies** (l'inimitié vaut dans les deux sens).
- **Membres** : sélectionnez les jetons des PNJ sur la scène, puis **Ajouter les jetons sélectionnés**. Un PNJ n'a qu'une faction principale (p. 156) : l'ajouter ailleurs le retire de la précédente. _(Depuis la djamz.17)_ Sans jeton sur la scène, **glissez l'acteur** depuis la barre des acteurs sur la faction : un PNJ ou un **vendeur** y entre de la même façon. Un personnage joueur est refusé, avec un message : sa réputation se tient dans le journal, il n'est pas membre. Un acteur glissé directement depuis un **compendium** est refusé, avec un message : importez-le d'abord dans le monde, puis glissez-le depuis la barre des acteurs (corrigé le 22/10 ; mesuré en jeu : un acteur du compendium du Mégapack est refusé, un acteur du monde entre). C'est l'appartenance d'un vendeur que lisent les prix selon la réputation d'un module de règles maison (Câblage Maison).
- **Contacts** : choisissez un contact d'un personnage dans la liste, puis **Ajouter le contact**. Le joueur ou la joueuse voit la faction sur la fiche du contact, mais ne peut pas la changer.

### Mouvements de réputation (p. 157)

Choisissez la faction, cochez un ou plusieurs personnages, puis un motif. Les points se remplissent avec la valeur du livre et restent modifiables.

_(Depuis la djamz.13.)_ Au-dessus de la liste des personnages : une **recherche** (sans accents ni majuscules) et un **tri** (personnages des joueurs et joueuses d'abord, par nom, ou cochés d'abord), avec le compte des personnages affichés et cochés. La liste défile ; les cases déjà cochées le restent quand on cherche ou trie.

| Motif | Points |
|---|---|
| Négociation respectée | +1 |
| Négociation non respectée | −2 |
| Arnaque non détectée | +1 |
| Arnaque courte détectée | −3 |
| Arnaque longue détectée | −5, et −1 par semaine en plus (saisir la durée en jours) |
| Intimidation d'un membre | −1 |
| Blesser un membre | −2 |
| Tuer un membre (fait connu) | −10 |
| Avancer les objectifs | +2 |
| Compromettre les objectifs | −2 |

- **En attente** (coché par défaut) : le livre applique ces mouvements **en fin de mission, avec le Karma**. Le bouton **Fin de mission : appliquer les mouvements en attente** les verse tous d'un coup.
- **Avancer les objectifs : −2 chez ses ennemies** (coché par défaut) : le même geste inscrit « Compromettre les objectifs » chez chaque faction ennemie. Décochez si ce n'est pas le cas.
- Rien n'est automatique : ni une négociation, ni une blessure ne déplacent la réputation d'elles-mêmes. C'est au MJ de juger si le fait est connu (« les morts ne parlent pas »).
- _Depuis la djamz.13_ : une arnaque finie dans la fenêtre [Arnaques](Social-de-Cutting-Aces#réputation-de-faction-p-158) propose son mouvement (arnaque détectée ou non) d'un clic, en attente comme ici.

### Dépenses (p. 159-160)

Une dépense ne peut jamais faire passer le score sous zéro : le bouton refuse, avec un message.

| Dépense | Coût | Ce que fait le système |
|---|---|---|
| Influence d'un contact +1 | 10 | Le contact doit appartenir au personnage et à la faction. Une fois par mois de jeu et par contact : au-delà, un avertissement demande confirmation (selon la date du [calendrier](Calendrier)). |
| Nouveau contact | 20 | Crée le contact sur la fiche, avec Loyauté 1 et l'Influence choisie par le MJ, rattaché à la faction. |
| Crédibilité +1 | 10 | Ajoute un gain de Crédibilité sur la fiche. |
| Rumeur −1 | 20 | Ajoute une perte de Rumeur sur la fiche. |
| Demander un service | 2 | Débite seulement. |
| Service accordé | 3 | Débite seulement. |

> La table VF des dépenses écrit « Cote de Rue » et « Notoriété » ; le texte parle de « Crédibilité » et de « Rumeur ». Ce sont les mêmes scores : le système emploie les noms de la fiche.

### Journal

Tout mouvement et toute dépense s'inscrivent au journal, du plus récent au plus ancien ; la croix efface une ligne (le score se recalcule). Le score d'un personnage est la somme de ses lignes appliquées.

---

## Effet sur les jets sociaux (p. 160)

Quand un personnage fait un test d'Étiquette, d'Escroquerie, d'Intimidation, de Leadership, de Négociation, d'Imposture ou de Représentation **en ciblant un PNJ membre d'une faction**, la fenêtre du jet règle d'avance l'**attitude du PNJ** (Livre de base p. 142) à partir de « Neutre », décalée selon sa réputation :

| Réputation | Attitude |
|---|---|
| 25 et plus | +4 crans |
| 20 à 24 | +3 crans |
| 15 à 19 | +2 crans |
| 10 à 14 | +1 cran |
| −9 à 9 | aucun effet |
| −10 à −14 | −1 cran |
| −15 à −19 | −2 crans |
| −20 à −24 | −3 crans |
| −25 et moins | −4 crans |

Le modificateur porte la mention « Attitude du PNJ (réputation de faction) », sans le nom de la faction ni le score : la carte de chat est lue par toute la table. **La liste reste modifiable** : le livre laisse au MJ toute discrétion, et un membre bien disposé peut toujours mentir ou trahir.

Le livre écrit « 20 à 25 » et « 25 et plus » ; 25 compte comme +4.

Sans cible, ou contre un PNJ sans faction, l'attitude reste « Neutre » (0), et le résultat désiré « Sans valeur » (0), comme le modificateur réellement appliqué.

---

## Côté joueur

L'onglet Social montre l'encart **Réputation de faction** : chaque faction avec laquelle le personnage a traité, son score, les points en attente, et le décalage d'attitude. Il est en lecture seule.

L'interface ne montre jamais à un joueur ou une joueuse à quelle faction appartiennent les PNJ. Mais le registre est un réglage de monde que Foundry envoie à chaque client : une personne avertie peut le lire dans la console de son navigateur. Elle ne peut pas l'écrire. **C'est une limite acceptée** (arbitrage de DjamZ, 06/10), comme le contenu des coffres : Foundry n'a aucune cachette qu'un client ne puisse lire.

## Plusieurs MJ

Seul le **MJ actif** écrit le registre. Un autre MJ (ou un MJ assistant) ouvre la fenêtre en lecture : ses boutons et ses champs sont désactivés, et toute action est refusée avant d'avoir le moindre effet.

## Pour un module _(depuis la djamz.13)_

La classe de la fenêtre est exposée en `game.sr5.factions` : `game.sr5.factions.open()` l'ouvre, avec les mêmes droits que le bouton (le module `topologie-sr5` la lit en premier). Mesuré en jeu : `game.sr5.factions.open` est présent.

**Depuis la djamz.17**, le registre lui-même est offert en `game.sr5.factionRegistry` : `data` (toutes les factions et le journal), `faction(id)`, `factionOfActor(actorId)`, `factionOfContact(uuid)`, `score(factionId, actorId)`, `standing(actorId)`, `attitudeFor(actorId, cible)`, `canWrite`, et `update(mutation)`. Chaque lecture rend une **copie** : la modifier ne change rien au registre. `update` reste au **MJ actif** seul (refusé avec un avertissement pour tout autre utilisateur) et passe dans le même tour que la fenêtre, sur l'état le plus récent. Le module `topologie-sr5` s'en sert pour créer la faction d'une organisation de la pègre et la relier. Mesuré en jeu (instance de test, MJ).

**Une faction par membre.** `members` donne la faction **principale** d'un acteur, jamais la liste de ses allégeances : un acteur figure dans les membres d'une seule faction au plus _(Cutting Aces p. 156 : un PNJ a « généralement » une seule faction)_. C'est un choix gardé tel quel (22/10). L'inscrire dans une seconde faction le **déplace**, il n'en ajoute pas une. Un lien secondaire (taupe, agent double, ancienne bande) se note ailleurs : dans les données du module, ou dans la note de la faction.

## Factions de base de Seattle (module Topologie) _(depuis la djamz.17)_

Avec le module **Topologie** 0.4.0, le MJ crée d'un clic les factions d'un setup à Seattle : bouton **Factions de
Seattle…** dans le panneau d'accueil de la Topologie. Un aperçu liste ce qui sera créé, en trois familles :

- **Corpos** : les corporations présentes à Seattle d'après les livres (Ares et Knight Errant, Aztechnology, Renraku,
  Mitsuhama, Shiawase, NeoNET, Wuxing, Evo, Federated-Boeing, Gaeatronics, Lone Star, DocWagon, Universal Omnitech,
  Telestrian, Zeta-ImpChem ; Brackhaven à l'époque SR6), chacune avec la page qui le dit ;
- **Crime organisé** : toutes les organisations de la carte de la pègre (Mafia, Yakuza, Seoulpa, Triades, Vory, Koshari,
  gangs) ;
- **Ombres** : les fixers, les runners indépendants, les deckers et hackers de la rue, l'Underground ork (faction de type
  district), les contrebandiers, les médecins des rues et ripperdocs, les talismongers et Éveillés de la rue, et les
  policlubs en deux factions ennemies (Humanis d'un côté, militants métahumains de l'autre).

Les **ennemis** viennent des rivalités et guerres tracées sur les cartes (et de quelques liens entre cartes tirés des
livres, page en note du module) ; les alliances et trêves vont dans la note de la faction, puisque le registre ne
connaît que des ennemis _(Cutting Aces p. 157)_. La **réputation de départ est neutre** : aucun mouvement n'est inscrit.
Rien n'est créé deux fois : une faction du même nom, ou déjà reliée à son nœud, est reprise (nom, type, note et membres
gardés). Chaque inimitié s'écrit **des deux côtés**, faction reprise comprise ; le préréglage en ajoute, il n'en retire
jamais. Ce n'est pas une règle du livre : c'est un préréglage pour jouer à Seattle.

_(Correction du 22/10.)_ Une faction reprise ne recevait pas ses inimitiés, certaines n'étaient écrites que d'un côté,
et une faction du même nom créée entre l'aperçu et la confirmation laissait un nœud relié à une faction inexistante.
Corrigé ; la barre de titre de la Topologie dit aussi la carte affichée (Topologie corporatiste, Pègre de Seattle,
Ombres de Seattle). Mesuré en jeu (instance de test, MJ) : préréglage appliqué (49 factions dans le registre), aucune inimitié d'un seul
côté et aucun identifiant inexistant ; la faction reprise reçoit ses quatre ennemies en gardant sa note ; un aperçu pris
avant que les factions n'existent, confirmé après, ne crée ni doublon ni nœud orphelin.

Dans le dossier d'un nœud relié, chaque PNJ ou vendeur déposé a un bouton **affilier** : il devient membre de la
faction et quitte toute autre. Mesuré en jeu (instance de test, MJ et joueuse) : 48 factions créées, un second passage
n'en crée aucune ; un vendeur affilié aux fixers puis retiré ; un vendeur glissé sur la famille Finnigan dans la
fenêtre des factions, avec une réputation de +10 de l'acheteuse, fait −5 % avec Câblage Maison, le même prix sur le
poste du MJ et sur celui de la joueuse ; la joueuse ne voit ni les factions ni les boutons. Le panier réel d'un vendeur
n'a pas été ouvert pendant cette mesure (prix lu par le crochet).

## Augur : les convictions suivent le registre

Avec le module **Augur — VF (Shadowrun 5)** 0.2.0 _(depuis la djamz.17)_, les opinions d'Augur entre PNJ et
organisations (−100 à +100) tiennent compte de ce registre. Dans le dossier d'une organisation d'Augur, **« Relier à une
faction du système »** la rattache à une faction de cette fenêtre (ou la crée). Les organisations de Topologie, déjà
reliées à leurs factions, passent par elles. _(Correction du 22/10.)_ La faction créée par « Créer dans le système »
prend le type tiré du type de l'organisation d'Augur (Syndicate → syndicat du crime, Corporation → corporation, Cult →
société ; « Autre » quand rien ne correspond) au lieu de toujours « Autre ». Mesuré en jeu (MJ) : une organisation
« Syndicate » donne une faction de type syndicat, et le bouton du dialogue dit « Annuler ».

Le registre reste **la source** : le module ne fait que lire, et ajoute à l'opinion d'Augur une part « Factions du
système », visible dans son détail, en plus de ce que le MJ y a réglé.

| Situation dans le registre | Effet sur l'opinion d'Augur |
|---|---|
| Deux factions ennemies | −40 entre elles |
| PNJ (son acteur relié) membre d'une faction | +25 avec elle, −25 avec ses ennemies |
| Réputation d'un personnage joueur (son acteur relié) | cran d'attitude _(Cutting Aces p. 160, −4 à +4)_ × 20 vu par la faction, × 10 vu par un de ses membres |

Ces valeurs sont un choix de table, pas une règle du livre. Un mouvement **en attente** ne compte pas, comme pour le
score.

**Retournement de veste** (MJ, dans le dossier d'une organisation reliée) : un PNJ membre trahit sa faction, par
**défection** (il passe dans une autre faction du registre) ou **double jeu** (il reste membre et la faction l'ignore).
Le risque part de 10 % et suit ses traits (Fourbe, Mercenaire, Cupide, Inconstant, Ambitieux, Lâche le montent ; Loyal,
Honnête, Juste, Zélé le baissent), jusqu'à 90 %. Le MJ tire ce risque ou applique directement ; **rien ne se fait sans
sa confirmation**. Le traître perd 60 d'opinion envers la faction trahie (et elle envers lui s'il a fait défection), et
le journal de la faction reçoit une ligne « Retournement de veste » sans effet sur les scores.
