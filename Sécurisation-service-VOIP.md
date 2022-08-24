##   Identification des risques
comme risques nous avons : 
* DDOS(attaque afin de surcharger le service et donc,le rendre hors service)
* Man In The MIddle (attaque visant a rediriger tout le trafic vers un hôte indésirable afin de tout pouvoir analyser)
* Call Tracking (attaque visant les terminaux afin de savoir qui appelle quand, a quelle heure et durant combien de temps)
* SPIT(Spam over internet telefony)
* Vishing (pishing par voix)
* écoutes clandestines (nécessite un accès au réseau et ensuite observer tout les paquets
* injection de paquets (attaque visant a injecter du bruit afin de rendre l'écoute des appels incompréhensible)

## Contre-mesures contrant les risques identifiés
en général : 
* mot de passe fort et varié
* mise a jour régulière
* former les employés
* test du réseau pour la sécurité
* crypter les données

**DDOS**

mise en place d'une connexion internet distincte. Changer le port par défaut peux aussi être envisageable.

**SPIT**

implémnter un pare-feu

**Man In The Middle**

* éviter les services non sécurisé et les wifi publics
* crypter de manière forte les point d'accès

**vishing**

* ne pas donner les informationsde connexion par téléphone

**écoutes**

* utiliser un protocole de cryptage(SRTP)
* sécuriser le traffic au moyen de TLS
* utiliser un VPM afin de sécuriser les données

*injection de paquet*

* chiffrer de bout en bout
* utiliser un logiciel de point de terminaison
* utiliser TLS pour l'authentification de paquets

## Choix des contre-mesures et justification.

### Fail2ban
logiciel permetant de détecter les tentatives de connexion répétée dans les log et ban l'adresse ip qui y est reliée.
´sudo apt-get intsall fail2ban´ installe le logiciel
`sudo systemctl start fail2ban` lance le logiciel
configurer fail2ban

dans `etc/fail2ban/jail.conf`
```
[DEFAULT]
bantime = 3600
findtime = 21600
maxretry = 3
backend = auto

...

[asterisk-iptables]
# if more than 4 attempts are made within 6 hours, ban for 24 hours
enabled  = true
filter   = asterisk
action   = iptables-allports[name=ASTERISK, protocol=all]
              sendmail[name=ASTERISK, dest=you@yourmail.co.uk, sender=fail2ban@local.local]
logpath  = /var/log/asterisk/messages
maxretry = 4
findtime = 21600
bantime = 86400
```

dans `/etc/fail2ban/filter.d/asterisk.conf`
```
# Fail2Ban configuration file
#
#
# $Revision: 251 $
#

[INCLUDES]

# Read common prefixes. If any customizations available -- read them from
# common.local
before = common.conf


[Definition]

#_daemon = asterisk

# Option:  failregex
# Notes.:  regex to match the password failures messages in the logfile. The
#          host must be matched by a group named "host". The tag "<HOST>" can
#          be used for standard IP/hostname matching and is only an alias for
#          (?:::f{4,6}:)?(?P<host>\S+)
# Values:  TEXT
#
# Asterisk 1.8 uses Host:Port format which is reflected here

failregex = NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Wrong password
            NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - No matching peer found
            NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - No matching peer found
            NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Username/auth name mismatch
            NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Device does not match ACL
            NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Peer is not supposed to register
            NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - ACL error (permit/deny)
            NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Device does not match ACL
            NOTICE.* .*: Registration from '\".*\".*' failed for '<HOST>:.*' - No matching peer found
            NOTICE.* .*: Registration from '\".*\".*' failed for '<HOST>:.*' - Wrong password
            NOTICE.* <HOST> failed to authenticate as '.*'$
            NOTICE.* .*: No registration for peer '.*' \(from <HOST>\)
            NOTICE.* .*: Host <HOST> failed MD5 authentication for '.*' (.*)
            NOTICE.* .*: Failed to authenticate user .*@<HOST>.*
            NOTICE.* .*: <HOST> failed to authenticate as '.*'
            NOTICE.* .*: <HOST> tried  to authenticate with nonexistent user '.*'
            VERBOSE.*SIP/<HOST>-.*Received incoming SIP connection from unknown peer
   
# Option:  ignoreregex
# Notes.:  regex to ignore. If this regex matches, the line is ignored.
# Values:  TEXT
#
ignoreregex =
```



## Chiffrement des communications VoIP à l'aide de TLS :

TLS est un protocole de sécurisation d'échanges (ici VoIP) au sein d'un réseau informatique. Il permet d'assurer à une entreprise, ces différents objectifs :

* Confidentialité des données (Ici, chiffrement des échanges VoIP)

* Intégrité des données échangées

* Authentification du serveur

Voici comment configurer le chiffrement des communications à l'aide de TLS sur notre serveur VoIP. Cela n'a pas été mis en place car nous avons installé asterisk à l'aide de "apt-get" et non avec cette commande : `wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-18-current.tar.g`

Le fait de ne pas avoir utilisé **wget** fait que nous ne pouvons pas utiliser les archives comme par exemple les scripts, car ceux-ci ne sont pas téléchargés avec la commande `apt-get install asterisk`. Le manque de ce script ne permet donc pas la génération de certificats TLS.

Pour ne pas écraser la configuration VoIP, nous n'avons donc pas réinstallé asterisk, mais voici les étapes pour la configuration de TLS sur notre serveur VoIP.

* Tout d'abord, nous devons créer le dossier qui va contenir les clés de chiffrement :

`mkdir /etc/asterisk/keys`

* Ensuite, nous devons utiliser cette commande pour aller dans les dossiers où les scripts de génération de certificat se trouvent :

`cd /usr/src/asterisk/asterisk-16.0.0/contrib/scripts/`

* Une fois dans ce dossier, nous devons lancer le script avec les données du serveur SIP ainsi que le nom de l'entreprise : WoodyToys

`./ast_tls_cert -C sip.l2-5.ephec-ti.be -O "WoodyToys" -d /etc/asterisk/keys`

Paramètres :

-C : nom du serveur asterisk

-O : nom de l'entreprise

-d : dossier où se trouvent les clés

Une fois cette commande lancée, il faudra rentrer quatre mots de passes, un pour chaque fichier généré (utiliser le même pour chacun des fichiers est possible, mais pas recommandé)
### Une fois arrivé ici, la génération du certificat pour notre serveur Asterisk est terminée

* Maintenant que le certificat pour notre serveur est créer, il faut créer un certificat pour chacun des utilisateur SIP (en utilisant le même script, juste les paramètres sont différents)

Commande : ./ast_tls_cert -m atelier -c /etc/asterisk/keys/ca.crt -k /etc/asterisk/keys/ca.key -C 172.16.5.2 -O "WoodyToys" -d /etc/asterisk/keys -o 150

Paramètres :

-m : précise que c'est un utilisateur

-c : chemin vers le certificat du serveur

-k : chemin vers clé privée du certificat du serveur

-C : ip du poste "atelier"

-O : Nom de l'entreprisen, ici WoodyToys

-d : dossier où stockées les clés

-o : nom de la clé (ici 150 car c'est l'identifiant SIP de l'atelier)

A la suite de cette commande, quatre nouveaux fichiers sont générés :

* 150.crt

* 150.csr

* 150.key

* 150.pem

Ces fichiers nous seront utiles lorsque nous configurerons TLS sur Blink

* Ensuite, nous devons modifier quelques fichiers de configuration Asterisk pour activer TLS

Dans sip.conf :

Rajouter ces lignes de code

```
[general] tlsenable=yes tlsbindaddr=0.0.0.0 tlscertfile=/etc/asterisk/keys/asterisk.pem tlscafile=/etc/asterisk/keys/ca.crt tlscipher=ALL tlsclientmethod=tlsv1
```

Dans users.conf :


```[150](https://github.com/Derrevale/Projet-Admin-II/wiki/default_template) : identifiant sip fullname ="" (à voir si l'utilisateur en a besoin) username = atelier : Nom du poste client secret="password" (mot de passe à déterminer) mailbox = 150 : Numéro de boîte vocale context=dept_1 : Contexte utilisateur
```

Jusqu'à ici, ceci sont les éléments de configuration basique d'un utilisateur sip

Ceci est le texte à rajouter en dessous de **context=dept_1" :

`transport=tls`

* Une fois ceci terminé, il est important d'utiliser cette commande pour mettre à jour la configuration Asterisk :

`service asterisk restart`