# Verrou des contenants

Un stockage (coffre, planque, paquetage, cache, garage) peut porter une serrure mécanique ou un maglock. Le propriétaire l'ouvre avec sa clé, les autres le crochètent, le piratent ou le forcent. _(après la djamz.10)_

Règles appliquées : _Livre de base, p. 365-366_ (serrures, maglocks, anti-effraction), _p. 239-240_ (Contrôler un appareil), _p. 198_ (détruire une barrière), _p. 449-450_ (prix, kit, autocrocheteur), _p. 50_ (test étendu). Aucun livre ne donne de règle de « coffre sécurisé » : un contenant porte simplement une serrure ou un maglock. Aucun erratum ne touche ces pages.

## Poser un verrou

Dans la fiche de l'objet Stockage, bloc **Verrou** :

- **Type** : aucun, serrure mécanique ou maglock ;
- **Indice** : 1 à 6 ;
- **Anti-effraction** (maglock seulement) : 0 à 4 ;
- **Sans fil** (maglock seulement) : il devient piratable ;
- **Verrouillé**.

Un **coffre** neuf reçoit d'office un maglock d'indice 4, verrouillé, sans fil coupé, sans anti-effraction. Les autres stockages naissent sans verrou.

Le verrou suit le contenant quand on le pose sur la carte, et revient dans son état quand on le ramasse. Dans l'onglet Stockages de la fiche, un cadenas signale un contenant verrouillé ; son contenu est masqué à qui n'est pas propriétaire de la fiche.

## La clé

Les propriétaires du personnage qui a posé le contenant ont la clé : un clic sur la **clé** de la fiche du contenant l'ouvre ou le referme, sans jet. Il faut qu'un MJ soit connecté (sinon un message le dit et rien ne change).

## Ce que voient les autres

Tant qu'il est fermé, les autres joueurs et joueuses voient la fiche du contenant (le verrou, son indice, « Verrouillé »), mais **pas son contenu**, et ne peuvent ni prendre ni modifier quoi que ce soit.

Le système tient leurs droits au niveau **Limité** tant que c'est fermé. Les droits que le MJ leur accorde (y compris pendant le verrou) sont gardés de côté et appliqués à l'ouverture : donner **Propriétaire** aux joueurs et joueuses leur permet de piller une fois le contenant ouvert.

## Crocheter

Bouton **Crocheter** (le personnage doit se tenir à côté, son jeton sélectionné). Le MJ lance le test, la carte part dans le chat.

- Test étendu **Serrurerie + Agilité [Physique]**, un jet par tour de combat, un dé de moins à chaque jet _(p. 365, p. 50)_.
- **Serrure mécanique** : seuil = indice.
- **Maglock** : deux tests à la suite, ouvrir le boîtier (seuil indice × 2) puis recâbler (seuil indice × 2).
- **Kit de serrurerie** requis (ou un autocrocheteur), reconnu à son nom dans l'inventaire. Réglage de monde, activé par défaut _(p. 450)_.
- Serrurerie ne s'utilise pas par défaut : sans compétence (ni autocrocheteur), pas de test.
- **Complication** : la carte rappelle que le MJ peut retirer 1D6 succès au total _(p. 50)_ ; rien n'est automatique. Un échec critique arrête le test sur un échec.

### Autocrocheteur (serrure mécanique seulement)

- Il ajoute son indice à la **Limite** _(table de l'équipement, p. 450)_.
- Son indice peut **remplacer Serrurerie** quand il est meilleur : réserve = indice + Agilité _(p. 365)_.

Le livre se contredit entre la p. 365 (indice en dés, à la place de la compétence) et la p. 450 (indice à la Limite) : **arbitrage de DjamZ**, les deux s'appliquent comme ci-dessus.

### Anti-effraction (maglock seulement)

Après l'ouverture, un test de plus : la réserve entière, succès plafonnés par la Limite, contre l'indice de l'anti-effraction _(p. 365)_. Le résultat est chuchoté **au MJ seul** : en cas d'échec, l'alarme se déclenche sans que le joueur ou la joueuse le sache.

## Refermer

Une fois ouvert, le bouton devient **Refermer (Serrurerie)** : n'importe quel personnage peut le reverrouiller avec le même test. Pour un maglock, c'est une seule étape, remettre le boîtier (seuil indice × 2) _(p. 365)_.

## Pirater (maglock sans fil)

Bouton **Pirater** : une carte rappelle la règle au MJ et au joueur ou à la joueuse. Action **Contrôler un appareil**, 2 marks, Guerre électronique + Intuition [Corruption] contre Intuition + Firewall _(p. 239-240)_. Le MJ ouvre le verrou (clé de la fiche) si l'action réussit.

## Forcer

Pas d'automatisme : c'est le MJ qui tranche, selon les règles de destruction d'une barrière (Structure + Blindage) _(p. 198)_.

## Vol à la tire

Un objet rangé dans un contenant verrouillé ne peut pas être volé à la tire. Voir [Vol à la tire](Vol-a-la-tire).

## Le réglage

**Le crochetage exige un kit de serrurerie** (réglage de monde, activé par défaut). Voir [Réglages du système](Reglages-du-systeme).

## Limites connues

- **Lecture par la console** : une personne qui tape des commandes dans la console de son navigateur peut lire le contenu d'un contenant verrouillé, car Foundry envoie toutes les données à tous les joueurs et joueuses. Les écritures (ouvrir, prendre, changer ses droits) sont bien refusées. Décision de DjamZ : on s'en tient là.
- **Droit accordé pendant le verrou** : quand le MJ accorde un droit à un joueur ou une joueuse pendant le verrou, il existe une fenêtre de quelques millisecondes pendant laquelle ce droit s'applique, avant que le système le ramène à Limité.
- **MJ qui met lui-même quelqu'un à Limité** pendant le verrou : le système ne le distingue pas de son propre blocage ; à l'ouverture, cette personne retrouve le droit qu'elle avait avant.
- **Crocheter sans MJ connecté** : le crochetage passe par le MJ ; sans MJ, rien ne se passe et aucun avis ne s'affiche.
- **Autocrocheteur qui remplace Serrurerie** : la réserve (indice + Agilité) ne tient pas compte des malus de blessure.

Voir aussi [Stockage](Stockage-et-rangement).
