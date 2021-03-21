Les migrations standards, qui permettent de mettre à jour la base de données vers le format actuel des schémas, sont roulées automatiquement au déploiement des applications. À titre d'exemple, voici le [déploiement continue du backend de staging](https://github.com/GLO3112-classrooms/ugram-h2021-team-03/blob/develop/.github/workflows/backend-cd-staging.yml).

## Environnement local

Localement, il faut rouler nous-mêmes ces migrations.

Nous utilisons [`migrate-mongoose-typescript`](https://www.npmjs.com/package/migrate-mongoose-typescript) qui est un fork de [`migrate-mongoose`](https://github.com/whyline/migrate-mongoose).

Les migrations standards se trouvent dans [`backend/src/migrations`](https://github.com/GLO3112-classrooms/ugram-h2021-team-03/tree/develop/backend/src/migrations). Leur configuration se trouve dans [`backend/migrate.json`](https://github.com/GLO3112-classrooms/ugram-h2021-team-03/tree/develop/backend/migrate.json).

Avant tout, il est important de rouler la base de données locale : `docker-compose up database` (ou `docker-compose up`, pour lancer tous les services).

Il faut aussi définir la variable d'environnement suivante : 

`MIGRATE_dbConnectionUri`: `mongodb://<username>:<password>@database:27017`

**Il est important que cette variable d'environnement concorde avec `MONGO_URL`, `MONGO_USERNAME` et `MONGO_PASSWORD`.**

Voici les commandes les plus importantes : 

## Liste les migrations

```
docker-compose run backend yarn migration list
```

## Rouler les migrations

Rouler une seule migration : 
```
docker-compose run backend yarn migration up <migrationName>
```

Rouler des migrations choisies à partir d'une liste : 
```
docker-compose run backend yarn migration up
```

Rouler les migrations qui n'ont pas encore été roulées sur la base de données (utilisé dans les CDs) :  
```
docker-compose run backend yarn migration up --autosync
```

## Annuler une migration

```
docker-compose run backend yarn migration down <migrationName>
```

### Créer une migration

```
docker-compose run backend yarn migration create <migrationName>
```

Ceci créera une migration dans `backend/src/migrations`. Vous pouvez vous inspirer des autres migrations. N'oubliez pas d'utiliser les modèles à partir de `backend/src/connect.models.ts`, puisqu'il faut connecter les schémas à la base de données et pas seulement aller les chercher dans `backend/src/models`.

