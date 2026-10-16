# Concepteur de drogue

Une fenêtre fabrique une **drogue customisée** à partir d'une base, de blocs et d'améliorateurs, et calcule tout le reste : effets, Vitesse, Durée, descente, addiction, Disponibilité, coût. La drogue créée est un objet Drogue ordinaire : elle se prend depuis la fiche et suit ses phases (montée, descente) comme les autres. _(À partir de la djamz.13)_

Règle appliquée : _Chrome Flesh, p. 194-196_ (gammes, drogues customisées, table « Coût des drogues customisées », améliorateurs).

## Qui s'en sert

Le concepteur s'ouvre par le bouton **Concepteur de drogue** en haut de l'onglet **Objets** ; une liste en tête de la fenêtre choisit pour qui est la drogue. _(Depuis la djamz.13 : l'icône de fiole de la fiche a disparu.)_

- **Le meneur de jeu** : la liste propose **les objets du monde** (en tête) puis les personnages. Sa drogue est créée tout de suite.
- **Le joueur ou la joueuse** dont un personnage a la compétence **Chimie** (ou tout personnage à soi quand le verrou « objets » est levé) : le bouton apparaît aussi, et la liste ne propose que ses personnages permis. Sa drogue est **soumise au MJ** : elle apparaît sur la fiche, mais ne peut pas être prise tant que le MJ ne l'a pas validée.

## Concevoir

1. **Base** (1 à 5 : Tank, Défenseur, Génie, Charmeur, Guerrier). Ses effets s'affichent à côté.
2. **Blocs** : pour chacun, un niveau (ou « — » pour ne pas le prendre). Les blocs 1 à 9 ont trois niveaux, les blocs 10 à 13 deux.
3. **Améliorateurs** : Ingestion, Inhalation (vecteurs en plus de l'Injection), Vitesse (jusqu'à 3, chacun retire un tour de combat aux 3 de base), Durée (jusqu'à 3, chacun ajoute 1D6 aux 10 × 1D6 minutes de base).
4. **Gamme** (de rue, standard, pharmaceutique, sur mesure) et **type d'addiction** (« les deux » par défaut, comme le dit le livre).

Le résultat se met à jour à chaque choix. Une recette qui enfreint une règle du livre est signalée en rouge et ne peut pas être créée :

- un bloc qui **baisse** un attribut est incompatible avec un bloc qui **monte** ce même attribut ;
- si la base baisse un attribut, un bloc qui le monte s'arrête au **niveau 2** ;
- pas plus de **+4** à un attribut, ni de **+4D6** d'initiative.

Un attribut ne descend jamais sous 1 : la fenêtre le rappelle quand la drogue en baisse un, mais elle ne connaît pas le personnage qui la prendra, c'est au MJ d'y veiller.

## Valider (MJ)

Quand un joueur ou une joueuse soumet une drogue, le MJ reçoit un message chuchoté avec le bouton **Examiner la drogue**. La fenêtre s'ouvre sur la recette : le MJ peut l'ajuster, puis **Valider** (la drogue est recalculée sur la recette retenue et peut être prise) ou **Refuser**. Le propriétaire est prévenu dans les deux cas. Seul le MJ peut valider ou refuser.

## Ce que la drogue fait en jeu

- Les attributs, les limites, les dés d'initiative et la Résistance à la douleur (base Tank) s'appliquent pendant la montée.
- La **descente** inflige la somme des descentes des blocs en dommages étourdissants **non résistés** ; ce qui déborde du moniteur passe en physique, à raison de 2E pour 1P.
- La gamme agit comme pour toute drogue : coût (moitié, double, six fois), durée de la descente, seuil d'addiction d'une drogue pharmaceutique.
- Les traits donnés par certains blocs au niveau 3 (Sensibilité à la douleur, Tremblements des mains, Asocial) sont écrits dans l'effet de jeu de la drogue : le MJ les ajoute à la main s'il le souhaite.

## Limites connues

- Le **test de fabrication** (Chimie + Logique, seuil Disponibilité × 2, intervalle 8 heures) n'est pas encore automatisé : la fenêtre calcule la drogue, elle ne la fabrique pas.
- Le bloc 8 (Langue de velours) donne **Charisme +2 au niveau 3**, comme le livre l'imprime (et non +3).
