**Présentement, nous n'utilisons pas les domaines achetés sur GoDaddy. C'est quelque chose qui est prévu éventuellement, mais qui a été repoussé pour la simplicité.**

## Sous-domaines

**Le nom de domaine `project.ca` sera ici utilisé, afin de ne pas divulguer le nom du projet, tel que demandé par le professeur.

Le domaine `project.ca` a été acheté pour 1 an par Fabien. La structure de sous-domaines suivantes sera utilisé pour l'application : 

- `project.ca` : Frontend de production
- `api.project.ca` : Backend de production
- `staging.project.ca` : Frontend de staging
- `api.staging.project.ca` : Backend de staging

## Route 53

Le service Route 53 d'AWS permet de faire le pont entre une instance EC2 (backend) ou un site statique sur S3 (frontend) vers un domaine donné.

Pour ce faire, il faut créer une zone hébergée contenant deux enregistrements de Type A : un pour le frontend (pointant vers S3) et un pour le backend (pointant vers l'environnement sur Elastic Beanstalk). Il est nécessaire que le bucket S3 s'appelle exactement de la même manière que l'enregistrement du frontend (`staging.project.ca` et `project.ca` dans notre cas). De plus, pour que Google OAuth2 fonctionne, il est nécessaire que le frontend et le backend partagent le même domaine.

![image](https://user-images.githubusercontent.com/6496188/111822426-291d1b00-88ba-11eb-943c-67d699a162fa.png)

## GoDaddy

Comme Fabien a personnellement acheté `projevt.ca` (nom original supprimé), c'est lui qui doit configurer le DNS. Afin de faire cela, il suffit de se connecter à GoDaddy, sélectionner le nom de domaine et aller dans "Manage DNS". De là, on peut configurer un Nameserver pour chaque domaine et sous-domaine voulu.

Pour utiliser les nameservers de Route 53, il faut faire une entrée NS pour chaque domaine et sous-domaine vers le nameserver principal fournit par Route 53 pour l'application désirée.

[![DNS sur GoDaddy](https://i.imgur.com/9S09zhj.png)](https://i.imgur.com/9S09zhj.png)
