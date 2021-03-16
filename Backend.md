## S3 (images)

Pour héberger nos images, nous utilisons le service S3 d'AWS. Les buckets se nomment `ugram-images-staging` et `ugram-images-production`, respectivement pour les environnements de staging et de production.

[![Buckets S3](https://i.imgur.com/3cLJYD3.png)](https://i.imgur.com/3cLJYD3.png)

Afin de permettre l'accès aux images hébergées, il faut rendre le bucket publique. De plus, il faut autoriser les requêtes `GET` vers le contenu du bucket. Cette configuration est accessible en sélectionnant un bucket puis en allant dans "Autorisations".

[![Autorisations de bucket S3](https://i.imgur.com/cKrYBlp.png)](https://i.imgur.com/cKrYBlp.png)

Voici le contenu de la stratégie de compartiment pour le bucket d'images de staging : 

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::ugram-images-staging/*"
        }
    ]
}
```

## Groupes et utilisateurs IAM

Afin de permettre le déploiement sur Elastic Beanstalk et l'accès aux buckets S3, il faut configurer des groupes et des utilisateurs IAM. Pour se faire, il faut se rendre dans le service IAM d'AWS et créer un groupe ("Staging" et "Production", respectivement aux environnements) ainsi : 

[![Groupes IAM](https://i.imgur.com/xunI0Bl.png)](https://i.imgur.com/xunI0Bl.png)

Les groupes doivent avoir les permissions suivantes : 

- `AmazonS3FullAccess`
- `AdministratorAccess-AWSElasticBeanstalk`

Ensuite, il faut créer un utilisateur IAM et le mettre dans ce groupe. Nous aurons besoin de sa clé d'accès AWS et de sa clé secrète dans le backend (pour le bucket S3 d'images) et sur GitHub (pour le déploiement). Les utilisateurs sont nommés comme les groupes, donc "Staging" et "Production".

[![Utilisateurs IAM](https://i.imgur.com/fsn8XLL.png)](https://i.imgur.com/fsn8XLL.png)

## Elastic Beanstalk

L'application du backend est déployé dans son conteneur Docker avec Elastic Beanstalk sur AWS. L'application a `ugram-backend` comme nom. Les environnements sont `ugram-backend-staging` et `ugram-backend-production`.

Une instance de taille `t2.micro` est suffisante pour le backend. Cette taille d'instance est gratuite sur AWS. Les instances peuvent être gérée dans le service EC2 d'AWS.

[![Elastic Beanstalk](https://i.imgur.com/MUFo6zg.png)](https://i.imgur.com/MUFo6zg.png)

[![Environnement sur Elastic Beanstalk](https://i.imgur.com/vAjxIro.png)](https://i.imgur.com/vAjxIro.png)

## Variables d'environnement

Le backend a besoin de variables d'environnement afin de communiquer aux autres services utilisés.

Les variables d'environnements sont accessibles lorsqu'un environnement (comme `ugram-backend-staging`) est sélectionné dans Elastic Beanstalk. Par la suite, il faut se rendre à "Configuration" puis à "Logiciel". Les variables d'environnement sont listées à la fin de cette page.

### Cloudwatch

Pour écrire les logs dans CloudWatch, il faut définir le nom de l'application : 

- `APP_NAME` : `ugram-backend-staging` ou `ugram-backend-production`

### Base de données

Afin de communiquer aux base de données de staging et de production, il faut définir les valeurs suivantes : 

- `MONGO_URL`
- `MONGO_USERNAME`
- `MONGO_PASSWORD`

Rendez vous sur le [guide de déploiement de la base de données](Base-de-données) afin d'en apprendre plus sur MongoDB Atlas.

### S3 (images)

Afin de communiquer aux buckets S3 d'images de staging et de production, il faut définir les valeurs suivantes :

- `AWS_ACCESS_KEY`
- `AWS_SECRET_KEY`
- `AWS_REGION`: `ca-central-1`
- `AWS_IMAGE_BUCKET`: `ugram-images-staging` ou `ugram-images-production`
- `AWS_IMAGE_BASE_URL`: l'URL vers la base du bucket d'image, afin d'enregistrer l'URL vers l'image dans la base de données

Notez que l'environnement local utilise le bucket S3 d'images de staging. Il faut donc aussi définir ces variables dans `backend/.env` pour utiliser l'application localement.

### OAuth

Afin d'utilisé l'authentification (OAuth avec Google), il faut définir les valeurs suivantes : 

- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `COOKIE_KEY`
- `FE_BASE_PATH`: Utilisé pour la redirection
- `BE_BASE_PATH`: Utilisé pour la redirection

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