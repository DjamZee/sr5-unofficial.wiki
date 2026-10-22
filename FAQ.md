# FAQ et problèmes courants

---

### Le système n'apparaît pas dans la liste d'installation

La liste de Foundry ne propose que le système officiel. Shadowrun 5 (unofficial) s'installe par son manifeste, à une adresse fixe qui mène toujours à la dernière version :

```
https://github.com/DjamZee/sr5-unofficial/releases/latest/download/system.json
```

Les anciens liens GitHub du fork (`…/releases/download/13.0.0-djamz.N/system.json`) ne répondent plus ; le lien `releases/latest/download/…` de shadowfoundry mène à la version 12.0.5, faite pour Foundry v12. Voir [Installation et mise à jour](Installation-et-mise-a-jour#quelle-version-installer-).

---

### Foundry ne me propose pas la nouvelle version

Foundry propose la mise à jour à condition que le système ait été installé par l'adresse ci-dessus, ou par l'adresse Dropbox de la djamz.17 (qui sert désormais la 1.0, puis suit l'adresse GitHub d'elle-même). Installé par un ancien lien GitHub (djamz.16 ou avant), il ne verra jamais de mise à jour : sauvegardez le monde, désinstallez le système, puis réinstallez-le une fois par l'adresse ci-dessus. Voir [Mettre à jour](Installation-et-mise-a-jour#mettre-à-jour).

---

### Mon monde est en Foundry v12, puis-je installer ce système ?

Non. La branche actuelle exige **Foundry v13**. Mettez d'abord Foundry à jour — après sauvegarde.

---

### Le navigateur de compendiums est vide

Trois causes, dans l'ordre de fréquence :

1. le **module de contenu** n'est pas installé, ou pas activé dans ce monde ;
2. les compendiums sont **verrouillés** pour votre rôle : un joueur ou une joueuse ne voit que ce que le MJ a débloqué ;
3. vous filtrez sur un type qui n'existe pas dans vos paquets — décochez les filtres.

---

### Un esprit invoqué arrive sans pouvoirs ni attaques

Le système va les chercher dans les compendiums désignés par les réglages **Compendiums de référence**. Vérifiez-les.

**La cause la plus fréquente, et la plus discrète :** ces trois réglages valent **Automatique** au départ, ce qui désigne les paquets du module officiel de compendiums. Si ce module n'est pas installé — et beaucoup de tables utilisent un module de contenu maison à la place — _Automatique_ ne trouve rien et aucun esprit ni sprite ne reçoit jamais ses pouvoirs. Le système vous prévient maintenant par une notification, une seule fois par compendium ; s'il l'a fait, pointez les trois réglages sur le compendium qui contient réellement vos pouvoirs.

Attention : le système reconnaît ces objets à leurs **effets système**, pas à leur nom. Un compendium maison qui se contente de reprendre les intitulés ne fonctionnera pas.

Voir [Réglages du système](Reglages-du-systeme#compendiums-de-référence-monde).

---

### Je ne peux pas modifier les valeurs d'une fiche

La fiche est en **mode jeu**. Cliquez sur le 🔒 dans sa barre de titre pour passer en mode édition.

Voir [Fiche de personnage](Fiche-de-personnage#mode-jeu-et-mode-édition).

---

### Où est passé le bouton « Personnaliser l'affichage » ?

Il est masqué en mode jeu, pour ne pas déranger sa fiche en pleine partie. Passez en mode édition.

---

### La réserve de dés ne correspond pas à ce que j'attends

Dépliez la ligne **Modificateurs** dans le dialogue : chaque terme y est détaillé. Les suspects habituels sont le malus de blessure, le recul cumulé, les modificateurs de scène et les effets actifs.

Si un modificateur vous paraît injustifié, il vient de sa cause — un moniteur coché, un effet actif, un réglage de scène — pas du dialogue.

Voir [Modificateurs et dialogue de jet](Modificateurs-de-jet).

---

### Mon personnage garde un malus de recul alors qu'il ne tire plus

Le recul se remet à zéro quand le personnage consacre une **action simple ou complexe à autre chose que tirer** (SR5 p. 178). Tant qu'il enchaîne les tirs, il s'accumule.

---

### Un achat est « gratuit » et n'apparaît pas dans les dépenses

Le **mode création** du navigateur de compendiums est resté actif. C'est un réglage personnel : décochez-le.

Voir [Navigateur de compendiums](Navigateur-de-compendiums#le-mode-création).

---

### Le solde de nuyens ne bouge pas comme je crois

Le total d'un personnage est **la somme de ses transactions**, jamais une valeur écrite directement. Pour corriger, ajoutez ou modifiez une ligne de transaction dans l'onglet Équipement.

Attention à ne pas confondre avec le **liquide** : ce qui est chargé sur un créditube ne fait pas partie de ce total tant qu'il n'a pas été déposé. Voir [Argent et créditubes](Argent-et-creditubes).

---

### Mon arme a disparu de l'onglet Combat

Elle est sans doute **rangée dans un stockage**. Ce qui est rangé quitte les listes qui servent à agir — Combat, Matrice, Magie — parce que rien de tout cela n'est à portée de main.

Vous la retrouvez dans l'onglet **Équipement**, grisée, suivie de _(rangé dans …)_, et dans l'onglet **Stockage**. Sortez-la et elle revient exactement comme elle était.

Voir [Stockage et rangement](Stockage-et-rangement#ce-que-ranger-change).

---

### Les tours de combat ne s'enchaînent pas comme prévu

Shadowrun joue en **passes d'initiative** : 10 points sont retirés à chaque passe, et seuls ceux dont l'initiative reste positive rejouent.

Voir [Tracker d'initiative](Tracker-d-initiative).

---

### Après une mise à jour, les fiches ont l'air cassées

Une **migration** est peut-être en cours ou a été interrompue. Rechargez la page et laissez-la finir sans toucher à rien. Si le problème persiste, restaurez la sauvegarde du monde et signalez le bug.

---

### Comment signaler un bug utilement ?

1. Réglages → **Activer le journal de développement**, filtre **Débogage**.
2. Reproduisez le problème.
3. Ouvrez la console (F12) et copiez ce qui s'y trouve.
4. Ouvrez un [ticket](https://github.com/DjamZee/sr5-unofficial/issues/new/choose) (modèle « Rapport de bug ») avec : version de Foundry, version du système, modules activés, ce que vous faisiez, et le contenu de la console.

Voir [Contribuer](Contribuer).
