# Annonces Discord

_Depuis la djamz.14._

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

## Les modules

Chaque module de DjamZ annonce ses releases **dans son propre salon**. Leurs dépôts sont presque tous privés :
l'annonce ne donne **aucun lien GitHub**, seulement ce qu'il faut pour installer depuis Foundry. Technomancers+
a deux salons : l'édition Lite (dépôt public) et l'édition complète (dépôt privé, salon réservé par un rôle Discord).

| Dépôt (DjamZee/…) | Module | Salon Discord |
|---|---|---|
| `createur-sr5` | Concepteur de personnage | #concepteur-de-personnage |
| `djamz-journal-tabs` | Onglets de journal | #onglet-de-journal |
| `bibliotheque-sr5-foundry` | Bibliothèque SR5 | #bibliothèque-sr5 |
| `megapack-sr5-foundry-vtt` | Mégapack | #megapack-sr5 |
| `megapack-sr5-lite` | Mégapack Lite | #megapack-sr5-lite |
| `matrice-sr5` | Matrice | #matrice-révisée |
| `arts-martiaux-sr5` | Arts martiaux révisés | #arts-martiaux-révisés |
| `sfx-sr5` | Effets visuels (SFX) | #sfx-sr5 |
| `topologie-sr5` | Topologie corporatiste | #topologie-corporatiste |
| `vertige-sr5` | Vertige | #vertige |
| `technomancers-plus-sr5-lite` | Technomancers+ Lite | #technomancer-plus-lite |
| `technomancers-plus-sr5` | Technomancers+ (édition complète) | #technomancer-plus |

L'annonce d'un module contient :

- le **titre du module et sa version** ;
- une accroche de shadowtalk et les **notes de la release** (coupées proprement si elles sont trop longues) ;
- **Installation** : l'adresse du manifeste (Dropbox), lue dans le `module.json` de la version annoncée, à coller dans
  Foundry ;
- **Système requis** (avec sa version minimale quand le module en fixe une) et **Dépendances** (modules requis et
  recommandés) ;
- la mention **à tester avant une vraie partie** seulement pour une release marquée « pre-release » : une version
  stable ne parle jamais d'alpha.

Comment c'est branché :

- Chaque dépôt de module porte `.github/workflows/annonce-discord.yml`, qui appelle l'action du système
  **`DjamZee/sr5/.github/actions/annonce-discord@dev`** avec `type: module`. Un dépôt privé peut appeler l'action
  d'un dépôt public. La référence est **la branche `dev` du fork**, sa branche par défaut : elle ne bouge que sur une
  poussée volontaire, et une correction de l'action y profite d'un coup aux onze modules.
- Chaque dépôt a son propre secret **`DISCORD_WEBHOOK`** : l'adresse du webhook de son salon.
- Un lancement manuel (onglet Actions du dépôt → Annonce Discord → Run workflow) annonce une version à partir de son
  tag ; **À blanc**, cochée par défaut, montre le message sans l'envoyer, même sans secret et même si le tag n'a pas
  encore de release (l'aperçu est alors sans notes).
- Comme pour le système, GitHub lit le workflow dans le commit étiqueté : une release posée sur une étiquette plus
  ancienne que le workflow n'envoie rien toute seule, on l'annonce à la main.

## La bibliothèque des PDF

_Depuis la djamz.15._ Tous les PDF (manuel du système, rapport de l'alpha, guides des modules, scénarios dans
« Campagnes & Scenarii », traductions) sont réunis dans un dossier Dropbox, **« Shadowrun 5 - PDF »**, une version
courante par document sous un nom stable, avec un `SOMMAIRE.md` (titre, version, date, taille). Le dépôt privé
`DjamZee/pdf-sr5` en garde l'historique ; à chaque publication, son Action poste dans le salon des PDF (réservé par un
rôle Discord) la liste des documents nouveaux ou mis à jour avec leur version, et **le lien du dossier Dropbox** : le
joueur ou la joueuse n'a besoin d'aucun accès à GitHub. Un PDF au style Nuit n'entre dans la bibliothèque que s'il passe
le contrôle de mise en page sans erreur.
