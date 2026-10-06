# Vision partagée et caméras

Voir par les yeux d'un drone, d'une caméra ou de n'importe quel appareil qui a des senseurs : parce qu'on en est le propriétaire et qu'on partage son flux, parce qu'on l'a piraté avec **Fureter**, ou parce qu'on est plongé dedans.

> **Depuis la djamz.10.**

---

## Ce que dit le livre

| Situation | Règle | Ce que fait le système |
|---|---|---|
| Le ou la propriétaire partage son flux | **Inviter au markage**, action simple, sans test _(Livre de base, p. 241)_ | L'œil du HUD du jeton |
| Un hacker intercepte le flux | **Fureter**, 1 mark, Guerre électronique + Intuition [Corruption] contre Logique + Firewall ; vaut tant qu'il garde au moins une mark _(p. 241)_ | Le bouton **Voir par…** sur la carte de défense |
| Le rigger est plongé dans son drone | Les senseurs deviennent ses yeux _(p. 266)_ ; en RV, ses sens physiques sont bloqués _(p. 231)_ | Le corps ne voit plus, le drone voit pour lui |
| Ce que voit l'appareil | Les caméras prennent les améliorations de vision _(p. 446-447)_ ; senseur à ultrasons : 50 m _(p. 449)_ | La vision des senseurs du jeton |

**Contrôler un appareil** _(p. 239-240)_ sert à **agir** par l'appareil, pas à regarder par lui : il ne donne pas la vision.

---

## Partager sa vision

1. Clic droit sur le jeton de **votre** drone ou de **votre** appareil : le HUD montre un **œil**, **Partager la vision**.
2. Cochez les joueurs et joueuses qui doivent voir, puis **Partager la vision**.
3. Chacun d'eux voit désormais sur la carte ce que voit l'appareil, **en plus** de ce que voient ses propres jetons, même s'il garde son personnage sélectionné.

En combat, partager coûte au ou à la propriétaire une **action simple** (Inviter au markage). Pour un drone, c'est le rigger qui le contrôle qui la paie. Hors combat, rien n'est décompté.

**Le MJ** a le même œil sur tous les drones et tous les appareils : « donner la caméra du hall à Spike », sans rien décompter. Il peut partager une caméra **cachée** : les joueurs et joueuses voient ce qu'elle voit, sans voir la caméra.

### Ce que voit le joueur ou la joueuse

- Exactement ce que la vision de l'appareil révèle, ni plus ni moins.
- **Pas l'appareil lui-même**, sauf si ses propres jetons le voient.
- En bas à gauche, sous la liste des joueurs et joueuses, un encadré **Vous voyez par** donne le nom de chaque appareil. Le bouton **œil barré** arrête de voir par lui.

---

## Fureter, puis « Voir par »

1. Le hacker pose d'abord une mark sur l'appareil (Hacker à la volée, Passer en force…).
2. Il cible le jeton de l'appareil et lance **Fureter** depuis l'onglet Matrice de sa fiche.
3. Le MJ défend avec l'appareil (**Se défendre**).
4. Si le hacker l'emporte, la carte de défense porte un bouton **Voir par [appareil]**. Seul le joueur ou la joueuse du hacker le voit, et le MJ peut aussi le cliquer pour lui.
5. Un clic, et le joueur ou la joueuse voit par l'appareil.

La vision dure **tant que le hacker garde au moins une mark** sur l'appareil, sans nouveau jet à chaque tour.

Fureter contre un personnage ne donne pas de bouton : un persona n'envoie aucune image à la carte.

---

## La vision des senseurs

Un drone et un appareil voient avec leurs **senseurs**. Leur fiche porte désormais le bloc **Types de vision**, avec la même punaise de bascule que sur une fiche de personnage (voir [Types de vision](Types-de-vision)).

Les visions viennent des objets portés par le drone ou l'appareil, comme les lunettes d'un personnage : un équipement avec l'effet **Vision thermographique [Augmentée]** (ou nocturne, ou ultrasonique) donne cette vision. Retiré, la vision s'éteint. Un senseur ne donne jamais de perception astrale.

Quiconque voit par le jeton reçoit **sa** vision : une caméra thermographique montre une image thermique au joueur ou à la joueuse qui voit par elle, et son propre personnage garde sa vision.

---

## Le corps aveugle en plongée

Passez le drone en mode de contrôle **Rigging** depuis sa fiche (il lui faut le module d'interface pour rigging) :

- le jeton du **corps** du rigger ne donne plus aucune vision, même sélectionné : il est en RV, inerte ;
- le **drone** devient ses yeux, même s'il n'est pas sélectionné.

Repassé **À distance**, **Manuel** ou **Autonome**, le corps voit de nouveau : en contrôle à distance, le rigger regarde par une fenêtre RA et garde ses yeux _(p. 231, 267)_.

---

## Les arrêts automatiques

La vision s'arrête d'elle-même, sans clic du MJ, dès que :

- **la mark disparaît**, pour une vision obtenue par Fureter (Effacer une mark, reboot) ;
- **le sans-fil est coupé** : celui du drone, ou celui de l'appareil actif d'une caméra _(p. 424)_ ;
- **l'appareil est brické** (moniteur matriciel plein, _p. 229_) **ou détruit**.

Et chacun peut arrêter quand il veut avec l'œil barré de l'encadré **Vous voyez par**.

Un joueur ou une joueuse ne peut se donner une vision qu'à bon droit : seul le ou la propriétaire invite, et un Fureter n'est accepté que pour un hacker qu'il possède et qui a bien une mark.

---

## Les arbitrages de DjamZ

Le livre ne tranche pas ces cinq points. Ils ont été décidés le 2026-10-04 :

1. **Vision réunie.** Le joueur ou la joueuse voit à la fois par ses yeux et par l'appareil. Seule la plongée lui coupe la vue du corps.
2. **Durée de Fureter.** Tant que la mark tient, sans relancer.
3. **Ce que voit le joueur ou la joueuse.** Exactement ce que la vision de l'appareil révèle, ni plus ni moins.
4. **Coût.** Partager est une action simple décomptée **en combat seulement**. Le MJ qui partage ne paie rien.
5. **Distance.** Aucune coupure automatique : le livre joue la distance par le bruit sur les jets, pas par une perte du signal.

---

## Limites connues

- **Pas de bouton sans-fil sur la fiche d'un appareil.** Une caméra (acteur Appareil) n'a pas d'interrupteur sans fil sur sa fiche, contrairement au drone. Pour couper le sien, il faut décocher le sans-fil de son objet appareil. La vision tombe alors bien d'elle-même.
- **Seules la scène active et la scène affichée sont surveillées.** Les arrêts automatiques ne lisent que ces deux scènes. Une vision restée sur une autre scène n'est revérifiée qu'à son affichage.
- **Le bloc Types de vision** n'apparaît tout seul que sur les fiches qui gardent leur disposition par défaut. Sur une fiche déjà personnalisée, ajoutez-le depuis la configuration de la fiche.
