# Réglages du système

> **À partir de la djamz.13** — les réglages du système ont leur propre fenêtre, rangée par onglets. Avant, ils se trouvaient en une seule longue liste dans **Réglages → Configurer les réglages → Shadowrun 5**.

## La fenêtre « Réglages Shadowrun »

Dans **Réglages → Configurer les réglages → Shadowrun 5**, il ne reste plus qu'un bouton : **Ouvrir les réglages**. Il ouvre la fenêtre **Réglages Shadowrun**, avec un onglet par famille :

| Onglet | Ce qu'on y trouve |
|---|---|
| **Préréglages** | le bouton **Choisir un préréglage** (MJ seul) : une automatisation et des règles posées en une fois, et vos propres réglages enregistrés — voir [Préréglages](#préréglages-monde-depuis-la-djamz13) _(depuis la djamz.13)_ |
| **Interface** | apparence, aide, jet masqué des tables, effets portés par les autres, journal de développement |
| **Verrous de règles** | le bouton **Régler les verrous** (MJ seul) : quelles règles du livre le système fait respecter en refusant une action — voir [Verrous de règles](#verrous-de-règles-monde) |
| **Combat** | rechargement, attaques ciblées, lutte, course, environnement en mêlée, soins sous le feu ennemi et médikits avancés (Balles et Pansements), options RG1 à RG6 de Run & Gun _(depuis la djamz.13)_ |
| **Magie** | réactifs, Drain des sorts innés, masque du mentor, laisse des esprits, homoncule, coût d'une bulle de façonnage _(à partir de la djamz.13)_ |
| **Matrice** | Grilles, Kill Code, IA hors appareil, IND et sans-fil |
| **Rigging** | actions matricielles de Rigger 5, conduite avancée de Rigger 5.0, modifications des drones |
| **Couronne du PAN** | visibilité et plafond d'ambiance (MJ), ouverture, touche de la vue RA et ambiance (chacun pour soi) — voir [Couronne du PAN](Couronne-du-PAN) |
| **Perception et vision** | yeux cybernétiques, portées de vision, teinte verte |
| **Corps, santé et augmentations** | compétence Vol, plafond des augmentations, failles d'Essence, lots, maladies, sevrage, mois lunaire des infectés |
| **Pillage et butin** | vol à la tire, dépouille _(l'onglet s'appelait « Objets et stockage » jusqu'à la djamz.12)_ |
| **Boutique** | le bouton **Configurer la boutique** (rayons et acheteurs), puis l'achat, la création, la livraison et la revente |
| **Calendrier** | année de départ, temps du combat, échéances montrées aux joueurs et aux joueuses |
| **Outils du MJ** | registre des factions, réparation de la Négociation, jetons créés en cours de partie, compendiums de référence (et leurs compendiums supplémentaires), effets des objets écrits par le MJ seul |

_Depuis la djamz.13_ : l'onglet **Interface** passe en tête ; **Soins sous le feu ennemi** et **Médikits avancés** passent dans Combat, **Compétence Vol** dans Corps, santé et augmentations ; « Objets et stockage » devient **Pillage et butin**. Chaque réglage tient sur sa ligne : un losange devant son titre, sa case en bout de ligne sur une seule colonne, une liste de choix sous sa description. Aucune valeur ne change.

Ce qui change, et ce qui ne change pas :

- **Aucune valeur n'est perdue** : chaque réglage garde son nom interne, sa portée et sa valeur par défaut. Un monde existant retrouve ses réglages tels quels, dans leur nouvel onglet.
- Chaque réglage **rappelle sa valeur par défaut** à la fin de sa description (« Défaut : décoché. »).
- Une petite étiquette signale ce qui s'écarte du livre de base : **option du livre** (une règle optionnelle imprimée, en bleu) ou **règle maison** (une règle qu'aucun livre ne donne, en rouge). Le champ de recherche en haut à gauche les trouve : tapez « maison » ou « option du livre » pour les voir toutes, onglet par onglet.
- **Le joueur ou la joueuse** qui ouvre la fenêtre n'y voit que ses propres réglages (couronne du PAN, interface) : les réglages de monde et les sous-menus du MJ n'apparaissent pas.
- **Enregistrer** et **Réinitialiser** fonctionnent comme dans la fenêtre de Foundry, rechargement proposé compris.

## Préréglages (monde) _(depuis la djamz.13)_

Onglet **Préréglages**, en tête de la fenêtre, bouton **Choisir un préréglage** (réservé au MJ). Deux choix, chacun à « Ne rien changer » au départ :

- **Automatisation** : **Légère** ou **Avancée** ;
- **Règles** : **Livre et suppléments**, **Règles maison** ou **Mélange**.

Sous les deux choix, la liste **Ce qui changera** donne, réglage par réglage, la valeur actuelle et la nouvelle, **avant** d'appliquer. **Appliquer** pose ces valeurs (et propose de recharger si l'un des réglages le demande). Un préréglage ne verrouille rien : chaque réglage se change ensuite dans son onglet, comme avant.

**Mes réglages** : **Enregistrer mes réglages** garde tous les réglages de monde de la fenêtre et les verrous de règles tels qu'ils sont (avec la date et le nom du MJ) ; **Rétablir mes réglages** les remet, après une confirmation. Les réglages propres à chaque utilisateur (interface, couronne du PAN) ne sont ni enregistrés ni rétablis.

Ce que chaque préréglage pose :

| Préréglage | Valeurs posées |
|---|---|
| **Automatisation légère** | les sept familles des [Verrous de règles](#verrous-de-règles-monde) et leurs cases **décochées** ; **Poser l'état « En course » d'après la distance** décoché ; **Calendrier : le combat avance l'heure** décoché ; **Exiger une IND pour basculer le wifi** décoché ; **Livraison des achats** : immédiate |
| **Automatisation avancée** | les sept familles et leurs cases **cochées** (le livre) ; **« En course » d'après la distance** coché ; **le combat avance l'heure** coché ; **IND pour le wifi** coché ; **Livraison des achats** : après le délai de recherche _(Livre de base p. 420)_ |
| **Livre et suppléments** | cochés : attaques ciblées, lutte, mêlée sans environnement égal, soins sous le feu ennemi, médikits avancés, masque du mentor, laisse des esprits, Kill Code, Score de Surveillance gardé par le MJ, actions matricielles de Rigger 5, conduite avancée de Rigger 5.0, failles d'Essence, lots d'augmentations, gamme gamma, GreyWare ; toutes les règles maison à leur défaut (décochées) |
| **Règles maison** | cochés : recharger sans dépenser d'action, Blindage du matériau de l'homoncule, serveurs asservis (« nodes »), cryptage des messages commcode, émulation des IA à moitié de l'indice, le voleur choisit l'objet, dépouille à la mort, achats hors limites de création, livraison express ; toutes les options des livres à leur défaut, c'est-à-dire le livre de base (attaques ciblées et Score de Surveillance gardé par le MJ cochés, le reste décoché) |
| **Mélange** | les options des livres **et** les règles maison des deux lignes précédentes, toutes cochées |

Ce qu'aucun préréglage ne touche : les **options de combat RG1 à RG6** de Run & Gun (le livre demande de les choisir une à une, _Run & Gun p. 121_), les réglages à choix ou à nombre (réactifs, modifications des drones, portées de vision, figures de la boutique…) et tout ce que chaque utilisateur règle pour soi.

Le choix **Livre / Léger** de la fenêtre des Verrous de règles est **passé ici** : c'est l'automatisation avancée / légère. Un **monde neuf** pose toujours, une seule fois, sa question au premier chargement. _Depuis la djamz.13_, elle propose trois choix : **Automatisation : Légère** et **Automatisation : Avancée** appliquent le préréglage d'automatisation du même nom de ce menu (Avancée = le livre, présélectionnée) ; **Automatisation : Personnalisée** n'applique rien et ouvre les Réglages Shadowrun sur l'onglet Préréglages. La moitié « règles » n'est pas touchée. Fermer la fenêtre applique **Avancée**. Mesuré en jeu : les trois choix proposés, Avancée cochée ; Personnalisée ne change aucun réglage et ouvre l'onglet Préréglages ; fenêtre fermée, les verrous et l'automatisation avancée posés ; Légère, toutes les cases levées et l'automatisation légère posée.

## Verrous de règles (monde)

> **À partir de la djamz.13.** Premier pas de l'« automatisation légère » : la fenêtre et ses cases existent. Les sept familles agissent : Actions et initiative avec sa case « Bloquer une action qu'on n'a plus », Portée et cibles, Munitions et armes, Magie, Matrice, Corps et soins, et Objets avec ses deux cases garages et kit de serrurerie.

À plusieurs endroits, le système **refuse une action** au nom d'une règle du livre : plus d'action dans la passe, cible hors de portée, munitions insuffisantes, esprit déjà lié, marks manquantes… Une table qui joue plus librement peut lever ces refus, **famille par famille**, sans rien perdre des calculs.

Onglet **Verrous de règles**, bouton **Régler les verrous** (réservé au MJ : le joueur ou la joueuse ne voit pas cet onglet).

- **Préréglage** : _depuis la djamz.13_, le sélecteur **Livre / Léger** a quitté cette fenêtre pour le menu [Préréglages](#préréglages-monde-depuis-la-djamz13) : **automatisation avancée** coche toutes les cases, **automatisation légère** les décoche toutes. Ici ne restent que les cases, qu'on touche une à une. (Jusqu'à la djamz.12 : **Livre** (tout coché), **Léger** (tout décoché) ou **Personnalisé**, dans cette fenêtre.)
- **Une case par famille** : Actions et initiative · Portée et cibles · Munitions et armes · Magie · Matrice · Corps et soins · Objets. La famille **Actions et initiative** couvre le rechargement sans l'action nécessaire, l'interruption sans assez d'initiative _(Livre de base p. 170)_, la parade ou le blocage sans la compétence _(p. 191-192)_ et la Chance pendant un test étendu ; elle porte une case **Bloquer une action qu'on n'a plus** (actions par passe et score d'initiative à 0 ou moins, _p. 162-165_). **Cette case ne lève pas le refus de rechargement** : il faut décocher la famille. La famille **Portée et cibles** couvre le tir au-delà de la portée extrême _(Livre de base p. 186)_, la cible hors d'allonge en mêlée _(p. 187)_, plus d'une cible pour une attaque, l'éventail du lance-flammes (trop de cibles, hors de portée, trop écartées, _Gun H(e)aven 3 p. 3_), la fouille au corps sans être au contact _(p. 422)_ et le crochetage loin de la serrure. Levée, un tir au-delà de la portée extrême part avec le malus de la portée extrême, une grenade garde son gabarit, une attaque à plusieurs cibles vise la dernière ciblée ; un crochetage reste refusé quand le jeton du personnage n'est pas sur la scène de la serrure. La famille **Munitions et armes** couvre le tir de couverture sans aucune balle (avec moins de 20 balles, la zone se réduit de 1 m par tranche de 2 balles manquantes et le tir part, _Livre de base p. 181_ ; depuis la djamz.14) et le balayage du lance-flammes avec moins de 2 unités _(Gun H(e)aven 3 p. 3)_, le rechargement en combat d'une arme à percussion autrement que balle par balle _(Gun H(e)aven 3 p. 3)_, le remplissage coup par coup d'un chargeur en combat, l'insertion d'un chargeur sans retirer l'ancien en combat, le sans-fil d'une arme Vintage _(Gun H(e)aven 3 p. 3)_ et la capacité pleine d'un accessoire _(Livre de base p. 447)_. Levée, le tir part avec les balles qui restent et le chargeur s'arrête à 0 ; l'arme à percussion se recharge comme une autre arme à barillet ; le remplissage coup par coup coûte une action complexe ; l'amélioration se monte au-delà de la capacité. Les autres modes de tir n'ont jamais été refusés : une rafale longue avec 3 balles part, avec ou sans la famille. La famille **Corps et soins** couvre le bioware rejeté par une qualité _(Livre de base p. 89)_, une seconde ossature renforcée ou une ossature à côté d'une augmentation de densité osseuse (à l'installation comme à l'activation, _p. 458 et 462_), l'achat qui ferait tomber l'Essence à 0 _(p. 54)_, les dommages physiques soignés naturellement avant l'étourdissant _(p. 207)_, le sort qui ne stabilise pas _(Balles et Pansements p. 15-16)_, le NanoScrub en aérosol et les Overwriters résolus d'un coup en combat _(Dark Terrors p. 87)_, et le médikit absent _(p. 208)_. Levée, le joueur ou la joueuse installe l'implant (le MJ reçoit la liste des implants et la raison du refus levé, **et le registre des implants le note comme les autres**), achète, soigne ; le MJ stabilise ou traite quand même (un sort stabilise alors sans réduire les malus, comme tout sort). Le médikit absent n'a pas d'indice à lire : la valeur reste 0, le joueur ou la joueuse n'est plus réprimandé, et l'indice d'un kit absent de la fiche se saisit dans le modificateur **Divers**. Le MJ, lui, reste interrogé comme avant pour un implant rejeté ou une Essence à 0, famille cochée ou non. Un aérosol d'Overwriters trop faible (indice 0) reste refusé : il n'y a rien à traiter. La famille **Magie** couvre toute magie sous Blight _(Balles et Pansements p. 141)_ : sort, rituel, conjuration, contresort, alchimie et pouvoir d'adepte, mais aussi activer un focus, un pouvoir d'adepte ou un sort maintenu, passer en perception ou en initiative astrale, et rejoindre un rituel ; elle couvre aussi le participant à un rituel sans attribut Magie, le rituel contractuel sans participant _(Grimoire des Ombres p. 122)_, le façonnage de sorts au-delà de la Magie _(Livre de base p. 329)_, l'esprit déjà lié et la préparation dont le Potentiel est tombé à 0 _(p. 309)_. Levée, le sort part, le focus s'active, l'esprit se lie de nouveau (ses services s'ajoutent), la préparation se déclenche, le rituel contractuel se scelle seul. **Ce que le Blight retire aux valeurs reste retiré** : un focus activé ne donne rien, un pouvoir d'adepte reste sans effet, la réserve de contresort reste à 0, et la carte d'un participant sous Blight n'apporte aucun succès au rituel ; pour lever tout l'effet, le MJ retire le Blight de la fiche. Le façonnage garde la valeur saisie, et la réserve de dés et le rayon de la zone la suivent (le façonnage ne touche pas au Drain, _p. 329_) ; une valeur positive reste refusée, ce n'est pas un façonnage. Un participant sans compétence de Rituel apporte 0 dé, mais reçoit son bouton de Drain comme les autres. La famille **Matrice** couvre l'action de Résonance sans Résonance _(Livre de base p. 240)_, le drone au sans-fil coupé visé par une action matricielle, une CI, une forme complexe ou une action de Résonance _(p. 424)_, les marks insuffisantes sur la cible ou sur un fichier _(p. 238)_, le reboot sous verrouillage de connexion _(p. 231, 244)_, l'Émulation au-delà de la Profondeur _(Data Trails p. 159)_, **Je suis le firewall** au-delà du Traitement de données et **Intervenir** sur plus d'un allié _(Kill Code p. 43-44)_, l'Espionnage sans mark pour voir par l'appareil _(p. 241)_ et le PAN plein au-delà d'Indice × 3 _(p. 233)_. Levée, l'action part ; dans le menu radial de la couronne du PAN, les actions grisées faute de marks, de Résonance ou de propriété redeviennent actives (leur raison reste au survol) et le jet prévient le MJ. Une action de Résonance part avec la Résonance de la fiche (0 dé) ; l'Émulation garde l'indice saisi, et le malus de dés et la limite le suivent ; le drone au sans-fil coupé se défend et résiste ; l'Espionnage dure sans mark tant que la famille reste levée ; le PAN accepte un appareil de plus que son maximum, y compris à la demande du joueur ou de la joueuse. La famille **Objets** couvre le rangement plein ou trop petit pour ce qu'on y met, le vol à la tire et la dissimulation d'un objet sans Escamotage _(Livre de base p. 135)_, la prise de lutte sur quelqu'un qui est déjà tenu (ou par quelqu'un qui tient déjà, _p. 195_) le concepteur de drogues sans Chimie _(Chrome Flesh p. 194)_, et la modification de véhicule ou de drone au-delà de ses emplacements _(Rigger 5.0 p. 153-154)_, ou de ses Points de Modification sous la règle optionnelle _(p. 126-127)_. Levée, le sac prend ce qu'on y met au-delà de sa place ; la modification se monte quand même ; le vol et la dissimulation partent au jet, **avec la réserve de la fiche** : l'Escamotage ne s'utilise pas par défaut, donc sans la compétence la réserve est de 0 dé, et le MJ ajoute ce qu'il veut dans **Divers** ; la seconde prise s'ajoute à la première (le personnage porte alors deux prises, chacune avec sa carte) ; le bouton du concepteur apparaît pour le joueur ou la joueuse, et la drogue attend l'accord du MJ comme avant, jamais pour un personnage qui n'est pas le sien. La famille Objets porte en plus deux cases qui étaient des réglages à part : **Vérifier le Niveau de vie des garages** _(Run Faster p. 216)_ et **Le crochetage exige un kit de serrurerie** _(Livre de base p. 450)_ ; chacune ne joue que si la case Objets est cochée. Décochée, le garage prend le véhicule et le crochetage se fait à mains nues, et le MJ en est prévenu (avant la djamz.13, ces deux réglages décochés laissaient passer sans rien dire).
- **Coché**, le système applique la règle du livre et refuse l'action, avec son message habituel. **Décoché**, il s'écarte du livre : l'action part quand même, les calculs et les compteurs ne changent pas (un malus reste un malus, un chargeur ne passe jamais sous zéro), et **le MJ reçoit un murmure** dans le chat (par exemple : _Clo : règle « Munitions et armes » levée, l'action est partie. Motif du refus levé : Ce mode de tir demande 20 unités de munitions, il en reste 3._) : il dit que l'action est partie, puis le refus habituel en motif, une seule fois par personnage, par message et par tour de combat. Ce murmure est écrit par le navigateur du MJ actif : le joueur ou la joueuse qui a agi ne le voit pas dans son chat. Sans MJ connecté, l'action part sans murmure. Le MJ qui agit lui-même reçoit une simple notification.
- **Le MJ n'est jamais bloqué par les verrous de règles** _(depuis la djamz.13)_ : case du même onglet, **décochée par défaut** (le MJ est refusé comme tout le monde, comme avant). Cochée, quand le MJ agit lui-même (un PNJ, ou un personnage qu'il mène), un verrou coché ne l'arrête pas : l'action part et une notification lui dit quelle règle il a passée, comme pour un verrou levé. Les joueurs et les joueuses suivent toujours les cases. Elle porte sur les refus que le système passe par les verrous ; une demande qu'un joueur ou une joueuse envoie et que le navigateur du MJ traite (lutte, fouille au corps, ajout au PAN) suit les cases, pas cette exception. Aucun préréglage ne la pose : l'automatisation légère lève déjà tout. Mesuré en jeu : munitions insuffisantes, refusé case décochée, l'action part case cochée.
- **Ce qui ne se lève jamais** : les registres et les champs réservés au MJ, les cartes à usage unique (on n'encaisse pas deux fois la même attaque), les nuyens, les réactifs et la Chance déjà dépensée, les droits de Foundry, une tradition par personnage, et les issues d'un calcul (hors de la zone d'un sort, seuil non atteint…).
- **La boutique** garde ses propres règles (acheteurs, plafonds de création, disponibilité) dans l'onglet Boutique.

**À la mise à jour, aucun monde ne change de comportement** : la première fois que le MJ s'y connecte, les cases reprennent les valeurs des trois anciens réglages (**Bloquer une action qu'on n'a plus** → sa case de la famille Actions et initiative ; garages et kit de serrurerie → leurs cases de la famille Objets). Ces trois réglages quittent les onglets Combat et Objets et stockage. Comme **Bloquer une action qu'on n'a plus** était décoché par défaut, un monde qui ne l'avait pas touché arrive en **Personnalisé**, cette case décochée : les actions y passent toujours, comme avant (le MJ reçoit désormais un murmure). Le préréglage **Livre** les fait respecter.

**Pourquoi une case dans la famille, et pas la famille elle-même** : l'interruption, la défense active et la Chance refusaient dans **tous** les mondes, quel que soit l'ancien réglage. Si la famille avait repris l'ancien réglage, décoché presque partout, ces refus auraient disparu sans que personne n'ait rien décoché. La famille reste donc cochée à la mise à jour, et c'est la case qui reprend l'ancien réglage. Le rechargement, qui refusait lui aussi partout, suit la famille pour la même raison. Un **monde neuf** démarre au préréglage **Livre**, tout coché ; au premier chargement, une fenêtre demande une seule fois au MJ le préréglage qu'il préfère : **Automatisation : Légère**, **Avancée** (présélectionnée, le livre) ou **Personnalisée** (rien n'est appliqué, l'onglet Préréglages s'ouvre). Fermer la fenêtre applique **Avancée**, et le choix se change ensuite dans le menu [Préréglages](#préréglages-monde-depuis-la-djamz13) _(depuis la djamz.13)_. Un monde existant ne voit jamais cette fenêtre.

Le détail de chaque réglage suit, par thème.

Deux portées coexistent :

- **Monde** (🌍) — le MJ décide pour toute la table. Ces réglages changent les règles appliquées.
- **Utilisateur** (👤) — chacun règle pour soi. Ces réglages ne changent que l'affichage.

Les réglages marqués ↻ demandent de recharger la page pour prendre effet : c'est normal.

> Depuis la djamz.8 — après **Enregistrer**, Foundry pose **une seule** question « recharger maintenant ? », une fois tous les réglages enregistrés. Pour un réglage de monde, répondre **Oui** recharge aussi la page de tous les joueurs et joueuses connectés ; répondre **Non** garde les réglages, qui s'appliqueront au prochain rechargement.
>
> Avant la djamz.8, la page se rechargeait d'elle-même au premier réglage ↻ modifié, et **les réglages suivants de la fenêtre n'étaient pas enregistrés**. Si vous changez plusieurs réglages ↻ d'un coup sur une version plus ancienne, vérifiez-les après le rechargement.

---

## Règles optionnelles (monde)

Ce sont les interrupteurs qui décident quelles règles le système applique. Ils correspondent à des ouvrages officiels : n'activez que ce que votre table utilise réellement.

| Réglage | Défaut | Ce que ça change |
|---|---|---|
| **Utiliser les Grilles matricielles** ↻ | activé | Applique les règles de Grilles (Livre de base p. 234-235) : malus de saut de grille, grilles publiques et locales. |
| **Utiliser les règles d'attaques ciblées** ↻ | activé | Débloque les attaques ciblées de _Run & Gun_ (p. 125-131) dans le dialogue d'attaque. |
| **Utiliser les règles de Kill Code** ↻ | désactivé | Ajoute les règles matricielles de _Kill Code_. |
| **Seuil de la convergence** _(depuis la djamz.17)_ | 40 | Valeur du livre _(Livre de base p. 233, Kill Code p. 35)_, onglet Matrice : le Score de Surveillance auquel la grille converge ; une autre valeur est une règle maison. La qualité Recherché par DIEU l'abaisse de 10 _(Data Trails p. 53)_. Au passage du seuil, le MJ reçoit une carte « Appliquer la convergence » (sauf si le module Matrice est actif : il l'annonce lui-même, au même seuil). |
| **Score de Surveillance gardé par le MJ** | activé | Règle du livre _(Livre de base p. 233)_, onglet Matrice : quand le Score de Surveillance monte, seul le MJ en voit le chiffre ; le joueur ou la joueuse le connaît par l'action **Vérifier son Score de Surveillance** ou le programme Surveillance. Décoché, le chiffre s'affiche aussi chez la personne qui a agi. La fiche le montre toujours au MJ, et à qui fait tourner le programme Surveillance. |
| **Utiliser le système de lutte** ↻ | désactivé | Saisie, immobilisation, évasion et renversement de situation _(Livre de base p. 195-196, Run & Gun p. 126 et 133-138)_ : statuts liés sur les jetons, prise et seuils calculés, position avantageuse et malus appliqués. Décoché, rien ne change. Voir [Lutte](Lutte). _Depuis la djamz.10._ |
| **Utiliser les actions matricielles de Rigger 5** ↻ | désactivé | Ajoute les actions matricielles propres au rigging. |
| **Règles de conduite avancées (Rigger 5.0)** | désactivé | Option écrite dans le livre _(Rigger 5.0 p. 175-185)_ : la poursuite suit Rigger 5.0 (Vitesse actuelle bornée par l'Accélération, portée Contact, terrain en six crans). Décoché, la course-poursuite du livre de base _(p. 204-205)_. Voir [Poursuites](Poursuites). _Depuis la djamz.13._ |
| **Modifications des drones** | Emplacements | Option écrite dans le livre _(Rigger 5.0 p. 126-128)_ : **Points de Modification** au lieu des emplacements, pour les drones seulement (les véhicules gardent leurs emplacements). Le défaut reste la règle principale, les emplacements _(p. 153)_. Voir [L'Atelier](Rigging#latelier). _Depuis la djamz.13._ |
| **Compétence Vol pour les personnages** ↻ | désactivé | Ajoute la compétence _Vol_ aux fiches de PJ, dans le groupe Athlétisme. Utile pour une table avec des métatypes ailés. |
| **Masquer le jet sur les tables aléatoires** ↻ | désactivé | Retire le dé et la face obtenue des cartes de tirage : il ne reste que le résultat. Le tirage a toujours lieu, et aucune table n'est modifiée. |
| **Mêlée : ignorer l'environnement s'il est égal pour les deux** | désactivé | Option du meneur écrite dans le livre _(Livre de base p. 188)_ : quand l'attaquant et le défenseur subissent le même malus de lumière et de visibilité, chacun calculé avec sa propre vision, il est ignoré des deux côtés. Décoché, il s'applique à tout le monde. Voir [Portées, couvert et environnement](Portees-couvert-environnement#modificateurs-environnementaux). |
| **RG1 : pas de limite d'attaques par phase d'action** | désactivé | Option de _Run & Gun_ (p. 121-122), onglet Combat. Le système ne compte pas les attaques par phase d'action : la case note le choix de la table, rien ne change dans les jets. _Depuis la djamz.13._ |
| **RG2 : modificateurs de taille de cible** | désactivé | _Run & Gun_ p. 122. Une attaque à distance gagne ou perd des dés selon la taille de la cible : métahumain ou créature par Force + Constitution (2 à 4 : −1 ; 5 à 10 : 0 ; 11 à 15 : +1 ; au-delà : +2), drone par sa catégorie (micro −3, mini −2, petit −1, moyen 0, grand +1), véhicule +1. La ligne « Taille de la cible (RG2) » s'ajoute au jet. Une attaque de mêlée garde sa réserve : la règle parle de tir. Un drone posé par le MJ sans objet véhicule n'a pas de catégorie : 0. _Depuis la djamz.13._ |
| **RG3 : modificateurs liés à la vitesse de déplacement** | désactivé | _Run & Gun_ p. 122-123. D'après les mètres parcourus par le jeton pendant sa dernière phase d'action (en combat), une attaque à distance contre lui perd de 0 à 6 dés, et sa propre défense de 0 à 5 (table « Modificateurs liés à la vitesse »). S'ajoute aux modificateurs de course du livre de base, que le livre ne retire pas. _Depuis la djamz.13._ |
| **RG4 : règle alternative d'initiative** | désactivé | _Run & Gun_ p. 123. Le score le plus élevé agit, puis perd 10 tout de suite ; vient ensuite le plus haut score restant, qui peut être le même personnage. Le tour de combat finit quand tous les scores sont à 0. Il n'y a plus de passes : le suivi affiche « Initiative alternative (RG4) ». Voir [Tracker d'initiative](Tracker-d-initiative#rg4-initiative-alternative-depuis-la-djamz13). _Depuis la djamz.13._ |
| **RG5 : viser les failles de l'armure** | désactivé | _Run & Gun_ p. 124-125. L'Armure de la cible, après la PA, devient un malus au test d'attaque (ligne « Armure de la cible (RG5) ») ; à l'encaissement, la Constitution seule résiste et les dommages gardent leur type (pas de passage en étourdissants). **Limite connue** : les drones et véhicules gardent leur blindage, les dommages élémentaires leur armure, et les fléchettes à injection ne sont pas encore traitées à part. _Depuis la djamz.13._ |
| **RG6 : dommages accrus contre les cibles sans défense** | désactivé | _Run & Gun_ p. 125. Si les modificateurs font tomber la réserve de défense sous 0, chaque tranche de 2 dés en trop ajoute 1 à la VD de l'attaque qui touche ; une notification le dit. _Depuis la djamz.13._ |
| **Exiger une IND pour basculer le wifi en action gratuite** | désactivé | **Couper** le sans-fil d'un appareil est toujours une action gratuite _(Livre de base p. 424)_. L'**allumer** est une action gratuite par interface neurale directe, une action simple sinon _(p. 165 et 167)_. Coché, une case **Relié par IND** apparaît sur la fiche de chaque personnage et décide du coût de l'allumage ; pour un drone, c'est l'IND de son propriétaire. Décoché, l'allumer est une action gratuite pour tous. _Depuis la djamz.8 ; couper toujours gratuit depuis la djamz.10._ |
| **Laisse des esprits (Arcanes Interdites p. 176)** | désactivé | Règle optionnelle du livre. Cochée, une laisse tendue compte comme un sort maintenu (−2), et un esprit qui obtient 6 − (Puissance ÷ 2) succès ou plus fait apparaître le bouton « Tester la laisse », réservé au MJ. Voir [Esprits : laisse et réputation](Esprits-laisse-et-reputation#la-laisse-arcanes-interdites-p-176). _Depuis la djamz.11._ |
| **Esprits : attribut de résistance au Drain d'un sort inné** ↻ | Charisme | Les créatures et les esprits résistent au Drain d'un sort inné avec l'Intuition ou le Charisme, à la discrétion du meneur de jeu _(Livre de base p. 403)_. Le système ajoute l'attribut choisi à la Volonté, comme l'attribut de tradition d'un magicien _(Shadow Spells p. 19)_ : c'est une lecture, le livre ne nomme pas la Volonté. Ne vaut que pour les fiches d'esprit. _Depuis la djamz.11._ |
| **Maladies : tout montrer aux joueurs et aux joueuses** | désactivé | Décoché, le joueur ou la joueuse ne voit rien pendant l'incubation, puis seulement le nom de la maladie et ce que ressent son personnage (le titre du test de résistance ne donne pas la Puissance, _Depuis la djamz.11_). Coché, s'y ajoutent la Puissance et le nombre de tests _(Run Faster p. 111-112)_. Voir [Toxines](Toxines#maladies-pathogènes). _Depuis la djamz.11._ |
| **Perte d'Essence : durée du mois lunaire (jours)** | 29,5 | Un infecté perd 1 point d'Essence volée par mois lunaire _(Livre de base p. 403)_ ; le livre ne chiffre pas le mois. Voir [Infectés](Infectes). _Depuis la djamz.11._ |
| **Bloquer une action qu'on n'a plus** | désactivé | _À partir de la djamz.13 : c'est la case **Bloquer une action qu'on n'a plus** de la famille Actions et initiative, onglet [Verrous de règles](#verrous-de-règles-monde) ; décochée, le MJ reçoit un murmure._ Par passe d'initiative, un personnage a une action gratuite, et deux actions simples **ou** une action complexe _(Livre de base p. 164-165)_. Coché, une action qui n'est plus disponible en combat est refusée avec un avertissement, et rien n'est dépensé. Décoché, elle passe quand même : appliquer le décompte reste l'arbitrage du meneur. Coché, il refuse aussi une action simple ou complexe à un score d'initiative de 0 ou moins _(p. 162)_ ; décoché, elle n'est qu'avertie. Voir [Tracker d'initiative](Tracker-d-initiative#les-actions). |
| **Effets des objets écrits par le MJ seul** | désactivé | Coché, seul le MJ ajoute, modifie ou retire les effets d'un objet (onglet Modificateurs) : le joueur ou la joueuse les voit sans pouvoir les changer, pour que personne ne s'accorde un bonus. Décoché, le ou la propriétaire d'un objet écrit ses effets, comme avant. Coché, le joueur ou la joueuse peut toujours **ajouter** sur sa fiche un objet qui porte des effets (glissé d'un compendium, par exemple), mais le MJ en est averti, comme de toute modification d'effets faite par une personne qui joue _(depuis la djamz.12)_. Voir [Ajouter un effet via un Item](Ajouter-un-effet-via-un-Item). _Depuis la djamz.11._ |
| **IA hors appareil : attribut qui remplace la Logique en défense et en résistance** ↻ | la plus haute des deux | Une IA qui n'habite aucun appareil se défend avec sa seule Volonté ou Intuition _(Data Trails p. 157)_. Le livre ne dit pas laquelle remplace la Logique quand une défense la demande : choisissez **Volonté**, **Intuition** ou **la plus haute des deux**. Les défenses déjà en Volonté ou en Intuition les gardent. Le même attribut sert à résister aux dommages matriciels, que le livre ne chiffre pas dans ce cas, et contre une CI. Voir [Matrice : IA, appareils et véhicules](Matrice-IA-et-appareils). _Depuis la djamz.8._ |
| **Homoncule : Blindage du matériau en Armure** ↻ | désactivé | Le livre donne à l'homoncule la Structure de son matériau comme Constitution, et aucune Armure _(Livre de base p. 301)_. Coché, il reçoit aussi en Armure le Blindage de ce matériau _(table des barrières, p. 198)_. Voir [Fiche de personnage](Fiche-de-personnage). _Depuis la djamz.10._ |
| **Façonnage de sorts : coût d'une bulle** | 1 | _À partir de la djamz.13._ Nombre de points de façonnage qu'il faut pour épargner un personnage (de 1 à 5). Une bulle fait 1 mètre de rayon _(Livre de base p. 329)_, trop petite pour une grille : le système l'approxime par personnage, et le livre ne donne aucune conversion. Voir [Façonnage de sorts](Faconnage-de-sorts). |
| **Plafond des augmentations** ↻ | +4 au plus sur l'attribut naturel | Le livre limite à +4 ce que les augmentations ajoutent à un attribut physique ou mental _(Livre de base p. 96)_. Autres choix : le maximum augmenté seulement (maximum du métatype + 4, _p. 68, 290, 312_) ou aucun plafond. La bulle de l'attribut montre la valeur réelle, la valeur retenue et la raison. Voir [Plafond des augmentations et rechargement](Plafond-des-augmentations-et-rechargement). _Depuis la djamz.11._ |
| **Règles des réactifs** ↻ | Livre de base | Choisit la règle des réactifs : **Livre de base** (un seul stock, les drachmes remplacent la Limite, _p. 319-321_), **Shadow Spells** (réactifs bruts, raffinés, radicaux et orichalque, raffinage, _Shadow Spells p. 18 ; Grimoire p. 209-211_) ou **Arcanes Interdites** (les mêmes, et un bonus de Limite et de Drain selon le type, _p. 181_). Les compteurs existants deviennent le stock brut. Voir [Réactifs](Reactifs). _Depuis la djamz.11._ |
| **Soins sous le feu ennemi (Balles et Pansements)** ↻ | désactivé | Règles optionnelles _(Balles et Pansements p. 14-16)_ : blessures de 5 cases et plus qui s'aggravent par tour de combat (chaque case appliquée par le meneur), stabilisation, diagnostic, traitement renforcé d'un patient stabilisé, Drain du sort Stabilisation. Décoché : livre de base. Voir [Moniteurs de condition](Moniteurs-de-condition). _Depuis la djamz.11._ |
| **Médikits avancés (Balles et Pansements)** ↻ | désactivé | Règles optionnelles _(p. 16-19)_ : l'indice du médikit est un bonus de dés, ses charges baissent d'une par patient, et vide il rend le −3. Décoché : livre de base. _Depuis la djamz.11._ |
| **Failles d'Essence (Chrome Flesh p. 74)** ↻ | désactivé | Par défaut, l'Essence d'un implant retiré hors du mode création reste perdue _(Livre de base p. 53)_. Règle optionnelle : cette Essence perdue sert de crédit, les implants posés ensuite la comblent avant de coûter de l'Essence. Tenue par le MJ connecté. Voir [Boutique et fourgue](Boutique-et-fourgue#adapsine-prototype-de-transhumain-faille-dessence-lots-depuis-la-djamz12). _Depuis la djamz.12._ |
| **Lots d'augmentations (Chrome Flesh p. 96)** ↻ | désactivé | Règle optionnelle : une case « Lot d'augmentations », cochée par le MJ seul, multiplie par 0,9 l'Essence d'un implant d'un lot complet. _Depuis la djamz.12._ |
| **Recharger sans dépenser d'action (règle maison)** | désactivé | Le livre fait payer le rechargement en actions _(Livre de base p. 167 et 169)_. Coché, recharger en combat ne coûte aucune action quand les munitions du bon type sont dans l'inventaire ; éjecter seul garde son coût. Voir [Plafond des augmentations et rechargement](Plafond-des-augmentations-et-rechargement#recharger-sans-dépenser-daction-règle-maison). _Depuis la djamz.11._ |

---

## Calendrier (monde) _(depuis la djamz.11)_

Voir [Calendrier](Calendrier). L'année et le combat sont sans effet quand un module de calendrier est actif ; les échéances suivent toujours l'heure du monde.

| Réglage | Défaut | Rôle |
|---|---|---|
| **Calendrier : année de départ** ↻ | 2070 | L'heure zéro du monde tombe le 1er janvier de cette année, à minuit. Le changer décale toutes les dates du monde. |
| **Calendrier : le combat avance l'heure** | coché | Chaque tour de combat avance l'heure du monde de 3 secondes _(Livre de base p. 51)_. |
| **Calendrier : montrer les échéances aux joueurs** | décoché | Coché, le joueur ou la joueuse reçoit aussi, sans les boutons du meneur, les échéances de son personnage (sevrage, loyer). Décoché, le meneur peut en montrer une à la fois depuis sa carte. |
| **Sevrage : modificateur du test selon le niveau** | Aucun (le livre ne le chiffre pas) | Le livre demande « les modificateurs appropriés en fonction du degré d'addiction » sans les chiffrer _(Livre de base p. 417)_. **Malus du manque** : −2 Légère, −4 Modérée ou Grave, −6 Dévorante, valeurs de la p. 79 (arbitrage de DjamZ). |

---

## Boutique et revente (monde)

Ces valeurs chiffrent les règles d'achat et de revente du Livre de base. Les défauts sont exactement ceux du livre : ne les touchez que si votre table joue autrement. Voir [Boutique et fourgue](Boutique-et-fourgue) pour l'usage.

### Achat — test de Disponibilité (SR5 p. 420)

| Réglage | Défaut | Rôle |
|---|---|---|
| **Surcoût par dé bonus** | 25 % | Pourcentage du prix à proposer en plus pour gagner un dé au test de Disponibilité. |
| **Dés bonus maximum** | 12 | Plafond de dés achetables (12 = quatre fois le prix). Mettre `0` retire le plafond. |
| **Types de contacts marchands** | liste de mots-clés | Un contact dont le type contient l'un de ces mots donne la spécialisation _Marchandage_ (+2 dés). Mots séparés par des virgules, accentués ou non. |

### Revente — trouver un acheteur (SR5 p. 421)

| Réglage | Défaut | Rôle |
|---|---|---|
| **Part du prix listé** | 25 % | Point de départ de la négociation avec un acheteur trouvé. |
| **Pourcentage par succès net** | 5 % | De combien chaque succès excédentaire déplace le prix, dans un sens comme dans l'autre. |
| **Seuil pour trouver un acheteur** | 10 | Seuil du test étendu Étiquette + Charisme. |
| **Part payée par un contact** | 5 % | Pourcentage du prix listé que paie un contact, **par point de Loyauté**. |
| **Réserve de dés de l'acheteur** | 6 | Dés avec lesquels l'acheteur négocie. Le livre n'en donne pas : c'est à la table de le fixer. |

### Rayons, acheteurs et gammes _(depuis la djamz.11)_

| Réglage | Défaut | Rôle |
|---|---|---|
| **Boutique : rayons et acheteurs** (bouton _Configurer la boutique_) | tout est vendu ; acheteurs = personnages joueurs | Coche les compendiums vendus (un compendium ajouté plus tard est vendu d'office) et choisit qui peut acheter : les personnages joueurs, un dossier d'acteurs (sous-dossiers compris), la case « Peut acheter », ou le dossier ou la case. |
| **Boutique : gamme gamma (Chrome Flesh p. 74)** | décoché | Propose le gammaware à l'achat, jamais en mode création. |
| **Boutique : GreyWare (Better Than Bad p. 142)** | décoché | Propose la GreyWare, pour le cyberware seul, création comprise. |
| **Boutique : le marché est ouvert aux joueurs** _(depuis la djamz.11)_ | coché | Décoché, les joueurs et joueuses n'achètent que chez les [vendeurs du MJ](Boutique-et-fourgue#les-vendeurs-du-mj-depuis-la-djamz11). |
| **Boutique : test de Disponibilité aussi chez un vendeur** _(depuis la djamz.11)_ | décoché | Par défaut, un objet en rayon est déjà trouvé : pas de test (SR5 p. 420, le test sert à trouver). Coché, le test et la pastille reviennent sur le stock. |
| **Livraison des achats** _(depuis la djamz.11)_ | après le délai de recherche | Un objet qui a une Disponibilité arrive après le délai de recherche _(SR5 p. 420)_ : payé à la commande, il attend dans « En commande » et le MJ le livre d'un clic à l'échéance. « Immédiate » livre à l'encaissement, comme avant. Voir [Boutique et fourgue](Boutique-et-fourgue#la-livraison-depuis-la-djamz11). |
| **Livraison express (règle maison)** _(depuis la djamz.11)_ | décoché | Absente du livre (arbitrage de DjamZ). Cochée, le joueur ou la joueuse peut choisir l'express à la commande : surcoût sur le prix de base, délai divisé. Plus avantageux que la surenchère du livre, et c'est voulu. |
| **Express : surcoût (%)** _(depuis la djamz.11)_ | 25 | Part du prix de base ajoutée à une ligne livrée en express. |
| **Express : délai divisé par** _(depuis la djamz.11)_ | 2 | Le délai obtenu au test est divisé par ce nombre. |
| **Boutique : dossier des bannières** _(depuis la djamz.11)_ | vide | Dossier des bannières 3:1 des vendeurs, nommées comme les modèles. Vide : celles du Mégapack s'il est actif (`modules/megapack-sr5-foundry-vtt/assets/banners-shop`), sinon pas de bannière. Voir [Boutique et fourgue](Boutique-et-fourgue). |
| **Mode création** (case dans la boutique) | décoché | **Réglage de monde, réservé au MJ** (arbitrage de DjamZ) : ajoute sans débiter. Avant, chaque joueur ou joueuse le cochait pour soi ; l'ancienne valeur est oubliée à la mise à jour. |
| **Boutique : niveau de création** | Runner expérimenté (Disponibilité 12, indice 6) | Limites d'équipement du mode création (arbitrage de DjamZ : un réglage, le livre par défaut). Niveau rue 10 / 4 et runner d'élite 15 / 6 _(SR5 p. 66)_, runner expérimenté 12 / 6 _(SR5 p. 420)_, ou **Libre**. L'indice compté est l'indice ou l'Indice d'appareil. Au-delà, la ligne est grisée et la caisse refuse ; le MJ passe outre par Équiper. |
| **Boutique : Disponibilité maximum à la création (libre)** | 12 | Utilisée seulement au niveau **Libre**. `0` = pas de limite. |
| **Boutique : indice maximum à la création (libre)** | 6 | Utilisé seulement au niveau **Libre**. `0` = pas de limite. |

Les couleurs de la boutique suivent le réglage client **Style** (SR5 ou SR6) : chaque joueur ou joueuse garde le sien.

---

## Compendiums de référence (monde)

Quand le système fabrique un acteur — un esprit invoqué, un sprite compilé — il va chercher ses attaques naturelles et ses pouvoirs dans un compendium. Ces trois réglages disent **où**.

| Réglage | Ce qu'il fournit |
|---|---|
| **Compendium des pouvoirs de créatures** | Pouvoirs de base et optionnels des esprits |
| **Compendium des pouvoirs de sprites** | Pouvoirs de base et optionnels des sprites |
| **Compendium des armes de base** | Attaques naturelles, mains nues, armes données d'office |

La valeur par défaut, **Automatique**, lit **d'abord le Mégapack**, puis, en secours, les paquets du module officiel de compendiums dans la langue du monde, pour ce qui manque au Mégapack. Le Mégapack seul suffit : le module officiel n'est plus nécessaire. Un pouvoir n'est donné qu'une fois, même si les compendiums le contiennent en double. Un compendium choisi à la main reste le seul lu. Choisissez-en un autre si vous utilisez un module de contenu maison. _(Depuis la djamz.12 ; avant : le module officiel d'abord, le Mégapack en secours pour les seuls pouvoirs de créatures, depuis la djamz.9.)_

> ⚠️ **Si ni le Mégapack ni le module officiel ne sont actifs, _Automatique_ ne trouve rien.** Le MJ est alors averti une fois, par un message qui reste à l'écran. Si vos invocations arrivent vides, venez d'abord ici et pointez ces trois réglages sur le compendium qui contient réellement vos pouvoirs : celui de votre module de contenu, par exemple.

> Le système reconnaît ces objets à leurs **effets système** (`baseOwnItem`, `spiritPower`…), **pas à leur nom**. Un compendium maison doit donc reproduire ces effets, pas seulement les intitulés. Voir [Créer un module de contenu](Creer-un-module-de-contenu).
>
> Si un compendium choisi disparaît (module désactivé), le réglage l'affiche comme _(introuvable)_ et le système avertit dans la console plutôt que d'échouer en silence.

### Compendiums supplémentaires (le « + ») _(depuis la djamz.13)_

Sous chacun des trois réglages, un réglage **« + Compendiums … supplémentaires »** ajoute **vos propres compendiums** à ceux du dessus, sans les remplacer : choisissez-les dans la liste, chacun s'affiche en étiquette (la croix le retire). Ils sont lus **après** le compendium principal (ou après le Mégapack et le module officiel en _Automatique_) : un pouvoir déjà trouvé dans le compendium principal n'est pas donné une seconde fois, un pouvoir ou une arme qui n'y figure pas est ajouté. Les objets y sont reconnus de la même façon, par leurs effets système. Un compendium créé pendant la séance se choisit aussitôt. Par défaut : aucun, rien ne change.

---

## Jetons créés en cours de partie (monde) _(depuis la djamz.13)_

Bouton **Configurer les jetons**, onglet **Outils du MJ**. Pour chaque famille d'acteurs que le système crée lui-même — **esprits**, **sprites**, **CI**, **appareils et hôtes**, **drones et véhicules**, **agents** —, le MJ choisit le jeton qu'ils reçoivent à leur création : **taille** (en cases, de 0,5 à 10), **disposition**, **nom affiché**, **barres affichées**, **barre 1** et **barre 2**, **vision** et sa **portée** (en mètres).

Un champ laissé sur **« — »** garde ce que le système donne aujourd'hui : par défaut, rien ne change. Le réglage s'applique **à la création** de l'acteur (invocation, compilation, CI posée, drone ou agent sorti d'une fiche) ; un jeton déjà posé ne change pas, et le jeton gardé au renvoi d'un esprit ou d'un sprite reste prioritaire. Les personnages, les grunts et les stockages gardent leur jeton habituel.

> Pour les modules (Matrice v1 pose des CI) : `game.sr5.tokenDefaults.tokenChanges("ice")` donne les champs réglés pour une famille, à fusionner dans les données d'un jeton fabriqué à la main ; un acteur créé normalement les reçoit tout seul.

---

## Stockages (monde)

| Réglage | Défaut | Rôle |
|---|---|---|
| **Vérifier le Niveau de vie des garages** | activé | _À partir de la djamz.13 : case de la famille Objets, onglet [Verrous de règles](#verrous-de-règles-monde)._ Un garage est un Atout de style de vie avec un niveau minimum selon le véhicule _(Run Faster, p. 216)_. Décochez si votre table ne suit pas les styles de vie. |
| **Laisser une dépouille à la mort** | désactivé | À la mort d'un personnage, un sac apparaît sur son corps avec une partie de ce qu'il portait. |
| **Le crochetage exige un kit de serrurerie** | activé | _À partir de la djamz.13 : case de la famille Objets, onglet [Verrous de règles](#verrous-de-règles-monde)._ Sans kit de serrurerie ni autocrocheteur dans l'inventaire, pas de crochetage _(Livre de base, p. 450)_. Voir [Verrou des contenants](Verrou-des-contenants). |
| **Part du matériel laissée (%)** | 50 | Chance, pour chaque objet porté, de finir dans la dépouille. |

> La dépouille est un **confort de table** : aucune règle de _Shadowrun 5_ ne la prévoit. D'où le réglage éteint par défaut. Le matériel tombé quitte le corps, donc annuler une mort demande de ramasser le sac.

Voir [Stockage et rangement](Stockage-et-rangement).

---

## Radiations de la scène

Ce n'est pas un réglage de la fenêtre : dans la **configuration de la scène**, onglet **Modificateurs environnementaux**, le MJ choisit la **Rigueur des radiations** _(Run & Gun p. 164-165)_. Rien ne se passe sans le bouton **Exposer aux radiations** : il ouvre la liste des personnages présents, et le MJ coche ceux qui sont exposés. Les tests arrivent ensuite à l'horloge, et **Fin d'exposition** les arrête. Voir [Toxines](Toxines#radiations).

---

## Vision (monde)

| Réglage | Défaut | Rôle |
|---|---|---|
| **Les yeux cybernétiques remplacent la vision naturelle** ↻ | activé | Un personnage porteur d'yeux cybernétiques perd la vision que lui donnait son métatype, sauf s'il l'a rachetée comme amélioration : c'est la règle _(SR5, p. 96)_. Ne décochez que si votre table choisit de garder les deux. Depuis la djamz.8, décoché, il vaut aussi pour les yeux du module « Shadowrun 5 - Compendiums », qui retiraient la vision malgré lui. Voir [Types de vision](Types-de-vision#les-yeux-cybernétiques). |
| **Vision nocturne teintée de vert** ↻ | désactivé | Teinte verte de lunettes de vision nocturne sur ce que voit un jeton en vision nocturne. Convention visuelle, pas une règle : le livre dit seulement qu'on y voit normalement _(SR5, p. 447)_. Désactivé, le jeton voit en couleurs naturelles. |

Voir [Types de vision](Types-de-vision).

---

## Effets sur les jets des autres (monde)

| Réglage | Défaut | Rôle |
|---|---|---|
| **Effets portés par la cible ou par une zone** | nom de l'effet et de son porteur | Ce que voit le lanceur d'un effet qu'un autre personnage porte sur ses jets (« qui me cible », zone autour de moi) : le nom, un libellé neutre « Effet extérieur », ou rien (appliqué sans case). Un effet porté par un personnage de joueur ou de joueuse est **toujours nommé**, chez le MJ comme ailleurs : « neutre » et « rien » ne masquent que les effets des personnages du MJ. |

Voir [Effets sur les jets des autres](Effets-sur-les-jets-des-autres).

---

## Portées de vision (monde)

Distance, en mètres, à laquelle chaque vision porte dans le noir complet. Voir [Types de vision](Types-de-vision) pour ce que chacune permet.

| Réglage | Défaut | Rôle |
|---|---|---|
| **Portée de la vision nocturne** | 0 | 0 veut dire « seulement ce qui est éclairé » : cette vision sert en lumière partielle ou faible, pas dans le noir _(SR5, p. 176)_. |
| **Portée de la vision thermographique** | 30 | **Le livre ne donne aucune portée** : 30 m est un confort de table, à changer librement. |
| **Portée de la vision ultrasonique** | 50 | Valeur du livre _(SR5, p. 176 et p. 449)_. |
| **Portée de la Perception astrale** | 300 | Valeur du système, inchangée. |

---

## Affichage (utilisateur)

| Réglage | Défaut | Rôle |
|---|---|---|
| **Apparence** ↻ | Thème Shadowrun 5 | Bascule entre l'habillage graphique SR5 et un habillage SR6. Voir [Thèmes et apparence](Themes-et-apparence). |
| **Activer la fenêtre d'aide** ↻ | activé | Affiche l'aide contextuelle dans l'interface. Voir [L'aide en jeu](Aide-en-jeu). |
| **Rappel des règles** ↻ | activé | Réglage de monde. Coché, les cartes, fenêtres de jet, notifications et la bulle d'aide renvoient aux pages des livres, et la bulle d'aide rappelle les plafonds d'augmentation qui ne retirent rien. Décoché, ces renvois et ces rappels disparaissent, les règles restent les mêmes. _Depuis la djamz.13._ |
| **Habiller les fenêtres des modules au thème SR5** | activé | Réglage de monde. Coché, les fenêtres des modules (Dice So Nice, FXMaster, Quick Insert, modules de contenu…) prennent les couleurs, la barre de titre et les marges intérieures du thème SR5, en clair ou en sombre comme Foundry. Décoché, elles reprennent l'aspect de Foundry, sans rechargement. Matrice et Topologie gardent leur propre style. _Après la djamz.15._ |

Deux autres préférences d'affichage ne figurent pas dans cette fenêtre : elles se règlent là où elles servent et sont mémorisées pour vous.

- **Affichage des stockages** — cases à icônes ou liste détaillée, depuis l'onglet Stockage d'une fiche. Voir [Stockage et rangement](Stockage-et-rangement).
- **Mode création du navigateur de compendiums** — ajoute l'équipement sans le débiter. Voir [Navigateur de compendiums](Navigateur-de-compendiums).

---

## Journal de développement (utilisateur)

À n'activer que pour diagnostiquer un problème ou remonter un bug.

| Réglage | Défaut | Rôle |
|---|---|---|
| **Activer le journal de développement** ↻ | désactivé | Affiche les messages internes du système dans la console du navigateur (F12). |
| **Filtre du journal** ↻ | Erreurs uniquement | Erreurs / Avertissements / Informations / Débogage, du plus silencieux au plus bavard. |

Si vous ouvrez une [issue](https://github.com/shadowfoundry/sr5/issues), activez le journal en **Débogage**, reproduisez le problème, et joignez le contenu de la console : c'est ce qui fait gagner le plus de temps.
