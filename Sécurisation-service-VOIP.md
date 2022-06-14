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



### TLS 
permet de sécuriser le flux sip

`sudo apt-get install srtp-utils` installe openssl

créer les clés pour le serveur asterisk

configurer les paramètres


## Identification des risques résiduels (non-couverts par des contre-mesures)

le cryptage des fluxs SIP et RTP ne fonctionne pas car on ne sait pas installer le package.

![image](https://user-images.githubusercontent.com/63592563/173084181-38fc10df-9bb0-4b39-9e03-e79daebdd804.png)
