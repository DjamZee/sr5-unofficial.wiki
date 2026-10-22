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
| `rollMatrixActionOn(acteur, action, {targetTokenId, targetUuid, offered})` | Lancer une action matricielle du système contre un appareil précis ; `targetUuid` seul vise un appareil sans jeton sur la scène affichée ([A1](#viser-un-appareil-par-son-uuid-a1)). _(Depuis la djamz.13.)_ `offered: true` lance une **action offerte** par un module (l'action enchaînée du module Matrice) : aucune action n'est comptée, le titre du jet le dit ; tous les autres contrôles du test restent. |

## Les hooks

Tous sont appelés par `Hooks.callAll` : chaque abonné a son tour.

| Hook | Arguments | Ce que l'abonné en fait |
|---|---|---|
| `sr5.panCrownGraph` | `(graph, token, actor)` | Ajoute des nœuds à `graph.nodes` et des traits à `graph.links`. |
| `sr5.panCrownVisibility` | `(node, viewer, verdict, crown)` | Met `verdict.visible = false` (et une `verdict.reason` à lui) pour masquer. Appelé seulement pour ce que le système montre, et jamais pour le MJ. _(Depuis la djamz.13.)_ `crown` vaut `{token, actor}` : le jeton de la couronne (`null` sans jeton) et son acteur, les mêmes que reçoit `sr5.panCrownGraph` ; un abonné à trois arguments n'y voit rien de changé. |
| `sr5.panCrownActions` | `(node, viewer, actions)` | Ajoute des entrées `{key, label, tooltip, enabled, onClick}` ; met `enabled = false` (et un `tooltip`) sur une entrée du système pour la griser. _(Depuis la djamz.13.)_ `extraReason` (un texte) sur une entrée grisée, par le système (marks manquantes) ou par l'abonné, s'affiche à la suite de sa raison, après un tiret : la raison du système reste. Ignoré sur une entrée active. |
| `sr5.panCrownRendered` | `(token, decor, graph)` | Dessin libre dans `decor`, un conteneur PIXI sous les traits, vidé à chaque redessin et agrandi avec la couronne quand elle se déploie. |
| `sr5.panCrownClosed` | `(token)` | Prévenu qu'une couronne se ferme. |
| `sr5.matrixActionResolved` | `({actor, key, target, …})` | Prévenu qu'une action matricielle est résolue, en lecture seule ([A5](#après-une-action-matricielle-a5)). |
| `sr5.matrixAdministrator` | `(verdict)` | _(Depuis la djamz.13.)_ `verdict` vaut `{actor, target, host, administrator: null}`. Demandé avant une action de propriétaire sur un serveur, ses CI ou ses appareils asservis : mettre `administrator = true` pour un spider du serveur _(Kill Code p. 51)_, `false` pour dire qu'il n'en est pas un ; laissé à `null`, le système ne sait pas et laisse le MJ arbitrer. Voir [Actions de propriétaire](Matrice-IA-et-appareils#actions-de-propriétaire). |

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

_(Depuis la djamz.13.)_ `await game.sr5.combat.switchInitiative(acteur, initiative)` fait passer l'acteur dans une autre initiative comme la case de sa fiche : `"physicalInit"`, `"astralInit"` ou `"matrixInit"`. Le coût du changement est compté en combat (action complexe vers ou depuis l'astral, action simple vers ou depuis la Matrice hors RA) et l'effet de l'initiative est posé. Rend `false` si l'initiative est inconnue ou absente de l'acteur, ou si le système refuse (`canSwitchToInitiative` : plus d'action et réglage bloquant, projection astrale interdite) ; `true` sinon. À préférer à l'import de `utilityActor.js` par son chemin, qui casse avec un `routePrefix`.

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

### Poser des marks (A11)

_(Depuis la djamz.13.)_ `await game.sr5.matrix.placeMarks(attaquant, cible, nombre, {source, watchdog})` pose des marks de l'attaquant sur la cible par le chemin du système : les marks de l'appareil (ou du persona d'une IA hors de tout appareil), la trace sur le deck de l'attaquant, le maître du PAN d'un appareil asservi, les jetons d'un serveur. **Trois marks au plus** _(Livre de base p. 237)_ : un nombre plus grand est ramené à 3, et des marks déjà posées s'ajoutent sans dépasser 3.

- `attaquant` : un acteur, un jeton, ou l'uuid de l'un d'eux ;
- `cible` : un acteur ou un jeton (son appareil actif), un objet (un appareil, un fichier), ou l'uuid de l'un d'eux ;
- `source` : la raison, nommée dans la notification (`"convergence"`) ; `watchdog` : les marks viennent d'une action Watchdog _(Kill Code p. 45)_ ;
- rend `false` si rien n'est posé (pas d'attaquant, une cible qui ne porte pas de marks, un nombre qui n'est pas un entier de 1 ou plus, aucun MJ connecté) ; `true` une fois posées ; `"relayed"` chez un joueur ou une joueuse.

**Chez un joueur ou une joueuse**, la demande passe au MJ actif, qui écrit. Sur une cible que l'expéditeur possède, aussitôt ; sur une autre, le MJ voit « … demande, par un module : … Aucune carte ne l'appuie. Appliquer ? » et décide, puisque aucune carte de jet ne justifie la pose.

```js
// À la convergence dans un serveur, le serveur pose 3 marks sur le persona (Livre de base p. 249)
await game.sr5.matrix.placeMarks(serveur, decker, 3, { source: "convergence" })
```

### La convergence (A12)

_(Depuis la djamz.13.)_ `await game.sr5.matrix.converge(persona, {host})` applique la convergence quand le module décide que le Score de Surveillance l'atteint. Le système ne l'applique jamais de lui-même. _(Depuis la djamz.17.)_ Sans le module Matrice, il envoie au MJ, au passage du seuil, une carte privée avec le bouton « Appliquer la convergence », qui appelle cette fonction ; avec le module Matrice actif, il se tait et laisse le module l'annoncer.

`game.sr5.matrix.convergenceThreshold(persona)` _(depuis la djamz.17)_ rend le seuil de ce persona : le réglage de monde « Seuil de la convergence » (40 au livre, _Livre de base p. 233_), moins 10 avec la qualité Recherché par DIEU (_Data Trails p. 53_), jamais sous 1.

- **Sur la grille** _(Livre de base p. 233)_ : une carte du MJ « Convergence de la grille » porte le bouton **Encaisser les dommages matriciels (12)**, que le joueur ou la joueuse lance comme toute résistance (VD 12, Indice d'appareil + Firewall) ; puis le persona reboote de force (marks posées et reçues effacées, Score de Surveillance remis à 0, **choc d'éjection** en RV hot sim ou RV cold sim). Si les dommages grillent le deck, il n'y a **pas de second choc d'éjection** : le personnage n'est éjecté qu'une fois. Le MJ reçoit en aparté le rappel de la position physique signalée au propriétaire de la grille, sauf si le programme **Discrétion** tourne _(p. 247)_ ; pour un sprite, qu'il disparaît _(p. 256)_.
- **Dans un serveur** (`host` : l'acteur, le jeton ou l'uuid du serveur) _(Livre de base p. 249)_ : ni dommages ni reboot ni éjection. Le serveur pose 3 marks sur le persona (par `placeMarks`) et le MJ est alerté qu'il déploie ses CI. Le Score de Surveillance n'est pas remis à 0 : s'il quitte le serveur, le module appelle `converge` sans `host`. Un persona **sans appareil actif** (appareil éteint, persona hors ligne) ne peut porter aucune mark : `placeMarks` n'en pose pas, et l'aparté du MJ le dit (aucune mark posée, à tenir à la main) au lieu d'annoncer les 3 marks. Un sprite a son propre appareil actif et reçoit les marks. Mesuré en jeu avec un compte MJ : un sprite dans un serveur reçoit 3 marks et le message d'origine ; le même sprite, appareil éteint, n'en reçoit aucune et le nouveau message le dit. _(Depuis la djamz.13.)_
- Rend `false` sans persona, avec un serveur introuvable, ou sans MJ connecté ; `true` une fois faite ; `"relayed"` chez un joueur ou une joueuse, avec la même règle que pour les marks (le MJ confirme pour un persona que l'expéditeur ne possède pas).

```js
if (decker.system.matrix.overwatchScore >= game.sr5.matrix.convergenceThreshold(decker)) await game.sr5.matrix.converge(decker, { host: serveurOuNull })
```

### Après une action matricielle (A5)

_(Depuis la djamz.13.)_ Le crochet `sr5.matrixActionResolved` est appelé, en **lecture seule**, quand le système résout une action matricielle, **chez le client qui la résout** :

- la **carte de défense**, quand une défense s'y oppose (Hacker à la volée, Passer en force, Pic de données, Fureter…) : chez celui ou celle qui lance la défense, souvent le MJ ;
- la **carte de l'action**, quand rien ne s'y oppose : Recherche matricielle, Redéfinir la propriété, Se débrancher sans verrouillage, Détecter un verrouillage, Atténuer le bruit, Perception sans défense, Brouiller les signaux, Je suis le pare-feu, Intervenir, et toute action sans succès.

Il n'est pas appelé pour les actions qui passent par un test à part (Effacer une mark, Vérifier son score de surveillance, Se débrancher sous verrouillage), pour **Éditer un fichier par son propriétaire**, pour **poser ou désamorcer une bombe matricielle**, ni pour les attaques des CI. Une action sur un fichier qui se défend par ses propres dés (ceux de son propriétaire) est annoncée comme les autres, par sa carte de défense.

Son unique argument : `{actor, key, target, successes, netHits, marksPlaced, defenderMarks, itemUuid, refreshed, card}`.

| Champ | Ce qu'il porte |
|---|---|
| `actor` | l'acteur qui agit |
| `key` | l'action (`hackOnTheFly`, `bruteForce`, `matrixSearch`…) |
| `target` | l'acteur qui se défend, ou `null` |
| `successes`, `netHits` | les succès de l'acteur, et ses succès excédentaires (sur la défense, ou sur le seuil) ; 0 ou moins : échec |
| `marksPlaced` | les marks que l'acteur gagne (Hacker à la volée, Passer en force, Watchdog) ; le bouton de la carte les pose |
| `defenderMarks` | la mark que gagne le défenseur sur une action de Corruption ratée _(Livre de base p. 232)_ |
| `itemUuid` | l'appareil visé, s'il y en a un |
| `refreshed` | `true` quand la même carte est rejouée (Seconde chance, Repousser les limites) |
| `card` | une **copie** des données de la carte (`flags.sr5data`), avant qu'elle soit postée |

Ce que l'abonné change n'atteint ni la carte ni la fiche. Une erreur d'un abonné s'inscrit dans la console sans empêcher la carte.

```js
Hooks.on("sr5.matrixActionResolved", ({ actor, key, netHits, marksPlaced, refreshed }) => {
  // Appelé chez un seul client : celui qui résout, joueur, joueuse ou MJ
  if (refreshed) return
  if (key === "hackOnTheFly" && netHits > 0) avancerAlerte(actor, marksPlaced)
})
```

## Coût d'Essence à l'achat

_(Depuis la djamz.13.)_ Avant de refuser un achat qui ferait tomber l'Essence de l'acheteur à 0 (`SR5Shop.essenceAllows`, boutique et vendeurs du MJ), la caisse appelle le crochet `sr5.essenceCostFor` **pour chaque ligne d'implant**, chez le client qui tient la caisse (le joueur, la joueuse ou le MJ). Il sert à une règle maison du monde, qui reste dans le module : le système compte toujours le coût du livre.

Son unique argument : `{actor, item, cost, creation, context}`.

| Champ | Ce qu'il porte |
|---|---|
| `actor` | l'acheteur, ou le personnage qui porte l'implant |
| `item` | une **copie** de la ligne : `{type, name, system, grade, quantity}` ; sur la fiche, aussi `uuid`, `flags` et `_stats` de l'implant |
| `cost` | le coût d'Essence de toute la ligne (quantité comprise), gamme, Adapsine et effets du corps appliqués ; **l'abonné le remplace** |
| `creation` | `true` si l'acheteur est en création (réglage de la table ou drapeau `flags.sr5.creation`) ; toujours `false` sur la fiche |
| `context` | _(depuis la djamz.17)_ qui demande : `"shop"` (la caisse et le panier) ou `"sheet"` (la fiche) |

Un `cost` qui n'est pas un nombre fini ≥ 0, ou un abonné en erreur, laisse le coût du livre. Le bioware offert du Prototype de transhumain et la faille d'Essence se décomptent ensuite, sur le coût retenu.

**Sur la fiche** _(depuis la djamz.17)_ : la fiche pose le même crochet pour chaque implant installé (pas pour un accessoire, qui ne coûte pas d'Essence), avec `context: "sheet"`, juste avant l'arrondi final. Une règle maison compte ainsi une seule fois et partout : la fiche, la caisse et le **pic d'Essence** que le MJ note (le plus haut coût qu'un implant ait pris, _Livre de base p. 53_). Le module n'a plus besoin d'écrire le coût de l'implant. Sans abonné, la fiche donne exactement les mêmes coûts qu'avant. Un abonné qui écrit lui-même le coût sur la fiche (`system.essenceCost.base`, champ réservé au MJ) doit ignorer le contexte `"sheet"`, sinon il diviserait deux fois.

```js
// Règles Maison, règle 7 : Essence à moitié prix pour un personnage non Éveillé
Hooks.on("sr5.essenceCostFor", data => {
  if (data.actor?.type === "actorPc" && !estEveille(data.actor)) data.cost = data.cost / 2
})
```

Le pack **Câblage Maison** (volet « Essence des non-Éveillés ») est l'abonné de référence. Attention au pic : une règle cochée en cours de campagne ne rend pas l'Essence aux implants dont le MJ a déjà vu le coût plein, et décochée elle fait remonter les coûts, que le pic garde.

Sur un personnage en création, le système ne note **aucun pic d'Essence** : l'implant prend son coût du moment, et le pic part de ce coût quand le MJ termine la création _(Livre de base p. 53, p. 454)_. Voir [Boutique et fourgue](Boutique-et-fourgue), « Un personnage en création ».

## Crochets des règles maison : rappels de jet, prix d'un vendeur, achat à découvert

_(Depuis la djamz.17.)_ Trois crochets pour un module de règles maison (le pack « Câblage Maison » en sera le premier), au patron de `sr5.essenceCostFor` : le système joue le livre ; l'abonné change ce que le crochet lui donne ; une valeur d'une autre sorte, ou un abonné en erreur (inscrit dans la console), laisse le livre. Sans module, rien ne change.

**`sr5.rollReminders`** (information), appelé à l'ouverture de la fenêtre de jet, chez le client qui lance. Son unique argument : `{actor, rollData, reminders}`, où `rollData` est une **copie** du test et `reminders` un tableau vide. L'abonné y pousse des lignes `{label, source, dice}` :

| Champ | Ce qu'il porte |
|---|---|
| `label` | le texte du rappel (obligatoire ; 200 caractères au plus) |
| `source` | d'où il vient, par exemple « Trait — Vindicatif » (facultatif) |
| `dice` | un entier de −6 à +6 ajouté à la réserve **si la case « S'applique » est cochée** ; 0 ou absent : un simple rappel |

La fenêtre montre les lignes (dix au plus) sous les modificateurs, chacune avec sa case **décochée** : le joueur ou la joueuse coche celles qui s'appliquent. La carte du jet les reprend toutes, avec « appliqué » ou « non appliqué ». Le texte est affiché tel quel, jamais comme du HTML.

```js
Hooks.on("sr5.rollReminders", ({ actor, rollData, reminders }) => {
  if (aLeTrait(actor, "vindicatif") && rollData.test.type === "attack")
    reminders.push({ source: "Trait — Vindicatif", label: "si la cible l'a blessé dans la scène", dice: 1 })
})
```

**`sr5.vendorPrice`** (verdict), appelé pour chaque ligne achetée chez un vendeur du MJ : dans le panier de la fenêtre du vendeur (chez l'acheteur) et à la caisse (chez le MJ actif). Son unique argument : `{vendor, storage, buyer, item, price, quantity, notes}` — `vendor` l'acteur du vendeur, `storage` sa boutique, `item` une **copie** de la ligne `{type, name, system, grade, uuid}`, `price` le **prix unitaire** du livre (surcoût de la carte et remise de concessionnaire compris), `notes` un tableau vide. L'abonné remplace `price` (nombre fini ≥ 0, arrondi au nuyen) et peut pousser de courts textes dans `notes`, écrits sur la carte de la vente. Il doit répondre la même chose chez tous les clients : le panier annonce ce que la caisse prendra. La boutique du monde (sans vendeur) n'appelle pas ce crochet.

**`sr5.purchaseFunds`** (verdict), appelé quand un achat coûte plus que ce que les comptes de l'acheteur contiennent, juste avant le refus « pas assez de nuyens » : boutique du monde (chez le client qui achète) et vendeurs du MJ (à la caisse, chez le MJ actif). Jamais pour un créditube, qui ne paie que ce qu'il porte, ni pour un achat gratuit (création, mode Équiper). Son unique argument : `{buyer, total, balance, shortfall, vendor, storage, allow, flags}` — `vendor` et `storage` valent `null` dans la boutique du monde, `allow` vaut `false`, `flags` un objet vide. L'abonné met `allow` à `true` pour laisser passer l'achat (les comptes passent alors sous zéro) et peut écrire `flags["<id de son module>"]` (un objet simple) : le système le recopie sur la ligne de débit de l'achat, où le module retrouve sa dette. Toute autre valeur que `true` refuse, comme le livre ; `flags.sr5` n'est jamais écrit.

L'abonné peut aussi écrire `warning`, un texte de 500 caractères au plus. Le système le montre alors à l'acheteur dans une fenêtre « Achat au-delà du solde », sur son propre poste, et attend sa confirmation : à la boutique du monde, juste avant de payer ; chez un vendeur du MJ, avant d'envoyer la demande (la caisse, qui tourne chez le MJ, ne le redemande pas). « Non » n'achète rien. Sans texte, rien n'est demandé. Le texte est affiché tel quel, jamais comme du HTML. Câblage Maison s'en sert pour avertir avant de contracter une dette. Mesuré en jeu à la boutique du monde (instance de test, MJ).

```js
Hooks.on("sr5.purchaseFunds", data => {
  const creancier = creancierPour(data.vendor, data.buyer)
  if (!creancier) return
  data.allow = true
  data.flags["cablage-maison-sr5"] = { debt: { creditorId: creancier.id, amount: data.shortfall } }
})
```

## Armure de situation au test de résistance

_(À partir de la 1.0.)_ **`sr5.situationalArmor`** (score), appelé au test de résistance aux dommages d'un personnage ou d'un grunt (dommages physiques, élémentaires ou non), chez le client qui lance le test, **avant** le plafond de la PA (la PA ne retire jamais plus que l'Armure, _Livre de base p. 171_) et **avant** la comparaison VD / Armure modifiée par la PA qui fait passer les dommages en étourdissants (_Livre de base p. 170_). Il laisse un module ajouter de l'Armure contre **cette attaque seulement**. Même patron que les crochets ci-dessus : chaque abonné est appelé à son tour, un abonné en erreur (inscrit dans la console) est ignoré et les autres gardés ; sans abonné, le livre.

Son unique argument : `{actor, attack, card, armor, bonuses}`.

| Champ | Ce qu'il porte |
|---|---|
| `actor` | le personnage qui résiste |
| `attack` | ce que la carte dit de l'attaque : `testType` (le type de la carte encaissée : `"defense"` après un test de défense, `"attack"` ou `"spell"` sans défense), `category` (`"rangedWeapon"`, `"meleeWeapon"`, `"grenade"`…), `weaponType` (`"heavyPistol"`, `"assaultRifle"`, `"bow"`…), `ammoType`, `firingMode`, `isGrenade`, `element` (`"fire"`, `"electricity"`… ou `""`), `magical`, `damageType`, `damageValue` (VD modifiée), `armorPenetration` |
| `card` | une **copie** de toute la carte, pour ce que `attack` ne dit pas |
| `armor` | l'Armure du personnage avant le crochet (armure élémentaire comprise contre un élément) |
| `bonuses` | un tableau vide ; l'abonné y pousse des lignes `{label, source, value}` |

`label` est obligatoire (200 caractères au plus), `source` facultatif, `value` un entier de 1 à 20 ; une ligne hors de ces bornes est écartée, dix lignes au plus. Le système ajoute leur total à l'Armure : des dés au test (une ligne « Armure de situation » par bonus dans la fenêtre de jet), le plafond de la PA, la conversion en étourdissants, et aussi la comparaison des dommages fractionnés. Le crochet n'est pas appelé quand la règle « Armure en malus de l'attaque » de _Run & Gun_ (réglage de monde) a déjà mis l'Armure dans le test d'attaque, ni contre une toxine, un drone ou un esprit.

```js
// Technologie prototype : le Générateur de champ cinétique, contre les armes à feu seulement
Hooks.on("sr5.situationalArmor", ({ actor, attack, bonuses }) => {
  if (attack.category !== "rangedWeapon" || attack.magical || attack.element) return
  if (!estUneArmeAFeu(attack.weaponType)) return
  const champ = champCinetiqueActif(actor)
  if (champ) bonuses.push({ source: "Générateur de champ cinétique", label: "Champ cinétique", value: champ.armure })
})
```

Mesuré en jeu (instance de test, MJ et joueuse) : pistolet lourd (VD 8, PA −1) contre une cible d'Armure 12 et de Constitution 3 ; VD 11 après la défense. Sans abonné, 14 dés et dommages physiques (11 n'est pas inférieur à 11). Avec un abonné d'essai à +4 contre les armes à distance, 18 dés, l'avis « Armure (15) supérieure à la VD modifiée (11) », et la carte propose 6 dommages étourdissants.

## Messagerie commcode, contacts et attitudes de faction

_(À partir de la 1.0.)_ Trois objets pour un module qui passe des appels ou s'appuie sur les contacts (premier client : CONTACTS de Landing Page et Metroplexes). Un module les appelle **au lieu d'importer les fichiers du système par leur chemin**, qui peuvent changer d'une version à l'autre. Ils existent dès l'`init`.

**`game.sr5.commcode`**. Chaque demande passe par le MJ connecté, comme depuis la fenêtre de messagerie : un refus (appareil hors ligne, brouillé, pas le propriétaire…) s'affiche en notification chez qui a demandé.

| Méthode | Ce qu'elle fait |
|---|---|
| `open()`, `openDevice(deviceUuid)`, `cipherTool()` | la fenêtre de l'utilisateur (le MJ : tout le trafic), celle d'un appareil, l'outil de chiffrement du MJ |
| `call({deviceUuid, to, text})` | un appel depuis un appareil que l'utilisateur possède ; le MJ peut aussi parler au nom d'un commcode sans fiche : `{asCommcode, asName, to, text}` |
| `message({deviceUuid, to, text, key})` | un message, chiffré si `key` est donnée et le réglage actif |
| `answer(entryId, {side})`, `refuse(entryId, {side})` | décrocher, refuser ; `side` vaut `"to"` (l'appelé, par défaut) ou `"from"`. Le MJ répond pour un commcode qu'aucun appareil ne porte |
| `hangup(entryId, {side})`, `say(entryId, text, {side})` | raccrocher, dire une réplique d'un appel décroché ; sans `side`, le côté de l'utilisateur |
| `entries()`, `unanswered()` | une **copie** des entrées du registre ; les appels qui sonnent vers un commcode sans appareil, ceux que le MJ décroche. Le MJ reçoit tout ; un joueur ou une joueuse seulement ce que voient les appareils de ses personnages dans leur propre fenêtre (_après la 1.0.1_) |
| `directory.get(actor)`, `directory.set(actor, liste)`, `directory.add(actor, {name, commcode})` | l'annuaire du personnage, écrit par son propriétaire ; `add` renomme un commcode déjà listé au lieu de le doubler |
| `commcodeOf(actor)`, `generate()` | le commcode sur lequel répond un acteur (`""` s'il n'en a pas) ; un commcode que personne n'a encore dans le monde, appareils et contacts compris. **Limite connue** : appelé par un joueur ou une joueuse, il ne voit pas les acteurs qui lui sont cachés ; un commcode déjà pris par l'un d'eux pourrait être redonné (collision très improbable) |

**`game.sr5.contacts`**

| Méthode | Ce qu'elle fait |
|---|---|
| `favor(item, kind)` | une action de faveur de la fiche du contact _(Run Faster p. 170-172)_, par son propriétaire ; `kind` est l'une de `favorActions` (`"ask"` par défaut) |
| `commcodeOf(item, {create})` | le commcode du contact : celui de la brute créée depuis lui s'il y en a une, sinon le sien (`system.commcode`) ; avec `create: true`, un contact qui n'en a pas en reçoit un, écrit par son propriétaire |
| `ofCommcode(commcode)` | les contacts qui portent ce commcode |

**`game.sr5.factions`** (la fenêtre des factions) gagne `attitudeShift(score)`, le cran de la table des conséquences de la réputation de faction _(Cutting Aces p. 160)_, de −4 à +4 ; `shiftAttitude(attitude, crans)`, une attitude de PNJ _(Livre de base p. 142)_ déplacée de ces crans ; et `attitudes`, ces attitudes de la plus amicale à la plus hostile.

**Le champ `commcode` du contact.** Un contact joué sans fiche d'acteur a son commcode, sur sa fiche (onglet Configuration) : c'est sur lui que le MJ répond. Chez le MJ, un appel vers ce commcode affiche le nom du contact et le personnage dont il est le contact, au lieu de « aucune fiche ». Les commcodes que CONTACTS 1.2.0 gardait dans un drapeau du module passent dans ce champ au chargement du monde (par le MJ connecté) et à la création d'un contact ; le drapeau reste, le module le lit tant qu'il n'est pas passé à l'API.

```js
// Appeler un contact depuis l'appareil actif du personnage
const code = await game.sr5.contacts.commcodeOf(contact, { create: true })
await game.sr5.commcode.directory.add(pj, { name: contact.name, commcode: code })
await game.sr5.commcode.call({ deviceUuid: appareil.uuid, to: code, text: "J'ai un job." })
```

Mesuré en jeu (instance de test, MJ et joueuse) : un contact créé avec le drapeau du module reçoit son commcode ; un contact dont seul le drapeau portait le commcode le reçoit au rechargement du MJ ; la joueuse appelle par l'API, le contact entre dans son annuaire, le MJ voit « Johnson (contact de …) » dans sa messagerie et dans `unanswered()`, décroche, répond une réplique, la joueuse répond et raccroche ; un second appel, que la joueuse tente de décrocher elle-même (refusé), est refusé par le MJ ; une faveur d'indice 2 demandée par l'API est obtenue (−2 faveurs).

## Marks sur un serveur et courtier en informations

_(Après la 1.0.)_ Deux lectures et une fenêtre pour un module qui montre les accès matriciels d'une équipe ou vend des informations (premier client : NETWORKS de Landing Page et Metroplexes). Comme plus haut, un module les appelle **au lieu d'importer les fichiers du système par leur chemin**. Elles existent dès l'`init`.

| Fonction | Ce qu'elle fait |
|---|---|
| `game.sr5.matrix.marksOn(persona, serveur)` | les marks du persona sur le serveur, de 0 à 3 _(Livre de base p. 237, 240)_ : celles que porte l'appareil du serveur au nom du persona (au nom de son jeton pour un jeton non lié), sinon celles que garde la fiche du persona. Persona et serveur : un acteur, un jeton ou un uuid. **Réponse immédiate, sans `await`** : on peut l'appeler en dessinant une fenêtre. Rend 0 pour ce qui n'est pas un serveur ou ne se trouve pas |
| `game.sr5.matrix.markedHosts(persona)` | les serveurs où le persona a au moins une mark, `[{host, uuid, name, marks}]`, le plus de marks d'abord ; les serveurs du monde et ceux des jetons non liés de toutes les scènes. Réponse immédiate aussi |
| `await game.sr5.infoBroker.open({vendor, buyer, tab})` | la fenêtre du courtier en informations _(Cutting Aces p. 148-149)_ chez un vendeur, pour un acheteur ; acteurs, jetons ou uuid. Chez un joueur ou une joueuse, un acheteur qui ne lui appartient pas est ignoré : la fenêtre prend son premier personnage. `tab` : `"buy"`, `"sell"` ou `"requests"` (`game.sr5.infoBroker.tabs`) ; un autre onglet est ignoré. Chaque demande passe ensuite par le MJ connecté, comme depuis la boutique |

```js
// La colonne Marks d'un accès, puis le bouton « Informations à vendre »
const n = game.sr5.matrix.marksOn(pj, serveur)
await game.sr5.infoBroker.open({ vendor: courtier, buyer: pj })
```

Mesuré en jeu (instance de test, MJ et joueuse) : un decker de la joueuse sans mark lit 0 sur un serveur, 2 après deux marks posées par `placeMarks`, par l'acteur comme par l'uuid, et le serveur apparaît dans `markedHosts` ; un acteur qui n'est pas un serveur rend 0. Le MJ ouvre la fenêtre du courtier chez un vendeur, sur l'onglet de vente ; la joueuse l'ouvre pour son decker, et pour un personnage qui ne lui appartient pas la fenêtre prend le sien.

## Types de sprite et attribut de Technodrain

_(Depuis la djamz.14.)_ Deux points d'extension pour les technomanciens. Ils servent à un module de règles maison et ne changent rien sans lui.

**`game.sr5.spriteTypes`** : le registre des types de sprite. Les sept types du livre (Coursier, Cracker, Données, Erreur, Machine, Compagnon, Généraliste) en sont les premières entrées, avec leurs valeurs _(Livre de base p. 261, Kill Code p. 110)_ ; ils ne peuvent pas être remplacés. Un module ajoute les siens pendant son `init` ou son `setup` :

```js
game.sr5.spriteTypes.register("tpNova", {
  label: "TECHNOPLUS.Sprite.Nova",              // clé de traduction ou texte
  description: "TECHNOPLUS.SpriteDescription.Nova",
  skills: ["cybercombat", "computer"],          // au Niveau du sprite
  matrix: { attack: 3, sleaze: -1, dataProcessing: 1, firewall: -2, initiative: 0 }, // ajoutés au Niveau
  initiativePerLevel: 1,                        // le Niveau une fois de plus : score (N × 3) + x
  initiativeDice: 5,                            // 4 par défaut
  powers: ["Compendium.mon-module.pouvoirs.Item.…"] // pouvoirs donnés à la création
})
```

Le type apparaît alors dans la fenêtre de compilation et sur la fiche. Le sprite reçoit ses compétences, ses attributs matriciels, son initiative (Niveau + Traitement de données + le bonus du type) et ses pouvoirs : ceux que le type nomme, plus ceux des compendiums de référence. `get(clé)`, `keys()` et `isBuiltIn(clé)` lisent le registre.

**`sr5.fadingResistance`** : l'attribut ajouté à la Résonance contre le Technodrain, Volonté par le livre _(Livre de base p. 254)_. Son unique argument, `{actor, persona, attribute}` : `persona` vaut `"resonance"` (persona incarné) ou `"nanite"` (headcase), et l'abonné remplace `attribute` par une clé d'attribut (`"charisma"`, `"logic"`…). Une valeur qui n'est pas un attribut, ou un abonné en erreur, laisse la Volonté.

```js
// Les flux d'un supplément de fans : Charisme + Résonance pour les technochamans
Hooks.on("sr5.fadingResistance", data => {
  if (estTechnochaman(data.actor)) data.attribute = "charisma"
})
```

Premier module qui s'en sert : *Technomancers+* (traduction non officielle du supplément de fans d'AngryDonkey123), 0.1.0, publiée avec la djamz.14.

## Mesuré en jeu

Avec un module d'essai sur une instance de test : un nœud et un trait ajoutés et dessinés, une icône de catégorie neuve, une entrée de menu cliquée, un appareil masqué à la vue d'un joueur ou d'une joueuse et toujours visible du MJ, les dévoilements tentés par l'abonné sans effet, l'ouverture et la fermeture notifiées, et un abonné qui lève une erreur à chaque appel sans que la couronne en souffre.

API pour Matrice v1, avec des abonnés posés en console sur une instance de test, un compte MJ et un compte joueuse : un decker sur la scène du serveur vise par uuid une caméra posée sur la scène du site (Fureter refusé faute de marks, Perception lancée avec la caméra et son appareil sur la carte) ; une porte à 150 m invisible (`outOfRange`), puis vue à 0 m une fois la scène marquée ; une action simple comptée sur l'acteur et le combattant, une interruption refusée ; une CI reliée à son serveur, son trait recoloré en orange, `kind` inchangé ; défense d'une caméra d'indice 2 asservie à un serveur d'indice 5 : 5 dés, 4 en connexion directe (case de la fiche ou crochet pour ce decker), 5 quand le crochet ne vise qu'un autre attaquant, 4 sans maître ; Score de Surveillance monté chez la joueuse sans chiffre, puis « Score de surveillance actuel : 3 » une fois le réglage décoché.

_(Depuis la djamz.13.)_ A11, A12 et A5 sur une instance de test, un compte MJ et un compte joueuse, appels depuis la console : `placeMarks(serveur, decker, 2)` puis `(…, 5)` : 3 marks sur le deck et la trace 3 sur le serveur, `0` refusé, un acteur sans appareil refusé ; la même pose demandée par la joueuse sur son decker, écrite par le MJ sans question ; son decker posant une mark sur le serveur, écrite après le « Appliquer ? » du MJ. `converge(decker, {host})` : 3 marks du serveur, Score de Surveillance resté à 40, alerte au MJ. `converge(decker)` en RV hot sim : carte « Encaisser les dommages matriciels (12) », marks effacées des deux côtés, Score à 0, choc d'éjection ouvert chez la joueuse ; 2 succès, 10 cases, deck grillé, sans second choc d'éjection. Le crochet : vu chez le MJ sur la défense d'un serveur contre Hacker à la volée (égalité : `netHits` 0, `defenderMarks` 1 ; puis réussite : `netHits` 2, `marksPlaced` 1), et chez la joueuse sur une Recherche matricielle sans succès.

_(Depuis la djamz.14.)_ Types de sprite et Technodrain, sur une instance de test, avec un compte MJ et un compte joueuse :
- 22 types enregistrés par un module ;
- un sprite Nova de Niveau 4 à Attaque 7, Corruption 3, Traitement de données 5, Firewall 2, initiative 13 et 5D6 ;
- les pouvoirs donnés à la création, ceux du module puis les officiels du Mégapack ;
- le Coursier du livre inchangé ;
- la réserve de Technodrain passée de Résonance + Volonté à Résonance + Charisme avec l'abonné, et revenue à la Volonté sans lui.
