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

## Maladies (pathogènes)

_Après la djamz.10 (en relecture, pas encore dans l'alpha)._

Une maladie est une toxine qui revient _(Run Faster p. 111-112)_. Sur l'objet Toxine, la case **Pathogène (maladie)** ouvre ses champs :

- **Vitesse** : à la fois l'incubation et l'intervalle entre deux tests (minute, heure, jour, semaine, mois du calendrier).
- **Tests minimum** : le nombre entre parenthèses du livre. Ces tests sont à faire même quand la Puissance est tombée à 0.
- **Malus du sujet volontaire** : retiré au premier test seulement (Cypher : 2).
- **Effets** : Force, Logique et Volonté réduites (Masque rouge), Essence et Magie réduites (Cryptococcus), perte de mémoire (Cypher).
- **Effet final** : écrit sur la carte du MJ, jamais appliqué (mort, transformation).

Le déroulé, où rien ne bouge sans un clic du MJ :

1. **Exposition.** Le MJ actif clique **Infecter** sur la fiche du pathogène. Il coche les personnages ; s'il a sélectionné ou ciblé des jetons, ils sont déjà cochés. Il choisit le vecteur et le nombre de doses (+1 Puissance par dose en plus, _Livre de base p. 410_). Exposer de nouveau un personnage déjà malade ajoute les doses à son infection.
2. **Incubation.** Il ne se passe rien pendant un intervalle. La joueuse ne voit rien.
3. **Échéance.** Quand l'horloge du monde passe l'échéance, le MJ reçoit une carte avec deux boutons :
   - **Demander le test** : la joueuse reçoit une carte avec le bouton **Lancer la résistance**. Le jet utilise Constitution + Volonté + protections. La Pénétration ne retire que ce que donnent les systèmes de protection.
   - **Traitement (Guérison de maladies)** : le MJ saisit les succès excédentaires du sort, qui comptent en bonus jusqu'à la fin de la maladie _(Livre de base p. 291)_.
4. **Application.** Sur la carte du jet, seul le MJ actif voit **Appliquer à la maladie**. Il confirme les succès, puis le registre avance :
   - la Puissance restante s'ajoute au test suivant ;
   - la maladie est vaincue quand le minimum de tests est fait et que la Puissance est à 0.
   Le MJ peut aussi lancer le test lui-même si la joueuse est absente.
5. **Effets.** Tant que la Puissance restante est au-dessus de 0, la fiche applique :
   - Désorientation : −2 dés ;
   - Nausée : malus de blessure doublés ;
   - les attributs ou l'Essence réduits de cette Puissance.
   Ces effets disparaissent à la guérison. Cryptococcus soigné rend 1 point d'Essence par 24 heures, sur une carte du MJ.

**Ce que voit la joueuse :** rien pendant l'incubation. Ensuite, le nom de la maladie et ce qu'elle ressent. Le réglage **Maladies : tout montrer aux joueurs** lui montre aussi la Puissance et le nombre de tests.

**Ce qu'elle ne peut pas faire :** l'état des maladies vit dans un registre du monde que seul le MJ actif écrit. Rien n'est stocké sur la fiche ni sur une carte de chat. Une carte fabriquée par une joueuse n'a pas de bouton. Un jet ne s'applique qu'une fois, et seulement s'il répond à la demande en cours.

**Immunodéficience** : +2 à la Puissance de chaque test _(Livre de base p. 83)_, par la propriété spéciale du même nom.

Dans le Mégapack, les objets suivants sont des Toxines avec leur partie maladie, et leur effet final n'est jamais appliqué :

- Masque rouge, Cypher et Cryptococcus metaformans _(Balles et pansements p. 20-21)_ ;
- les trois souches du VVHMH _(Run Faster p. 112-113)_.

## Défauts anciens corrigés

- Une pénétration plus forte que la protection se changeait en **bonus** (pénétration −6 contre une protection 2 donnait +2 dés) ; elle annule désormais le bonus, sans plus.
- Avec une toxine personnalisée, **Appliquer l'effet** échouait sans rien poser (ni effets, ni dommages) : le nom de l'effet était cherché dans la liste du livre.
- Une toxine qui porte à la fois **Nausée et Paralysie** posait deux états « Incapable d'agir ». Elle n'en pose plus qu'**un seul**.

## Limites connues

- Les implants autres que l'antitoxine qui réduisent la Puissance ne sont pas automatisés.
- Maladies : les dommages (Cypher) et la perte de mémoire sont écrits sur la carte du MJ, qui les applique lui-même. La mort et la transformation ne sont jamais appliquées.
- Maladies : la joueuse peut modifier sa propre carte de jet. Le MJ voit les succès proposés avant d'appliquer, et c'est lui qui les confirme.
