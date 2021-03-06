## S3 (images)

Le bucket S3 pour les images n'est pas encore configuré pour les environnements staging et production. Un guide sera mis en place à ce moment.

## Elastic Beanstalk

L'application du backend est déployé dans son conteneur Docker avec Elastic Beanstalk sur AWS. L'application a `ugram-backend` comme nom. Les environnements sont `ugram-backend-staging` et `ugram-backend-production`.

Une instance de taille `t2.micro` est suffisante pour le backend. Cette taille d'instance est gratuite sur AWS. Les instances peuvent être gérée dans le service EC2 d'AWS.

[![Elastic Beanstalk](https://i.imgur.com/MUFo6zg.png)](https://i.imgur.com/MUFo6zg.png)

[![Environnement sur Elastic Beanstalk](https://i.imgur.com/vAjxIro.png)](https://i.imgur.com/vAjxIro.png)

## Variables d'environnement

Le backend a besoin de variables d'environnement 

### Base de données

### OAuth

### S3 (images)

Les variables d'environnements nécessaires au bucket S3 des images seront décrites ici

## Journaux (logs)

Les événements occurants dans l'instance du backend sont répertoriés dans des logs, accessible dans le menu de côté d'Elastic Beanstalk, lorsqu'un environnement est sélectionné. Il est possible de demander les 100 dernières lignes ou l'intégralité des journaux.

## Dockerfile

TODO

## GitHub Actions

### Workflow

TODO

### Clés secrètes sur GitHub

TODO