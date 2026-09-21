# Macros

Le système crée les macros pour vous : il suffit de **glisser quelque chose dans la barre de macros**.

---

## Depuis un objet

Glissez une **arme**, un **sort**, une **préparation**, une **forme complexe** ou un **pouvoir d'adepte qui demande un jet** depuis une fiche vers la barre de macros. Le système fabrique la macro, avec le nom et l'image de l'objet.

Les autres types d'objet ne produisent pas de macro — le système le signale plutôt que de créer un bouton inerte.

## Depuis une compétence ou une action

Glissez également vers la barre :

- une **compétence** ;
- une **action matricielle** ;
- une **action de Résonance**.

Chacune reçoit son icône propre.

## Qui la macro fait-elle jouer ?

Les macros d'objet sont **liées à l'acteur** : elles jouent pour le personnage sélectionné, ou pour celui assigné à votre utilisateur. Un même bouton sert donc à toute la table, chacun pour son personnage.

## Écrire ses propres macros

Deux fonctions sont exposées :

```js
game.sr5.rollItemMacro("<uuid de l'objet>")
game.sr5.rollMacro("<type>", "<sous-type>")
```

où `type` vaut `Skill`, `MatrixAction` ou `ResonanceAction`.

## Voir aussi

- [Outils du MJ](Outils-du-MJ)
- [Anatomie d'un jet](Anatomie-d-un-jet)
