## Conteneur Docker

La base de données locale est un simple conteneur Docker sur lequel roule un base de données de documents MongoDB.

## MongoDB Atlas

Pour ce qui est de l'environnement staging et production, [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) est utilisé.

Le nom de la base de données est `ugram-database`. Chaque compte MongoDB Atlas (un pour staging et un pour production) possède un cluster. Ceci permet de ne rien nous coûter, puisqu'un seul cluster gratuit est disponible par compte.

[![Cluster MongoDB Atlas](https://i.imgur.com/7tpSApf.png)](https://i.imgur.com/7tpSApf.png)

Afin d'accèder à la base de donnée depuis le backend, trois variables d'environnements sont nécessaires : 

- `MONGO_URL` : `mongodb+srv://staging.libn0.mongodb.net/database?retryWrites=true&w=majority` (staging)
- `MONGO_USERNAME` : Donné si demandé
- `MONGO_PASSWORD` : Donné si demandé