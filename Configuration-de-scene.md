# Configuration de scène

La configuration de scène de Foundry reçoit trois onglets supplémentaires : ce qui est réglé là s'applique **automatiquement** à tous les jets faits sur cette scène, sans que personne ait à y penser.

Ouvrez-la par clic droit sur la scène → **Configurer**.

---

## Modificateurs environnementaux

Quatre lignes, qui reprennent la table des modificateurs environnementaux du Livre de base :

- **Visibilité**
- **Lumière**
- **Éblouissement**
- **Vent**

Chaque menu vous fait choisir une situation. Le système retient **la pire** des quatre et l'applique aux tests concernés — c'est la règle du livre : les modificateurs ne s'additionnent pas, on descend dans la table.

Le modificateur apparaît alors en ligne grisée dans le dialogue de jet, sous le nom _Modificateurs environnementaux_.

> Les visions d'un personnage atténuent ces modificateurs, chacune à sa manière : voir [Types de vision](Types-de-vision).

> La **portée** de tir entre aussi dans cette table : le système la combine avec l'environnement de la scène au moment du jet.

---

## Unité de distance de la scène

L'onglet **Grille** de Foundry vous laisse choisir l'unité dans laquelle la scène mesure les distances — mètres, pieds, ou ce que vous voulez écrire. **Vous n'avez rien à changer : le système convertit.**

Shadowrun écrit toutes ses distances en mètres — la table des portées d'arme est intitulée « PORTÉE EN MÈTRES » (Livre de base p. 186), une explosion perd ses dommages par mètre parcouru (p. 184), et la zone d'un sort est une sphère dont le rayon vaut en mètres la Puissance du sort (p. 282). L'unité de la scène, elle, ne décide que de l'affichage.

Le système lit donc l'unité de votre scène et fait la traduction dans les deux sens :

- une distance **mesurée sur la carte** devient des mètres avant d'être comparée à une portée d'arme, à la zone d'un sort ou au rayon d'une grenade ;
- un rayon **venu du livre** redevient l'unité de la scène avant qu'un gabarit ne soit dessiné, pour que le cercle affiché soit le bon.

Sur une scène en pieds, une cible à 40 pieds est donc résolue à 12 mètres — portée moyenne pour un pistolet lourd — et non à 40 mètres, qui l'aurait mise en portée longue.

> **Les unités reconnues sont le mètre et le pied.** Si vous écrivez autre chose dans le champ — des yards, des kilomètres, un mot à vous — le système considère que la scène est en mètres et ne convertit rien.

La **taille d'une case** reste votre choix. La référence de Shadowrun est **1,5 m (5 ft)** par case ; le système ne l'impose pas et se sert de la valeur que vous avez réglée. **Une scène neuve naît à 1,5 m par case** ; les scènes existantes gardent leur réglage.

> **Depuis la djamz.8.** La conversion des unités et la case de 1,5 m par défaut arrivent avec cette version. Avant, toute scène était lue comme si elle était en mètres, et une scène neuve naissait à 1 m par case : toutes les portées y étaient fausses d'un facteur 1,5.

### Un gabarit n'est plus rétréci à la taille de la carte

Le cercle posé sur la scène fait **le rayon que le livre donne**, même s'il déborde de la carte.

Auparavant, le système rabotait tout rayon plus grand que le plus petit côté de la carte. Comme c'est ce cercle qui décide **qui se trouve dans la zone**, une carte trop petite rétrécissait la zone d'effet en silence : un personnage pouvait se retrouver hors de la zone **parce que la carte était petite**, pas parce que la règle le disait. Le cas le plus visible est le **sort de détection**, dont le rayon vaut la Puissance multipliée par la Magie — et encore par dix avec la portée étendue : plusieurs centaines de mètres, ramenés à la hauteur de la carte.

Aucune règle ne demande cette réduction, et le livre dit même l'inverse : une explosion en espace confiné n'est pas rabotée par les murs, elle **rebondit dessus** et frappe plusieurs fois (Livre de base p. 184).

Un cercle qui dépasse la carte s'affiche simplement en débordant.

---

## Bruit matriciel

Le **niveau de bruit de la zone** — ce que le livre appelle le spam de la zone. Les choix vont du centre-ville (1) à la zone commerciale (4), en passant par les grands événements et zones publicitaires (3).

Ce bruit est appliqué aux actions matricielles faites depuis la scène, et se combine avec le bruit de distance.

**Quelle scène compte pour un personnage lié ?** Dans cet ordre : la scène regardée s'il y a un jeton, sinon la scène active s'il y en a un. Sans jeton sur l'une ou l'autre, le jet lit le bruit de la scène active et ne compte aucun champ magique. L'indicateur sous la liste des joueurs et joueuses suit le même ordre pour le personnage, et son infobulle nomme la scène dont il parle. Si un autre de vos jetons se trouve sur la scène regardée (drone, esprit, sprite), il montre cette scène ; le MJ voit toujours celle qu'il regarde.

**Scène supprimée ou désactivée pendant qu'on la regarde.** Foundry vide alors le canevas. L'indicateur et les personnages suivent aussitôt, chez le MJ comme chez les joueurs et joueuses : plus de bruit ni de champ magique tant qu'aucune scène n'est affichée ou active, et le premier sort se lance sans le champ de cette scène. Un gabarit posé sur cette scène cesse de compter. Si le MJ regarde une autre scène, elle reste celle qui compte pour lui. S'il reste sans scène affichée alors qu'une autre est active, son indicateur montre 0 / 0 (il ne regarde rien), mais ses jets lisent la scène active : voir [Limites connues](Limites-connues). Chaque client recalcule ses propres personnages, sans rien écrire.

Un jeton posé sur une scène qui n'est ni regardée ni active n'est pas lu : le système ne peut pas distinguer un personnage vraiment là-bas d'un jeton oublié. Voir les [limites connues](Limites-connues).

---

## Champ magique

Deux réglages :

- l'**indice** du champ magique, de −24 à +24 ; en dessous de 0 (reflux), c'est un malus pour tout le monde ;
- son **alignement** — un champ positif aligné sur une tradition l'aide au lieu de la gêner.

Le menu **Phénomène astral** remplit les deux d'un clic (Brume, Fovéa, Vide…), et les rituels Flux mana et Creux mana s'y listent. Voir [Monde astral](Monde-astral). _(depuis la djamz.11)_

Le champ magique s'applique aux sorts, préparations, rituels et pouvoirs lancés sur la scène.

Un **gabarit** qui pose du bruit matriciel ou un champ magique ne compte que sur la scène où il se trouve. Pour un acteur lié, cette scène est celle du canevas affiché ; voir [Sorts de zone, résistance et contresort](Sorts-de-zone-et-contresort). Une scène sans champ magique n'ajoute plus de ligne vide au jet. _(depuis la djamz.9)_

---

## Voir aussi

- [Portées, couvert et environnement](Portees-couvert-environnement)
- [Modificateurs et dialogue de jet](Modificateurs-de-jet)
