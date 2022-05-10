# Risques envers la sécurité et contres mesures
## DNS Spoofing ou Usurpation DNS
Cette menace consiste à remplacer les enregistrement DNS afin de rediriger le trafic vers un site frauduleux. [1] Ces attaques se font via en compromettant des serveurs DNS ou via des attaques Man-In-The-Middle.<br>
Cela crée une opportunité parfaite pour les attaquants d’utiliser des techniques de phishing pour soutirer de l’information, qu’il s’agisse des informations d’identification ou des informations de carte de crédit, auprès de victimes peu méfiantes.
### Contres mesures
Il existe des mécanismes de détection d'usurpation d'identité, il est donc possible d'installer des logiciels qui permettent de détecter cette menace. [2]<br>
Afin de palier aux attaque Man in the Middle, il est possible de mettre en place des signatures cryptographiques. Avec des certificats SSL et TLS, l'utilisateur peut avoir une vérification du certificat et ainsi vérifier que le serveur qu'il joint est bien celui qu'il prétend [2]

## Attaque DDoS
Le DDoS consiste à envoyer une grande quantité de requêtes vers une cible afin de saturer les capacités de celle-ci et la rendre donc inaccessibles sur le réseau. Dans la plupart des cas, les requêtes sont effectuées par une multitude de machines infectées [3]<br>
 Les attaques par amplification ajoutent plus de puissance. Plutôt que d’envoyer le trafic directement d’un botnet à une victime, le botnet envoie des demandes à d’autres systèmes. Ces systèmes répondent en envoyant des volumes de trafic encore plus importants à la victime. [4]
### Contres mesures
Afin d'éviter de subir du DDoS, on peut tout simplement augmenter les capacités du serveur DNS. Cette solution est simple mais coûteuse, elle n'empêche pas de se faire attaquer, mais permet au serveur d'être plus résistant aux attaques. <br>
Certains pare-feu peuvent être configurés pour reconnaître et arrêter les attaques DDoS au fur et à mesure qu’elles se produisent en supprimant des paquets artificiels essayant d’inonder les systèmes sur le réseau. [3] <br>
Une bonne répartition de l'architecture réseau permet aussi de se défendre contre les attaques. Si nos différents services tournent chacun sur un serveur différents, om empêche le fait que tout le réseau soit down si un seul serveur est attaqué.

# Contre mesure mise en place
Dans le but de se protéger de plusieurs problèmes de sécurité liés au protocole DNS, nous avons mis en place DNSsec ainsi que la désactivation du transfert de zone. <br><br>
**1. Pour empêcher le transfert de zone avec bind, nous avons ajouté la commande suivante dans le fichier named.conf.options**

> `allow-transfer { none; };`

**2. Dans ce même fichier nous allons ajouter ces trois lignes afin d'activer DNSsec.**

> `dnssec-enable yes;`<br>
>  `dnssec-validation yes;`<br>
> `dnssec-lookaside auto;`


# Sources
* https://www.imperva.com/learn/application-security/dns-spoofing/ [1]
* https://le-guide-du-secops.fr/2020/04/28/attaque-dns-spoofing-theorie-et-mise-en-pratique/ [2]
* https://www.cloudflare.com/fr-fr/learning/ddos/what-is-a-ddos-attack/ [3]
* https://fr.acervolima.com/qu-est-ce-qu-une-attaque-par-amplification-dns/ [4]