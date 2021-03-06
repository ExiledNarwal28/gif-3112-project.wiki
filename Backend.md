## S3 (images)

Le bucket S3 pour les images n'est pas encore configuré pour les environnements staging et production. Un guide sera mis en place à ce moment.

## Elastic Beanstalk

L'application du backend est déployé dans son conteneur Docker avec Elastic Beanstalk sur AWS. L'application a `ugram-backend` comme nom. Les environnements sont `ugram-backend-staging` et `ugram-backend-production`.

Une instance de taille `t2.micro` est suffisante pour le backend. Cette taille d'instance est gratuite sur AWS. Les instances peuvent être gérée dans le service EC2 d'AWS.

[![Elastic Beanstalk](https://i.imgur.com/MUFo6zg.png)](https://i.imgur.com/MUFo6zg.png)

[![Environnement sur Elastic Beanstalk](https://i.imgur.com/vAjxIro.png)](https://i.imgur.com/vAjxIro.png)

## Variables d'environnement

Le backend a besoin de variables d'environnement afin de communiquer aux autres services utilisés.

Les variables d'environnements sont accessibles lorsqu'un environnement (comme `ugram-backend-staging`) est sélectionné dans Elastic Beanstalk. Par la suite, il faut se rendre à "Configuration" puis à "Logiciel". Les variables d'environnement sont listées à la fin de cette page.

### Base de données

Afin de communiquer aux base de données de staging et de production, il faut définir les valeurs suivantes : 

- `MONGO_URL`
- `MONGO_USERNAME`
- `MONGO_PASSWORD`

Rendez vous sur le [guide de déploiement de la base de données](Base-de-données) afin d'en apprendre plus sur MongoDB Atlas.

### OAuth

Les variables d'environnements nécessaires au OAuth seront décrites ici lorsque OAuth sera configuré.

### S3 (images)

Les variables d'environnements nécessaires au bucket S3 des images seront décrites ici lorsque S3 sera configuré.

## Journaux (logs)

Les événements occurants dans l'instance du backend sont répertoriés dans des logs, accessible dans le menu de côté d'Elastic Beanstalk, lorsqu'un environnement est sélectionné. Il est possible de demander les 100 dernières lignes ou l'intégralité des journaux.

## Dockerfile

Comme l'application du backend est déployée dans un conteneur Docker, il est nécessaire de configurer des fichiers de construction d'environnement spécifiques. Le fichier utilisé localement est [`Dockerfile.local`](https://github.com/GLO3112-classrooms/ugram-h2021-team-03/blob/develop/backend/Dockerfile.local). C'est celui-là qui est utilisé lorsqu'on roule l'application à l'aide de `docker-compose`. Pour ce qui est des environnements de staging et de production, le fichier est simplement nommé [`Dockerfile`](https://github.com/GLO3112-classrooms/ugram-h2021-team-03/blob/develop/backend/Dockerfile).

## Déploiement continu

### Workflow

L'application de backend est déployée automatiquement après un CI valide sur les branches déployée. L'environnement de staging est déployé quand on push sur `develop` et celui de production quand on push sur `main`.

Voici le [workflow de CD de staging](https://github.com/GLO3112-classrooms/ugram-h2021-team-03/blob/develop/.github/workflows/backend-cd-staging.yml).

### Clés secrètes sur GitHub

Afin de déployé sur Elastic Beanstalk, il est nécessaire d'utiliser une clé publique et une clé privée pour un compte IAM d'AWS. Il existe un compte IAM nommé "Staging" sur le compte AWS de staging et un compte IAM nommé "Production" sur le compte AWS de production.

Les valeurs des clés secrètes sont stockée sur le dépôt GitHub, dans "Settings", puis dans "Secrets".

Pour un déploiement de l'environnement de staging, les deux clés secrètes suivantes sont nécessaires : 

- `AWS_STAGING_ACCESS_KEY`
- `AWS_STAGING_SECRET_KEY`


Pour un déploiement de l'environnement de production, les deux clés secrètes suivantes sont nécessaires : 

- `AWS_PRODUCTION_ACCESS_KEY`
- `AWS_PRODUCTION_SECRET_KEY`