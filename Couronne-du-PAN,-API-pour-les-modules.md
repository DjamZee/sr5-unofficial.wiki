# Couronne du PAN, API pour les modules

Cette page s'adresse aux auteurs et autrices de modules. Elle décrit comment un module ajoute des icônes, des traits et des entrées de menu à la [couronne du PAN](Couronne-du-PAN) **sans toucher au système**. C'est par là que passera le module Matrice v1 (zones d'un serveur, CI, spiders).

Sans module, aucun hook n'a d'abonné et la couronne suit le livre.

## Les règles de sûreté

- **Un abonné travaille sur une copie.** Il peut **ajouter** des nœuds et des traits ; ce qu'il retire ou modifie des nœuds du système est ignoré.
- **Il peut seulement masquer**, et seulement aux joueurs et aux joueuses. Ce que la visibilité du système cache (_Livre de base p. 236-238_, réglage « Le MJ décide ») reste caché, quoi que dise l'abonné. **Le MJ voit tout** ; ce qu'un module masque aux joueurs apparaît chez lui dans le contour jaune.
- **Dans le menu radial**, il peut ajouter des entrées et griser une entrée du système, jamais activer une entrée que le système grise.
- **Une erreur d'un abonné est ignorée** : elle s'inscrit dans la console, les autres abonnés passent, et la couronne se dessine comme le système la construit.

## L'objet `game.sr5.panCrown`

| Appel | Ce qu'il fait |
|---|---|
| `getGraph(jeton ou acteur, {viewer})` | Le graphe de la couronne (nœuds, traits), avec ce que voit l'observateur. Lecture seule. |
| `open(jeton)`, `close(jeton)`, `toggle(jeton)`, `isOpen(jeton)` | Ouvrir, fermer, savoir si c'est ouvert. |
| `refresh(jeton?)` | Redessiner une couronne, ou toutes les couronnes ouvertes. À appeler quand l'état du module change. |
| `registerIcon(catégorie, chemin)` | Une icône générique : une catégorie neuve (lettres, chiffres, `-`, `_`), ou une image à la place de celle du système. Rend `false` si la clé ou le chemin ne conviennent pas. |
| `rollMatrixActionOn(acteur, action, {targetTokenId, targetUuid})` | Lancer une action matricielle du système contre un appareil précis. |

## Les hooks

Tous sont appelés par `Hooks.callAll` : chaque abonné a son tour.

| Hook | Arguments | Ce que l'abonné en fait |
|---|---|---|
| `sr5.panCrownGraph` | `(graph, token, actor)` | Ajoute des nœuds à `graph.nodes` et des traits à `graph.links`. |
| `sr5.panCrownVisibility` | `(node, viewer, verdict)` | Met `verdict.visible = false` (et une `verdict.reason` à lui) pour masquer. Appelé seulement pour ce que le système montre, et jamais pour le MJ. |
| `sr5.panCrownActions` | `(node, viewer, actions)` | Ajoute des entrées `{key, label, tooltip, enabled, onClick}` ; met `enabled = false` (et un `tooltip`) sur une entrée du système pour la griser. |
| `sr5.panCrownRendered` | `(token, decor, graph)` | Dessin libre dans `decor`, un conteneur PIXI sous les traits, vidé à chaque redessin et agrandi avec la couronne quand elle se déploie. |
| `sr5.panCrownClosed` | `(token)` | Prévenu qu'une couronne se ferme. |

`viewer` vaut `{actor, token, isGM, ids}`. Les clés des entrées du système : l'action matricielle (`hackOnTheFly`, `bruteForce`…), `mode-active`, `mode-silent`, `mode-offline`, `pan-slave`, `pan-free`, `reveal`. `onClick` reçoit `{token, node, viewer, graph}`.

## Un nœud ajouté

Champs utiles : `uuid` (obligatoire, unique : un nœud qui reprend l'uuid d'un nœud du système est ignoré), `name`, `icon` (une catégorie, éventuellement la vôtre), `customIcon` (un chemin), `mode` (`active`, `silent`, `offline`), `holderIds` (l'acteur ou le jeton qui le porte, pour la distance), `ownerIds` (par défaut `holderIds`), `marks`, `revealed`.

- Un nœud ajouté suit **les mêmes règles de visibilité** que les autres : son propriétaire le voit, un appareil actif à moins de 100 m de son porteur est vu, etc.
- **Il n'est dessiné que s'il est relié** au jeton (`from: "owner"`) ou au maître du PAN (`from: graph.master`) ; relié aux deux, il est dessiné une fois, comme esclave du maître.
- Un trait entre deux nœuds déjà dessinés (`{from, to, kind}`) s'ajoute aussi.
- Son menu ne propose pas les actions matricielles du système, sauf si le nœud porte `systemActions: true`.

## Exemple

```js
Hooks.once("ready", () => {
  game.sr5.panCrown.registerIcon("matrice-zone", "modules/mon-module/icons/zone.webp")
})

Hooks.on("sr5.panCrownGraph", (graph, token, actor) => {
  if (!graph.master || actor.type !== "actorDevice") return
  const uuid = `mon-module.hall.${actor.id}`
  graph.nodes.push({ uuid, name: "Hall", icon: "matrice-zone", holderIds: [actor.id] })
  graph.links.push({ from: graph.master, to: uuid, kind: "zone" })
})

Hooks.on("sr5.panCrownActions", (node, viewer, actions) => {
  if (!node.uuid.startsWith("mon-module.hall.")) return
  actions.push({
    key: "mon-module-entrer", label: "Entrer dans le hall",
    onClick: ({ node }) => ui.notifications.info(`Entrée dans ${node.name}`)
  })
})
```

## Mesuré en jeu

Avec un module d'essai sur une instance de test : un nœud et un trait ajoutés et dessinés, une icône de catégorie neuve, une entrée de menu cliquée, un appareil masqué à la vue d'un joueur ou d'une joueuse et toujours visible du MJ, les dévoilements tentés par l'abonné sans effet, l'ouverture et la fermeture notifiées, et un abonné qui lève une erreur à chaque appel sans que la couronne en souffre.
