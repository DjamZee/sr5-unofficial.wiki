# Annonces Discord

Chaque release **publiée** du fork `DjamZee/sr5` est annoncée sur le serveur Discord, en français, par un message
« shadowtalk » posté par l'Action GitHub **Annonce Discord** (`.github/workflows/annonce-discord.yml`).

## Ce que contient l'annonce

- un encadré magenta signé **Shadow Talker DjamZ** (avatar : l'icône du commlink de la couronne du PAN) ;
- le **nom de la release** en titre, avec le lien vers sa page GitHub ;
- une **accroche** de shadowtalk, tirée au hasard parmi quelques phrases ;
- les **notes de la release**, mises en forme pour Discord (titres en gras, tableaux en listes, paragraphes
  recollés). Discord limite la taille d'un encadré : au-delà, le texte est coupé à une fin de ligne et finit par
  « … suite sur GitHub » ;
- les liens utiles : **Manifeste** (l'adresse `system.json` à coller dans Foundry), **Téléchargement** (le zip),
  **Wiki**, et les **PDF** joints à la release (rapport des correctifs, manuel) ;
- pour une alpha (release marquée « pre-release ») : la mention **à tester avant une vraie partie**, pour que le
  joueur ou la joueuse sauvegarde son monde avant d'installer.

## Réglages

- L'adresse du webhook Discord est rangée dans le **secret de dépôt `DISCORD_WEBHOOK`** (Settings → Secrets and
  variables → Actions). Elle n'apparaît nulle part ailleurs, ni dans le code ni dans les journaux de l'Action.
- L'Action ne tourne que sur `DjamZee/sr5` : elle reste inerte sur le dépôt officiel et sur tout autre fork.
- GitHub lit l'Action dans le **commit de la release** : elle doit donc être présente dans la version publiée.
- Un lancement manuel (onglet Actions → Annonce Discord → Run workflow) annonce une release déjà publiée à partir
  de son tag ; l'option **À blanc**, cochée par défaut, montre le message sans l'envoyer.
- Les modules peuvent réutiliser la même annonce (action `DjamZee/sr5/.github/actions/annonce-discord`, avec
  `manifest: module.json`).
