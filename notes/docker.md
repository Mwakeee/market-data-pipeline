# Docker

**Image ou conteneur ?**
L'image est le modèle, le conteneur est l'image en train de tourner.
> « L'image, c'est la recette ; le conteneur, c'est le plat. »

**Pourquoi `postgres:18` et pas `latest` ?**
> « Pour que le projet ne casse pas tout seul quand une nouvelle version sort. »

**À quoi sert le volume `db_data` ?**
> « À garder les données de la base même si je supprime le conteneur. »

**Pourquoi le script d'init est en `:ro` ?**
> « Lecture seule : le conteneur n'a pas besoin de modifier ce fichier, donc je ne lui donne pas ce droit. »

**`down` ou `down -v` ?**
> « `down` arrête et garde les données, `down -v` efface aussi les données. »

**Où est le mot de passe ?**
> « Dans le `.env`, qui n'est pas dans Git. Le docker-compose le lit avec `${POSTGRES_PASSWORD}`. »

**Pourquoi `127.0.0.1` devant le port ?**
> « Pour que la base soit accessible seulement depuis mon ordinateur, pas depuis le réseau. »
