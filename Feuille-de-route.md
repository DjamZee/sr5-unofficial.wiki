# Feuille de route

> Cette page reflète l'état du chantier au moment de sa dernière mise à jour. Pour le détail version par version, voir le [Changelog](Changelog).

## En cours : la version 13

Le gros du travail actuel est le portage sur **Foundry v13** : réécriture des fiches avec la nouvelle interface applicative, et refonte de leur structure en **blocs déplaçables** — chaque table peut désormais composer ses propres onglets.

Les versions `13.0.0-alpha.x` sont les jalons de ce portage.

## Ce qui fonctionne aujourd'hui

- calcul automatique de toutes les données dérivées des fiches ;
- système d'**effets** permettant de modifier acteurs et objets depuis n'importe quel Item ;
- séquence de **combat** automatisée : tracker d'initiative avec passes et rounds, portée, mode de tir, dispersion, recul cumulé, défense cumulée, défenses actives, attaques ciblées ;
- **magie** : lancer un sort, invoquer, créer une préparation, dépenser des réactifs, gérer le Drain et les effets ;
- **Matrice** : marques, dégâts matriciels, biofeedback, choc d'éjection, compilation de sprites, formes complexes, score de Surveillance ;
- **rigging** : drones et véhicules, modifications, autosofts ;
- **compagnons** : invoquer un esprit, compiler un sprite, lancer un drone, s'en servir comme acteur puis le ranger ;
- **aide contextuelle** détaillant chaque calcul ;
- **boutique** et **revente** appliquant les règles d'achat et de fourgue ;
- **stockages** : planques, coffres, paquetages, caches, garages, sacs posables sur la carte et fouillables.

## Fiches d'acteur disponibles

Personnage, Grunt, Esprit, Sprite, Drone/Véhicule, Serveur/Appareil/CI.

## Pages du wiki à écrire

Le sommaire de l'accueil ne renvoie qu'aux pages qui existent. Celles-ci sont prévues, dans l'ordre où elles manquent le plus :

- **Combat** : Défenses et jets opposés ; Attaque, défense et résistance aux dégâts ; Actions et passes d'initiative ; Gabarits et zones d'effet ; Combat astral et matriciel.
- **Acteurs** : Esprits, Sprites et Agents ; Véhicules et drones ; Appareils ; Création de personnage.
- **Objets** : Référence des effets ; Armes, munitions et accessoires ; Armures et protections ; Augmentations et Essence ; Équipement, drogues et focus ; Sorts et pouvoirs d'adepte ; Formes complexes, échos et programmes ; Contacts, qualités, connaissances et SIN.
- **Magie et Résonance** : Lancer un sort et le Drain ; Invocation et liaison d'esprits ; Alchimie (la page [Rituels](Rituels) existe) ; Perception et projection astrale ; Compilation de sprites ; Profondeur, IA et monades.
- **Matrice** : Attributs matriciels et cyberdecks ; Marques, cibles et vecteurs ; Actions matricielles et Répercussion ; PANs, réseaux et appareils esclaves ; Réalité virtuelle et biofeedback.
- **Rigging** : Contrôler un véhicule ou un drone ; Jumping-in et autopilote ; Poursuites et dégâts véhicule.

## Ce qui reste à faire

Le chantier est loin d'être clos. Les priorités se discutent sur le [suivi des tickets](https://github.com/DjamZee/sr5-unofficial/issues) : c'est le bon endroit pour proposer une règle à automatiser, en citant son ouvrage et sa page.
