# Documentation du service DNS public
## Organisation des configurations

Les fichiers de configuration du service DNS Public se trouvent [ici](https://github.com/simonNolf/Admin2/tree/main/DMZ).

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

### Web
* [config](https://github.com/simonNolf/Admin2/tree/main/DMZ/Web-public/config) : définit les différents VirtualHost pour les sites www et b2b.

* [www](https://github.com/simonNolf/Admin2/tree/main/DMZ/Web-public/www) : contient les fichiers html et php des sites www et b2b

* [Dockerfile](https://github.com/simonNolf/Admin2/tree/main/DMZ/Web-public/Dockerfile) : permet de créer le container web.

### Base de données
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

1. Arrêter le service apache2 : « service apache2 stop »

2. Copier ou renommer le dossier de configuration de la version apache2 actuelle pour garder une sauvegarde : « cp/mv /etc/apache2 [copie/renommage du dossier] »

3. Mettre à jour le gestionnaire de paquet : « apt-get update » et « apt-get upgrade ».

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

1. Arrêter le service mysqld : « service mysqld stop »

2. Mettre à jour le gestionnaire de paquet : « apt-get update » et « apt-get upgrade ».

##

## Troubleshooting
Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

    Nous pouvons retrouver les logs de bind9 à l'emplacement par défaut : /var/log/syslog

    Procédure de test 1 : Les premières commandes de tests à utiliser lors de la finalisation, de la modification, suppression ou de l'ajout de directives au fichier de zone du SOA externe sont les commandes « named-checkconf » et « named-checkzone » qui vont pouvoir nous assurer qu'il n'y a pas d'erreurs de syntaxe ou de mauvaises utilisation de directives. (apt-get install bind9utils)

Nous les utilisons de la manière suivante :

    named-checkzone [fichier de zone] [fichier de zone]

Cela permet de tester un fichier de zone en particulier.

Celle-ci nous renvoit " zone [nom de la zone]/IN : loaded [numéro de série] OK " lorsque la configuration est correcte.

    named-checkconf -z

Cela permet de tester l'ensemble des zones maîtres utilisés dans le fichier /etc/bind/named.conf avec le paramètre "-z"

Celle-ci nous renvoit " zone [nom de la zone]/IN : loaded [numéro de série]" lorsque la configuration est correcte.

    Procédure de test 2 : La deuxième commande à utiliser pour pouvoir tester notre fichier de zone et donc notre SOA Externe est le logiciel DIG. Ce logiciel s'effectue en ligne de commande à l'aide de la commande dig.

Le logiciel s'installe grâce à la commande suivant : apt-get install dnsutils

Le logiciel dig renvoit un rapport avec les sections (Requête, Réponses, autorité et informations additionnelles) contenant diverses informations sur cette requête tels que par exemple le serveur qui effectue cette requête, le temps pour l'effectuer, quel serveur est définit comme "autoritaire", la réponse de la requête,...

Nous pouvons l'utiliser de différentes manières :

    Nous voulons atteindre un élément du SOA externe: dig [élément à atteindre] | exemple : dig www.l2-5.ephec-ti.be

Ici nous effectuons la requête et cela devrait nous renvoyer une réponse avec l'emplacement où le site est hébergé et le ressource record utilisé sous la forme :

www.l2-2.ephec-ti.be. [Temps TTL] IN A [adresse ip]

    Nous voulons récupérer l'ensemble des Ressource Records du DNS : dig @[adresse ip/nom de domaine] [RR] | exemple : dig @135.125.101.237 A

Procédure de test 3: Tester la connectivité des services contenus dans le fichier de zone du DNS public :

Nous pouvons utilisé les l'outil ping qui est un des utilitaires classique en réseau. Nous pouvons donc tester cette connectivité avec le service en lui envoyant des paquets. (apt-get install iputils-ping)

exemple : ping www.l2-2.ephec-ti.be

Si le DNS est bien configuré cette commande devrait nous renvoyé que l'ensemble des paquets on été reçus et dans le cas contraires, ceux-ci sont perdus ou bien l'hôte est inconnu et non joignable.
Erreurs fréquentes

    Oubli de l'ouverture des ports UDP et TCP du port 53 pour le container DNS du service bind9

=> le service n'est pas joignable car le port est fermé et donc inaccessible.

Pour ouvrir les ports il faut les définir dans le docker-compose à l'aide de la directive: ports: - "53:53/tcp" - "53:53/udp" ou bien dans le dockerfile avec : expose 53/udp et expose 53/tcp

    La délégation du DNS n'est pas effectué sur la zone mère

=> Le service ne peut être opérationnel en ligne et est donc inutilisable.

Il faut donc le rajouter à la zone mère sous la forme suivante :

[sous domaine] IN NS [ns.(nomdedomaine)].

[ns.(nomdedomaine)]. IN A [adresse IP où est situé le SOA externe]

    Mauvaise utilisation de la variable $ORIGIN qui permet de définir un alias

=> Rend la configuration du fichier de zone hors zone et ne fournit pas le résultat attendu

L'ORIGIN n'est pas une directive indispensable, elle sert à définir un ALIAS pour nommer SOA du DNS et réutiliser ce nommage facilement dans le fichier de zone à l'aide d'un « @ ». Ici nous avons fait le choix de ne pas l'utiliser.