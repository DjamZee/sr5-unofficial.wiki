# Rigging

Ce que le système automatise pour les drones et les véhicules.

## Console de rigger et autosofts

_Livre de base p. 269-272 ; Rigger 5.0 p. 131._

**Réduction de bruit et Partage.** Sur la fiche du rigger, onglet Matrice, une console de rigger (CCR) équipée affiche ses deux indices, réglés au clic ; leur total ne dépasse jamais l'Indice d'appareil. Avec un commlink ou un cyberdeck équipé à la place, ni l'un ni l'autre ne compte plus.

**Choisir ce que la console partage.** Dans la liste des programmes du rigger, chaque autosoft porte une icône de partage. Le joueur ou la joueuse coche ceux que la console partage, **autant que l'indice de Partage** : au-delà, le système refuse et le dit. Seuls les autosofts partagés **et actifs** arrivent sur les drones.

**Quels drones en profitent.** Un drone reçoit les autosofts partagés s'il est **en autopilote**, **asservi** (case « Asservi » de son mode de contrôle) et contrôlé par un personnage dont la console est équipée. Un autosoft [Modèle] ne sert qu'au drone de ce modèle.

**Un drone qui fait tourner ses propres autosofts n'utilise aucun de ceux de la console**, y compris l'Acquisition de ses armes. Sur la fiche du drone, chaque autosoft de la console est marqué : utilisé (icône pleine), partagé mais écarté (croix : le drone a le sien, n'est pas en autopilote ou n'est pas asservi), ou non partagé.

**Plafond de l'Autopilote.** Un autosoft installé sur le drone tourne au plus à l'indice de son Autopilote (un Acuité 6 sur un Autopilote 3 compte 3, signalé sur la fiche). Partagé par la console, un autosoft garde son indice.

**Changer d'autosoft** : en combat, charger un autosoft (sur la console ou sur le drone), ou n'importe quel programme sur un drone, coûte une **action complexe**. Le décharger reste gratuit.

**Autopilote face à l'imprévu.** Sur la fiche d'un drone en autopilote, onglet Combat, bloc Actions de véhicule : la ligne **Autopilote face à l'imprévu** lance l'Indice d'appareil × 2. Le MJ compare les succès au seuil qu'il juge selon la confusion de la situation ; en cas d'échec, le drone continue ce qu'il faisait ou s'arrête et attend des instructions.

### Limites connues

- ⚠️ **Mise à jour** : jusqu'ici, la console partageait tous ses autosofts actifs. Il faut désormais **cocher le partage** des autosofts voulus, et **cocher « Asservi »** sur les drones.
- En autopilote, le test de véhicule et la défense du drone n'intègrent un autosoft (Manœuvre, Évasion) que si l'objet porte un effet qui le fait : c'est le cas des autosofts du Mégapack, sauf Évasion.
- Le partage et la réduction de bruit sont lus sur la copie du rigger que porte le drone, mise à jour à chaque modification du rigger.

## Réparer

_Rigger 5.0 p. 33-34 et p. 167 ; Livre de base p. 146-148._

Sur la fiche d'un drone ou d'un véhicule, onglet **Combat**, bloc **Actions de véhicule** : la ligne **Réparer** (clé à molette) ouvre une petite fenêtre.

- **Qui répare** : le personnage dont le jeton est sélectionné, sinon le personnage associé à l'utilisateur, sinon le propriétaire du véhicule. Son nom est affiché dans la fenêtre.
- **Compétence** : Mécanique aéronautique pour un aéronef, nautique pour un bateau ou un sous-marin, automobile pour tout véhicule au sol et pour un drone qui se pilote au sol ; le choix reste modifiable. Ces compétences ne se défaussent pas : sans elles, le test est refusé.
- **Cases à réparer** : le seuil du test, par défaut toutes les cases de dommages. Un véhicule dont toutes les cases sont remplies est **grillé** : il ne se répare plus.
- **Pièces détachées** : 5 % du prix du véhicule par case (la fenêtre affiche le coût). Les **cases sans pièces** coûtent −4 dés chacune et font passer l'intervalle de 4 heures à 1 jour.

Le test est un **test étendu Mécanique + Logique [Mentale]**, intervalle 4 heures (1 jour sans toutes les pièces). La fenêtre de jet propose la table **Construction / Réparation** : conditions de travail, outils et pièces, plans. Une boîte à outils est nécessaire ; l'atelier ou l'installation reste à l'appréciation du MJ.

Quand le seuil est atteint, la carte propose **Réparer N cases** : un clic efface ces cases du moniteur de condition. Un échec critique, ou une réserve épuisée avant le seuil, ne répare rien. Le MJ ou le propriétaire du véhicule clique ce bouton.

### Nanomaintenance

Un véhicule équipé du **système de nanomaintenance** (modification installée, d'indice 1 à 4) offre deux choix dans la fenêtre :

- **Nanomaintenance autonome** : le véhicule lance autant de dés que l'indice, chaque succès répare une case, en 1 heure.
- **Nanomaintenance assistée** : case à cocher, le mécanicien ajoute l'indice à sa réserve.

Les deux ne se combinent pas sur les mêmes dommages. Le système reconnaît la modification à son effet système « Nanomaintenance » (catégorie Cas particulier), ou à défaut à son nom.

### Limites connues

- Les **dommages matriciels** d'un drone (Livre de base p. 230, Matériel électronique + Logique) ne passent pas par ce bouton : aucun flux de réparation matricielle n'existe encore.
- Les **pièces cannibalisées** (Rigger 5.0 p. 34) ne sont pas automatisées.
