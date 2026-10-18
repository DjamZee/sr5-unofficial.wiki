# Rigging

Ce que le système automatise pour les drones et les véhicules.

## Modes de contrôle, plongée et contrôle à distance

_Livre de base p. 201, 239-240, 267-268, 272, et son errata ; Rigger 5.0 p. 173._

**Interface de rigging.** Tout drone en est équipé d'office : sur sa fiche, la case **Module de rigging** est cochée et grisée. La case ne compte que pour les véhicules, qui ne proposent la plongée que si elle est cochée.

**Câblage de contrôle.** Plonger demande un câblage de contrôle de véhicules _(Livre de base p. 243, 267)_ : le mode **Rigging** n'est proposé que si le personnage qui contrôle le drone en a un, ou l'écho **Possession de la machine** qui en tient lieu (voir [Technomanciens riggers](#technomanciens-riggers)). Sans câblage, il pilote à distance. Un véhicule déjà en mode Rigging garde ce mode sur sa fiche.

**En plongée** (le rigger est en RV), avec un câblage de contrôle de véhicules d'indice N :
- test de véhicule et éperonnage : limite = Maniabilité + 2 (RV) + N ; réserve + N ; +1 dé en hot sim ;
- seuil des tests de pilotage réduit de N, sans descendre sous 1 : la fenêtre de jet l'annonce et la carte l'affiche (« Seuil : 1 (3 −2 : Câblage de contrôle de véhicules) ») ;
- Précision des armes montées + N, et rien d'autre ;
- Perception : limite Senseurs + N ;
- discrétion du drone : Discrétion + Intuition du rigger [Maniabilité + N] ;
- les N dés du câblage ne vont qu'aux **tests de compétences de pilotage** (test de véhicule, éperonnage, et Armes de véhicule, rangée parmi elles), _livre de base p. 149, 200, 268 et 455_ : ni la Perception, ni la discrétion, ni la défense du drone (Réaction + Intuition) ne les reçoivent ; seules leurs limites montent. Le +1 dé du hot sim, lui, vaut pour toutes les actions de véhicule.

**À distance** (commlink ou console comme télécommande) : chaque limite est plafonnée par le Traitement de données de l'appareil qui contrôle : test de véhicule, éperonnage, Précision des armes, Perception et discrétion. La discrétion se lance avec la Discrétion et l'Agilité de la personne qui contrôle, la compétence et l'attribut habituels _(décision de DjamZ)_.

**En autonome** : discrétion = Autopilote + autosoft Furtivité [Maniabilité] ; l'autosoft s'ajoute par son effet (ceux du Mégapack en portent un).

### Limites connues

- Le plafond du contrôle à distance porte sur la limite de la fiche : un bonus de limite ajouté à la main dans la fenêtre de jet peut le dépasser.
- Un test de véhicule lancé depuis la fiche n'a pas de seuil : la réduction se voit sur les tests qui en ont un (défense contre un éperonnage).

## Éjection

_Livre de base p. 203, 229, 231, 268, 271._

Un rigger plongé dans un véhicule ou un drone en est **éjecté** quand :
- le véhicule est **détruit** (moniteur de condition plein) ou **brické** (moniteur matriciel plein) ;
- le commlink ou la console de rigger qu'il utilise est **brické**.

Le rigger subit alors le **choc d'éjection** : VD 6, étourdissants en RV cold sim, physiques en RV hot sim, résistés par Volonté + Firewall (Volonté seule si c'est son appareil qui est brické), avec la désorientation habituelle. La fenêtre de résistance s'ouvre **chez le joueur ou la joueuse** qui possède le rigger, s'il ou elle est connecté(e) ; sinon chez le MJ. Un rigger plongé est toujours en RV, même si sa fiche indique RA : il subit le choc en cold sim. Une IA n'en subit pas _(Data Trails p. 151)_.

Le véhicule passe aussitôt en mode **Autonome** et reçoit l'état **Hors de contrôle** (_Livre de base p. 203_) jusqu'au **début du prochain tour de combat** : l'autopilote reprend alors le contrôle, et un message le dit dans le chat. Hors combat, l'autopilote reprend tout de suite. Un véhicule sans indice d'Autopilote reste hors de contrôle jusqu'à ce que quelqu'un d'autre en prenne le contrôle (changer son mode sur la fiche retire l'état). Si la rencontre se termine avant, l'état tombe avec elle. Un véhicule **détruit ou brické** n'a plus d'autopilote pour le reprendre : le message de l'éjection le dit, et aucun message « l'autopilote reprend le contrôle » ne suit.

Un rigger qui contrôle le drone **à distance** n'est pas éjecté : rien ne se passe pour lui.

**Biofeedback et brick, chez le bon joueur.** La résistance au biofeedback d'un drone touché pendant la plongée (moitié des dommages, _Livre de base p. 268_) s'ouvre chez le joueur ou la joueuse qui possède le rigger, s'il ou elle est connecté(e), et non plus chez le MJ. Quand un joueur ou une joueuse brique l'appareil d'un autre personnage, le navigateur du MJ écrit le brick et envoie le choc d'éjection au joueur ou à la joueuse de la cible : il ne s'ouvre plus chez l'attaquant ou l'attaquante.

### Limites connues

- Le câble arraché (troisième cas du livre) n'est pas connu du système : le MJ passe le véhicule en mode Autonome et lance lui-même le choc.
- Une console ou un commlink **détruit** physiquement (et non brické) n'éjecte pas le rigger : le système ne tient pas de dommages physiques sur les appareils.

## Équipement d'un véhicule

_Rigger 5.0 p. 129, 154-156, 182 ; Livre de base p. 134._

**Équipement d'origine.** Une modification de véhicule a une case **D'origine** (onglet de ses caractéristiques). Une modification d'origine est **gratuite** : elle **ne prend ni emplacement ni Point de Modification** _(Rigger 5.0 p. 191 ; un Steel Lynx neuf garde ses 6 points)_, **ne coûte rien** en plus du véhicule, et ses effets sur les **attributs du véhicule** (Maniabilité, Vitesse, Accélération, Structure, Blindage, Autopilote, Senseurs, Places) ne s'appliquent pas : ils sont déjà dans le profil imprimé _(Rigger 5.0 p. 156)_. Ses autres effets s'appliquent : la case de moniteur d'un bras de drone, par exemple. La liste des modifications du drone signale « (D'origine) ». Les copies d'origine du Mégapack sont reconnues d'elles-mêmes.

**Équipement divers.** Un drone ou un véhicule déployé porte de l'**équipement** (brouilleur, scanner, kit, lampe, commlink), qui n'est pas une modification _(Rigger 5.0 p. 154)_ : on le glisse sur la fiche, il apparaît dans l'onglet Modifications. Il repart avec le véhicule au rappel et revient au déploiement suivant.

**Arme de mêlée.** Un drone accepte une arme de mêlée (onglet Combat), et une monture d'arme la propose. **Montée sur une monture**, elle frappe avec la moitié de la Structure comme Force _(Rigger 5.0 p. 182)_ et le contrôleur lance **Armes de véhicule** _(Livre de base p. 134)_. **Hors monture**, elle est tenue par un **bras de drone**, qui frappe avec la Structure comme Force _(Rigger 5.0 p. 129)_, et le contrôleur lance la compétence de l'arme. Dans les deux cas la **Vitesse** du véhicule s'ajoute aux dommages _(p. 182)_. En autopilote : Autopilote + autosoft de l'arme, comme pour une arme à distance.

**Bras de drone.** _(Depuis la djamz.13.)_ Une modification de véhicule de catégorie Structure a une case **Bras de drone** ; cochée, elle montre deux champs, **Force** et **Agilité**. À 0, le bras a sa valeur de départ : Force = Structure, Agilité = Autopilote ; sinon la valeur indiquée, plafonnée au double de celle du drone _(Rigger 5.0 p. 129)_. Une arme de mêlée tenue hors monture frappe avec la Force du bras, et en autopilote l'Agilité du bras remplace l'Autopilote. Une modification nommée « Bras de drone (Force 6, Agilité 2) », comme celles du Mégapack, est reconnue et lue sans cocher la case. Avec plusieurs bras, le plus fort tient l'arme _(arbitrage : le livre ne dit pas lequel)_.

**Description.** Un drone a un onglet **Bio** avec sa description, reprise de l'objet véhicule au déploiement et rendue à l'objet au rappel. Les liens vers un journal ou un objet (@UUID) y sont cliquables, comme dans toute description d'objet.

**Modifications qui ont un effet.** _(Depuis la djamz.13.)_ Une modification de véhicule a un champ **Effet calculé** (onglet de ses caractéristiques). Laissé vide, le système reconnaît les modifications à leur nom, en français ou en anglais, comme celles du Mégapack. Ce qu'il calcule _(Rigger 5.0 p. 153-173)_ :

- **Remplacement de l'Autopilote / des Senseurs** : l'indice de la modification **remplace** l'Autopilote ou les Senseurs imprimés, au lieu de s'y ajouter ; les autres modifications s'y ajoutent ensuite _(p. 170)_. Un Autopilote 2 avec un Remplacement d'indice 5 vaut 5. D'origine, le remplacement est déjà dans le profil imprimé.
- **Plafond du Blindage** : les modifications **Blindage (standard ou dissimulé)** ajoutent au plus la Structure du véhicule ; l'excédent est retiré par une ligne visible sur le Blindage _(p. 161)_. Le blindage d'origine ne compte pas.
- **Emplacements** : une modification installée au-delà des emplacements libres de sa catégorie est **refusée**, avec un message (« il faut 4 emplacement(s) Électromagnétique, il en reste 3 ») ; de même quand on l'active ou qu'on l'agrandit _(p. 153-154)_. Le MJ peut lever ce refus dans les **verrous de règles** (famille Objets). L'équipement d'origine n'est jamais refusé, et un véhicule déjà au-delà de ses emplacements garde ce qu'il a.
- **Pare-buffle** : les dommages d'un éperonnage montent d'un cran, comme si le véhicule allait une catégorie de vitesse plus vite ; ceux que subit le véhicule qui percute ne changent pas _(p. 164)_.
- **Système de protection des passagers (SPP)** et **Cocon de rigger** : la fiche du personnage a une résistance **Accident** (Constitution + Armure, PA −6, _Livre de base p. 202_). Au jet, le SPP le plus fort des véhicules qu'il pilote (mode manuel) ou dans lesquels il plonge ajoute son indice, et le cocon du véhicule où il plonge ajoute +6 dés _(p. 157, 162)_. Elle se lance de la fiche du personnage, ligne **Accident** du bloc **Résistances** : le MJ, ou le joueur ou la joueuse, clique l'icône des dés quand le véhicule s'écrase ; les bonus du véhicule s'ajoutent tout seuls dans la fenêtre de jet.
- **Senseurs tactiles** : un rigger en plongée gagne +2 dés en Perception (donc au ciblage par senseurs), +1 en Maniabilité, et −2 dés pour résister au biofeedback quand le véhicule est touché _(p. 170)_.
- **Camouflage de la signature** : son indice est retiré au test de ciblage par senseurs de qui verrouille le véhicule ciblé, et au test de Perception de qui le **repère par ses senseurs** _(p. 169 ; Livre de base p. 183)_. Pour la Perception, la fenêtre de jet montre la ligne **Repérer via des senseurs (camouflage de la signature)** quand le véhicule ciblé en porte un : cochée d'office pour un drone ou un véhicule qui regarde (il ne perçoit que par ses senseurs), à cocher pour un personnage qui regarde par des senseurs. _(Depuis la djamz.13.)_
- **Adaptation métahumaine** : un ork ou un elfe aux commandes d'un véhicule non adapté perd 1 dé aux tests de pilotage (test de véhicule, éperonnage, discrétion), un nain ou un troll 2 _(p. 171)_.

Les autres modifications passent par leurs effets (données du Mégapack).

### Limites connues

- Effacer toute la description sur le drone déployé ne l'efface pas de l'objet véhicule : au rappel, une description vide laisse à l'objet la sienne.
- Une fiche dont la disposition a été personnalisée ne reçoit pas d'elle-même les nouveaux blocs (Équipement, Armes de mêlée, Bio) : les ajouter depuis la configuration de la fiche.
- _(Depuis la djamz.13.)_ Le système ne connaît pas les places assises : un personnage est à bord des véhicules qu'il pilote lui-même ou dans lesquels il plonge, et le cocon est celui du véhicule où il plonge _(arbitrage)_. Un rigger plongé dans un drone depuis le cocon de son fourgon reçoit donc le cocon du drone, s'il en a un : le MJ retire la ligne dans la fenêtre de jet.
- L'Adaptation métahumaine ne joue qu'en mode manuel (personne n'est assis aux commandes à distance ou en plongée), et toute adaptation installée lève le malus, quel que soit le métatype pour lequel elle a été faite.

## Console de rigger et autosofts

_Livre de base p. 269-272 ; Rigger 5.0 p. 131._

**Réduction de bruit et Partage.** Sur la fiche du rigger, onglet Matrice, une console de rigger (CCR) équipée affiche ses deux indices, réglés au clic ; leur total ne dépasse jamais l'Indice d'appareil. Avec un commlink ou un cyberdeck équipé à la place, ni l'un ni l'autre ne compte plus.

**Choisir ce que la console partage.** Dans la liste des programmes du rigger, chaque autosoft porte une icône de partage. Le joueur ou la joueuse coche ceux que la console partage, **autant que l'indice de Partage** : au-delà, le système refuse et le dit. Seuls les autosofts partagés **et actifs** arrivent sur les drones.

**Quels drones en profitent.** Un drone reçoit les autosofts partagés s'il est **en autopilote**, **asservi** (case « Asservi » de son mode de contrôle) et contrôlé par un personnage dont la console est équipée. Un autosoft [Modèle] ne sert qu'au drone de ce modèle.

**Dans la couronne du PAN** _(depuis la djamz.13)_. Le maître du rigger, qu'il soit commlink, cyberdeck ou console, est dessiné en maître des drones cochés « Asservi », même s'ils ne figurent pas dans la liste de son PAN : un trait va du maître à chacun, ils passent en silencieux avec lui et comptent dans ses Indice × 3 places _(Livre de base p. 234, 269)_. C'est la case que lit déjà la défense matricielle du drone. Le persona d'un Machiniste fait de même. Les fonctions propres de la console (réduction de bruit, partage des autosofts) restent réservées à la console.

**Une seule manipulation pour asservir** _(depuis la djamz.13)_. Ajouter le drone au PAN depuis la fiche du rigger coche sa case « Appareil asservi » (drone déployé) ; cocher la case sur le drone l'ajoute à la liste du PAN du maître, tant qu'il y reste de la place. Retirer le drone de la liste ou décocher la case défait les deux.

**Un drone qui fait tourner ses propres autosofts n'utilise aucun de ceux de la console**, y compris l'Acquisition de ses armes. Sur la fiche du drone, chaque autosoft de la console est marqué : utilisé (icône pleine), partagé mais écarté (croix : le drone a le sien, n'est pas en autopilote ou n'est pas asservi), ou non partagé.

**Plafond de l'Autopilote.** Un autosoft installé sur le drone tourne au plus à l'indice de son Autopilote (un Acuité 6 sur un Autopilote 3 compte 3, signalé sur la fiche). Un autopilote remplacé (modification **Remplacement de l'Autopilote**, installée et non d'usine) fait plafond à son nouvel indice _(Rigger 5.0 p. 131)_. Partagé par la console, un autosoft garde son indice.

**Changer d'autosoft** : en combat, charger un autosoft (sur la console ou sur le drone), ou n'importe quel programme sur un drone, coûte une **action complexe**. Le décharger reste gratuit.

**Autopilote face à l'imprévu.** Sur la fiche d'un drone en autopilote, onglet Combat, bloc Actions de véhicule : la ligne **Autopilote face à l'imprévu** lance l'Indice d'appareil × 2. Le MJ compare les succès au seuil qu'il juge selon la confusion de la situation ; en cas d'échec, le drone continue ce qu'il faisait ou s'arrête et attend des instructions.

### Limites connues

- ⚠️ **Mise à jour** : jusqu'ici, la console partageait tous ses autosofts actifs. Il faut désormais **cocher le partage** des autosofts voulus, et **cocher « Asservi »** sur les drones.
- En autopilote, le test de véhicule et la défense du drone n'intègrent un autosoft (Manœuvre, Évasion) que si l'objet porte un effet qui le fait : c'est le cas des autosofts du Mégapack, sauf Évasion.
- Le partage et la réduction de bruit sont lus sur la copie du rigger que porte le drone, mise à jour à chaque modification du rigger. _(Depuis la djamz.13 :)_ y compris quand on ajoute, modifie ou supprime un objet du rigger (un autosoft installé sur sa console) ; avant, il fallait rechoisir le contrôleur du drone.

## Essaims

_(Depuis la djamz.13.)_ _Rigger 5.0 p. 35, p. 181._

**Former un essaim.** Sur la console de rigger, un programme de type **Programme de rigging : Essaim** (600 ¥), actif. Sur la fiche de chaque drone (bloc Mode de contrôle), cocher **Asservi** et donner le même **Essaim n°** (0 : hors essaim). Le numéro suit le drone quand on le rappelle puis le redéploie. Un rigger peut avoir plusieurs essaims, un par numéro, dans la limite d'asservissement de sa console (Indice d'appareil × 3).

**Ce qui compte comme un corps de l'essaim.** Un drone du même rigger, du même numéro, asservi, ni détruit ni briqué, **dont le jeton est sur la scène affichée**. Il en faut deux au moins. La fiche du drone dit sous le numéro : « Essaim 1 : 3 drones, +2 aux dés et à la limite », ou pourquoi l'essaim est inactif (programme arrêté, moins de deux drones, drone détruit ou hors de la scène).

**Ce que l'essaim change** _(p. 35)_. Chaque drone de l'essaim prend les valeurs de l'essaim, visibles sur sa fiche avec la ligne « Essaim » :
- **Autopilote** : le plus haut des drones, ou l'Indice d'appareil de la console s'il est plus haut ; **Senseurs** : le plus haut ;
- **Maniabilité, Vitesse, Accélération** : les plus faibles (tout-terrain compris, sauf pour un drone qui n'a pas de valeur tout-terrain) ;
- **chaque autosoft** : le plus haut indice parmi ceux qui tournent sur les drones et sur la console (partagés ou non), y compris l'Acquisition d'une arme. Un drone qui n'a pas l'autosoft le reçoit de l'essaim ;
- **à chaque action** lancée depuis un drone de l'essaim, deux cases cochées dans la fenêtre de jet : **Essaim (3 drones)** en dés et en limite, nombre de drones − 1. Elles ne sont pas proposées pour une défense ni une résistance.

**La perte d'un drone.** Un drone détruit (moniteur de condition plein), briqué (moniteur matriciel plein), qu'on n'asservit plus ou dont on retire le jeton quitte l'essaim **aussitôt**, chez le MJ comme chez les joueurs et joueuses : valeurs et bonus sont recalculés.

**Contrôle de l'essaim** (poursuite, réglage Rigger 5.0, _p. 181_) : le nombre de drones est prérempli avec ceux de l'essaim du véhicule qui lance l'action.

**Dans la couronne du PAN**, chaque drone de l'essaim reste une icône à part, puisque chacun se cible séparément, y compris dans la Matrice. Le survol ajoute « Essaim 1 (3 corps) ».

Mesuré en jeu avec un compte MJ et un compte joueuse : trois Fly-Spy en essaim (Autopilote 4, Senseurs 4, Maniabilité 3, Vitesse 2) ; test de pilotage de l'essaim à 4 + 2 dés, limite 3 + 2 ; Acuité 3 installée sur un seul drone et reçue par un autre ; un drone détruit par le MJ, l'essaim passe chez la joueuse à 2 drones (Senseurs 3, Vitesse 3) et son test à 4 + 1 dés, limite 3 + 1.

### Limites connues

- **L'initiative** : le livre ne dit pas si l'essaim agit sur une seule initiative. Le système ne change rien au suivi de combat : le MJ fait agir l'essaim depuis un seul drone et retire les autres du combat s'il le souhaite.
- **Les armes** : tous les drones attaquent, mais on n'utilise les valeurs que d'une seule arme ; la dispersion d'une arme explosive se lance pour chaque drone _(p. 35)_. Le système ne lance qu'un tir, celui du drone choisi ; les jets de dispersion des autres drones restent au MJ.
- Un drone dont le jeton n'est pas sur la scène affichée ne compte pas dans l'essaim : un essaim réparti sur deux scènes n'en forme pas un.
- Les deux cases d'essaim ne sont pas proposées pour une défense ni une résistance ; le MJ les décoche s'il juge qu'un autre test n'est pas une action de l'essaim.

## Bruit entre le rigger et ses drones

_(Depuis la djamz.13.)_ Un rigger en sans fil subit le bruit à toutes ses actions ; en connexion directe, aucun _(Livre de base p. 268)_. Quand un drone est **en contrôle à distance ou en plongée**, chacune de ses actions (test de véhicule, percussion, tir, compétence, ciblage par senseurs) reçoit dans la fenêtre de jet la ligne **Bruit (distance au rigger)** : le bruit de la distance entre le jeton du drone et celui de son contrôleur, mesurée sur la scène affichée _(table p. 232 : 0 jusqu'à 100 m, 1 jusqu'à 1 km, 3 jusqu'à 10 km, 5 jusqu'à 100 km, 8 au-delà)_, moins la **réduction de bruit** du contrôleur (celle de sa console de rigger, et ce qui l'augmente jusqu'à la fin du tour, comme la Suppression du bruit). Un drone éloigné de 120 m de son rigger lance donc avec −1 dé.

Les défenses et les résistances du drone ne subissent pas ce bruit, ni un drone en autopilote ou conduit à bord.

**Connexion directe.** Sur la fiche du drone, bloc Mode de contrôle, la case **Connexion directe au rigger** (le drone est relié par un câble) supprime ce bruit. Un drone dont le sans fil est coupé n'en subit pas non plus.

**Unité de relais.** Un drone du même contrôleur qui porte une **Unité de relais** active (modification de véhicule, reconnue par l'effet système « relayUnit », ou par son nom entier, « Unité de relais », ou son nom anglais « Retrans Unit » ; un nom qui contient seulement « relais » ne suffit plus, _depuis la djamz.13_) mesure le bruit depuis lui-même : on prend le plus mauvais des deux tronçons, et le système choisit le meilleur chemin, chaîne de relais comprise _(Rigger 5.0 p. 170)_. Un rigger à 1,2 km de son drone (−3) qui pose un drone relais à mi-chemin ne subit plus que −1.

### Limites connues

- Si le jeton du drone ou celui du contrôleur n'est **pas sur la scène affichée**, rien n'est compté : le MJ ajoute le bruit à la main, comme avant. Le bruit de la scène (zone de bruit, brouillage) reste aussi à poser par le MJ.
- Lancé depuis la fiche du drone du monde (et non depuis celle de son jeton), le système mesure depuis le jeton de ce drone que l'on a sélectionné ; sans jeton sélectionné, rien n'est compté.
- Le contrôleur est celui choisi sur la fiche du drone, ou à défaut le rigger qui l'a déployé.

## Guerre électronique

_(Depuis la djamz.13.)_ Les actions de guerre électronique de Rigger 5.0 (réglage « Actions de Rigger 5.0 ») appliquent maintenant leurs effets _(Rigger 5.0 p. 34-35, Livre de base p. 269-271)_. La **réduction de bruit de la console de rigger** s'ajoute bien à la réserve de ces cinq actions (elle n'y entrait pas) ; ce que la Suppression du bruit ajoute pour le tour n'y entre pas.

- **Cibler un appareil.** Défense perdue, la carte de défense propose **Cibler l'appareil : +N** (N = succès excédentaires), cliqué par qui joue la cible (en général le MJ). Jusqu'à la fin du tour de combat, un **drone asservi au rigger**, ou un tireur dont l'arme à smartlink est dans le PAN du rigger, voit dans sa fenêtre d'attaque contre cette cible une case cochée **Appareil ciblé par …** qui ajoute N dés.
- **Suppression du bruit.** Test simple, sans défense : la carte propose **Réduire le bruit de N** (N = succès). La réduction de bruit du rigger augmente de N jusqu'à la fin du tour, en plus de celle de sa console ; elle compte dans la fenêtre des actions matricielles et dans le bruit entre le rigger et ses drones. Le jet ne demande plus de marks sur un jeton ciblé (pas plus que Détecter le ciblage) : il porte sur sa propre console.
- **Rompre le ciblage.** Défense perdue, le joueur ou la joueuse qui a lancé l'action clique **Réduire le verrouillage de N** : le verrouillage par senseurs que ce drone tenait sur son personnage baisse de N, et disparaît à 0.
- **Embrouiller l'autopilote.** Défense perdue, la carte propose **Test d'Autopilote × 2 (seuil)** : le drone lance son test « Autopilote face à l'imprévu » avec pour seuil la moitié des succès excédentaires, arrondie au supérieur. La carte dit si l'autopilote garde la tête froide ou s'il est embrouillé (il continue ce qu'il faisait, ou s'arrête et attend des ordres) ; au MJ d'en jouer la suite.

Un même rigger qui relance Cibler un appareil ou la Suppression du bruit remplace son effet au lieu de l'empiler.

**Depuis la couronne du PAN** _(depuis la djamz.13)_. Cibler un appareil, Embrouiller l'autopilote et Rompre le ciblage se lancent aussi d'un clic sur le drone visé dans la [couronne](Couronne-du-PAN#les-actions-matricielles-attaquant), le drone déjà choisi : il n'y a plus à le cibler sur la scène.

### Limites connues

- « Jusqu'à la fin du tour » se compte au passage au tour de combat suivant, comme les autres effets d'un tour : un personnage **hors du combat** garde l'effet jusqu'à ce qu'on le retire de sa fiche.
- Cibler un appareil vise l'acteur qui porte l'appareil : le bonus vaut pour toute attaque asservie contre ce personnage, quel que soit l'appareil choisi.
- _(Depuis la djamz.13.)_ Cibler un appareil vise « un appareil fonctionnant en sans-fil » _(p. 34)_ : il n'est plus proposé sur un appareil hors ligne ni sur le persona qu'un technomancien n'utilise pas. Les autres actions de la [couronne](Couronne-du-PAN#limites-connues) ne regardent toujours pas le sans-fil.
- La conduite d'un autopilote embrouillé n'est pas automatisée.

## Technomanciens riggers

_Livre de base p. 261 ; Data Trails p. 63 ; Kill Code p. 100-101._

**Possession de la machine.** Un technomancien qui a cet écho a le bénéfice d'un câblage de contrôle d'indice 1, sans implant ; pris deux ou trois fois (ou avec un rang de 2 ou 3), d'indice 2 ou 3. Il plonge donc dans ses drones, avec les bonus du câblage décrits plus haut. S'il a aussi un vrai câblage, le plus haut des deux compte.

**IRHM** (Interface de résonance homme-machine). Avec cet écho, le technomancien plonge aussi dans un véhicule qui n'a pas de module d'interface pour rigging ; il lui faut toujours Possession de la machine (ou un câblage).

Les deux échos sont reconnus à leur nom (« Possession de la machine » ou « Machine Mind », « IRHM »), ou à un effet système de la catégorie Cas spécial.

**Machiniste.** Le persona incarné d'un technomancien qui suit le flux Machiniste **sert de console de rigger** : il prend jusqu'à Résonance × 3 esclaves, sa **Réduction de bruit est égale à sa Volonté** et son **Partage à son Charisme**. Ces deux indices s'affichent dans l'onglet Matrice et ne se règlent pas au clic. Les autosofts du technomancien se partagent comme ceux d'une console (icône de partage, drones asservis en autopilote), mais **seulement ceux que copie un écho [Programme] de résonance** _(Livre de base p. 261, Kill Code p. 101)_ _(depuis la djamz.13)_. L'écho dit le programme qu'il copie par son nom : **[Clearsight] de résonance**, ou **[Programme] de résonance (Clearsight)** (en VO, « Resonance [Clearsight] »). Un écho copie un programme d'usage courant ou de hacking ; celui d'un Machiniste copie aussi un autosoft. Le nom de l'autosoft doit commencer par celui de l'écho : « [Acquisition] de résonance » copie « Acquisition (Ares Alpha) ». Cocher le partage d'un autosoft qu'aucun écho ne copie est refusé, avec le nom de l'écho à ajouter ; un autosoft déjà coché sans écho n'arrive pas aux drones, ni à l'essaim. Une vraie console ne change pas. Mesuré en jeu : Clearsight copié se partage et arrive au drone asservi, Maneuvering sans écho est refusé, et ne passe pas même coché d'avance. Voir [Matrice : IA, appareils et véhicules](Matrice-IA-et-appareils#flux-des-technomanciens).

### Limites connues

- Le persona d'un Machiniste ne peut ni créer ni rejoindre un WAN _(Kill Code p. 101)_ : le système n'en propose à aucun persona incarné, il n'y a donc rien à interdire.
- Un autosoft ajouté au technomancien n'arrive sur le drone qu'à la prochaine mise à jour de la copie qu'il porte ; choisir de nouveau le contrôleur sur la fiche du drone la force.

## Qualités de Rigger 5.0

_(Depuis la djamz.13.)_ _Rigger 5.0 p. 37-38._

**Vitesse actuelle.** La fiche d'un drone ou d'un véhicule a un champ **Vitesse actuelle** (bloc Mode de contrôle) : la Vitesse à laquelle il se déplace en ce moment, 0 à l'arrêt. Le MJ, le joueur ou la joueuse la tient à jour ; deux qualités la lisent.

- **Démon de la vitesse** : +1 dé aux tests de véhicule et d'éperonnage quand la Vitesse actuelle est de 3 ou plus (4 pour un aéronef, c'est-à-dire un véhicule piloté avec Appareils volants ou Appareils spatiaux), le rigger à bord (mode manuel) ou en plongée. Rien à distance ni en autopilote.
- **Surcharge d'informations** : dès que quatre drones ou véhicules contrôlés par le rigger ont une Vitesse actuelle au-dessus de 0 (ceux en autopilote comptent), ses tests de véhicule et d'éperonnage de ces véhicules prennent −2 dés. La ligne apparaît dans la fenêtre de jet ; le compte se fait au moment du jet. Le test propre d'un drone en autopilote n'est pas touché.
- **Relation avec un concessionnaire** : −10 % sur un véhicule de la catégorie choisie (véhicules terrestres, bateaux, avions ou drones), à la boutique et chez un vendeur du MJ, panier compris. Le rabais vient après le surcoût payé pour la disponibilité, arrondi au nuyen. La catégorie se choisit dans les **Effets sur le système** de la qualité, une qualité par catégorie (celle du Mégapack est réglée sur les véhicules terrestres).
- **Cascadeur** : +2 dés aux tests de cascade de la poursuite ; **Poursuivant infatigable** : +2 dés aux actions de poursuite lancées depuis la fenêtre. Voir [Poursuites, qualités](Poursuites#qualités).
- **Ingénieur créatif** (+1 dé aux quatre Mécaniques) et **Prédisposé aux accidents** (−2 dés aux compétences de pilotage) agissent par l'effet que porte la qualité du Mégapack.

Les qualités se reconnaissent par leur effet système (catégorie « Cas spécial » des **Effets sur le système**), pas par leur nom : une qualité faite à la main reçoit l'effet voulu dans cette liste.

### Limites connues

- **Pilote subtil** n'est pas automatisé : le MJ applique le −2 au test de Perception de l'observateur.
- Les deux qualités de vitesse ne portent que sur les tests lancés depuis la fiche du drone ou du véhicule (test de véhicule, éperonnage), pas sur un jet de compétence de pilotage lancé depuis la fiche du personnage.
- La Surcharge compte les drones du monde (onglet Acteurs) ; un drone qui n'existe que comme jeton non lié ne compte que pour son propre jet.
- Dans la boutique, la ligne du catalogue garde le prix catalogue (elle sert aussi au filtre de prix et au délai) ; le panier et la caisse appliquent le rabais du concessionnaire. Mesuré en jeu : une Thundercloud Morgan à 7 500 ¥ entre au panier à 6 750 ¥ et la caisse débite 6 750 ¥.

## Réparer

_Rigger 5.0 p. 33-34 et p. 167 ; Livre de base p. 146-148._

Sur la fiche d'un drone ou d'un véhicule, onglet **Combat**, bloc **Actions de véhicule** : la ligne **Réparer** (clé à molette) ouvre une petite fenêtre.

- **Qui répare** : le personnage dont le jeton est sélectionné, sinon le personnage associé à l'utilisateur, sinon le propriétaire du véhicule. Son nom est affiché dans la fenêtre.
- **Compétence** : Mécanique aéronautique pour un aéronef, nautique pour un bateau ou un sous-marin, automobile pour tout véhicule au sol et pour un drone qui se pilote au sol ; le choix reste modifiable. Ces compétences ne se défaussent pas : sans elles, le test est refusé.
- **Cases à réparer** : le seuil du test, par défaut toutes les cases de dommages. Un véhicule dont toutes les cases sont remplies est **grillé** : il ne se répare plus.
- **Pièces détachées** : 5 % du prix du véhicule par case (la fenêtre affiche le coût). Les **cases sans pièces** coûtent −4 dés chacune et font passer l'intervalle de 4 heures à 1 jour.

Le test est un **test étendu Mécanique + Logique [Mentale]**, intervalle 4 heures (1 jour sans toutes les pièces). La fenêtre de jet propose la table **Construction / Réparation** : conditions de travail, outils et pièces, plans. Une boîte à outils est nécessaire ; l'atelier ou l'installation reste à l'appréciation du MJ.

Quand le seuil est atteint, la carte propose **Réparer N cases** : un clic efface ces cases du moniteur de condition. Un échec critique, ou une réserve épuisée avant le seuil, ne répare rien. Le MJ ou le propriétaire du véhicule clique ce bouton.

### Nanomaintenance

Un véhicule équipé du **système de nanomaintenance** (modification installée, d'indice 1 à 4) offre deux choix dans la fenêtre :

- **Nanomaintenance autonome** : le véhicule lance autant de dés que l'indice, chaque succès répare une case, en 1 heure.
- **Nanomaintenance assistée** : case à cocher, le mécanicien ajoute l'indice à sa réserve.

Les deux ne se combinent pas sur les mêmes dommages. Le système reconnaît la modification à son effet système « Nanomaintenance » (catégorie Cas particulier), ou à défaut à son nom.

### Limites connues

- Les **dommages matriciels** d'un drone (Livre de base p. 230, Matériel électronique + Logique) ne passent pas par ce bouton : aucun flux de réparation matricielle n'existe encore.
- Les **pièces cannibalisées** (Rigger 5.0 p. 34) ne sont pas automatisées.

## L'Atelier

_(Depuis la djamz.13.)_ _Rigger 5.0 p. 153-156 ; Livre de base p. 148._

La fiche d'un drone déployé et celle de l'objet véhicule ont un onglet **Atelier** (icône d'engrenages) : au centre l'image du véhicule (sinon l'icône drone ou véhicule du système), autour les **six jauges d'emplacements** (Groupe motopropulseur, Blindage, Armement, Structure, Électromagnétique, Apparence : autant d'emplacements que la Structure dans chacune), colorées quand elles sont pleines. Dessous, le **coût** : véhicule nu + modifications = total (l'équipement d'origine compte 0, il est payé avec le véhicule), et qui paie, avec son solde. Puis une case par catégorie, où chaque modification montre ses emplacements, son seuil, ses outils et son prix.

**Acheter une modification.** On glisse une modification depuis un compendium dans l'Atelier du drone. Une fenêtre affiche son **prix sur ce véhicule** (certains prix sont multipliés par la Maniabilité, la Vitesse ou le prix du véhicule), son seuil, ses outils et le rigger qui paie. **Acheter** passe par la boutique, avec ses contrôles habituels (acheteur autorisé, solde, mode création, disponibilité) : le rigger est débité, la modification arrive **à bord, à installer**. Une modification glissée depuis l'inventaire d'un personnage monte à bord sans paiement.

**Disponibilité d'une amélioration d'attribut** _(depuis la djamz.13)_. Sous les Points de Modification, une amélioration d'attribut d'un drone prend la disponibilité du livre, et non celle de l'objet _(Rigger 5.0 p. 127-128)_ : Maniabilité, Vitesse et Senseurs, **nouvelle valeur × 2** ; Accélération, **nouvelle valeur × 4** ; Blindage, **la nouvelle valeur**, Restreint au-delà de 6 et Prohibé au-delà de 12 ; Structure abaissée, **Points de Modification gagnés × 3** (2 points par point de Structure). La fenêtre de l'Atelier l'affiche, le concessionnaire aussi, et la caisse s'en sert (limites de création, délai de livraison). Mesuré en jeu : Vitesse 3 → 4, disponibilité 8 dans la fenêtre de l'Atelier. Non mesuré en jeu : l'achat lui-même (aucun acheteur sur le drone d'essai), couvert par les tests.

**Installer selon le livre.** Sur une modification à installer, l'icône des dés ouvre la fenêtre d'installation : le mécanicien (jeton sélectionné, sinon le personnage du joueur ou de la joueuse, sinon le propriétaire du véhicule), sa compétence de Mécanique (selon le véhicule, modifiable) et **les outils dont il dispose**. Le test est un **test étendu Mécanique + Logique [Logique]**, seuil de la modification, intervalle **1 heure** ; des outils inférieurs à ceux demandés (Kit, Atelier, Installation) coûtent **−2 dés**, aucun outil **−4 dés** (déjà réglés dans la fenêtre de jet, avec les plans et les conditions de travail). Le seuil atteint, la carte propose **Installer** : un clic pose la modification. Un **échec critique** fait perdre les pièces : le bouton de la carte les retire du véhicule. Une modification qui demande une compétence spéciale le rappelle : il reste un test de cette compétence + Logique [Logique] (4).

**Retirer selon le livre.** Sur une modification installée, l'icône des dés lance le même test au **seuil divisé par deux, arrondi au supérieur** : mêmes outils et compétences que pour l'installation, seuil réduit de moitié _(Rigger 5.0 p. 154)_, et la règle générale des arrondis _(Livre de base p. 50)_ ; une modification de seuil 7 se retire au seuil 4. La modification retirée reste à bord, à installer ; une modification d'origine retirée reste gratuite.

**Pose directe par le MJ.** Le MJ glisse une modification et choisit **Poser directement** : pas de test, pas de paiement. La clé et le tournevis de chaque ligne posent ou ôtent sans test. Sur l'**objet véhicule** (non déployé), seul le MJ pose ou ôte ; l'achat et l'installation se font sur le drone déployé.

Une modification au-delà des emplacements de sa catégorie est refusée (voir [Équipement d'un véhicule](Rigging#équipement-dun-véhicule)) : l'installation refusée laisse la modification à installer.

Un monde dont la fiche de drone a une disposition personnalisée ajoute le bloc **Atelier** depuis la configuration de la fiche.

### Le concessionnaire

_(Depuis la djamz.13.)_ Le bouton en forme de voiture de la barre latérale, à côté de la boutique, ouvre la fenêtre du **concessionnaire** (pour une macro : `game.sr5.dealership.open()`). Elle sert à construire un drone ou un véhicule et à voir son prix avant de l'acheter.

- **À gauche, les modèles** : les véhicules et drones des rayons de la boutique (compendiums et Mégapack, sauf les compendiums que le MJ a exclus). Un champ filtre la liste ; on peut aussi glisser un véhicule depuis un compendium.
- **Au centre, la configuration** : l'image du véhicule (sinon l'icône drone ou véhicule du système) entre les **six jauges d'emplacements**. Une jauge montre ce qui est posé, puis, hachuré, ce qui reste à installer ; « 2 + 3 / 4 » se lit « 2 posés, 3 à installer, 4 emplacements ». Un dépassement est signalé : l'installation de trop sera refusée _(Rigger 5.0 p. 154)_. Dessous, l'équipement livré avec le véhicule, puis chaque modification ajoutée, avec sa catégorie, ses emplacements et son **prix sur ce véhicule** _(Rigger 5.0 p. 156)_ ; la poubelle la retire.
- **À droite, les modifications** des rayons, par catégorie, avec leur prix de base (le vrai prix dépend du véhicule et s'affiche une fois la modification ajoutée). Un clic l'ajoute.
- **Le prix** : véhicule (moins 10 % avec la qualité **Relation avec un concessionnaire** de la bonne catégorie, _Rigger 5.0 p. 37_), modifications, express s'il est ouvert, **total**, **disponibilité du lot** (la plus haute de ses éléments, avec la légalité la plus stricte) et **solde après l'achat** (en rouge s'il ne suffit pas).

**Acheter.** Le bouton passe par la boutique, avec les contrôles d'un achat ordinaire (acheteur autorisé, rayons, mode création, solde) : tout le lot ou rien. Le véhicule arrive dans l'inventaire avec ses modifications **à bord, à installer** ; on les installe selon le livre depuis l'Atelier du véhicule déployé (voir plus haut). Si le lot a une disponibilité et que la livraison est différée _(Livre de base p. 420)_, il part en **une seule commande**, au délai le plus long de ses éléments, et arrive **monté** quand le MJ la livre. Le test de disponibilité et son surcoût restent ceux de la fenêtre de la boutique.

**Le MJ** coche **Équiper (gratuit)** pour équiper n'importe quel acteur sans débit, livré tout de suite. La clé d'une ligne **pose d'office** la modification, sans test ; elle est refusée au-delà des emplacements de sa catégorie, avec le même message que sur un drone (verrou de règle « Objets »).

_(Depuis la djamz.13.)_ **La vitrine.** Les modèles sont sur deux rayons, **Véhicules** et **Drones**, chacun rangé par catégorie (moto, voiture, camion, bateau, sous-marin, hélicoptère, poussée vectorielle, avion, dirigeable ; drones du micro au gigantesque), puis par nom. Chaque modèle montre ses attributs (Maniabilité et Vitesse sur route / tout-terrain, Accélération, Autopilote, Structure, Blindage, Senseurs, Places), repris en grand au-dessus de la configuration. **Le MJ** voit ses modifications **posées d'office** quand il les ajoute, tant qu'il reste la place ; au-delà, elles restent à installer, avec le message du refus, et la clé les pose ou les retire comme avant. Quand le Mégapack est actif, la bannière d'un concessionnaire coiffe la fenêtre (véhicules ordinaires, ou vendeur de drones sur le rayon Drones), et celle du préparateur de bolides coiffe l'Atelier. Les objets autres que les véhicules ont aussi leur atelier : voir [Boutique et fourgue](Boutique-et-fourgue#les-ateliers-des-objets-depuis-la-djamz13). Mesuré en jeu avec un compte MJ.

### Points de Modification (règle optionnelle)

_(Depuis la djamz.13.)_ _Rigger 5.0 p. 126-128._ Le réglage de monde **Modifications des drones** (onglet Rigging des réglages) propose les **Points de Modification** au lieu des emplacements. Il ne vise que les **drones** : un véhicule garde ses six catégories d'emplacements. Sur « Emplacements », le défaut, rien ne change.

Sous ce réglage, l'Atelier et le concessionnaire d'un drone montrent **une seule jauge, « Points de Modification »**, et la colonne **PM** remplace celle des emplacements :

- **La réserve** : autant de points que la Structure. Quand le livre donne Structure X(Y), le MJ écrit Y dans le champ **PM disponibles (Y)** de l'Atelier ; vide, c'est la Structure. L'équipement d'origine ne prend pas de points _(Rigger 5.0 p. 191)_ : un Steel Lynx neuf (Structure 6) garde ses 6 points, sa monture d'origine comprise.
- **Monter un attribut** (Maniabilité, Vitesse, Accélération, Blindage, Senseurs) : **+1 gratuit** sur le drone, puis le montant moins 1 : **+2 en Vitesse coûte 1 point**, +4 en coûte 3. Dans la colonne **PM** de l'Atelier et du concessionnaire, le +1 gratuit n'est retiré que sur **une** ligne (la première amélioration posée) : deux +2 affichent 1 et 2, comme la jauge (3). La fenêtre qui s'ouvre quand on dépose une modification sur l'Atelier annonce les points de **la ligne qu'elle prendra** sur ce drone, le +1 gratuit déjà pris par une amélioration posée ou non _(depuis la djamz.13 ; avant, elle l'annonçait « comme seule »)_ ; elle compte l'indice de la modification déposée, celui qu'on choisit ensuite sur sa fiche peut le changer. Le prix est celui du livre : nouvelle valeur × Structure × 200 ¥ (× 2 pour la Vitesse ; Senseurs : nouvelle valeur × 1 000 ¥). Un attribut ne dépasse jamais le **double** de sa valeur de départ (0 compte pour 0,5).
- **Les montures d'arme** suivent la table du livre _(Rigger 5.0 p. 128)_ selon leur **Catégorie de l'arme** : Micro 0, Mini 1, Petite 2, Standard 3, Grande 4, Énorme 5, Lourde 6 ; une monture **interne** ou **dissimulée** compte comme escamotable, **+1 point** ; l'orientation et le mode de contrôle ne coûtent rien. Les cinq tailles propres aux drones (Micro, Mini, Petite, Grande, Énorme) sont dans la liste, marquées « (drone) » ; sous les emplacements elles ne fixent rien. La **Légère** des véhicules, absente de la table, coûte **3 points**, par les armes qu'elle porte (jusqu'aux mitraillettes, _p. 162_) _(arbitrage de DjamZ, 08/10)_. Une monture sans catégorie garde les points de son champ d'emplacements. _(Depuis la djamz.13.)_
- **Remplacement des Senseurs** : c'est une hausse des Senseurs _(Rigger 5.0 p. 128)_, jusqu'à son indice : un Remplacement des Senseurs 6 sur un drone aux Senseurs 3 vaut +3, soit 2 points (moins le +1 gratuit s'il lui revient), au prix de la nouvelle valeur × 1 000 ¥, et ne dépasse pas le double des Senseurs de départ. S'il n'est pas plus haut que les Senseurs du drone, il ne coûte aucun point. _(Depuis la djamz.13.)_
- **Remplacement de l'Autopilote** : **0 point**. Le livre le renvoie aux Solutions logicielles _(Rigger 5.0 p. 130-131)_, qui ne lui donnent aucun coût en points _(arbitrage de DjamZ, 08/10 : « Gratuit (0 point) »)_. Son prix reste le sien. _(Depuis la djamz.13.)_
- **Les autres modifications** (Amphibie, bras de drone…) prennent les points écrits dans leur champ d'emplacements, comme dans le Mégapack.
- **Dégradations** : baisser un ou plusieurs attributs rend **1 point** en tout ; baisser la Structure de 1 rend **1 point net**, jamais sous la moitié de la Structure, arrondie au supérieur _(Rigger 5.0 p. 127)_ : une Structure 3 descend à 2, pas à 1 (1 point au plus), une Structure 4 descend à 2.
- **Blindage** : jusqu'à **3 × Structure** sans pénalité ; au-delà, **−1 Maniabilité et −1 Vitesse par 3 points**, **−1 Accélération par 6 points**, visibles sur la fiche.

Une pose qui dépasse les points restants est **refusée**, pour le joueur ou la joueuse comme pour le MJ, avec le compte dans le message (« il faut 3 Point(s) de Modification, il en reste 1 ») ; une modification qui ne demande pas plus de points n'est jamais refusée. Mesuré en jeu avec un compte MJ et un compte joueuse, sous chaque réglage : sous les Points de Modification, Vitesse +2 sur un drone de Structure 3 prend **1 point** et coûte **6 000 ¥**, Maniabilité +3 est refusée faute de points (dans l'Atelier pour la joueuse, dans le concessionnaire pour le MJ), Blindage 15 sur Structure 3 retire 2 en Maniabilité et en Vitesse, 1 en Accélération ; sous les emplacements, les mêmes poses suivent les emplacements comme avant. _(Depuis la djamz.13.)_ Mesuré en jeu avec un compte MJ : sur un drone de Structure 5, une monture Lourde externe prend **6 points** sous les Points de Modification (jauge de l'Atelier 6 sur 5, ligne de la monture à 6) et garde ses **4 emplacements** sous les emplacements.

### Limites connues

- **Points de Modification, arbitrage de DjamZ (08/10)** : le +1 gratuit compte **une fois par drone** (« un de ses attributs ») ; le Blindage compte **par paliers de 3 points** (+6 de Blindage coûte 1 point, comme +2 ailleurs) ; le plafond au double ne s'applique pas au Blindage, borné par sa pénalité au-delà de 3 × Structure. Le livre ne chiffre pas ces trois points : ce sont des arbitrages.
- Sous les Points de Modification, l'onglet **Modifications** de la fiche du drone montre encore les six catégories d'emplacements : c'est l'Atelier qui compte les points.
- _(Depuis la djamz.13.)_ Un drone tiré d'une ancienne version du Mégapack, ou fait à la main, peut porter un équipement d'usine sans la marque d'origine : il compte alors ses points (ou ses emplacements) et son prix. Cocher **D'origine** sur la modification.
- Le drone qui ne peut plus se déplacer (Maniabilité sous 1, Vitesse ou Accélération sous 0, _Rigger 5.0 p. 128_) est **signalé** sous sa Vitesse actuelle, sur sa fiche, sous les Points de Modification _(depuis la djamz.13)_ ; le système ne bloque pas le déplacement de son jeton, le MJ arbitre. Mesuré en jeu : Blindage 15 et Maniabilité −1 sur Structure 3, Maniabilité 0, le message s'affiche.
- Une modification achetée depuis l'Atelier qui attend son délai de livraison arrive dans l'inventaire du rigger : il la glisse ensuite dans l'Atelier. (Celles du concessionnaire arrivent à bord avec le véhicule.)
- Le test de **compétence spéciale** (4) se lance à la main depuis la fiche.
- Plusieurs modifications du Mégapack n'ont pas encore de catégorie ou de prix : elles se rangent dans « Sans catégorie », et le concessionnaire ne propose pas celles dont le prix de base est 0.
- Le concessionnaire vend depuis les rayons de la boutique, pas depuis le comptoir d'un vendeur.
