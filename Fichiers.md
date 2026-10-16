# Fichiers

Un **fichier** est un objet du système, porté par un acteur : les fichiers d'un serveur, ce que stocke un persona, un drone ou un appareil. C'est une icône de la Matrice comme une autre _(Livre de base p. 237)_ : on le perçoit, on le marke, on l'édite, on le pirate, on le piège.

## Créer un fichier

- Sur la fiche d'un serveur ou d'un appareil (onglet Matrice), d'un personnage ou d'un drone, le bloc **Fichiers** a un bouton **+** ; on peut aussi déposer un objet Fichier sur la fiche.
- Sur la fiche du fichier (onglet Configuration) :
  - **Protection** : 0 = aucune. Un fichier protégé ne peut être ni lu, ni modifié, ni effacé, ni copié _(Livre de base p. 240)_.
  - **Bombe matricielle** (MJ seulement) : son indice (0 = aucune), si elle **efface le fichier** en explosant, et qui l'a posée.
  - **Dernière édition** : la date, en temps du monde, et l'auteur ou l'autrice de la dernière édition en jeu.
  - **Contenu** (MJ seulement) : un texte riche, ce que le fichier contient.

Un fichier n'a aucun indice : il se défend avec ceux de l'acteur qui le porte _(Livre de base p. 228)_, et il ne subit pas de dommages matriciels _(p. 230)_. La bombe ne se voit pas : la colonne Bombe du bloc Fichiers n'affiche son indice qu'au MJ.

## Dans la couronne du PAN

Le fichier est une icône de la couronne de son porteur, accrochée à l'appareil maître (pour un serveur : au serveur), dans le mode de cet appareil. Il est vu comme toute icône (son propriétaire le voit, un serveur se voit sans distance, une icône silencieuse doit être repérée). Voir [Couronne du PAN](Couronne-du-PAN).

Son menu radial propose :

- **Perception matricielle**, **Hacker à la volée**, **Passer en force**, **Effacer une mark** (les actions de toute icône) ;
- **Éditer un fichier**, **Pirater un fichier**, **Poser une bombe matricielle**, **Désamorcer une bombe matricielle**.

Pas de Pic de données : un fichier ne subit pas de dommages. Les marks se posent sur le fichier lui-même, et ce sont elles qui ouvrent ses actions (1 mark pour Éditer, Pirater et Poser une bombe, aucune pour Désamorcer). Le propriétaire du fichier n'a besoin d'aucune mark.

## Perception matricielle

Sur un fichier, les trois questions du livre reçoivent la réponse **du système**, sans que la fenêtre du MJ s'ouvre _(Livre de base p. 237)_ :

- **date de dernière édition** : « il y a 3 min, par Valentine », ou « jamais éditée en jeu » ;
- **bombe matricielle** : sa présence, pas son indice ;
- **protection et son indice**.

Sur une icône qui n'est pas un fichier, ces questions restent celles du MJ.

## Les actions

### Pirater un fichier

Piratage + Logique [Attaque] contre la protection × 2 _(Livre de base p. 242)_. La carte du test porte un bouton **Le fichier s'oppose** : le MJ connecté lance les dés du fichier, et la carte du résultat dit si la protection est brisée (un succès excédentaire suffit). Sans protection, l'action n'a pas d'effet. C'est une action d'Attaque : les succès du fichier montent le Score de Surveillance _(p. 233)_.

### Poser une bombe matricielle

Logiciels + Logique [Corruption] contre l'Indice d'appareil × 2 du porteur _(Livre de base p. 243)_. Au clic sur **Le fichier s'oppose**, le joueur ou la joueuse choisit l'indice voulu et si la bombe effacera le fichier ; l'indice posé ne dépasse pas les succès excédentaires. Une seule bombe par fichier : sur un fichier déjà piégé, l'essai fait exploser la première bombe, sauf pour qui en connaît le mot de passe (l'action est alors refusée). Action de Corruption : les succès du fichier montent le Score de Surveillance.

### Désamorcer une bombe matricielle

Logiciels + Intuition [Firewall] contre l'indice de la bombe × 2 _(Livre de base p. 240)_. Un succès excédentaire efface la bombe ; sinon elle explose.

### Éditer un fichier

Informatique + Logique [Traitement de données] contre Intuition + Firewall du serveur ou du propriétaire _(Livre de base p. 240)_ : le MJ (ou le joueur ou la joueuse qui possède le fichier) se défend comme d'habitude. La carte de défense porte un bouton **Appliquer au fichier**, pour l'attaquant :

1. une bombe sans mot de passe **explose à l'essai**, quel que soit le résultat ;
2. sinon, un fichier protégé refuse l'édition ;
3. sinon, sur un succès excédentaire, la **dernière édition** est écrite (temps du monde, auteur ou autrice).

Le propriétaire d'un fichier l'édite sans défense, ou le **protège** : ses succès deviennent l'indice de la protection.

### Quand une bombe explose

Elle inflige (indice)D6 dommages matriciels à l'icône qui l'a déclenchée, qui y résiste normalement (bouton **Encaisser les dommages matriciels** sur la carte du résultat), puis s'efface, et efface le fichier si elle était réglée ainsi _(Livre de base p. 243)_.

### Fichier chiffré à clé (règle maison)

_(Depuis la djamz.13.)_ Avec le réglage de monde **« Cryptage des messages commcode (règle maison) »** coché (décoché par défaut : le livre protège un fichier sans clé, _p. 240_), un fichier porte une **clé de chiffrement** (champ de sa fiche, chiffre à clé tournante de type Vigenère, comme les [messages chiffrés](Matrice-IA-et-appareils#messages-chiffrés-règle-maison)). Le joueur ou la joueuse qui détient le fichier voit son **contenu chiffré** dans le résumé de la fiche (le texte, pas la mise en forme) ; en tapant la bonne clé dans **Votre clé**, il le lit en clair. Le champ de la clé elle-même ne s'affiche qu'au MJ, ou à qui la connaît déjà ; un joueur ou une joueuse qui chiffre son propre fichier en connaît la clé. Le MJ lit toujours le clair. Un fichier chiffré **compte comme protégé** : l'édition est refusée, et **Pirater un fichier** réussi retire le chiffrement avec la protection (le contenu redevient lisible pour tous, comme le livre retire la protection, _p. 242_). Sans le réglage, la clé est ignorée.

## Arbitrages (le livre ne tranche pas)

- **Le mot de passe** d'une bombe est connu de qui l'a posée et du propriétaire du fichier (l'acteur qui le porte).
- **L'ordre** : la bombe d'abord, puis la protection. Un essai d'Édition **sans aucun succès** n'atteint pas le fichier : la bombe n'explose pas.
- **Les dés du fichier** sont lancés par le MJ connecté, qui relit la carte de l'attaquant dans le chat avant d'écrire le fichier.
- Pas encore automatisés : le programme Détonateur _(Data Trails p. 61)_, les formes complexes Affaiblissement de bombe matricielle et du cryptage _(Kill Code p. 104)_, la récupération d'un fichier effacé _(Data Trails p. 60)_.

## Pour les modules : la forme des données

Un fichier est un objet de type `itemFile`, enfant de l'acteur qui le porte :

| Champ | Contenu |
|---|---|
| `system.protection` | entier ≥ 0, 0 = aucune protection |
| `system.dataBomb.rating` | entier ≥ 0, 0 = aucune bombe |
| `system.dataBomb.destroysFile` | booléen : la bombe efface le fichier |
| `system.dataBomb.setBy` / `setByName` | id de l'acteur qui l'a posée (id du jeton pour un jeton non lié) et son nom |
| `system.lastEdit.worldTime` | `game.time.worldTime` de la dernière édition, `null` si jamais éditée en jeu |
| `system.lastEdit.by` / `byName` | id et nom de l'auteur ou de l'autrice |
| `system.content` | HTML, le contenu (MJ) |
| `system.marks` | `[{ownerId, value, ownerName, watchdog}]`, comme sur un appareil |
| `system.description`, `gameEffect`, `source`, `page` | comme les autres objets |

- Dans le graphe de la couronne (`game.sr5.panCrown.getGraph`), un fichier est un nœud `kind: "file"`, `icon: "file"`, relié au maître par un trait `kind: "file"`. Un module peut le ranger ailleurs (une zone de serveur) par ses propres drapeaux sur l'objet, par exemple `flags.<module>.zone`.
- Pour lancer une action sur un fichier : `game.sr5.panCrown.rollMatrixActionOn(acteur, "crackFile", {targetUuid: fichier.uuid})` (ou `targetTokenId` et `targetUuid`). Les clés : `editFile`, `crackFile`, `setDataBomb`, `disarmDataBomb`, `matrixPerception`, `hackOnTheFly`, `bruteForce`, `eraseMark`.
- Le crochet `sr5.panCrownActions` peut griser une entrée du menu d'un fichier (par exemple : ciblable seulement depuis sa zone).

## Mesuré en jeu

Avec un compte MJ et un compte joueuse, sur un serveur portant deux fichiers : « Paie », protégé (3) et piégé (bombe 2), et « Journal d'accès ». La joueuse perçoit « Paie » : protection 3, bombe présente, jamais éditée, sans fenêtre chez le MJ. Menu : Pirater grisé faute de mark, Désamorcer ouvert. Hacker à la volée : défense au pool du serveur, mark posée sur le fichier seul. Pirater : deux échecs (6 dés du fichier), puis protection brisée, Score de Surveillance monté des succès du fichier. Éditer « Paie » : la bombe explose (2D6 = 7), effacée, fichier gardé ; 6 cases encaissées sur le deck. « Journal d'accès » édité : dernière édition « il y a 3 min, par Valentine Decker » sur la fiche ; un échec n'écrit rien. Bombe posée par la joueuse (indice 2 pour 3 voulus, plafonné aux succès excédentaires), puis désamorcée.
