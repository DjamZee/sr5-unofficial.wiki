# Tables aléatoires

Foundry sait tirer une ligne au hasard dans une table. Le système sr5 lui ajoute de quoi monter une **table de butin** : dire combien de fois on tire, et combien d'exemplaires une ligne donne.

Sans ça, une planque de gang livre « des munitions » et « une arme ». Avec, elle livre « 2d6 munitions » et « 1d3 armes différentes ».

---

## Les deux champs

### Nombre de tirages

Sur la fiche de la table, onglet de configuration, **sous « Formule du jet »**.

Une formule — `1d4+1`, `3`, `2d6` — qui dit combien de fois la table est tirée d'un coup. Les résultats arrivent dans **un seul** message de chat, pas un par tirage.

Laissé vide, ou à `1`, la table se comporte comme une table ordinaire.

### Quantité

Sur la configuration d'une **ligne** de la table (l'icône d'engrenage à droite de la ligne), **sous « Poids »**.

Une formule qui dit combien d'exemplaires cette ligne donne quand elle sort. La carte de chat l'affiche devant le texte :

> **×7** Munitions

Laissée vide, ou à `1`, la ligne sort une fois, sans rien devant elle.

---

## Le cas qui change tout : une quantité sur une sous-table

Une ligne peut renvoyer vers une autre table — c'est ce qui permet à une table « Butin » de piocher dans une table « Armes de poing ».

Quand cette ligne porte une quantité, elle ne recopie pas le même résultat plusieurs fois : **elle relance la sous-table**. Une quantité de `1d3` sur une ligne « Armes de poing » donne donc une à trois armes **différentes**.

C'est la différence entre « trois fois le même Ares Predator » et « un Predator, un Colt et un Ruger ». C'est presque toujours ce qu'on veut d'une table de butin.

---

## Monter une table de butin

Un exemple complet, pour une planque de gang.

**La sous-table « Armes de poing »** — trois lignes de texte, formule `1d3`, rien de particulier.

**La table « Planque de gang »** :

| Champ | Valeur |
|---|---|
| Formule du jet | `1d3` |
| Nombre de tirages | `3` |

| Ligne | Plage | Quantité |
|---|---|---|
| Munitions | 1 | `2d6` |
| → table « Armes de poing » | 2 | `1d3` |
| Trousse de premiers soins | 3 | _(vide)_ |

Un tirage donne trois lignes, dont les quantités varient à chaque fois.

---

## Bon à savoir

- **Une quantité ne fait jamais disparaître une ligne.** Une formule qui sortirait à zéro ou en négatif compte quand même pour un : une ligne qui s'escamoterait en silence serait plus déroutante qu'utile. Pour qu'une table puisse ne rien donner, écrivez une ligne « Rien ».
- **Une formule qui ne se comprend pas ne bloque pas la partie.** Le système prévient le MJ et tire une fois, comme si le champ était vide.
- **Les champs n'apparaissent qu'en mode édition** de la fiche de table. En mode lecture, la fiche n'a pas de formulaire.
- **La formule du jet reste celle de Foundry** et doit toujours couvrir les plages de la table. Le nombre de tirages ne la remplace pas : il dit combien de fois elle est lancée.
- Les sous-tables s'emboîtent sur **cinq niveaux** au maximum.
- **Afficher le dé ou non se décide par table** (case _Afficher la formule_ de Foundry). Si vous n'en voulez jamais, quelle que soit la provenance de la table, un réglage de monde le fait pour toutes d'un coup : voir [Réglages du système](Reglages-du-systeme).

---

## Ce qu'un tirage multiple fait de lui-même

Dès qu'une table est tirée plusieurs fois d'un coup, deux choses se règlent toutes seules.

**Les lignes identiques sont regroupées.** Si le même résultat sort trois fois, la carte n'écrit pas trois lignes : elle en écrit une, avec **×3** devant. Les quantités s'additionnent, donc une ligne « 2d6 munitions » qui sort deux fois annonce le total des deux jets, pas l'un des deux.

Deux lignes qui se ressemblent mais viennent de **tables différentes** ne sont jamais fusionnées : ce sont deux lignes de deux tables, et les additionner annoncerait un total que les dés n'ont pas produit.

**Une table sans remise qu'on épuise est remise en jeu.** Une table cochée _sans remise_ retire chaque ligne au fur et à mesure. Lui demander cinq tirages quand elle n'a que trois lignes ne rend donc que trois résultats — sans rien dire. Le système la recycle : les trois lignes sortent d'abord, chacune une fois, puis la table repart et en donne deux de plus.

Vous obtenez toujours le nombre demandé.

---

## Si vous veniez de Better Roll Tables

Ce module, qui portait ces fonctions, n'est plus maintenu et ne fonctionne pas en V13. Ses réglages ne sont **pas** repris : une table montée avec lui garde ses anciens drapeaux, que le système ignore, et se comporte comme une table ordinaire tant que les deux champs ci-dessus ne sont pas remplis.

Un piège fréquent hérité de cette époque : les renvois vers une sous-table écrits en **adresse de monde** alors que les tables vivent dans un compendium. Le tirage ne rend alors rien, sans le moindre message. Voir [Créer un module de contenu](Creer-un-module-de-contenu).

---

## Voir aussi

- [Messages de chat](Messages-de-chat) — l'allure de la carte de tirage
- [Créer un module de contenu](Creer-un-module-de-contenu) — les tables imbriquées dans un compendium
- [Outils du MJ](Outils-du-MJ)
