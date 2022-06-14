## Arborescence


# Organisation des configurations
Les fichiers de configurations pour postfix se trouve dans le répertoire /DMZ/mail/postfix
* /etc/postfix/main.cf est le fichier important pour la configuration smtp de notre service mail. Toutes modifications et ajout de paramètre se feront dedans.

Les fichiers de configurations pour dovecot se trouve dans le répertoire /DMZ/mail/dovecot
* ./dovecot/dovecot.conf contient les éléments de configurations de base du service.
* ./dovecot/10-mail.conf contient la configurations pour la réception des mails.
* ./dovecot/10-auth.conf contient les configurations d'authentification au service.
* ./dovecot/dovecot-sql.conf.ext contient la configurations permettant la connexion à une base de données.

La base de données dans le répertoire /DMZ/mail/db
* ./db.sql contient le scripts de création de la table user
* ./user.sql contient les scripts d'ajout, de suppression d'utilisateur


# Maintenance 
## Mise à jour des services
* Mise à jour du container: <br>
> `sudo apt update` <br>

* Mise à jour de Postfix: <br>
> `sudo apt upgrade -y posfix postfix-mysql` <br>

* Mise à jour de Dovecot: <br>
> `sudo apt upgrade  -y dovecot dovecot-core dovecot-imapd dovecot-mysql` 

* Mise à jour de la base de données: <br>
> `sudo apt upgrade mariadb-serveur`

## Ajout d'un utilisateur
* Insertion d'un nouvel utilisateur dans le fichier user.sql: <br>
> `INSERT INTO 'mailbox'.'users' ('id', 'username', 'password' , 'domain',  'foldermail')` <br>
` VALUES ('3', 'exemple@l2-2.ephec-ti.be',ENCRYPT('value ', CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))),'l2-2.ephec-ti.be',   'l2-2.ephec-ti.be/exemple/');`
   * Le code `ENCRYPT('value ', CONCAT('$6$', SUBSTRING(SHA(RAND()), -16)))` équivaut à une génération aléatoire de mot de passe chiffré.

## Départ d'un utilisateur
* Suppression de l'utilisateur dans le fichier user.sql: <br>
> `DELETE FROM 'mailbox'.'users'` <br>
> `WHERE username=exemple@l2-2.ephec-ti.be`

# TroubleShooting

Que ce soit pour postfix ou dovecot, un fichier reprenant la totalité des logs existe pour chacun des deux services.<br>
Pour lire le fichier nous allons souvent utiliser "tail /var/log/mail.info" afin d'afficher seulement les 10 dernières entrées du fichier de logs. Question de lisibilité.

* Logs Postfix: /var/log/mail.info
* Logs Dovecot: /var/log/dovecot.log

En plus de ces fichiers logs, nous pouvons utiliser les commandes suivantes:
* Vérifier le statut du service: <br>
> `sudo service nom_service status`

* Vérifier l'existence du sous domaine: <br>
> `dig smtp.l2-2.ephec-ti.be` <br>
> `dig mail.l2-2.ephec-ti.be` <br>

* Vérifier les connexions SMTP dans le container: <br>
> `sudo docker exec -it <nom_container> bash` <br>
> `netstat -atn | grep 25`

* Vérifier les options de configuration de Dovecot dans le container: <br>
> `sudo docker exec -it <nom_container> bash` <br>
> `dovecot -a ` <br>
> `dovecot -n` 

* Vérification de la liste d'attente de mails envoyé dans le container: <br>
> `sudo docker exec -it <nom_container> bash`
> `mailq`

## Erreur fréquente
* Mailq indique `connect to alt2.gmail-smtp-in.l.google.com[2404:6800:4003:c01::1a]:25: Network is unreachable` <br><br>
 Ce genre d'erreur peut apparaitre lorsque vous essayez d'envoyer un mail depuis un ordinateur via le port 25 d'un serveur mail. Le problème vient d'un 
blocage prévu par les fournisseurs d'accès internet (FAI) pour empêcher l'émission de spam via les connexions ADSL de leurs client. Un moyen de contourner l'erreur, serait de passer par le serveur mail par défaut du FAI, le second est celui le plus fréquemment utilisé dans notre situation. Il consiste à se connecter via le port 587 pour smtp ou via le port 465 pour smtps. 587 étant un port par défaut pour smtp, il faut seulement faire en sorte qu'il écoute.<br><br>
 Pour cela, lors de la création du container mail, il est important de spécifier les ports à écouté. Voici la commande:<br>
 `sudo docker run -itd --name=mail -h l1-5.ephec-ti.be -p 587:587 -p 465:465 -p 110:110 -p 995:995 -p 143:143 -p 993:993 mail:latest`<br><br>
**Attention :** Les ports supplémentaires sont ceux par défauts pour imap et pop

* Dans le cas ou il vous est impossible de vous connecter à postfix, lors d'un telnet sur le port 587 par exemple "`telnet: Unable to connect to remote host: Connection refused`", que la commande `echo "text" | mail -s "text" addresse@mail.com` ne retourne aucune ereur et que dans la mailq il est indiqué "`postqueue: fatal: Queue report unavailable - mail system is down`"<br><br>
Il est possible que cela soit à cause du fait que postfix ne soit pas start. Il se peut que postfix ne se lance pas lors de la création du container, on peut le vérifier par:<br>
`sudo postfix status`<br><br>
Si le retour de cette commande correspond à:<br>
`postfix/postfix-script: the Postfix mail system is not running`<br><br>
Alors en effet postfix n'est pas en marche. Il vous suffit de faire la commande suivante afin de le lancer:<br>
`sudo postfix start`
