# Course

Le système sait qu'un personnage court : il le montre sur le jeton, il applique les modificateurs de course dans la fenêtre de jet et il colore la règle de mesure selon l'allure. _(depuis la djamz.10)_

Règles appliquées : _Livre de base, p. 163-165_ (déplacement, marche, course, Sprint, action gratuite Courir), _p. 179_ (attaquant en course), _p. 188_ (charge), _p. 190_ (défenseur en course) ; _Run & Gun, p. 134_ (charge). Les errata ne touchent pas à la course.

## Ce que dit le livre

- **Marche** : Agilité × 2 mètres par **tour de combat** (pas par passe d'initiative). **Course** : Agilité × 4 mètres. Au-delà, il faut un test de **Sprint** (Course + Force [Physique]), qui ajoute 2 m par succès (1 m pour les nains et les trolls).
- Dès qu'il a dépassé sa vitesse de marche, le personnage est **en course jusqu'à la fin du tour de combat**, même s'il s'arrête ensuite.
- Celui qui court a **+2 dés à ses tests de défense** et **−2 dés à toutes ses actions**, sauf le Sprint et la charge. Une **charge** en mêlée donne +2 dés, et le −2 de la course ne s'applique pas.

Sur une grille normale, une case vaut 1,5 m.

## Course et Sprint dans le HUD du jeton

Le sélecteur de type de déplacement du HUD du jeton (à côté de Marche, Vol, Nage…) propose deux choix de plus : **Course** et **Sprint**. Ils ne bloquent rien et ne coûtent pas plus cher par mètre : ce qui change, c'est l'état qu'ils posent.

Pendant un **combat commencé**, déplacer un jeton en **Course** ou en **Sprint** lui pose l'état **En course** (icône sur le jeton). Hors combat, rien n'est posé : la course est un état du tour de combat.

L'état tombe tout seul **au début du tour de combat suivant** (bouton « Tour suivant ») et **à la fin de la rencontre**. Le meneur peut aussi le poser ou le retirer à la main dans les statuts du jeton (par exemple pour un personnage qui court hors de la carte).

Le test de Sprint lui-même reste le bouton habituel de la fiche (onglet des déplacements) : choisir Sprint dans le HUD ne le lance pas. C'est ce test qui compte pour la fatigue du sprint (plus bas).

## La règle de mesure colorée

En glissant un jeton, le chemin prévu prend la couleur de l'allure, **en comptant les mètres déjà parcourus dans le tour** :

| Couleur | Allure |
|---|---|
| Vert | jusqu'à la vitesse de marche |
| Jaune | jusqu'à la vitesse de course |
| Rouge | au-delà : il faut sprinter |

Les distances de la scène sont converties en mètres (une scène en pieds est comprise).

## Dans la fenêtre de jet

Quand le personnage porte l'état **En course**, la fenêtre de jet coche d'office :

- **En course : −2** sur toute action : compétence, attribut, sort, attaque de mêlée, action matricielle, forme complexe…
- **Attaquant en course : −2** sur une attaque à distance (la case existante, _p. 179_).
- **En course : +2** sur une défense : défense contre une arme de mêlée ou à distance (la case existante, _p. 190_), défense standard et autres tests de défense.

Rien n'est coché sur le **test de Sprint** ni sur les **tests de résistance** (dommages, drain, technodrain…).

**Charge** : cocher la case Charge sur une attaque de mêlée retire le −2 de la course (et ajoute le +2 de la charge). La décocher rend le −2.

Toutes ces cases restent décochables : le meneur garde la main.

## Le réglage de pose automatique

**Poser l'état « En course » d'après la distance parcourue** (réglage de monde, **décoché par défaut**). Voir [Réglages du système](Reglages-du-systeme).

- **Décoché** (défaut) : l'état ne vient que du choix Course ou Sprint dans le HUD.
- **Coché** : l'état est aussi posé dès qu'un jeton en combat a parcouru, dans le tour, plus que sa vitesse de marche, quel que soit le type de déplacement.

Les **téléportations** (Clignement, Déplacement du meneur) ne comptent jamais : ni dans les mètres du tour, ni pour poser l'état. Le réglage est décoché par défaut parce qu'un jeton recadré à la main pour ranger la carte compterait sinon comme courant.

## Arbitrages de DjamZ

Le livre laisse trois points ouverts ; voici comment le système les tranche :

1. **Le bonus de défense dure tout le tour.** La p. 164 et l'exemple de Caster le donnent pour tout le tour de combat ; la p. 190 dit « s'il a couru lors de son action précédente ». Le système suit la p. 164.
2. **Pas de −2 sur les tests de résistance** : ce ne sont pas des actions.
3. **La pose d'après la distance** est un réglage, décoché par défaut ; le choix Course dans le HUD suffit.

## L'action gratuite « Courir »

_À partir de la djamz.12 (en relecture)._

« Les personnages qui courent doivent utiliser une action gratuite par passe d'initiative pendant laquelle ils courent » _(Livre de base, p. 164)_. Le système la décompte au **premier déplacement fait en course dans une passe**, une seule fois par passe, avec la source **Courir** dans la notification. Un jeton qui reste immobile ne la paie pas ; s'il bouge de nouveau en course dans la passe suivante, elle est de nouveau due.

Si le personnage n'a plus d'action gratuite et que le réglage **Bloquer une action qu'on n'a plus** est coché, un avertissement le dit et rien n'est dépensé ; le déplacement n'est pas annulé, c'est au meneur de trancher. Réglage décoché, le compteur descend comme pour toute autre action.

## La fatigue du sprint

_À partir de la djamz.12 (en relecture)._

« Pour chaque phase d'action ou tour de combat consécutif pendant lequel un personnage utilise une action sprinter, il subit des dommages cumulatifs de 1E » : 1E, puis 2E, puis 3E… tant qu'il ne ralentit pas. Ils se résistent avec **Constitution + Volonté, sans armure** _(Livre de base, p. 174)_.

- Chaque **test de Sprint** lancé pendant un combat commencé compte. « Consécutif » se lit **strictement** (arbitrage de DjamZ, 06/10) : la série ne continue que si le personnage sprinte à **sa phase d'action suivante**, c'est-à-dire la passe suivante du même tour, ou la première passe du tour suivant quand il n'avait plus de phase dans ce tour. **Une seule de ses phases sans sprint, et il a ralenti** : le sprint suivant repart à 1E. Un second test de Sprint dans la même phase ne compte pas deux fois. _(Après la djamz.10.)_
- C'est le **meneur** qui voit s'ouvrir la fenêtre « Test de résistance : Fatigue (N) » et la lance ; la carte propose ensuite d'appliquer les dommages étourdissants restants. L'armure, durcie comprise, ne compte jamais.
- La **course longue** sans sprint (sans dommages pendant (Constitution + Course) × 10 minutes, puis toutes les 3 minutes) **reste au meneur** : elle se compte en minutes, pas en tours (arbitrage de DjamZ, 06/10).

## Hors périmètre

- La fatigue de la course longue (voir ci-dessus).
- Le déplacement d'un personnage qui n'a plus d'action gratuite n'est pas bloqué : seul l'avertissement le signale.

Voir aussi : [Token HUD et statuts](Token-HUD-et-statuts), [Modificateurs de jet](Modificateurs-de-jet), [Initiative](Tracker-d-initiative).
