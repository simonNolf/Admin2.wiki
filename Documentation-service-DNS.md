## Documentation du service DNS public
### Organisation des configurations

Les fichiers de configuration du service DNS Public se trouvent ici (https://github.com/simonNolf/Admin2/tree/main/DMZ/SOA-externe).

Ils sont organisés de la manière suivante :

organisation fichier DNS

    Le fichier de zone du SOA externe est nommé « db.l2-2.ephec-ti.be ».
    Le dockerfile permettant de créer le container installant bind9 pour le SOA externe.
    Le fichier « named.conf » qui permet de configurer la configuration globale de bind9.
    Le docker-compose qui est à l'extérieur du dossier SOA_ext et qui permet de regrouper les différents services du VPS.

Fichiers et dossiers de configuration :

L'ensemble des fichiers et dossiers de configuration bind se trouve à l'emplacement : /etc/bind

Nous pouvons y retrouver différents dossiers et fichiers de configurations :

    /etc/bind/zones

Répertoire listant l'ensemble des fichiers de zones.

    /etc/bind/named.conf

Fichier contenant la configuration bind9 globale.

    /etc/bind/named.conf.local

Fichier contenant la configuration bind9 locale.

    /etc/bind/named.conf.options

Fichier contenant les directives d'options globales du service bind9.

    /etc/bind/named.conf.default-zones

Fichier contenant la configuration des fichiers de zones créé par défaut.

    /etc/bind/rndc.key

Fichier contenant la clé permettant d'utiliser le service named en ligne de commandes.

    /etc/bindcd /bind.keys

Fichier contenant les clés nécessaires à la validation de DNSSEC.
Maintenance
Procédure pour mettre à jour le(s) logiciel(s) serveur

Commande pour installer le service bind9 :

    apt-get install bind9

Lors de tout type de modification, d'ajout ou de suppression il faut relancer le serveur bind9 pour que celles-ci prennent effet :

    service bind9 restart

Connaitre le status du service bind9 en cours :

    service bind9 status

Commande pour lancer le service bind9 :

    service bind9 start

    named -g (rajouter un -& si nécessité de le lancer en arrière plan)

Mettre à jour le service bind9 :

    Arrêter le service bind : « service bind9 stop »

    Copier ou renommer le dossier de configuration de la version bind9 actuelle pour garder une sauvegarde : « cp/mv /etc/bind [copie/renommage du dossier] »

    Mettre à jour le gestionnaire de paquet : « apt-get update » et « apt-get upgrade ».

    Installation du service bind : « apt-get install bind9 »

Procédure en cas d'ajout d'un quelconque service

Lors de l'ajout d'un nouveau service, il faut lui attribuer un nom et une adresse IP dans le fichier de zone du SOA externe en fonction de l'emplacement où ce service est hébergé.

Le service est rajouté dans le fichier de zone de la manière suivante :

[nomduservice] IN [RR] [adresse IP] 

Quelques Ressources Records (RR) utiles:

    A => définit une adresse IPv4.
    AAAA => définit une adresse IPv6.
    SOA => Serveur d'autorité du domaine.
    CNAME => Définit un nom canonique(Alias).
    MX => Serveur mail du domaine.
    SRV => Permet de localiser un service.
    PTR => Pointeur de résolution inverse.

Exemple de contexte : Nous voulons rajouter un site dédié à un espace client pour WoodyToys sous avec le nom forum.l2-5.ephec-ti.be.

Nous rajoutons le RR au fichier de zone ayant comme ns => ns.l2-5.ephec-ti.be:

forum    IN     A     [adresse IP où le site est hébergé]

Ressource Records (RR) utilisé :

    A

A => définit une adresse IPv4

Pour apache2, il faut vérifier que les noms donné dans la configuration du VirtualHost sont bien les même attribué dans le SOA externe.

Les directives importantes pour le dns sont les suivantes :

ServerName forum.l2-5.ephec-ti.be

ServerAlias www.forum.l2-5.ephec-ti.be

Ces directives permettent de pouvoir différencier les différents sites définis avec des virtual hosts sur le même serveurs. Nous pouvons retrouver ces configurations de VirtualHost dans le dossier d'apache suivant : /etc/apache2/sites-available
Troubleshooting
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

www.l2-5.ephec-ti.be. [Temps TTL] IN A [adresse ip]

    Nous voulons récupérer l'ensemble des Ressource Records du DNS : dig @[adresse ip/nom de domaine] [RR] | exemple : dig @135.125.101.237 A

Procédure de test 3: Tester la connectivité des services contenus dans le fichier de zone du DNS public :

Nous pouvons utilisé les l'outil ping qui est un des utilitaires classique en réseau. Nous pouvons donc tester cette connectivité avec le service en lui envoyant des paquets. (apt-get install iputils-ping)

exemple : ping www.l2-5.ephec-ti.be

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