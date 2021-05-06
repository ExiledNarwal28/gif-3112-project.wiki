## Conteneur Docker

La base de données locale est un simple conteneur Docker sur lequel roule un base de données de documents MongoDB.

## MongoDB Atlas

Pour ce qui est de l'environnement staging et production, [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) est utilisé.

Le nom de la base de données est `database` (nom originel supprimé). Chaque compte MongoDB Atlas (un pour staging et un pour production) possède un cluster. Ceci permet de ne rien nous coûter, puisqu'un seul cluster gratuit est disponible par compte.

[![Cluster MongoDB Atlas](https://i.imgur.com/7tpSApf.png)](https://i.imgur.com/7tpSApf.png)

Comme notre backend ne crée les schémas qu'à la création d'un item d'une collection, une requête vers un schéma non existant résultera en erreur. Afin de contrer ceci, il faut enregistrer d'avance les noms des schémas dans MongoDB Atlas.

[![Schémas MongoDB Atlas](https://i.imgur.com/vRFrbcT.png)](https://i.imgur.com/vRFrbcT.png)

Afin d'accèder à la base de donnée depuis le backend, il faut définir des variables d'environnements. Elles sont documentées dans le [guide de déploiement du backend](Backend).
