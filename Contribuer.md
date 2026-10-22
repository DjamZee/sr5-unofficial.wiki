# Contribuer

Le système est un projet communautaire. Toute aide est bienvenue — et signaler correctement un bug est déjà une contribution.

---

## Signaler un bug

Sur les [tickets du dépôt public](https://github.com/DjamZee/sr5-unofficial/issues/new/choose) : choisissez le modèle **Rapport de bug** (ou **Correction de données** pour une valeur fausse dans un compendium). Les tickets vides sont désactivés ; chaque modèle existe en français et en anglais. Cherchez d'abord parmi les [tickets existants](https://github.com/DjamZee/sr5-unofficial/issues?q=is%3Aissue).

Un bon rapport contient :

- la **version de Foundry** et celle du **système** (visible dans la liste des systèmes) ;
- les **modules activés** — et si possible, une vérification avec tous les modules désactivés ;
- **ce que vous faisiez** et **ce que vous attendiez** ;
- le contenu de la **console** (F12), le journal de développement étant réglé sur **Débogage** dans les réglages du système.

Un bug reproductible est un bug à moitié corrigé.

## Proposer une idée

Même endroit, modèle **Demande de fonctionnalité**. Dites la **règle** que vous voudriez voir gérée, avec son **ouvrage et sa page** : c'est ce qui permet de trancher entre une automatisation et une règle maison.

## Traduire

Les traductions vivent dans `lang/` : un fichier JSON par langue, où chaque clé correspond à un texte de l'interface.

Voir [Traductions](Traductions).

## Contribuer au code

Le dépôt est sur [GitHub](https://github.com/DjamZee/sr5-unofficial) (le système d'origine reste sur [shadowfoundry/sr5](https://github.com/shadowfoundry/sr5)).

Dans les grandes lignes : forkez, travaillez sur une branche dédiée, ouvrez une pull request qui explique **quelle règle** est implémentée et **d'où elle vient**. Une PR qui cite son livre et sa page se relit dix fois plus vite.

Quelques repères utiles avant de se lancer :

- `modules/` — le code du système ; `templates/` — les fiches et dialogues ; `lang/` — les textes ; `scripts/` — les outils de vérification ;
- les blocs de la fiche sont déclarés dans un **registre** unique, et leur disposition par défaut dans un fichier séparé : ajouter un bloc, c'est les toucher tous les deux ;
- les valeurs chiffrées d'une règle sont des **réglages de monde** quand une table peut vouloir les changer, pas des constantes ;
- les tests vivent dans `tests/`, le seul dossier que lit vitest : un fichier `*.test.js` posé ailleurs fait échouer la suite. `npm run check` passe les six contrôles et, quand l'un échoue, affiche sa sortie puis son code de sortie ;
- une page citée en commentaire est la **page imprimée** du livre ; la vérifier avant de l'écrire.

## Contribuer au wiki

Ce wiki est un dépôt Git à part entière. On peut le cloner, l'écrire dans un éditeur confortable, et pousser :

```bash
git clone https://github.com/DjamZee/sr5-unofficial.wiki.git
```

Conventions en vigueur :

- **une page = un sujet**, titrée sans accent ni apostrophe dans le nom de fichier (`Anatomie-d-un-jet.md`) ;
- toute nouvelle page est ajoutée à `_Sidebar.md` **et** au sommaire de `Home.md` ;
- les liens internes s'écrivent avec le nom de la page entre parenthèses, sans extension ni chemin ;
- **ne renommez pas** une page existante sans raison : cela casse tous les liens qui pointent vers elle.
