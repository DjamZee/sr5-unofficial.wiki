# Token HUD et effets de statut

Le HUD du token — la couronne d'icônes qui apparaît au clic droit sur un token — est remplacé par une version aux couleurs du système.

## Les boutons

| Icône | Rôle |
|---|---|
| **Configurer** | Ouvre la configuration du token |
| **Cibler** | Prend ce token pour cible. C'est ce ciblage que les jets d'attaque utilisent |
| **Visibilité** | Masque ou révèle le token aux joueurs et joueuses |
| **Effets de statut** | Ouvre la palette des états |
| **Combat** | Ajoute ou retire le token du combat en cours |
| **Ouvrir le stockage** | Sur un sac posé au sol uniquement, sous le token : ouvre sa fiche **sans changer la sélection**, pour que celui qui fouille reste celui qui prend. Voir [Stockage et rangement](Stockage-et-rangement#fouiller) |

## Cibler avant d'attaquer

La plupart des enchaînements du système reposent sur la **cible** : c'est elle qui reçoit le bouton de défense sur la carte de chat. Prenez l'habitude de cibler avant de lancer une attaque — sinon la carte n'a personne à qui proposer la riposte.

## Les effets de statut

La palette d'états applique les effets du système : ils modifient réellement les jets du personnage, ils ne sont pas décoratifs.

Voir [Ajouter un effet via un Item](Ajouter-un-effet-via-un-Item) pour comprendre comment un effet agit et le détail de ses champs.

Deux états sont aussi lus par Foundry lui-même :

- **Invisible** — la vision ordinaire ne voit plus le jeton ; la vision ultrasonique et la perception astrale le voient encore. Voir [L'ultrason et l'état Invisible](Types-de-vision#lultrason-et-létat-invisible).
- **Mort** — Foundry le lit comme « vaincu » : au combat, le personnage est marqué vaincu et son tour est sauté. **Décision de DjamZ**, qui change les parties en cours : jusqu'à la djamz.9, cet état ne touchait pas le tracker.

Ces états tiennent aussi sur un jeton non lié, après un rechargement.

## Voir aussi

- [Tracker d'initiative](Tracker-d-initiative)
- [Lire un message de chat](Messages-de-chat)
