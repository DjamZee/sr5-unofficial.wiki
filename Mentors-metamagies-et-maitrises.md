# Esprits mentors, métamagies et maîtrises magiques

Ce que le système fait des esprits mentors (Livre de base p. 76, 323-327 ; Arcanes Interdites p. 90-95, 176), des nouvelles métamagies d'Arcanes Interdites (p. 42-45) et de ses maîtrises magiques (p. 30-41).

## Esprit mentor

### Un avantage et un objet

- **L'avantage « Esprit mentor »** (5 Karma, Livre de base p. 76) reste une qualité. C'est lui qui s'achète.
- **Le mentor lui-même** est un objet à part, de type **Esprit mentor**. Il se crée avec le **+** de la ligne « Esprits mentors », dans le bloc Tradition de l'onglet Magie.
- Dans la fiche de la qualité, le champ **Mentor lié** désigne l'objet. On le choisit dans la liste, ou on y glisse l'objet mentor depuis la fiche du personnage.
- Les **bonus, le désavantage et le Masque viennent de l'objet**, jamais de la qualité.

Dans l'onglet Effets de l'objet, chaque effet a un **bloc** :

- **Tous** : s'applique à tout Éveillé qui suit ce mentor.
- **Magicien** : s'applique aux magiciens et magiciens spécialisés.
- **Adepte** : s'applique aux adeptes.
- **Désavantage** : malus permanents, par exemple −2 aux sorts de Combat pour la Colombe.

Les bonus « +2 si… » (en extérieur, sorts de transformation, esprits de l'Air…) peuvent être cochés **Circonstanciel**. Ils sont alors proposés en case dans la fenêtre du jet : catégorie de sorts, Drain, type d'esprit d'une invocation, d'un lien ou d'un bannissement.

### Règles appliquées

- **Un seul mentor** : seul le premier compte, et la fiche signale les suivants (Livre de base p. 76).
- **Magie à 0** : le mentor est **inerte**, désavantage compris, et la fiche l'indique (Livre de base p. 324). La perte de Magie due à l'Essence des implants est prise en compte.
- **Adepte mystique** : il choisit **une fois pour toutes** la voie Magicien ou Adepte, dans le champ « Voie de l'adepte mystique » de l'objet. Tant qu'elle n'est pas choisie, aucun bloc Magicien ou Adepte ne s'applique, et la fiche affiche « adepte mystique, choisir la voie du mentor ».
- **Points de pouvoir offerts** : le champ « PP offerts » s'ajoute au maximum de points de pouvoir de l'adepte. Le pouvoir lui-même se pose à la main.
- **Résister au désavantage** : le bouton dé de la ligne du mentor lance un test contre le seuil du mentor. Le test se fait avec **Charisme + Volonté** (Livre de base p. 325), ou les deux attributs choisis sur l'objet : Volonté + Intuition pour Chaos et Oracle, Charisme + Intuition pour le Conciliateur (Grimoire des Ombres p. 200-201). La carte de chat dit si le désavantage est surmonté.

### Avertissements de la fiche

- **Avantage Esprit mentor manquant** : un objet mentor sans qualité liée. Il s'applique quand même ; le MJ tranche.
- **Choisir un mentor** : une qualité Esprit mentor qui ne désigne aucun objet.
- **Bonus comptés deux fois** : une ancienne qualité mentor qui porte encore ses effets, à côté d'un objet mentor.

### Vos anciens mentors en qualité restent valides

Une qualité « Esprit mentor (Aigle) [Magicien] » qui porte ses propres effets fonctionne toujours, sans avertissement tant qu'il n'y a pas d'objet mentor. Pour passer au nouveau modèle, le MJ lance une macro de script :

```js
game.sr5.convertMentorQualities()
```

Une fenêtre propose **l'acteur sélectionné** ou **tous les acteurs du monde**. Pour chaque ancienne qualité, la macro :

- crée l'objet Esprit mentor avec ses effets, classés selon la variante [Adepte] ou [Magicien] ; les deux variantes d'un même mentor donnent un seul objet ;
- règle la voie d'un adepte mystique quand toutes ses qualités portent la même variante ;
- retire les effets de la qualité, la renomme « Esprit mentor » et la lie à l'objet, **sans la supprimer** ;
- envoie au MJ un résumé chuchoté.

Relancée, elle ne crée rien en double. Pour revenir en arrière :

```js
game.sr5.revertMentorConversion()
```

Cette commande rend à la qualité son nom et ses effets, et supprime les objets que la conversion avait créés.

Les deux commandes existent toutes faites dans le Mégapack : compendium **SR5 - Macros**, dossier **Outils du MJ**, macros **Convertir les esprits mentors** et **Annuler la conversion**. Glissez-les dans votre barre de macros : plus besoin de taper la commande dans la console. Elles sont réservées au MJ : le compendium n'est pas visible du joueur ou de la joueuse, et la commande refuse de toute façon un autre utilisateur. _(Après la djamz.11, en relecture.)_

### Masque du mentor (Arcanes Interdites p. 176)

C'est une règle optionnelle du livre. Le réglage de monde **Masque du mentor** est décoché par défaut. Une fois coché, une case **Masque** apparaît sur l'objet mentor.

- **Magicien** : tous ses Drains −1, sans descendre sous le plancher du livre, qui est de 2 (Livre de base p. 284, 299, 303, 304). Le bouton « Résister au drain (N) » montre déjà la valeur réduite.
- **Adepte** : +1 point de pouvoir.
- **Arbitrage de DjamZ** : un adepte mystique qui a choisi la voie Adepte a, en plus de son +1 PP, le −1 au Drain quand il lance un sort.
- Le seuil « −3 pour remarquer la magie » n'est pas automatisé.

## Nouvelles métamagies (Arcanes Interdites p. 42-45)

Elles se posent comme les autres : un objet Métamagie actif, dont l'effet vise la métamagie avec la valeur « true ».

- **Lancement de sorts structuré** (p. 43) :
  - plus de case « Lancement de sort précipité » ;
  - plus de réactifs à la place de la limite ;
  - la Chance ne lève plus la limite, ni au lancer ni après coup ;
  - en échange, le Drain des sorts est réduit de 1, avec un minimum de 1 et non de 2.
- **Défense harmonieuse** (p. 45) : une réserve de défense contre les sorts égale à Volonté + Magie + grade d'initié. Elle se voit dans le bloc Astral de la fiche (« actuel / max »). **Approximation acceptée** : la réserve est permanente, sans action gratuite pour la déclarer et sans passage en perception astrale.
- **Restent en texte**, faute de quoi les accrocher dans le système : Forme astrale améliorée, Astralnaute, Noble sacrifice, Déflexion harmonieuse, Expansion de l'esprit, Changement de paradigme, Invocation du Tarot, Invocation nécrotique précipitée.

## Maîtrises magiques (Arcanes Interdites p. 30-41)

Une maîtrise est une **qualité**, qui doit être **active** pour s'appliquer, comme toute qualité. Son niveau est l'**indice** de la qualité. Dans l'onglet Effets, on choisit la catégorie **Maîtrises magiques**, la cible (la maîtrise) et le type **Indice**.

- **Chasseur de mage** (p. 34) : un échange choisi à chaque sort de Combat. La case **Chasseur de mage** de la fenêtre du sort est décochée par défaut. Cochée, elle ajoute +1 au Drain par niveau, et la carte du sort affiche « Contresort adverse −2 × niveau », que le MJ applique : le système n'ajoute pas de lui-même les dés de défense par contresort au test de résistance au sort (la réserve de défense de la fiche se dépense à la main), il ne peut donc pas les retirer non plus.
- **Semeur de mort** (p. 40) : sur les sorts de Combat, VD +1 et Drain +1 par niveau. Les deux sont nommés dans le détail du Drain. Le +1 VD de la version adepte (Coup critique) reste à appliquer à la main. _Corrigé, en relecture (fix/lot-l3, pas encore dans l'alpha) : un adepte ou un adepte mystique qui a la maîtrise aura +1 VD sur ses armes de mêlée, au premier niveau seulement, inscrit dans la VD de l'arme._
- **Illusionniste** (p. 37) : un sort d'Illusion maintenu sans malus par niveau, si sa Puissance ne dépasse pas la Magie. Le champ **Type de sort d'Illusion** de la qualité (Physique ou Mana) limite la dispense à ce type ; laissé vide, il vaut pour les deux.
- **Maître manipulateur** (p. 38) : un sort de Manipulation mentale maintenu sans malus par niveau. **Arbitrage de DjamZ** : dès qu'un sort maintenu, quel qu'il soit, a une Puissance supérieure à la Magie, la maîtrise ne dispense plus aucun sort.
- **Garde du corps arcanique** (p. 36) : la réserve de défense contre les sorts est doublée. La limite « au plus un tiers pour soi » reste à appliquer à la main.
- **Archiviste** (p. 32) et **Spécialiste de la conjuration** (p. 40) : un bonus de Magie qui sert seulement à décider si le Drain est physique ou étourdissant. Pour l'Archiviste, le joueur ou la joueuse saisit comme indice le nombre de paires de connaissances magiques au rang 4 ou plus. Pour le Spécialiste, le +1 ne vaut que pour Invocation, Lien et Bannissement.
- **Restent en texte** : Électro-mage, Maître du lancement précipité, Gourou, et toutes les maîtrises qui relèvent du jugement du MJ.

## Arbitrages de DjamZ (2026-10-05)

- **Masque + Lancement structuré** : le Drain d'un sort peut descendre jusqu'à 1. Le supplément prime sur le plancher de 2 du Livre de base p. 284.
- **Adepte mystique en voie Adepte** : il a le −1 au Drain du Masque quand il lance un sort.
- **Maître manipulateur** : la maîtrise est perdue en entier dès qu'un sort maintenu dépasse la Magie.

## Contenu

Le système ne livre aucun compendium. Les mentors d'Arcanes Interdites et ceux des autres livres existent sous forme de données de test, et la conversion du Mégapack fera l'objet d'un chantier séparé.
