# Couronne du PAN

La couronne montre le PAN d'un jeton sur la carte : ses appareils sous forme d'icônes, reliés par des traits. Elle s'ouvre et se ferme avec le bouton **PAN** du HUD du jeton.

## Ce qu'elle dessine

- Le **maître du PAN** (commlink, cyberdeck, console de rigger) est relié au jeton ; ses **esclaves** sont reliés au maître _(Livre de base p. 233-234)_. Le maître porte un second anneau fin.
- Un appareil **allumé et utilisé hors de tout PAN** (une arme dégainée, un équipement actif) est une icône à lui seul, reliée directement au jeton. Un appareil éteint qui n'appartient à aucun PAN n'est pas une icône.
- **Trait plein** : sans fil actif. **Pointillé** : mode silencieux. **Gris** : hors ligne.
- Un esclave passe en silencieux quand son maître l'est _(Kill Code p. 39)_. Un **maître hors ligne ne transmet rien à ses esclaves** : chacun garde son propre mode.
- Au survol : le nom de l'appareil et son mode.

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

## Dévoiler un appareil (MJ)

Un clic du MJ sur une icône ouvre un petit menu : **Dévoiler à toute la table** ou **Ne plus dévoiler**. Le menu dit aussi si l'appareil est aujourd'hui vu par au moins un joueur ou une joueuse. Un appareil dévoilé est visible de toute la table, dans les deux réglages, même hors ligne ou loin. Seul le MJ peut dévoiler. Ce menu est provisoire : le menu des actions matricielles le remplacera.

## Ce que le MJ voit en plus

Un **contour violet** entoure, chez le MJ seulement, les icônes qu'aucun joueur ni aucune joueuse ne voit. Le calcul se fait depuis le personnage assigné de chacun et depuis les jetons de la scène qu'ils possèdent.

## Les marks de l'observateur

Une icône que l'observateur a markée porte au-dessus d'elle **un petit losange violet par mark** (l'icône « Mark » de la série). Il ne s'affiche que chez celui ou celle qui a posé la mark _(Livre de base p. 238)_ ; le MJ ne le voit que s'il contrôle le jeton qui l'a posée. Une mark posée sur un esclave l'est aussi sur le maître, qui porte donc lui aussi son losange.

## Limites connues

- La couronne d'un jeton n'est visible que si le jeton lui-même l'est (vision des jetons, brouillard).
- Le repérage par Perception matricielle, le moniteur obtenu par Perception, le menu des actions matricielles, le mode silencieux par appareil, les drones et le décor viennent avec les prochains lots.
- Les catégories du décor et de la Matrice (caméra, porte, serveur, CI…) n'apparaissent encore que comme icône choisie sur un objet : les jetons de décor et les icônes de la Matrice viendront avec leurs lots.
