# Panorama des types d'objet

Dans Foundry, tout ce qu'un personnage possède, sait ou subit est un **Item**. Le système Shadowrun 5 en définit une quarantaine de types : voici à quoi sert chacun, et sur quel onglet de la fiche il atterrit.

Créez un objet depuis la barre latérale **Objets**, depuis le **+** d'un bloc de la fiche, ou trouvez-le tout fait dans le [navigateur de compendiums](Navigateur-de-compendiums).

---

## Équipement et combat

| Type | Usage | Onglet |
|---|---|---|
| **Arme** | Armes de contact, à distance, grenades, attaques naturelles | Combat |
| **Munition** | Balles, flèches, charges | Combat |
| **Type de munition** | Définit un effet de munition, réutilisable | — |
| **Armure** | Protections portées | Combat |
| **Art martial** | Styles et techniques | Combat |
| **Équipement** | Tout le reste du matériel | Équipement |
| **Drogue** | Substances et leurs effets | Équipement |
| **Stockage** | Planque, coffre, paquetage, cache, garage. Ce qui y est rangé sort du jeu — voir [Stockage](Stockage-et-rangement) | Stockage |

## Le corps

| Type | Usage | Onglet |
|---|---|---|
| **Augmentation** | Cyberware et bioware, avec leur coût en Essence | Augmentations |
| **Trait** | Qualités positives et négatives | Qualités |

## Magie

| Type | Usage | Onglet |
|---|---|---|
| **Sort** | Sorts lancés | Magicien |
| **Pouvoir d'adepte** | Pouvoirs achetés en points de pouvoir | Magicien |
| **Focus** | Focus liés | Magicien |
| **Rituel** | Rituels — voir [Rituels](Rituels) | Magicien |
| **Préparation** | Préparations alchimiques | Magicien |
| **Métamagie** | Métamagies de l'initié | Magicien |
| **Tradition** | La tradition magique du personnage — **une seule par personnage** | Magie (latéral) |
| **Esprit** | Un esprit invoqué et ses services | Magicien |
| **Type d'esprit** | Un type d'esprit décrit par le MJ, en plus des 33 officiels — [Types d'esprit personnalisés](Types-d-esprit-personnalises) | Aucun (objet de référence) |
| **Pouvoir** | Pouvoirs de créature et d'esprit | Magicien |

## Matrice et Résonance

| Type | Usage | Onglet |
|---|---|---|
| **Appareil** | Commlink, cyberdeck, console de rigger, persona incarné | Matrice |
| **Programme** | Programmes chargés | Matrice |
| **Forme Complexe** | Formes complexes du technomancien | Technomancien |
| **Écho** | Échos de l'immersion | Technomancien |
| **Sprite** | Un sprite compilé et ses services | Technomancien |
| **Pouvoir de Sprite** | Pouvoirs des sprites | Technomancien |
| **Mark** | Une marque posée sur une cible | Matrice (latéral) |

## Véhicules

| Type | Usage | Onglet |
|---|---|---|
| **Véhicule** | Voitures, motos, drones | Équipement |
| **Modification de véhicule** | Modifications installées | Fiche du véhicule |

## Vie sociale et administrative

| Type | Usage | Onglet |
|---|---|---|
| **Contact** | Un contact, sa Connexion et sa Loyauté | Social |
| **Style de vie** | Le train de vie payé | Social |
| **SIN** | Identités, vraies et fausses | Social |
| **Réputation** | Renom, notoriété, discrétion | Social |

## Compétences et progression

| Type | Usage | Onglet |
|---|---|---|
| **Compétence de connaissance** | Connaissances | Compétences |
| **Langue** | Langues parlées | Compétences |
| **Karma** | Un gain ou une dépense de karma | Biographie |
| **Nuyen** | Un gain ou une dépense d'argent | Équipement |

> Le karma et les nuyens fonctionnent en **transactions** : le total affiché est toujours la somme des lignes. C'est ce qui permet de relire l'historique et de corriger une erreur sans fausser le compte.

> Un objet d'**équipement** peut en plus être marqué **créditube certifié** : il porte alors une somme, qui voyage avec lui d'une fiche à l'autre. Voir [Argent et créditubes](Argent-et-creditubes).

## Les drogues

Une drogue passe par trois états, affichés par une seule pastille sur sa ligne, onglet Équipement, colonne « équipé » _(après la djamz.10)_ :

- **pas prise** (feuille grise) : un clic la prend. La quantité baisse, la durée de l'effet est tirée et le rappel du test d'addiction s'affiche ;
- **montée** (feuille colorée) : ses effets de montée s'appliquent. Un clic met fin à la montée ;
- **descente** (virus) : les effets de montée tombent, ceux de descente s'appliquent, la durée de la descente s'affiche et ses dommages étourdissants sont infligés. Un clic termine la descente.

Le livre veut une descente quand l'effet se dissipe _(Chrome Flesh, p. 194)_ : le clic normal passe donc toujours par elle. Pour corriger une erreur, le meneur de jeu remet une drogue à « pas prise » d'un **clic droit** sur la pastille, sans descente ni dommages. Prendre, finir la montée ou la descente ne coûte aucune action.

La durée et les dommages de descente viennent de la fiche de chaque drogue du livre, déjà connue du système pour les drogues des compendiums et du Mégapack _(Livre de base, p. 411-414 ; Chrome Flesh, p. 185-194)_.

Ce qui s'ajoute _(après la djamz.10)_ :

- **La statistique de drogue** — une drogue des compendiums connaît sa Vitesse, sa Durée et sa descente : elle porte un effet système de catégorie **Drogue**. Sans lui, rien n'est compté ; le meneur reçoit alors un message en privé quand quelqu'un la prend, au lieu de rien.
- **L'interaction de 7 à 9** — « les descentes se déclenchent immédiatement » _(Chrome Flesh, p. 197)_ : seules les drogues du mélange qui ont une descente y passent ; une drogue sans descente (Nightwatch, par exemple) garde son effet jusqu'à sa fin normale (arbitrage de DjamZ du 06/10, en relecture).
- **L'horloge du monde** — quand la durée de l'effet ou de la descente est écoulée, le meneur reçoit une carte avec le bouton qui fait passer la drogue à la suite. Rien ne change sans son clic.
- **Une drogue sans descente** (psychopuce, médicaments) revient à « non prise » à la fin de son effet.
- **La gamme** — sur la fiche de la drogue : **Préparée dans les rues**, **Standard** (par défaut), **Pharmaceutique** ou **Sur mesure** _(Chrome Flesh, p. 194)_ :
  - la durée de la descente est doublée (rue), divisée par deux (pharmaceutique) ou par quatre (sur mesure), le malus de Limite sociale de descente du galak et de l'eX compris ;
  - pharmaceutique : le seuil d'addiction baisse de 1 ;
  - jet d'interaction : +1 par drogue de rue du mélange, −1 si toutes sont sur mesure ; un total sous 1 se lit sur la première ligne de la table _(p. 197 ; lecture de la coordination, la table ne prévoit rien sous 1)_.
  - Une drogue sur mesure prise par quelqu'un d'autre compte comme une drogue de rue. Le champ **Préparée pour** (affiché quand la gamme est « Sur mesure ») désigne la personne : si quelqu'un d'autre la consomme, sa descente est doublée au lieu d'être divisée par quatre, et elle compte comme drogue de rue dans le jet d'interaction (+1). Laissé sur « Quiconque », elle reste sur mesure pour tous (comme avant). _(après la djamz.10)_

**Limites connues** _(après la djamz.10, mesurées le 06/10)_ :

- ~~**Préparée pour** : prise depuis la fiche, la drogue garde la descente « sur mesure »~~ _(**corrigé, en relecture**, Jonas, fix/toxines-drogues-mesures-d)_ : prise par quelqu'un d'autre que la personne désignée, la drogue compte comme une drogue de rue, descente doublée (Novacoke : 10 heures au lieu de 5).
- ~~**Descente sans durée**~~ _(**corrigé, en relecture**)_ : le Cram, le Hurlg et les 14 autres drogues dont la descente n'est qu'un lot de dommages _(Livre de base p. 412 ; Chrome Flesh p. 187)_ reviennent à « pas prise » dès que ces dommages sont infligés, et ne comptent plus dans les jets d'interaction suivants. Le livre ne leur donne aucune durée : la descente, ce sont ces dommages. Une drogue restée bloquée « en descente » avant ce correctif fait arriver aussitôt la carte de fin de descente au MJ, et ne compte plus dans un mélange.
- ~~**Interaction de 11 à 13**~~ _(**corrigé, en relecture**)_ : les drogues du mélange dont la descente reste à venir, celle qu'on prend comprise, sont marquées ; leur descente infligera des dommages **physiques** au lieu d'étourdissants _(Chrome Flesh, p. 197)_. La notification le dit.
- **eX et galak** : la Limite sociale −2 disparaît à la fin de la descente, même si la carte annonce une durée plus longue (Constitution heures) ; le meneur ou la meneuse la prolonge à la main.

## Les effets

Le type **Effet** sert à porter une modification : un bonus, un malus, un état. C'est le cœur de la personnalisation du système.

Voir [Ajouter un effet via un Item](Ajouter-un-effet-via-un-Item).

---

## Les acteurs, pour mémoire

| Type | Usage |
|---|---|
| **Personnage** | Un PJ complet — [Fiche de personnage](Fiche-de-personnage) |
| **Brute ou créature** | PNJ simplifié — [Grunt](Grunt) |
| **Esprit**, **Sprite**, **Agent** | Compagnons invoqués, compilés ou lancés depuis une fiche |
| **Drone ou véhicule** | Fiche de véhicule ou de drone, pilotée depuis le rigger ou en autonomie |
| **Appareil** | Un nœud matriciel autonome (hôte, appareil, CI) |
