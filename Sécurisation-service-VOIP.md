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

### TLS 
permet de sécuriser le flux sip

`sudo apt-get install srtp-utils` installe openssl

créer les clés pour le serveur asterisk

configurer les paramètres


## Identification des risques résiduels (non-couverts par des contre-mesures)

le cryptage des fluxs SIP et RTP ne fonctionne pas car on ne sait pas installer le package.

![image](https://user-images.githubusercontent.com/63592563/173084181-38fc10df-9bb0-4b39-9e03-e79daebdd804.png)
