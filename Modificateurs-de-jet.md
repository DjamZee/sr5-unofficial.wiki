# Modificateurs et dialogue de jet

Le dialogue de jet est l'endroit où l'on assemble la réserve de dés avant de lancer. Il s'adapte au test : un tir n'affiche pas les mêmes lignes qu'un sort ou qu'une négociation.

---

## Lire la fenêtre

En haut, la **réserve de dés** et son détail : attribut + compétence, ou la formule propre au test.

Juste en dessous, la ligne **Modificateurs**, avec son total et une **flèche** qui déplie le détail. Repliée par défaut, elle garde la fenêtre compacte ; dépliée, elle montre chaque ligne et sa valeur.

En bas, la **limite**, puis les boutons **Lancer les dés** et, s'il est disponible, **Repousser les limites**.

Toute modification recalcule le total en direct.

---

## Les modificateurs déjà appliqués

Certaines lignes sont **grisées** : le système les a calculées, vous ne pouvez pas les changer depuis le dialogue. C'est normal — ce sont des conséquences de l'état du personnage ou de la scène :

- le **malus de blessure** des moniteurs ;
- les **effets actifs** en cours ;
- les **modificateurs d'environnement** posés sur la scène (voir [Configuration de scène](Configuration-de-scene)) ;
- le **recul cumulé** ;
- les **défenses cumulées** d'un même tour — une flèche ↻ permet de les remettre à zéro si besoin.

Pour changer l'une de ces valeurs, il faut changer sa cause : décocher un moniteur, retirer un effet, modifier la scène.

---

## Le modificateur libre

Une ligne **modificateur personnalisé** est toujours disponible. C'est la soupape : tout ce que la règle prévoit mais que le système ne devine pas (une circonstance décidée par le MJ, une règle maison, un bonus narratif) se saisit là, en positif ou en négatif.

---

## Les lignes qui dépendent du test

Le dialogue n'affiche que ce qui a du sens. Voici où chercher quoi.

### Compétences et attributs
- **choix de l'attribut** — quand un test peut se faire avec plusieurs attributs
- **spécialisation** — +2 dés si elle s'applique

### Compétences particulières
Chaque compétence sensible a son bloc d'options :

| Compétence | Options proposées |
|---|---|
| Perception | Type de perception, seuil |
| Médecine, Premiers soins | Conditions de soins |
| Artiste de l'évasion | Type de lien, seuil |
| Survie | Conditions, seuil |
| Étiquette, Baratin, Intimidation, Commandement, Négociation, Imposture, Représentation | Modificateurs sociaux |
| Métiers techniques (armurier, mécanique, matériel, contrefaçon, cybertechnologie…) | Modificateurs de fabrication |

**La résistance à un test social** se lance avec la réserve que donne la table du livre _(p. 143)_, compétence de la fiche comprise (groupe ou improvisation à −1). Elle garde la limite de sa compétence, sauf contre l'**Intimidation** et la **Représentation** : la cible résiste avec Charisme + Volonté, sans limite, et les bonus de limite de sa propre compétence ne la plafonnent pas. La carte de résistance clôt le test opposé. Depuis la djamz.8 — avant, la cible résistait sans limite à tout, et la carte proposait de résister encore.

### Attaque à distance
Mode de tir, **portée**, réglage de **dispersion** pour un fusil à pompe, **compensation de recul**, **munitions** employées, et les **attaques ciblées** si la règle _Run & Gun_ est activée.

### Attaque de contact
Options de mêlée et modificateurs associés.

### Attaques ciblées
La liste dépend de l'arme et de la munition chargée : les localisations (abdomen, genou, œil… et les six points d'un véhicule) sont toujours là, chaque munition ajoute les siennes (Coup double avec des APDS, Sonneuse de cloche avec des balles gel, En torche ! avec des gyrojet…), et la mêlée propose Projeter au sol, Feinte, Renversement de situation, Briser l'arme ; les mains nues ajoutent Désarmer, les fouets et cordes Enchevêtrer. Chaque choix applique le modificateur et la limite de dégâts du livre _(Run & Gun, p. 125-131)_.

Trois attaques demandent une technique d'arts martiaux (Briser l'arme, Enchevêtrer, Renversement de situation) : elles n'apparaissent que si un art martial actif de la fiche porte l'effet correspondant. Les autres techniques réduisent seulement le malus d'une attaque ciblée, et le système applique cette réduction quand la technique est connue.

**Briser l'arme** : l'arme visée résiste comme une barrière _(Run & Gun, p. 125 ; Livre de base, p. 198)_. Le défenseur choisit, dans une fenêtre, l'arme active touchée et son matériau ; sa réserve vaut Blindage + Structure du matériau. Si la VD modifiée est inférieure ou égale au Blindage du matériau, diminué de la PA de l'attaque, l'attaque échoue : l'arme est intacte et le test s'arrête _(Livre de base, p. 198)_. Sinon, s'il reste des succès nets à l'attaquant, la carte propose de réduire la Précision ou l'Allonge de l'arme ; une arme déjà à Précision 3 et Allonge 0 n'a plus rien à perdre (« Aucun effet applicable »). _(Corrigé dans la djamz.10 : la liste des armes restait vide.)_

Après le jet d'attaque sur une localisation, l'attaquant dépense ses succès excédentaires au-delà du premier pour choisir les effets (sonné, projeté, ralenti…) ; ces succès ne comptent plus pour les dégâts. Les effets ne sont proposés que si la cible encaisse au moins une case après sa résistance.

### Défense
Défense **active** ou **totale**, options propres à la défense contre une arme à distance ou de contact. Ces choix coûtent de l'initiative, que le système déduit du tracker.

### Magie
**Puissance** du sort, **réactifs** dépensés, **champ magique**, **lancement imprudent**, **mise en forme** du sort, **centrage** si le personnage a la métamagie, **aide d'esprit** (qui consomme un service), et pour l'invocation le **type d'esprit** et les options de liaison.

### Matrice et Résonance
**Niveau** de la forme complexe, **bruit**, **grille** et grille de la cible, **marques**, options d'actions matricielles et d'actions de Résonance, seuil de recherche matricielle.

### Véhicules
Options de percussion, **signature** de la cible pour un tir au capteur.

**Percuter** — la fenêtre du jet change selon la cible visée.

- **Contre un véhicule ou un drone** — elle demande :
  - l'**angle du choc** (par l'arrière, sur le côté, de face ; _sur le côté_ par défaut) ;
  - la **Vitesse actuelle** des deux véhicules, pré-remplie depuis leurs fiches et modifiable ;
  - le **mode de déplacement** de chacun.

  Elle affiche la Valeur de Dégâts tirée du tableau des Dommages de Collision _(Rigger 5, p. 179)_ : Vitesse 1-2 → Structure / 2 ; 3-4 → Structure ; 5-6 → × 2 ; 7-8 → × 3 ; 9-10 → × 5 ; 11 et plus → × 10.
- **Contre un piéton ou un objet** — elle demande l'**allure** du véhicule (marche ou course ; **-3 dés** à la course, _p. 203_). L'allure pré-remplit la **vitesse relative en mètres par tour**, que le MJ peut corriger. Les dégâts suivent le tableau du livre de base _(p. 203-204)_ : 1-10 m → Structure / 2 ; 11-50 → Structure ; 51-200 → × 2 ; 201-300 → × 3 ; 301-500 → × 5 ; 501 et plus → × 10. La vitesse pré-remplie vient de la Vitesse du véhicule, convertie par le tableau de déplacement _(p. 203)_ : 5 m à la marche et 10 m à la course pour une Vitesse de 1, doublés à chaque point.

**Mode de déplacement** _(Rigger 5, p. 184)_ — la Vitesse est multipliée avant le tableau. Le menu est pré-rempli depuis la catégorie de l'objet véhicule d'origine, ou depuis la propulsion secondaire quand elle est active. Sans catégorie connue (un drone créé à la main), il vaut **terrestre**.

| Mode | Multiplicateur | Source |
|---|---|---|
| Nautique | × 0,8 | p. 184 |
| Terrestre | × 1 | p. 184 |
| Aéronef à rotors | × 3 | p. 184 |
| Avion à réaction | × 4 | p. 184 |
| Poussée vectorielle | × 3 | **arbitrage de DjamZ** |
| Dirigeable | × 1 | **arbitrage de DjamZ** |

Le livre se tait sur la poussée vectorielle et le dirigeable. La p. 179 donne × 3 pour « un avion » ; **DjamZ a retenu le × 4 de la p. 184**, plus détaillé. Le × 0,8 n'est pas arrondi par le livre. **Arbitrage de DjamZ** : arrondi au plus proche, au moins 1 dès que le véhicule avance.

**Vitesse relative nulle** — aucun dégât, ni pour la cible ni pour le véhicule qui percute, même avec des succès excédentaires. La carte l'indique : « Aucun dégât : vitesse relative nulle ».

C'est le **type réel de la cible qui se défend** qui choisit le tableau. Contre un piéton, les succès excédentaires s'ajoutent comme pour une attaque de mêlée, et le véhicule qui percute encaisse la moitié des dégâts tirés du tableau en mètres par tour, lus avec la Constitution du piéton.

> **Depuis la djamz.8.** Percuter suit _Rigger 5_ p. 179, qui met à jour le livre de base. Les dégâts se calculent sur la **Structure du véhicule qui percute**, plus les succès excédentaires. La Vitesse retenue dépend de l'angle : **la différence** des deux Vitesses par l'arrière, **la Vitesse du véhicule qui percute** sur le côté, **leur somme** de face. Le véhicule qui percute résiste à **la moitié** de ces mêmes dégâts (arrondie au supérieur) par l'arrière ou sur le côté, et à **leur totalité** de face. Jusque-là, la vitesse choisie n'atteignait pas la cible (elle encaissait la Structure de l'attaquant + les succès excédentaires, à n'importe quelle vitesse), et l'attaquant encaissait toujours la moitié de dégâts calculés sur la Structure de la cible. Contre une cible qui n'est **pas un véhicule** (un piéton), c'est le livre de base qui s'applique _(p. 204)_ : le véhicule qui percute résiste à la moitié (arrondie au supérieur) des dégâts du tableau lus avec la **Constitution de la cible**, quel que soit l'angle. Le système ne devine pas l'angle d'après l'orientation des jetons : c'est au MJ de le choisir.

### Tests étendus
Seuil et suivi du cumul.

---

## Voir aussi

- [Anatomie d'un jet](Anatomie-d-un-jet)
- [Limites, Chance et complications](Limites-Chance-et-complications)
- [Portées, couvert et environnement](Portees-couvert-environnement)
