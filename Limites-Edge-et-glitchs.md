# Limites, Edge et glitchs

Trois mécaniques encadrent chaque jet : la **limite** plafonne la réussite, l'**Edge** la débride, le **glitch** la fait déraper.

---

## Les limites

Une limite est le nombre maximum de succès qu'un jet peut retenir. Lancez 14 dés avec une limite de 5, faites 7 succès : vous n'en gardez que 5.

Le système applique la limite automatiquement, et la carte de chat affiche les deux chiffres — succès retenus et succès réellement obtenus — pour que vous voyiez ce que la limite vous a coûté.

### D'où vient la limite ?

| Type de test | Limite |
|---|---|
| Tests physiques, mentaux, sociaux | Les limites dérivées du personnage, onglet **Dérivés** |
| Attaque à distance | La **précision** de l'arme |
| Sort, invocation, préparation | La **Force** choisie |
| Magie avec réactifs | Le nombre de **réactifs dépensés** |
| Forme complexe, compilation de sprite | Le **niveau** choisi |
| Action matricielle | L'**attribut matriciel** concerné |

Quand plusieurs s'appliquent, le système retient celle que la règle impose : les réactifs remplacent la Force, le niveau remplace le reste.

### Les tests sans limite

Certains tests n'en ont pas : résistance aux dégâts, Drain, Dissipation. Le système ne leur en applique aucune.

---

## L'Edge

L'Edge est la ressource qui permet de sortir du cadre. Son moniteur est en bas de la fiche.

### Repousser les limites

Le bouton **Repousser les limites** du dialogue de jet dépense un point d'Edge et change deux choses :

- les dés **explosent** : chaque 6 est relancé, et peut à nouveau faire 6 ;
- la **limite est ignorée**.

C'est la dépense la plus courante. Le système décrémente l'Edge et le signale sur la carte de chat.

> Le bouton n'apparaît que si le personnage a de l'Edge disponible et que le test l'autorise.

### Les autres usages

Les usages d'Edge qui ne modifient pas un jet en cours — agir en premier, encaisser, refuser la mort — se gèrent à la main : décochez un point sur le moniteur d'Edge et appliquez la règle.

---

## Les glitchs

Un **1** sur un dé est un glitch potentiel. Le système les compte pour vous.

| Condition | Résultat |
|---|---|
| Plus de la moitié des dés font 1, **et** au moins un succès | **Glitch** — la carte dit « Complication » : l'action peut réussir, mais quelque chose tourne mal |
| Plus de la moitié des dés font 1, **et** aucun succès | **Glitch critique** — la carte dit « Échec critique » : échec et conséquence sérieuse |

_(Livre de base, p. 47)_ — « plus de la moitié » : avec 4 dés, deux 1 ne suffisent pas, il en faut trois.

La carte de chat le signale visuellement, et met en évidence les dés fautifs.

Le système **ne décide pas** de la conséquence, sauf dans les rares cas où le livre la chiffre (premiers soins et guérison, plus bas) : c'est au MJ de l'inventer. Il se contente de dire qu'il y a glitch, et de quel type.

> ⚠️ **À partir de la djamz.8.** Jusque-là, l'**échec critique n'était jamais détecté** : plus de la moitié de 1 sans aucun succès s'affichait comme une simple complication. Seul ce cas change ; les succès et les autres jets restent les mêmes.

### Après le jet

Les relances qui suivent le jet tiennent compte du glitch :

- **Repousser les limites** après coup relit le glitch sur **tous** les dés lancés, ceux du premier jet comme ceux ajoutés par l'Edge _(p. 47 et 58)_. Si les nouveaux dés apportent un succès, l'échec critique redevient une complication — ou disparaît si les 1 ne sont plus majoritaires.
- **Seconde chance** ne change rien au glitch : un échec critique reste un échec critique, même si la relance apporte des succès _(p. 58)_.
- Dans un **test étendu**, chaque jet a son propre glitch, et un échec critique **met fin au test** : le bouton « Nouveau jet » disparaît _(p. 51)_.
- **Premiers soins et guérison** : un échec critique inflige 1D3 cases, tirées **une seule fois** — relancer par l'Edge ne les retire pas à nouveau. Un échec critique de guérison ne soigne rien, et l'intervalle de guérison n'est doublé qu'une fois _(p. 207-208)_.

> **Limites connues**, en test étendu de guérison : si Repousser les limites efface un échec critique, le test reste clos (pas de « Nouveau jet ») ; et le doublement d'intervalle dû à une complication se perd au jet suivant _(p. 208)_. Gérez ces deux cas à la main.

> Attention au piège classique : un glitch se calcule sur la **réserve réellement lancée**. Plus vous ajoutez de dés, plus il faut de 1 pour glitcher ; plus la réserve est faible, plus le risque est grand. C'est la raison pour laquelle les petites réserves sont dangereuses dans Shadowrun.

---

## Voir aussi

- [Anatomie d'un jet](Anatomie-d-un-jet)
- [Modificateurs et dialogue de jet](Modificateurs-de-jet)
- [Moniteurs de condition et guérison](Moniteurs-de-condition)
