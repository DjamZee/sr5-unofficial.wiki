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
| `rollMatrixActionOn(acteur, action, {targetTokenId, targetUuid})` | Lancer une action matricielle du système contre un appareil précis ; `targetUuid` seul vise un appareil sans jeton sur la scène affichée ([A1](#viser-un-appareil-par-son-uuid-a1)). |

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

## API pour Matrice v1

Sept ajouts demandés par le module Matrice v1, **sans règle maison** : chacun applique le livre ou laisse un module décider à sa place. Sans module, rien ne change, sauf la défense des appareils asservis (A3), qui suit désormais le livre.

### Viser un appareil par son uuid (A1)

`rollMatrixActionOn(acteur, action, {targetUuid})`, **sans** `targetTokenId` : la cible est nommée par son uuid, où que soit son jeton (une autre scène) ou sans jeton du tout.

- l'uuid d'un **objet** (un appareil) : la cible est l'acteur qui le porte, et cet appareil ;
- l'uuid d'un **acteur** ou d'un **jeton** : la cible est cet acteur (son persona).

Les cibles de l'utilisateur sont relâchées, pour qu'aucun autre jeton ne soit lu à sa place ; les contrôles du test (marks, drone au sans fil coupé, mark Watchdog) lisent cette cible. Avec `targetTokenId`, rien ne change.

```js
const camera = await fromUuid("Actor.abc.Item.def")   // l'appareil de la caméra, sur la scène du site
await game.sr5.panCrown.rollMatrixActionOn(decker, "hackOnTheFly", { targetUuid: camera.uuid })
```

### Scène de serveur (A2)

Dans un serveur, il n'y a pas de distance _(Livre de base p. 236)_. Sur une scène qui porte `flags.sr5.matrixScene === true`, deux jetons sont à 0 m : la couronne ne cache plus rien à cause des 100 m, la Perception compte toutes les icônes silencieuses de la scène, et la fenêtre de jet laisse la tranche de bruit au choix, comme contre un serveur.

```js
await canvas.scene.setFlag("sr5", "matrixScene", true)
```

### Connexion directe, attaquant par attaquant (A3)

Le livre : un appareil asservi se défend avec le meilleur de ses indices et de ceux de son maître ; attaqué par **connexion directe**, avec ses seuls indices _(Livre de base p. 234)_. Le système applique cette règle aux objets asservis à un PAN et, depuis ce lot, aux acteurs « Appareil » asservis par **Asservi à** (caméra, porte → serveur), qui prennent la réserve de leur maître quand elle est au moins aussi grande. Avant, le maître ne protégeait aucun d'eux.

Le crochet `sr5.matrixDirectConnection(attaquant, appareil, verdict)` est appelé à la défense de l'esclave, chez le client qui la lance :

- `attaquant` : l'acteur qui attaque (ou `null`) ;
- `appareil` : l'appareil actif de l'esclave (son porteur dans `appareil.actor`), ou l'acteur s'il n'en a pas ;
- `verdict.direct` : le verdict du système, que l'abonné peut changer **dans les deux sens**. Par défaut : `false` pour un objet asservi à un PAN ; la case **Connexion directe** de la fiche (`isDirectlyConnected`) pour un acteur « Appareil ».

**Limite** : le système ne sait pas qu'un persona est entré dans un serveur ; la phrase du livre « dans un serveur qui a un WAN, vous êtes considéré comme directement connecté » n'est donc pas appliquée d'elle-même. C'est au module de la dire, par ce crochet.

```js
Hooks.on("sr5.matrixDirectConnection", (attaquant, appareil, verdict) => {
  // Règle maison du module : directe seulement depuis la zone qui commande l'appareil
  verdict.direct = zoneDe(attaquant) === zoneQuiCommande(appareil.actor ?? appareil)
})
```

### Compter une action (A4)

`await game.sr5.combat.spendAction(acteur, type, {value = 1, source = "matrixAction"})` compte une action du combattant comme le système compte les siennes : le réglage « actions manquantes » et la phase sont vérifiés d'abord, puis les compteurs de l'acteur et du combattant baissent et la table est prévenue.

- `type` : `"free"`, `"simple"` ou `"complex"` (une interruption a son coût en Initiative et reste au système) ;
- `source` : une clé de `CONFIG.SR5.actionSources`, nommée dans la notification ; `"matrixAction"` sinon ;
- rend `false` si le type ou la valeur ne conviennent pas, sans acteur, ou si le système refuse (plus d'action et réglage bloquant) ; `true` sinon, hors combat compris (rien n'est alors compté).

```js
if (await game.sr5.combat.spendAction(decker, "simple")) entrerDansLaZone(decker)
```

### Changer d'initiative

_(Après la djamz.12.)_ `await game.sr5.combat.switchInitiative(acteur, initiative)` fait passer l'acteur dans une autre initiative comme la case de sa fiche : `"physicalInit"`, `"astralInit"` ou `"matrixInit"`. Le coût du changement est compté en combat (action complexe vers ou depuis l'astral, action simple vers ou depuis la Matrice hors RA) et l'effet de l'initiative est posé. Rend `false` si l'initiative est inconnue ou absente de l'acteur, ou si le système refuse (`canSwitchToInitiative` : plus d'action et réglage bloquant, projection astrale interdite) ; `true` sinon. À préférer à l'import de `utilityActor.js` par son chemin, qui casse avec un `routePrefix`.

```js
if (await game.sr5.combat.switchInitiative(decker, "matrixInit")) entrerEnRV(decker)
```

### Le serveur d'une CI (A6)

Les CI sont des programmes du serveur _(Livre de base p. 247-248)_. Sur la fiche d'une CI, le MJ choisit son **Serveur** parmi les serveurs du monde : `system.matrix.hostUuid`, l'uuid de l'acteur serveur, vide sinon. La couronne de la CI trace son trait vers ce serveur (`graph.wan = {uuid, actorId, isHost: true}`), la CI gardant son propre mode. Le système ne recopie pas l'indice du serveur sur la CI.

```js
const serveur = await fromUuid(ice.system.matrix.hostUuid)
```

### Score de Surveillance gardé par le MJ (A7)

Le MJ tient le Score de Surveillance en secret ; le hacker le connaît par l'action **Vérifier son score de surveillance** ou le programme **Surveillance** _(Livre de base p. 233)_. La fiche suivait déjà le livre : elle ne montre le chiffre qu'au MJ, ou au propriétaire qui fait tourner Surveillance. Le réglage de monde **Score de Surveillance gardé par le MJ** (`sr5OverwatchGMOnly`, coché par défaut) fait de même pour la notification qui suit chaque hausse ; décoché, elle montre le chiffre comme avant.

```js
const garde = game.settings.get("sr5", "sr5OverwatchGMOnly")
```

### Couleur d'un trait (A8)

Dans `sr5.panCrownGraph`, l'abonné peut poser `color` sur un trait **existant** de `graph.links` (mêmes `from` et `to`) ou sur un trait qu'il ajoute : `"#rgb"`, `"#rrggbb"` ou un entier `0xrrggbb`. La couleur ne fait que peindre : le `kind` et la visibilité restent ceux du système, un trait hors ligne reste gris, une couleur invalide est ignorée.

```js
Hooks.on("sr5.panCrownGraph", (graph, token, actor) => {
  const trait = graph.links.find(l => l.to === uuidDeLaCamera)
  if (trait) trait.color = "#ff8800"   // la couleur de sa zone
})
```

## Mesuré en jeu

Avec un module d'essai sur une instance de test : un nœud et un trait ajoutés et dessinés, une icône de catégorie neuve, une entrée de menu cliquée, un appareil masqué à la vue d'un joueur ou d'une joueuse et toujours visible du MJ, les dévoilements tentés par l'abonné sans effet, l'ouverture et la fermeture notifiées, et un abonné qui lève une erreur à chaque appel sans que la couronne en souffre.

API pour Matrice v1, avec des abonnés posés en console sur une instance de test, un compte MJ et un compte joueuse : un decker sur la scène du serveur vise par uuid une caméra posée sur la scène du site (Fureter refusé faute de marks, Perception lancée avec la caméra et son appareil sur la carte) ; une porte à 150 m invisible (`outOfRange`), puis vue à 0 m une fois la scène marquée ; une action simple comptée sur l'acteur et le combattant, une interruption refusée ; une CI reliée à son serveur, son trait recoloré en orange, `kind` inchangé ; défense d'une caméra d'indice 2 asservie à un serveur d'indice 5 : 5 dés, 4 en connexion directe (case de la fiche ou crochet pour ce decker), 5 quand le crochet ne vise qu'un autre attaquant, 4 sans maître ; Score de Surveillance monté chez la joueuse sans chiffre, puis « Score de surveillance actuel : 3 » une fois le réglage décoché.
