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
> `dnssec-validation yes;`<br>

3. Génération des clé KSK et ZSK dans un fichier /etc/bind/keys/
> `mkdir /etc/bind/keys` si le dossier n'existe pas <br>
> `dnssec-keygen -f KSK -a RSASHA256 -b 2048 -n ZONE l2-2.ephec-ti.be`<br>
> `dnssec-keygen -a RSASHA256 -b 2048 -n ZONE l2-2.ephec-ti.be`<br>
> Renommer les fichier selon la convention de nommage "l2-2.ephec-ti.be.ksk.key"

4. Dans le fichier de zone db.l2-2.ephec-ti.be, ajouter les lignes suivantes:

> `$INCLUDE "/etc/bind/keys/l2-2.ephec-ti.be.zsk.key" ;`<br>
> `$INCLUDE "/etc/bind/keys/l2-2.ephec-ti.be.ksk.key" ;`<br>

5. Signer la zone, dans le répertoire /etc/bind/ exécuter la commande suivante:

`dnssec-signzone -e20221020030000 -t -g -k ./l2-2.ephec-ti.be.ksk.key -o l2-2.ephec-ti.be ../db.l2-2.ephec-ti.be ./l2-2.ephec-ti.be.zsk.key`

6. Dans le fichier named.conf.local faire pointer le fichier signer

> `file "/etc/bind/db.l2-2.ephec-ti.be.signed";`

7. relancer le service

> `systemctl restart bind9.service` et `service named restart`

8. Vérification avec supertool

[https://mxtoolbox.com/SuperTool.aspx](https://mxtoolbox.com/SuperTool.aspx)

![FHKCfpVOCS](https://user-images.githubusercontent.com/55548308/172600756-e84a8eb6-9b05-43d9-b12b-802fd672364b.png)

# Debugging DNSSEC
Le container a été reconstruit et les étapes d'implémentation de dnssec on été refaite. (Les valeurs du SOA ont été corrigées) <br>
![image](https://user-images.githubusercontent.com/55548308/173547340-95124fe6-a48e-4cf5-82f7-94b5103c3087.png)

Voici les logs après avoir implémenté dnssec: <br>
![image](https://user-images.githubusercontent.com/55548308/173547446-8acb3537-d536-4ef0-9b62-6421a2bcf5bd.png)

Suite à cette erreur, nous avons trouvé une piste de solution: https://help.directadmin.com/item.php?id=669 <br>

J'ai ajouté les lignes suivantes dans le fichier named.conf.options
 * `check-names master ignore;`
 * `check-names slave ignore;`
 * `check-names response ignore;` <br>

![image](https://user-images.githubusercontent.com/55548308/173548456-a16a1fe4-6222-4048-90ed-ee6d4a0ad6d3.png)

Ensuite, je redémarre le service: 
* `service named restart`

Suite à ces modifications dns est activé et les valeurs du SOA <br>
![image](https://user-images.githubusercontent.com/55548308/173549584-a9cad68c-a004-4979-97cf-4083ec358379.png)

![image](https://user-images.githubusercontent.com/55548308/173549615-7683ea8d-89fc-420c-b6ee-6d4b5934e8b3.png)




# Sources
* https://www.imperva.com/learn/application-security/dns-spoofing/ [1]
* https://le-guide-du-secops.fr/2020/04/28/attaque-dns-spoofing-theorie-et-mise-en-pratique/ [2]
* https://www.cloudflare.com/fr-fr/learning/ddos/what-is-a-ddos-attack/ [3]
* https://fr.acervolima.com/qu-est-ce-qu-une-attaque-par-amplification-dns/ [4]