# Journal

### 15/12/2026 — Phase 0 : mise en place du repo

- Installé Python 3.12 (Homebrew) à la place du Python 3.9 fourni par macOS, puis créé l'environnement virtuel `.venv`.
- Initialisé le dépôt Git, renommé la branche `master` en `main` et publié le repo sur GitHub (authentification via `gh`).
- Rédigé le `.gitignore` (environnement, secrets, données, fichiers système) **avant** le premier commit.
- Créé le `.env` (identifiants PostgreSQL, non versionné) et son modèle `.env.example` (versionné).
- Ajouté un README provisoire, la `ROADMAP.md` et le `CLAUDE.md`, qui cadre l'usage de Claude Code en mode mentor.
- Créé le dossier `notes/` pour documenter ce que j'apprends.

### 16/12/2026 — Phase 0 terminée

- Lancé PostgreSQL 18 avec Docker Compose : identifiants lus depuis le `.env`, port limité à `127.0.0.1`, données dans un volume nommé.
- Ajouté un script d'initialisation qui crée les schémas `raw`, `staging` et `marts` au premier démarrage.
- Connecté DBeaver à la base et vérifié la présence des schémas.
- Créé le `requirements.txt` (pandas, pyarrow, requests, python-dotenv, PyYAML, psycopg), versions figées.
- Prochaine étape : Phase 1, charger un CSV de cours dans `raw` et écrire mes premières requêtes SQL.
