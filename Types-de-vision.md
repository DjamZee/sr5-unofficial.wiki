# Types de vision

Shadowrun connaît quatre façons de voir, et une cinquième réservée aux Éveillés. Le système les propose désormais à la place des modes de vision livrés avec Foundry, qui venaient d'un autre jeu.

---

## Les modes de vision du jeton

Dans la configuration d'un jeton, onglet **Vision**, le menu **Mode de vision** ne propose plus que ce qui existe à Shadowrun :

| Mode | Ce que le personnage voit |
|---|---|
| **Vision naturelle** | Ce qui est éclairé, en couleurs. La vue d'un humain. |
| **Vision nocturne** | La pénombre est vue comme de la pleine lumière, en couleurs naturelles — ou en vert amplifié si le réglage de monde **Vision nocturne teintée de vert** est activé. Ne perce **pas** le noir complet. |
| **Vision thermographique** | Une image thermique cuivrée : les sources de chaleur se voient dans le noir, et la plupart des fumées ne gênent plus. |
| **Vision ultrasonique** | Une image sonore en nuances de gris bleuté, parcourue d'ondes. Ni couleur, ni lumière, mais elle révèle ce que l'œil ne peut pas voir — y compris quelqu'un rendu invisible. Elle s'arrête aux murs. |
| **Perception astrale** | Le plan astral, en bleu froid. |

Les modes _Vision dans le noir_, _Monochrome_, _Sens des vibrations_ et _Amplification de lumière_ ont disparu de la liste : ils ne correspondaient à rien dans le jeu.

### L'aspect de la vision nocturne

> **Depuis la djamz.8.** Avant cela, sur une scène éclairée par sa **lumière globale**, la vision nocturne paraissait **éblouie** : toute la scène plus claire qu'en plein jour, les couleurs délavées, et **aucune teinte verte**. Le mode de vision surexposait l'éclairage (mesuré : luminosité moyenne 79 contre 67 en plein jour). Le mode d'origine de Foundry, _Amplification de lumière_, faisait la même chose.

Le livre dit seulement que la vision nocturne permet de **voir normalement** sous une lumière faible, et qu'elle traite la lumière partielle et faible comme la pleine lumière _(Livre de base, p. 177 et p. 447)_. C'est tout ce que fait le système par défaut : la pénombre devient de la pleine lumière, en couleurs naturelles.

**La teinte verte des lunettes de vision nocturne est une convention visuelle, pas une règle.** Elle s'active dans les réglages du monde : **Vision nocturne teintée de vert** (désactivé par défaut, recharge la page). L'image est alors verte partout, zones éclairées comprises.

Une limite de Foundry, qui vaut pour toutes les visions teintées : **la teinte ne s'affiche que lorsqu'un seul jeton est sélectionné.** Avec deux jetons sélectionnés, ou en MJ sans jeton sélectionné, on voit la scène sans teinte.

---

## La vision par défaut d'un nouveau jeton

Un jeton reçoit la vision que le personnage a **allumée** sur sa fiche. S'il n'a rien allumé, il voit **normalement** — posséder une vision n'est pas s'en servir.

> **Depuis la djamz.8.** Avant cela, un nain toutes visions éteintes gardait une **image thermographique** sans que le modificateur de lumière suive : l'image et les dés se contredisaient, et l'épingle « Vision naturelle » ne servait à rien.

Le métatype ne pose donc plus la vision tout seul : il **donne** la vision, et le joueur l'allume quand il en a besoin.

| Métatype | Vision dont il dispose |
|---|---|
| Humain | — |
| Elfe, Ork | Vision nocturne |
| Nain, Troll | Vision thermographique |

_(Livre de base, p. 68)_

### Ce que le métatype donne vraiment

Jusqu'à cette correction, **un personnage joueur ne recevait rien du tout de son métatype** : le système lisait un champ que seules les fiches de PNJ possèdent. Un elfe joueur n'avait aucune vision nocturne, et aucune épingle n'apparaissait sur sa fiche — il n'y avait donc rien entre quoi basculer. C'était la vraie raison pour laquelle le changement de vision paraissait cassé en jeu.

Un PNJ, lui, recevait tout correctement : c'est en comparant les deux que le défaut est apparu.

Une vision obtenue par une **augmentation** — amélioration branchée dans des yeux cybernétiques, senseur à ultrasons, pouvoir d'esprit — s'ajoute de la même façon : le personnage en dispose, et l'allume quand il veut. Elle vient de l'**effet porté par l'objet**, pas du métatype, et le système n'a donc rien à savoir du catalogue : un objet de contenu mal renseigné ne donnera pas sa vision, et c'est dans le module de contenu que cela se corrige.

> ⚠️ **À partir de la djamz.8 — vos fiches de nains et de trolls vont changer de chiffres.** En réparant la lecture du métatype, deux métatypes récupèrent aussi ce que le livre leur doit hors de la vision, et qui n'était appliqué qu'aux PNJ : un **nain** gagne **+2 pour résister aux maladies et aux toxines** (sur les quatre vecteurs de propagation), un **troll** gagne **Allonge +1** et **+1 pour résister aux dommages physiques** _(Livre de base, p. 68)_. Une fiche de nain ou de troll déjà jouée montrera ces dés **dès le prochain rechargement**, sans que personne y ait touché. Les **attributs**, eux, ne changent pas.

> Les jetons **déjà posés** sur vos scènes gardent la configuration qu'ils avaient. Seuls les jetons créés après la mise à jour reçoivent leur vision automatiquement.

---

## Les yeux cybernétiques

Les yeux cybernétiques **remplacent** les yeux avec lesquels le personnage est né. Le système les reconnaît tout seul : ce sont les seuls implants oculaires qui portent une **Capacité**, tout le reste de cette catégorie se branche dedans _(Livre de base, p. 456)_.

Par défaut, un personnage qui en porte **perd la vision que lui donnait son métatype** : un nain à cyberyeux ne voit plus en thermographique. Il doit la racheter comme amélioration, branchée dans la Capacité de ses yeux — et elle revient aussitôt.

> Le livre ne tranche pas ce point : il dit seulement que les cyberyeux donnent « une vision parfaite » et reçoivent des améliorations. C'est donc un **réglage de monde**, que vous pouvez éteindre si votre table garde les deux. Voir [Réglages du système](Reglages-du-systeme).

La fiche le dit en clair sous la liste des visions : soit « Vision assurée par des yeux cybernétiques », soit « Yeux cybernétiques : la vision du métatype est remplacée ».

---

## Changer de vision en jeu

Sur la fiche, onglet **Qualités**, le bloc **Vision** liste les visions dont dispose le personnage. Cliquer sur l'épingle de l'une d'elles l'allume et éteint les autres : **le jeton suit immédiatement**, et le joueur voit la scène autrement.

La première ligne, **Vision naturelle**, est toujours là : elle éteint tout et rend la vue ordinaire. Personne n'a envie de jouer une scène entière en ultrasons.

Basculer vers ou depuis la Perception astrale coûte une **action simple** (changement de perception).

> **Depuis la djamz.8.** Un jeton déjà réglé à la main sur _Perception astrale_ gardait une portée de **0** et ne détectait rien d'astral quand on allumait la perception depuis la fiche. Il reçoit désormais la portée du réglage de monde (300 m par défaut) et son mode de détection.

> **Depuis la djamz.8.** **Tous les jetons** d'un personnage lié suivent désormais, **sur toutes les scènes**, y compris celles qui ne sont pas affichées. Avant cela, seul le premier jeton de la scène affichée changeait : un second jeton du même personnage restait en vue ordinaire, portée 0, aveugle dans le noir, et un jeton posé sur une autre scène ne bougeait pas. Un jeton **non lié** ne suit que sa propre fiche.

---

## Ce que chaque vision fait aux jets

Ces compensations étaient déjà appliquées avant, et n'ont pas changé. Elles jouent sur les [modificateurs environnementaux](Portees-couvert-environnement) de la scène :

| Vision allumée | Effet sur les modificateurs |
|---|---|
| Vision nocturne | Lumière −2 |
| Vision thermographique | Lumière −1 et Visibilité −1 |
| Vision ultrasonique | Lumière −3 et Visibilité −1 |
| Perception astrale | Visibilité, Lumière, Éblouissement et Vent −4 chacun |

_(Livre de base, p. 176)_

> Les fumées **thermiques** aveuglent la vision thermographique, ce que le système ne distingue pas de la fumée ordinaire : c'est au MJ de poser le modificateur à la main.

---

## Les portées, et pourquoi elles se règlent

Chaque vision porte à une certaine distance dans le noir. Ces distances sont des **réglages de monde** — voir [Réglages du système](Reglages-du-systeme) — parce que le livre n'en donne pas partout :

| Vision | Défaut | D'où vient ce chiffre |
|---|---|---|
| Vision nocturne | 0 m | Le livre : elle sert « en cas de lumière partielle ou faible », pas dans le noir. 0 veut dire « seulement ce qui est éclairé » _(p. 176)_. |
| Vision thermographique | 30 m | **Le livre ne donne aucune portée.** 30 m est un choix de confort de table, à changer librement. |
| Vision ultrasonique | 50 m | Le livre _(p. 176 et p. 449)_. |
| Perception astrale | 300 m | Valeur du système, inchangée. |

**Ces portées sont en mètres**, et le jeton les reçoit converties dans l'unité de sa scène : sur une scène en pieds, 50 m d'ultrasons ne deviennent plus 50 pieds. Les jetons posés avant cette correction sont remis à la bonne portée quand le meneur affiche leur scène ; une portée tapée à la main n'est pas touchée. _(djamz.9)_

Un senseur à ultrasons ne voit pas à travers le verre _(p. 449)_ ; Foundry ne sait pas faire cette différence, elle reste à votre arbitrage.
