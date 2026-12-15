# Git

**À quoi sert le `.gitignore` ?**
Il liste les fichiers que Git ne doit pas suivre : secrets (`.env`), données, environnement virtuel, caches. On l'écrit avant le premier commit.

**Ajouter `.env` au `.gitignore` après l'avoir commité, ça suffit ?**
Non. Le `.gitignore` ne s'applique qu'aux fichiers non suivis. Il faut `git rm --cached .env`, et changer le secret s'il a été poussé.

**`git commit` vs `git push` ?**
Commit = sauvegarde locale. Push = envoi sur GitHub. Si le disque meurt, on perd seulement les commits pas encore poussés.

**C'est quoi `origin` ?**
Le surnom par défaut du dépôt distant (GitHub), ajouté avec `git remote add`.

**Convention de messages de commit**
Conventional Commits : `feat:`, `fix:`, `docs:`, `chore:`, `test:`, puis une description courte à l'impératif, en anglais.
