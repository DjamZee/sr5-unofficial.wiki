# Traitement du SFC

_Après la djamz.10 (en relecture, pas encore dans l'alpha ni dans le Mégapack publié)._

Le SFC (syndrome de fragmentation cognitive, CFD en VO) se soigne en deux temps : d'abord **démonter** la personnalité du SFC, puis **restaurer** celle de l'hôte _(Dark Terrors p. 86)_. Le système automatise le démontage « matériel » : les deux traitements qui détruisent les nanites, le **NanoScrub** et les **nanites Overwriters** _(Dark Terrors p. 87)_. Tout passe par le Volume de nanites (VN) de la fiche.

## Administrer un traitement

Sur la fiche d'un personnage qui a un Volume de nanites, le MJ voit sous l'Essence un bloc **Traitement du SFC** et un lien **Administrer un traitement**. Le joueur ou la joueuse ne le voit pas. La fenêtre demande :

- le **produit** : nanites Overwriters ou NanoScrub ;
- le nombre de **doses** : une dose vaut Indice 1, plusieurs doses données avant que le traitement agisse s'additionnent ;
- la **voie** : injection ou aérosol. En aérosol, l'Indice des Overwriters est divisé par 2, arrondi à l'inférieur. Le NanoScrub ne s'administre qu'en intraveineuse : l'aérosol est refusé.

## Les Overwriters

À la **fin de chaque Tour de Combat**, le système lance Indice × 2 [Indice] pour les Overwriters contre Volume de nanites × 2. Chaque succès net retire 1 point à l'autre camp, jusqu'à ce que l'un des deux tombe à 0. Le VN baisse sur la fiche, et le MJ reçoit une carte chuchotée avec le détail du tour.

- **En combat** : le jet part quand le MJ passe au tour suivant, pour chaque personnage traité présent dans la rencontre. Lancer le combat ne compte pas comme une fin de tour.
- **Hors combat** (en clinique, sans rencontre) : le lien **Résoudre (hors combat)** enchaîne les tours d'un coup jusqu'au bout, avec une seule carte qui les récapitule. C'est l'arbitrage de DjamZ. Dans un combat lancé, le lien disparaît : les tours y suivent la rencontre.
- **Un tour se joue une fois** : revenir d'un tour en arrière puis repasser au suivant ne relance pas les Overwriters. Les cartes portent le numéro du tour qui vient de finir.
- **VN à 0** : l'infection est éliminée. Les Overwriters restants perdent 1 point d'Indice par jour de l'horloge du monde ([Calendrier](Calendrier)). C'est vrai quelle que soit la cause du VN à 0 : les Overwriters eux-mêmes, un NanoScrub donné en même temps (le décompte part de l'heure où le VN est tombé), ou le MJ qui met le VN à 0 à la main (le décompte part du passage suivant de l'horloge). Un NanoScrub encore actif leur retire en plus 1 point par heure. Ils n'agissent plus, et le lien « Résoudre » disparaît : si le VN remonte ensuite, il faut une nouvelle administration (le livre ne dit rien de ce cas).
- **Indice à 0** : les Overwriters sont épuisés, le traitement échoue.

## Le NanoScrub

Il suit l'horloge du monde. **Une heure après l'injection**, puis toutes les heures pleines, le VN perd 1 point, et chaque autre **nanoware** du personnage (Nanoware dur, Nanoware mou) perd 1 point d'Indice. Les Overwriters encore actifs en perdent un aussi. Le NanoScrub perd lui-même 1 point d'Indice à chaque heure **après la première** : une dose d'Indice 3 agit donc trois heures. Le livre ne dit pas si la perte d'Indice vient avant ou après l'effet ; c'est notre lecture. Le VN à 0 supprime l'infection, mais le NanoScrub continue d'agir sur les nanowares jusqu'à son épuisement : le livre ne l'arrête pas là.

Les heures se jouent **une par une** : avancer l'horloge de 8 heures d'un coup ou heure par heure donne le même résultat. Une fiche ouverte se redessine quand l'horloge avance.

**Exemple mesuré en jeu** (06/10) : un personnage à VN 1 reçoit des Overwriters d'Indice 10, puis un NanoScrub d'Indice 2. À +1 h, le VN tombe à 0 et l'infection est supprimée ; les Overwriters passent à 9. À +2 h, la seconde heure de NanoScrub leur prend encore 1 point (8), puis le NanoScrub est épuisé. Comptés depuis la guérison, ils sont à 3 au bout de 5 jours, et ont disparu au bout de 8. Un saut de 3 heures puis un saut de plusieurs jours donnent exactement les mêmes valeurs.

**Les implants nanocybernétiques ne sont pas touchés**, nanoruches comprises. Ce sont des implants de cyberware, construits chacun autour de sa nanoruche _(Chrome Flesh p. 150, 155)_, et les traitements ne peuvent pas détruire une nanoruche _(Dark Terrors p. 87)_. C'est notre lecture de « tout autre nanoware ».

Au départ, le système lance autant de dés que l'Indice pour les effets secondaires. Les dés, les succès et le résultat s'affichent sur la carte :

- **Complication** : le NanoScrub s'en prend aux implants. Tout cyberware crânien, oculaire ou auriculaire dont le coût de base en Essence (avant grade et traits) est **inférieur à Indice ÷ 10** est détruit. La carte les liste, un bouton **Détruire** par implant : rien ne disparaît sans le clic du MJ.
- **Échec critique** : le traitement échoue et la Monade devient psychotique. Le bloc de la fiche affiche la date à laquelle la personnalité du SFC écrase l'hôte, (10 − VN) jours plus tard, au moins 1. Le jour venu, une carte la lui rappelle. Le comportement psychotique reste au MJ. Un échec critique ne détruit pas les implants : le livre le décrit à part de la complication, et nous ne cumulons pas les deux.
- **NanoScrub épuisé sans guérison** : une carte dit au MJ que le VN reste à X et que l'infection persiste.

Le lien **Ne plus suivre** efface le suivi du personnage.

## Ce que le système ne fait pas

- **La riposte de la Monade** : quand le traitement agit, elle tente de prendre le contrôle par un test de Contrôle _(Lockdown p. 203)_ et peut menacer de tuer son hôte (« Si je meurs, il meurt aussi » : 1 case de dommages physiques en excès par action complexe). Le MJ les joue à la main.
- **Les nanoruches** infectées ne sont pas touchées par ces traitements. Le système les laisse intactes, mais il ne simule pas leur reconstitution du VN avec le temps _(Lockdown p. 204)_ : le MJ remonte le VN à la main.
- **L'approche « logicielle »** (pirater l'esprit d'une Monade, _Dark Terrors p. 88_), **l'écho Défragmentation** et son action Désactivation (_p. 89-90_), le **test hebdomadaire de Résistance** et les **tests de Contrôle**, au minimum quotidiens _(Âmes Volées p. 199-200)_, viendront dans des lots suivants, avec la Concentration d'Entité Matricielle.
- **Les survivants** (Page blanche, Amnésie, Flash-backs…) _(Dark Terrors p. 90-91)_ : défauts à poser à la main.

## Sécurité

Le suivi vit dans un registre du monde écrit par le MJ actif seul. Un joueur ou une joueuse ne peut ni lancer un traitement, ni résoudre les tours, ni écrire le registre (vérifié en console joueur). Tous les jets partent du client du MJ, sur le VN qu'il lit lui-même sur la fiche. Le bouton **Détruire** n'agit que sur un implant que le registre a retenu pour ce personnage : une carte forgée par un joueur ou une joueuse arrive chez le MJ sans bouton, et même avec, ne viserait rien.

**Limite acceptée** : comme les autres registres du système (factions, faim…), ce registre est un réglage du monde. Une personne qui joue peut donc le **lire** en console, y compris la date d'écrasement d'une Monade psychotique. Elle ne peut pas l'écrire.

## Données

Le **NanoScrub** (16P, 7 500 ¥) et les **nanites Overwriters** (14P, 5 000 ¥) sont dans le Mégapack (Matos > Équipement) et rejoignent les compendiums (Équipement). Les Overwriters passent à Indice 1 au lieu de 0. Les deux ne sont plus des appareils sans fil (le NanoScrub avait un Indice d'appareil 4) : une dose n'est pas un appareil matriciel. Ces objets servent à l'inventaire et au prix ; c'est le lien de la fiche qui administre le traitement.
