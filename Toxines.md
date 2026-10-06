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

## Les toxines du Mégapack

_Après la djamz.10 (en relecture, pas encore dans le Mégapack publié)._

Jusqu'ici, les toxines du Mégapack (dossier « Drogues, Médocs & Toxines > Toxines ») étaient rangées comme des **drogues** : on ne pouvait ni les déposer sur une arme ni lancer leur test de résistance. Elles sont maintenant des objets **Toxine**, avec vecteurs, rapidité, Puissance, pénétration, effets et type de dommages repris du livre :

- Livre de base p. 411-412 : Gamma-scopolamine, gaz poivre, gaz lacrymogène, gaz vomitif, Narcoject, Neuro-Stun VIII, IX et X, Seven-7 ;
- Balles & Pansements p. 20 : Dread, Picrotoxine, Rétro, Rocuronium ;
- Âmes Volées p. 191 : chloroforme, hydrate de chloral, extrait de nénuphars de Caldwell (normal et concentré) ;
- Better Than Bad p. 141 : Blight ; Howling Shadows p. 187 : toxine du dard caudal du drake (Puissance = Magie) ; Hard Targets p. 133 : poudre zubembie.

Ce que le livre dit et que le système n'applique pas (Puissance selon le vecteur pour l'extrait de Caldwell, Puissance 15 pour l'hydrate de chloral mêlé à l'alcool, panique du Dread, durée du chloroforme) est écrit dans le champ **Effet spécial**, affiché sur la carte. Le Dread porte « Pénétration : 1 » dans le livre ; le champ n'accepte que 0 ou moins, il reste à 0.

Les drogues et médicaments du même dossier (DMSO, Laël, Slab, solution saline, nutriments liquides) restent des drogues.

Éprouvé en jeu (relecture d'Églantine, alpha 8543c343, Mégapack ea54a83f) : Narcojet sur un pistolet à fléchettes, de l'attaque jusqu'aux dommages appliqués ; chloroforme arrêté par un masque à gaz ; Neuro-Stun VIII qui passe par le contact malgré le masque ; poudre zubembie (contact) qui paralyse ; toxine de drake dont la Puissance suit la Magie du porteur. **Le bouton « Appliquer l'effet de la toxine » applique tout au clic** : le tour indiqué est un rappel pour le MJ, qui clique quand ce tour arrive. Pour « Résister à la toxine », sélectionner le jeton de la **cible** : le test part du jeton sélectionné.

## Les toxines du compendium « [fr] Drogues »

_Après la djamz.10 (en relecture, pas encore dans le module de compendiums installé)._

Le compendium **[fr] Drogues** du module de compendiums gagne un dossier **Toxines** : 27 objets **Toxine**, pour tous les MJ et pas seulement ceux du Mégapack. Ce sont les 20 toxines du Mégapack ci-dessus, plus 7 toxines d'assassin de Hard Targets qui n'existaient nulle part :

- Hard Targets p. 192-194 : aconit, atropine, tétrodotoxine, venin d'aspic canis, venin d'Ekyelbenie, venin de naga, venin de novascorpion.

Chaque valeur a été relue au livre. Trois écarts avec le Mégapack sont corrigés, dans le compendium comme dans le Mégapack (en relecture) : le nom **Narcoject** (orthographe du livre de base, p. 411), l'**extrait concentré de nénuphars de Caldwell** à 12R et 1 000 ¥ (et non 10R et 600 ¥ : Âmes Volées p. 193), et la durée minimale d'une heure de l'extrait de Caldwell.

Les vitesses longues sont comptées en tours de combat de 3 secondes : venin d'aspic canis 20 tours (1 minute), venin de novascorpion 1 200 tours (1 heure). La tétrodotoxine agit en 1 tour par injection, en 10 minutes si on l'avale (écrit dans l'effet spécial). Le **venin de naga** a une Puissance égale à la Magie du naga qui l'a produit : elle vaut 0 dans le compendium, **à saisir avant usage**, comme son prix (Puissance × 100 ¥).

Éprouvé en jeu (alpha c800ce88, objets importés du compendium) : Narcoject sur un pistolet à fléchettes (15E, résistance Constitution + Volonté, dommages appliqués) ; venin d'Ekyelbenie par contact, que le masque à gaz n'arrête pas (8P, effet spécial affiché sur la carte) ; chloroforme arrêté par le masque à gaz (« Immunisé (Masque à gaz) : aucun effet »), et résisté normalement sans masque. La grenade à gaz n'a pas été éprouvée.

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

**Quand le MJ applique la carte d'un joueur ou d'une joueuse** _(après la djamz.10, en relecture, pas encore dans l'alpha ; Jonas)_ : le MJ ne reprend rien de ce que la carte écrit. Une fenêtre lui montre la toxine **relue sur l'arme** qui a tiré (nom, Puissance avec les doses, le tir ciblé et l'antitoxine de la cible), les succès **recomptés sur les dés** dans la réserve qu'il recalcule (plus la Chance), les dommages qui en sortent et les effets de la toxine ; il confirme ou non. Si la carte annonçait un autre nombre de succès, la fenêtre le dit. Une carte ne sert qu'une fois, sa copie exacte non plus. Une carte dont l'auteur ne possède pas le personnage qu'elle empoisonne n'a pas de bouton chez le MJ ; si l'arme est introuvable ou les dés illisibles, le MJ est averti et applique à la main.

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

1. **Exposition.** Le MJ actif clique **Infecter** sur la fiche du pathogène. Il coche les personnages ; s'il a sélectionné des jetons, ils sont déjà cochés, et à défaut les jetons qu'il cible _(À partir de la djamz.11 : avant, sélectionnés et ciblés étaient pris ensemble)_. Il choisit le vecteur et le nombre de doses (+1 Puissance par dose en plus, _Livre de base p. 410_). Exposer de nouveau un personnage déjà malade ajoute les doses à son infection.
2. **Incubation.** Il ne se passe rien pendant un intervalle. Le joueur ou la joueuse ne voit rien.
3. **Échéance.** Quand l'horloge du monde passe l'échéance, le MJ reçoit une carte avec deux boutons :
   - **Demander le test** : le joueur ou la joueuse reçoit une carte avec le bouton **Lancer la résistance**. Le jet utilise Constitution + Volonté + protections. La Pénétration ne retire que ce que donnent les systèmes de protection.
   - **Traitement (Guérison de maladies)** : le MJ saisit les succès excédentaires du sort, qui comptent en bonus jusqu'à la fin de la maladie _(Livre de base p. 291)_.
4. **Application.** Sur la carte du jet, seul le MJ actif voit **Appliquer à la maladie**. Il confirme les succès, puis le registre avance. _(À partir de la djamz.11)_ La réserve affichée est celle que le MJ recalcule depuis la fiche, pas celle de la carte ; si la carte annonce plus de succès que cette réserve, une alerte s'affiche, le champ reste vide, et les succès retenus ne peuvent pas la dépasser. Si le jet a utilisé **Repousser les limites** _(Livre de base p. 58)_, la Chance lue sur la fiche s'ajoute à la réserve ; comme les 6 explosent alors, un vrai jet peut aller au-delà : le MJ est averti, mais c'est son chiffre qui compte, sans plafond. Un double clic n'ouvre qu'une fenêtre. _(Après la djamz.10, en relecture, pas encore dans l'alpha.)_ Le bouton n'apparaît que sur un jet écrit par un MJ ou par le joueur ou la joueuse qui possède le personnage malade. Le champ part des succès **comptés sur les dés** de la carte, dans la réserve du MJ, et non des succès écrits dessus : s'ils diffèrent, une alerte le dit ; si la carte ne montre pas ses dés, le champ reste vide et le MJ saisit lui-même. Une même demande n'ouvre qu'une fenêtre, même si la carte est affichée deux fois (fil de discussion et carte détachée). L'alerte « un attribut ou l'Essence est tombé à 0 » ne regarde que ce que la maladie réduit _(Balles et Bandages p. 21)_.
   - la Puissance restante s'ajoute au test suivant ;
   - la maladie est vaincue quand le minimum de tests est fait et que la Puissance est à 0.
   Le MJ peut aussi lancer le test lui-même en l'absence du joueur ou de la joueuse.
5. **Effets.** Tant que la Puissance restante est au-dessus de 0, la fiche applique :
   - Désorientation : −2 dés ;
   - Nausée : malus de blessure doublés ;
   - les attributs ou l'Essence réduits de cette Puissance.
   Ces effets disparaissent à la guérison. Cryptococcus soigné rend 1 point d'Essence par 24 heures, sur une carte du MJ.

   **Nouvelle exposition pendant cette récupération** _(après la djamz.10, en relecture)_ : le livre n'en dit rien _(Balles et pansements p. 21)_. Le bouton **Infecter** ne l'applique pas ; un avertissement du MJ nomme le personnage, et le MJ décide (il peut l'infecter de nouveau une fois la récupération finie). Avant, la dose s'ajoutait sans effet et l'exposition se perdait sans un mot.

**Ce que voit le joueur ou la joueuse :** rien pendant l'incubation. Ensuite, le nom de la maladie et ce que ressent son personnage. Le réglage **Maladies : tout montrer aux joueurs** lui montre aussi la Puissance et le nombre de tests.

**Ce qui lui est impossible :** l'état des maladies vit dans un registre du monde que seul le MJ actif écrit. Rien n'est stocké sur la fiche ni sur une carte de chat. Une carte fabriquée par un joueur ou une joueuse n'a pas de bouton. Un jet ne s'applique qu'une fois, et seulement s'il répond à la demande en cours.

**Avec deux MJ** _(après la djamz.10, en relecture, pas encore dans l'alpha)_ : seul le MJ actif peut cliquer **Demander le test**, **Traitement (Guérison de maladies)** ou **Rendre 1 point d'Essence** sur la carte des échéances. Un autre MJ reçoit l'avertissement « Seul le MJ actif tient le registre des maladies », et rien n'est posté. Avant, sa demande partait quand même : le joueur ou la joueuse lançait, puis lisait « Ce test a déjà été appliqué ».

**Immunodéficience** : +2 à la Puissance de chaque test _(Livre de base p. 83)_, par la propriété spéciale du même nom.

Dans le Mégapack, les objets suivants sont des Toxines avec leur partie maladie, et leur effet final n'est jamais appliqué :

- Masque rouge, Cypher et Cryptococcus metaformans _(Balles et pansements p. 20-21)_ ;
- les trois souches du VVHMH _(Run Faster p. 112-113)_.

## Masque à gaz et isolation chimique

_Après la djamz.10 (en relecture, pas encore dans l'alpha)._

Le masque à gaz rend **immunisé aux toxines inhalées**. L'isolation chimique rend immunisé aux toxines **de contact et inhalées** _(Livre de base p. 409-410 et 439)_. Ces deux immunités valent aussi contre les **maladies** du même vecteur. Les toxines injectées ou ingérées passent toujours.

- Une toxine contre laquelle le personnage est immunisé ne lance aucun test. Un message dit ce qui l'a protégé.
- Une toxine à deux vecteurs (gaz lacrymogène : contact et inhalation) contre un simple masque : seul le contact reste, et le choix du vecteur ne s'ouvre plus.
- Un pathogène : le MJ qui clique **Infecter** voit les personnages immunisés écartés. Ils sont nommés dans le message, sans être infectés.
- L'immunité vaut **tant que l'objet est actif** : il n'y a ni minuterie pour l'heure d'autonomie, ni suivi des dégâts. Quand la réserve d'air est vide ou l'isolation percée, **le MJ décoche l'objet** (arbitrage de DjamZ).
- L'isolation chimique est un accessoire : elle doit être **branchée sur une armure** pour compter.
- Dans les effets d'un objet : **Propriétés spéciales > Immunité aux toxines de contact / inhalées** (valeur 1).
- Données : masque à gaz, isolation chimique, et les armures qui les intègrent (Mitsuhama EE, Evo Armadillo, combinaisons spatiales, plongée étanche, Arctic Forces, Evo HEL), dans le Mégapack et dans les compendiums. Le pis-aller « +50 dés » a été retiré.

## Radiations

_Après la djamz.10 (en relecture, pas encore dans l'alpha)._

Une zone irradiée fait du mal avec le temps _(Run & Gun p. 164-165)_. Rien ne bouge sans un clic du MJ.

1. **Exposition.** Dans la configuration de la scène, onglet des modificateurs d'environnement, le MJ choisit la **Rigueur des radiations** et clique **Exposer aux radiations**. Il coche les personnages de la scène (s'il a sélectionné des jetons, seuls ceux-là sont cochés).
2. **L'Antirad** retire un niveau de rigueur par point d'indice _(Chrome Flesh p. 151)_. **La Tolérance aux radiations** en retire un de plus _(Chrome Flesh p. 170)_. Les deux se cumulent. En dessous de Légère, rien ne se passe : la carte le dit.
3. **L'horloge.** Le MJ reçoit une carte quand un test est dû. Il clique **Demander le test**, puis le joueur ou la joueuse lance **Constitution + Volonté**, plus les dés de protection antiradiations _(Run & Gun p. 100)_ et de Tolérance. L'armure ordinaire ne compte pas, ni l'armure implantée (blindage dermique) ou naturelle _(corrigé après la djamz.10, en relecture : le blindage dermique ajoutait ses dés)_.
4. **Le MJ applique.** La carte du joueur ou de la joueuse ne fait que proposer ses succès. Le MJ recalcule lui-même la réserve, et les succès sont plafonnés à cette réserve. Une carte modifiée est signalée. _(À partir de la djamz.11)_ Avec **Repousser les limites**, comme pour les maladies : réserve + Chance de la fiche, alerte au-delà, sans plafond. Un double clic n'ouvre qu'une fenêtre. _(Après la djamz.10, en relecture, pas encore dans l'alpha.)_ Les mêmes gardes que pour les maladies : le bouton n'apparaît que sur un jet écrit par un MJ ou par le joueur ou la joueuse qui possède le personnage ; le champ part des succès comptés sur les dés, jamais au-dessus de réserve + Chance (au-delà, ou sans dés, il reste vide et le MJ saisit son chiffre) ; une même demande n'ouvre qu'une fenêtre, même si la carte est affichée deux fois.
5. **Fin d'exposition** : un bouton sur chaque carte du MJ.

| Rigueur ressentie | Premier test | Puis | Puissance | Effet |
|---|---|---|---|---|
| Légère | 20 h | toutes les 12 h | 2, puis +1 | Nausée |
| Modérée | 18 h | toutes les 6 h | 3, puis +1 | Nausée |
| Sévère | 1 h | toutes les heures | 1, puis +1 | Dommages étourdissants + Nausée |
| Extrême | 1 min | toutes les minutes | 1, puis +1 | Dommages étourdissants + Nausée |
| Mortelle | 2 tours (6 s) | tous les 2 tours | 1, puis +1 | Dommages étourdissants + Nausée |

Chaque succès retire 1 à la Puissance, et ce qui reste fait l'effet. La Nausée est celle des toxines _(Livre de base p. 410)_ : elle double les malus, et la cible est incapable d'agir si la Puissance restante dépasse sa Volonté. Elle ne dure pas 10 minutes comme celle d'une toxine : elle tient **jusqu'au test suivant** (qui la remplace) ou **jusqu'à la fin d'exposition** _(Run & Gun p. 164-165)_. Seul le MJ actif peut demander un test ou terminer une exposition.

L'Evo Armadillo est dite « protégée contre les radiations » _(Run & Gun p. 96)_, mais sa fiche ne donne pas d'indice _(p. 97)_ : aucun dé n'est ajouté, et une note dans l'objet le rappelle au MJ.

**Arbitrages de DjamZ.** Run & Gun ne chiffre que Légère et Modérée. Sévère, Extrême et Mortelle suivent la fatigue due à l'environnement _(Livre de base p. 174)_ : 1, 2, 3… cases étourdissantes à chaque intervalle, plus la Nausée.

**Non automatisé, rappelé sur la carte du MJ** _(Run & Gun p. 165)_ : après une exposition Sévère ou pire, le personnage irradie lui-même dans un rayon de 10 m. Aucun test de guérison n'est possible dans une zone radioactive. En rigueur Modérée, on tombe inconscient au bout de 72 h et on meurt 72 h plus tard.

La rigueur ressentie est calculée **à l'exposition** : un Antirad pris en cours de route compte après **Fin d'exposition** puis une nouvelle exposition.

## Défauts anciens corrigés

- Une pénétration plus forte que la protection se changeait en **bonus** (pénétration −6 contre une protection 2 donnait +2 dés) ; elle annule désormais le bonus, sans plus.
- Avec une toxine personnalisée, **Appliquer l'effet** échouait sans rien poser (ni effets, ni dommages) : le nom de l'effet était cherché dans la liste du livre.
- Une toxine qui porte à la fois **Nausée et Paralysie** posait deux états « Incapable d'agir ». Elle n'en pose plus qu'**un seul**.

## Limites connues

- Les implants autres que l'antitoxine qui réduisent la Puissance ne sont pas automatisés.
- Maladies : les dommages (Cypher) et la perte de mémoire sont écrits sur la carte du MJ, qui les applique lui-même. La mort et la transformation ne sont jamais appliquées.
- Maladies : le joueur ou la joueuse peut modifier sa propre carte de jet. Le MJ voit les succès proposés avant d'appliquer, et c'est lui qui les confirme.
