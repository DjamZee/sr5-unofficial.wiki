Préambule : le système d'effets "maison" permet de modifier les valeurs d'un `Actor`, d'un `Item`, ou provoquer un fonctionnement particulier du système (car malheureusement tout n'est pas très "carré" dans Shadowrun 5...)

- Nous appelons `Actor` tous les types de personnages (PJ, Grunt, Esprit...).
- Nous appelons `Item` tous les types d'objet qu'un personnage peut posséder (Armes, traits, programmes, contacts...).

Même si nous avons essayé de rendre les choses le plus lisible pour un humain, le système repose tout de même sur une connaissance correcte du modèle de données des `Actors`. 

Vous pouvez observer le modèle de données via le fichier `template.json` à la racine du dossier du système ou en tapant `game.actors.getName("Nom_du_perso")` dans la console. Les différentes données se trouvent alors dans `data.data`

## Où enregistrer un effet ?
La plupart des `Items `comporte un onglet _Effet_

Cet onglet est divisé en 3 sections : 
- les _**Effets sur le propriétaire**_: c'est à dire les effets qui vont s'appliquer à l'`Actor` qui possède l'`Item` sur lequel est ajouté l'effet.
- les _**Effets sur l'objet**_: c'est à dire les effets qui vont modifier le modèle de données de l'`Item`, et non de l'`Actor`, sur lequel est ajouté l'effet.
- les _**Effets sur le système**_: des effets particuliers, pour les cas particuliers...

**Qui peut écrire les effets** _(depuis la djamz.11)_ : par défaut, le ou la propriétaire de l'objet, comme avant. Le réglage de monde **Effets des objets écrits par le MJ seul** (voir [Réglages du système](Reglages-du-systeme)) les réserve au MJ : le joueur ou la joueuse voit les trois sections, mais ses champs sont grisés, les boutons d'ajout, de copie et de suppression disparaissent, et une modification des effets est refusée avec un avertissement (le reste de l'objet s'enregistre normalement).

**Une catégorie ou une propriété absente des listes** _(depuis la djamz.11)_ — écrite par un module de contenu plus récent, ou à la main — s'affiche telle quelle, suivie de « (hors liste) », et n'est plus effacée quand on enregistre la fiche.

# Effets sur le propriétaire
Pour ajouter un effet sur le propriétaire de l'objet, cliquez sur l'icone `+` en bout de ligne.
Vous pouvez ajouter plusieurs effets sur le même objet, ils s'appliqueront tous.

La plupart des effets sont liés au fait que l'`Item` soit équipé ou non.

## Description des champs
### Champ Catégorie
Il s'agit d'un filtre pour commencer à définir quelle `clé` de l'`Actor` doit être modifiée.

Le choix de la `Catégorie` va déterminer le contenu du second champ: `Propriété`.

### Champ Propriété
Son contenu change en fonction du choix de la `Catégorie`.

Il permet de choisir précisément quelle `clé` de l'`Actor` va être modifiée.

### Champ Type
Permet de définir la nature du champ suivant `V` pour Valeur.

En fonction du choix de la `Propriété`, le champ Type peut contenir les choix suivants:
- _**Valeur**_: le nombre définit dans le champ `V` est ajouté à la valeur actuelle de la `clé` choisie en `Propriété`
- _**Indice**_:  le champ `V` est automatiquement rempli avec la valeur d'Indice de l'`Item` sur lequel l'effet est appliqué.
- _**Succès**_: le champ `V` est automatiquement rempli avec la valeur de Succès de l'`Item` sur lequel l'effet est appliqué (pour les sorts, par ex).
- Valeur (remplace): le nombre définit dans le champ `V` remplace la valeur actuelle de la `clé` choisie en `Propriété`. Sur la Limite d'une compétence, il prend la place de la Limite liée (Sociale, Mentale…), et les autres bonus de Limite de la compétence s'y ajoutent ; de deux remplacements, le plus haut compte _(depuis la djamz.11)_.
- _**Succès (remplace)**_ et _**Succès excédentaires (remplace)**_ _(depuis la djamz.11)_ : comme Succès et Succès excédentaires, mais la valeur remplace au lieu de s'ajouter. Avec la case **T**, l'effet transmis à la cible garde ce remplacement (Sens animal, Œil de la meute : la Limite de Perception devient les succès excédentaires).
- Booléen: le champ `V` proposera un booléen.

### Champ V
Il s'agit de la Valeur qui est appliquée à la `clé`.

Suivant le choix effectué dans `Type`, le champs peut être automatiquement rempli.

Si vous devez saisir une valeur, celle-ci peut être positive ou négative.

### Champ M
Il s'agit d'un Multiplicateur appliqué à la valeur de `V`. Par défaut, si la case est vide, le multiplicateur est de 1.

### Champ Wifi
Détermine si l'effet s'applique en fonction du Wifi de l'`Item` sur lequel l'effet est placé.

En d'autres termes, si la case Wifi est cochée, l'effet ne s'applique _que_ si l'`Item` est en mode Wifi. Sinon, l'effet ne sera pas appliqué.

Une qualité, un pouvoir ou un écho n'a pas de sans-fil : ne cochez pas cette case pour dire « seulement dans telle situation », utilisez la case **Circonstanciel** et son champ **Quand ?**.

### Champ Descente (drogues) _(depuis la djamz.11)_
Sur une drogue, la colonne Wifi est remplacée par une case **Descente** (icône virus). Cochée, l'effet ne vaut que pendant la descente ; décochée, il vaut pendant la montée, c'est-à-dire l'effet de la drogue _(Chrome Flesh, p. 194)_. Voir [Panorama des types d'objet](Panorama-des-objets#les-drogues).

### Champ T (Transfert)
Détermine si l'effet est transférable à un autre `Acteur` que celui qui possède l'`Item`.
Nécessaire pour les Sorts et les Formes complexes.

## Détails des champs Catégorie et Propriété

### Attributs
Permet de modifier les valeurs naturelles et/ou augmentée des Attributs de l'`Actor`.

### Attributs spéciaux
Permet de modifier les valeurs naturelles et/ou augmentée des Attributs spéciaux (Chance, Magie, Résonance) de l'`Actor`.

### Essence
Permet de modifier la valeur d'essence de l'`Actor`. Pas besoin d'utiliser ceci pour les Augmentations, la perte d'Essence est calculée automatiquement via le champ Essence de la fiche d'`Item`

### Initiatives
Permet de modifier l'Indice ou le nombre de Dés d'initiative, pour chaque initiative.

### Initiatives
Permet de modifier les limites de l'`Actor`.

### Allonge
Permet de modifier l'Allonge de base de l'`Actor`. Il ne s'agit pas de l'allonge conférée par l'`Item`, celle-ci se trouve sur la fiche d'`Item`.

### Attributs dérivés
Permet de modifier les Attributs dérivés de l'`Actor`.

### Mouvements & Poids
Permet de modifier les Mouvements ou les jets liés au poids, de l'`Actor`.
Chaque Mouvement/Poids peut être modifié selon:
- _**Base**_: la valeur de base (par exemple la vitesse de course de base d'un humain est de `Agilité x 4`, si vous ajoutez 1 à la base, la valeur de course devient `(Agilité x 4) + 1 `)
- _**Extra**_: la valeur du bonus gagné par succès (par exemple, un humain qui sprint gagne 2m par succès, si vous ajoutez 1 à l'extra, le gain par succès et de 3m)
- _**Maximum**_: certains mouvements on une valeur maximum, cette clé vous permet de la modifier.
- _**Réserve de dés**_: un bonus à la réserve de dés
- _**Limite**_: un bonus à la Limite du test (si applicable)

### Compétences
Permet de modifier une compétence spécifique de l'`Actor`.
Chaque Compétence peut être modifiée selon: 
- _**Indice**_: il s'agit de l'Indice de la compétence.
- _**Réserve de dés**_: il s'agit de l'Indice + Attribut Lié de la compétence (préférez utiliser l'Indice, plutôt que la réserve)
- _**Limite**_: la limite lié à la compétence.

Certaines compétences contiennent des champs supplémentaires spécifiques à leur usage.

### Groupes de Compétences
Permet de modifier l'Indice d'un groupe de compétence spécifique de l'`Actor`.

### Défenses
Permet de modifier les réserves de dés ou les Limites liées aux défenses de l'`Actor`.
Le jet de défense gratuite de Shadowrun est ici appelé Défense Standard, les autres sont les défenses actives.

### Résistances
Permet de modifier les réserves de dés liées aux résistances de l'`Actor`.

Le jet d'encaissement standard de shadowrun est ici appelé _Dommages_. Nul besoin d'ajouter ce champs pour une armure, le champs `Indice d'Armure` de l'`Item` est automatiquement pris en compte.

_Accident_ est utilisé pour les tests d'Accident des véhicules. Les autres résistances sont assez explicites.

### Armures
Permet de modifier les indices d'armure de l'`Actor`.

La valeur _Armure_, correspond à l'armure standard de Shadowrun. Nul besoin d'ajouter ce champs pour une armure, le champs `Indice d'Armure` de l'`Item` est automatiquement pris en compte, mais une augmentation pourrait conférer 1 point d'armure à l'`Actor`, par exemple.

Les autres valeur d'Armures sont utilisées pour les résistances aux dommages spéciaux.

### Moniteurs de condition
Permet de modifier les moniteurs de condition de l'`Actor`. Pour chaque type de moniteur vous pouvez conférer un bonus à:
- _**Nombre de cases**_: ajouter ou retirer des cases au moniteur de condition.
- _**Case ignorée**_: la valeur entrée est le nombre de cases ignorées avant de calculer les pénalités de dommages. 
- _**Seuil de Pénalité**_: par défaut, un `Actor` subit une pénalité toutes les 3 cases de dommages. En modifiant ce paramètre de +1, l'`Actor` subit une pénalité toutes les 4 cases de dommages. En mettant un -1, l'`Actor` subit une pénalité toutes les 2 cases de dommages.
- _**Soins**_: soigne un nombre de case égale à la valeur.
- _**Dommages non résistés**_: inflige un nombre de case égale à la valeur, sans jet d'encaissement. Le surplus déborde comme pour un encaissement normal (Étourdissant → Physique, puis surplus et mort). Appliqués par le MJ pour un joueur ou une joueuse, ces dommages lui sont soumis pour confirmation _(depuis la djamz.11)_.
- _**Dommages temporaires**_: inflige un nombre de case de dommage temporaire égale à la valeur. C'est à dire que quand l'effet se dissipe, les cases sont annulées.

Attention: certains types d'acteur n'ont qu'un moniteur de condition au lieu de 2 (étourdissant et physique). Ce moniteur est appelé _Moniteur_.
Si vous créez un effet qui s'applique au _Moniteur étourdissant_ ou au _Moniteur physique_, pensez à le créer également pour le `Moniteur` afin qu'il fonctionne sur tous les types d'`Actor`.

### Pénalités
La pénalité _Effet externe_ s'appliquent à tous les jets de dés, sauf ceux de résistances aux dommages et à l'indice d'initiative. Elle permet de simuler certains effets que peuvent subir les `Actors`.

Un effet positif sur la pénalité de blessures (_Dommages_, `system.penalties.condition.actual`) réduit le malus de blessure sans jamais le rendre positif : un personnage indemne reste à 0 _(depuis la djamz.11 ; Réducteur de trauma, Chrome Flesh p. 123)_.

### Attributs Matriciels
Permet de modifier les valeurs d' Attributs Matriciels de l'`Actor`. Les attributs de l'`appareil` équipé sont copiés sur le modèle de données de l'`Actor`. Donc, si vous créez un programme qui augmente de 1 l'Attribut de corruption du deck, c'est ici que vous devez intervenir, pas sur l'`Item` d'appareil.

### Résistances Matricielles
Permet de modifier les réserves de dés des Résistances Matricielles de l'`Actor`.

### Actions Matricielles
Permet de modifier les Actions Matricielles de l'`Actor`. Pour chaque Action, il y a 3 paramètres:
- _**Réserves de dés**_
- _**Limite**_
- _**Réserves de dés de la défense**_

### Programmes
La valeur Programmes Maximum permet de modifier le nombre de programmes maximum de l'`appareil` (rappel, les attributs de l'`appareil` équipé sont copiés sur le modèle de l'`Actor`)

Les autres choix possibles correspondent aux différents programmes de Shadowrun.
TODO: a déplacer dans _Effets sur le système_

### Magie
Permet de modifier les différentes actions liées à la magie.
- **_Dommages astraux_** correspond à la valeur de dommages qu'inflige le personnage.
- **_Points de pouvoir [Maximum]_** permet d'éditer les Points de pouvoir maximum des adeptes.
- **_Mana gris_** _(depuis la djamz.11)_ donne l'indice de mana gris d'une armure ou d'un tatouage _(Better Than Bad p. 140-141)_ ; seul le plus haut compte. Les objets de mana gris du compendium et du Mégapack visent déjà cette propriété.
- Les autres sont des réserves de dés.

### Test de Pilotage
Permet de modifier la Réserve de dés du test de Pilotage, ou sa Limite.

### Vision
- _**Type de vision**_: permet d'activer le type de vision spécifiée. Il existe 2 valeurs, naturelle ou augmentée. La valeur augmentée prend systématiquement le dessus sur la valeur naturelle.
- _**Modificateurs environnementaux**_: correspond au modificateur de ligne dans la table des Modificateurs environnementaux. Une valeur négative signifie qu'on remonte d'un nombre de ligne égal à la valeur. Une valeur positive qu'on descend d'un nombre égal à la valeur.

### Réputation


### Cas spécial
Certains cas spéciaux, impossibles à coder autrement, sont gérés ici. La plupart d'entre eux correspondent à un `Item` précis:
- _**Câblage de contrôle de véhicule**_: permet de définir que l'`Item` confère un bonus de Câblage de contrôle.
- _**Concentration**_: permet de simuler le trait Concentration accrue.
- _**Seuil de tous les tests (+)**_ _(depuis la djamz.11)_: s'ajoute au seuil de tout test qui en a un, sans effet sur un test sans seuil (Bliss, Orchidée pourpre : +1). La fenêtre de jet et la carte le montrent.
- _**Smartlink**_: permet de simuler le fonctionnement du smartlink. Une valeur à 1 pour un smartlink externe, une valeur à 2 pour un smartlink payé en Essence.
- _**Réduction de Dommages**_: réduit les dégats de la valeur choisie s'ils sont supérieur à 1 (=Producteur de plaquettes).
- _**Armure renforcée**_: permet de simuler les effets du pouvoir du même nom.
- _**Armure astrale renforcée**_: permet de simuler les effets du pouvoir armure mystique renforcée.
- _**Aura énergétique**_: permet de simuler les effets du pouvoir aura énergétique.

### Armes
- _**Précision**_: permet d'ajouter un bonus ou un malus à la précision de toutes les armes de la famille sélectionnée que possède l'`Acteur` (pour le pouvoir d'Adepte Précision Améliorée).
- _**Valeur de dommages**_: permet d'ajouter un bonus ou un malus à la VD de toutes les armes que possède l'`Acteur` liées à la compétence sélectionnée.

### Attaques ciblées _(depuis la djamz.11)_
N'importe quel objet (arme, implant, qualité, équipement…) peut réduire le malus d'une attaque ciblée. Choisissez l'attaque ciblée en `Propriété`, le type _Valeur_, et en `V` de combien le malus baisse : avec +1, une Prouesse passe de −4 à −3. Le malus s'arrête à 0 : un bonus ne donne jamais de dés en plus.

Sont proposées les attaques ciblées que la fenêtre de jet connaît en dehors des arts martiaux : Attaque violente, Partager les dommages et Prouesse _(Livre de base p. 196-197)_, les attaques ciblées liées aux munitions (tir en ricochet, coup de semonce, doubler la mise, éblouissement…, _Run & Gun p. 129-132_) et les points d'un véhicule (bloc moteur, réservoir, essieu, antenne, poignée de porte, moteur de vitre, _Run & Gun p. 128-129_ ; pneu, senseur, vitre, _Livre de base p. 206_). Les autres attaques ciblées (arracher des mains, briser l'arme, coup en traître, désarmer, enchevêtrer, feinte, projeter au sol, clouer, renversement de situation, ébranler, point vital, contre-lutte) et les points du corps d'une cible spécifique passent par la catégorie **Arts martiaux**, utilisable elle aussi sur n'importe quel objet (voir [Arts martiaux](Arts-martiaux)) : on ne les retrouve pas ici, pour ne pas compter deux fois le même bonus.

Quand on change la catégorie d'un effet, la propriété choisie dans l'ancienne catégorie est vidée : il faut en choisir une nouvelle.

L'effet s'applique tout seul, comme celui d'une technique : posé sur une technique d'arts martiaux qui est une action, il n'attend pas qu'on l'active.

### Personnalisé
Permet de rentrer manuellement le chemin de la `clé` a modifier.

# Effets sur l'objet
Permet d'appliquer un effet à un item, plutot qu'à un acteur.
Ils sont utilisés par les `items` issus des compendiums "officiels" et gèrent essentiellement des cas très particuliers.

# Effets sur le système
Les effets sur le système modifie la manière dont le système va gérer l'`item`.
Ils sont utilisés par les `items` issus des compendiums "officiels" et gèrent essentiellement des cas très particuliers.

## Cas spécial
- _**Modificateur de maintien -1**_: change le malus de maintien de -2 à -1.
- _**Coût d'essence doublé**_: multiplie par 2 toutes les sources de réduction d'essence.

## Jet spécifique
Permet de provoquer une automatisation particulière lors du jet de dés qui emploie l'`item`.

## Pouvoir d'esprit
Permet d'identifier l'`item` comme étant un pouvoir d'esprit particulier.
Nécessaire pour l'ajout automatique des pouvoirs aux esprits invoqués.

## Tradition magique
Permet d'identifier l'`item` comme étant une tradition particulière.
Nécessaire pour synchroniser la tradition avec les champs magiques.

## Objet possédé de base par...
Permet d'identifier l'`item` comme étant ajouté automatiquement à la création d'un nouvel `actor` du type sélectionner dans le champ _Propriété_.
Fonctionne en conjonction avec des compendiums particuliers.