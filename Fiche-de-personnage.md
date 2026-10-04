# Fiche de personnage

La fiche de personnage joueur est l'écran central du système. Elle se lit en trois zones : l'**en-tête** en haut, deux **panneaux** à onglets au milieu, les **moniteurs** en bas.

---

## L'en-tête

- le **portrait** — cliquez dessus pour le changer ;
- le **nom** du personnage, modifiable directement ;
- la **barre d'icônes** de navigation : à gauche les onglets du panneau latéral, à droite ceux du panneau principal, séparés par un trait.

Toute la navigation de la fiche passe par ces icônes. Survolez-les pour en lire le nom.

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

> ⚠️ **À partir de la djamz.8.** Sur une fiche de **PJ**, ce choix ne posait en réalité **rien du tout** : le système lisait un champ que seules les fiches de PNJ possèdent. Un elfe joueur n'avait ni sa vision nocturne ni le reste. C'est corrigé — un PJ reçoit désormais la **vision** de son métatype, et un nain ou un troll reçoit aussi ce que le livre lui doit hors de la vision _(Livre de base, p. 68)_. Voir [Types de vision](Types-de-vision). **Les bonus d'attributs des PJ restent à la charge de la création de personnage**, comme avant : le système ne les ajoute pas tout seul.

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
Le panneau du personnage connecté : appareil actif, **mode silencieux**, initiative matricielle, **grille**, attributs matriciels, programmes en cours, moniteur matriciel, résistances, **PAN**, marques posées et subies, **score de Surveillance**.

### Qualités
Les qualités positives et négatives, les modes de **vision**, les **dépendances**. Allumer une vision change aussitôt ce que voit le jeton du personnage : voir [Types de vision](Types-de-vision).

---

## Panneau principal — ce que vous manipulez

Dix onglets. Les objets qui s'y trouvent viennent des [Items](Panorama-des-objets) que possède le personnage : glisser-déposer un objet sur la fiche le range automatiquement dans le bon onglet.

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

Les onglets Magicien et Technomancien ne servent que si le personnage est Éveillé ou Émergé ; ils restent accessibles dans tous les cas.

---

## Mode jeu et mode édition

Dans la barre de titre de la fenêtre, un **cadenas** bascule la fiche entre deux modes :

- 🔒 **mode jeu** — la fiche est en lecture : on clique pour lancer les dés, on coche les moniteurs, mais on ne modifie pas les valeurs par mégarde. C'est le mode à laisser en partie ;
- 🔓 **mode édition** — les champs deviennent modifiables. C'est le mode de création et de progression du personnage.

Le mode est mémorisé **par joueur et par fiche** : chacun retrouve la sienne comme il l'avait laissée.

---

## Personnaliser la disposition

La fiche n'est pas figée. Chaque bloc (Attributs, Armes à distance, Contacts…) peut être déplacé d'un onglet à l'autre, réordonné, ou retiré — et vous pouvez créer vos propres onglets.

Passez la fiche en **mode édition**, puis cliquez sur l'icône **🛠 Personnaliser l'affichage** dans la barre de titre. Composez ensuite vos panneaux en y faisant glisser les blocs disponibles. (Le bouton est masqué en mode jeu, pour éviter de déranger sa fiche en pleine partie.)

Deux contraintes à connaître :

- un bloc a une **taille** (simple, double, triple). Un bloc double ne peut pas entrer dans un panneau à une seule colonne — c'est pourquoi les blocs du panneau latéral et ceux du panneau principal ne sont pas interchangeables ;
- la disposition est enregistrée **par acteur**. Un bouton permet de revenir à la disposition par défaut.

---

## Lancer un jet depuis la fiche

Presque tout est cliquable : un attribut, une compétence, une arme, un sort, une action matricielle. Le clic ouvre le dialogue de jet, où vous ajustez la réserve avant de valider.

Voir [Anatomie d'un jet](Anatomie-d-un-jet) et [Modificateurs et dialogue de jet](Modificateurs-de-jet).
