Les migrations de données autogénérées sont des migrations tout à fait valides. Par contre, celles-ci se spécialisent dans la génération de données aléatoire pour des schémas. Elles permettent de feeder du fake data à la base de données, en gros.

Tout ce qui se retrouve dans le [guide des migrations standards](Migrations-standards) est applicable ici.

La différence se trouve dans le fait que c'est migrations se trouvent dans [`backend/src/migrations_feed`](https://github.com/GLO3112-classrooms/ugram-h2021-team-03/tree/develop/backend/src/migrations_feed) plutôt que le dossier standard.

Plutôt que `yarn migrate`, un script nommé `yarn migrate:feed` permet d'utiliser ces migrations. La seule différence avec le script standard est la location des migrations.

Par exemple, pour ajouter des utilisateurs autogénérés, vous pouvez rouler : 
```
docker-compose run backend yarn:feed migration up feed_users
```

Aussi, pour générer toutes les données aléatoires possibles dans les migrations, il suffit de faire : 
```
docker-compose run backend yarn:feed migration up --autosync
```

Le "down" de ces migrations permet de supprimer le fake data d'un certain schéma. Par exemple, pour enlever tous les utilisateurs autogénérés, on peut faire : 
```
docker-compose run backend yarn:feed migration down feed_users
```

**Il est possible d'autogénérer des données sur les bases de données de staging et production en aillant les bonnes variables d'environnement `MIGRATE_dbConnectionUri`, `MONGO_URL`, `MONGO_USERNAME`, et `MONGO_PASSWORD`**