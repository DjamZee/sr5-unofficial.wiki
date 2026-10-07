# Couronne du PAN

La couronne montre le PAN d'un jeton sur la carte : ses appareils sous forme d'icônes, reliés par des traits. Elle s'ouvre et se ferme avec le bouton **PAN** du HUD du jeton.

## Ce qu'elle dessine

- Le **maître du PAN** (commlink, cyberdeck, console de rigger) est relié au jeton ; ses **esclaves** sont reliés au maître _(Livre de base p. 233-234)_. Le maître porte un second anneau fin.
- Un appareil **allumé et utilisé hors de tout PAN** (une arme dégainée, un équipement actif) est une icône à lui seul, reliée directement au jeton. Un appareil éteint qui n'appartient à aucun PAN n'est pas une icône.
- **Trait plein** : sans fil actif. **Pointillé** : mode silencieux. **Gris** : hors ligne.
- Un esclave passe en silencieux quand son maître l'est _(Kill Code p. 39)_. Un **maître hors ligne ne transmet rien à ses esclaves** : chacun garde son propre mode.
- Au survol : le nom de l'appareil et son mode.

## Drones et décor

- **Un drone déployé** n'a pas d'icône en double : la couronne de son rigger trace un trait du maître du PAN jusqu'au **jeton du drone**, où qu'il soit sur la scène. La couronne du drone, elle, montre son propre appareil et un trait qui **remonte vers le jeton de son rigger**. Les traits suivent les deux jetons quand l'un ou l'autre se déplace. Un drone asservi passe en silencieux quand le maître de son rigger l'est _(Kill Code p. 39)_.
- **Un appareil de décor** (porte à maglock, caméra, tourelle…) est un acteur « Appareil » posé sur la carte. Sur sa fiche, le champ **Asservi à** choisit son maître : un **serveur** du monde, ou l'appareil maître (commlink, cyberdeck, console de rigger) d'un personnage. Sa couronne trace alors un trait vers le jeton du maître, et la couronne du maître un trait vers chacun de ses appareils de décor.
- **Un serveur n'a ni plafond ni distance** : il asservit autant d'appareils qu'il veut _(Livre de base p. 234)_. Un commlink ou un cyberdeck en asservit au plus son indice × 3 _(Livre de base p. 234)_ ; les appareils de décor comptent dans ce total.
- Le trait vers le maître se montre avec l'appareil d'où il part : une porte en mode silencieux que le joueur ou la joueuse n'a pas repérée ne se trahit pas par son trait.
- Un maître dont le jeton n'est pas sur la scène (un serveur sans jeton) apparaît comme une icône dans la couronne.

## Icônes

Chaque appareil prend l'icône de sa catégorie. Les 27 icônes sont livrées avec le système, dans une couleur par famille :

- **vert, les appareils** : commlink, cyberdeck, console de rigger, arme, armure, implant oculaire, implant auditif, implant de réflexes, autre implant, drone, véhicule, autre appareil ;
- **orange, le décor** : caméra, maglock, porte, capteur, tourelle, ascenseur, éclairage, terminal ;
- **cyan, la Matrice** : persona, serveur, CI, sprite, agent, fichier ; et la **mark**, en violet.

L'icône n'a pas de cadre : c'est la couronne qui dessine le disque autour, et la couleur de son anneau dit le mode de l'appareil. Hors ligne, l'icône s'assombrit.

### Une icône à soi

Sur la fiche d'une arme, d'une armure, d'un implant, d'un appareil, d'un équipement ou d'un véhicule, l'onglet de configuration porte un champ **Icône du PAN**. Le propriétaire de l'objet (ou le MJ) y choisit une image ; elle **remplace l'icône générique** dans la couronne. L'image **suit l'objet** : copié sur un autre personnage, glissé dans l'onglet Objets puis redonné, il garde son icône. Champ vide : l'icône générique revient. Une image introuvable laisse place à l'icône générique de la catégorie.

Pour l'instant, l'icône se choisit sur la fiche ; le menu de la couronne la proposera aussi.

### Remplacer toute une série (MJ)

Les icônes génériques se remplacent par catégorie depuis un module ou une macro de monde : `CONFIG.SR5.panIcons = { weapon: "chemin/vers/mon-arme.webp" }`. Une catégorie absente garde l'icône du système.

## Qui voit quoi

Un réglage de monde, **Visibilité des couronnes de PAN**, offre deux choix.

### Règles du livre (par défaut)

_(Livre de base p. 236-238)_

- Le propriétaire voit toujours tout son PAN, même hors ligne.
- Le MJ voit tout.
- Les autres, à condition d'avoir eux-mêmes un commlink ou un deck allumé, voient :
  - les appareils **sans fil actif à moins de 100 m** de leur antenne ;
  - les appareils qu'ils ont **markés**, à toute distance ;
  - les appareils qu'ils ont **repérés** par Perception matricielle (le report automatique de la Perception viendra plus tard).
- Un appareil **hors ligne** n'est vu que de son propriétaire et du MJ. **Une mark ne fait pas voir un appareil hors ligne**, et elle ne sert à rien sans antenne allumée.
- Sans commlink ni deck allumé, le joueur ou la joueuse ne voit que sa propre couronne.
- Celui qui regarde est le jeton contrôlé, sinon le personnage assigné.

### Le MJ décide

Le joueur ou la joueuse ne voit que **sa propre couronne** et les appareils que **le MJ a dévoilés**. Ni la distance, ni les marks, ni le repérage n'entrent en compte.

## Menu

Un clic sur une icône ouvre autour d'elle un **menu radial**. Ce qu'il propose dépend de qui regarde (le jeton contrôlé, sinon le personnage assigné). On le ferme avec Échap ou d'un clic ailleurs.

### Les actions matricielles (attaquant)

Sur l'appareil d'un autre, le menu liste les actions matricielles qui visent un appareil _(Livre de base p. 238-245)_ : Perception matricielle, Hacker à la volée, Passer en force, Pic de données, Fureter, Imiter un ordre, Contrôler un appareil, Formater un appareil, Rebooter un appareil, Inverser les entrées/sorties, Effacer une mark, et Déni de service _(Kill Code p. 43)_. S'y ajoutent Plonger dans un véhicule interfacé sur un drone ou un véhicule, et, sur le maître du PAN, qui représente le persona _(Livre de base p. 236)_ : Traquer une icône, Planter un programme et Détraquer _(Kill Code p. 43)_.

Une action est **grisée** quand elle ne peut pas partir, et sa raison s'affiche au survol :

- il manque des marks sur l'appareil (« Marks requises : 3 (posées : 1) ») ; une action de propriétaire en demande 4, plus que personne ne peut en poser _(Livre de base p. 238)_ ;
- pour **Imiter un ordre**, la mark se compte sur l'icône du propriétaire (le maître du PAN), pas sur la cible _(Livre de base p. 241)_ ;
- le personnage n'a ni commlink ni deck allumé ;
- l'action manque à la fiche, ou demande la Résonance.

**Contrôler un appareil** reste ouvert : ses marks dépendent de l'action faite à travers l'appareil _(Livre de base p. 239)_.

Un clic sur une action lance **le test habituel du système**, avec sa fenêtre de jet : le jeton porteur est ciblé, et l'appareil est déjà choisi. À la défense, le MJ n'a plus à choisir l'appareil visé : c'est l'attaquant qui l'a choisi sur la couronne (décision de DjamZ). Un jet lancé depuis la fiche garde la fenêtre de choix habituelle à la défense. Une mark posée sur un esclave l'est aussi sur le maître, comme avant.

### Le propriétaire

Sur ses propres appareils, le propriétaire trouve :

- **Passer en sans fil actif / en mode silencieux / hors ligne**. Entrer en mode silencieux ou en sortir coûte une **action simple** en combat _(Livre de base p. 236)_ ; couper ou rallumer le sans fil coûte ce qu'il coûte sur la fiche. Le mode silencieux posé ici est celui de l'appareil seul. Sur le maître du PAN, le mode silencieux est celui du personnage (la case de la fiche), et la mise hors ligne se fait depuis la fiche, qui gère le choc d'éjection en RV.
- **Libérer du PAN** sur un esclave, ou **Asservir à** son commlink ou son deck sur un appareil libre, dans la limite d'Indice × 3 _(Livre de base p. 233)_.

Hors combat, rien n'est décompté.

### Dévoiler un appareil (MJ)

Le menu du MJ porte toujours **Dévoiler à toute la table** ou **Ne plus dévoiler**, avec au survol l'état du moment (vu ou non par au moins un joueur ou une joueuse). Un appareil dévoilé est visible de toute la table, dans les deux réglages, même hors ligne ou loin. Seul le MJ peut dévoiler. Sans jeton contrôlé, le MJ n'a que cette entrée ; s'il contrôle un jeton, il a aussi les actions ou les entrées de propriétaire de ce jeton.

### Pour un module

`game.sr5.panCrown.rollMatrixActionOn(acteur, "hackOnTheFly", {targetTokenId, targetUuid})` lance la même chose qu'un clic du menu.

## Ce que le MJ voit en plus

Un **contour violet** entoure, chez le MJ seulement, les icônes qu'aucun joueur ni aucune joueuse ne voit. Le calcul se fait depuis le personnage assigné de chacun et depuis les jetons de la scène qu'ils possèdent.

## Les marks de l'observateur

Une icône que l'observateur a markée porte au-dessus d'elle **un petit losange violet par mark** (l'icône « Mark » de la série). Il ne s'affiche que chez celui ou celle qui a posé la mark _(Livre de base p. 238)_ ; le MJ ne le voit que s'il contrôle le jeton qui l'a posée. Une mark posée sur un esclave l'est aussi sur le maître, qui porte donc lui aussi son losange.

## Limites connues

- La couronne d'un jeton n'est visible que si le jeton lui-même l'est (vision des jetons, brouillard).
- Le repérage par Perception matricielle et le moniteur obtenu par Perception viennent avec les prochains lots.
- Quand la couronne d'un rigger et celle de son drone sont ouvertes ensemble, deux traits presque parallèles relient les deux jetons (un par couronne) ; de même pour une porte et son serveur.
- Le rattachement d'un appareil de décor aux zones d'un serveur et au bâtiment vient avec le module Matrice v1.
- Le mode silencieux d'un appareil, posé depuis le menu, compte pour la couronne (trait pointillé, visibilité) mais ne se voit pas encore sur la fiche de l'objet : cela vient avec le lot du mode par appareil.
- Le bouton « Poser une mark » d'une défense perdue reste chez le MJ (ou le propriétaire de la cible), comme pour un jet lancé depuis la fiche.
- Les catégories du décor et de la Matrice (caméra, porte, serveur, CI…) n'apparaissent encore que comme icône choisie sur un objet : les jetons de décor et les icônes de la Matrice viendront avec leurs lots.
