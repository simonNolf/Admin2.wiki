# Organisation des configurations

Les fichiers de configuration du service Web se trouvent [ici](https://github.com/simonNolf/Admin2/tree/main/DMZ).

Ils sont organisés de la manière suivante :

```
Web-public
├── config
│  ├── b2b.l2-2.ephec-ti.be.conf
│  ├── default.conf 
│  └── l2-2.ephec-ti.be.conf
├── www
│  ├── b2b
|  |  └── index.php
│  └── public
|     └── index.html
├── Dockerfile
database
├── config
│  └── db.sql
└── Dockerfile
```

Les fichiers de configuration sont séparés en deux parties : ceux pour le web et ceux pour la base de données.

## Web
* [config](https://github.com/simonNolf/Admin2/tree/main/DMZ/Web-public/config) : définit les différents VirtualHost pour les sites www et b2b.

* [www](https://github.com/simonNolf/Admin2/tree/main/DMZ/Web-public/www) : contient les fichiers html et php des sites www et b2b

* [Dockerfile](https://github.com/simonNolf/Admin2/tree/main/DMZ/Web-public/Dockerfile) : permet de créer le container web.

## Base de données
* [config](https://github.com/simonNolf/Admin2/tree/main/DMZ/database/config) : contient le ficher sql permettant de créer la base de données.

* [Dockerfile](https://github.com/simonNolf/Admin2/tree/main/DMZ/database/Dockerfile) : permet de créer le container pour la base de données.


# Maintenance

## Ajouter un site web
* Ajouter un fichier de configuration VirtualHost dans `/etc/apache2/sites-available`
* Créer un dossier au nom du site dans `/var/www`
* Copier les fichier du site dans le dossier précédemment créé (dans /var/www)
* Relancer le service apache2 `service apache2 restart`

## Procédure pour mettre à jour le(s) logiciel(s) serveur
### Web
Commande pour installer le service apache2 :

    apt-get install apache2

Lors de tout type de modification, d'ajout ou de suppression il faut relancer le service apache2 pour que celles-ci prennent effet :

    service apache2 restart

Connaitre le status du service apache2 en cours :

    service apache2 status

Commande pour lancer le service apache2 :

    service apache2 start

Mettre à jour le service apache2 :

1. Arrêter le service apache2 : `service apache2 stop`

2. Copier ou renommer le dossier de configuration de la version apache2 actuelle pour garder une sauvegarde : `cp/mv /etc/apache2 [copie/renommage du dossier]`

3. Mettre à jour le gestionnaire de paquet : `apt-get update` et `apt-get install apache2`.

### Base de données
Commande pour installer le service mysql :

    apt-get install mysql

Lors de tout type de modification, d'ajout ou de suppression il faut relancer le service mysqld pour que celles-ci prennent effet :

    service mysqld restart

Connaitre le status du service mysqld en cours :

    service mysqld status

Commande pour lancer le service mysqld :

    service mysqld start

Mettre à jour le service mysqld :

1. Arrêter le service mysqld : `service mysqld stop`

2. Mettre à jour le gestionnaire de paquet : `apt-get update` et `apt-get install mysql`.

## Troubleshooting

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

Nous pouvons retrouver les logs de apache2 à l'emplacement par défaut : `/var/log/apache2` avec les fichiers `access.log`, `error.log` et `other_vhosts_access.log` ou lancer la commande `journalctl -u apache2.service --since today --no-pager` (`apt install systemd`) pour voir les logs généré par systemd pour le service apache2 durant la dernière journée.

* Tester la configuration : les commandes `apachectl configtest` ou `apache2ctl configtest` affichent les erreurs éventuelles de syntaxe dans les fichier de configuration apache.

* Vérifier que le port 80 et/ou 443 sont ouvert et utilisé par apache : `netstat -nltpu` (`apt install net-tools`) affiche tous les port utilisés et ouverts, en mode su (`sudo netstat -nltpu`) la commande affiche aussi le PID et le nom du programme qui utilise le port.

* Vérifier que le site est accéssible : `curl [lien]` renvoit l'html du site indiquer dans [lien].

Si le php renvoi une erreur `MySQL Error: : 'Erreur de connection'` 
* Vérifier que les information de connection à la DB sont correctes dans le `mysqli(ip,username,password,db_name)`