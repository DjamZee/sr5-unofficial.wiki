# Fiche de personnage

La fiche de personnage joueur est l'écran central du système. Elle se lit en trois zones : l'**en-tête** en haut, deux **panneaux** à onglets au milieu, les **moniteurs** en bas.

---

## L'en-tête

- le **portrait** — cliquez dessus pour le changer ;
- le **nom** du personnage, modifiable directement ;
- la **barre d'icônes** de navigation : à gauche les onglets du panneau latéral, à droite ceux du panneau principal, séparés par un trait.

Toute la navigation de la fiche passe par ces icônes. Survolez-les pour en lire le nom.

Selon le type d'acteur, l'en-tête porte aussi ses champs propres : **Puissance** et case _lié_ d'un esprit, avec l'interrupteur de **matérialisation** (passer de l'initiative astrale à l'initiative physique coûte une action complexe dans chaque sens) ; **niveau** et case _inscrit_ d'un sprite ; **indice** d'un agent ; **type** d'un appareil ou d'un véhicule. La Puissance d'un esprit et le niveau d'un sprite restent modifiables par leur propriétaire. Depuis la djamz.8 — ces champs avaient disparu de l'en-tête V13.

**L'homoncule** porte en plus une liste **Matériau** : sa Constitution est la Structure du matériau dont il est fait _(Livre de base p. 301)_. La liste reprend la table des barrières _(p. 198)_, chaque ligne avec sa Structure et son Blindage, de _Fragile_ (1) à _Matériau durci_ (16). Le moniteur unique suit (8 + la moitié de la plus haute valeur entre Constitution et Volonté). **Autre** ouvre deux cases pour saisir la Structure et le Blindage d'un matériau hors table, ou au-delà du « 16+ » du livre. Sans matériau choisi, la Constitution reste à 0. Un type d'esprit personnalisé basé sur l'homoncule a la même liste. Le livre ne donne **aucune Armure** à l'homoncule : un réglage de monde, décoché par défaut, lui donne le Blindage de son matériau (voir [Réglages du système](Reglages-du-systeme)). Pour _Fragile_, la table retient un Blindage de 2, chiffre de la VO ; la VF imprime 1, et aucun errata ne tranche. _Depuis la djamz.10._

Le rituel Homoncule _(p. 300)_ ne crée pas l'acteur : le MJ le crée lui-même (**Créer un acteur** → Esprit → type Homoncule), règle sa Puissance, puis **choisit son matériau** sur la fiche. Tant qu'aucun matériau n'est choisi, l'homoncule a une Constitution de 0 et le plus petit moniteur possible. Ses compétences (Combat à mains nues, Combat astral, Observation astrale, Perception) valent la moitié de la Puissance, arrondie au supérieur. _(Depuis la djamz.11.)_ Il sprinte de **+1 m** par succès, et non +2 comme les autres esprits _(Déplacement ×2/×4/+1, p. 301)_. Un type d'esprit personnalisé basé sur l'homoncule ou sur le guetteur se comporte enfin comme lui partout : l'homoncule personnalisé est toujours matérialisé, la fiche n'affiche qu'un seul moniteur, et ils infligent 1 dommage astral _(p. 318)_ au lieu de leur Puissance.

L'aide qui s'affiche au survol, en bas à gauche, ne capte plus les clics : elle ne cache plus le libellé qu'on voulait cliquer.

---

## Les moniteurs (bas de fiche)

Toujours visibles, quel que soit l'onglet ouvert :

| Moniteur | Ce qu'il suit |
|---|---|
| **Physique** | Dégâts physiques |
| **Étourdissant** | Dégâts étourdissants |
| **Matriciel** | Dégâts de la Matrice (si le personnage a un appareil) |
| **Chance** | Points de Chance dépensés / disponibles |

Cliquez sur une case pour cocher ou décocher les dégâts. Le malus de blessure qui en découle est appliqué automatiquement à tous les jets. Voir [Moniteurs de condition et guérison](Moniteurs-de-condition).

Le **métatype** se choisit également depuis le bas de fiche : il pose les limites d'attributs et les bonus raciaux.

> **Depuis la djamz.8.** Sur une fiche de **PJ**, ce choix ne posait en réalité **rien du tout** : le système lisait un champ que seules les fiches de PNJ possèdent. Un elfe joueur n'avait ni sa vision nocturne ni le reste. C'est corrigé — un PJ reçoit désormais la **vision** de son métatype, et un nain ou un troll reçoit aussi ce que le livre lui doit hors de la vision _(Livre de base, p. 68)_. Voir [Types de vision](Types-de-vision). **Les bonus d'attributs des PJ restent à la charge de la création de personnage**, comme avant : le système ne les ajoute pas tout seul.

---

## Panneau latéral — les chiffres

Cinq onglets, qui contiennent tout ce que vous consultez sans y toucher.

### Attributs (Core)
Les attributs, les **résistances**, les **défenses** et les **initiatives**. Chaque ligne est cliquable pour lancer le jet correspondant.

### Dérivés
Les **limites** (physique, mentale, sociale), les attributs dérivés, l'**Essence**, la **capacité de charge** et le **déplacement**.

### Magie
N'a de contenu que pour un personnage Éveillé : type de magicien, **points de pouvoir** d'adepte, **tradition**, informations **astrales**, **réactifs**.

### Matrice
Le panneau du personnage connecté : appareil actif, **mode silencieux**, initiative matricielle, **grille**, attributs matriciels, programmes en cours, moniteur matriciel, résistances, **PAN**, marques posées et subies, **score de Surveillance**. Couper le wifi d'un appareil est toujours une action gratuite _(p. 424)_ ; avec le réglage de monde qui l'exige, la case **Relié par IND** décide si l'**allumer** est une action gratuite ou simple _(p. 165 et 167)_.

Depuis la djamz.8 :

- **Redémarrer** remet le score de Surveillance à 0 et efface les marks que le hacker avait posées, avec tous ses appareils ; la répartition des attributs du deck est **gardée** _(Livre de base p. 229 et 244)_. Un personnage sous **verrouillage de connexion** ne peut pas redémarrer : il doit d'abord se débrancher.
- **Se débrancher** sans verrouillage **réussit d'office** : le jet ne compte que contre un verrou. Sous verrouillage, le jet est comparé à **chaque** verrou, et seuls ceux qu'il bat tombent _(p. 246)_. Une fois libre, l'appareil redémarre de lui-même. Le choc de déconnexion frappe en sim froide comme en sim chaude _(p. 231)_.
- _(Depuis la djamz.11.)_ **Choc d'éjection à chaque sortie de RV** : se débrancher (verrou ou non), redémarrer avec le bouton de la fiche (y compris quand le MJ applique une convergence ou un reboot à distance), un deck qui grille, un reboot forcé par une CI, ou éteindre sur la fiche l'appareil par lequel on est connecté (ou en équiper un autre). Couper le sans-fil d'un appareil, actif ou rangé, ne déconnecte pas. _(Depuis la djamz.11.)_ Il ne remet pas non plus à zéro la configuration du deck actif ; seul le fait d'équiper ou de retirer un appareil la remet à zéro. En RV par un **commlink**, le choc et le biofeedback se résistent avec Volonté + Firewall, comme avec un deck _(p. 229 et 231)_. **Aucun choc en RA** : pour quitter la Matrice proprement, repassez d'abord en RA _(Livre de base p. 231 et 244)_. Une IA n'en reçoit jamais. Après un deck **brické**, le choc se résiste avec la **Volonté seule**, le Firewall n'existant plus _(p. 231)_. Le bouton Redémarrer refuse un personnage sous verrouillage de connexion, MJ compris : une convergence sur un personnage verrouillé se règle à la main (le MJ lui fait lancer le choc).
- **Encaisser des dommages matriciels** lance bien la Résonance d'un technomancien et le Volume de nanites d'une tête nanite, en plus du Firewall.
- **Une IA hors de tout appareil** se défend avec sa Volonté ou son Intuition seule, et résiste aux dommages matriciels avec l'attribut que choisit le réglage de monde ; ces dommages vont sur son moniteur de noyau, et les marks qu'on lui pose restent sur son persona. **Émuler** augmente son score de Surveillance une fois par jet, y compris pour une Recherche matricielle ; Repousser les limites remplace l'indice par les succès _(Data Trails p. 159)_. Le score ne descend jamais sous 0.

### Qualités
Les qualités positives et négatives, les modes de **vision**, les **dépendances**. Allumer une vision change aussitôt ce que voit le jeton du personnage : voir [Types de vision](Types-de-vision).

---

## Panneau principal — ce que vous manipulez

Dix onglets. Les objets qui s'y trouvent viennent des [Items](Panorama-des-objets) que possède le personnage : glisser-déposer un objet sur la fiche le range automatiquement dans le bon onglet. Depuis une autre fiche, un objet est **déplacé**, pas copié (voir [Argent et créditubes](Argent-et-creditubes#faire-circuler-largent)).

| Onglet | Contenu |
|---|---|
| **Compétences** | Compétences actives, groupes de compétences, connaissances, langues |
| **Combat** | Armes à distance, armes de contact, grenades, armures, munitions, arts martiaux |
| **Équipement** | Équipement divers, véhicules, argent — comptes et liquide porté, voir [Argent et créditubes](Argent-et-creditubes) |
| **Stockage** | Conteneurs, sacs, coffres, garage — voir [Stockage et rangement](Stockage-et-rangement) |
| **Augmentations** | Cyberware et bioware, plus les effets externes subis |
| **Magicien** | Sorts, pouvoirs d'adepte, esprits invoqués, focus, préparations, rituels, pouvoirs, métamagies |
| **Technomancien** | Actions de Résonance, formes complexes, sprites, échos, pouvoirs |
| **Matrice** | Appareils, programmes, actions matricielles |
| **Social** | Contacts, styles de vie, SIN, réputation |
| **Biographie** | Biographie, description, historique, karma |

**La fiche n'affiche que ce qui sert au personnage** _(depuis la version qui suit la 1.1.8)_. Tant qu'aucune disposition personnalisée n'est enregistrée, la fiche masque ce que la nature du personnage n'utilise pas. Cette nature est lue sur ses données (type de magie, Magie, Résonance, objets possédés), jamais sur son nom :

- **pas Éveillé** : onglets Magie (panneau latéral) et Magicien masqués ;
- **pas Émergé** : onglet Technomancien masqué ;
- **magicien ou magicien spécialisé** : blocs Pouvoirs, Pouvoirs d'adepte et Points de pouvoir masqués ;
- **adepte** : Sorts, Préparations, Rituels, Esprits invoqués et Pouvoirs masqués tant qu'ils sont vides ;
- l'**adepte mystique**, la **créature éveillée** et l'Éveillé sans type (un infecté, par exemple) gardent toute leur magie ;
- **métahumain** : bloc Biographie de créature masqué ; **créature** : bloc Biographie masqué. Sans métatype, le personnage compte comme humain, sauf s'il porte des pouvoirs de créature : alors les deux biographies restent.

Un bloc qui contient quelque chose n'est jamais masqué : un sort ajouté à un personnage non éveillé fait revenir l'onglet Magicien. Les brutes suivent les mêmes règles. Les esprits, sprites, drones et appareils gardent leur disposition. Tout ce qui est masqué se réaffiche dans **Personnaliser l'affichage** (voir plus bas).

---

## Mode jeu et mode édition

Dans la barre de titre de la fenêtre, un **cadenas** bascule la fiche entre deux modes :

- 🔒 **mode jeu** — la fiche est en lecture : on clique pour lancer les dés, on coche les moniteurs, mais on ne modifie pas les valeurs par mégarde. C'est le mode à laisser en partie ;
- 🔓 **mode édition** — les champs deviennent modifiables. C'est le mode de création et de progression du personnage.

Le mode est mémorisé **par joueur ou joueuse et par fiche** : chacun retrouve la sienne comme il l'avait laissée.

---

## Personnaliser la disposition

La fiche n'est pas figée. Chaque bloc (Attributs, Armes à distance, Contacts…) peut être déplacé d'un onglet à l'autre, réordonné, ou retiré — et vous pouvez créer vos propres onglets.

Passez la fiche en **mode édition**, puis cliquez sur l'icône **🛠 Personnaliser l'affichage** dans la barre de titre. Composez ensuite vos panneaux en y faisant glisser les blocs disponibles. (Le bouton est masqué en mode jeu, pour éviter de déranger sa fiche en pleine partie.)

Deux contraintes à connaître :

- un bloc a une **taille** (simple, double, triple). Un bloc double ne peut pas entrer dans un panneau à une seule colonne — c'est pourquoi les blocs du panneau latéral et ceux du panneau principal ne sont pas interchangeables ;
- la disposition est enregistrée **par acteur**. Un bouton permet de revenir à la disposition par défaut, celle qui masque ce que la nature du personnage n'utilise pas. Le dialogue part de cette disposition : un onglet ou un bloc masqué y apparaît grisé, et l'œil le réaffiche. Une fois enregistrée, la disposition ne suit plus la nature du personnage.

---

## Lancer un jet depuis la fiche

Presque tout est cliquable : un attribut, une compétence, une arme, un sort, une action matricielle. Le clic ouvre le dialogue de jet, où vous ajustez la réserve avant de valider.

Voir [Anatomie d'un jet](Anatomie-d-un-jet) et [Modificateurs et dialogue de jet](Modificateurs-de-jet).
