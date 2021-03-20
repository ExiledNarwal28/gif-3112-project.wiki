## Sentry

Afin d'envoyer des logs à [Sentry](https://sentry.io), il faut préparer l'application sur Sentry et ajouter le domaine aux domaines acceptés.

En créant l'application sur Sentry, un lien DSN sera fournit. Celui-ci doit être placé dans les variables d'environnement avec le nom `REACT_APP_SENTRY_DSN`.

Pour trouver la configuration des domaines acceptés, il faut aller dans "General Settings" et rechercher "Allowed domains". Pour production, il s'agit de "ugram.ca". Pour staging, il s'agit de "staging.ugram.ca".

[![Domaines acceptés sur Sentry](https://i.imgur.com/NTYhiNw.png)](https://i.imgur.com/NTYhiNw.png)

## Groupes et utilisateurs IAM

Afin de déployer sur S3, il faut enregistrer un groupe et un utilisateur IAM qui peut déployer sur un compartiment. Cette partie du guide se retrouve dans le [guide de déploiement du backend](Backend).

## S3

Pour héberger les sites statiques, nous utilisons le service S3 d'AWS. Les buckets se nomment `staging.ugram.ca` et `ugram.ca`, respectivement pour les environnements de staging et de production.

[![Buckets S3](https://i.imgur.com/ajiIjEH.png)](https://i.imgur.com/ajiIjEH.png)

(les noms de buckets ne sont pas à jour sur l'image)

Afin de permettre l'accès aux site statiques, il faut rendre le bucket publique. De plus, il faut autoriser les requêtes `GET` vers le contenu du bucket. Cette configuration est accessible en sélectionnant un bucket puis en allant dans "Autorisations".

[![Autorisations de bucket S3](https://i.imgur.com/TpFXI4o.png)](https://i.imgur.com/TpFXI4o.png)

Voici le contenu de la stratégie de compartiment pour le bucket du frontend de staging : 

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": [
                "arn:aws:s3:::staging.ugram.ca",
                "arn:aws:s3:::staging.ugram.ca/*"
            ]
        }
    ]
}
```

Aussi, il faut accepter des requêtes CORS des domaines ne se retrouvant pas sur "ugram.ca". Ces domaines sont "https://fonts.googleapis.com" et "https://sentry.io".

[![Configuration de CORS de bucket S3](https://i.imgur.com/oBwJ7XJ.png)](https://i.imgur.com/oBwJ7XJ.png)

Voici le contenu du partage des ressources entre origines (CORS) pour le bucket du frontend de staging : 

```
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "GET"
        ],
        "AllowedOrigins": [
            "https://fonts.googleapis.com"
        ],
        "ExposeHeaders": []
    },
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "POST"
        ],
        "AllowedOrigins": [
            "https://sentry.io"
        ],
        "ExposeHeaders": []
    }
]
```

Ensuite, il faut activer l'hébergement du site web statique. Pour se faire, il faut sélectionner le bucket et aller dans "Propriétés". Tout en bas se trouve la section "Hébergement de site Web statique". Voici la configuration à y mettre : 

[![Hébergement de site web statique](https://i.imgur.com/9srpAo2.png)](https://i.imgur.com/9srpAo2.png)

De plus, il faut entrer `index.html` dans la section `Document d'erreur`.

Une fois que c'est fait, le site web sera accessible avec le URL donné.

## Variables d'environnement

Comme le frontend est déployé en tant que fichiers statiques, il n'est pas possible d'utiliser des variables d'environnements. Par contre, on peut utiliser [`env-cmd`](https://www.npmjs.com/package/env-cmd) pour importer les variables d'environnements définies dans un fichier dans le build de l'application. Ceci permet d'utiliser différentes valeurs en fonction de l'environnement. Il suffit donc de définir des commandes de build différentes pour chaque environnement (`yarn build`, `yarn build:staging` et `yarn build:production`).

Dans le dossier `frontend` se trouve trois fichiers définissant des variables d'environnement : 

- `.env.local` : Utilisé localement avec `docker-compose`
- `.env.staging` : Utilisé par l'environnement de staging
- `.env.production` : Utilisé par l'environnement de production

Les variables d'environnements définies dans ces fichiers sont les suivantes : 

- `REACT_APP_NAME`: Nom de l'application, qui permet de clarifier les logs sur Sentry
- `REACT_APP_BACKEND_URL`: Lien vers le backend
- `REACT_APP_SENTRY_DSN`: URL pour envoyer des logs à Sentry

Toutes ces variables sont disponibles au public. Il est important de ne jamais définir de variables d'environnement contenant des données sensibles dans le frontend, puisqu'elles seront toujours affichées en clair.

## Déploiement continu

### Workflow

L'application de frontend est déployée automatiquement après un CI valide sur les branches déployée. L'environnement de staging est déployé quand on push sur `develop` et celui de production quand on push sur `main`.

Voici le [workflow de CD de staging](https://github.com/GLO3112-classrooms/ugram-h2021-team-03/blob/develop/.github/workflows/frontend-cd-staging.yml).

### Clés secrètes sur GitHub

Afin de déployé sur S3, il est nécessaire d'utiliser une clé publique et une clé privée pour un compte IAM d'AWS. Il existe un compte IAM nommé "Staging" sur le compte AWS de staging et un compte IAM nommé "Production" sur le compte AWS de production.

Les valeurs des clés secrètes sont stockée sur le dépôt GitHub, dans "Settings", puis dans "Secrets".

Pour un déploiement de l'environnement de staging, les deux clés secrètes suivantes sont nécessaires : 

- `AWS_STAGING_ACCESS_KEY`
- `AWS_STAGING_SECRET_KEY`

Pour un déploiement de l'environnement de production, les deux clés secrètes suivantes sont nécessaires : 

- `AWS_PRODUCTION_ACCESS_KEY`
- `AWS_PRODUCTION_SECRET_KEY`