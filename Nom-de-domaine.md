**Présentement, nous n'utilisons pas les domaines achetés sur GoDaddy. C'est quelque chose qui est prévu éventuellement, mais qui a été repoussé pour la simplicité.**

## Sous-domaines

Le domaine `ugram.ca` a été acheté pour 1 an par Fabien. La structure de sous-domaines suivantes sera utilisé pour l'application : 

- `ugram.ca` : Frontend de production
- `api.ugram.ca` : Backend de production
- `staging.ugram.ca` : Frontend de staging
- `api.staging.ugram.ca` : Backend de staging

## Route 53

Le service Route 53 d'AWS permet de faire le pont entre une instance EC2 (backend) ou un site statique sur S3 (frontend) vers un domaine donné.

[![Route 53](https://i.imgur.com/Pn8Vioz.png)](https://i.imgur.com/Pn8Vioz.png)

Afin de faire le pont vers une application, il faut enregistrer deux alias vers l'application. Le premier est le nom de domaine (ou sous-domaine) désiré et le deuxième est semblable, mais avec `www.` comme préfixe. Ceci permet de pointer le nom de domaine (ou sous-domaine) vers l'application, avec ou sans `www.`.

[![Alias sur Route 53](https://i.imgur.com/MkNWNCM.png)](https://i.imgur.com/MkNWNCM.png)

## GoDaddy

Comme Fabien a personnellement acheté `ugram.ca` (pour le lol), c'est lui qui doit configurer le DNS. Afin de faire cela, il suffit de se connecter à GoDaddy, sélectionner le nom de domaine et aller dans "Manage DNS". De là, on peut configurer un Nameserver pour chaque domaine et sous-domaine voulu.

Pour utiliser les nameservers de Route 53, il faut faire une entrée NS pour chaque domaine et sous-domaine vers le nameserver principal fournit par Route 53 pour l'application désirée.

[![DNS sur GoDaddy](https://i.imgur.com/9S09zhj.png)](https://i.imgur.com/9S09zhj.png)