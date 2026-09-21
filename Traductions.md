# Traductions

Le système est entièrement traduit en **français** et en **anglais**. La traduction française a été réalisée avec le concours de [Black Book Editions](https://www.black-book-editions.fr/), éditeur français de Shadowrun.

## Comment ça marche

Chaque langue est un fichier JSON dans `lang/` :

```
lang/en.json
lang/fr.json
```

Chaque entrée associe une **clé** à son texte :

```json
"SR5.StorageTypeStash": "Planque"
```

Le code n'écrit jamais de texte en dur : il appelle la clé, et Foundry sert la langue du monde.

## Changer de langue

C'est un réglage de Foundry, pas du système : **Réglages → Configurer les réglages → Langue**.

## Ajouter une langue

1. Copiez `lang/en.json` sous le code de votre langue, par exemple `lang/de.json`.
2. Traduisez les **valeurs**, jamais les clés.
3. Déclarez le fichier dans la section `languages` de `system.json`.
4. Ouvrez une pull request.

Attention aux **variables** entre accolades : `{actor}`, `{storage}`, `{hits}`. Elles doivent être conservées telles quelles — elles sont remplacées à l'exécution. Leur ordre dans la phrase, lui, peut changer.

## Vérifier une traduction

Le dépôt fournit un script qui compare les fichiers de langue et signale les clés manquantes ou en trop :

```bash
node scripts/check-lang-keys.js
```

Lancez-le avant de proposer votre travail.

## Voir aussi

- [Contribuer](Contribuer)
