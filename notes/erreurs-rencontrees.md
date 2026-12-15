# Erreurs rencontrées

## `python3` restait en 3.9 après l'installation de Python 3.12
- **Cause :** Homebrew n'écrase pas `python3`. Le shell prend le premier `python3` trouvé dans le `PATH`, c'est-à-dire celui de macOS (`/usr/bin`).
- **Solution :** ajouter le dossier de Python 3.12 en tête du `PATH` dans `~/.zshrc`.
- **À retenir :** `which python3` indique quel binaire est réellement utilisé.

## `.gitignore` : une règle qui marche sur Mac mais pas sur Linux
- **Cause :** j'avais écrit `.Ds_Store` au lieu de `.DS_Store`. macOS ignore la casse des noms de fichiers, Linux non : la règle aurait échoué sur la CI (GitHub Actions tourne sous Linux).
- **À retenir :** toujours écrire le nom exact, à la majuscule près.

## Noms invalides pour PostgreSQL dans le `.env`
- **Cause :** `market-data-pipeline` contient des tirets (interprétés comme des soustractions en SQL) et `Mwakee` une majuscule (Postgres met en minuscules les noms sans guillemets).
- **Solution :** `market_data_pipeline` et `mwakee`.
- **À retenir :** en SQL, tout en minuscules avec des `_`.
