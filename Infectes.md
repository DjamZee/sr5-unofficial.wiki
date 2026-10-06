# Infectés

## Perte d'Essence : la faim

_Après la djamz.10 (en relecture, pas encore dans l'alpha)._

Un infecté n'a pas d'Essence à lui : il vit de celle qu'il vole, et il la perd **au rythme d'un point par mois lunaire**. Chaque usage d'un pouvoir qui demande une action **avance cette perte d'une semaine**. À 0 Essence, il meurt en **(Constitution + Volonté) jours** s'il ne se nourrit pas _(Livre de base p. 403)_. Dark Terrors n'ajoute pas de cycle propre.

Rien ne bouge sans un clic du MJ :

1. **Suivre la faim.** Sur la fiche d'un personnage qui a le pouvoir **Drain d'Essence** (effet **Propriétés spéciales > Drain d'essence**) ou la faiblesse **Perte d'Essence**, le MJ voit sous l'Essence un lien **Suivre la faim**. Le joueur ou la joueuse ne le voit pas. Le décompte part de la date du monde ([Calendrier](Calendrier)).
2. **L'horloge.** Quand le MJ avance l'heure du monde, il reçoit une carte (« X perd 1 point d'Essence volée ») avec un bouton **Appliquer**. Le bouton retire l'Essence de la fiche. Plusieurs mois écoulés d'un coup donnent une seule carte avec le total.
3. **Un pouvoir utilisé.** Quand la propriétaire de l'infecté lance un pouvoir **non automatique**, le MJ reçoit la carte « la prochaine perte avance d'une semaine ? » et confirme d'un clic sur **+1 semaine**. Les pouvoirs automatiques et permanents ne proposent rien. Le MJ a aussi un lien **+1 semaine** sur la fiche, pour un pouvoir utilisé hors jet.
4. **À 0.** Le MJ est prévenu de la date de la mort. Le jour venu, une carte la lui annonce. Le système ne tue personne : le MJ décide.
5. **Se nourrir.** Le MJ remonte l'Essence sur la fiche (clic sur la valeur). Le compte à rebours s'arrête au passage suivant de l'horloge.

Ce que le système ne fait pas :

- **Le Drain d'Essence lui-même** (le test pour voler l'Essence) reste à la main. La contagion du VVHMH a sa section, plus bas.
- **Le plafond d'Essence** (deux fois l'Essence naturelle, Expansion d'Essence de _Dark Terrors p. 169_) n'est pas contrôlé.

**Sécurité.** Le décompte vit dans un registre du monde écrit par le MJ actif seul. Les cartes ne portent que le nom de la créature, jamais un nombre. Si plusieurs MJ sont connectés, seul le MJ actif peut cliquer **Appliquer** ou **+1 semaine** ; les autres reçoivent un message qui le leur dit. Pour un pouvoir, le système lit sur la carte du joueur ou de la joueuse l'identité du pouvoir et rien d'autre : le type d'action vient de l'objet, et l'autrice de la carte doit posséder le personnage.

## Infection : la contagion du VVHMH

_Après la djamz.10 (en relecture, pas encore dans l'alpha)._

Quand une créature dotée du pouvoir **Infection** vide l'Essence de sa victime avec son **Drain d'Essence**, elle tente de lui transmettre le virus. C'est un **test opposé** : Magie + Charisme de la créature contre Constitution + Volonté de la victime. **En cas d'égalité, la victime résiste.** Si la créature l'emporte, la victime tombe dans le coma et **s'éveille 24 heures plus tard**, devenue un Infecté à **1 point d'Essence** _(Livre de base p. 401)_. Le livre ne dit rien de l'égalité : le système applique la **règle générale du combat**, où le défenseur l'emporte « généralement » en cas d'égalité _(p. 174)_. Le MJ peut en décider autrement.

**Quelles créatures.** Seules celles qui ont le **pouvoir Infection** (un pouvoir de créature dont le nom commence par « Infection ») **et** l'effet **Propriétés spéciales > Drain d'essence** actif. Une créature qui draine l'Essence sans le pouvoir Infection (un chupacabra, une sangsue de mer…) n'infecte personne et n'est jamais proposée.

**Avec le Mégapack.** L'effet Drain d'essence n'est actif sur les pouvoirs Drain d'Essence du Mégapack qu'à partir du commit `d8757e0e`, qui n'est pas encore dans une version publiée. Avec un Mégapack publié plus ancien, il faut activer le pouvoir Drain d'Essence de la créature à la main : sinon, aucune carte n'est proposée et la fenêtre ne trouve aucune créature.

Tout passe par le MJ :

1. **La proposition.** Quand l'Essence d'un personnage tombe à 0 et qu'une créature dotée de l'Infection se trouve dans la scène, le MJ reçoit une carte « tenter l'Infection ? », une seule fois. Le système ne sait pas si c'est le Drain de cette créature qui a vidé la victime (le livre l'exige) : **c'est au MJ de le vérifier** avant de cliquer. Sur la fiche de la victime, sous l'Essence, le MJ a aussi un lien **Tenter l'infection** (visible seulement à 0 d'Essence). Un jeton non lié est nommé avec sa scène, « Rita [Docks] », pour qu'on ne le confonde pas avec la fiche du personnage.
2. **Le test.** Une fenêtre propose la créature (celle de la scène, ou celle que le MJ a sélectionnée) et montre les deux réserves. Le MJ peut ajouter un modificateur de chaque côté. Il clique **Lancer les deux tests** : les deux jets partent ensemble, et une carte chuchotée au MJ donne les dés, les succès et le résultat. Les attributs sont relus sur les fiches au moment du jet.
3. **Le coma.** La fiche de la victime affiche, pour le MJ seul, « Coma de l'Infection : réveil le … ». La date suit l'horloge du monde ([Calendrier](Calendrier)).
4. **Le réveil.** Quand le MJ avance l'heure au-delà des 24 heures, il reçoit la carte « X s'éveille du coma » avec un bouton **Essence à 1**. Le reste de la transformation (le type d'Infecté dépend du métatype d'origine) se fait à la main.

Le système ne pose pas d'état « inconscient » pendant le coma : la carte le dit, et le MJ décide.

Ce que le système ne fait pas :

- **Les complications et échecs critiques** des deux jets n'ont aucun effet : le livre n'en dit rien. Les dés sont sur la carte, le MJ en tire ce qu'il veut.
- **Une victime supprimée** (jeton ou acteur) pendant le coma sort du registre sans carte. Si elle est supprimée après la carte de réveil, le bouton **Essence à 1** la retire du registre et le dit au MJ.

**Sécurité.** Les réserves sont calculées et les dés lancés par le MJ actif, jamais lus sur une carte. Le coma vit dans un registre du monde que le MJ actif est seul à écrire. Une carte postée par un joueur ou une joueuse n'affiche aucun bouton chez le MJ. Les boutons ne portent que le nom de la victime : le bouton **Essence à 1** ne fait rien si le registre ne dit pas qu'elle s'est réveillée. **Limite acceptée** : comme tout réglage de monde, le registre peut être **lu** depuis la console du navigateur par un joueur ou une joueuse (pas modifié). Il ne contient que les noms, l'état et la date de réveil.

## Données : pouvoirs avancés et traits

_Après la djamz.10 (en relecture, pas encore dans l'alpha ni dans le Mégapack publié)._

- **Drain d'Essence** porte désormais l'effet **Propriétés spéciales > Drain d'essence** dans le Mégapack (objet et créatures ou archétypes qui le portent) et dans les compendiums, et il y est **actif d'office** (l'effet n'agit que sur un pouvoir actif). Glissé sur une fiche, il fait apparaître **Suivre la faim** au MJ. Un Drain d'Essence ajouté avant cette version, ou décoché à la main, doit être recoché **Actif**.
- **Pouvoirs avancés d'infectés** _(Dark Terrors p. 178-184)_ : déjà dans le Mégapack (Créature > Pouvoirs de créatures > Pouvoirs avancés d'infectés). Le type, l'action, la portée et la durée manquaient sur cinq d'entre eux ; ils sont remplis. Ajoutés aux compendiums, sauf Armure mystique, Imitation, Reflet du désir, Salive corrosive et Silence, qui y sont déjà sous leur forme de base.
- Ce qui s'applique tout seul : **Réflexes évolués** (+1 dé d'initiative), **Armure mystique** (son indice en dés contre les dommages astraux), **Jambes digitigrades** (course), **Venin mortel aggravé** et **Sécrétion (anticoagulant)**. Les autres pouvoirs sont du texte : le MJ les applique. **Course férale** est à part : son +1 ne vaut qu'en course à quatre pattes, mains libres _(Dark Terrors p. 180)_. Elle porte désormais deux effets circonstanciels de déplacement, +1 au multiplicateur de marche et +1 à celui de course (×2 → ×3, ×4 → ×5, arbitrage de DjamZ). Ils comptent quand le joueur ou la joueuse coche la case « Course à quatre pattes, mains libres » dans le bloc Déplacement de sa fiche ; voir [Effets circonstanciels](Effets-circonstanciels#sur-le-déplacement). _(Après la djamz.10, en relecture, pas encore dans l'alpha ni dans le Mégapack publié.)_
- **Traits d'infectés** _(p. 185-186)_ : Avaleur d'âmes, Avantages chimériques, Harmonisation métavirale (5 Karma, corrigé), Suffit d'y croire. Ils sont dans le Mégapack et dans les compendiums, sans effet automatique.

Réglage : **Perte d'Essence : durée du mois lunaire (jours)**, 29,5 par défaut (le livre dit « mois lunaire » sans chiffre). Voir [Réglages du système](Reglages-du-systeme).
