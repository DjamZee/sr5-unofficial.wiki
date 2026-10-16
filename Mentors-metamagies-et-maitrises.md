# Esprits mentors, métamagies et maîtrises magiques

Ce que le système fait des esprits mentors (Livre de base p. 76, 323-327 ; Arcanes Interdites p. 90-95, 176), des nouvelles métamagies d'Arcanes Interdites (p. 42-45) et de ses maîtrises magiques (p. 30-41).

## Esprit mentor

### Un avantage et un objet

- **L'avantage « Esprit mentor »** (5 Karma, Livre de base p. 76) reste une qualité. C'est lui qui s'achète.
- **Le mentor lui-même** est un objet à part, de type **Esprit mentor**. Il se crée avec le **+** de la ligne « Esprits mentors », dans le bloc Tradition de l'onglet Magie.
- Dans la fiche de la qualité, le champ **Mentor lié** désigne l'objet. On le choisit dans la liste, ou on y glisse l'objet mentor depuis la fiche du personnage.
- Les **bonus, le désavantage et le Masque viennent de l'objet**, jamais de la qualité.

**Dans le Mégapack** _(depuis la djamz.14)_ : il n'y a plus qu'**une** qualité « Esprit mentor », dans Traits > Avantages. Les 54 mentors sont des objets, rangés dans **Magie > Esprits mentors**. Chacun porte les blocs Tous, Magicien et Adepte, son désavantage et le seuil de son test. Les anciennes qualités « Esprit mentor (X) [Magicien] » et « [Adepte] » ont disparu. Les personnages du Mégapack qui suivaient un mentor portent maintenant la qualité et l'objet, reliés. Pour un adepte mystique, la voie est déjà choisie.

**Au Concepteur de personnage** _(depuis la djamz.14)_ : à l'étape Qualités, on ajoute « Esprit mentor… » (5 Karma), puis on choisit le **mentor suivi** dans la liste des objets. L'adepte mystique choisit aussi sa **voie** : Magicien par défaut, ou Adepte (Livre de base p. 324). La fiche reçoit la qualité et l'objet, déjà reliés.

Dans l'onglet Effets de l'objet, chaque effet a un **bloc** :

- **Tous** : s'applique à tout Éveillé qui suit ce mentor.
- **Magicien** : s'applique aux magiciens et magiciens spécialisés.
- **Adepte** : s'applique aux adeptes.
- **Désavantage** : malus permanents, par exemple −2 aux sorts de Combat pour la Colombe.

Les bonus « +2 si… » (en extérieur, sorts de transformation, esprits de l'Air…) peuvent être cochés **Circonstanciel**. Ils sont alors proposés en case dans la fenêtre du jet : catégorie de sorts, Drain, type d'esprit d'une invocation, d'un lien ou d'un bannissement.

### Règles appliquées

- **Un seul mentor** : seul le premier compte, et la fiche signale les suivants (Livre de base p. 76).
- **Magie à 0** : le mentor est **inerte**, désavantage compris, et la fiche l'indique (Livre de base p. 324). La perte de Magie due à l'Essence des implants est prise en compte.
- **Adepte mystique** : il choisit **une fois pour toutes** la voie Magicien ou Adepte, dans le champ « Voie de l'adepte mystique » de l'objet. Tant qu'elle n'est pas choisie, aucun bloc Magicien ou Adepte ne s'applique, et la fiche affiche « adepte mystique, choisir la voie du mentor ».
- **Points de pouvoir offerts** : le champ « PP offerts » s'ajoute au maximum de points de pouvoir de l'adepte. Le pouvoir lui-même se pose à la main.
- **Résister au désavantage** : le bouton dé de la ligne du mentor lance un test contre le seuil du mentor. Le test se fait avec **Charisme + Volonté** (Livre de base p. 325), ou les deux attributs choisis sur l'objet : Volonté + Intuition pour Chaos et Oracle, Charisme + Intuition pour le Conciliateur (Grimoire des Ombres p. 200-201). La carte de chat dit si le désavantage est surmonté.

### Avertissements de la fiche

- **Avantage Esprit mentor manquant** : un objet mentor sans qualité liée. Il s'applique quand même ; le MJ tranche.
- **Choisir un mentor** : une qualité Esprit mentor qui ne désigne aucun objet.
- **Bonus comptés deux fois** : une ancienne qualité mentor qui porte encore ses effets, à côté d'un objet mentor.

### Vos anciens mentors en qualité sont convertis au chargement

_(Depuis la djamz.14.)_ Quand le MJ ouvre le monde, le système convertit tout seul les personnages qui portent encore une ancienne qualité « Esprit mentor (X) [Magicien] » ou « [Adepte] » avec ses effets :

- la qualité garde sa place sur la fiche. Elle prend le nom « Esprit mentor », perd ses effets et se relie à l'objet mentor X ;
- l'objet est copié depuis le Mégapack actif, complet ou Lite. S'il y a déjà sur la fiche un objet mentor du même nom, c'est lui qui est relié ;
- un adepte mystique reçoit la voie de sa variante, Magicien ou Adepte ;
- le MJ reçoit **une fois** un message chuchoté qui liste les personnages convertis.

Il n'y a aucun bouton à cliquer. Relancer le monde ne refait rien. Une qualité qui ne trouve pas son objet reste telle quelle et fonctionne comme avant : c'est le cas sans Mégapack, ou pour un mentor que le Mégapack n'a pas. Le même message la signale une fois, et la console en garde une ligne à chaque chargement.

L'objet suit le texte du livre. Une ancienne copie de qualité qui portait un effet faux le perd donc à la conversion. C'était le cas d'Andy « Burner » Wu : sa copie de Loup donnait +2 aux sorts de Manipulation, alors que le Loup donne +2 aux sorts de Combat.

On peut toujours convertir ou revenir en arrière à la main. Le MJ lance une macro de script :

```js
game.sr5.convertMentorQualities()
```

Une fenêtre propose **l'acteur sélectionné** ou **tous les acteurs du monde**. Pour chaque ancienne qualité, la macro :

- crée l'objet Esprit mentor avec ses effets, classés selon la variante [Adepte] ou [Magicien] ; les deux variantes d'un même mentor donnent un seul objet ;
- règle la voie d'un adepte mystique quand toutes ses qualités portent la même variante ;
- retire les effets de la qualité, la renomme « Esprit mentor » et la lie à l'objet, **sans la supprimer** ;
- envoie au MJ un résumé chuchoté.

Relancée, elle ne crée rien en double. Pour revenir en arrière :

```js
game.sr5.revertMentorConversion()
```

Cette commande rend à la qualité son nom et ses effets, et supprime les objets que la conversion avait créés. La qualité ainsi rendue n'est plus convertie au chargement : le choix du MJ est respecté.

Les deux commandes existent toutes faites dans le Mégapack : compendium **SR5 - Macros**, dossier **Outils du MJ**, macros **Convertir les esprits mentors** et **Annuler la conversion**. Glissez-les dans votre barre de macros : plus besoin de taper la commande dans la console. Elles sont réservées au MJ : le compendium n'est pas visible du joueur ou de la joueuse, et la commande refuse de toute façon un autre utilisateur. _(Depuis la djamz.12.)_

### Masque du mentor (Arcanes Interdites p. 176)

C'est une règle optionnelle du livre. Le réglage de monde **Masque du mentor** est décoché par défaut. Une fois coché, une case **Masque** apparaît sur l'objet mentor.

- **Magicien** : tous ses Drains −1, sans descendre sous le plancher du livre, qui est de 2 (Livre de base p. 284, 299, 303, 304). Le bouton « Résister au drain (N) » montre déjà la valeur réduite.
- **Adepte** : +1 point de pouvoir.
- **Arbitrage de DjamZ** : un adepte mystique qui a choisi la voie Adepte a, en plus de son +1 PP, le −1 au Drain quand il lance un sort.
- Le seuil « −3 pour remarquer la magie » n'est pas automatisé.

## Nouvelles métamagies (Arcanes Interdites p. 42-45)

Elles se posent comme les autres : un objet Métamagie actif, dont l'effet vise la métamagie avec la valeur « true ».

- **Lancement de sorts structuré** (p. 43) :
  - plus de case « Lancement de sort précipité » ;
  - plus de réactifs à la place de la limite ;
  - la Chance ne lève plus la limite, ni au lancer ni après coup ;
  - en échange, le Drain des sorts est réduit de 1, avec un minimum de 1 et non de 2.
- **Défense harmonieuse** (p. 45) : une réserve de défense contre les sorts égale à Volonté + Magie + grade d'initié. Elle se voit dans le bloc Astral de la fiche (« actuel / max »). **Approximation acceptée** : la réserve est permanente, sans action gratuite pour la déclarer et sans passage en perception astrale.
- **Forme astrale améliorée** et **Astralnaute** (p. 43) _(depuis la djamz.13)_ : le bloc Astral de la fiche d'un magicien affiche la **durée maximale de projection** : (Magie × 2) heures _(Livre de base p. 317)_, plus le grade d'initié avec Forme astrale améliorée (réveil du corps en 1 minute), en **jours** avec Astralnaute (réveil en 24 heures). Le système ne décompte pas le temps passé en projection : la durée est un repère pour la table.
- **Invocation nécrotique précipitée** (p. 44) _(depuis la djamz.13)_ : le Drain d'une invocation vaut toujours deux fois les succès de l'esprit, mais **au moins 4** au lieu de 2, pour un magicien de tradition nécromantique qui connaît la métamagie. L'hôte de l'esprit reste au MJ.
- **Métamagies des infectés** (Dark Terrors p. 169) _(depuis la djamz.13)_ : **Expansion d'Essence** et **Forme de brume améliorée** sont reconnues par la fiche, sans automatisme : le système ne suit ni le plafond d'Essence stockée ni la vitesse en forme de brume.
- **Restent en texte**, faute de quoi les accrocher dans le système : Noble sacrifice, Déflexion harmonieuse, Expansion de l'esprit, Changement de paradigme, Invocation du Tarot.

## Maîtrises magiques (Arcanes Interdites p. 30-41)

Une maîtrise est une **qualité**, qui doit être **active** pour s'appliquer, comme toute qualité. Son niveau est l'**indice** de la qualité. Dans l'onglet Effets, on choisit la catégorie **Maîtrises magiques**, la cible (la maîtrise) et le type **Indice**.

- **Chasseur de mage** (p. 34) : un échange choisi à chaque sort de Combat. La case **Chasseur de mage** de la fenêtre du sort est décochée par défaut. Cochée, elle ajoute +1 au Drain par niveau, et la carte du sort affiche « Contresort adverse −2 × niveau », que le MJ applique : le système n'ajoute pas de lui-même les dés de défense par contresort au test de résistance au sort (la réserve de défense de la fiche se dépense à la main), il ne peut donc pas les retirer non plus.
- **Semeur de mort** (p. 40) : sur les sorts de Combat, VD +1 et Drain +1 par niveau. Les deux sont nommés dans le détail du Drain. Le +1 VD de la version adepte (Coup critique) reste à appliquer à la main. _Corrigé dans la djamz.11 : un adepte ou un adepte mystique qui a la maîtrise aura +1 VD sur ses armes de mêlée, au premier niveau seulement, inscrit dans la VD de l'arme._
- **Illusionniste** (p. 37) : un sort d'Illusion maintenu sans malus par niveau, si sa Puissance ne dépasse pas la Magie. Le champ **Type de sort d'Illusion** de la qualité (Physique ou Mana) limite la dispense à ce type ; laissé vide, il vaut pour les deux.
- **Maître manipulateur** (p. 38) : un sort de Manipulation mentale maintenu sans malus par niveau. **Arbitrage de DjamZ** : dès qu'un sort maintenu, quel qu'il soit, a une Puissance supérieure à la Magie, la maîtrise ne dispense plus aucun sort.
- **Garde du corps arcanique** (p. 36) : la réserve de défense contre les sorts est doublée. La limite « au plus un tiers pour soi » reste à appliquer à la main.
- **Archiviste** (p. 32) et **Spécialiste de la conjuration** (p. 40) : un bonus de Magie qui sert seulement à décider si le Drain est physique ou étourdissant. Pour l'Archiviste, le joueur ou la joueuse saisit comme indice le nombre de paires de connaissances magiques au rang 4 ou plus. Pour le Spécialiste, le +1 ne vaut que pour Invocation, Lien et Bannissement.
- **Maître du lancement de sorts précipité** (p. 38) _(depuis la djamz.13)_ : dans la fenêtre du sort, une case sous **Lancement de sort précipité** le fait **sans majoration du Drain**, une fois par jour et par niveau ; la ligne dit combien d'usages restent (« 1/2 aujourd'hui »). Les usages reviennent un jour de temps de jeu après le premier ; quand il n'en reste plus, la case devient **repos de huit heures pris** : cochée, les usages reviennent et celui-ci compte. L'usage n'est compté que si le sort part en lancement précipité.
- **Électro mage** (p. 35) _(depuis la djamz.13)_ : quand un sort de Combat de ce magicien blesse, la cible perd, après son test de résistance, (succès excédentaires ÷ 2, arrondi au supérieur) points d'Initiative ; la carte de résistance l'indique. Succès excédentaires : au-delà de la résistance pour un sort direct, au-delà de la défense pour un sort indirect.
- **Gourou** (p. 37) _(depuis la djamz.13)_ : la fenêtre du rituel du meneur a une ligne **Gourou : participants ordinaires** ; chaque tranche de (60 ÷ Charisme) participants donne +1 dé et +1 à la limite, au plus le rang de Magie rituelle.
- **Restent en texte** : toutes les maîtrises qui relèvent du jugement du MJ.

## Magie du sang (Grimoire des Ombres p. 89-91, Arcanes Interdites p. 122-130)

_(Depuis la djamz.13.)_ Rien ne paraît pour un personnage qui ne connaît ni **Sacrifice** ni **Cannibalisme**. Ces deux métamagies sont reconnues par leur nom : il suffit que l'objet soit sur la fiche, même copié dans le monde avant cette version.

**Gagner des points de magie du sang.** Quand un magicien du sang inflige des dommages physiques avec une **arme de mêlée**, une carte s'ouvre dans le chat, pour son joueur ou sa joueuse et le MJ. Elle propose deux choix :
- **victime consciente et non volontaire** : 1 point par case ;
- **victime volontaire ou sans Conscience** : 1 point par tranche de 3 cases.

Le taux de la victime non volontaire manque dans le livre français : il est lu dans la VO (_Street Grimoire_ p. 90). Le joueur ou la joueuse choisit ; le MJ reçoit une fenêtre et **accorde ou refuse**. Une blessure ne donne ses points qu'une fois. Les esprits ne sont jamais des victimes. Les points se perdent **après le tour de combat suivant**. Hors combat, ils durent deux tours de combat à l'horloge du monde (6 secondes). La fiche montre les points disponibles, dans le bloc Métamagies.

**Les dépenser au lancement d'un sort.** La fenêtre du sort a une section **Points de magie du sang** :
- **Puissance + (sans Drain)** : la Puissance monte sans hausser le Drain, et peut dépasser le double de la Magie ;
- **Magie + pour le type de Drain** : pour décider si le Drain est physique ;
- **Drain −** : jusqu'à 0, sous le plancher habituel ;
- **Cases que vous vous infligez (magie martyre)** : 3 cases = 1 point, sans test d'addiction. Vos malus de blessures sont ignorés pour ce sort. Les cases sont infligées au lancer. Pour Crachat cramoisi, Feu pyro-hématique et Fouet de sang, la première case donne le point.

La fenêtre ne laisse pas dépenser plus que les points disponibles. Un **sort de Sang** (les 17 d'Arcanes Interdites, au Mégapack) ne se lance pas sans au moins un point dépensé.

**Addiction** _(Arcanes Interdites p. 130)_. Quand des points de sacrifice (ou d'athamé) ont été dépensés, la carte du sort propose un **test d'addiction**. Il est psychologique, d'indice la Magie, de seuil 2, ou 3 si un seul usage a reçu plus de points que la Magie. L'entrée « Magie du sang » s'ajoute aux addictions de la fiche.

**Athamé.** C'est un nouveau type de focus. Le Mégapack en donne un ; le livre ne donne ni prix ni disponibilité. Actif, il ajoute sur la fiche une ligne **Points stockés dans l'athamé** et un bouton **Stocker dans l'athamé**, à utiliser pendant un Rite du sang mené par le MJ.
- Il stocke au plus sa Puissance.
- La moitié des points est perdue 1 semaine, 1 mois et 3 mois après, selon l'horloge du monde (arrondi en faveur de la perte).
- Ses points se dépensent dans la fenêtre du sort comme les autres.

**Cannibalisme** (adeptes). Le bouton de la fiche dépense 3 points par point d'attribut physique. L'effet dure Magie × grade d'initié tours de combat. Si le joueur ou la joueuse coche la dépense de Karma, il dure autant de jours ; il reste alors sur la fiche jusqu'à ce que le MJ le retire, et une dépense de Karma est notée.

**Reste à la table** :
- l'action simple du Cannibalisme ;
- la Saignée de pouvoir, le Festin du prédateur, l'Asservissement de l'âme ;
- les rituels de sang (Rite du sang, Bain de sang, Serments) ;
- l'esprit du Sang ;
- les effets propres à chaque sort de Sang (table de l'Embolie, etc.).

## Parangons des technomanciens (Kill Code p. 112-121)

Le pendant des esprits mentors pour un technomancien. _(Prochaine version du Mégapack, depuis la djamz.13.)_

- **Où** : compendium des objets du Mégapack, dossier **Personnages / Traits (Avantages) / Parangons**. Ce sont des **qualités** nommées « Parangon (…) » : 01 (l'Arbre-Monde), Architecte, Archiviste, Black Hat, Contremesure d'Intrusion, Dédalus, Delphe, Pistolero et Sonde _(Kill Code p. 113-115)_.
- **Coût** : 0 Karma. Le livre ne demande ni coût ni rituel, seulement une semaine sans autre parangon _(p. 113)_.
- **Un seul à la fois**, et il ne se voit pas en Perception matricielle. Le membre d'une tribu dont le parrain est un parangon en reçoit les avantages et les inconvénients, sauf s'il a déjà son propre parangon _(p. 121)_ : on lui pose alors la qualité du parangon de la tribu.
- **Ce qui est automatique**, tant que la qualité est active : les bonus et malus permanents sur les actions matricielles (Éditer un fichier, Fureter, Recherche matricielle, Hacker à la volée, Passer en force, Poser une bombe matricielle), les tests de Cybercombat, le Firewall, le Matériel électronique, le tissage, la compilation, l'initiative et la Précision des armes.
- **« En cybercombat »** est lu comme les tests de la compétence Cybercombat : Passer en force, Pic de données, Planter un programme, et les actions de Kill Code Déni de service, Détraquer et Pop-up (Cybercombat).
- **Pistolero** : son +1 en cybercombat et son +1 à la limite des actions d'attaque s'additionnent (lecture littérale). Les actions d'attaque matricielles sont celles dont la limite est l'Attaque ; les attaques physiques reçoivent +1 en Précision.
- **Ce qui reste à la main** : tout ce qui dépend d'une circonstance (en RA, contre une CI, en plongée, dans la Résonance profonde, en connexion directe à un système isolé, sur plusieurs grilles), et la mark supplémentaire de 01. Chaque qualité le dit dans une phrase « Dans Foundry ».
- **Limite du tissage et de la compilation** : le +1 de Delphe au tissage et le −1 de Pistolero à la compilation s'ajoutent au niveau choisi, qui reste la limite de base _(Livre de base p. 252)_. _(Prochaine alpha et prochaine version du Mégapack.)_ Le −1 de « Marqué par la dissonance » à la compilation et à l'inscription _(Kill Code p. 110)_ s'applique de la même façon.
- **La faveur** (perdue, regagnée) est un jugement du MJ : il décoche la qualité tant qu'elle est perdue.

Mesuré en jeu sur un technomancien d'essai, objets créés depuis les sources : Architecte, Éditer un fichier 8 → 9 dés et limite 5 → 6, Fureter 4 → 3 et 4 → 3 ; Delphe, tissage 8 → 9, initiatives 8 → 6 ; Pistolero, Pic de données limite 3 → 5, Précision d'un Ares Predator V 5 → 6, compilation 8 → 6. Sur les cartes de jet : tissage au niveau 5, limite 6 (Delphe +1) ; compilation au niveau 5, limite 3 (Pistolero −1, Marqué par la dissonance −1).

## Arbitrages de DjamZ (2026-10-05)

- **Masque + Lancement structuré** : le Drain d'un sort peut descendre jusqu'à 1. Le supplément prime sur le plancher de 2 du Livre de base p. 284.
- **Adepte mystique en voie Adepte** : il a le −1 au Drain du Masque quand il lance un sort.
- **Maître manipulateur** : la maîtrise est perdue en entier dès qu'un sort maintenu dépasse la Magie.

## Contenu

Le système ne livre aucun compendium. Les mentors d'Arcanes Interdites et ceux des autres livres existent sous forme de données de test, et la conversion du Mégapack fera l'objet d'un chantier séparé.
