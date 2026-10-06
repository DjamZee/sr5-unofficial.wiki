# Tables aléatoires

Foundry sait tirer une ligne au hasard dans une table. Le système sr5 lui ajoute de quoi monter une **table de butin** : dire combien de fois on tire, et combien d'exemplaires une ligne donne.

Sans ça, une planque de gang livre « des munitions » et « une arme ». Avec, elle livre « 2d6 munitions » et « 1d3 armes différentes ».

---

## Les trois champs

### Nombre de tirages

Sur la fiche de la table, onglet de configuration, **sous « Formule du jet »**.

Une formule — `1d4+1`, `3`, `2d6` — qui dit combien de fois la table est tirée d'un coup. Les résultats arrivent dans **un seul** message de chat, pas un par tirage.

Laissé vide, ou à `1`, la table se comporte comme une table ordinaire.

### Nuyens trouvés

Sur la fiche de la table, **sous « Nombre de tirages »**.

Une formule donnant la somme trouvée avec le butin — `2d6*100`, `500`,
`1d6*50+200`. Le montant est tiré en même temps que le reste et **écrit dans la
carte**, avec un bouton pour le verser :

> **Nuyens trouvés : 1 400¥**  [ Verser ]

Laissé vide, la table ne donne pas d'argent et la carte n'affiche rien.

Contrairement à une quantité, **zéro est ici un résultat** : un corps qui ne
portait rien, ça existe. En revanche une table ne peut jamais retirer d'argent,
un total négatif compte pour zéro.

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

## Distribuer le butin

La carte d'un tirage porte, sous les résultats, une ligne par chose à remettre :
le **matériel** et l'**argent**. Chacune a son bouton, et chacune se dépense
séparément — donner le matériel laisse l'argent à verser.

**Carte tirée par un joueur ou une joueuse** _(après la djamz.10, en relecture,
pas encore dans l'alpha)_ : ce que la carte donne est lu dans ses données, que
son auteur peut écrire, et la carte n'affiche que le nombre d'objets. Sur une
carte qu'aucun MJ n'a écrite, **Donner** et **Verser** affichent donc d'abord
au MJ la somme et chaque objet (nom, quantité, origine) ; s'il refuse, rien
n'est remis et le bouton reste à cliquer. Si la carte est modifiée pendant que
le MJ la lit, rien n'est remis non plus, et un avertissement le dit : on ne
remet que ce qui a été montré. Les tirages du MJ partent comme avant.

### Le matériel

Le bouton **Donner** copie sur le personnage sélectionné tout ce que le tirage
a sorti du compendium. Les lignes de texte ne sont pas concernées : on ne
distribue que ce qui est un objet.

- **Ce qui s'empile arrive empilé.** Douze balles font une ligne qui en porte
  douze ; deux épées font deux épées, parce qu'une épée porte son propre état.
- **Un seul destinataire.** Le butin ne se duplique pas : sélectionnez un seul
  jeton. Avec deux jetons sélectionnés, rien n'est donné et le bouton reste à
  cliquer.
- **N'importe qui peut recevoir** — un personnage, un figurant, une planque.
  Contrairement à l'argent, le matériel ne demande pas une bourse.
- Si un compendium a été désactivé depuis le tirage, les objets manquants sont
  **comptés et signalés** : vous savez ce qui n'a pas été remis.

### L'argent

Le bouton **Verser** paie les **personnages joueurs sélectionnés**, en parts
égales. Rien ne se perd à l'arrondi : 1 000¥ pour trois font 334, 333 et 333.

Ce qu'il faut savoir avant de cliquer :

- **Sélectionnez les jetons** de ceux qui touchent, puis cliquez. Un seul
  personnage sélectionné reçoit tout.
- **Le bouton est au MJ.** Vos joueurs voient le montant sur la carte, mais pas
  le bouton : distribuer le butin vous revient.
- **Seuls les personnages joueurs peuvent recevoir.** Un figurant n'a pas de
  bourse : le sélectionner donne un avertissement, et rien n'est versé.
- **Le bouton ne sert qu'une fois.** La carte garde ensuite la trace de qui a
  été payé. Un versement refusé, lui, ne consomme rien — vous pouvez corriger
  votre sélection et recliquer.
- **La somme apparait sur la fiche** du personnage comme un gain ordinaire,
  daté et nommé d'après la table. Voir
  [Argent et créditubes](Argent-et-creditubes).
- **Pour annuler**, supprimez la ligne sur la fiche du personnage : le bouton
  ne rend pas l'argent.

Le partage en parts égales est un confort de table, pas une règle : le livre ne
dit pas comment une équipe se répartit ce qu'elle trouve. Si votre table fait
autrement, sélectionnez un seul personnage et arbitrez.

---

## La fenêtre d’une ligne et l’onglet Résumé

- **Le bouton qui ajoute un document à une ligne est lisible.** Sur une ligne de type _Document_, le petit bouton à droite du champ « Document référencé » (celui où l’on colle un UUID) était écrasé à quelques pixels de haut. Il s’affiche maintenant comme le bouton du sélecteur de fichier juste en dessous.
- **La fenêtre respire.** Les champs ne collent plus au bord, les libellés sont en capitales, et les exemples grisés dans les champs vides (`2d6`, `Enter UUID…`) se lisent.
- **« Tirage avec remise » s’explique.** Dans l’onglet _Résumé_ de la table, la case porte un texte : **cochée**, un résultat tiré reste dans la table et peut ressortir au tirage suivant ; **décochée**, il est mis de côté jusqu’à « Réinitialiser les résultats » — et une table vidée ainsi se remet d’elle-même en jeu au tirage suivant (voir plus haut).

## Si vous veniez de Better Roll Tables

Ce module, qui portait ces fonctions, n'est plus maintenu et ne fonctionne pas en V13. Ses réglages ne sont **pas** repris : une table montée avec lui garde ses anciens drapeaux, que le système ignore, et se comporte comme une table ordinaire tant que les deux champs ci-dessus ne sont pas remplis.

Un piège fréquent hérité de cette époque : les renvois vers une sous-table écrits en **adresse de monde** alors que les tables vivent dans un compendium. Le tirage ne rend alors rien, sans le moindre message. Voir [Créer un module de contenu](Creer-un-module-de-contenu).

---

## Voir aussi

- [Messages de chat](Messages-de-chat) — l'allure de la carte de tirage
- [Argent et créditubes](Argent-et-creditubes) — où les nuyens versés atterrissent
- [Créer un module de contenu](Creer-un-module-de-contenu) — les tables imbriquées dans un compendium
- [Outils du MJ](Outils-du-MJ)
