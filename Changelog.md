# Changelog

Historique des versions du système **sr5** pour Foundry VTT, de la plus récente à la plus ancienne.

Chaque entrée suit le même découpage : **Ajouts** (nouveautés), **Modifications** (comportements changés), **Corrections** (bugs réglés). Les changements qui demandent une action de votre part sont signalés par ⚠️.

---

## Après la djamz.10

_Versé dans l'alpha, pas encore publié._

### Ajouts

- Barres des jetons lisibles (rouge, ambre, bleu, or pâle sur cases grises), fiches redimensionnables qui retiennent leur taille, moniteurs dont les cases s'adaptent à leur nombre. Voir [Barres, moniteurs et fenêtres](Barres-moniteurs-et-fenetres).
- **Plafond des augmentations et rechargement sans action** — réglage de monde à trois choix : +4 au plus sur l'attribut naturel (défaut, livre), maximum augmenté seulement, ou aucun plafond ; la bulle de l'attribut montre la valeur réelle et la valeur retenue ; le sort et le pouvoir d'adepte Augmentation d'attribut restent bornés au maximum augmenté. Règle maison décochée par défaut : recharger sans dépenser d'action quand les munitions sont dans l'inventaire. Les grunts trolls reçoivent leur −1 en Intuition _(Livre de base p. 68, 96, 167, 169, 290, 312)_. Voir [Plafond des augmentations et rechargement](Plafond-des-augmentations-et-rechargement).
- **Boutique : rayons, acheteurs, mode Équiper et gammes d'implants** — le MJ coche les compendiums vendus et choisit qui peut acheter (PJ, dossier, case « Peut acheter ») ; un joueur ne voit que ses personnages ; les objets « Interdit à la vente / prototype » sont cachés aux joueurs ; le mode **Équiper** du MJ pose n'importe quoi sur n'importe quel acteur, sans transaction. Choix de la gamme à l'achat (prix, Disponibilité, Essence) ; gamma et GreyWare en options de monde décochées ; la GreyWare coûte 1 point de Magie par implant à un Éveillé, après confirmation (maximum de Magie à reporter à la main). Le **mode création** devient un réglage de monde, réservé au MJ _(Livre de base p. 454 ; Chrome Flesh p. 74 ; Better Than Bad p. 142)_. Voir [Boutique et fourgue](Boutique-et-fourgue).
- **Attribut du jet** — la fenêtre du jet compétence + attribut et celle d'une connaissance proposent un menu « Attribut du jet » (Gymnastique + Force pour l'escalade…) ; la Limite ne change pas ; la case **Garder cet attribut** le retient pour la compétence, signalé sur la fiche ; le champ magique suit l'attribut employé, et ne compte plus deux fois sur la Limite des compétences magiques _(Livre de base p. 130, 137-138, 143 ; Grimoire des Ombres p. 30, 87)_. Voir [Attribut du jet](Attribut-du-jet).
- **Toxines** — nouvel objet **Toxine** créé par le MJ (vecteurs, rapidité, Puissance ou Magie du porteur, pénétration, effets, effet spécial, prix par dose), vendable et stockable ; bouton **Toxines du livre** qui crée les 23 toxines du livre ; on dépose une toxine sur une arme, avec **Resynchroniser** ; champ **Doses** (+1 Puissance par dose supplémentaire). Corrigés : la pénétration ne se change plus en bonus, et l'effet d'une toxine personnalisée s'applique _(Livre de base p. 403, 409-412)_. Voir [Toxines](Toxines).
- **Vol à la tire** — avec son jeton sélectionné, un clic droit sur une cible voisine ouvre un HUD réduit à la main. Le jet d'Escamotage + Agilité [Physique] part en privé au MJ, qui lance en secret la Perception + Intuition de la cible, avec la dissimulation de l'objet et les cases distraite, attentive ou diversion. Le MJ choisit l'objet, parmi les petits seulement, ou au hasard, et la quantité : 1 d'une pile, l'objet entier sinon ; la pile est scindée. Il le fait passer au voleur. Une complication laisse la cible sentir quelque chose ; un échec critique ou une égalité la prévient, avec le nom du voleur. Un objet dans un contenant verrouillé est hors d'atteinte. Le vol coûte une action complexe en combat. Réglage de monde décoché : le voleur choisit l'objet _(Livre de base p. 135, 139, 422)_. Voir [Vol à la tire](Vol-a-la-tire).
- **Verrou des contenants** — un stockage porte une serrure mécanique ou un maglock (un coffre neuf : maglock 4, verrouillé). Le propriétaire ouvre à la clé ; les autres voient la fiche sans le contenu et ne peuvent rien prendre ; **Crocheter** (test étendu Serrurerie + Agilité, maglock en deux étapes, kit requis), **Refermer** par le même test, **Pirater** un maglock sans fil (le MJ ouvre), forcer à l'arbitrage du MJ. Autocrocheteur à la Limite et à la place de Serrurerie sur une serrure mécanique (arbitrage de DjamZ) ; anti-effraction chuchoté au MJ. Réglage de monde : kit requis (activé) _(Livre de base p. 50, 198, 239-240, 365-366, 449-450)_. Voir [Verrou des contenants](Verrou-des-contenants).
- **Effets circonstanciels** — une case **Circonstanciel** et un champ **Quand ?** sur les effets d'un objet : l'effet n'est plus compté sur la fiche, il est proposé décoché dans la fenêtre de jet qui le concerne (malus en rouge). Nouvelle catégorie **Jets** : « Tests liés à l'attribut X » (Pushed, Qualia) et « Tout jet », ce dernier réservé aux effets circonstanciels. Pushed s'ajoute au jet, pas à la réserve affichée. Esquive, Blocage et Parade ne sont pas encore prises en charge _(Livre de base p. 410, 462 ; Chrome Flesh p. 160-172)_. Voir [Effets circonstanciels](Effets-circonstanciels).
- **La boutique dans sa propre fenêtre** — icône chariot au-dessus de Paramètres et bouton **Boutique** sur la fiche. Rayons à gauche ; au centre, une grande ligne par objet : Disponibilité R/P, pastille réserve contre Disponibilité, délai, gamme, Essence et le prix exact de la caisse. Panier et caisse à droite. Filtres prix, Disponibilité, légalité et « seulement ce que je peux acheter ». Couleurs du réglage **Style** (SR5 ou SR6). Le mode création applique les limites du niveau de jeu, réglables : rue 10/4, expérimenté 12/6 par défaut, élite 15/6, ou libre _(Livre de base p. 66, 419-420)_. Le navigateur de compendiums redevient un outil de consultation. Voir [Boutique et fourgue](Boutique-et-fourgue).
- **Déposer un objet sur quelqu'un** — un second bouton près de la main, dans le HUD de la cible. Même test que le vol, en sens inverse. Le voleur choisit son objet et la quantité ; le MJ les reçoit verrouillés. Sur un échec critique, l'objet tombe à côté de la cible, qui apprend qui a essayé (arbitrage de DjamZ) _(Livre de base p. 422)_. Voir [Vol à la tire](Vol-a-la-tire).
- **Antitoxine** — l'indice de l'implant est retiré de la Puissance avant le test de résistance, après les doses. Sous 1, la carte affiche « Neutralisée par l'antitoxine », sans dommage ni effet. L'implant porte un effet **Propriétés spéciales > Antitoxine** ; on retient le plus haut indice (arbitrage de DjamZ, logique SR5) _(Chrome Flesh p. 154)_. Voir [Toxines](Toxines).
- **Test d'addiction** — chaque ligne de la liste des addictions (onglet Qualités) porte un bouton de dés : Constitution + Volonté si l'addiction est physiologique, Logique + Volonté si elle est psychologique, les deux tests si elle est les deux (un seul échec suffit). Le seuil est le Seuil d'addiction. Sur un échec, la carte propose **l'addiction s'aggrave d'un niveau** (Légère, Modérée, Grave, Dévorante, nouvelle colonne Niveau). Au niveau Dévorante, un nouvel échec ne retire rien tout seul : un message chuchoté au MJ dit quel attribut perd un point (le plus haut de Constitution et Volonté ; en cas d'égalité, selon le type, ou à pile ou face). Le système ne compte pas les semaines : à la prise d'une drogue addictive, un rappel annonce le test dû après (11 − indice) semaines d'usage, et le MJ le fait lancer au bon moment _(Livre de base p. 79-80, 415-416)_.
- **Modificateurs d'addiction et de toxines** — deux nouvelles cibles dans **Propriétés spéciales** : **Tests d'addiction** et **Résistance aux toxines (tous vecteurs)**. Le système ne fournit pas les qualités toutes faites : le MJ les crée et leur donne ces effets. **Stress Accru** (défaut, 8 Karma) : −1 sur chacune des deux cibles _(The Complete Trog p. 180)_. **Tolérance à la drogue** (6 Karma) : +2 sur Tests d'addiction ; elle ne vaut que pour les drogues naturelles et de synthèse, ni pour un focus ni pour une puce : le MJ décoche l'effet ou retire le bonus dans la fenêtre de jet dans ces cas-là (une note le rappelle sous l'effet) _(Chrome Flesh p. 58)_. **Malédiction familiale** : −2 sur Tests d'addiction _(Chrome Flesh p. 59)_.
- **Brique de lait** — un équipement qui porte l'effet système **Objet spécifique > Brique de lait**. Activé sur la fiche, il est consommé (−1 en quantité) et retire, sur la cible désignée ou sur son porteur sans cible : la Nausée du gaz CS / lacrymogène ou du Pepper Punch, la Désorientation du gaz CS / lacrymogène, et l'état « Incapable d'agir » posé par cette Nausée si aucune Paralysie ne le tient. Il ne soigne pas les dommages déjà subis. Le message dit ce qui a été retiré ; sans rien à retirer, la brique est bue quand même. Sur un personnage que le joueur ne contrôle pas, rien n'est consommé : le MJ s'en charge. Les effets de toxine portent désormais la toxine d'origine ; un effet plus ancien, ou d'une toxine personnalisée, est retiré sans distinction _(No Future p. 154)_. Voir [Toxines](Toxines).
- **Effets circonstanciels selon le métatype de la cible** — sous le champ **Quand ?**, un réglage « Métatype de la cible : est / n'est pas » plus un métatype ou la famille **Ork ou troll** (métavariantes comprises). Avec une cible désignée qui correspond, la case se coche d'office dans la fenêtre de jet, et reste décochable ; sans cible, ou face à une cible sans métatype (esprit, drone), elle reste à cocher à la main. Exemple : Trog effrayant, +3 en Intimidation, « n'est pas Ork ou troll » _(The Complete Trog p. 179)_. Voir [Effets circonstanciels](Effets-circonstanciels).
- **Effets sur les jets des autres** — nouvelle catégorie d'effet **Jets des autres** : un objet peut gêner ou aider les jets de **qui cible son porteur** (attaques, sorts, actions matricielles, Perception, social…) ou de quiconque lance un jet dans une **zone autour de lui** (rayon en mètres, vide ou 0 = toute la scène ; tout le monde, alliés ou ennemis selon la disposition des jetons, un neutre n'étant ni l'un ni l'autre). L'effet arrive coché d'office dans la fenêtre de jet, au nom de l'effet et de son porteur, et reste décochable. Réglage de monde : nom visible (défaut), libellé neutre ou rien ; un effet porté par un personnage de joueur est toujours nommé. Exemple de table, à saisir par le MJ : Rascal, −2 aux actions matricielles qui visent son porteur. Le RP-Tac n'est pas couvert _(pouvoir Dissimulation, Livre de base p. 398)_. Voir [Effets sur les jets des autres](Effets-sur-les-jets-des-autres).

### Corrections

- **Dissimulation** — elle est calculée pour les appareils aussi (elle restait à 0), et elle n'est plus bornée à 0 : un pistolet de poche à −4 ou un marqueur RFID à −6 gardent leur valeur _(Livre de base p. 422)_.
- **Nausée et Paralysie** — une toxine qui porte les deux ne pose plus qu'un seul état « Incapable d'agir ».
- **Mêlée hors d'allonge** — le refus « La cible est trop éloignée » est un avertissement visible, et plus une information fugace qu'on prenait pour une panne _(Livre de base p. 187)_.
- **Vitesse des esprits** — le sprint d'un esprit donne +2 m par succès, comme pour tout le monde, et non plus +5 ; sa nage suit la règle générale (+1 m par succès) _(Aetherologie p. 35)_.
- **Addiction aux focus** — l'indice est la Puissance totale des focus actifs, seuil 2, et l'entrée se lit enfin (la deuxième activation d'un focus plantait). **Attention** : une addiction aux focus enregistrée avant cette version n'est pas migrée ; elle reste invisible dans la liste jusqu'à la prochaine activation d'un focus, qui la répare. Pour repartir de zéro : la corbeille de la liste des addictions _(Livre de base p. 416)_.
- **Augmentation d'attribut (pouvoir d'adepte)** — elle n'agit que sur les réserves de dés : la Limite physique, le moniteur physique et l'Initiative restent ceux de l'attribut naturel, même quand le plafond de +4 coupe le gain. La défense, elle, profite du gain _(Livre de base p. 312)_.
- **Sorts résistés par un seul attribut** — la fenêtre de résistance accepte un second attribut vide : Diminution des réflexes se résiste avec la seule Réaction _(Grimoire des Ombres p. 109)_.
- **Objets du compendium sr5-compendiums (64 objets)** — corrigés au livre, dans une version locale du module que DjamZ installera lui-même : jusque-là, le module en place garde les anciens effets.
  - Félin : +2 en Discrétion, et non en Instruction _(Livre de base p. 76)_. Esprits mentors Aigle (+2 Perception) et Loup [Magicien] (+2 aux sorts de Combat) _(p. 324-325)_.
  - Balestra : −1 dé aux défenses, le signe était inversé ; Attaque à outrance : +2 à toutes les compétences d'attaque, une seule fois _(Run & Gun p. 134)_.
  - Filet, Filet mana, Liens, Liens mana, Diminution des réflexes : ces sorts **se résistent désormais** (Force + Constitution pour la Manipulation physique, Réaction pour Diminution des réflexes), et la cible perd un point par succès **excédentaire**. Auparavant, l'effet n'atteignait pas la cible et s'appliquait au lanceur qui maintenait le sort _(Livre de base p. 295 ; Grimoire des Ombres p. 109, 116)_.
  - Rumeur : +1 pour chaque défaut de la liste (Asocial, Écorché, Hostilité des esprits, Incompétent, Malchanceux, Paralysie en combat, Poseurs, SINner criminel, Gremlins, Illettré, Immunodéficience) ; les Addictions attendent une décision _(Livre de base p. 374)_.
  - Et aussi : Cereprax (+3 Logique), K-10, Mescaline rouge, Ossature renforcée (Titane), Solide comme un roc 4 (3 cases au plus par moniteur), Aveugle (−4 dés de Perception), Armure mystique (protège en combat astral), Psychose du surhomme _(Chrome Flesh p. 60, 186-188 ; Livre de base p. 312, 458 ; Run Faster p. 120, 123)_.
  - **Attention** : un objet déjà posé sur un personnage **garde ses anciens effets** tant qu'on ne le repose pas depuis le compendium (supprimer l'objet de la fiche, puis le reglisser).

---

## 13.0.0-djamz.10

_Alpha de test du fork. Trois réglages de monde neufs, décochés par défaut : système de lutte, Blindage du matériau de l'homoncule, pose automatique de l'état En course. À installer avec le Mégapack 2.0.15._

### Ajouts

- **Course et Sprint** — dans le sélecteur de déplacement du HUD, ils posent l'état **En course** : −2 aux actions, +2 en défense pour tout le tour, pas de −2 sur la résistance ; avec une Charge, le −2 devient +2. L'état tombe au tour suivant. Un réglage de monde, désactivé par défaut, le pose d'après la distance parcourue, et la règle de mesure se colore pour la marche, la course et au-delà _(Livre de base, p. 163-165, 179, 188 et 190 ; Run & Gun, p. 134)_. Voir [Course](Course).
- **Vision partagée et caméras** — l'œil du HUD d'un drone ou d'un appareil partage sa vision avec les joueurs choisis (Inviter au markage, action simple en combat). Un Fureter réussi donne un bouton **Voir par…**, valable tant que la mark tient. Drones et caméras voient avec leurs senseurs (nocturne, thermographique, ultrasons), et le corps d'un rigger plongé ne voit plus. La vision s'arrête seule si la mark disparaît, si le sans-fil est coupé ou si l'appareil est brické _(Livre de base, p. 229, 231, 239-243, 266-267, 446-449)_. Voir [Vision partagée et caméras](Vision-partagee).
- **Arts martiaux : localisations et Contre-prise** — Dim Mak, Choquer et Randori réduisent le malus des localisations qu'ils couvrent. Un test d'Évasion (saisie ou immobilisation) se lance depuis le bloc Arts martiaux ; avec la Contre-prise, une évasion réussie compte comme un renversement de situation. Les données arrivent avec le Mégapack 2.0.15 _(Run & Gun, p. 126-128, 133-135, 148-151)_. Voir [Arts martiaux](Arts-martiaux).
- **Système de lutte (option de monde)** — décoché par défaut. Maîtriser, saisir, renforcer, frapper, lâcher, s'évader et renverser la situation, avec des statuts liés sur les jetons, la prise comme seuil, la position avantageuse et les malus de la saisie ; la Contre-prise propose de se libérer ou de renverser. Le renversement et la Contre-prise demandent les techniques du Mégapack _(Livre de base, p. 188, 195-196 ; Run & Gun, p. 126, 133-138, 148-149)_. Voir [Lutte](Lutte).
- **Bandeau « Deck non configuré »** — onglet Matrice, tant que la collection d'attributs du cyberdeck actif n'est pas entièrement répartie _(p. 229)_. Voir [Matrice : IA, appareils et véhicules](Matrice-IA-et-appareils).
- **Bascule du sans-fil d'un véhicule** — icône sans-fil sur la ligne du véhicule, onglet Équipement, au même coût que pour les autres appareils _(p. 165 et 167)_ : un véhicule éteint peut revenir dans la défense matricielle. Voir [Matrice : IA, appareils et véhicules](Matrice-IA-et-appareils).
- **Matériau de l'homoncule** — liste sur sa fiche, tirée de la table des barrières _(p. 198)_ : la Constitution prend la Structure du matériau, le moniteur suit _(p. 301)_ ; « Autre » pour une saisie libre. Nouveau réglage de monde, décoché par défaut comme le livre : le Blindage du matériau en Armure. Voir [Fiche de personnage](Fiche-de-personnage).
- **Actions matricielles d'une IA hors appareil** — l'onglet Matrice liste ses actions ; chacune se lance par Émuler, imposé et proposé à la Profondeur _(Data Trails, p. 157 et 159)_. Nouvelle case **Action légale** dans la fenêtre de jet : cochée, l'émulation ne fait pas monter la Surveillance. Voir [Matrice : IA, appareils et véhicules](Matrice-IA-et-appareils).
- **Brouilleur matériel** — un équipement peut être un brouilleur de zone, directionnel ou crânien _(p. 443)_. Il s'allume depuis la fiche, son bruit baisse avec la distance et un cône de 30° se pose pour le directionnel. Le porteur le subit aussi, et le mode sans fil permet d'épargner des jetons ciblés. Voir [Matrice : IA, appareils et véhicules](Matrice-IA-et-appareils#brouilleur-matériel).
- **Ultrason et état Invisible** — nouvel état **Invisible** dans la palette du jeton : la vision ordinaire ne voit plus le jeton, la vision ultrasonique (halo bleu, 50 m) et la perception astrale le voient _(p. 449 et 294)_. Arbitrages de DjamZ : l'ultrason perce aussi l'Invisibilité physique, la résistance au sort et la pose de l'état restent manuelles. Les états du HUD tiennent désormais sur un jeton non lié, et **Mort** marque le personnage vaincu au combat (décision de DjamZ). Voir [Types de vision](Types-de-vision#lultrason-et-létat-invisible).
- **Contrôle de l'initiative** — avertissement non bloquant pour une action simple ou complexe jouée hors de sa phase ou à un score de 0 ou moins _(p. 162 et 164)_ ; avec **Bloquer une action qu'on n'a plus** coché, le score de 0 ou moins refuse l'action. Un test de compétence hors de sa phase ne coûte plus d'action, et deux interruptions d'un même geste additionnent leurs coûts _(p. 170)_. Voir [Tracker d'initiative](Tracker-d-initiative#les-actions).

### Corrections

- **Couper le sans-fil : toujours une action gratuite, pour tous les appareils** — avec le réglage « Exiger une IND » coché, couper le wifi d'un appareil coûtait une action simple sans IND ; c'est désormais toujours une action gratuite _(Livre de base p. 424)_. L'allumer garde son coût : gratuit avec une IND, simple sans _(p. 165 et 167)_. Ce changement touche **toutes les fiches** : armes, armures, équipements, implants, véhicules et drones. Voir [Réglages du système](Reglages-du-systeme).
- **Drone au sans-fil coupé** — la fiche du drone a son interrupteur sans-fil. Coupé, le drone sort de la défense matricielle de son propriétaire, et aucune action matricielle sans fil ne peut plus le viser (action matricielle, CI, forme complexe, résonance) _(p. 424)_ ; seule une connexion directe l'atteint _(p. 234)_, que le meneur joue en le rallumant. Voir [Matrice : IA, appareils et véhicules](Matrice-IA-et-appareils#véhicules-et-drones-asservis).

- **Percuter** — contre un piéton, les dégâts suivent de nouveau le tableau en mètres par tour, avec l'allure du véhicule (marche ou course, -3 dés à la course) _(p. 203-204)_. Entre véhicules, la Vitesse est multipliée selon le mode de déplacement _(Rigger 5, p. 184)_ ; × 4 pour l'avion à réaction, alors que la p. 179 dit × 3. Les arbitrages de DjamZ comblent les silences du livre : poussée vectorielle × 3, dirigeable × 1, arrondi au plus proche. Une vitesse relative nulle ne fait plus de dégâts. Les angles s'affichent dans l'ordre du livre. Voir [Modificateurs de jet](Modificateurs-de-jet#véhicules).
- **Briser l'arme** — la fenêtre du test de résistance n'affichait aucune arme, et la carte plantait dès que la VD atteignait la Structure. On choisit de nouveau l'arme et son matériau ; une VD modifiée inférieure ou égale au Blindage du matériau, diminué de la PA, clôt le test, l'arme intacte _(Run & Gun, p. 125 ; Livre de base, p. 198)_. Voir [Modificateurs de jet](Modificateurs-de-jet#attaques-ciblées).
- **Percuter, brouillage, Briser l'arme, fiches d'objet** — un piéton qui se défend contre Percuter ne reçoit plus le bouton « Test de pilotage (3) », réservé aux véhicules. Le brouillage des signaux se mesure dès la fin d'un déplacement de jeton, et non plus avec un déplacement de retard. Briser l'arme compare la VD au Blindage modifié par la PA, au lieu de la Structure _(p. 198)_. Une fiche d'objet qui ne peut pas s'ouvrir l'annonce par une notification au lieu de rester muette.
- **Deck, véhicule briqué, drone déployé** — la collection d'attributs d'un deck se répartit et deux attributs s'échangent sans scène affichée ; un véhicule au moniteur matriciel plein montre le triangle « briqué » et coupe son sans-fil _(p. 229)_ ; le drone déployé porte l'état sans-fil de son objet véhicule et le lui rend au rappel _(p. 265-270)_. Voir [Matrice : IA, appareils et véhicules](Matrice-IA-et-appareils#véhicules-et-drones-asservis).
- **Jeton non lié : boutons de la carte de défense** — une joueuse qui défend un PNJ non lié voyait sa carte sans aucun bouton (Encaisser, Immobiliser…), seul le meneur les voyait. Les boutons reviennent, y compris sur les cartes déjà dans le chat, et la carte retient désormais la scène et le jeton de son locuteur.

---

## 13.0.0-djamz.9.1

_Correctif seul ajouté à la djamz.9, pour toute partie depuis la djamz.6. À installer avec le Mégapack 2.0.14._

### Corrections

- **Fiches d'équipement** — depuis la djamz.6, ouvrir un équipement (onglet Objets ou fiche d'un personnage) ne faisait rien : un gabarit de la fiche n'était pas chargé. Elles s'ouvrent de nouveau.

---

## 13.0.0-djamz.9

_Alpha de test du fork. Aucun réglage de monde neuf. À installer avec le Mégapack 2.0.14._

### Ajouts

- **Participants d'un rituel** — Participer / Sceller, test d'équipe, Drain de chacun _(Livre de base, p. 51 et 298-299 ; Grimoire des Ombres, p. 122)_. Voir [Rituels](Rituels).
- **Premiers soins à travers une armure complète** — case **Armure complète**, effets divisés par deux _(p. 207)_. Voir [Moniteurs de condition](Moniteurs-de-condition).
- **Plafond de programmes d'une IA** — Profondeur × 2, sans dépasser les emplacements de l'appareil ; aucun hors appareil _(Data Trails, p. 157)_. Voir [Matrice : IA, appareils et véhicules](Matrice-IA-et-appareils).
- **Arts martiaux** — huit techniques réduisent le malus de leur attaque ciblée _(Run & Gun, p. 148-151)_. Voir [Arts martiaux](Arts-martiaux).
- **Manifestation du veilleur** _(p. 301)_, prise dans le Mégapack par le réglage automatique des pouvoirs de créature. Voir [Réglages du système](Reglages-du-systeme).
- **Sorts indirects de zone** — seuil de 3 et déviation comme une grenade _(p. 285)_. Voir [Sorts de zone, résistance et contresort](Sorts-de-zone-et-contresort).

### Modifications

- **La portée se cumule avec l'environnement** _(p. 176)_. Voir [Portées, couvert et environnement](Portees-couvert-environnement).
- **Dispersion par défaut : petite** (décision du meneur, _p. 182_).
- **Test étendu** : seule Repousser les limites, au premier jet, ajoutée à la réserve de départ. Voir [Limites, Chance et complications](Limites-Chance-et-complications).
- **Règle des six** : les 1 relancés ne comptent pas pour la complication _(p. 58)_.
- **IA qui change d'appareil** : ses marks restent sur l'ancien ; elle les retrouve si elle redevient sans appareil.
- **Véhicules** : Indice d'appareil = indice d'Autopilote _(p. 271)_ ; la défense matricielle propose les véhicules dont le sans-fil est allumé, asservis ou non _(p. 270)_.
- **Focus de Contresort** : seul le plus puissant compte ; catégorie vérifiée à la main _(p. 323)_.
- **Délai d'achat** sur le prix de base. Voir [Boutique et fourgue](Boutique-et-fourgue).
- **Un gabarit ne compte que sur sa scène** ; pour un acteur lié, la scène est celle du canevas.

### Corrections

- ⚠️ **Brouillage** : les succès s'ajoutent au bruit _(p. 239)_. Un brouillage lancé avant cette alpha est à **relancer**.
- ⚠️ **Gabarits d'avant cette alpha** : pas de migration ; supprimer et reposer le gabarit, retirer les orphelins d'aperçu à la main.
- Un appareil ne grille qu'à moniteur plein _(p. 229)_ ; choc d'éjection en RV _(p. 231)_ ; IA dissipée sans choc d'éjection _(Data Trails, p. 161)_.
- Arcs et armes de jet : action simple, sans recul progressif.
- Défenses actives, armure renforcée (arrondi au supérieur, _p. 397_), premiers soins (ni appareil ni drone), Seconde chance plafonnée par la limite _(p. 58)_.
- Portées de vision en mètres, converties dans l'unité de la scène. Voir [Types de vision](Types-de-vision).
- Résistance à un sort de zone demandée une fois par lancer ; résistance totale sans malus ; limite qui suit la Puissance changée.
- I Am the Firewall retiré au début de la passe du hacker, y compris quand le meneur y amène le tour à la main.
- Contresort : choisir le sort visé lit sa catégorie, le focus compte (10 dés au lieu de 4 dans le cas mesuré).
- Une soixantaine de plantages et de cas limites (appareil ou auteur supprimés, jeton non lié, meneur absent) : le détail est dans le rapport PDF de l'alpha.

---

## 13.0.0-djamz.8

_Version en cours, publiée le 4 octobre 2026. Alpha de test bâtie sur la 13.0.0-alpha.25 officielle._

### Ajouts

- **Stockages** — un onglet **Stockage** sur la fiche réunit planques, coffres, paquetages, caches et garages. Le contenu s'affiche en cases à icônes ou en liste détaillée, au choix de chaque joueur. Voir [Stockage et rangement](Stockage-et-rangement).
- **Garages** — un garage abrite un seul véhicule et demande le style de vie qui va avec _(Run Faster, p. 216)_. La fiche annonce l'exigence, le rangement la vérifie, et un réglage de monde permet de s'en passer.
- **Poser un sac au sol** — un stockage peut être déposé sur la carte, avec tout ce qu'il contient. Il devient un acteur fouillable par n'importe qui : une main prend un objet, une autre prend tout, et ce qui est pris va au personnage sélectionné. Une icône du [Token HUD](Token-HUD-et-statuts) ouvre le sac sans voler la sélection.
- **Dépouille à la mort** — option de MJ, éteinte par défaut : un personnage qui meurt laisse sur place une part réglable de ce qu'il portait.
- **Bien immatériel** — case sur l'équipement, pour qu'un contrat ou une licence ne soit pas proposé au rangement.
- **Créditubes certifiés** — un objet d'équipement peut porter une somme au porteur, avec sa contenance _(Livre de base, p. 445)_. Un bloc **Liquide sur soi** sur l'onglet Équipement récapitule ce que le personnage transporte, et deux boutons retirent ou déposent entre les comptes et le tube. Le liquide suit l'objet : il se donne, se planque et se vole. Voir [Argent et créditubes](Argent-et-creditubes).

- **Types d'esprit personnalisés** — le MJ peut décrire ses propres types d'esprit, en plus des 33 officiels : modificateurs d'attributs, compétences, initiative, moniteurs et pouvoirs. Une case _Basé sur_ fait hériter de tout un type officiel, et l'on ne saisit que ses écarts. Le type est un objet, donc rangeable en compendium et livrable dans un module. Il devient choisissable à la création d'un esprit, dans une tradition et dans les réserves d'invocation, et se range dans le navigateur de compendiums. Un bloc de la fiche montre ce que le type donne vraiment, héritage compris, et la fiche prévient quand un identifiant est déjà pris. Voir [Types d'esprit personnalisés](Types-d-esprit-personnalises).

- **Compendium de référence introuvable** — le MJ est prévenu à l'écran quand un esprit ou un sprite est créé sans aucun pouvoir ni arme, ou quand le compendium désigné n'existe pas. Jusqu'ici, seule la console le disait, et des invocations nues passaient pour un défaut de configuration du type. Voir [FAQ](FAQ).

- **Retour à la vision naturelle** — la fiche porte une ligne _Vision naturelle_ qui éteint toutes les visions spéciales d'un clic. Et les **yeux cybernétiques** sont reconnus par le système : comme le veut le livre, ils remplacent la vision du métatype, qu'il faut alors racheter comme amélioration _(Livre de base, p. 96 et 456)_. Un réglage de monde permet à une table de garder les deux. Voir [Types de vision](Types-de-vision).

- **Types de vision** — les modes de vision du jeton sont ceux de _Shadowrun_ : vision naturelle, nocturne, thermographique, ultrasonique et Perception astrale. Ceux de Foundry qui venaient d'un autre jeu ont disparu de la liste. Un jeton posé sur la carte reçoit désormais sa vision tout seul : celle qu'il a allumée, ou celle de son métatype _(Livre de base, p. 68)_. Allumer une vision sur la fiche change aussitôt ce que voit le joueur. Quatre réglages de monde donnent les portées. Voir [Types de vision](Types-de-vision).

- **Masquer le jet des tables** — réglage de monde, éteint par défaut : les cartes de tirage n'affichent plus le dé ni la face obtenue, seulement le résultat. Foundry ne le permettait que table par table ; celui-ci parle pour toutes, y compris celles qu'un module livre. Voir [Réglages du système](Reglages-du-systeme).
- **Donner le matériel tiré** — la carte d'un tirage remet aussi les objets, pas seulement l'argent : un bouton les copie sur le personnage sélectionné, avec les quantités tirées. Ce qui s'empile arrive empilé. Voir [Tables aléatoires](Tables-aleatoires).
- **Nuyens trouvés avec le butin** — une table aléatoire peut porter une formule de nuyens. Le montant est tiré avec le butin, affiché sur la carte, et le MJ le verse en un clic aux personnages sélectionnés, en parts égales. Voir [Tables aléatoires](Tables-aleatoires).
- **Tirage multiple plus propre** — les lignes identiques d'un même tirage sont groupées sur la carte, avec leurs quantités additionnées. Et une table _sans remise_ à qui l'on demande plus de tirages qu'elle n'a de lignes est remise en jeu au lieu de s'arrêter court en silence. Voir [Tables aléatoires](Tables-aleatoires).
- **Tables de butin** — une table aléatoire peut dire combien de fois on tire dessus, et une de ses lignes combien d'exemplaires elle donne. Une quantité posée sur une ligne qui renvoie vers une sous-table relance cette sous-table : « 1d3 armes » donne une à trois armes **différentes**. Reprend nativement ce que faisait le module Better Roll Tables, abandonné et inopérant en V13. Voir [Tables aléatoires](Tables-aleatoires).

- **Watchdog ouvre des actions d'interruption** — un hacker qui tient une mark Watchdog sur sa cible peut lancer **Détraquer** ou **Popup** hors de son tour pour −10 d'initiative, et **Isoler** pour −5 _(Kill Code, p. 45)_. Le choix apparaît dans la fenêtre de jet quand la mark est là et que ce n'est pas son tour, et il est refusé si l'initiative ne suffit pas. Voir [Tracker d'initiative](Tracker-d-initiative).

- **Quatre réglages de monde**, tous décochés ou neutres par défaut — **Mêlée : ignorer l'environnement s'il est égal pour les deux** (option du meneur, _Livre de base p. 188_) ; **Exiger une IND pour basculer le wifi en action gratuite**, avec une case **Relié par IND** sur la fiche (_p. 165 et 167_) ; **Bloquer une action qu'on n'a plus** (_p. 164-165_) ; **IA hors appareil** : Volonté, Intuition ou la plus haute des deux, pour la défense et la résistance (_Data Trails p. 157_). Voir [Réglages du système](Reglages-du-systeme).
- **Vision nocturne teintée de vert** — réglage de monde, décoché par défaut : la teinte des lunettes de vision nocturne, convention visuelle et non règle. La vision nocturne ne délave plus les scènes éclairées. Voir [Types de vision](Types-de-vision).
- **Remettre ses actions à neuf** — une entrée du meneur dans le menu d'un combattant lui rend toutes ses actions. Voir [Tracker d'initiative](Tracker-d-initiative#les-actions).
- **Déviation au 2D6 selon la ligne de tir** — la direction se tire sur le diagramme du livre, orienté du tireur vers le point visé, et c'est le gabarit du tir en cours qui bouge _(Livre de base p. 183)_. Le lance-grenades retrouve son bouton Déviation et dévie de 3D6. Voir [Portées, couvert et environnement](Portees-couvert-environnement#la-déviation).

### Modifications

- **Le coût d'une action d'interruption dépend de l'action.** Le tracker retirait 5 points d'initiative pour toutes ; il retire maintenant le prix propre à chacune — 5 pour la plupart, 10 pour Détraquer et Popup joués sur une mark Watchdog.
- ⚠️ **Un objet rangé ne compte plus.** Une armure à la planque ne protège plus, un cyberdeck rangé ne répond plus sur la Matrice, un focus rangé ne donne plus son bonus. L'objet quitte les listes qui servent à agir (Combat, Matrice, Magie) et reste grisé dans celles qui disent ce qu'on possède, avec la mention du stockage où il se trouve. Rien n'est modifié sur l'objet : le sortir le restitue tel qu'il était.

- ⚠️ **Simples et complexe sont liées** — par passe, deux actions simples **ou** une complexe _(p. 164)_ : l'une retire l'autre.
- **Wifi** — basculer un appareil coûte une action gratuite, plus une action simple _(p. 165)_.
- **Distances en mètres** — la scène est lue dans son unité (mètres ou pieds) et ramenée en mètres ; une scène neuve naît à 1,5 m par case ; un gabarit n'est plus rétréci à la taille de la carte. Voir [Configuration de scène](Configuration-de-scene).
- **Portée de mêlée** — comptée en cases entre les cases que couvrent les deux jetons, en hexagones sur une grille hexagonale ; la diagonale adjacente est toujours au contact.
- **Lampes d'arme** — leur bonus ne vaut que pour les tirs faits avec l'arme qui les porte, ni pour la défense ni pour la perception _(Run & Gun, p. 69)_. La lampe ordinaire donne enfin sa lumière partielle. Voir [Types de vision](Types-de-vision).
- **Environnement** — il se lit sur la scène affichée, avec un avertissement s'il n'y en a pas ; il s'applique aussi à la **défense contre un tir** (visibilité et lumière, avec la vision du défenseur, _p. 176_).
- **Soigner l'étourdissant d'abord** — la guérison naturelle des dommages physiques est refusée tant qu'il reste de l'étourdissant _(p. 207)_. Une carte tirée pendant l'étourdissement reste valable ensuite. Voir [Moniteurs de condition](Moniteurs-de-condition).
- **Redémarrer et se débrancher** — un redémarrage garde la répartition des attributs du deck, remet la Surveillance à 0 et efface les marks posées ; il est refusé sous verrouillage. Se débrancher sans verrou réussit d'office ; sous verrou, le jet est comparé à chaque verrou, et l'appareil redémarre une fois libre _(p. 244-246)_. Voir [Fiche de personnage](Fiche-de-personnage).
- **Moniteur plein** — un esprit dont l'étourdissant est plein est dissipé, comme un guetteur ou un homoncule plein _(p. 305)_ ; une brute pleine n'est morte que si la blessure physique dépassait sa Constitution _(p. 381)_ ; un personnage assommé se réveille quand ses cases redescendent.

### Corrections

- **Borne du brouillage** — un jeton posé exactement à 100 mètres d'un brouilleur était brouillé ou non selon l'événement qui déclenchait le calcul : le seuil était comparé de trois façons différentes dans le même fichier. Il est désormais inclusif partout, comme le livre l'écrit — « dans un rayon de 100 mètres » _(Livre de base, p. 239)_. Ce rayon appartient à l'**action** de brouillage ; le brouilleur que l'on achète suit une autre règle, sans rayon fixe _(p. 443)_. Voir [Portées, couvert et environnement](Portees-couvert-environnement).
- Le type d'objet **Drogue** n'apparaissait nulle part dans les listes de types : une drogue s'affichait sans type.
- **Tirage de table aléatoire** — chaque résultat renvoyait son texte sous son icône, au lieu de tenir sur une ligne : un générateur qui enchaîne dix sous-tables sortait en colonne de trous, deux fois trop haut. La carte est remise en lignes, ses titres de section prennent la typographie du thème, et un résultat qui tire un acteur n'étire plus sa plaque sur toute la largeur.
- **Attaques ciblées de mêlée** — Projeter au sol, Feinte, Renversement de situation et Désarmer n'apparaissaient jamais dans la liste, quelle que soit l'arme. Elles sont de retour _(Livre de base, p. 196 ; Run & Gun, p. 125-126)_.
- **Effets des attaques ciblées** — sonné, projeté, ralenti, aveuglé, hémorragie et les dégâts aux véhicules n'étaient proposés que si la cible avait encaissé au moins une case ; ils l'étaient même quand elle avait tout résisté _(Run & Gun, p. 126 et 128)_.
- **Techniques d'arts martiaux** — Feinte, Désarmer et Clouer sont ouverts à tous, la technique ne fait que réduire le malus ; Renversement de situation demande désormais la technique, nouvelle dans l'éditeur d'effets d'un art martial _(Run & Gun, p. 125-126)_.
- **Marqué !** — avec des traceuses, le choix envoyait Éblouissement : la cible était aveuglée et blessée au lieu de porter la balle dans son armure _(Run & Gun, p. 131)_.
- **Coup double / rafale dans le mille** — la pénétration d'armure comptait la PA de base de l'arme une fois de moins que la règle, et supposait des APDS _(Run & Gun, p. 130)_.
- **En torche !** — absent avec des gyrojet, et sans modificateur avec des gyrojet taser _(Run & Gun, p. 131)_.
- **Détraquer** — le bouton « Appliquer l'effet » ne faisait rien ; il pose désormais l'effet sur le persona, avec le nombre de succès du hacker comme seuil de libération _(Kill Code, p. 43)_.
- **Cibler un appareil** — se lançait avec Intuition au lieu de Logique _(Rigger 5, p. 34)_.
- **Embrouiller l'autopilote** — limité par Traitement des données et non plus par Attaque, et ne fait plus monter la Surveillance _(Rigger 5, p. 34 ; Livre de base, p. 232)_.
- **Popup (Cybercombat)** — limité par Attaque, comme la version Hacking l'est par Corruption _(Kill Code, p. 45)_.
- **Règles des actions matricielles** — le type, les marks, la légalité et l'attribut de limite d'une action viennent désormais du système et non des données enregistrées avec le personnage : une correction de règle s'applique aussi aux personnages existants.
- **Réserves de défense matricielles** — sept infobulles (Mascarade, Popup, Isoler, Taguer, Watchdog, Cibler un appareil) nommaient « Intuition + Firewall » ; elles nomment maintenant les attributs réellement lancés.
- **Drain d'un rituel** — le type (physique ou étourdissant) est celui décidé au scellement, d'après les succès du leader et son attribut Magie ; le jet de Drain le recalculait à partir des succès de l'opposition _(Livre de base, p. 299 et errata)_.
- **Attaques ciblées, précisions** — les deux yeux aveuglés ou les deux oreilles assourdies pénalisent toutes les actions ; Bandit manchot reste jusqu'aux soins ; une nouvelle Feinte remplace la précédente ; un Désarmer insuffisant pose le malus sur la prochaine phase de la cible ; Clouer retient les succès excédentaires de l'attaque ; Poignée de porte et Moteur de vitre ne font pas de dégâts _(Run & Gun, p. 125-129)_.
- **Watchdog** pose sa mark sur la cible _(Kill Code, p. 45)_ ; **Détecter le ciblage** affiche son seuil de 2 _(Rigger 5, p. 34)_.
- **Marks exigées par une action matricielle** — Une seule mark sur la cible suffisait pour lancer n'importe quelle action, même Rebooter ou Formater un appareil, qui en demandent trois. Le nombre de marks est maintenant vérifié avant le jet : sans assez de marks, le message « La cible n'a pas assez de marks » s'affiche et rien n'est lancé _(Livre de base, p. 240-244)_. Effacer une mark demande trois marks sur l'icône qui la porte _(Livre de base, p. 240)_. Deux limites restent : une action réservée au propriétaire demande une seule mark, car le système ne sait pas à qui appartient une icône _(Livre de base, p. 238)_ ; et les marks posées sur n'importe quel objet de la cible comptent, même un objet qui n'est pas asservi à son appareil _(Kill Code, p. 39)_.
- **Échec critique** — Il n'était jamais détecté : plus de la moitié de 1 sans aucun succès s'affichait comme une simple complication. La carte dit maintenant « Échec critique » _(Livre de base, p. 47)_, et les relances après coup le respectent : Repousser les limites relit la complication sur tous les dés lancés, Seconde chance garde l'échec critique, un échec critique met fin à un test étendu, et le 1D3 des premiers soins et de la guérison n'est tiré qu'une fois. Voir [Limites, Chance et complications](Limites-Chance-et-complications).
- **Vision nocturne en obscurité totale** — Elle retirait deux lignes de lumière en plus : un elfe dans le noir complet ne subissait que −1 au lieu de −6, au tir, en défense et en perception _(Livre de base, p. 447)_. La lampe torche à vision nocturne remonte toujours d'une ligne, donc −3 dans le noir _(Run & Gun, p. 69)_. Voir [Types de vision](Types-de-vision).
- **Yeux cybernétiques** — Une vision perdue (cyberyeux posés) restait allumée sur le jeton et dans les dés ; elle s'éteint partout, et se rallume si le personnage la retrouve. Seuls les yeux portés remplacent la vision, et le réglage décoché vaut aussi pour les yeux du module « Shadowrun 5 - Compendiums ». Voir [Types de vision](Types-de-vision).
- **Sac posé au sol** — Un sac fouillé puis ramassé rendait à son propriétaire ce qu'un autre venait d'y prendre ; un double clic sur « Prendre » donnait l'objet deux fois ; une armure portée ressortait retirée ; « Qui prend ? » proposait des commlinks et des decks. Voir [Stockage et rangement](Stockage-et-rangement).
- **Vente à un contact** — Une vente pouvait être payée deux fois, ou payée pour un objet déjà parti. L'encaissement passe désormais par le MJ connecté. Voir [Boutique et fourgue](Boutique-et-fourgue).

- **Tests étendus** — chaque nouveau jet repart de la réserve de base, sans relancer les dés de Chance des jets précédents ; la Chance d'un jet se lit sur ce jet seul ; un échec critique effacé par la Chance rouvre le test. Voir [Limites, Chance et complications](Limites-Chance-et-complications).
- **Premiers soins** — le bouton soignait le soigneur au lieu du patient ciblé ; un esprit n'était pas soigné ; le choix du moniteur suit ceux qu'a le patient.
- **Moniteurs** — ils pouvaient dépasser leur nombre de cases, et l'excédent mangeait la guérison suivante.
- **Tests sociaux** — la résistance prend la réserve et la limite que donne la table _(p. 143)_ ; contre l'Intimidation et la Représentation, ni les bonus de limite ni les bonus de dés de la compétence de la cible ne comptent plus (elle résiste avec Charisme + Volonté) ; la carte de résistance clôt le test, et celle de l'Escroquerie s'intitule « Test opposé ».
- **Renversement** — seules les attaques renversent : armes, grenades, CI Catapulte, attaques matricielles et formes complexes offensives. Une drogue (la descente du Cram), le Drain, une toxine ou le choc de déconnexion ne renversent plus.
- **Défense totale** — cochée dans le dialogue de défense, elle n'appliquait ni son effet ni ses −10 d'initiative ; avec une défense active, leurs coûts se paient ensemble _(p. 170)_.
- **Encaisser des dommages matriciels** — la Résonance d'un technomancien et le Volume de nanites d'une tête nanite n'étaient pas lancés.
- **IA hors appareil** — elle peut se défendre contre une action matricielle, encaisse sur son moniteur de noyau et garde les marks sur son persona. **Émuler** monte la Surveillance une seule fois par jet, aussi pour une Recherche matricielle, par les succès si la Chance a repoussé les limites _(Data Trails p. 159)_ ; le score ne passe plus sous 0.
- **Esprits** — l'aide d'un esprit lié dépense bien un service, même quand l'esprit appartient au meneur ; l'interrupteur de matérialisation et les champs d'en-tête (Puissance, niveau, indice, type) sont de retour sur la fiche V13.
- **Drogues** — la table d'interactions ne reconnaissait que le total 4 (les autres infligeaient 10P) ; un résultat de 7 à 9 déclenche bien les descentes aussitôt ; une drogue reprise pendant sa propre descente ne compte plus dans l'interaction ; la durée tirée n'est plus perdue _(Chrome Flesh, p. 196-197)_.
- **Feu et acide** — la VD du feu montait 3, 31, 311… ; celle de l'acide ne baissait jamais.
- **Boutique et fourgue** — une réserve de 0 dé ne lance plus de test ; une complication demande plus de la moitié des dés sur 1 ; les réserves sont celles de la fiche. Voir [Boutique et fourgue](Boutique-et-fourgue).
- **Jeton non lié** — le tour suivant ne plante plus, et la Surveillance monte sur le jeton et non sur l'acteur de base.
- **Verrou des actions** — désactiver un focus faisait passer l'action gratuite sous zéro, et deux bascules rapides (focus, wifi) pouvaient laisser le verrou coincé. Chaque bascule attend la précédente, et le verrou se libère quelle que soit l'issue.
- **Aide au survol** — elle ne capte plus le clic sur le libellé qu'elle recouvrait.

---

## Versions antérieures

Les notes de version antérieures à la mise en place de ce wiki sont consultables dans les
[releases du dépôt](https://github.com/shadowfoundry/sr5/releases).
