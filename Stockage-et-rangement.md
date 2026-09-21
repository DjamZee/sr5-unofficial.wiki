# Stockage et rangement

Un shadowrunner ne se promène pas avec tout son arsenal sur le dos. Les **stockages** servent à ça : dire où est rangé le matériel qu'on ne porte pas — une planque, un coffre, un paquetage laissé au van, un garage.

L'onglet **Stockage** de la fiche les réunit.

---

## Créer un stockage

Bouton **+** dans la ligne d'en-tête de l'onglet. Un stockage est un objet comme un autre : il a un nom, une image, et sa propre fiche.

| Champ | Rôle |
|---|---|
| **Type de stockage** | Planque, Coffre, Paquetage, Cache, Garage |
| **Capacité** | Nombre d'objets acceptés. **0 = illimitée** |
| **Peut être posé sur la carte** | Autorise à déposer ce stockage sur le terrain |

Chaque type a son **icône** dans la liste : maison, coffre-fort, valise, caisse, entrepôt.

---

## Ranger et sortir

Le **+** en bout de ligne d'un stockage ouvre la liste de ce que le personnage porte et qui peut y entrer : cochez, validez.

Pour ressortir un objet, utilisez l'action **Sortir du stockage** sur la ligne de l'objet rangé.

### Ce qui peut être rangé

Équipement, armes, armures, munitions, appareils, drogues, focus, véhicules et augmentations.

Quatre exceptions, volontaires :

- un **accessoire monté** sur une arme ou une armure voyage avec elle ; démontez-le d'abord et il redevient rangeable ;
- les **attaques naturelles** et les mains nues ne sont pas du matériel ;
- l'**équipement immatériel** (un programme, une licence) n'a rien à ranger ;
- une **augmentation implantée** ne se range pas — il faudrait l'extraire.

### Le garage

Un stockage de type **Garage** est réservé aux **véhicules et drones** — et réciproquement, les véhicules ne vont que dans un garage. L'action s'y appelle **Garer un véhicule**.

Cette séparation suit l'atout Garage de _Run Faster_ (p. 216), qui distingue les places selon le gabarit : moto, voiture légère (Structure 14 ou moins), voiture lourde (Structure 15 ou plus), bateau, avion, hélicoptère.

---

## Lire la liste

Chaque stockage affiche :

- son **type** ;
- sa **valeur** — le prix cumulé de ce qu'il contient, quantités comprises. C'est le prix des objets, pas les nuyens du personnage ;
- son **contenu** : `rangés / capacité`, ou juste le nombre si la capacité est illimitée.

Un stockage **plein** est signalé visuellement, et le système refuse d'y ajouter davantage — en précisant combien de places restent quand vous en cochez trop.

## Deux affichages

L'icône en haut à droite bascule entre :

- **cases à icônes** — un inventaire de jeu vidéo, compact, avec la quantité en pastille ;
- **liste détaillée** — une ligne par objet, avec ses caractéristiques.

Le choix est **le vôtre** : il est mémorisé par joueur, et ne change rien pour les autres.

---

## Ce que ranger ne fait pas (encore)

Un objet rangé **reste visible dans ses listes habituelles** : une arme au coffre apparaît toujours dans l'onglet Combat. Ranger dit *où est* l'objet, pas qu'il est hors de portée.

C'est un choix assumé à ce stade du développement : le rangement documente l'intendance de l'équipe sans bloquer quoi que ce soit en pleine partie.

---

## Voir aussi

- [Panorama des types d'objet](Panorama-des-objets)
- [Véhicules et drones](Vehicules-et-drones)
