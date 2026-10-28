# Couronne du PAN

La couronne montre le PAN d'un jeton sur la carte : ses appareils sous forme d'icônes, reliés par des traits. Elle s'ouvre et se ferme avec le bouton **PAN** du HUD du jeton, au survol, en permanence ou d'une touche (voir [Ouvrir la couronne](#ouvrir-la-couronne)).

## Ouvrir la couronne

Chacun choisit pour lui-même, dans les réglages du système (réglage **Ouverture des couronnes de PAN**, propre à chaque utilisateur) :

- **Bouton du HUD seulement** : le bouton **PAN** du HUD d'un jeton ouvre et ferme sa couronne.
- **Au survol** (par défaut depuis la djamz.13) : la couronne d'un jeton s'ouvre quand le pointeur passe dessus et se ferme peu après qu'il en est sorti. Elle reste ouverte tant que le pointeur va du jeton à ses icônes. Le bouton **PAN** du HUD la verrouille ouverte.
- **Toujours visible** : les couronnes de tous les jetons visibles restent ouvertes.

Dans les trois cas, le bouton **PAN** du HUD et la touche de la vue RA restent disponibles. Une couronne fermée au bouton du HUD reste fermée jusqu'à la prochaine vue RA.

**Le PAN d'un autre jeton** : un joueur ou une joueuse dont le personnage porte un **commlink, un cyberdeck ou une console de rigger** ouvre d'un clic droit le HUD d'un jeton qu'il ou elle voit sans le posséder ; ce HUD ne porte que le bouton **PAN**, et son propre jeton reste sélectionné. Ce que la couronne montre suit la [visibilité des couronnes](#qui-voit-quoi). _(Depuis la djamz.13.)_

**Pendant un déplacement**, la couronne du jeton qui bouge se **replie**, puis se **rouvre** là où il s'arrête (en se déployant depuis le jeton aux ambiances Sobre et Spectaculaire). Les couronnes des jetons immobiles restent ouvertes, et leurs traits suivent le jeton qui bouge. _(Depuis la djamz.13.)_

### Vue RA

Une touche affiche d'un coup les couronnes de **tous les jetons visibles**, chacune montrant ce que celui qui regarde a le droit de voir. Par défaut c'est **M** (libre dans le cœur de Foundry et dans le système) ; elle se change dans **Configurer les contrôles**, ligne « Vue RA : couronnes de PAN ».

Le MJ a aussi un **bouton** dans les outils des jetons, à gauche : **Afficher tous les PAN de la carte (vue RA)**. Il s'allume et s'éteint avec la touche. _(Depuis la djamz.13.)_

Le réglage **Touche de la vue RA**, propre à chaque utilisateur, choisit son comportement :

- **Bascule** (par défaut) : un appui affiche les couronnes, un second les masque ;
- **Maintien** : elles restent affichées tant que la touche est enfoncée.

La touche ne réagit pas quand on écrit dans un champ de texte (chat, fiche, fenêtre).

## Ambiances

Chacun règle l'animation des couronnes selon sa machine, dans les réglages du système (réglage **Ambiance des couronnes de PAN**, propre à chaque utilisateur) :

- **Statique** : la couronne sans aucune animation, et sans aucun calcul par image.
- **Sobre** (par défaut) : la couronne se déploie depuis son jeton en une demi-seconde, et des impulsions courent le long des traits (sauf vers un appareil hors ligne).
- **Spectaculaire** : en plus, un halo sous les icônes, un scintillement de temps en temps, et une **pluie de code** au-dessus des couronnes ouvertes **une à une** (bouton du HUD ou survol), jamais sur la vue RA ni en « Toujours visible ». La pluie est bornée à 400 caractères sur toute la carte.

Le MJ fixe un **plafond** pour la table (réglage de monde **Plafond d'ambiance des couronnes de PAN**, Spectaculaire par défaut) : dans les réglages d'un joueur ou d'une joueuse, les niveaux au-dessus du plafond sont grisés, et un choix plus riche déjà fait est ramené au plafond.

La couronne reste **statique**, quel que soit le réglage, si le système du joueur ou de la joueuse demande de réduire les animations (option d'accessibilité de Windows, de macOS ou du navigateur), ou si le **mode de performance** de Foundry est « Faible » (Configurer les réglages, Cœur).

Les icônes, les marks, le moniteur et le contour jaune du MJ sont les mêmes à tous les niveaux, le clic et le survol aussi.

## Ce qu'elle dessine

- Le **maître du PAN** (commlink, cyberdeck, console de rigger) est relié au jeton ; ses **esclaves** sont reliés au maître _(Livre de base p. 233-234)_. Le maître porte un second anneau fin.
- Les traits partent du bord de l'image du jeton ; ceux d'un **petit jeton** (image plus petite qu'une case) partent du **centre de sa case**, pour ne pas s'arrêter avant lui.
- Un appareil **allumé et utilisé hors de tout PAN** (une arme dégainée, un équipement actif) est une icône à lui seul, reliée directement au jeton. Un appareil éteint qui n'appartient à aucun PAN n'est pas une icône.
- **Trait plein** : sans fil actif. **Pointillé** : mode silencieux. **Gris** : hors ligne.
- Un esclave passe en silencieux quand son maître l'est _(Kill Code p. 39)_. Un **maître hors ligne ne transmet rien à ses esclaves** : chacun garde son propre mode.
- Au survol : le nom de l'appareil et son mode. L'appareil d'un drone, d'une caméra ou d'un serveur porte le nom de l'acteur.
- **Une couronne chargée ne se serre pas** : deux icônes gardent toujours entre elles assez de place pour leurs losanges de mark, leur barre de moniteur et le compte des marks. Quand un anneau est plein, un **second anneau** s'ouvre plus loin, légèrement tourné pour que ses traits passent entre les icônes du premier. Les esclaves s'ouvrent en éventail autour du maître, du côté opposé au jeton ; les appareils hors PAN, autour du jeton, du côté opposé au maître.

## Mode des appareils

Chaque appareil sans fil (arme, armure, implant, équipement, appareil, véhicule) a son propre mode : **sans fil actif**, **mode silencieux** ou **hors ligne**. Tout objet de la Matrice peut être passé en mode silencieux par son propriétaire _(Livre de base p. 237)_.

- **Sur la fiche de l'objet**, trois boutons dans l'en-tête : sans fil actif, mode silencieux, hors ligne. Le mode en cours est allumé. Ils n'apparaissent que sur un objet porté par un personnage.
- **Dans les listes de la fiche du personnage**, une icône de mode silencieux s'ajoute à côté de l'icône sans fil, tant que l'appareil est en ligne : allumée quand l'appareil est en silencieux, grise quand il l'est **par son maître**, éteinte sinon.
- **Le coût est celui du menu de la couronne** : entrer en mode silencieux ou en sortir est une **action simple** en combat _(Livre de base p. 236)_ ; couper ou rallumer le sans fil coûte ce qu'il coûte sur la fiche. Hors combat, rien n'est décompté.
- **Héritage du maître** : un esclave passe en silencieux quand son maître l'est _(Kill Code p. 39)_. Sa fiche l'écrit alors : « Silencieux par son maître ». Il peut aussi être mis en silencieux de lui-même. **Hors ligne passe avant tout** : un appareil dont le sans fil est coupé est hors de la Matrice, quel que soit son mode silencieux ou celui de son maître.
- **L'appareil en usage** (le maître du PAN) passe en silencieux par la case **Mode silencieux** du personnage, que ses boutons cochent eux-mêmes : c'est cette case qui porte les **−2 dés à toutes les actions matricielles** _(Livre de base p. 236)_. Sa mise hors ligne se fait depuis la liste de la fiche, qui gère le choc d'éjection en RV.
- **Un véhicule dont le drone est déployé** : le mode se règle sur la fiche du drone ; celle du véhicule l'affiche sans permettre de le changer.
- **Ce que voient les autres** : un appareil passé en silencieux disparaît de la couronne d'un observateur qui ne l'avait pas repéré ; un appareil déjà repéré le reste _(Livre de base p. 236)_.

## Drones et décor

- **Un drone déployé** n'a pas d'icône en double : la couronne de son rigger trace un trait du maître du PAN jusqu'au **jeton du drone**, où qu'il soit sur la scène. La couronne du drone, elle, montre son propre appareil et un trait qui **remonte vers le jeton de son rigger**. Les traits suivent les deux jetons quand l'un ou l'autre se déplace. Un drone asservi passe en silencieux quand le maître de son rigger l'est _(Kill Code p. 39)_.
- **Une console de rigger** est le maître des drones cochés « Asservi » sur leur fiche, sans qu'il faille les ajouter à la liste de son PAN _(Livre de base p. 269)_ : le trait part de la console, et ils comptent dans ses places. Voir [Rigging](Rigging#console-de-rigger-et-autosofts).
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

Comment la catégorie est choisie :

- **Appareil** : commlink, cyberdeck, console de rigger selon son type ; persona incarné et headcase : persona.
- **Implant** : oculaire, auditif, de réflexes (celui qui touche aux dés d'initiative ou à la Réaction), arme implantée = **arme**, le reste = autre implant. **Le bioware, la génétique et les symbiotes ne sont jamais des icônes** : ils n'ont pas de fonction sans fil _(Livre de base p. 462)_.
- **Véhicule** : drone ou véhicule selon son type.
- **Équipement** : un accessoire de vision (compensation anti-flash, vision nocturne, vision thermographique) prend l'**implant oculaire** ; caméra, senseur ou maglock quand son nom le dit (« Micro-caméra », « Senseur (…) », « Maglock ») ; sinon autre appareil.

**Les pastilles de vision** _(depuis la djamz.13)_ : une pièce de vision porte en bas à gauche une petite pastille verte qui dit ce qu'elle fait — **éclair** pour la compensation anti-flash, **lune** pour la vision nocturne, **vagues de chaleur** pour la vision thermographique (lu dans ses effets, sinon dans son nom). Un **implant oculaire** porte en plus, en haut à droite, un **rouage chromé** ; un accessoire n'en porte pas. Ni le fond ni les anneaux ne changent : ils gardent le mode, le maître et le contour jaune du MJ.
- **Acteur** (sa propre couronne, ou dans celle de son maître) : drone ou véhicule, sprite, agent ; un acteur Appareil de type serveur, CI ou maglock prend cette icône. **Un appareil de décor se reconnaît à son nom**, ou à celui de son appareil, en français comme en anglais : caméra, porte, capteur / senseur / détecteur, tourelle, ascenseur, éclairage / lampe, terminal / ordinateur, maglock / serrure. « Porte à maglock » donne le maglock, « Tourelle caméra » la tourelle. Un nom qui ne dit rien donne l'icône « autre appareil » : le MJ lui en choisit une autre (voir ci-dessous).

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
  - les appareils qu'ils ont **repérés** par Perception matricielle (voir [Perception matricielle](#perception-matricielle)).
- Un appareil **hors ligne** n'est vu que de son propriétaire et du MJ. **Une mark ne fait pas voir un appareil hors ligne**, et elle ne sert à rien sans antenne allumée.
- Sans commlink ni deck allumé, le joueur ou la joueuse ne voit que sa propre couronne.
- Celui qui regarde est le jeton contrôlé, sinon le personnage assigné.
- Ce qui est vu se recalcule à la **fin d'un mouvement**, quel que soit le jeton qui a bougé : celui qui regarde, ou un jeton observé (un PNJ qui entre dans les 100 m ou qui en sort). Pendant le mouvement, les couronnes suivent seulement les jetons.
- Un trait vers un jeton **caché par le MJ** (drone, rigger, appareil de décor, serveur) n'est montré à aucun autre joueur ni aucune autre joueuse : Foundry leur cache déjà le jeton. Le MJ le voit toujours, et le **propriétaire** aussi : un rigger dont le MJ cache le jeton du drone garde l'icône de ce drone dans sa couronne _(depuis la djamz.13)_.

### Le MJ décide

Le joueur ou la joueuse ne voit que **sa propre couronne** et les appareils que **le MJ a dévoilés**. Ni la distance, ni les marks, ni le repérage n'entrent en compte.

## Menu

Un clic sur une icône ouvre autour d'elle un **menu radial**. Ce qu'il propose dépend de qui regarde (le jeton contrôlé, sinon le personnage assigné). On le ferme avec Échap ou d'un clic ailleurs.

Les entrées se rangent en deux colonnes arrondies, une ligne chacune, sans jamais se chevaucher : **à droite les actions matricielles**, par **ordre alphabétique**, **à gauche celles du propriétaire** (mode, PAN) puis, un peu à l'écart et bordée de violet, celle **du MJ**. Près d'un bord de l'écran, le menu se décale pour rester entier.

**Le moniteur matriciel** de l'appareil s'affiche sous son nom, au centre du menu, sans ouvrir sa fiche : cases de dommages en rouge et cases restantes (« 7/10 »). Le propriétaire et le MJ voient le vrai moniteur ; les autres, celui que leur Perception matricielle a rapporté, et rien sans elle. _(Depuis la djamz.13.)_ Le propriétaire et le MJ ont de part et d'autre du moniteur **−** et **+** : un clic retire ou coche une case, le menu reste ouvert, jamais sous 0 ni au-delà du moniteur _(Livre de base p. 228)_. Ce sont les mêmes cases que sur la fiche.

**Prendre pour cible** (à gauche, sur toute icône qu'on voit) fait de l'icône la cible de l'utilisateur, comme un clic de ciblage sur un jeton : le jeton qui porte l'appareil est ciblé, et l'appareil est retenu. Les actions matricielles lancées ensuite **depuis la fiche** la visent, appareil compris, sans fenêtre de choix à la défense. Une icône **sans jeton sur la scène** (l'appareil d'un personnage absent, un persona ou un sprite ailleurs) se prend pour cible de la même façon ; les cibles de Foundry sont alors relâchées. L'icône ciblée porte les **flèches rouges** de cible ; **Relâcher la cible** la rend. Cibler un autre jeton fait tomber la cible de la couronne. Elle vit dans le navigateur de l'utilisateur, comme les cibles de Foundry : un rechargement l'efface. Ne pas confondre avec **Cibler un appareil**, l'action de guerre électronique de Rigger 5.0.

### Les actions matricielles (attaquant)

Sur l'appareil d'un autre, le menu liste les actions matricielles qui visent un appareil _(Livre de base p. 238-245)_ : Perception matricielle, Hacker à la volée, Passer en force, Pic de données, Fureter, Imiter un ordre, Contrôler un appareil, Formater un appareil, Rebooter un appareil, Inverser les entrées/sorties, Effacer une mark, et Déni de service _(Kill Code p. 43)_. S'y ajoutent Plonger dans un véhicule interfacé sur un drone ou un véhicule, et, sur le maître du PAN, qui représente le persona _(Livre de base p. 236)_ : Traquer une icône, Planter un programme et Détraquer _(Kill Code p. 43)_.

Quand le monde joue les actions de Rigger 5.0 (réglage « Actions de Rigger 5.0 »), la **guerre électronique** s'y ajoute _(Rigger 5.0 p. 34-35, aucune mark requise)_ : **Cibler un appareil** sur tout appareil ; **Embrouiller l'autopilote** et **Rompre le ciblage** sur un drone, à côté de Plonger, que le drone soit vu dans la couronne de son rigger ou dans la sienne. Leurs effets sont décrits dans [Rigging](Rigging#guerre-électronique).

Une action est **grisée** quand elle ne peut pas partir, et sa raison s'affiche au survol :

- il manque des marks sur l'appareil (« Marks requises : 3 (posées : 1) ») ; une action de propriétaire en demande 4, plus que personne ne peut en poser _(Livre de base p. 238)_ ;
- pour **Imiter un ordre**, la mark se compte sur l'icône du propriétaire (le maître du PAN), pas sur la cible _(Livre de base p. 241)_ ;
- le personnage n'a ni commlink ni deck allumé ;
- l'action manque à la fiche, ou demande la Résonance.

**Contrôler un appareil** reste ouvert : ses marks dépendent de l'action faite à travers l'appareil _(Livre de base p. 239)_.

Un clic sur une action lance **le test habituel du système**, avec sa fenêtre de jet : le jeton porteur est ciblé, et l'appareil est déjà choisi. À la défense, le MJ n'a plus à choisir l'appareil visé : c'est l'attaquant qui l'a choisi sur la couronne. Un jet lancé depuis la fiche garde la fenêtre de choix habituelle à la défense. Une mark posée sur un esclave l'est aussi sur le maître, comme avant.

### Le propriétaire

Sur ses propres appareils, le propriétaire trouve :

- **Passer en sans fil actif / en mode silencieux / hors ligne**. Entrer en mode silencieux ou en sortir coûte une **action simple** en combat _(Livre de base p. 236)_ ; couper ou rallumer le sans fil coûte ce qu'il coûte sur la fiche. Le mode silencieux posé ici est celui de l'appareil seul. Chaque mode dit au survol ce qu'il fait ; celui en cours est grisé et le précise. Sur le maître du PAN, le mode silencieux est celui du personnage (la case de la fiche), et la mise hors ligne se fait depuis la fiche, qui gère le choc d'éjection en RV.
- **Libérer du PAN** sur un esclave, ou **Asservir à** son commlink ou son deck sur un appareil libre, dans la limite d'Indice × 3 _(Livre de base p. 233)_.

Hors combat, rien n'est décompté.

### Dévoiler un appareil (MJ)

Le menu du MJ porte toujours **Dévoiler à toute la table** ou **Ne plus dévoiler**, avec au survol l'état du moment (vu ou non par au moins un joueur ou une joueuse). Un appareil dévoilé est visible de toute la table, dans les deux réglages, même hors ligne ou loin.

**Joueur par joueur** _(depuis la djamz.13)_ : avec le réglage de monde **Dévoilement d'un appareil par le MJ** sur « Joueur par joueur » (onglet Couronne du PAN ; « À toute la table » par défaut), l'entrée devient **Dévoiler à…** : une fenêtre liste les personnages des joueurs et joueuses (personnage attribué, et ceux qu'ils possèdent sur la scène), et le MJ coche ceux à qui il dévoile l'appareil. Les autres ne le voient que par les règles de visibilité du réglage. Un appareil déjà dévoilé à toute la table garde **Ne plus dévoiler**. Revenir à « À toute la table » ignore les coches (elles restent enregistrées sur l'appareil). Mesuré en jeu avec deux clients (MJ et joueuse, réglage « le MJ décide ») : le personnage coché voit l'appareil, le non coché ne le voit pas. Seul le MJ peut dévoiler. Sans jeton contrôlé, le MJ n'a que cette entrée ; s'il contrôle un jeton, il a aussi les actions ou les entrées de propriétaire de ce jeton.

### Pour un module

`game.sr5.panCrown.rollMatrixActionOn(acteur, "hackOnTheFly", {targetTokenId, targetUuid})` lance la même chose qu'un clic du menu.

## Ce que le MJ voit en plus

Un **contour jaune** entoure, chez le MJ seulement, les icônes qu'aucun joueur ni aucune joueuse ne voit. Le calcul se fait depuis le personnage assigné de chacun et depuis les jetons de la scène qu'ils possèdent.

## Les marks de l'observateur

Une icône que l'observateur a markée porte au-dessus d'elle **un petit losange violet par mark** (l'icône « Mark » de la série). Il ne s'affiche que chez celui ou celle qui a posé la mark _(Livre de base p. 238)_ ; le MJ ne le voit que s'il contrôle le jeton qui l'a posée. Une mark posée sur un esclave l'est aussi sur le maître, qui porte donc lui aussi son losange.

## Perception matricielle

_(Livre de base p. 236-237 et 242)_

La Perception matricielle se lance depuis la fiche ou depuis le menu de la couronne (sur l'icône visée).

- **Sur une icône qui n'est pas en mode silencieux**, c'est un test simple : la carte porte aussitôt le bouton **Obtenir des informations (n)**, une information par succès. Une icône à plus de 100 m se repère avec le premier succès.
- **Sur une icône en mode silencieux**, c'est un test opposé (Logique + Corruption) : le bouton apparaît sur la carte de défense, chez l'observateur, avec les succès excédentaires.
- **Sans cible**, seules les questions sur les alentours sont proposées.

Le bouton ouvre la liste complète du livre, et l'on coche au plus autant d'informations que de succès :

- repérer l'icône ; son moniteur de condition matriciel ; les programmes activés sur un persona ; l'indice d'appareil ; le **commcode** ; un attribut matriciel au choix (un appareil n'a que Traitement de données et Firewall, _Livre de base p. 227_) ; le type d'icône ; la grille utilisée ; la dernière action matricielle et quand ; le nombre de marks, sans leurs propriétaires ;
- les icônes en mode silencieux à moins de 100 m ;
- et quatre questions auxquelles **le MJ répond en tapant la réponse** : la date d'édition d'un fichier, une bombe matricielle sur un fichier, la protection d'un fichier et son indice, les icônes silencieuses dans ce serveur.

**Toute information obtenue repère l'icône**, même silencieuse _(Livre de base p. 237)_.

Quand toutes les informations demandées se calculent, **aucune fenêtre ne s'ouvre chez le MJ** : les réponses partent d'elles-mêmes. Le MJ n'a une fenêtre que si une question lui revient (« dans ce serveur », ou une question sur les fichiers posée à une icône qui n'est pas un [fichier](Fichiers) : sur un fichier, le système répond seul) : elle montre les réponses calculées et un champ pour chaque réponse à taper ; pour une carte lancée par un joueur ou une joueuse, elle vaut aussi confirmation (**Envoyer** ou **Refuser** ; un refus laisse le bouton en place). Les réponses arrivent dans un **message privé**, lu par l'observateur et le MJ seulement. Sur la couronne de l'observateur, l'icône repérée devient visible ; si la Perception a lu le moniteur, une **barre** s'affiche sous l'icône, et si elle a compté les marks, un **◇ n** à son côté. Rien de cela n'apparaît chez les autres.

**Le repérage se perd** _(Livre de base p. 236)_ quand l'icône redémarre ou se débranche (pour tous ceux qui l'avaient repérée), quand l'observateur redémarre ou se débranche lui-même (il repart de zéro), et quand l'icône réussit **Se cacher** contre lui.

Le **commcode** se renseigne sur la fiche d'un commlink, d'un cyberdeck ou d'une console de rigger ; vide, la Perception répond « non renseigné ».

**Pour un module** : le hook `sr5.matrixPerceptionInfo` reçoit `{observer, target, choices, answers}` chez le MJ avant sa fenêtre ; un fournisseur (le futur module Matrice v1) remplit `answers.fileEdited`, `answers.fileBomb`, `answers.fileProtection` ou `answers.silentInHost`. Une réponse fournie n'est plus à taper : si toutes le sont, la fenêtre du MJ ne s'ouvre pas.

## Technomanciens

_(Livre de base p. 236, 253, 256 ; Data Trails p. 63 ; Kill Code p. 39 et 107)_

**Le persona incarné est géré par le système.** Tout technomancien (Résonance comme attribut spécial) a son objet « Persona incarné » dans l'onglet Matrice : s'il n'en a pas, le MJ connecté le crée de lui-même (à l'ouverture du monde, à la création de l'acteur, ou quand l'attribut spécial passe à Résonance). Il ne se supprime pas, ne change pas de type d'appareil et ne se donne pas à un autre acteur. Son indice est la Résonance, ses attributs viennent des attributs mentaux ; sa fiche ne laisse rien saisir de cela.

- **Maître et antenne** : le maître de sa couronne est son persona incarné, qui a **sa propre antenne** : un technomancien voit donc les couronnes des autres comme un utilisateur de commlink. Le persona n'existe que tant que le personnage est **éveillé** : inconscient (moniteur Étourdissant ou Physique plein, état « inconscient »), il sort de la Matrice et perd son antenne.
- **Mode silencieux** : comme pour tout persona, par la case de la fiche ou le menu de la couronne, une **action simple**, −2 dés aux actions matricielles _(Livre de base p. 236)_.
- **PAN** : le persona incarné **n'est pas un appareil** et n'a pas de PAN _(Livre de base p. 253)_. Exception, le trait **Fusion avec la matrice** _(Kill Code p. 107)_ : à 2 karma, le persona peut être **esclave** du PAN d'un deck ou d'un commlink (il est alors proposé dans la fenêtre d'ajout au PAN) ; à 8 karma, il est **maître** d'un PAN de Résonance × 3 appareils ; à 10 karma, les deux. Le système lit le trait sur la fiche par ses **effets système** (cas spécial « persona esclave », « persona maître ») ; sinon, la fiche du persona porte un choix **Fusion avec la matrice** à régler à la main.
- **Sous couverture** : un technomancien peut se connecter par un **commlink** ou un deck pour cacher ce qu'il est (RV cold sim, _Livre de base p. 253_ ; il ne peut alors plus se servir de son persona, _Data Trails p. 63_). Il suffit d'équiper le commlink sur la fiche. Les autres voient alors **un utilisateur de commlink ordinaire** : le commlink pour maître, son antenne, rien d'autre. Son persona incarné n'est montré, en gris, qu'au joueur ou à la joueuse et au MJ (avec le contour jaune). Débranché (aucun appareil équipé), de même.
- **Sprites** : un sprite compilé (acteur Sprite dont le créateur est le technomancien) est un **persona à part entière**, avec l'icône « sprite », placé là où se tient le technomancien _(Livre de base p. 256 : pister un sprite mène à son propriétaire)_. Les autres le repèrent selon les règles habituelles (moins de 100 m sans mode silencieux), mais **le trait qui le relie au technomancien n'est montré qu'au joueur ou à la joueuse et au MJ**. Son menu propose les actions visant un persona ; son propriétaire peut le passer en silencieux. Sous couverture ou débranché, ses sprites ne se montrent pas non plus aux autres.

## Limites connues

- Les traits **Fusion avec la matrice** du Mégapack ne portent pas encore les effets système : en attendant, régler le choix sur la fiche du persona.
- Le flux du **Machiniste** _(Kill Code p. 100-101 : le persona incarné sert de console de rigger)_ n'est pas automatisé.
- La couronne d'un jeton n'est visible que si le jeton lui-même l'est (vision des jetons, brouillard).
- La dernière action matricielle n'est connue que pour les actions lancées depuis cette version, et seulement pour un persona (le maître du PAN ou l'acteur lui-même).
- Le moniteur et le nombre de marks dessinés sur l'icône sont ceux du moment de la Perception : ils ne se mettent pas à jour tout seuls.
- Quand la couronne d'un rigger et celle de son drone sont ouvertes ensemble, deux traits presque parallèles relient les deux jetons (un par couronne) ; de même pour une porte et son serveur.
- Le rattachement d'un appareil de décor aux zones d'un serveur et au bâtiment vient avec le module Matrice v1.
- Dans les listes de la fiche du personnage, l'icône du mode silencieux partage la case de l'icône sans fil : l'aide au survol de cette case parle du sans fil.
- Le bouton « Poser une mark » d'une défense perdue reste chez le MJ (ou le propriétaire de la cible), comme pour un jet lancé depuis la fiche.
- Un appareil de décor dont le nom ne dit pas ce qu'il est prend l'icône « autre appareil » ; la fiche d'un acteur Appareil n'a pas encore de champ **Icône du PAN**. L'icône « fichier » est celle des [fichiers](Fichiers), dessinés dans la couronne de leur porteur.
- Dans une couronne très chargée (au-delà de six esclaves), quelques traits du maître vers le second anneau passent au bord du disque d'une icône du premier : les traits sont droits.
- Les actions matricielles du menu ne regardent pas le sans-fil de la cible : elles sont proposées aussi sur un appareil hors ligne ou sur le persona d'un technomancien. C'est au MJ de refuser celles que le livre ne permet pas. **Cibler un appareil** fait exception _(depuis la djamz.13)_ : il n'est plus proposé sur un appareil hors ligne ni sur un persona inactif _(Rigger 5.0 p. 34, « un appareil fonctionnant en sans-fil »)_.
