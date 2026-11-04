# Matrice : IA, appareils et véhicules

Ce que l'alpha automatise pour les intelligences artificielles, les appareils détruits et les véhicules asservis. Les pages citées sont celles du Livre de base (SR5) et de _Data Trails_ (DT). _(depuis la djamz.9)_

## Les IA

Une IA est une fiche de personnage dont la **Profondeur** est active.

### Programmes actifs : un plafond

Le livre ne fixe aucun plafond propre aux IA ; le meneur a tranché :

- **IA chargée sur un appareil** : au plus **Profondeur × 2** programmes actifs, et jamais plus que les emplacements de l'appareil — le plus petit des deux.
- **IA hors appareil** : **aucun** programme. « Une IA sans appareil […] ne peut charger aucun programme » _(DT p. 157)_. La fiche l'indique.

Dépasser le plafond n'est pas bloqué : la fiche affiche un avertissement (« Plafond de programmes actifs dépassé ») et le meneur arbitre.

### Changer d'appareil : les marks restent derrière

Quand une IA se charge sur un autre appareil, les marks posées sur elle **restent sur l'ancien appareil** (ou sur l'ancien persona). Elles ne sont ni transférées, ni effacées, et le nouvel appareil n'en porte aucune. C'est une façon de fuir propre aux IA (décision du meneur).

Si l'IA redevient sans appareil, elle **retrouve** les marks restées sur son ancien persona.

Se charger ne redémarre rien ; pour remettre sa Surveillance à 0, l'IA redémarre ensuite l'appareil _(DT p. 157)_. Seul un redémarrage (par un hacker ou par l'IA elle-même) touche aux marks.

### Hors appareil

- **Défense** : la Volonté ou l'Intuition, selon le réglage de monde **IA hors appareil : attribut de défense** (par défaut, la plus haute des deux) — y compris contre une CI _(DT p. 157)_. _(Depuis la djamz.13.)_ Le bouton de défense d'une attaque de CI fait défendre l'IA visée, même quand le joueur ou la joueuse possède aussi un autre personnage.
- **Pas de verrouillage de connexion** _(DT p. 157)_ : le programme Verrouillage ne propose pas de bouton contre elle, et aucune CI ne la verrouille. _(Depuis la djamz.11.)_
- **Pas de redémarrage** : il n'y a rien à redémarrer. Le bouton disparaît ; l'IA doit d'abord se charger sur un appareil _(DT p. 157)_.
- **Actions matricielles : toujours par Émuler** _(DT p. 157 et 159)_. Sans appareil, l'IA n'a ni Attaque, ni Corruption, ni Traitement de données, ni Firewall. L'onglet Matrice liste pourtant ses actions comme celles d'un decker ; la limite s'y lit « Émul. ≤ X » (X = Profondeur).
  - Au clic, la fenêtre de jet impose Émuler, avec un indice proposé à la Profondeur et réglable de 1 à la Profondeur.
  - L'indice devient la limite. La réserve perd (indice / 2, arrondi au supérieur) dés.
  - La Surveillance monte de l'indice, une fois par jet.
  - **Règle Maison** : le réglage de monde « Émulation des IA : moitié de l'indice au Score de Surveillance », onglet Matrice, décoché par défaut, réduit cette hausse de moitié, arrondie au supérieur (aussi les succès quand la Chance repousse les limites). _(Depuis la djamz.15.)_
  - La case **Action légale**, décochée par défaut, annule cette hausse : émuler pour une action légale ne fait pas monter la Surveillance _(DT p. 157)_.
- **Pas d'action de Profondeur** : « Redéfinir la propriété » n'apparaît pas, car il faut être chargée sur l'appareil visé _(DT p. 159)_.
- **Pas d'Effacer une signature matricielle** : ce test demande la Résonance _(SR5 p. 240)_. La ligne n'apparaît pas pour une IA ni pour un décker, sur un appareil ou non, et Émuler ne la rend pas possible. _(Depuis la djamz.11.)_

### Appareil grillé : l'IA est dissipée

Une IA partage le moniteur matriciel de son appareil. Quand il est plein, l'appareil grille et l'IA est **dissipée** : elle reçoit le statut Mort, sans carte de choc d'éjection _(DT p. 161)_. Le dommage peut venir d'un joueur ou d'une joueuse : le meneur connecté applique le statut.

Le cœur plein dissipe aussi l'IA, sur un appareil ou hors appareil.

### Résoudre une dissipation

_Depuis la djamz.11._ Dès qu'une IA reçoit le statut Mort, le meneur reçoit une carte (visible de lui seul), **« Dissipation de … »** _(DT p. 161)_. Rien n'est appliqué d'office : le meneur clique **Résoudre la dissipation**, vérifie le surplus, puis lance.

- **Le surplus** : les cases de dommages au-delà du moniteur. La carte le propose d'après l'attaque, mais **le meneur le vérifie** : c'est lui qui le confirme dans la fenêtre.
- **La réserve**, lue sur la fiche au moment du jet :
  - IA hors appareil : **Volonté + Profondeur** ;
  - IA sur un appareil qui n'est pas brické : **Volonté + Firewall + Profondeur** ;
  - appareil brické : **Volonté + Profondeur**, et l'**indice d'appareil** s'ajoute à l'Essence à résister. Le livre dit que l'IA doit « également » résister à cette perte ; le système l'ajoute au surplus.
- Une case « dés en plus ou en moins » sert pour HELLO WORLD ! (+1 dé par niveau, _DT p. 153_) ou toute autre aide.
- **Ce qui est appliqué** : 1 point d'Essence toujours perdu, plus 1 par point non résisté (l'Essence ne descend pas sous 0) ; 1 point de Profondeur perdu (jamais sous 1). La carte de résultat va au meneur et au joueur ou à la joueuse qui possède l'IA.
- **Ce qui reste au meneur**, comme la carte le rappelle : retirer un programme avancé choisi au hasard (jamais réappris), donner un trait de Fragmentation si de l'Essence a été perdue (une fois par événement). À 0 d'Essence, l'IA est détruite.
- **Griller la Chance pour fuir** : avant de résoudre, l'IA peut griller 1 point de Chance pour sauter sur une grille et échapper à la dissipation (elle perd quand même un programme avancé). Dans ce cas, le meneur ne résout pas la carte.

Seul le meneur actif peut résoudre la carte, et une fois seulement : le bouton disparaît ensuite. Un second statut Mort posé sur une IA déjà dissipée n'ouvre pas de seconde carte. Quand le surplus a été calculé par le poste d'un joueur ou d'une joueuse, la fenêtre le dit.

## Appareils

- **Un appareil ne grille que quand son moniteur matriciel est plein** _(SR5 p. 229)_. Jusqu'ici, la première case suffisait.
- **Choc d'éjection** : un hacker en RV dont le deck grille est éjecté et reçoit sa carte de choc d'éjection _(SR5 p. 229 et 231)_. _(Depuis la djamz.11.)_ Il en va de même pour toute sortie de RV sans repasser d'abord en RA : voir [Fiche de personnage](Fiche-de-personnage).
- **Se débrancher sous verrou de lien** _(SR5 p. 244 et 246)_ : le meneur clique **Résistance à la déconnexion** sur la carte du personnage, et chaque verrou se compare au même jet ; seuls les verrous battus partent. _(Depuis la djamz.11.)_ Les succès comptés sont ceux des dés de la carte, dans la limite de la réserve « Se débrancher » de la fiche et du Firewall. Une carte qui n'a pas été lancée par le ou la propriétaire du personnage, ou qui vient d'une autre action, ne lance rien : un avertissement le dit. Seul le **MJ actif** lance la résistance, et **une seule fois par carte**. Si la carte indique **Repousser les limites**, la poussée n'est retenue que si la fiche montre de la Chance dépensée, et le MJ l'accorde ou non dans une fenêtre qui affiche les deux résultats : avec la poussée (réserve plus Chance, sans plafond de Firewall) et sans elle. _(Depuis la djamz.11.)_
- **Appareil supprimé entre l'attaque et le clic** : la défense, la résistance ou les dommages ne partent pas, avec un avertissement. Les dommages ne retombent plus sur un autre appareil.
- **Bandeau « Deck non configuré »** _(SR5 p. 229)_ : dans l'onglet Matrice, un bandeau rouge s'affiche au-dessus de la collection d'attributs tant qu'une valeur du cyberdeck actif n'est pas posée sur Attaque, Corruption, Traitement de données ou Firewall. Un attribut non assigné vaut 0, et la Limite qui en dépend aussi. Glissez les valeurs sur les attributs : le bandeau disparaît quand les quatre sont posées. Il ne configure rien lui-même. Le glisser fonctionne aussi sans scène affichée, de même que l'échange de deux attributs déjà posés.

### Type de serveur

Sur la fiche d'un acteur « Appareil » de type serveur, le champ **Type de serveur** _(Kill Code p. 48-52)_ choisit : données, industriel, destination, obsolète, hors ligne ou renégat. **Aucun** (par défaut) garde la saisie manuelle, comme avant. Un serveur sans type que le MJ n'a jamais arrangé (aucune valeur posée) ne reste plus à quatre attributs à 0 : il reçoit l'ordre par défaut du livre, Attaque I, Corruption I+1, Traitement de données I+2, Firewall I+3 _(Livre de base p. 248)_, avec une ligne dans la bulle de chaque attribut. Échanger deux attributs sur la fiche enregistre cet ordre, qui devient celui du MJ ; un serveur déjà arrangé, même en partie, garde sa saisie. _(Depuis la djamz.13.)_

Un type choisi **remplace** la collection habituelle (indice, +1, +2, +3) par la sienne ; un attribut que le livre mettrait à 0 passe à 1 :

| Type | Attributs (I = indice) |
|---|---|
| Données, industriel _(p. 49)_ | I, I+1, I+2, I+3, au choix |
| Destination _(p. 50)_ | Traitement de données I+3 ; les autres I−2, I−3, I+2 au choix |
| Obsolète, hors ligne _(p. 52)_ | Traitement de données I−3, Firewall I−2 ; Attaque et Corruption I+1, I+2 au choix |
| Renégat _(p. 52)_ | I à I+3, jusqu'à 3 points déplacés, la somme restant la même |

Les attributs fixés par le type ne s'échangent pas. Ceux « au choix du MJ » se réarrangent en les échangeant sur la fiche, et l'arrangement est gardé tant qu'il reste valable ; changer l'indice ou le type le redistribue dans l'ordre par défaut. La bulle de chaque attribut porte une ligne « fixé par le type » ou « réparti par le type ». Un serveur imbriqué prend le type qu'il imite. Le comportement propre à chaque type (CI, alertes, connexions directes) n'est pas automatisé par le système.

Limite connue : le transfert de points du serveur renégat ne se saisit pas sur la fiche (un arrangement déjà enregistré qui le respecte est gardé).

### Les CI d'un serveur

_(Depuis la djamz.13.)_ Une CI rattachée à un serveur sur sa fiche prend l'**Attaque**, la **Corruption**, le **Traitement de données** et le **Firewall** de ce serveur _(Livre de base p. 249 : « Les CI utilisent les attributs matriciels de leur serveur »)_. Sa limite d'attaque et ses dommages suivent donc l'Attaque du serveur, et la bulle de chaque attribut porte une ligne « Attribut du serveur … ». Quand le serveur change (indice, type, arrangement), ses CI suivent. Une CI sans serveur garde ses propres attributs, comme avant. L'indice de la CI, qui donne sa réserve d'attaque (indice × 2), reste celui de sa fiche : le MJ lui donne l'indice du serveur.

Dans le Mégapack, les 18 modèles par type (indices 3, 6, 9) et le serveur du Grid Guide portent leur type.

### Actions de propriétaire

_(Depuis la djamz.13, lot 19.)_ Posséder une icône vaut quatre marks _(Livre de base p. 238)_ : une action qui en demande quatre (Remonter un rétrolien, Changer son icône, Inviter au markage, Changer de mode d'interface) est réservée au propriétaire, et le propriétaire passe aussi, sans mark, toute action qui en demande moins.

Le système reconnaît comme propriétaire :

- d'un personnage ou d'un PNJ : lui-même, et il possède les appareils qu'il porte ;
- d'un drone, d'un agent ou d'un sprite : le personnage qui l'a déployé, lancé ou compilé ;
- d'un appareil asservi au PAN d'un personnage : ce personnage ;
- d'un serveur, de ses CI et des appareils asservis au serveur : ses **spiders**, que le module Matrice nomme sur le serveur _(Kill Code p. 51 : les spiders sont considérés comme propriétaires du système et commandent ses appareils sans mark)_. Dans la couronne, le spider compte quatre marks sur ces appareils.

Pour tout autre personnage, l'action est **refusée au nom du livre** ; si le MJ a levé la famille Matrice des verrous de règles, elle part et le MJ est prévenu. Quand le système **ne connaît pas** le propriétaire (un appareil sans maître, un drone sans créateur, un serveur dont aucun spider n'est nommé), rien n'est refusé : l'action part et le MJ reçoit un mot pour arbitrer.

Les trois actions sans jet (Changer son icône, Inviter au markage, Changer de mode d'interface) et **Sauter vers une grille** se trouvent dans la liste dépliée des actions matricielles de la fiche : un clic vise la cible unique de l'utilisateur, ou sa propre icône sans cible, compte l'action en combat et l'écrit au chat.

### Sauter vers une grille

_(Depuis la djamz.13, lot 19.)_ Action complexe sans test, vers une grille à laquelle le personnage a accès _(Livre de base p. 235, 244)_ : la fenêtre demande la grille, puis la fiche passe sur elle. Pas de saut depuis un serveur (il faut d'abord le quitter). Sans accès, le saut est illégal : Hacker à la volée ou Passer en force contre la grille, que le MJ oppose ; la fenêtre le rappelle et rien n'est dépensé.

### Recherche matricielle dans un serveur

_(Après la 1.1.6.)_ La Recherche matricielle se lance en **Informatique + Intuition [Traitement de données]** _(Livre de base VO p. 241, Data Trails p. 185, Fragmentation p. 54)_. Le Livre de base VF p. 244 imprime « Logique » : c'est une coquille, que l'errata VF ne relève pas.

_(Depuis la djamz.13, lot 19.)_ Le type d'information **Protégée ou secrète, cherchée dans son serveur** prend un temps de base d'une minute, quelle que soit l'information _(Livre de base p. 244)_. Le livre ne donne pas de seuil pour ce cas : le système prend 3, celui des données privées (arbitrage à dire comme tel ; le MJ peut l'ignorer).

### Marks des CI lancées dans deux serveurs

_(Depuis la djamz.13, lot 19.)_ Deux copies d'une même CI lancées dans deux serveurs ne mettent plus leurs marks en commun : chaque mark retient le serveur de la copie qui l'a posée, et la CI Détective ne donne ses dés qu'à l'utilisateur légitime de ce serveur _(Kill Code p. 74)_. Les marks posées avant cette version se lisent comme avant.

## Serveurs asservis à d'autres serveurs (« nodes »)

**Règle maison**, hors livre : le Livre de base p. 234 asservit des appareils à un maître, jamais un serveur à un serveur. Le réglage de monde **« Serveurs asservis à d'autres serveurs (« nodes ») »** (onglet Matrice des Réglages Shadowrun) est **décoché par défaut**. Coché :

- la fiche d'un serveur propose, dans **« Maître du PAN »**, les autres serveurs du monde ; ni lui-même, ni un serveur qui remonte déjà jusqu'à lui (pas de boucle) ;
- le serveur asservi s'accroche à la couronne de son maître, comme un appareil de son WAN ;
- en défense matricielle, il se défend avec son maître quand celui-ci est le plus fort, sauf connexion directe, comme tout appareil asservi.

Décoché, rien ne change : un serveur n'a pas de maître. _(Depuis la djamz.13.)_

## Véhicules et drones asservis

- **Indice d'appareil = indice d'Autopilote**, pour tous les véhicules et pas seulement les drones : « les autopilotes ont un indice indiqué par l'Indice d'appareil » _(SR5 p. 271)_. Une voiture asservie ne se défend donc plus avec un indice fixe de 2.
- **Défense matricielle** : la boîte de choix de l'appareil propose aussi les véhicules et drones dont le **sans-fil est allumé** : asservis au PAN, ils se défendent avec le maître ; sinon, avec leur propre indice _(p. 270)_. Un véhicule hors ligne n'est pas proposé. _(Depuis la djamz.12)_ Le défenseur est la cible de l'attaque, quel que soit le jeton sélectionné ; sans cible à soi, c'est le jeton sélectionné, mais jamais celui de l'attaquant : sans défenseur, le bouton refuse avec un message. Les dommages matriciels infligés à une IA s'annoncent par une notification lisible.
- **Bascule du sans-fil d'un véhicule** _(SR5 p. 165 et 167)_ : dans l'onglet Équipement, chaque ligne du bloc « Véhicules & drones » porte l'icône sans-fil, comme les armes et les armures (pleine = allumé, grisée = éteint). Un clic l'allume ou l'éteint et décompte l'action. **Couper** le sans-fil est toujours une action gratuite _(p. 424)_. **Allumer** est gratuit avec une IND, simple sans IND si le réglage « Exiger une IND pour basculer le wifi en action gratuite » est coché _(p. 165 et 167)_ ; toujours gratuit s'il ne l'est pas. Éteint, le véhicule disparaît de la défense matricielle ; rallumé, il y revient.
- **Véhicule briqué** _(SR5 p. 229)_ : quand le moniteur matriciel d'un véhicule est plein, un triangle d'alerte remplace l'icône sans-fil sur sa ligne, comme pour les armures, et son sans-fil est coupé. Il revient quand on retire des cases de dommages.
- **Sans-fil du drone déployé** _(SR5 p. 265-270 : un drone est un seul appareil)_ : au déploiement, le drone reprend l'état sans-fil de son objet véhicule ; au rappel, l'objet reprend celui du drone. Tant que le drone est déployé, c'est lui qui décide : la ligne du véhicule affiche son état, grisé et sans bascule, avec l'info-bulle « Sans-fil géré par le drone déployé ». La fiche du drone porte cet interrupteur dans son bloc Appareil (voir ci-dessous).
- **Drone au sans-fil coupé** _(SR5 p. 424)_ : l'icône sans-fil du bloc Appareil, sur la fiche du drone, le coupe ou le rallume. L'action est décomptée sur le drone : couper est toujours gratuit ; allumer est gratuit si son propriétaire a une IND, simple sinon, quand le réglage IND est coché. Un drone coupé « ne peut plus être hacké par connexion sans fil » : il sort des objets connectés de son propriétaire et de la boîte de défense matricielle, et **aucune action matricielle sans fil** ne peut le viser — action matricielle, attaque de CI (y compris l'explosion de Blue Goo), forme complexe ou action de résonance. Le jet est refusé, avec un message. Seule une **connexion directe** l'atteint encore _(p. 234)_ ; le système ne la simule pas : pour la jouer, le meneur rallume le sans-fil du drone le temps de l'action. _(Depuis la djamz.13.)_ Le **propriétaire du drone** le rallume aussi depuis la fiche, au même coût d'action : le drone peut le faire lui-même _(p. 424)_ et son rigger le joint par connexion directe _(p. 234)_. Les autres joueurs et joueuses ne le peuvent pas. Un drone déployé avant cette version compte comme allumé. _Depuis la djamz.10._
- **Électricité** : un drone court-circuite et encaisse la moitié des dommages physiques en dommages matriciels ; un véhicule, non _(SR5 p. 173)_.

## Brouillage

Brouiller des signaux **ajoute** ses succès à l'indice de bruit _(SR5 p. 239)_ ; il les retranchait. Le brouillage s'applique sur la scène du brouilleur, quelle que soit la scène qu'affiche le meneur.

_(Depuis la djamz.11.)_ Le bruit qu'un brouilleur donne aux autres est **plafonné à sa réserve « Brouiller des signaux »** et à la limite du test, son **Attaque**. La Chance ne relève pas ce plafond : un brouillage poussé qui l'aurait dépassé est corrigé à la main par le MJ. Avec **deux MJ connectés**, seul le MJ actif pose et retire le bruit. Il en va de même pour les gabarits de bruit ou d'environnement, et pour l'action dépensée en se mettant à couvert ou en se relevant.

> ⚠️ Un brouillage lancé **avant cette alpha** garde l'ancien signe jusqu'à son arrêt : arrêtez-le et relancez-le.

### Brouilleur matériel

Le brouilleur acheté _(SR5 p. 443)_ génère un bruit égal à son **Indice d'appareil**. Si cet indice est vide, c'est l'indice de l'objet qui compte.

**Le préparer** : sur la fiche de l'équipement, choisissez le type dans la liste **Brouilleur** :

| Type | Zone touchée | Perte de bruit | Portée |
|---|---|---|---|
| Zone | Cercle autour du porteur, qui le suit | −1 tous les 5 m | Indice × 5 m |
| Directionnel | Cône de 30°, visé à l'allumage | −1 tous les 20 m | Indice × 20 m |
| Crânien | Le porteur seul | aucune | — |

**L'allumer** : cliquez sur l'icône d'antenne, devant le nom de l'objet, dans l'onglet Équipement de la fiche du personnage. Cliquez de nouveau pour l'éteindre.
- Pour un brouilleur directionnel, le cône se pose comme le gabarit d'une grenade : la molette le fait tourner, le clic gauche le pose. Un clic droit annule la visée, et le brouilleur reste éteint.

**Ce qui se passe** : chaque acteur touché reçoit l'effet « Signal brouillé ». Son bruit est recalculé à chaque déplacement d'un jeton. Le brouilleur s'éteint quand :
- on clique de nouveau sur l'icône ;
- on supprime l'objet ;
- on supprime le gabarit du cône.

**Épargner des alliés** : si le mode sans fil de l'objet est allumé, ciblez les jetons à épargner. Cliquez ensuite sur **Épargner les jetons ciblés** dans la fiche de l'objet.
- Un jeton non lié est épargné seul, pas les autres jetons du même PNJ.
- Si l'on coupe le sans-fil, les épargnés subissent de nouveau le bruit.

**Choix du système**, là où le livre se tait :
- **Q1** : le bruit baisse dès la tranche franchie. À 5 m pile, un brouilleur de zone donne déjà 1 de moins.
- **Q2** : le porteur subit son propre brouilleur. Le mode sans fil sert à s'épargner, soi et ses alliés.
- **Q3** : plusieurs brouilleurs s'additionnent sur une même cible, y compris avec l'action Brouiller des signaux.
- **Q4** : le cône directionnel reste là où il a été posé. Il ne suit pas le jeton.
- **Q5** : le brouilleur crânien est automatisé, sur son seul porteur.

Les murs, que la page laisse au meneur, ne sont pas pris en compte : à lui d'ajuster.

## I Am the Firewall

Le bonus « dure jusqu'au début de la prochaine passe d'initiative du hacker » _(Kill Code, p. 43)_ : le système le retire au **début réel** de cette passe, même au tour de combat suivant. Il tombe aussi quand le meneur amène le tour du hacker à la main dans le tracker (tour précédent, ou combattant choisi).

## Flux des technomanciens

_Kill Code p. 99-103 (flux résonants) et p. 145-146 (flux dissonants)._

Un flux est un **trait** (20 karma, jamais doublé après la création). Pour le créer : un objet Trait dont l'onglet Effets porte un **effet système** de catégorie **Cas spécial** et de valeur **Flux : …** (Cyberadepte, Machiniste, Sourcier, Technochaman, Morphinae, Apophénien, Érisien). Un technomancien ne suit qu'un flux : si la fiche en porte deux, le premier compte.

| Flux | Technodrain −2 pour les formes complexes qui visent… | +2 dés pour compiler et décompiler les sprites | Démon |
|---|---|---|---|
| Cyberadepte | le cyberware (nouvelle cible de forme complexe « Cyberware ») | Erreur, Compagnon | la Résonance perdue à cause du cyberware revient, jusqu'à la moitié du grade de submersion (arrondi au supérieur) |
| Machiniste | un appareil | Machine, Généraliste | le persona incarné sert de console de rigger (voir [Rigging](Rigging#technomanciens-riggers)) |
| Sourcier | toutes | — | moitié du grade de submersion (arrondi à l'inférieur) en formes complexes maintenues sans pénalité |
| Technochaman | — (technodrain −2 pour compiler et décompiler) | — | sprites de forme majeure (voir ci-dessous) |
| Morphinae | un serveur ou une CI | Erreur, Généraliste | un point de bruit ignoré par grade de submersion |
| Apophénien | un appareil | Donnée, Généraliste | moitié du grade de submersion (arrondi au supérieur) ajoutée à la Corruption du persona incarné |
| Érisien | un persona | Cracker, Généraliste | moitié du grade de submersion (arrondi au supérieur) ajoutée au Firewall du persona incarné |

Le technodrain réduit se voit sur la fiche de la forme complexe et dans la fenêtre de jet (ligne « Flux »). Tout technodrain a un plancher de 2 _(Livre de base p. 254)_ ; quand un flux le baisse, il descend jusqu'à 1, comme dans l'exemple du livre où un Machiniste résiste à 1 au lieu de 3 _(d'après l'exemple de Kill Code p. 101)_. Cela vaut aussi pour la compilation et la décompilation du Technochaman. _(Depuis la djamz.13.)_ Les +2 dés apparaissent dans la fenêtre de compilation dès que le type de sprite est choisi, et dans celle de décompilation quand le sprite visé est du bon type. Le bruit ignoré par les Morphinae s'ajoute à la ligne Réduction de bruit de la fenêtre de jet. Le grade de submersion est celui de l'onglet Matrice.

**Sprites de forme majeure (démon du Technochaman)** _(Kill Code p. 102-103)_ : la fenêtre de compilation d'un Technochaman, et de lui seul, propose une case **Forme majeure**. Cochée, le technodrain de la compilation est doublé : celui du flux (succès du sprite × 2, −2, jusqu'à 1), puis × 2 (arbitrage : le livre double « la valeur de technodrain à laquelle le technochaman doit résister »). Le sprite compilé porte « Forme majeure » dans son nom et, dans sa description, le pouvoir de son type : Coursier → Freenet, Cracker → Gardien des portes (le tableau du livre l'appelle Sentinelle), Donnée → Supercalculateur, Erreur → Annihilation, Machine → Overdrive, Compagnon → Sacrifice, Généraliste → Co-routine, avec le rappel que l'utiliser consomme toutes ses tâches restantes et le décompile. Mesuré en jeu : Technochaman de Résonance 6, sprite Erreur de niveau 6, technodrain 8 pour 3 succès du sprite (4 sans la forme majeure), 2 pour 1 succès ; sprite créé « Sprite compilé (Erreur, 6, Forme majeure) » avec Annihilation dans sa description. _(Depuis la djamz.13.)_

**Compétences du sprite d'Erreur (arbitrage)** : le système lui donne Informatique, Cybercombat et Hacking, comme le livre anglais _(Core Rulebook p. 259)_. Le livre français _(Livre de base p. 261)_ imprime « Informatique, Guerre électronique, Hacking », la ligne du sprite Cracker, pour le sprite fait pour le combat matriciel ; aucun erratum n'en parle. Sa réserve de compétence se lit « Niveau » et non Logique ou Intuition, comme les tests du livre anglais _(Core Rulebook p. 257 : « Hardware + Level »)_.

### Limites connues

- Les formes complexes propres à chaque flux (Overdrive, Blocage/Verrouillage, Hypertissage, Sprite de compagnie, Heuristique forcée, Nexus de causalité, Pic de dissonance) sont des objets de compendium, pas du code : le système ne réserve pas leur achat au bon flux.
- Morphinae : le livre réduit le technodrain des formes qui « affectent les attributs des serveurs ou des CI » ; le système se fie à la cible de la forme (serveur, CI).
- Technochaman : les pouvoirs de forme majeure se jouent depuis la description du sprite ; aucun n'est automatisé (ni le test d'Annihilation, ni le bonus d'Overdrive ou de Sacrifice, ni la décompilation après usage).
- Cyberadepte : seuls les implants de type Cyberware comptent (pas le nanocyber).
- Hypertissage (Sourcier) se résout à la main : un seul jet pour plusieurs formes.

## Messagerie et appels par commcode

_(Depuis la djamz.13.)_ Le commcode d'un commlink, d'un cyberdeck ou d'une console de rigger (champ de sa fiche) sert désormais à **écrire et appeler** : « Envoyer un message » permet d'envoyer une phrase, une image ou un fichier à quelqu'un dont on connaît le commcode, un paragraphe par IND, et d'ouvrir un canal en temps réel _(Livre de base p. 241)_. Le commcode est l'identifiant de quelqu'un dans ses communications _(p. 215)_.

**Ouvrir la messagerie** : l'icône de bulle à droite du champ Commcode, sur la fiche de l'appareil, ou l'entrée **Messagerie (commcode)** du menu de l'appareil dans la [couronne du PAN](Couronne-du-PAN). Seuls son propriétaire et le MJ la voient. Une touche « Ouvrir la messagerie commcode » existe dans les contrôles de Foundry, **sans touche par défaut** : à chacun et chacune de la choisir.

**La fenêtre** (thème sombre ou clair, selon Foundry) :

- **Messages** : une conversation par correspondant, le plus récent en haut, un compteur de non-lus ; on écrit un commcode (ou un contact du répertoire) pour en ouvrir une. Entrée envoie, Maj+Entrée va à la ligne. Le bouton combiné appelle.
- **Appels** : chez la personne appelée, la fenêtre s'ouvre et sonne ; **Décrocher** ou **Refuser**. Pendant l'appel, on peut taper les répliques du personnage (pour une table à distance, ou pour garder une conversation secrète) ; **Raccrocher** de part et d'autre. Un appel raccroché avant réponse est « manqué ».
- **Répertoire** : les commcodes que le personnage connaît, avec un nom ; un correspondant inconnu s'ajoute depuis sa conversation. Le répertoire est écrit sur le personnage.
- **Interceptions** : voir plus bas.

**Ce qui empêche de communiquer** : un appareil **hors ligne** (sans-fil coupé, _p. 424_), **brouillé** (un brouilleur « bloque les communications sans fil », _p. 443_, ou l'action Brouiller des signaux) ou **hors service** (moniteur matriciel rempli, _p. 229_) n'envoie rien et ne reçoit rien ; la fenêtre le dit et grise la saisie. Un appareil en mode silencieux communique normalement. Le livre ne dit pas ce que devient un message adressé à un appareil injoignable : le système le **garde en attente** et le remet quand l'appareil revient (l'expéditeur voit « En attente »). Un appel vers un appareil injoignable ne sonne pas ; un appel en cours est **coupé** si l'un des deux appareils sort de la Matrice.

**Le MJ voit tout** : chaque message et chaque appel lui est signalé, et la fenêtre **Trafic commcode** (sa touche, ou `game.sr5.commcode.open()`) liste tout le trafic. Il y parle au nom d'un **commcode qu'aucune fiche ne porte** (un M. Johnson sans fiche) : message, appel, réponse aux appels qui lui arrivent. Pour un appareil porté par une fiche, il ouvre la messagerie de cet appareil. Tout passe par le MJ actif, comme les autres registres du système : sans MJ connecté, rien ne part.

**Intercepter et tracer** :

- **Fureter** réussi _(p. 241)_ : la carte de défense porte, pour la hackeuse ou le hacker, le bouton **Intercepter les communications de …**. Le MJ vérifie la mark ; l'onglet **Interceptions** de sa messagerie montre alors les messages et appels envoyés depuis ou vers la cible, avec les commcodes et les appareils des deux bouts, **tant que sa mark reste** sur elle. La mark effacée, l'interception cesse ; une nouvelle mark demande un nouveau Fureter. Pour retrouver un correspondant, Perception matricielle _(p. 241-242)_.
- **Traquer une icône** réussi _(p. 246)_ : la carte de défense porte le bouton **Localiser …**, qui dit en message privé (au hacker ou à la hackeuse et au MJ) sur quelle scène se trouve la cible et la montre sur la carte si c'est la scène affichée.

Mesuré en jeu avec deux clients (MJ et joueuse) : message et réponse, fenêtre ouverte d'elle-même à la réception, message en attente remis au rallumage de l'appareil, appel injoignable, envoi refusé sous brouillage, appel décroché avec répliques, appel coupé par l'extinction de l'appareil, appel manqué, interception refusée sans mark puis accordée, levée quand la mark disparaît, localisation, échange avec un commcode sans fiche, répertoire, entrée de la couronne absente sur l'appareil d'un autre, thèmes sombre et clair. Non mesuré en jeu : le bouton de la carte de Fureter et de Traquer une icône au bout d'un vrai jet (couvert par les tests), la touche des contrôles.

### Messages chiffrés (règle maison)

_(Depuis la djamz.13.)_ Le livre ne connaît pas de chiffrement à clé des messages _(Livre de base p. 241)_ : c'est une **règle maison**, le réglage de monde **« Cryptage des messages commcode (règle maison) »**, **décoché par défaut**. Coché :

- **Chiffrer** : dans une conversation, une rangée **clé** (avec un bouton pour la garder au répertoire, pour ce correspondant) et un **cadenas** à côté du message. Cadenas coché, le message part chiffré à clé tournante (type Vigenère : chaque lettre décalée de la lettre de la clé sous elle, la clé répétée) ; les accents tombent, chiffres et signes restent. Le cadenas est coché d'office quand une clé est gardée pour ce correspondant. Chiffrer, c'est **protéger le message comme un fichier** _(Éditer un fichier, p. 240)_ : le MJ actif lance Informatique + Logique [Traitement de données] de l'expéditeur ou de l'expéditrice, et les succès sont l'**indice** du chiffrement (carte privée pour lui ou elle et le MJ). Le registre ne garde que le texte chiffré.
- **Lire** : l'expéditeur ou l'expéditrice lit son message en clair. Le destinataire voit le chiffré, et le clair dès que sa clé pour ce correspondant est la bonne (casse et accents ignorés) ; une mauvaise clé laisse le chiffré, avec « votre clé ne l'ouvre pas ».
- **Intercepter** : qui Furète la cible voit le chiffré, avec un bouton **Pirater** : comme **Pirater un fichier** _(action complexe, p. 242)_, Hacking + Logique [Attaque] contre indice × 2, les deux jets faits par le MJ actif ; un succès excédentaire montre le clair **à ce pirate seul**. Les succès du chiffrement montent son Score de Surveillance _(p. 233)_.
- **Le MJ** lit toujours le clair, avec la mention « chiffré », la clé, l'indice et qui l'a piraté. Pour un commcode sans fiche, il donne lui-même la clé et l'indice.
- **Énigme de table** : le bouton **Chiffrer un texte** de la fenêtre Trafic commcode (ou `game.sr5.commcode.cipherTool()`) chiffre ou déchiffre n'importe quel texte avec une clé, et peut publier le chiffré dans le chat, sans la clé, pour que les joueurs et joueuses le cassent à la main. Cet outil n'est pas soumis au réglage.

Décocher le réglage retire la clé et le cadenas ; un message déjà chiffré reste lisible par qui en garde la clé. Le même chiffrement se pose sur un [fichier](Fichiers#fichier-chiffré-à-clé-règle-maison).

**Limites connues** : seuls les messages écrits se chiffrent, pas les répliques d'un appel ; la complication du jet de chiffrement ou de piratage n'a pas d'effet ; la Chance ne s'y dépense pas (les jets sont faits par le MJ) ; une limite d'Attaque à 0 (un commlink) est traitée comme « sans limite », comme ailleurs dans le système.

Mesuré en jeu avec deux clients (MJ et joueuse), sur une instance de test : réglage décoché par défaut ; message chiffré envoyé (registre chiffré, clair pour l'expéditrice, carte de l'indice), lu sans clé, avec une mauvaise clé, avec la bonne ; réponse chiffrée envoyée par la joueuse ; interception puis piratage réussi (clair pour le pirate seul, Score de Surveillance 0 → 1) ; vue du MJ ; énigme chiffrée, déchiffrée et publiée ; fichier chiffré lu sans puis avec la clé ; réglage décoché. Non mesuré en jeu : un piratage raté (couvert par les tests), Pirater un fichier sur un fichier chiffré par la carte du test (couvert par les tests).

## Voir aussi

- [Configuration de scène](Configuration-de-scene) — bruit matriciel
- [Réglages du système](Reglages-du-systeme)
- [Tracker d'initiative](Tracker-d-initiative)
