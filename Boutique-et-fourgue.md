# Boutique et fourgue

Acheter et revendre du matériel, avec les règles du Livre de base (p. 420-421) appliquées par le système. Tout se passe dans le [navigateur de compendiums](Navigateur-de-compendiums).

---

## La barre d'achat

Quand le navigateur est ouvert, une barre en haut réunit tout ce qui concerne l'argent.

| Élément | Rôle |
|---|---|
| **Acheteur** | Le personnage qui paie. Un joueur ne voit que ses personnages, le MJ voit toute la table. |
| **Solde** | Les nuyens réellement disponibles : total des gains moins le total des dépenses. |
| **Contact** | Le contact qui fait la recherche, s'il y en a un. |
| **Réserve** / **Limite** | Pour forcer les valeurs du test, quand la situation les impose. |
| **Surcoût** | Combien on accepte de payer en plus (voir plus bas). |
| 💰 **Revendre** | Ouvre la fenêtre de revente. |
| **Mode création** | Ajoute sans débiter ni tester. |

---

## Acheter

1. Sélectionnez l'acheteur.
2. Trouvez l'objet, ajoutez-le au panier.
3. Réglez le surcoût et, s'il y a lieu, le contact.
4. Validez.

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

Bouton 💰 de la barre d'achat. La fenêtre liste tout ce que le personnage possède **qui a un prix** — les transactions, contacts et autres lignes sans prix n'y figurent pas.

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
