# Erreurs rencontrées

## Python restait en 3.9
- **Problème :** après avoir installé Python 3.12, `python3` lançait toujours la 3.9 de macOS.
- **Solution :** mettre Python 3.12 en premier dans le `PATH` (`~/.zshrc`).
- **À dire :** « Le terminal prend le premier programme trouvé dans le PATH. »

## Faute de majuscule dans le `.gitignore`
- **Problème :** `.Ds_Store` au lieu de `.DS_Store`. Ça marche sur Mac, pas sur Linux.
- **À dire :** « Linux fait la différence entre majuscules et minuscules, macOS non. »

## Noms refusés par PostgreSQL
- **Problème :** `market-data-pipeline` (tirets) et `Mwakee` (majuscule).
- **Solution :** `market_data_pipeline` et `mwakee`.
- **À dire :** « En SQL, je nomme tout en minuscules avec des underscores. »

## Le script d'init ne se relançait pas
- **Problème :** j'ai modifié le script qui crée les schémas, mais rien ne changeait dans la base.
- **Cause :** Postgres lance ce script **seulement la première fois**, quand la base est vide.
- **Solution :** lancer la requête à la main, ou tout supprimer avec `down -v` (on perd les données).
- **À dire :** « Un script d'init crée la base, il ne la met pas à jour. »

## Mauvais dossier de données pour Postgres 18
- **Problème :** j'ai suivi un tuto qui utilisait `/var/lib/postgresql/data`, l'ancien chemin.
- **Solution :** `/var/lib/postgresql`, comme indiqué dans la doc de l'image.
- **À dire :** « Je vérifie la doc officielle de la version que j'utilise, pas seulement un tuto. »
