# Risque de sécurité
## Attaque DDOS 
Les attaques par déni de services distribué (DDOS) visent à perturber le bon fonctionnement des services d'une organisation afin de rendre ces services indisponibles. Le principe de c'est attaque est d'envoyé un nombre de requêtes afin de surcharger et saturer le service visé. Les attaques DOS vont interrompre un service en particulier tandis que les attaques DDOS vont faire tomber des infrastructures entières. [1]

## Attaque brute force
Le principe d'une attaque brute force est de deviner un nom d'utilisateur, mot de passe, ou clé de chiffrement en essayant un maximum de combinaison possible. La durée de craquage de mot de passe dépend de sa longueurs et de sa complexité. Les algorithmes de brutes forces actuels vont réussir à craquer un mot de passe simple en quelques seconde contre plusieurs années pour un mot de passe long et complexe. [2]

## Malware
Un malware est un logiciel malveillant créé pour endommager ou exploiter un logiciel ou un composant matériel. ce terme est utilisé de manière générique pour les virus, ransomware (logiciel demandant des rançons), logiciels espions (spyware), un cheval de Troie, etc. Les malwares peuvent permettre aux pirates de pénétrer et de se propager dans un système afin de perturber le bon fonctionnement des services et du matériel, voler des données ou rediriger vers certains sites malveillants. [3]

## Man in the Middle
Le principe de l'attaque Man in the Middle est de s'introduire entre deux entités communicantes afin d'intercepter, d'altérer cette communication ou de voler des données. L'attaquant reste parfois passif entre les deux entités communicantes, ce qui lui permet d'écouter la communication et ainsi voler les données ou espionner une organisation. L'attaquant peut également se faire passer pour une des deux entités afin d'altérer ou de rediriger la communication. [4]

# Contres mesures
Afin de se prémunir contre ces différents type d'attaques, il est possible de mettre en place les choses suivantes:
* L'utilisation de mots de passe forts.
* Mettre en place des connexion par clé SSH et modifié les port d'écoute par défaut de SSH.
* Désactiver la possibilité de se connecter avec le login root sur les VPS.
* N'accorder que les permissions indispensables aux utilisateurs.
* Mise en place de Fail2Ban afin de bannir les ip après un certains nombre de tentative de connexion échouées.
* Mise en place de firewall.
* Mettre à jour les serveurs régulièrement afin de bénéficier des derniers patch de sécurité.
* Chiffrer le transfert de données
* Désactiver les ports inutilisés
* Mettre en place un antivirus

# Contre mesure mise en place 
## SSH [5]
SSH est un protocole de communication qui permet d'accéder à une machine distante de manière sécurisée. La clé permet de garantir qu'un utilisateur est bien celui qu'il prétend être. Cette méthode d'authentification fonctionne grâce à trois composants:
* Une clé publique qui est envoyée à chaque hôte sur lequel on veut se connecter.
* Une clé privé qui permet de prouver son identité au serveur sur lequel on souhaite se connecté.
* Une passphrase permettant de chiffrer la clé privée.

Etant donné que le niveau de sécurité de cette méthode d'authentification est meilleur que l'authentification par mot de passe, cette solution a été mise en place.
Une méthode d'authentification par clé SSH a été mise en place. Le port d'écoute par défaut de SSH (22) a été changé 
### Configuration
* Générer une paire de clé ssh sur sa propre machine
  * `ssh-keygen`

* Copier sa clé publique sur le(s) VPS
  * `ssh-copy-id -i ~/.ssh/id_rsa.pub <user>@<ipVPS>`

* Se connecté par ssh sur le VPS
  * `ssh <user>@<ipVPS:port>`

* Désactivation de l'authentification par mot de passe dans le fichier /etc/ssh/sshd_config
  * Dans la ligne correspondante, faire le changement ci-dessous
  * `PasswordAuthentication no` 

* Redémarrage du service ssh
  * `sudo service sshd restart`

## Fail2Ban [6]
Fail2Ban est un service Linux qui analyse les logs afin de bannir les adresses IP qui provoque des échecs de mots de passe au tout autre comportement malveillant. Lorsqu'une telle machine est détectée, le service créé une règle de blocage sur le firewall iptables, ipset, shorewall ou ufw. <br>
De ce fait FailT2ban permet d'augmenter le niveau de sécurité et de protéger le serveur en cas d'attaque brute force ou par déni de service. C'est pourquoi il a été mis en place.

### Configuration
Afin de mettre en place Fail2ban, nous devons exécuter les commande suivantes sur chaque VPS.

* Installation fail2ban
  * `apt install fail2ban`

* Lancement du service
  * `systemctl start fail2ban`

* Vérification de l'état du service
  * `systemctl status fail2ban`

![image](https://user-images.githubusercontent.com/55548308/172630008-5ba9ec7e-55a8-4dfe-a40c-94c6ddcb3721.png)

Dans le fichier /etc/fail2ban/jail.conf, il faut ajouter la ligne `enabled=true` afin d'autoriser le service concerné. <br>
Les services à autoriser sont les services qui tourne sur le serveur même. Si un service tourne sur un des autres serveurs, c'est sur l'autre serveur qu'il faut rajouter les lignes correspondantes. <br>
Service à autoriser: 

* SSH <br>
![image](https://user-images.githubusercontent.com/55548308/173525815-e5d2b193-5c47-4a2f-9f92-423cf308ac5c.png)

* HTTP: APACHE <br>
![image](https://user-images.githubusercontent.com/55548308/173526052-edfbb512-b6fd-4ef6-b5f4-dadc78ef5278.png) <br>
_Attention, nous n'utilisons pas nginx, il ne faut donc pas l'activer_

* POSTFIX <br>
![image](https://user-images.githubusercontent.com/55548308/173526414-27a724a8-fb04-4ae0-b168-5d94ac756cdc.png)


* Dovecot: <br>
![image](https://user-images.githubusercontent.com/55548308/173526795-abef40aa-7409-496e-b525-511cae6869b1.png)


* Astérisk: <br>
![image](https://user-images.githubusercontent.com/55548308/173527026-82a34bfe-8a39-4f65-9c0d-4b26fca1c7cd.png)



## UFW [7]
UFW (Uncomplicated Firewall) est l'interface de gestion de firewall de base de Linux. Ce service permet de masquer la complexité des technologies de filtrage de paquets telles que iptables et nftables. 

### Configuration

* Installation ufw
  * `apt install ufw`

* Autorisation des connexion ssh (à éditer dans le fichier /etc/default/ufw)
  * `sudo ufw allow ssh`
  * `sudo ufw allow 22` // SSH
  * `sudo ufw allow 80` //  http
  * `sudo ufw allow 443` //  https
  * `sudo ufw allow 53` // dns
  * `sudo ufw allow 5060` // SIP
  * `sudo ufw allow 25` // SMTP
  * `sudo ufw allow 143` // IMAP

* Vérifier les règles en vigueur à l'aide de la commande `sudo ufw status verbose` <br>
![image](https://user-images.githubusercontent.com/55548308/173533251-91dca0f2-f413-42ba-88c5-b9a44a596c84.png)


* Lancement du service
  * `sudo ufw enable`

* Vérification de l'état du service
  * `systemctl status ufw`

![image](https://user-images.githubusercontent.com/55548308/172630377-9d253881-8d11-4149-8b40-c08e7a68ab4c.png)

# Gestion des secrets
Aucune clé ni aucun mot de passe n'est publié sur notre repository GitHub. Chaque élève connait ses identifiants et a généré une paire de clé pour la connexion par clé ssh.

# Sources
* DDoS : définition, spécificités et protection. (n.d.). OVHcloud. [https://www.ovhcloud.com/fr/security/anti-ddos/ddos-definition/#:~:text=Une%20attaque%20par%20déni%20de,la%20concurrence%20ou%20le%20profit.](https://www.ovhcloud.com/fr/security/anti-ddos/ddos-definition/#:~:text=Une%20attaque%20par%20d%C3%A9ni%20de,la%20concurrence%20ou%20le%20profit.) [1]

* Qu'est-ce qu'une attaque par force brute? (n.d.). www.kaspersky.fr. https://www.kaspersky.fr/resource-center/definitions/brute-force-attack [2]

* Belcic, J. R. &. I. (2022, February 14). Qu’est-ce qu’un malware ? Le guide ultime sur les malwares. Qu’est-ce qu’un malware ? Le guide ultime sur les malwares. https://www.avg.com/fr/signal/what-is-malware [3]

* Définition | Attaque man-in-the-middle - Attaque de l’homme du milieu - MITM | Futura Tech. (n.d.). Futura. https://www.futura-sciences.com/tech/definitions/cybersecurite-attaque-man-in-middle-10048/  [4]

* SSH : Authentification par clé — Wiki Fedora-Fr. (n.d.). Wiki Fedora-Fr. [https://doc.fedora-fr.org/wiki/SSH_:_Authentification_par_clé#:~:text=L'authentification%20:%20chaque%20connexion%20SSH,'utilisateur%20(~/ssh/.](https://doc.fedora-fr.org/wiki/SSH_:_Authentification_par_cl%C3%A9#:~:text=L'authentification%20:%20chaque%20connexion%20SSH,'utilisateur%20(~/ssh/.) [5]

* fail2ban [Wiki ubuntu-fr]. (n.d.). accueil [Wiki ubuntu-fr]. https://doc.ubuntu-fr.org/fail2ban [6]

* ufw [Wiki ubuntu-fr]. (n.d.). accueil [Wiki ubuntu-fr]. https://doc.ubuntu-fr.org/ufw [7]