# Boutique et fourgue

Acheter et revendre du matériel, avec les règles du Livre de base (p. 420-421) appliquées par le système. Tout se passe dans la **fenêtre de la boutique**. _(Après la djamz.10 : avant, la boutique vivait dans le [navigateur de compendiums](Navigateur-de-compendiums), qui sert désormais à consulter.)_

---

## La fenêtre de la boutique _(après la djamz.10)_

### L'ouvrir

- **Barre latérale droite** : l'icône chariot 🛒, juste au-dessus de Paramètres.
- **Fiche du personnage** : bouton **Boutique** dans le bloc Finances de l'onglet Équipement. La fenêtre s'ouvre avec ce personnage déjà choisi comme acheteur.
- **Navigateur de compendiums** : bouton **Ouvrir la boutique**.

La première ouverture de la séance lit les rayons (« Lecture des rayons… x / y ») : quelques secondes avec le Mégapack, puis la boutique répond tout de suite. Les prix affichés sont calculés par le système exactement comme à la caisse (indice, accessoires, quantité d'une boîte de munitions, véhicule…). **Relire les compendiums** (🔄) relit les rayons après une modification.

La fenêtre suit le réglage **Style** de chaque joueur : fond gris neutre, accent **rouge** en SR5, **violet** en SR6. Elle se redimensionne.

### Trois colonnes

| Colonne | Contenu |
|---|---|
| **Rayons** (gauche) | Tout, Armes (dépliable : armes à distance, de mêlée, grenades, accessoires), Munitions, Armures, Cyberware, Bioware, Autres augmentations, Électronique et programmes, Matériel, Drones et véhicules, Drogues et toxines, Magie (foci), Identités et licences, Contenants. Le nombre d'objets à côté de chaque rayon. |
| **Les objets** (centre) | Une ligne par objet : nom entier, résumé (dégâts, PA, Essence d'un implant…), **Disponibilité** avec sa lettre, **pastille**, **délai**, **gamme** des implants, **prix**, puis quantité, 🎲 tester la Disponibilité et ＋🛒 ajouter au panier. Un clic sur la ligne ouvre la fiche de l'objet ; on peut aussi la glisser sur une fiche. |
| **La caisse** (droite) | L'acheteur et son **solde**, **qui cherche** (soi-même ou un contact) avec le **surcoût** et la réserve ou la limite imposées, le **panier**, puis **Tester la Disponibilité du panier**, **Payer**, **Revendre du matériel**. Pour le MJ, les cases **Mode création** et **Équiper**. |

Le **solde** est celui des comptes : total des gains moins total des dépenses. Un joueur ne voit que les personnages dont il est **propriétaire**. Le MJ a d'office son personnage assigné, sinon l'acteur du jeton qu'il contrôle.

### Lire une ligne

- **Disponibilité** : `5R` en ambre = restreint, `11P` sur pastille rouge = prohibé, un nombre seul = légal ; un tiret pour un bien courant, qui s'achète sans test _(p. 419-420)_.
- **La pastille** compare la réserve de celui qui cherche (surcoût compris) à la Disponibilité : **verte** si la réserve la dépasse de 2 dés ou plus, **orange** à un dé près, **rouge** en dessous. C'est un **repère, pas une probabilité** ; « 15 dés contre 11 » s'affiche à côté.
- **Délai** : celui de la table de recherche pour le prix de la ligne _(p. 420)_, avant le jet ; « immédiat » pour un bien courant.
- **Prix** en rouge : plus cher que ce qu'il reste une fois le panier payé.

### Rechercher et filtrer

- **Recherche** par le nom, sans tenir compte des accents ni des majuscules.
- **Prix max** et **Dispo max**.
- **Légalité** : trois puces **Légal**, **Restreint (R)**, **Prohibé (P)**, toutes allumées au départ ; on éteint ce qu'on ne veut pas voir.
- **Seulement ce que je peux acheter** : ce que couvre le solde **moins le panier déjà rempli**, et, en mode création, ce que la limite autorise.

Les objets à 0 ¥ (gabarits, notes, armes de créature) ne sont pas en rayon ; le mode Équiper peut toujours les poser.

### Le panier

Il garde une ligne par objet et par gamme (des yeux alphaware et des yeux standard font deux lignes). Sous le total : ce qui reste après l'achat, le **délai le plus long** et l'**Essence** totale des implants. Une ligne qui ne passera pas à la caisse — au-delà de la limite de création, ou dans une gamme qui n'est plus proposée — est **barrée en rouge** ; le survol dit pourquoi.

### Le mode création et ses limites _(après la djamz.10)_

La case **Mode création** (MJ seul, pour toute la table) ajoute sans débiter ni tester. Elle applique aussi les limites d'équipement de la création, au **niveau de jeu** choisi dans les [réglages du monde](Reglages-du-systeme#boutique-et-revente-monde) :

| Niveau | Disponibilité max | Indice max | Source |
|---|---|---|---|
| Niveau rue | 10 | 4 | SR5 p. 66 |
| **Runner expérimenté** (défaut) | **12** | **6** | SR5 p. 420 (et p. 64) |
| Runner d'élite | 15 | 6 | SR5 p. 66 |
| Libre | au choix | au choix | votre table ; **0 = pas de limite** |

L'indice compté est l'**indice ou l'Indice d'appareil**, le plus haut des deux _(p. 420)_. Une ligne au-delà est grisée, avec la page citée, et **la caisse la refuse** aussi. Le MJ passe outre avec **Équiper**. En création, seules les gammes occasion, standard et alphaware sont proposées.

---

## Ce que la boutique vend _(après la djamz.10)_

- **Les compendiums vendus** : le MJ les choisit dans _Paramètres › Shadowrun 5 › Configurer la boutique_. Les autres restent consultables dans le navigateur de compendiums.
- **Les marchandises seulement** : armes, armures, implants, équipement, munitions, drogues, focus, programmes, appareils, véhicules et leurs modifications, stockages, SIN et licences. Qualités, sorts, pouvoirs, arts martiaux, types d'esprit et autres ne sont jamais vendus.
- **Interdit à la vente / prototype** : dans le menu ⋮ de la fiche d'un objet, le MJ peut le retirer de la vente (le compendium doit être déverrouillé). Les joueurs ne le voient plus, ni dans la boutique ni dans le navigateur, et il n'entre dans aucun de leurs comptes ; le MJ le voit, marqué, sans bouton d'achat, et peut toujours le poser en mode Équiper.

## Qui peut acheter

Le MJ choisit dans le même menu :

| Choix | Acheteurs |
|---|---|
| Les personnages joueurs (défaut) | Tous les personnages de type PJ |
| Le dossier | Les acteurs du **dossier des personnages joueurs**, sous-dossiers compris |
| La case « Peut acheter » | Les acteurs où le MJ l'a cochée (menu ⋮ de la fiche d'acteur : PNJ, créature, drone…) |
| Le dossier ou la case | L'un ou l'autre |

Dans tous les cas, **un joueur ne voit que les acteurs dont il est propriétaire**. La règle est revérifiée au moment de payer : une carte de Disponibilité encaissée plus tard pour un acteur sorti des acheteurs est refusée.

## Le mode Équiper (MJ)

Case **Équiper** de la caisse : la liste des destinataires devient **tous les acteurs du monde**. La pose est **gratuite et sans transaction**, sans test ; prototypes et toutes les gammes sont permis. Un message, visible du MJ seul, garde la trace de la pose.

## Les gammes d'implants (SR5 p. 454)

Sur chaque ligne de cyberware ou de bioware, un sélecteur de gamme. Le prix, la Disponibilité (avec sa lettre **R** ou **P**) et l'Essence affichés suivent la gamme choisie, et l'implant posé la porte : sa fiche calcule le reste.

| Gamme | Essence | Disponibilité | Prix | Source |
|---|---|---|---|---|
| Occasion | ×1,25 | −4 | ×0,75 | SR5 p. 454 |
| Standard | ×1 | — | ×1 | SR5 p. 454 |
| Alphaware | ×0,8 | +2 | ×1,2 | SR5 p. 454 |
| Betaware | ×0,7 | +4 | ×1,5 | SR5 p. 454 |
| Deltaware | ×0,5 | +8 | ×2,5 | SR5 p. 454 |
| Gamma _(option)_ | ×0,4 | +12 | ×5 | Chrome Flesh p. 74 |
| GreyWare _(option, cyberware seul)_ | ×0,75 | — | ×1,3 | Better Than Bad p. 142 |

- **Mode création** : seulement occasion, standard et alphaware (p. 454), plus la GreyWare si l'option est cochée (le livre l'autorise). **Jamais de gamma** (arbitrage de DjamZ).
- **Indices d'appareil** : le livre ne les donne pas pour les deux options. Gamma vaut **6**, GreyWare **2** (arbitrage de DjamZ). L'absence de sans-fil de la GreyWare n'est pas automatisée.

### La GreyWare sur un Éveillé (BTB p. 142)

« En plus de la perte de Magie due à la réduction d'Essence, les personnages Éveillés perdent un point de Magie supplémentaire ainsi qu'une réduction d'un point de leur maximum de Magie, par implant GreyWare installé. »

- Avant l'achat (ou la pose en mode Équiper), une **confirmation** rappelle la pénalité ; on peut annuler.
- **−1 Magie par implant GreyWare** est appliqué **automatiquement**, en plus de la perte due à l'Essence (ligne « GreyWare (BTB p. 142) » dans le détail de la Magie). Retirer l'implant rend le point. Cela vaut aussi pour un implant passé en GreyWare à la main sur la fiche.
- **Le maximum de Magie n'est pas suivi par le système** : ce −1-là est à **reporter à la main**.

---

## Acheter

1. Ouvrez la boutique et vérifiez l'acheteur.
2. Trouvez l'objet (rayon, recherche, filtres), choisissez la gamme d'un implant, ajoutez-le au panier.
3. Réglez le surcoût et, s'il y a lieu, le contact.
4. Testez la Disponibilité, puis **Payer**.

Chaque ligne du panier fait **son propre test de Disponibilité** — ce sont des recherches distinctes.

### Le test de Disponibilité (SR5 p. 420)

Test opposé **Négociation + Charisme [Sociale]** contre l'indice de Disponibilité de l'objet.

- **Réussite** : les succès nets divisent le délai de la table de recherche.
- **Égalité** : l'objet est trouvé, mais il faut deux fois plus de temps.
- **Échec** : il faut attendre deux fois le délai avant de réessayer.

Le **délai** se lit sur le **prix de base** de l'objet, pas sur le prix gonflé par le surcoût (décision du meneur). _(depuis la djamz.9)_

### Le surcoût

La réserve d'achat et celles du fourgue sont **celles de la fiche** (compétence, attribut, modificateurs). Une réserve de **0 dé** ne lance aucun test : la carte dit « Test impossible : aucun dé », et le marchandage n'a pas lieu. Une réserve négative s'affiche sur la carte comme **réserve brute**. Une complication demande **plus de la moitié** des dés sur 1 : la moitié pile n'en est pas une _(p. 47)_. Dans le dialogue, une limite laissée vide est la limite calculée, et une réserve imposée à 0 est bien un 0.

Payer plus, c'est chercher mieux : chaque tranche de **25 %** du prix ajoutée donne **un dé** au test, jusqu'à **+12 dés** (soit quatre fois le prix). Ces deux chiffres sont des [réglages du monde](Reglages-du-systeme#boutique-et-revente-monde).

### Passer par un contact

Un contact peut mener la recherche à votre place : c'est sa Connexion et son Charisme qui font le test. Si le **type** du contact contient l'un des mots-clés marchands du réglage (fixer, receleur, fourgue, armurier, talismancien…), il bénéficie en plus de la spécialisation **Marchandage**, soit +2 dés.

Le type d'un contact étant du texte libre, cette liste de mots-clés est modifiable dans les réglages — accents facultatifs.

### Ce que l'achat enregistre

Un achat crée **deux documents** : l'objet, et une **transaction** de type dépense. Le paiement sort des **comptes** du personnage, pas du liquide qu'il porte sur lui ([Argent et créditubes](Argent-et-creditubes)). Le solde du personnage est toujours la somme de ses transactions ; le système n'écrit jamais directement dans le total de nuyens. Vous pouvez donc relire l'historique des dépenses dans l'onglet Équipement, et corriger une ligne sans casser le compte.

Les objets qui portent une quantité (munitions, drogues, équipement, armes) sont achetés **en pile**, pas un par un.

---

## Revendre (fourguer)

Bouton **Revendre du matériel** de la caisse. La fenêtre liste tout ce que le personnage possède **qui a un prix** — les transactions, contacts et autres lignes sans prix n'y figurent pas.

Deux façons de se débarrasser d'un objet.

### Par un contact — immédiat

Le contact prend la marchandise sur-le-champ, pour **5 % du prix listé multiplié par son indice de Loyauté**. Pas de test, pas de question, moins d'argent. Un contact de Loyauté 3 paie donc 15 % du prix.

La vente arrive dans le chat sous forme de carte. Son bouton **Encaisser la vente** retire l'objet de la fiche et verse le prix, **une seule fois** : le fourgue paie ce qu'il prend, et seulement ça _(SR5 p. 421)_.

- Un double clic, ou le joueur et le MJ qui cliquent en même temps, ne paient pas deux fois.
- Si l'objet a quitté la fiche depuis que la carte a été postée (donné, détruit, vendu ailleurs), rien n'est payé : la carte affiche « Rien de vendu : l'objet n'était plus là. » Une pile dont il reste moins que la quantité vendue n'est ni retirée ni payée.
- L'encaissement passe toujours par le **MJ connecté** : un joueur peut donc encaisser une vente que le MJ a postée depuis sa fiche. Sans MJ connecté, un joueur n'encaisse que les ventes qu'il a postées lui-même ; pour les autres, le système le prévient qu'il faut un MJ.

> **Depuis la djamz.8.** Avant cela, la carte payait son total quoi qu'il soit advenu de l'objet, et un double clic payait deux fois.

### Par soi-même — deux tests

1. **Trouver un acheteur** : test étendu **Étiquette + Charisme [Sociale]**, seuil **10**, l'intervalle venant de la table des délais de recherche.
2. **Négocier le prix** : test opposé **Négociation + Charisme [Sociale]** contre l'acheteur. On part de **25 %** du prix listé, **+5 %** par succès net du personnage, **−5 %** par succès net de l'acheteur.

> La réserve de dés de l'acheteur n'est donnée nulle part dans le livre. Le système la fixe à **6** par défaut, et c'est un réglage : à votre table d'en décider.

### Le prix de référence

Le système revend sur le **prix listé**, pas sur ce que l'objet a coûté. Deux conséquences voulues :

- une **pile** est ramenée au prix unitaire avant calcul ;
- pour le cyberware et le bioware, « le prix listé est toujours celui de la gamme standard » (SR5 p. 421). Un implant alphaware n'est donc pas fourgué sur son prix d'achat, mais sur celui du modèle standard.

---

## Ajuster les règles à votre table

Tous les chiffres de cette page — surcoût par dé, plafond de dés, part du fourgue, pas de négociation, seuil de recherche, part du contact, réserve de l'acheteur, mots-clés marchands — sont des réglages de monde. Les valeurs par défaut sont celles du livre.

Voir [Réglages du système](Reglages-du-systeme#boutique-et-revente-monde).
