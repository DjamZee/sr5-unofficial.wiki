# Toxines

Les toxines ne sont plus une liste figée dans le code. Le meneur de jeu crée ses propres toxines comme des objets, les modifie et les dépose sur une arme, une grenade ou l'arme naturelle d'une créature. _(après la djamz.10)_

Règles appliquées : _Livre de base, p. 409-412_ (vecteurs, rapidité, pénétration, Puissance, effets, test de résistance, toxines du livre) ; _p. 403_ (pouvoirs Venin et Souffle nocif : Puissance égale à la Magie).

## L'objet Toxine

Un nouveau type d'objet, **Toxine**, se crée comme tout objet (onglet Objets, Créer un objet). Son onglet Configuration contient :

- **Vecteurs** : contact, ingestion, inhalation, injection (plusieurs possibles) ;
- **Rapidité** : en tours de combat, 0 voulant dire immédiate ;
- **Puissance** : un nombre, ou la case **Égale à la Magie du porteur** pour un venin ou un souffle de créature ;
- **Pénétration** : 0 ou négative ;
- **Dommages** : aucun, étourdissants ou physiques ;
- **Effets** : Désorientation, Nausée, Paralysie, Agonie, Inhibiteur arcanique ;
- **Effet spécial** : un texte libre (sérum de vérité, hallucinations…), affiché sur la carte de chat et appliqué par le MJ ;
- **Inerte après** : combien de temps la toxine reste active une fois libérée ;
- **Prix et Disponibilité**, par dose.

Une toxine se range dans l'inventaire comme l'équipement, se stocke dans un contenant et se vend en boutique (rayon « Drogues et toxines »).

## Le bouton « Toxines du livre »

En haut de l'onglet Objets, le MJ dispose d'un bouton **Toxines du livre**. Il crée, dans un dossier **Toxines**, les 23 toxines du livre de base et des créatures, prêtes à être copiées ou modifiées. Un nouveau clic ne crée que celles qui manquent, jamais de doublon.

La Gamma-scopolamine porte son sérum de vérité en effet spécial : « Volonté −3 (minimum 1) pendant 1 heure » _(Livre de base, p. 411)_.

## Une toxine sur une arme

Sur la fiche d'une arme, onglet Configuration, une zone **Glissez ici une toxine** attend sous les dommages. Glisser une toxine du monde ou d'un compendium :

- passe l'arme en dommages spéciaux **Toxine** ;
- **copie** le profil de la toxine dans l'arme (son nom s'affiche à la place de la liste) ;
- l'arme reste valable si la toxine d'origine est supprimée.

Deux boutons à côté du nom :

- **Resynchroniser** (flèches) relit la toxine d'origine après une modification ;
- **Revenir à la liste** (chaîne brisée) rend la liste des toxines du livre.

Les armes existantes, et celles du Mégapack, qui utilisent la liste du livre fonctionnent comme avant : aucune migration.

## Ce que voit la cible

Rien ne change dans le déroulé : attaque, défense, **Résister à la toxine**, puis **Appliquer l'effet de la toxine**.

- La carte d'attaque donne le nom de la toxine.
- Le test de résistance est **Constitution + Volonté + indice de la protection** ; chaque succès retire 1 point de Puissance _(p. 410)_.
- Le bouton d'effet rappelle la Puissance restante, le tour où l'effet tombe, et l'effet spécial en texte.

### Doses reçues en même temps

La fenêtre de résistance a un champ **Doses reçues en même temps** : chaque dose au-delà de la première ajoute **+1 Puissance** _(p. 410)_. Le titre de la fenêtre et de la carte suit la Puissance (« Encaisser Seven-7 [12P] »).

## Arbitrages de DjamZ

Le livre ne tranche pas ces points ; le système applique ces choix, tous conformes au texte :

1. **L'armure balistique ne compte pas** dans le test de résistance (le jet écrit ne la contient pas).
2. **La pénétration réduit le bonus d'une protection sans percer une immunité** : un masque à gaz protège toujours d'une toxine inhalée.
3. **Doses** : +1 Puissance par dose supplémentaire, dans la fenêtre de résistance.
4. **Ingestion** : le livre la dit « plus lente » sans chiffre ; la rapidité reste celle que le MJ saisit.
5. **Nausée** : la neutralisation de 3 tours et le doublement des malus de blessure courent ensemble ; deux Nausées ne se cumulent pas.
6. **Paralysie** : seules les actions physiques sont bloquées ; la Matrice et l'astral restent possibles.
7. **Antitoxine** : le livre ne dit pas si deux antitoxines se cumulent ; le système retient **le plus haut indice**, comme les autres bonus de SR5 (arbitrage de DjamZ).

## Antitoxine

Le nanoware **Antitoxine** _(Chrome Flesh, p. 154)_ réduit la Puissance des toxines de son indice. Si la Puissance tombe sous 1, la toxine n'a plus aucun effet.

**Le préparer.** Sur l'implant, ajoutez un effet de catégorie **Propriétés spéciales**, cible **Antitoxine**, valeur égale à l'indice. L'effet ne compte que si l'implant est **actif**.

**En jeu**, l'indice est retiré de la Puissance **avant** le test de résistance, après les doses. Le titre de la fenêtre l'indique : « Encaisser Narcojet [11E] (Antitoxine −4) ».

Quand la Puissance tombe à 0, le jet a lieu quand même, puisque des doses ajoutées dans la fenêtre peuvent la faire remonter. La carte affiche alors **« Neutralisée par l'antitoxine : aucun effet »**, sans dommage ni statut.

**Les drogues aussi.** Quand le personnage prend une drogue, sa durée d'effet est divisée par l'indice de l'antitoxine, arrondi au supérieur ; la durée de la descente ne change pas. Avec deux antitoxines, le plus haut indice compte. Exemple : Zone, Constitution 3, 9 heures, 3 heures avec une antitoxine d'indice 3 _(Chrome Flesh p. 154 : « divisez la durée d'effet par l'indice de l'antitoxine » ; Livre de base p. 50 pour l'arrondi)_.

La division de la durée des drogues et de l'alcool, prévue par la même règle, n'est pas automatisée.

## Défauts anciens corrigés

- Une pénétration plus forte que la protection se changeait en **bonus** (pénétration −6 contre une protection 2 donnait +2 dés) ; elle annule désormais le bonus, sans plus.
- Avec une toxine personnalisée, **Appliquer l'effet** échouait sans rien poser (ni effets, ni dommages) : le nom de l'effet était cherché dans la liste du livre.
- Une toxine qui porte à la fois **Nausée et Paralysie** posait deux états « Incapable d'agir ». Elle n'en pose plus qu'**un seul**.

## Limites connues

- Les implants autres que l'antitoxine qui réduisent la Puissance ne sont pas automatisés.
