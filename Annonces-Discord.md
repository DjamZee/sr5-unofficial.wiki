# Annonces Discord

_Depuis la djamz.14 ; le système change de méthode avec la djamz.17._

## Le système

**Depuis la djamz.17, le système s'annonce à la main** : un message posté sur le serveur Discord, en français, à
chaque version publiée. Il ne passe plus par un dépôt public : il se distribue par **Dropbox**, avec un manifeste à
**adresse fixe** qui sert toujours la dernière version (voir [Installation et mise à jour](Installation-et-mise-a-jour)).
Le message donne ce qu'il faut pour installer depuis Foundry, sans lien GitHub :

- le **nom de la version** et ses principales nouveautés ;
- l'adresse du **manifeste** Dropbox, à coller dans Foundry (rien à faire si le système est déjà installé par cette
  adresse : Foundry propose lui-même la mise à jour) ;
- le lien du **wiki** et, quand il y en a, des **PDF** (rapport des correctifs, manuel) de la bibliothèque Dropbox ;
- pour une alpha : la mention **à tester avant une vraie partie**, pour que le joueur ou la joueuse sauvegarde son
  monde avant d'installer.

Jusqu'à la djamz.16, l'annonce partait d'elle-même, par une Action GitHub de l'ancien dépôt public, à chaque release
publiée ; ce dépôt est fermé ou va l'être.

## Les modules

Chaque module annonce ses releases **dans son propre salon**. Leurs dépôts sont tous privés :
l'annonce ne donne **aucun lien GitHub**, seulement ce qu'il faut pour installer depuis Foundry. Technomancers+
a deux salons : l'édition Lite et l'édition complète (salon réservé par un rôle Discord).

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
| `cablage-maison-sr5` | Câblage Maison | #cablages-maison (réservé par un rôle) |
| `augur-vf-sr5` | Augur — VF | #augur-vf (réservé par un rôle) |
| `casino-sr5` | Casino SR5 | #casino (réservé par un rôle) |
| `technologie-prototype-sr5` | Technologie prototype | #technologie-prototype (réservé par un rôle) |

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
  **`DjamZee/sr5-alpha/.github/actions/annonce-discord@dev`** avec `type: module` (après la djamz.17 ; avant,
  `DjamZee/sr5`, le fork public). `sr5-alpha` est privé : il partage son action avec les autres dépôts **privés** du
  même compte (Settings → Actions → General → Access), et un dépôt public ne peut pas l'appeler. La référence est
  **la branche `dev`** : elle ne bouge que sur une poussée volontaire, et une correction de l'action y profite d'un
  coup à tous les modules.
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
